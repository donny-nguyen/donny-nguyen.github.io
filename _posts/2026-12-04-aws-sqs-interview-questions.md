# Common Interview Questions about Amazon SQS

Amazon Simple Queue Service (SQS) comes up often in backend, cloud, and system design interviews, because it is the default way to decouple services on AWS. Interviewers rarely stop at "what is SQS?". They want to know whether you understand at-least-once delivery, visibility timeouts, FIFO ordering, dead-letter queues, and how SQS behaves with Lambda. This guide groups the most common questions by topic, with concise answers you can build on.

---

## Fundamentals

### 1. What is Amazon SQS, and why would you use it?

SQS is a fully managed message queue. A producer sends messages to a queue, and one or more consumers receive and process them later. You use it to:

- **Decouple services**, so the producer does not depend on the consumer being available.
- **Level load**, so a traffic spike becomes a backlog instead of an outage.
- **Scale workers independently** with the competing consumers pattern.
- **Retry failed work** automatically, without writing your own retry infrastructure.

There are no servers or brokers to manage, and you pay per request.

### 2. Describe the lifecycle of a message in SQS.

1. A producer calls `SendMessage`. SQS stores the message redundantly across several Availability Zones.
2. A consumer calls `ReceiveMessage` and gets the message with a **receipt handle**.
3. The message becomes invisible to other consumers for the **visibility timeout**.
4. The consumer processes the message and calls `DeleteMessage` with the receipt handle.
5. If the consumer does not delete it in time, the message becomes visible again and is delivered again.

The key point: **receiving a message does not remove it**. Only an explicit delete does.

### 3. What are the main limits you should know?

| Setting | Value |
|---|---|
| Maximum message size | 1 MiB (raised from 256 KiB in August 2025) |
| Retention period | 1 minute to 14 days, default 4 days |
| Visibility timeout | 0 seconds to 12 hours, default 30 seconds |
| Long polling wait time | Up to 20 seconds |
| Delivery delay | Up to 15 minutes |
| Batch size | Up to 10 messages per send, receive, or delete call |
| FIFO deduplication window | 5 minutes |

Quotas such as in-flight message limits and FIFO throughput vary by queue type and Region, so mention that you would check the current quotas page before sizing a system.

### 4. How do you send a message larger than 1 MiB?

Store the payload in Amazon S3 and send a reference (the bucket and key) in the message. This is the **claim-check pattern**. The SQS Extended Client Library for Java and Python does it automatically.

---

## Standard vs. FIFO Queues

### 5. What is the difference between standard and FIFO queues?

| | Standard | FIFO |
|---|---|---|
| Throughput | Nearly unlimited | High, scales with message groups and varies by Region |
| Delivery | At-least-once, occasional duplicates | Exactly-once processing within the deduplication window |
| Ordering | Best-effort | Strict, within a message group |
| Name | Any | Must end in `.fifo` |

Use standard queues by default, and FIFO queues only when ordering or deduplication is a real business requirement. You cannot convert one type into the other.

### 6. What is a message group ID?

In a FIFO queue, the **message group ID** defines the unit of ordering. Messages with the same group ID are delivered strictly in order, one batch at a time. Messages in different groups can be processed in parallel. A good group ID is a business key such as a customer ID or an order ID.

A common follow-up: "What happens if every message uses the same group ID?" The answer is that you get global ordering but no parallelism, so only one consumer does useful work at a time.

### 7. How does deduplication work in FIFO queues?

SQS drops any message with a **deduplication ID** it has already accepted within the last 5 minutes. You can set the ID yourself, or enable **content-based deduplication**, which uses a SHA-256 hash of the message body. Deduplication protects against duplicate sends from producer retries. It does not protect against a consumer that processes a message and then fails to delete it.

### 8. Does FIFO "exactly-once" mean you never need idempotency?

No. FIFO queues prevent duplicate **sends** within the deduplication window, and they do not deliver a message to a second consumer while it is in flight. But if the visibility timeout expires before your consumer deletes the message, it is delivered again. Any side effect outside SQS, such as a database write or a payment API call, still needs an idempotent consumer.

### 9. What are fair queues?

Fair queues, introduced in 2025, are a feature of **standard** queues for multi-tenant workloads. When producers set a message group ID on a standard queue, SQS reduces delays caused by a "noisy neighbor", so a tenant that floods the queue does not hold back messages from quieter tenants. Unlike FIFO, fair queues do not guarantee ordering, and they keep the throughput of standard queues.

---

## Visibility Timeout and Polling

### 10. What is the visibility timeout, and how do you choose it?

It is the period after a message is received during which SQS hides it from other consumers. Set it longer than the time it normally takes to process one message (or one batch), with some margin.

- **Too short**: The message reappears while it is still being processed, and another consumer processes it again.
- **Too long**: When a consumer crashes, the message waits a long time before it is retried.

### 11. What do you do when processing time varies a lot?

Start with a moderate visibility timeout and call `ChangeMessageVisibility` periodically as a **heartbeat** while the job is still running. You can also use it to release a message early (set the timeout to 0) when the consumer knows it cannot process it.

### 12. What is the difference between short polling and long polling?

- **Short polling** queries a subset of SQS servers and returns immediately, often with no messages. It costs more and can miss messages on a single call.
- **Long polling** (`WaitTimeSeconds` up to 20) waits until at least one message is available or the wait time ends, and queries all servers.

Long polling is almost always the right choice, because it reduces empty responses, latency, and cost.

### 13. What is the difference between a delay queue and a visibility timeout?

A **delay** hides a message right after it is **sent**, before any consumer has seen it. A **visibility timeout** hides a message after it is **received**. Delay queues apply a delay to every new message, while message timers set a delay per message on standard queues.

---

## Failure Handling

### 14. What is a dead-letter queue, and how does it work?

A dead-letter queue (DLQ) is a separate queue that receives messages that could not be processed. You attach a **redrive policy** to the source queue with a `maxReceiveCount`. When a message has been received more than that many times without being deleted, SQS moves it to the DLQ.

A DLQ must be the same type as its source queue (FIFO for FIFO, standard for standard), and it should be in the same account and Region.

### 15. How do you handle a poison message?

A poison message is one that will never succeed, such as a malformed payload. Without a DLQ, it is retried until its retention period ends. In a FIFO queue it also blocks every message behind it in the same message group. The fix is a DLQ with a sensible `maxReceiveCount`, an alarm on the DLQ depth, and a process to inspect, fix, and **redrive** the messages back to the source queue with the console or the `StartMessageMoveTask` API.

### 16. How do you implement retries with backoff in SQS?

Retries are built in: a message that is not deleted comes back after its visibility timeout. To add exponential backoff, call `ChangeMessageVisibility` with a longer timeout on each failed attempt, based on the `ApproximateReceiveCount` attribute.

### 17. Why might a message be processed twice, and how do you protect against it?

Common causes:

- The consumer finished the work but crashed before calling `DeleteMessage`.
- The visibility timeout was shorter than the processing time.
- A producer retried a send that had actually succeeded.
- Standard queues can occasionally deliver a message more than once by design.

Protection: make consumers **idempotent**. Record processed message IDs or business keys (for example, a DynamoDB conditional write), use upserts instead of inserts, or pass an idempotency key to downstream APIs.

---

## SQS with AWS Lambda

### 18. How does Lambda consume messages from SQS?

Through an **event source mapping**. Lambda runs pollers that long-poll the queue, invoke your function with a batch of messages, and delete the batch when the function returns successfully. If the function throws an error, the messages become visible again after the visibility timeout.

### 19. What happens when one message in a batch fails?

By default, the whole batch is retried, including the messages that succeeded. Enable **`ReportBatchItemFailures`** on the event source mapping and return the IDs of only the failed messages. Lambda then deletes the successful ones and retries only the failures.

### 20. How should you configure the visibility timeout for a Lambda consumer?

AWS recommends setting the queue's visibility timeout to at least **six times** the function timeout. This leaves room for Lambda to retry a throttled or failed batch without the messages reappearing and being processed by another invocation at the same time.

### 21. How does Lambda scale with SQS, and how do you protect a downstream database?

Lambda adds pollers and concurrent invocations as the backlog grows. To protect a downstream system, set **maximum concurrency** on the event source mapping, which caps how many invocations the queue can drive. For workloads that need predictable low latency and high throughput, **provisioned mode** (2025) lets you reserve a minimum and maximum number of pollers. For FIFO queues, parallelism is also limited by the number of active message groups.

---

## Integration and Architecture

### 22. What is the difference between SQS, SNS, and EventBridge?

| | SQS | SNS | EventBridge |
|---|---|---|---|
| Model | Queue (point-to-point) | Topic (pub/sub, push) | Event bus (pub/sub with routing) |
| Consumers | Pull, one consumer per message | Every subscriber gets a copy | Rules route by event content |
| Storage | Holds messages up to 14 days | No storage, retries delivery | No storage, retries delivery, optional archive and replay |
| Typical use | Buffered background work | Fanout notifications | Routing events across services, SaaS, and accounts |

### 23. Explain the fanout pattern with SNS and SQS.

A producer publishes one message to an SNS topic. Several SQS queues subscribe to the topic, one per consuming service. Each service gets its own copy, its own retries, and its own DLQ, and a slow consumer does not affect the others. Enable **raw message delivery** to receive the original payload without the SNS envelope.

### 24. When would you choose Kafka or Kinesis instead of SQS?

Choose a log-based system such as Kafka or Kinesis when you need:

- **Replay**: Consumers can reread past events.
- **Many independent consumers** reading the same stream without separate queues.
- **Ordered streams at high volume** with partition keys.
- **Stream processing**, such as windowed aggregations.

Choose SQS when you need a simple work queue with per-message acknowledgment, automatic retries, DLQs, and no capacity planning.

### 25. When would you choose Amazon MQ instead of SQS?

When existing applications depend on standard messaging protocols and APIs such as AMQP, MQTT, STOMP, or JMS, or need broker features such as complex routing in RabbitMQ. Amazon MQ runs managed ActiveMQ or RabbitMQ brokers. SQS is simpler and scales further, but it uses its own AWS API.

### 26. How do you make sure a message is sent only if a database transaction commits?

Use the **Transactional Outbox pattern**. Write the business change and an outbox record in the same database transaction. A separate process (a poller or a Change Data Capture stream) reads the outbox and sends the message to SQS. This avoids both "the database committed but the message was lost" and "the message was sent but the transaction rolled back".

---

## Security, Monitoring, and Cost

### 27. How do you secure an SQS queue?

- **IAM policies** with least privilege: producers get `sqs:SendMessage`, consumers get `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:ChangeMessageVisibility`.
- **Queue policies** to allow SNS, EventBridge, S3, or other accounts to send, scoped with conditions such as `aws:SourceArn`.
- **Encryption at rest** with SSE-SQS or SSE-KMS.
- **Encryption in transit** by denying requests where `aws:SecureTransport` is false.
- **VPC endpoints** to reach SQS privately without the internet.
- **CloudTrail** to audit API calls.

### 28. Which metrics would you monitor, and what would you alarm on?

- `ApproximateAgeOfOldestMessage`: How far behind consumers are. This is usually the best alarm.
- `ApproximateNumberOfMessagesVisible`: The backlog waiting to be processed.
- `ApproximateNumberOfMessagesNotVisible`: Messages in flight. A steady climb can mean consumers are stuck.
- `NumberOfMessagesSent` and `NumberOfMessagesDeleted`: Throughput in and out.
- **DLQ depth**: Alarm as soon as it is greater than zero.

### 29. How do you autoscale workers on an SQS queue?

Scale on **backlog per worker**: the number of visible messages divided by the number of running workers, compared with how many messages one worker can handle within your latency target. Raw queue depth alone does not tell you whether you have enough workers. On Kubernetes, KEDA can scale pods on queue metrics. On ECS or EC2, use target tracking with a custom metric.

### 30. How is SQS priced, and how do you reduce cost?

You pay per API request, after a monthly free tier. Each 64 KB chunk of a payload counts as one request, so a 256 KB message costs four requests. FIFO requests cost more than standard requests. To reduce cost:

- Use **long polling** to avoid empty receives.
- **Batch** sends, receives, and deletes (up to 10 messages per call).
- Keep payloads small, and move large data to S3.

---

## System Design Scenarios

### 31. Design an order processing system with SQS.

A strong answer covers:

- The order service saves the order and publishes `OrderPlaced` with the outbox pattern.
- An SNS topic fans out to separate queues for payment, inventory, and email.
- The payment queue is FIFO with the order ID as the message group ID, so events for one order stay in order.
- Each consumer is idempotent, has a DLQ with an alarm, and uses `ReportBatchItemFailures` if it runs on Lambda.
- Workers autoscale on backlog, and the dashboard tracks the age of the oldest message.

### 32. A queue's backlog keeps growing. How do you troubleshoot it?

1. Check whether **traffic increased** (`NumberOfMessagesSent`) or **processing slowed down** (`NumberOfMessagesDeleted`, consumer latency).
2. Look for **errors and redeliveries**: rising `ApproximateReceiveCount`, a filling DLQ, or exceptions in consumer logs.
3. Check **consumer capacity**: worker count, Lambda throttles or maximum concurrency, and for FIFO queues, the number of active message groups.
4. Check **downstream dependencies**, such as a slow database or a rate-limited API.
5. Fix the bottleneck, scale consumers, and add an alarm on `ApproximateAgeOfOldestMessage` if it was missing.

### 33. How would you build a delayed job or scheduler with SQS?

For delays up to 15 minutes, use a **message timer** or a **delay queue**. For longer delays, a consumer can receive the message and push it back with a new delay or visibility timeout, but this gets messy. For real scheduling, use **Amazon EventBridge Scheduler** or Step Functions, which support one-time and recurring schedules far into the future, and use SQS as the target.

---

## Quick Tips for the Interview

- Say "**at-least-once**" and "**idempotent consumer**" early. Interviewers listen for them.
- Remember that **receiving is not deleting**, and the visibility timeout is how SQS retries.
- Explain FIFO ordering in terms of **message groups**, not the whole queue.
- Always add a **DLQ with an alarm** to your designs.
- Compare SQS with SNS, EventBridge, Kinesis, and Kafka by **delivery model and retention**, not by brand.
- Quote numbers carefully, and say that quotas change and vary by Region.

<em>Reference:</em>
* [What is Amazon Simple Queue Service - Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
* [Amazon SQS message quotas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)
* [High throughput for FIFO queues in Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/high-throughput-fifo.html)
* [Amazon SQS introduces fair queues for multi-tenant workloads](https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-sqs-introduces-fair)
* [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)

<em>Related Posts:</em> [Amazon Simple Queue Service](https://donny-nguyen.github.io/2024/09/28/aws-sqs.html), [Amazon SQS Learning Roadmap](https://donny-nguyen.github.io/2026/12/04/aws-sqs-learning-roadmap.html), [Event Driven Architecture: What a Software Engineer Should Know for a Technical Interview](https://donny-nguyen.github.io/2026/07/09/event-driven-architecture-interview.html)
