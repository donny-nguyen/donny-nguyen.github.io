# Metrics with Micrometer in Spring Boot

Once an application is running in production, "it works on my machine" stops being a useful answer. You need to know how many requests it serves, how long they take, how often they fail, and whether the JVM is running out of memory — *right now* and over time. **Metrics** are the numbers that answer those questions, and in Spring Boot they come from **Micrometer**, a vendor-neutral instrumentation library that lets you record measurements once and ship them to Prometheus, Datadog, CloudWatch, New Relic, or any other monitoring system.

---

## Why Metrics Matter

* **Visibility** — see request rates, latencies, error rates, and resource usage without reading logs line by line.
* **Alerting** — trigger alerts when error rates spike or latency crosses a threshold, before users complain.
* **Capacity planning** — trends in CPU, memory, connection pools, and throughput show when you need to scale.
* **Performance tuning** — latency percentiles point you to the slow endpoints and queries worth optimizing.

Metrics are one of the three pillars of observability, alongside **logs** (what happened in detail) and **traces** (how a single request flowed through services). Metrics are the cheapest of the three to store and the fastest to query, which makes them the backbone of dashboards and alerts.

---

## What Is Micrometer?

Micrometer is often described as **"SLF4J for metrics."** Just as SLF4J lets you write logging code without committing to Logback or Log4j, Micrometer lets you write instrumentation code without committing to a specific monitoring backend.

The core pieces:

* **`MeterRegistry`** — the central object that creates and holds meters. Each monitoring system has its own registry implementation (`PrometheusMeterRegistry`, `CloudWatchMeterRegistry`, etc.).
* **Meters** — the individual measurements: counters, gauges, timers, and distribution summaries.
* **Tags** (also called dimensions or labels) — key/value pairs attached to a meter, such as `method=GET` or `status=200`, that let you slice and aggregate the data.

Spring Boot auto-configures a `MeterRegistry` for you and wires Micrometer into Actuator, so most of the useful metrics appear with zero code.

---

## Getting Started

Add Actuator, which brings in Micrometer core:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Expose the metrics endpoint:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
```

Start the app and browse the available meters:

```
GET /actuator/metrics
GET /actuator/metrics/http.server.requests
GET /actuator/metrics/http.server.requests?tag=uri:/api/products&tag=status:200
```

The `/actuator/metrics` endpoint is great for exploring locally, but it is not a monitoring system. In production you export metrics to a backend that stores history and draws graphs.

---

## Built-in Metrics You Get for Free

With Actuator on the classpath, Spring Boot instruments a lot automatically:

| Category | Example Meters | What It Tells You |
| --- | --- | --- |
| **HTTP server** | `http.server.requests` | Request count, latency, and errors per URI, method, and status |
| **HTTP client** | `http.client.requests` | Latency and errors of outgoing `RestClient` / `WebClient` / `RestTemplate` calls |
| **JVM** | `jvm.memory.used`, `jvm.gc.pause`, `jvm.threads.live` | Heap usage, garbage collection pauses, thread counts |
| **System** | `system.cpu.usage`, `process.uptime` | CPU load and process health |
| **Data source** | `hikaricp.connections.active`, `hikaricp.connections.pending` | Connection pool saturation |
| **Cache** | `cache.gets`, `cache.puts` | Hit/miss ratio for Spring Cache providers |
| **Logging** | `logback.events` | Count of log events by level (a spike in `error` is a red flag) |

These alone cover most of what a service dashboard needs: traffic, latency, errors, and saturation.

---

## The Four Core Meter Types

When the built-in metrics aren't enough, you record your own business and application metrics. Inject `MeterRegistry` and pick the right meter type.

### Counter

A value that only goes **up** — orders placed, emails sent, payments failed. Monitoring systems turn counters into rates (per second, per minute).

```java
@Service
public class OrderService {

    private final Counter ordersPlaced;

    public OrderService(MeterRegistry registry) {
        this.ordersPlaced = Counter.builder("orders.placed")
                .description("Number of orders placed")
                .tag("channel", "web")
                .register(registry);
    }

    public Order placeOrder(OrderRequest request) {
        Order order = // ... create and save the order
        ordersPlaced.increment();
        return order;
    }
}
```

### Gauge

A value that goes **up and down** and is sampled on demand — queue size, active sessions, items in stock. A gauge observes an object instead of being incremented.

```java
@Component
public class JobQueueMetrics {

    public JobQueueMetrics(MeterRegistry registry, JobQueue jobQueue) {
        Gauge.builder("jobs.queue.size", jobQueue, JobQueue::size)
                .description("Jobs waiting to be processed")
                .register(registry);
    }
}
```

> **Gauge tip:** Micrometer holds a *weak reference* to the observed object. If nothing else keeps it alive, it can be garbage collected and the gauge reports `NaN`. Gauge a long-lived bean, not a temporary object.

### Timer

Measures **how long** something takes and **how often** it happens. A timer records count, total time, and max, and can publish percentiles and histograms.

```java
@Service
public class PaymentService {

    private final Timer paymentTimer;

    public PaymentService(MeterRegistry registry) {
        this.paymentTimer = Timer.builder("payments.process")
                .description("Time taken to process a payment")
                .register(registry);
    }

    public PaymentResult process(Payment payment) {
        return paymentTimer.record(() -> gateway.charge(payment));
    }
}
```

### Distribution Summary

Like a timer, but for **sizes and amounts** rather than durations — request payload size, order total, number of items in a cart.

```java
DistributionSummary orderAmount = DistributionSummary.builder("orders.amount")
        .baseUnit("usd")
        .description("Order totals")
        .register(registry);

orderAmount.record(order.getTotal().doubleValue());
```

| Meter | Goes Down? | Typical Use |
| --- | --- | --- |
| **Counter** | No | Events: requests, orders, failures |
| **Gauge** | Yes | Current state: queue size, pool usage |
| **Timer** | — | Durations: latency of a method or call |
| **Distribution Summary** | — | Sizes: payload bytes, order amounts |

---

## Tags: Slicing Your Metrics

Tags turn one meter into many time series you can filter and group. `http.server.requests` is tagged with `uri`, `method`, `status`, `outcome`, and `exception`, so you can ask "what is the p95 latency of `POST /api/orders` returning 5xx?"

Add your own tags at registration time:

```java
Counter.builder("payments.processed")
        .tag("provider", "stripe")
        .tag("result", "success")
        .register(registry)
        .increment();
```

Add **common tags** to every meter, which is essential once several services report to the same backend:

```yaml
spring:
  application:
    name: order-service

management:
  metrics:
    tags:
      application: ${spring.application.name}
      region: us-east-1
```

> **Cardinality warning:** every unique combination of tag values creates a new time series. Never tag with unbounded values such as user IDs, order IDs, emails, or raw URLs with path variables. High cardinality can blow up memory in your app and cost in your monitoring backend. Spring Boot already uses URI *templates* (`/api/orders/{id}`) instead of raw paths for this reason.

---

## Annotation-Based Metrics

For simple cases you can skip the builder code and use annotations.

```java
@Service
public class ReportService {

    @Timed(value = "reports.generate", description = "Time to generate a report")
    public Report generate(ReportRequest request) {
        // ...
    }

    @Counted(value = "reports.export", description = "Number of report exports")
    public byte[] export(Long reportId) {
        // ...
    }
}
```

`@Timed` and `@Counted` work through AOP aspects (`TimedAspect` and `CountedAspect`). Add the AOP starter and enable annotation support:

```yaml
management:
  observations:
    annotations:
      enabled: true
```

As with `@Cacheable`, these annotations are proxy-based: calling an annotated method from another method in the same class bypasses the proxy, so nothing is recorded.

---

## The Observation API

Since Spring Boot 3, Micrometer also provides the **Observation API**, which instruments code *once* and produces both **metrics** and **traces** from the same instrumentation. Spring MVC, WebFlux, `RestClient`, `WebClient`, JDBC, and Kafka are all instrumented this way.

```java
@Service
public class InventoryService {

    private final ObservationRegistry observationRegistry;

    public InventoryService(ObservationRegistry observationRegistry) {
        this.observationRegistry = observationRegistry;
    }

    public StockLevel checkStock(String sku) {
        return Observation.createNotStarted("inventory.check", observationRegistry)
                .lowCardinalityKeyValue("warehouse", "main")
                .highCardinalityKeyValue("sku", sku)
                .observe(() -> inventoryClient.fetchStock(sku));
    }
}
```

* **Low-cardinality key values** become metric tags (safe, bounded values).
* **High-cardinality key values** go only to traces (fine for IDs, which would break metrics).

The annotation equivalent is `@Observed(name = "inventory.check")`. If you plan to add distributed tracing later, prefer the Observation API for new instrumentation — your metrics and spans will stay consistent.

---

## Exporting to Prometheus

Prometheus is the most common backend for Spring Boot metrics. It **scrapes** (pulls) metrics from your app on an interval.

Add the registry:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Expose the endpoint:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
```

Your app now serves metrics in Prometheus text format at `/actuator/prometheus`:

```
# HELP http_server_requests_seconds
# TYPE http_server_requests_seconds summary
http_server_requests_seconds_count{application="order-service",method="GET",status="200",uri="/api/orders/{id}"} 1523
http_server_requests_seconds_sum{application="order-service",method="GET",status="200",uri="/api/orders/{id}"} 48.21
```

Notice that Micrometer translates names to each backend's conventions: `http.server.requests` becomes `http_server_requests_seconds` for Prometheus. You name meters with dots, and the registry handles the rest.

A minimal Prometheus scrape config:

```yaml
scrape_configs:
  - job_name: order-service
    metrics_path: /actuator/prometheus
    scrape_interval: 15s
    static_configs:
      - targets: ['order-service:8080']
```

From there, Grafana connects to Prometheus to build dashboards and alerts. Other backends work the same way: swap in `micrometer-registry-datadog`, `micrometer-registry-cloudwatch2`, or `micrometer-registry-otlp` and configure credentials under `management.<backend>.metrics.export.*`.

---

## Percentiles, Histograms, and SLOs

Averages hide problems. If 99 requests take 50 ms and one takes 5 seconds, the average looks fine while a real user waited 5 seconds. Latency should be tracked with **percentiles** (p50, p95, p99).

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 100ms,300ms,1s
```

* **`percentiles-histogram`** — publishes histogram buckets so the backend can calculate percentiles *across all instances* (for Prometheus, with `histogram_quantile`). This is the right choice for multi-instance services.
* **`percentiles`** — computes percentiles inside the app. Cheaper for the backend, but they can't be aggregated across instances.
* **`slo`** — adds buckets at your service-level objective boundaries, so you can answer "what percent of requests finished under 300 ms?"

---

## Customizing and Filtering Meters

Use a `MeterFilter` to rename, tag, or drop meters globally:

```java
@Configuration
public class MetricsConfig {

    @Bean
    public MeterFilter denyActuatorRequests() {
        // Don't record metrics for scrapes of /actuator endpoints
        return MeterFilter.deny(id ->
                id.getName().equals("http.server.requests")
                        && String.valueOf(id.getTag("uri")).startsWith("/actuator"));
    }
}
```

You can also disable whole groups of meters by prefix:

```yaml
management:
  metrics:
    enable:
      jvm.buffer: false
```

---

## Securing the Metrics Endpoint

Metrics reveal internals: endpoint names, traffic patterns, dependency names, and versions. Don't expose them to the public internet.

* Serve Actuator on a separate **management port** that is only reachable inside your network:

```yaml
management:
  server:
    port: 9090
```

* Or protect `/actuator/**` with Spring Security, allowing only the Prometheus scraper or an internal role.
* Expose only the endpoints you need — avoid `include: "*"` in production.

---

## Best Practices

* **Name meters consistently** — use lowercase, dot-separated names (`orders.placed`, `payments.process`) and let Micrometer convert them per backend.
* **Keep tag cardinality low** — bounded values only; put IDs in logs or traces, not metric tags.
* **Use common tags** — at least `application`, plus environment or region when several deployments share a backend.
* **Measure the four golden signals** — latency, traffic, errors, and saturation. The built-in metrics cover most of them.
* **Prefer histograms for latency** — enable `percentiles-histogram` on key timers so percentiles aggregate correctly across instances.
* **Instrument business events** — technical metrics tell you the app is up; business metrics (orders, sign-ups, failed payments) tell you it is *working*.
* **Use the Observation API for new code** — one instrumentation, both metrics and traces.

---

## Common Pitfalls

* **Creating meters on every call** — registering a meter is a lookup, but building tags dynamically per request with unbounded values creates endless time series. Register meters once, or reuse a bounded set of tag values.
* **Gauging short-lived objects** — the weak reference gets collected and the gauge reports `NaN`.
* **Relying on averages** — use percentiles and SLO buckets to see tail latency.
* **Forgetting the AOP setup** — `@Timed` and `@Counted` silently do nothing without their aspects.
* **Exposing `/actuator/prometheus` publicly** — leaks internal details and invites scraping abuse.

---

## Common Interview Questions

**1. What is Micrometer, and why does Spring Boot use it?**

Micrometer is a vendor-neutral metrics instrumentation library, often called "SLF4J for metrics." You write instrumentation once against its API, and a backend-specific `MeterRegistry` exports the data to Prometheus, Datadog, CloudWatch, or another system. Spring Boot uses it so applications aren't locked into one monitoring vendor, and Actuator auto-configures it with built-in HTTP, JVM, and data source metrics.

**2. What is the difference between a Counter and a Gauge?**

A counter only increases and represents a count of events, such as orders placed or requests failed. The monitoring backend usually turns it into a rate. A gauge represents a current value that can go up or down, such as queue size or active connections, and is sampled when metrics are collected. Don't use a gauge for something you could count, and never decrement a counter.

**3. When would you use a Timer versus a Distribution Summary?**

A timer measures durations, such as method execution time or HTTP latency, and records count, total time, and max. A distribution summary records the distribution of non-time values, such as payload sizes or order amounts. Both can publish percentiles and histograms.

**4. What are tags, and what is the cardinality problem?**

Tags are key/value dimensions attached to a meter, such as `uri`, `method`, and `status`, that let you filter and aggregate metrics. Every unique combination of tag values creates a separate time series. Tagging with unbounded values like user IDs, order IDs, or raw URLs causes a cardinality explosion that consumes app memory and drives up backend storage and cost. Keep tag values bounded, and put identifiers in logs or traces instead.

**5. How do you expose metrics to Prometheus in Spring Boot?**

Add `spring-boot-starter-actuator` and `micrometer-registry-prometheus`, then include `prometheus` in `management.endpoints.web.exposure.include`. The app serves metrics in Prometheus text format at `/actuator/prometheus`, and Prometheus scrapes that endpoint on an interval. Prometheus is pull-based. Push-based backends, such as Datadog or OTLP, have the registry send metrics on a schedule instead.

**6. Why are averages a poor measure of latency, and what should you use instead?**

Averages hide tail latency. A few very slow requests barely move the average, but they are exactly what users notice. Use percentiles (p95, p99) and SLO buckets. In multi-instance services, enable `percentiles-histogram` so the backend can compute percentiles across all instances. Client-side `percentiles` are calculated per instance and can't be aggregated meaningfully.

**7. What is the Observation API, and how does it differ from using `MeterRegistry` directly?**

The Observation API, introduced with Micrometer 1.10 and Spring Boot 3, instruments a piece of code once and lets handlers produce both metrics and distributed traces from it. Low-cardinality key values become metric tags, while high-cardinality key values go only to traces. Using `MeterRegistry` directly produces metrics only. For new code, the Observation API keeps metrics and traces consistent.

**8. Why might `@Timed` not record anything?**

`@Timed` relies on `TimedAspect`, so you need AOP on the classpath and annotation support enabled (for example with `management.observations.annotations.enabled=true`, or by registering the aspect bean yourself). Because it is proxy-based, calling the annotated method from another method in the same class bypasses the proxy, and nothing is recorded. Private methods aren't intercepted either.

**9. How do you add the application name to every metric?**

Configure common tags with `management.metrics.tags.application=${spring.application.name}`, or register a `MeterRegistryCustomizer` bean that calls `registry.config().commonTags(...)`. Common tags are essential when several services or environments report to the same backend.

**10. Your Gauge reports `NaN`. What happened?**

Micrometer holds a weak reference to the object a gauge observes. If no other code holds a strong reference, the object is garbage collected and the gauge has nothing to read. Gauge a long-lived object, such as a Spring bean or a field on one, or use `registry.gauge(...)` with an object you keep a reference to.

**11. How would you stop Actuator endpoint requests from appearing in your HTTP metrics?**

Register a `MeterFilter` bean that denies `http.server.requests` meters whose `uri` tag starts with `/actuator`. `MeterFilter` can also rename meters, add tags, or cap the number of tag values.

**12. How do you secure the metrics endpoint?**

Expose only the endpoints you need, rather than `*`. Run Actuator on a separate management port (`management.server.port`) that is reachable only from the internal network, or protect `/actuator/**` with Spring Security so only the scraper or an internal role can access it. Metrics reveal endpoint names, traffic patterns, and dependency details, so they shouldn't be public.

**13. What are the four golden signals, and how does Micrometer cover them?**

Latency, traffic, errors, and saturation. `http.server.requests` provides latency and traffic, and its `status` and `outcome` tags provide errors. JVM memory, CPU, thread, and HikariCP connection pool metrics show saturation. All of these are available out of the box with Actuator.

---

## Conclusion

Micrometer gives Spring Boot a single, vendor-neutral way to measure what your application is doing. Add Actuator and you immediately get HTTP, JVM, connection pool, and cache metrics. Add counters, gauges, timers, and distribution summaries for your own business events, keep tag cardinality under control, and export everything to a backend like Prometheus for dashboards and alerts. With the Observation API, the same instrumentation also feeds distributed tracing, which makes Micrometer the natural first step into the observability phase of the Spring Boot roadmap.
