# Working with Amazon SQS in Spring Boot

Sooner or later, a service needs to hand off work without waiting for it to finish: send a confirmation email after an order is placed, resize an uploaded image, or notify the warehouse service that stock changed. **Amazon Simple Queue Service (SQS)** is AWS's fully managed message queue for exactly this kind of asynchronous, decoupled communication. In Spring Boot, the easiest way to use it is **Spring Cloud AWS**, which gives you an `SqsTemplate` for sending messages and an `@SqsListener` annotation for consuming them, with JSON conversion, concurrency, acknowledgement, and retries handled for you.

This article walks through a complete setup: dependencies, configuration, sending, receiving, FIFO queues, error handling with dead-letter queues, local development with LocalStack, and testing.

---

## Why Use a Queue?

* **Decoupling** — the producer doesn't need to know who processes the message, or whether the consumer is running right now.
* **Load leveling** — the queue absorbs traffic spikes, and consumers work through the backlog at a steady pace.
* **Resilience** — if a consumer crashes, the message stays in the queue and is delivered again.
* **Scaling** — add more consumer instances (competing consumers) to process messages faster.

If you are new to SQS itself, start with [Amazon SQS](https://donny-nguyen.github.io/2024/09/28/aws-sqs.html) and the [Amazon SQS Learning Roadmap](https://donny-nguyen.github.io/2026/12/04/aws-sqs-learning-roadmap.html). This article focuses on the Spring Boot side.

---

## SQS Concepts You Need for This Article

| Concept | What It Means for Your Code |
| --- | --- |
| **Standard queue** | Nearly unlimited throughput, **at-least-once** delivery, best-effort ordering. Your consumer must tolerate duplicates. |
| **FIFO queue** | Strict ordering within a **message group** and deduplication. The queue name must end with `.fifo`. |
| **Visibility timeout** | After a consumer receives a message, it's hidden from other consumers for this long. If it isn't deleted in time, it reappears. |
| **Delete (acknowledge)** | A message is only removed when the consumer deletes it. Spring Cloud AWS calls this **acknowledgement**. |
| **Long polling** | `ReceiveMessage` waits up to 20 seconds for messages, which cuts empty responses and cost. |
| **Dead-letter queue (DLQ)** | After `maxReceiveCount` failed attempts, SQS moves the message to a DLQ so it stops blocking the queue. |

---

## Choosing a Spring Cloud AWS Version

Spring Cloud AWS is a community project (`io.awspring.cloud`), and its major version follows Spring Boot:

| Spring Boot | Spring Cloud AWS |
| --- | --- |
| 4.0.x | 4.x |
| 3.x | 3.x |
| 2.x | 2.4.x (legacy, based on AWS SDK v1) |

Versions 3.x and 4.x are built on **AWS SDK for Java 2.x** and share the same `SqsTemplate` and `@SqsListener` API, so everything below applies to both. Check the [releases page](https://github.com/awspring/spring-cloud-aws/releases) for the latest patch version.

---

## Getting Started

Import the Spring Cloud AWS BOM and add the SQS starter:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>io.awspring.cloud</groupId>
            <artifactId>spring-cloud-aws-dependencies</artifactId>
            <version>4.0.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>io.awspring.cloud</groupId>
        <artifactId>spring-cloud-aws-starter-sqs</artifactId>
    </dependency>
</dependencies>
```

> **Spring Boot 4 note:** JSON conversion uses Jackson. If your app doesn't already pull it in through `spring-boot-starter-web` or `spring-boot-starter-webmvc`, add `spring-boot-starter-jackson`.

The starter auto-configures an `SqsAsyncClient`, an `SqsTemplate`, and the listener infrastructure that powers `@SqsListener`.

### Configuration

```yaml
spring:
  cloud:
    aws:
      region:
        static: us-east-1
      sqs:
        listener:
          max-concurrent-messages: 10
          max-messages-per-poll: 10
          poll-timeout: 20s
```

**Credentials** come from the standard AWS SDK credentials chain: environment variables, `~/.aws/credentials`, an SSO profile, or, best of all in production, an **IAM role** attached to the EC2 instance, ECS task, EKS pod, or Lambda function. Avoid putting access keys in `application.yml`.

The IAM role needs SQS permissions on the queues it uses:

```json
{
  "Effect": "Allow",
  "Action": [
    "sqs:SendMessage",
    "sqs:ReceiveMessage",
    "sqs:DeleteMessage",
    "sqs:ChangeMessageVisibility",
    "sqs:GetQueueUrl",
    "sqs:GetQueueAttributes"
  ],
  "Resource": "arn:aws:sqs:us-east-1:123456789012:order-events*"
}
```

---

## The Message Payload

Use a plain record. Spring Cloud AWS serializes it to JSON when sending and deserializes it when receiving.

```java
public record OrderPlacedEvent(
        String orderId,
        String customerId,
        BigDecimal total,
        Instant placedAt) {
}
```

---

## Sending Messages with SqsTemplate

`SqsTemplate` is auto-configured, so just inject it.

```java
@Service
public class OrderEventPublisher {

    private final SqsTemplate sqsTemplate;

    public OrderEventPublisher(SqsTemplate sqsTemplate) {
        this.sqsTemplate = sqsTemplate;
    }

    public void publish(OrderPlacedEvent event) {
        sqsTemplate.send("order-events", event);
    }
}
```

The queue can be referenced by **name**, **URL**, or **ARN**. Names are resolved to URLs once and cached.

For more control, use the fluent builder to add headers or a delay:

```java
sqsTemplate.send(to -> to
        .queue("order-events")
        .payload(event)
        .header("eventType", "ORDER_PLACED")
        .delaySeconds(10));
```

Headers become SQS **message attributes**, so consumers can read them without parsing the body.

### Async and Batch Sending

Every send method has an async variant that returns a `CompletableFuture`:

```java
sqsTemplate.sendAsync("order-events", event)
        .thenAccept(result -> log.info("Sent message {}", result.messageId()));
```

To send several messages in one request, use `sendMany`. SQS batches are limited to 10 messages per API call:

```java
List<Message<OrderPlacedEvent>> messages = events.stream()
        .map(e -> MessageBuilder.withPayload(e).build())
        .toList();

sqsTemplate.sendMany("order-events", messages);
```

Batching reduces the number of API calls, which lowers both latency and cost.

---

## Receiving Messages with @SqsListener

Annotate a method on any Spring bean, and Spring Cloud AWS starts a container that long-polls the queue:

```java
@Component
public class OrderEventListener {

    private static final Logger log = LoggerFactory.getLogger(OrderEventListener.class);

    private final EmailService emailService;

    public OrderEventListener(EmailService emailService) {
        this.emailService = emailService;
    }

    @SqsListener("order-events")
    public void onOrderPlaced(OrderPlacedEvent event) {
        log.info("Received order {}", event.orderId());
        emailService.sendConfirmation(event.customerId(), event.orderId());
    }
}
```

What happens behind the scenes:

1. The container polls the queue with long polling.
2. The JSON body is converted to the method parameter type (`OrderPlacedEvent`).
3. If the method **returns normally**, the message is **acknowledged** (deleted from the queue).
4. If the method **throws**, the message is **not** deleted. It becomes visible again after the visibility timeout and is redelivered.

That default behaviour is exactly what you want most of the time: failures are retried by SQS itself.

### Accessing Headers and Metadata

Add parameters for headers or the full Spring `Message`:

```java
@SqsListener("order-events")
public void onOrderPlaced(OrderPlacedEvent event,
                          @Header("eventType") String eventType,
                          MessageHeaders headers) {
    log.info("Type {} with headers {}", eventType, headers);
}
```

You can also receive `Message<OrderPlacedEvent>` to get the payload and headers together.

### Tuning Concurrency and Polling per Listener

Global defaults come from `spring.cloud.aws.sqs.listener.*`, but each listener can override them:

```java
@SqsListener(
        value = "image-resize-jobs",
        maxConcurrentMessages = "5",
        maxMessagesPerPoll = "5",
        pollTimeoutSeconds = "20",
        messageVisibilitySeconds = "120")
public void resize(ImageResizeJob job) {
    // slow, CPU-heavy work
}
```

| Attribute | Purpose |
| --- | --- |
| `maxConcurrentMessages` | Maximum messages processed in parallel by this listener (per app instance) |
| `maxMessagesPerPoll` | Messages requested per `ReceiveMessage` call (1 to 10) |
| `pollTimeoutSeconds` | Long-polling wait time (up to 20 seconds) |
| `messageVisibilitySeconds` | Visibility timeout applied to received messages; set it longer than your worst-case processing time |

Attribute values are strings, so they can use property placeholders such as `"${app.sqs.resize.concurrency}"`.

### Batch Listeners

If processing is cheaper in bulk, for example a single database insert for many events, accept a `List`:

```java
@SqsListener(value = "audit-events", maxMessagesPerPoll = "10")
public void onAuditEvents(List<AuditEvent> events) {
    auditRepository.saveAll(events.stream().map(AuditEntity::from).toList());
}
```

If the method throws, the whole batch is retried. Make sure the processing is idempotent, or use manual acknowledgement to acknowledge only the messages that succeeded.

---

## Acknowledgement Modes

Acknowledgement means deleting the message from the queue. Spring Cloud AWS supports three modes:

| Mode | Behaviour |
| --- | --- |
| `ON_SUCCESS` (default) | Delete when the listener completes without an exception |
| `ALWAYS` | Delete whether the listener succeeds or fails (no retries) |
| `MANUAL` | You decide when to delete by calling `acknowledge()` |

Manual acknowledgement is useful when you hand work off to another thread, or want to acknowledge some messages in a batch:

```java
@SqsListener(value = "payment-events", acknowledgementMode = "MANUAL")
public void onPayment(PaymentEvent event, Acknowledgement acknowledgement) {
    paymentService.record(event);
    acknowledgement.acknowledge();
}
```

If you never call `acknowledge()`, the message reappears after the visibility timeout.

### Extending the Visibility Timeout

For work that occasionally runs long, inject `Visibility` and extend the timeout before it expires, so another consumer doesn't pick up the same message:

```java
@SqsListener("video-transcode-jobs")
public void transcode(TranscodeJob job, Visibility visibility) {
    visibility.changeTo(600); // seconds
    transcoder.run(job);
}
```

---

## Error Handling, Retries, and Dead-Letter Queues

With the default `ON_SUCCESS` mode, an exception means "try again later." SQS keeps redelivering the message, and every delivery increments its **receive count**. Without a limit, a message that can never succeed (a **poison message**) is retried forever.

The fix lives on the queue, not in your code: configure a **redrive policy** with a dead-letter queue.

```json
{
  "deadLetterTargetArn": "arn:aws:sqs:us-east-1:123456789012:order-events-dlq",
  "maxReceiveCount": 5
}
```

After five failed attempts, SQS moves the message to `order-events-dlq`. Then:

* **Alarm on the DLQ** — create a CloudWatch alarm on `ApproximateNumberOfMessagesVisible` for the DLQ. Any message there needs a human.
* **Redrive** — after fixing the bug, use the SQS console's "Start DLQ redrive" (or the `StartMessageMoveTask` API) to move messages back to the source queue.

### Custom Error Handling

To log failures or report them centrally, register an `ErrorHandler` on the container factory:

```java
@Configuration
public class SqsConfig {

    private static final Logger log = LoggerFactory.getLogger(SqsConfig.class);

    @Bean
    public SqsMessageListenerContainerFactory<Object> defaultSqsListenerContainerFactory(
            SqsAsyncClient sqsAsyncClient) {
        return SqsMessageListenerContainerFactory.builder()
                .sqsAsyncClient(sqsAsyncClient)
                .configure(options -> options
                        .maxConcurrentMessages(10)
                        .acknowledgementMode(AcknowledgementMode.ON_SUCCESS))
                .errorHandler(new ErrorHandler<>() {
                    @Override
                    public void handle(Message<Object> message, Throwable t) {
                        log.error("Failed to process message {}", message.getHeaders().getId(), t);
                        throw new RuntimeException(t); // rethrow so the message is retried
                    }
                })
                .build();
    }
}
```

If the error handler **rethrows**, the message is not acknowledged and SQS retries it. If it **returns normally**, the message counts as handled and is deleted. Only swallow exceptions for errors that retrying can never fix, and log enough to investigate.

> **Transient vs. permanent errors:** a downstream timeout is worth retrying, so let SQS redeliver. A payload that fails validation will fail every time, so log it and let it go to the DLQ quickly (or acknowledge it and store it elsewhere) rather than burning retries.

---

## Idempotency: Handling Duplicates

Standard queues deliver **at least once**. A consumer can also receive the same message twice when processing outlasts the visibility timeout, or when the app crashes after processing but before acknowledging. Design every listener to be **idempotent**:

```java
@SqsListener("order-events")
@Transactional
public void onOrderPlaced(OrderPlacedEvent event) {
    if (processedEventRepository.existsById(event.orderId())) {
        return; // already handled, acknowledge and move on
    }
    fulfillmentService.start(event);
    processedEventRepository.save(new ProcessedEvent(event.orderId()));
}
```

Common techniques:

* Store processed message or business IDs in a table with a unique constraint.
* Use upserts (`INSERT ... ON CONFLICT DO NOTHING`) instead of blind inserts.
* Make state transitions conditional, for example "mark as shipped only if status is PAID."

---

## FIFO Queues

FIFO queues guarantee ordering **within a message group** and remove duplicates sent within a five-minute deduplication window. Pick the group ID carefully: it's the unit of ordering *and* of parallelism.

```java
public void publish(OrderStatusChanged event) {
    sqsTemplate.send(to -> to
            .queue("order-status.fifo")
            .payload(event)
            .messageGroupId(event.orderId())                  // ordering per order
            .messageDeduplicationId(event.eventId()));         // dedup per event
}
```

On the consumer side nothing changes:

```java
@SqsListener("order-status.fifo")
public void onStatusChanged(OrderStatusChanged event) {
    orderService.apply(event);
}
```

Spring Cloud AWS detects the `.fifo` suffix and processes messages from the **same group one at a time, in order**, while different groups are processed in parallel. If processing a message fails, later messages in that group wait until it succeeds or moves to the DLQ.

> **Group ID tip:** using a single constant group ID serializes the entire queue onto one consumer thread. Use a natural key, such as order ID, customer ID, or account ID, so you get ordering where it matters and parallelism everywhere else.

If the queue has **content-based deduplication** enabled, SQS hashes the message body and you can omit `messageDeduplicationId`.

---

## Receiving Messages Manually

`@SqsListener` covers most cases, but sometimes you want to pull messages on demand, for example from a scheduled job or an admin endpoint. `SqsTemplate` can receive too:

```java
Optional<Message<OrderPlacedEvent>> message = sqsTemplate.receive(from -> from
        .queue("order-events")
        .pollTimeout(Duration.ofSeconds(10)),
        OrderPlacedEvent.class);

message.ifPresent(m -> process(m.getPayload()));
```

Use `receiveMany` to fetch up to 10 messages at once. By default, the template acknowledges messages as soon as they are received, so they are deleted even if your processing later fails. Configure manual acknowledgement on the template if you need at-least-once semantics.

---

## Fan-Out with SNS and SQS

When several services must react to the same event, publish to an **SNS topic** and subscribe one SQS queue per service. Each service gets its own copy of every message and its own retries and DLQ. See [Amazon SNS](https://donny-nguyen.github.io/2026/02/14/aws-sns.html) for the topic side.

SNS wraps the original payload in a JSON envelope. Unwrap it with `@SnsNotificationMessage`:

```java
@SqsListener("inventory-order-events")
public void onOrderPlaced(@SnsNotificationMessage OrderPlacedEvent event) {
    inventoryService.reserve(event);
}
```

Alternatively, enable **raw message delivery** on the subscription, and SNS delivers the original body unchanged.

---

## Queue Creation: Infrastructure, Not Code

By default, Spring Cloud AWS can create a queue that doesn't exist when it first resolves the name. That's convenient locally, but in production a typo in a queue name silently creates a new, empty queue with default settings and no DLQ.

Create queues with infrastructure as code ([AWS CDK](https://donny-nguyen.github.io/2026/08/08/aws-cdk.html), [CloudFormation](https://donny-nguyen.github.io/2026/08/08/aws-cloudformation.html), or Terraform), and make the app fail fast instead:

```java
@Bean
public SqsTemplate sqsTemplate(SqsAsyncClient sqsAsyncClient) {
    return SqsTemplate.builder()
            .sqsAsyncClient(sqsAsyncClient)
            .configure(options -> options.queueNotFoundStrategy(QueueNotFoundStrategy.FAIL))
            .build();
}
```

The listener container factory has the same `queueNotFoundStrategy` option.

---

## Local Development with LocalStack

[LocalStack](https://www.localstack.cloud/) emulates SQS and other AWS services in a Docker container, so you can develop without an AWS account.

```yaml
# docker-compose.yml
services:
  localstack:
    image: localstack/localstack
    ports:
      - "4566:4566"
    environment:
      - SERVICES=sqs
```

Create a queue:

```bash
aws --endpoint-url=http://localhost:4566 sqs create-queue --queue-name order-events
```

Point the app at LocalStack in a `local` profile:

```yaml
# application-local.yml
spring:
  cloud:
    aws:
      region:
        static: us-east-1
      credentials:
        access-key: test
        secret-key: test
      sqs:
        endpoint: http://localhost:4566
```

The `test`/`test` credentials are dummy values that LocalStack accepts. Never commit real keys.

---

## Integration Testing with Testcontainers

Spin up LocalStack per test run and verify the full send-and-receive round trip:

```java
@SpringBootTest
@Testcontainers
class OrderEventFlowTest {

    @Container
    static LocalStackContainer localStack =
            new LocalStackContainer(DockerImageName.parse("localstack/localstack:4"))
                    .withServices(LocalStackContainer.Service.SQS);

    @DynamicPropertySource
    static void sqsProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.cloud.aws.sqs.endpoint", () -> localStack.getEndpoint().toString());
        registry.add("spring.cloud.aws.region.static", localStack::getRegion);
        registry.add("spring.cloud.aws.credentials.access-key", localStack::getAccessKey);
        registry.add("spring.cloud.aws.credentials.secret-key", localStack::getSecretKey);
    }

    @BeforeAll
    static void createQueue() throws Exception {
        localStack.execInContainer("awslocal", "sqs", "create-queue", "--queue-name", "order-events");
    }

    @Autowired
    OrderEventPublisher publisher;

    @MockitoBean
    EmailService emailService;

    @Test
    void sendsConfirmationEmailWhenOrderIsPlaced() {
        publisher.publish(new OrderPlacedEvent("o-1", "c-1", new BigDecimal("49.99"), Instant.now()));

        await().atMost(Duration.ofSeconds(10))
                .untilAsserted(() -> verify(emailService).sendConfirmation("c-1", "o-1"));
    }
}
```

Listeners run asynchronously, so use **Awaitility** to wait for the side effect instead of `Thread.sleep`. The `spring-cloud-aws-testcontainers` module also offers `@ServiceConnection` support for `LocalStackContainer`, which replaces the `@DynamicPropertySource` block.

For unit tests, call the listener method directly. It's a plain method on a plain bean.

---

## Monitoring

Watch these CloudWatch metrics for every queue:

| Metric | Why It Matters |
| --- | --- |
| `ApproximateNumberOfMessagesVisible` | Backlog size. Steady growth means consumers can't keep up. |
| `ApproximateAgeOfOldestMessage` | How stale the oldest message is. Often the best single alarm for a queue. |
| `ApproximateNumberOfMessagesNotVisible` | Messages in flight (received but not yet deleted). |
| `NumberOfMessagesSent` / `NumberOfMessagesDeleted` | Throughput in and out. |
| DLQ `ApproximateNumberOfMessagesVisible` | Should be zero. Alarm on anything above it. |

Add application-side metrics with [Micrometer](https://donny-nguyen.github.io/2026/11/29/metrics-with-micrometer.html), for example a timer around listener processing and a counter for failures by exception type. Backlog size is also a good signal for autoscaling consumers, for example with ECS Service Auto Scaling.

---

## Best Practices

* **Make consumers idempotent** — at-least-once delivery means duplicates will happen.
* **Always configure a DLQ** — with a sensible `maxReceiveCount` (3 to 5 is typical) and an alarm on it.
* **Set the visibility timeout above your worst-case processing time** — or extend it with `Visibility` for long jobs.
* **Use long polling** — a 20-second poll timeout reduces empty receives and cost.
* **Keep messages small** — SQS allows up to 1 MiB per message, but small payloads are cheaper and faster. Store large data in [S3](https://donny-nguyen.github.io/2024/09/17/aws-s3.html) and send a reference.
* **Use IAM roles, not access keys** — and grant least-privilege permissions per queue.
* **Create queues with infrastructure as code** — and use `QueueNotFoundStrategy.FAIL` in production.
* **Choose FIFO group IDs carefully** — per entity, not one constant for the whole queue.
* **Version your message schema** — add fields in a backward-compatible way, because producers and consumers deploy independently.

---

## Common Pitfalls

* **Swallowing exceptions in the listener** — the message is acknowledged and lost. Let exceptions propagate so SQS can retry.
* **Visibility timeout too short** — slow processing leads to the same message being handled twice, in parallel.
* **No DLQ** — a poison message is retried forever and wastes capacity.
* **Assuming order on a standard queue** — standard queues give best-effort ordering only. Use FIFO when order matters.
* **One FIFO group for everything** — throughput collapses to one message at a time.
* **Publishing inside a database transaction** — if the transaction rolls back after the message is sent, consumers act on data that doesn't exist. Publish after commit (for example with `@TransactionalEventListener(phase = AFTER_COMMIT)`) or use the transactional outbox pattern.
* **Hard-coding credentials** — use the default credentials chain and IAM roles.

---

## Common Interview Questions

**1. How do you integrate Amazon SQS with Spring Boot?**

Use Spring Cloud AWS. Add `spring-cloud-aws-starter-sqs`, configure the region, and rely on the default AWS credentials chain. The starter auto-configures an `SqsAsyncClient`, an `SqsTemplate` for sending and receiving, and the infrastructure behind `@SqsListener`, which turns a bean method into a long-polling queue consumer with automatic JSON conversion and acknowledgement.

**2. What happens when an `@SqsListener` method throws an exception?**

With the default `ON_SUCCESS` acknowledgement mode, the message is not deleted. It becomes visible again when the visibility timeout expires and is redelivered. Each delivery increases the receive count, and once it exceeds the redrive policy's `maxReceiveCount`, SQS moves the message to the dead-letter queue.

**3. What is the visibility timeout, and how do you choose it?**

It's the period after a message is received during which SQS hides it from other consumers. If the consumer doesn't delete the message in time, it reappears and can be processed again. Set it longer than the worst-case processing time, using `messageVisibilitySeconds` on the listener or the queue attribute, and extend it at runtime with `Visibility.changeTo(...)` for occasionally long jobs.

**4. What are the acknowledgement modes in Spring Cloud AWS?**

`ON_SUCCESS` deletes the message when the listener completes normally and is the default. `ALWAYS` deletes it whether processing succeeds or fails. `MANUAL` lets you inject an `Acknowledgement` parameter and call `acknowledge()` yourself, which is useful for asynchronous processing or partial batch success.

**5. How do you handle duplicate messages?**

Standard queues guarantee at-least-once delivery, and duplicates also happen when processing exceeds the visibility timeout. Make consumers idempotent: record processed message or business IDs with a unique constraint, use upserts, or apply conditional state transitions. FIFO queues add deduplication within a five-minute window, but idempotent consumers are still the safest design.

**6. What is a dead-letter queue, and why do you need one?**

A DLQ is a separate queue that receives messages that failed processing more than `maxReceiveCount` times. Without it, a poison message is retried indefinitely, wasting resources and, in FIFO queues, blocking its message group. Alarm on the DLQ's message count, fix the root cause, and then redrive the messages back to the source queue.

**7. How does Spring Cloud AWS process FIFO queues?**

It detects the `.fifo` suffix and processes messages from the same message group sequentially, in order, while processing different groups in parallel. On the producer side, you set `messageGroupId` and, unless content-based deduplication is enabled, `messageDeduplicationId` through the `SqsTemplate` builder.

**8. How do you control consumer concurrency?**

Use `maxConcurrentMessages` to cap how many messages a listener processes in parallel per instance, `maxMessagesPerPoll` to set how many messages each receive call requests (up to 10), and `pollTimeoutSeconds` for long polling. Set defaults with `spring.cloud.aws.sqs.listener.*` and override them per listener in the annotation. To scale further, run more application instances, because SQS distributes messages across competing consumers.

**9. Standard queue or FIFO queue?**

Use a standard queue when throughput matters more than order and consumers are idempotent, which covers most background jobs and notifications. Use a FIFO queue when the order of events for the same entity matters, such as status changes for an order or ledger updates for an account. FIFO has lower throughput limits, though high-throughput mode raises them significantly.

**10. How do you test SQS integration in Spring Boot?**

Run LocalStack with Testcontainers, point `spring.cloud.aws.sqs.endpoint` at the container, create the queue, then send a message and assert on the listener's side effect with Awaitility, since listeners run asynchronously. Unit-test listener logic by calling the method directly.

**11. How do you send a message reliably when it must match a database change?**

Sending the message inside a database transaction risks inconsistency: the transaction can roll back after the message is sent, or the send can fail after the commit. Use the transactional outbox pattern, writing the event to an outbox table in the same transaction and having a separate process publish it to SQS. For simpler cases, publish after commit with `@TransactionalEventListener(phase = AFTER_COMMIT)` and accept a small risk of losing the message.

**12. How do you consume SNS notifications from an SQS queue?**

Subscribe the queue to the SNS topic. SNS wraps the payload in a JSON envelope, so annotate the listener parameter with `@SnsNotificationMessage` to extract and convert the original message. Alternatively, enable raw message delivery on the subscription so the queue receives the original body.

---

## Conclusion

Spring Cloud AWS makes Amazon SQS feel native in Spring Boot. Send messages with `SqsTemplate`, consume them with `@SqsListener`, and let the framework handle JSON conversion, long polling, concurrency, and acknowledgement. The parts that need your attention are the ones SQS can't solve for you: idempotent consumers, a visibility timeout that matches your workload, a dead-letter queue with an alarm, and queues defined as infrastructure. Get those right, and queues become one of the simplest and most reliable ways to build event-driven services, the core of Phase 4 of the Spring Boot roadmap.
