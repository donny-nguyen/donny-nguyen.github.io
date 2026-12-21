# Best Practices for Working with null in Java

Tony Hoare, who introduced the null reference in 1965, later called it his "billion-dollar mistake". In Java, `null` is behind the most common runtime failure of all: `NullPointerException` (NPE). You can't remove `null` from the language, but you can design code so it rarely causes harm.

This article covers practical rules for avoiding, handling, and communicating `null` in modern Java.

## 1. Understand What null Means

`null` means "this reference points to no object". It is not an empty string, zero, or an empty list. Calling a method on it throws an NPE:

```java
String name = null;
name.length(); // NullPointerException
```

Primitives (`int`, `boolean`, ...) can never be `null`. Wrapper types (`Integer`, `Boolean`, ...) can, which causes a classic trap:

```java
Integer count = null;
int total = count; // NPE: auto-unboxing calls count.intValue()
```

## 2. Don't Return null for Collections and Arrays

Return an empty collection instead. Callers can then iterate without a null check.

```java
// Bad
public List<Order> findOrders(String customerId) {
    if (noOrders) {
        return null;
    }
    return orders;
}

// Good
public List<Order> findOrders(String customerId) {
    if (noOrders) {
        return List.of();   // or Collections.emptyList()
    }
    return orders;
}
```

The same applies to `String` where an empty string is a valid "nothing", and to arrays (`new String[0]`).

## 3. Use Optional for Return Values That May Be Absent

`Optional<T>` makes "might not have a result" part of the method signature, so the compiler-visible contract forces callers to deal with it.

```java
public Optional<User> findByEmail(String email) {
    return Optional.ofNullable(repository.lookup(email));
}

String city = findByEmail("a@b.com")
        .map(User::getAddress)
        .map(Address::getCity)
        .orElse("Unknown");
```

Prefer these methods over `isPresent()` + `get()`:

| Method | Use when |
| --- | --- |
| `orElse(value)` | A cheap default exists |
| `orElseGet(supplier)` | The default is expensive to compute |
| `orElseThrow(...)` | Absence is an error |
| `map` / `flatMap` | Transforming the value if present |
| `ifPresent` / `ifPresentOrElse` | Running a side effect |

```java
// Avoid
if (opt.isPresent()) {
    use(opt.get());
}

// Prefer
opt.ifPresent(this::use);
```

See also [Optional](https://donny-nguyen.github.io/2024/12/19/java8-optional.html) and [Optional Chaining](https://donny-nguyen.github.io/2025/08/06/optional-chaining.html).

### Where Not to Use Optional

`Optional` was designed for **return types**. Avoid it for:

- **Fields**: it isn't `Serializable` and adds an extra object per field.
- **Method parameters**: callers must wrap values, and `null` can still be passed for the `Optional` itself. Use overloads instead.
- **Collection elements**: use an empty collection, or filter out the missing values.
- **Never return `null` from a method that returns `Optional`.** Return `Optional.empty()`.

## 4. Fail Fast: Validate Inputs at the Boundary

If a parameter must not be `null`, reject it immediately, so the error points at the real cause rather than at a later, unrelated line.

```java
import java.util.Objects;

public class Account {
    private final String id;

    public Account(String id) {
        this.id = Objects.requireNonNull(id, "id must not be null");
    }
}
```

`Objects.requireNonNull` throws an NPE with a clear message. In Spring and similar frameworks, `Assert.notNull(...)` or bean validation (`@NotNull`) serve the same purpose.

## 5. Compare Safely

Put the known non-null value on the left of `equals`, or use `Objects.equals`, which handles `null` on either side.

```java
// Throws NPE if input is null
input.equals("ADMIN");

// Safe
"ADMIN".equals(input);
Objects.equals(a, b);
```

Related helpers in `java.util.Objects`:

```java
Objects.requireNonNullElse(value, "default"); // Java 9+
Objects.hash(a, b, c);                        // null-safe hashCode
Objects.toString(obj, "n/a");                 // null-safe toString
Objects.isNull(x);  Objects.nonNull(x);       // handy in streams: filter(Objects::nonNull)
```

## 6. Use the Null Object Pattern

When "no behavior" is a legitimate case, replace `null` with an object that does nothing, so callers never need to check.

```java
public interface Logger {
    void log(String message);
}

public class NoOpLogger implements Logger {
    @Override
    public void log(String message) { /* intentionally empty */ }
}

Logger logger = config.isLoggingEnabled() ? new ConsoleLogger() : new NoOpLogger();
logger.log("started"); // no null check needed
```

## 7. Prefer Immutability and Constructor Initialization

Fields that are `final` and set in the constructor can't be left unassigned. Initialize collections eagerly rather than lazily:

```java
public class Cart {
    private final List<Item> items = new ArrayList<>(); // never null
}
```

Records make this even easier, and you can validate in the compact constructor:

```java
public record Customer(String id, String name) {
    public Customer {
        Objects.requireNonNull(id);
        Objects.requireNonNull(name);
    }
}
```

## 8. Be Careful with null in Collections and Streams

Collection types treat `null` differently, and some reject it outright:

| Type | null allowed? |
| --- | --- |
| `ArrayList`, `LinkedList` | Yes, elements |
| `HashMap` | One `null` key, many `null` values |
| `TreeMap` | No `null` keys (natural ordering) |
| `ConcurrentHashMap`, `Hashtable` | No `null` keys or values |
| `List.of`, `Set.of`, `Map.of` | No `null` at all (NPE) |

Filter missing values early in streams:

```java
List<String> names = users.stream()
        .map(User::getName)
        .filter(Objects::nonNull)
        .toList();
```

Also, `Map.get(key)` returning `null` is ambiguous: the key may be missing, or mapped to `null`. Use `getOrDefault` or `containsKey` when it matters.

## 9. Use Annotations and Tooling to Document Intent

Nullability annotations make the contract explicit and let IDEs and static analyzers catch violations before runtime.

```java
public @Nullable User findById(long id) { ... }
public void rename(@NonNull String newName) { ... }
```

Common choices are `org.jspecify.annotations` (`@Nullable`, `@NullMarked`, the emerging standard), Spring's `@Nullable`, and the Checker Framework. Tools such as NullAway, SpotBugs, and IntelliJ's inspections can enforce them in your build.

## 10. Never Catch NullPointerException

Catching an NPE hides a bug instead of fixing it.

```java
// Bad
try {
    process(order.getCustomer().getName());
} catch (NullPointerException e) {
    // swallowed
}
```

Fix the cause: validate input, return `Optional`, or guarantee non-null by design. Since Java 14, helpful NPE messages (for example `Cannot invoke "String.length()" because "name" is null`) pinpoint what was null, which makes debugging much easier.

## Quick Checklist

- Return empty collections, not `null`.
- Return `Optional<T>` when a single result may be absent; never use it for fields or parameters.
- Validate arguments with `Objects.requireNonNull` and fail fast.
- Call `equals` on the known non-null value, or use `Objects.equals`.
- Initialize fields eagerly and prefer `final` and immutability.
- Use the Null Object pattern when "do nothing" is a valid behavior.
- Beware unboxing `null` wrappers and `null` in `Map` and immutable collections.
- Annotate nullability and let static analysis enforce it.
- Don't catch `NullPointerException`; fix the cause.

## Summary

You can't eliminate `null`, but you can confine it. Make absence explicit in your types (`Optional`, empty collections, Null Object), reject bad input at the boundary, and let tooling check the rest. Code written this way rarely needs defensive `if (x != null)` checks scattered everywhere, and NPEs become rare surprises instead of a daily annoyance.
