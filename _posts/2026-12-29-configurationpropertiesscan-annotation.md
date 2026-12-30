# ConfigurationPropertiesScan Annotation

Most applications have settings that change between environments: URLs, timeouts, credentials, feature flags. Spring Boot lets you bind these settings to type-safe Java objects with `@ConfigurationProperties`. But annotating a class is not enough on its own: Spring also has to **register** it as a bean. `@ConfigurationPropertiesScan` does that for you by finding every `@ConfigurationProperties` class in the packages you choose.

The annotation belongs to **Spring Boot** (not the core Spring Framework), lives in `org.springframework.boot.context.properties`, and has been available since Spring Boot 2.2.

---

## The Problem It Solves

Suppose you have these settings:

```yaml
# application.yml
payment:
  base-url: https://api.payment.example.com
  timeout: 5s
  max-retries: 3
```

and a class to hold them:

```java
package com.example.shop.payment;

import java.net.URI;
import java.time.Duration;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "payment")
public record PaymentProperties(URI baseUrl, Duration timeout, int maxRetries) {
}
```

If you inject `PaymentProperties` into a service now, the application fails to start because no such bean exists. `@ConfigurationProperties` only describes **how to bind** values. It does not register the class.

---

## Using @ConfigurationPropertiesScan

Add the annotation to your main class (or any `@Configuration` class):

```java
package com.example.shop;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.properties.ConfigurationPropertiesScan;

@SpringBootApplication
@ConfigurationPropertiesScan
public class ShopApplication {
    public static void main(String[] args) {
        SpringApplication.run(ShopApplication.class, args);
    }
}
```

With no arguments, it scans the package of the annotated class and all its sub-packages, so `com.example.shop.payment.PaymentProperties` is found. You can now inject it like any other bean:

```java
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final PaymentProperties properties;

    public PaymentService(PaymentProperties properties) {
        this.properties = properties;
    }

    public void pay() {
        System.out.println("Calling " + properties.baseUrl()
                + " with timeout " + properties.timeout());
    }
}
```

Note that `@SpringBootApplication` does **not** include `@ConfigurationPropertiesScan`. You have to add it yourself.

---

## Choosing Which Packages to Scan

You can point the scan at specific packages:

```java
@ConfigurationPropertiesScan("com.example.shop.config")
```

```java
@ConfigurationPropertiesScan(basePackages = {
        "com.example.shop.config",
        "com.example.common.config"
})
```

Or use marker classes, which is safer when packages are renamed:

```java
@ConfigurationPropertiesScan(basePackageClasses = PaymentProperties.class)
```

| Attribute | Purpose |
| --- | --- |
| `value` | Shorthand for `basePackages`. |
| `basePackages` | Package names to scan. |
| `basePackageClasses` | Scans the package of each listed class. |

When you specify any of these, they **replace** the default. The package of the annotated class is no longer scanned unless you include it.

---

## Ways to Register a Properties Class

`@ConfigurationPropertiesScan` is one of three common options.

**1. Scanning** finds classes automatically:

```java
@ConfigurationPropertiesScan
```

**2. `@EnableConfigurationProperties`** lists classes explicitly:

```java
@Configuration
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentConfig {
}
```

**3. `@Component`** lets regular component scanning pick the class up. This only works with setter-based (JavaBean) binding, so the class needs getters and setters:

```java
@Component
@ConfigurationProperties(prefix = "payment")
public class PaymentSettings {

    private int maxRetries;

    public int getMaxRetries() {
        return maxRetries;
    }

    public void setMaxRetries(int maxRetries) {
        this.maxRetries = maxRetries;
    }
}
```

| Approach | Best For | Constructor Binding (records) |
| --- | --- | --- |
| `@ConfigurationPropertiesScan` | Application code with several properties classes | Yes |
| `@EnableConfigurationProperties` | Libraries, auto-configuration, focused tests | Yes |
| `@Component` | Simple, mutable settings classes | No |

---

## Validation and Default Values

Scanned properties classes work with validation and defaults. Add `spring-boot-starter-validation`, then annotate the class with `@Validated`:

```java
import java.net.URI;
import java.time.Duration;

import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties(prefix = "payment")
public record PaymentProperties(
        @NotNull URI baseUrl,
        @DefaultValue("5s") Duration timeout,
        @DefaultValue("3") @Min(0) @Max(10) int maxRetries) {
}
```

If `payment.base-url` is missing or `payment.max-retries` is out of range, the application fails at startup with a clear message, instead of failing later while handling a request.

---

## Common Pitfalls

* **The class is outside the scanned packages.** The bean is never registered and injection fails. Check the package structure or set `basePackages`.
* **`@Component` on a record.** Spring treats it as a regular component and tries to autowire its constructor parameters as beans, not bind them from properties. Remove `@Component` and use scanning.
* **Injecting other beans into a properties record.** With constructor binding, the constructor parameters come from configuration only. Keep properties classes as plain data holders.
* **Libraries and auto-configuration.** Don't rely on scanning in a reusable library. Use `@EnableConfigurationProperties` so that registration is explicit and can be made conditional.
* **More than one constructor.** When a class has several constructors, mark the one to bind with `@ConstructorBinding` (from `org.springframework.boot.context.properties.bind` in Spring Boot 3 and later).

---

## Summary

* `@ConfigurationProperties` defines how configuration is bound to a class.
* `@ConfigurationPropertiesScan` finds those classes and registers them as beans.
* By default it scans the package of the annotated class and its sub-packages.
* It is not part of `@SpringBootApplication`, so add it explicitly.
* For libraries and focused tests, prefer `@EnableConfigurationProperties`.

For more information, see the Spring Boot reference documentation on [type-safe configuration properties](https://docs.spring.io/spring-boot/reference/features/external-config.html).
