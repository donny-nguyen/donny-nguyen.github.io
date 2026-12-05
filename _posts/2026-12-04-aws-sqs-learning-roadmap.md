# Amazon SQS Learning Roadmap

Amazon Simple Queue Service (SQS) looks simple: create a queue, send a message, receive it, delete it. That simplicity is real, but the details behind it, such as at-least-once delivery, visibility timeouts, FIFO message groups, dead-letter queues, and Lambda scaling, are where most production bugs come from. This roadmap breaks SQS into stages, so you can go from your first queue to designing and operating reliable queue-based systems on AWS. Follow the stages in order, and build a small project at each one.

## Stage 0: Prerequisites

SQS is a managed AWS service, so most of the prerequisites are about AWS itself.

- **A backend language**: Any language with an AWS SDK works. Java, Python (`boto3`), Node.js, Go, and .NET are the most common.
- **AWS basics**: Regions, accounts, the AWS Console, and the AWS CLI.
- **IAM**: Users, roles, policies, and the difference between identity-based and resource-based policies. Every SQS call is authorized by IAM.
- **HTTP and JSON**: SQS is an HTTPS API, and most messages carry JSON payloads.
- **Infrastructure as Code**: CloudFormation, AWS CDK, or Terraform, so your queues are reproducible.
- **Messaging vs. request/response**: Why services would communicate asynchronously through a queue instead of calling each other directly.

## Stage 1: Queue-Based Messaging Fundamentals

Before learning the SQS API, understand the problem a queue solves.

- **Decoupling**: The producer does not need to know who processes the work, or whether the consumer is up right now.
- **Load leveling**: A queue absorbs traffic spikes, so consumers can process work at a steady rate.
- **Point-to-point vs. publish/subscribe**: A queue delivers each message to one consumer. A topic (such as Amazon SNS) delivers a copy to every subscriber.
- **Competing consumers**: Several workers read from the same queue to share the load.
- **Queue vs. event log**: SQS removes a message once it is deleted. A log, such as Kafka or Kinesis, keeps records for a retention period so many consumers can read and replay them.
- **Delivery guarantees**: At-most-once, at-least-once, and exactly-once, and why at-least-once plus idempotent processing is the most common choice.

## Stage 2: SQS Core Concepts

This is the mental model everything else depends on. Take your time here.

- **Queue**: A named, regional resource identified by a queue URL and an ARN.
- **Message**: A body of up to 1 MiB (raised from 256 KiB in August 2025), plus optional message attributes and system attributes.
- **The message lifecycle**: A producer calls `SendMessage`, a consumer calls `ReceiveMessage`, processes the message, then calls `DeleteMessage`. SQS never deletes a message just because it was received.
- **Receipt handle**: The token returned with each received message. You need it to delete the message or change its visibility, and it changes each time the message is received.
- **Visibility timeout**: After a message is received, it is hidden from other consumers for this period (30 seconds by default, up to 12 hours). If it is not deleted in time, it becomes visible again and is delivered again.
- **Retention period**: How long an undeleted message stays in the queue, from 1 minute to 14 days (4 days by default).
- **Short polling vs. long polling**: Short polling returns immediately, often with an empty response. Long polling waits up to 20 seconds for messages, which reduces empty responses and cost.
- **Batching**: Send, receive, and delete up to 10 messages per call.
- **Delay queues and message timers**: Postpone delivery of new messages by up to 15 minutes, for the whole queue or per message.

**Practice**: Create a standard queue with the AWS CLI, send ten messages, receive them with long polling, and watch what happens when you receive a message and do not delete it before the visibility timeout expires.

## Stage 3: Standard Queues vs. FIFO Queues

Choosing the queue type is the first real design decision.

- **Standard queues**: Nearly unlimited throughput, at-least-once delivery, and best-effort ordering. Expect occasional duplicates and out-of-order messages.
- **FIFO queues**: Strict ordering and exactly-once processing within a deduplication window. The queue name must end in `.fifo`, and you cannot convert a queue from one type to the other.
- **Message group ID**: In a FIFO queue, ordering is guaranteed only within a message group. Messages in different groups can be processed in parallel.
- **Deduplication**: A FIFO queue drops a message with the same deduplication ID sent within a 5-minute window. You can pass the ID yourself or enable content-based deduplication, which hashes the body.
- **High throughput mode for FIFO**: Partitions the queue by message group ID. Throughput scales with the number of active message groups and varies by Region, so check the current quotas.
- **Fair queues**: A 2025 feature for standard queues. When you set a message group ID on a standard queue, SQS reduces "noisy neighbor" delays, so one busy tenant cannot hold back messages from the others.

**Practice**: Send orders for three customers to a FIFO queue, using the customer ID as the message group ID, and confirm that each customer's orders arrive in order while different customers are processed in parallel.

## Stage 4: Producers and Consumers with the SDK

Most production code uses an SDK or a framework, not the CLI.

- **Sending**: `SendMessage` and `SendMessageBatch`, message attributes, and handling partial batch failures in the batch response.
- **The consumer loop**: Long-poll, process, delete, and repeat. Delete only after the work has succeeded.
- **Extending visibility**: Call `ChangeMessageVisibility` as a heartbeat for long-running jobs, so a slow message is not delivered to a second worker.
- **Concurrency**: Running several pollers or threads per process, and scaling the number of worker instances.
- **Graceful shutdown**: Stop polling, finish in-flight messages, and let unfinished messages return to the queue.
- **Large payloads**: Store anything over 1 MiB in Amazon S3 and send a pointer, either yourself or with the SQS Extended Client Library (Java and Python).
- **Framework integrations**: Spring Cloud AWS (`SqsTemplate` and `@SqsListener`), and similar libraries in other ecosystems.

**Practice**: Build an order service that sends `OrderPlaced` messages and an email worker that consumes them. Run two worker instances, then kill one mid-processing and watch its message come back after the visibility timeout.

## Stage 5: Failure Handling and Dead-Letter Queues

A queue-based system is only as good as its failure handling.

- **Retries come for free**: A message that is not deleted is delivered again after its visibility timeout. That is SQS's built-in retry mechanism.
- **Dead-letter queue (DLQ)**: A separate queue that receives messages that failed too many times. The redrive policy on the source queue sets `maxReceiveCount`.
- **Poison messages**: Messages that will never succeed, such as malformed payloads. A DLQ stops them from being retried forever and blocking a FIFO message group.
- **DLQ redrive**: Move messages from a DLQ back to the source queue (or another queue) with the console or the `StartMessageMoveTask` API, after you fix the bug.
- **DLQ type rules**: The DLQ of a FIFO queue must also be FIFO, and the DLQ of a standard queue must be standard.
- **Backoff**: Increase the visibility timeout on each retry with `ChangeMessageVisibility` to implement exponential backoff.
- **Alarms**: Alert when the DLQ is not empty. A silent DLQ is a slow data-loss incident.

## Stage 6: Idempotency and Ordering

At-least-once delivery means your consumer will eventually see a duplicate.

- **Why duplicates happen**: A consumer finishes the work but crashes before deleting the message, the visibility timeout is too short, or a producer retries a send that actually succeeded.
- **Idempotent consumers**: Store processed message IDs or business keys (for example, in a DynamoDB table with a conditional write), or make the operation naturally idempotent.
- **Ordering on standard queues**: Do not rely on it. Use version numbers or timestamps in the payload if the order matters.
- **Ordering on FIFO queues**: Choose message group IDs carefully. One group gives strict global order but no parallelism. Too few groups limit throughput.
- **The Transactional Outbox pattern**: Save the business change and the message in one database transaction, then publish to SQS, so you never send a message for a change that was rolled back.

## Stage 7: SQS with AWS Lambda

Lambda is the most common SQS consumer, and it has its own rules.

- **Event source mapping**: Lambda polls the queue for you, invokes your function with a batch, and deletes the messages when the function succeeds.
- **Batch size and batching window**: Up to 10 messages per batch for FIFO queues, and up to 10,000 for standard queues when you set a batching window.
- **Partial batch responses**: Enable `ReportBatchItemFailures` and return only the failed message IDs, so one bad message does not make the whole batch retry.
- **Visibility timeout and function timeout**: Set the queue's visibility timeout to at least six times the function timeout, so messages are not redelivered while a batch is still being retried.
- **Scaling**: Lambda adds pollers as the queue grows. Use maximum concurrency to protect a downstream database, or provisioned mode (2025) for predictable, low-latency, high-throughput workloads.
- **FIFO and Lambda**: Lambda processes each message group in order, so throughput scales with the number of active groups.

**Practice**: Replace the email worker with a Lambda function, add a DLQ, and make one message fail on purpose. Confirm that only that message is retried and eventually lands in the DLQ.

## Stage 8: Integration Patterns

SQS rarely works alone. Learn how it fits with other AWS services.

- **Fanout with SNS and SQS**: Publish once to an SNS topic, and deliver a copy to several SQS queues, one per consumer. Enable raw message delivery to skip the SNS envelope.
- **EventBridge to SQS**: Route events by content with EventBridge rules, and buffer them in a queue for a slow consumer.
- **EventBridge Pipes**: Connect a queue to a target with optional filtering and enrichment, without writing glue code.
- **S3 event notifications**: Send object-created events to a queue for background processing.
- **Step Functions**: Use the callback pattern (`.waitForTaskToken`) to pause a workflow until a worker processes a queued task.
- **Request-response over queues**: Temporary queues and correlation IDs, and why this is usually a sign that a synchronous call would be simpler.
- **Work queues for containers**: Scaling ECS tasks or Kubernetes pods (for example, with KEDA) on queue depth.

## Stage 9: Security

Queues often carry sensitive business data, so lock them down.

- **IAM policies**: Grant only `sqs:SendMessage` to producers and only `sqs:ReceiveMessage`, `sqs:DeleteMessage`, and `sqs:ChangeMessageVisibility` to consumers.
- **Queue (resource) policies**: Allow SNS topics, EventBridge, S3, or other accounts to send to a queue, scoped with conditions such as `aws:SourceArn`.
- **Encryption at rest**: SSE-SQS (SQS-managed keys) or SSE-KMS (your own KMS keys, with extra cost and KMS permissions to manage).
- **Encryption in transit**: Enforce HTTPS with the `aws:SecureTransport` condition.
- **Private access**: Reach SQS from a VPC without the internet through an interface VPC endpoint (AWS PrivateLink).
- **Auditing**: AWS CloudTrail records SQS API calls.

## Stage 10: Monitoring, Performance, and Cost

Production SQS is as much an operations topic as a development topic.

- **Key CloudWatch metrics**: `ApproximateNumberOfMessagesVisible` (backlog), `ApproximateNumberOfMessagesNotVisible` (in flight), and `ApproximateAgeOfOldestMessage` (how far behind you are). Age is usually the best alarm.
- **Autoscaling on backlog**: Scale workers on backlog per instance, not on raw queue depth.
- **Quotas**: In-flight message limits, FIFO throughput limits per Region, and the 1 MiB message size limit.
- **Cost model**: You pay per request, and each 64 KB chunk of a payload counts as one request. Long polling and batching are the two biggest cost levers.
- **Tracing**: Propagate trace context in message attributes and use AWS X-Ray or OpenTelemetry to follow a request across the queue.
- **Testing locally**: LocalStack or ElasticMQ for local development, and Testcontainers for integration tests.

## Stage 11: Architecture and Interview Readiness

Be ready to explain and defend your SQS designs.

- **SQS vs. SNS vs. EventBridge**: A queue for buffered work, a topic for fanout, and an event bus for content-based routing.
- **SQS vs. Kinesis and Kafka**: SQS deletes messages after processing and scales per message. Kinesis and Kafka keep an ordered log that many consumers can replay.
- **SQS vs. Amazon MQ**: Amazon MQ runs ActiveMQ or RabbitMQ when you need standard protocols such as AMQP, MQTT, or JMS for existing applications.
- **Patterns to explain**: Load leveling, competing consumers, fanout, saga choreography with queues, and the outbox pattern.
- **Troubleshooting stories**: Be ready to talk through a growing backlog, messages processed twice, a FIFO group blocked by a poison message, and a Lambda consumer that throttled a database.
- **Capstone project**: Build an order pipeline with an SNS topic fanning out to several SQS queues, a FIFO queue for per-customer ordering, Lambda and container consumers, DLQs with alarms and redrive, idempotent processing, and a CloudWatch dashboard.

## Suggested Learning Order at a Glance

| Stage | Focus | Outcome |
|---|---|---|
| 0-1 | Prerequisites and messaging basics | You know why queues exist |
| 2-3 | Core concepts and queue types | You can explain visibility timeout, polling, standard vs. FIFO |
| 4 | Producers and consumers | You can build reliable workers with the SDK |
| 5-6 | Failure handling and idempotency | Duplicates and failures do no harm |
| 7 | Lambda integration | You can run serverless consumers safely |
| 8 | Integration patterns | You can combine SQS with SNS, EventBridge, and Step Functions |
| 9-10 | Security, monitoring, and cost | You can run SQS in production |
| 11 | Architecture and interviews | You can design queue-based systems and explain your choices |

## Conclusion

SQS rewards attention to a few small ideas. Most production problems come from a weak grasp of Stage 2, Stage 5, and Stage 6: visibility timeouts, dead-letter queues, and idempotent consumers. Master those first, then layer on FIFO ordering, Lambda scaling, integration patterns, and operations. Build something small at each stage, break it on purpose, and watch how the queue behaves. That hands-on experience is what turns SQS from "just a queue" into a tool you can trust.

<em>Reference:</em>
* [What is Amazon Simple Queue Service - Amazon SQS Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
* [Amazon SQS message quotas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html)
* [High throughput for FIFO queues in Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/high-throughput-fifo.html)
* [Amazon SQS increases maximum message payload size to 1 MiB](https://aws.amazon.com/about-aws/whats-new/2025/08/amazon-sqs-max-payload-size-1mib)
* [Amazon SQS introduces fair queues for multi-tenant workloads](https://aws.amazon.com/about-aws/whats-new/2025/07/amazon-sqs-introduces-fair)
* [Low-latency, high-throughput SQS event processing with AWS Lambda provisioned mode](https://aws.amazon.com/blogs/compute/low-latency-high-throughput-sqs-event-processing-with-aws-lambda-provisioned-mode/)

<em>Related Posts:</em> [Amazon Simple Queue Service](https://donny-nguyen.github.io/2024/09/28/aws-sqs.html), [Common Interview Questions about Amazon SQS](https://donny-nguyen.github.io/2026/12/04/aws-sqs-interview-questions.html), [Apache Kafka Learning Roadmap](https://donny-nguyen.github.io/2026/11/03/kafka-learning-roadmap.html)
