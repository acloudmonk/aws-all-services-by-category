# Amazon Simple Queue Service (SQS)

[Application Integration](README.md) · [Amazon EventBridge](amazon-eventbridge.md) · [Amazon SNS](amazon-sns.md) · [AWS Step Functions](aws-step-functions.md) · [AWS Lambda](../compute/aws-lambda.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon SQS buffers work until a consumer is ready. Learn to choose a standard or FIFO queue, set a visibility timeout, and design a consumer that can handle redelivery without starting the same checkout operation twice. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [SQS overview](https://aws.amazon.com/sqs/) · [Developer Guide](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) · [FAQ](https://aws.amazon.com/sqs/faqs/) | Review the queue model, queue types, and constraints. |
| [Getting started](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-getting-started.html) | Read the send, receive, and delete workflow. |
| [Pricing](https://aws.amazon.com/sqs/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sqs-service.html) | Review request volume, message payloads, retention, and the throughput and regional limits of the intended queue. |
| [API reference](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/APIReference/Welcome.html) · [CLI reference](https://docs.aws.amazon.com/cli/latest/reference/sqs/) | Review receive and delete semantics, batching, and changing visibility. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Standard and FIFO queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-queue-types.html) | Standard queues can deliver messages more than once and out of order. FIFO queues order within a message group and support send deduplication. A consumer can still receive a message again if it does not delete its receipt in time. |
| [Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) · [Long polling](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-short-and-long-polling.html) | A received message remains in the queue and becomes temporarily invisible. Delete it once the work or handoff is durable. Long polling reduces empty receives when messages are sparse. |
| [Dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) | The redrive policy isolates messages after the configured number of receives. Set retention so operators have time to investigate. Correct the cause before redriving and check that replayed work is safe. |
| [Lambda configuration](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html) · [Batch error handling](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) | Polling and processing have separate controls. Set visibility with the function timeout and batching window in mind, and use partial batch responses where appropriate so successfully handled records can be deleted. |
| [SQS metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) | Evaluate age of oldest message, visible backlog, and in-flight messages together. Approximate counts are operating signals when capacity or failures affect throughput. |

### Start fulfillment once per accepted order

**Design exercise** using fictional inputs.

EventBridge sends an `OrderAccepted` event for order `order-104` to a standard fulfillment queue. Independent orders do not require a shared order of delivery. A Lambda consumer validates the event and starts a Standard Step Functions workflow. It records the work identity and execution reference so a duplicate delivery can be reconciled, including a failure after the workflow starts but before the queue message is acknowledged.

| Time or condition | Expected behavior |
| --- | --- |
| At 10:00:00 a worker receives the message | A fictional 120-second visibility timeout starts. The Lambda worker has a 20-second timeout and no batching window in this example. The queued task is the handoff to Step Functions, whose fulfillment workflow can run longer. |
| At 10:00:05 the workflow starts and the worker loses its response | The message may become visible again around 10:02:00. A second attempt checks the stored order operation and resolves the workflow start using a stable execution identity and unchanged input. |
| A malformed event repeatedly fails validation | The consumer records a concise failure reason. The queue moves the event to its DLQ according to the configured receive count. Review the event schema before redrive. |

Set the visibility timeout long enough for the queue worker to do its job and short enough for a failed handoff to be retried within the operational target. Persist completion or the execution reference before considering the message handled. A stable workflow name helps during a concurrent retry, but the recovery path should reconcile the durable record and handle an already completed execution. [Lambda and SQS configuration](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html) · [StartExecution behavior](https://docs.aws.amazon.com/step-functions/latest/apireference/API_StartExecution.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A received order is seen twice | Compare the stable business event IDs and receive timestamps. Determine whether the producer sent twice, receipt visibility elapsed, or the worker failed after completing work. Check the recorded fulfillment reference. | [At-least-once delivery](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues-at-least-once-delivery.html) |
| Queue age rises with few completions | Compare visible and in-flight counts, Lambda concurrency, failure rates, and working time. Check throttling and how many records are retried because a batch failed. | [Lambda error handling](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) |
| A queue DLQ fills after a dependency failure | Check the source's receive limit, consumer logs, and representative rejected messages. Fix the failure and plan a bounded reprocessing rate. | [SQS DLQ redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS SQS Overview For Beginners](https://www.youtube.com/watch?v=CyYZ3adwboc) | Be A Better Dev | 2022-01 | Independent overview of queues, producers and consumers. |
| [AWS SQS \| SQS Architecture \| Visibility Timeout \| Dead Letter Queue \| Long Polling](https://www.youtube.com/watch?v=8IQU9BzJqAg) | Java Express | 2020-08 | Visibility, dead-letter queues and long-polling concepts. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS SQS FIFO Queues Overview and Demonstration](https://www.youtube.com/watch?v=cl_5dGGeTmY) | Be A Better Dev | 2023-04 | FIFO queues, message-group behavior and demonstration. |
| [Why did my Amazon SQS messages get sent to a dead-letter queue?](https://www.youtube.com/watch?v=ilqSaeQ_Ebc) | Amazon Web Services | 2025-06 | Diagnose why a message moved to a dead-letter queue. |
| [AWS SQS + Lambda Failures, Retries & Visibility Timeout \| Live Demo](https://www.youtube.com/watch?v=0xO1xzmAESE) | Dev By Shashank | 2026-01 | Trace Lambda failure, visibility expiry and queue retry. |
| [SQS partial batch response failure feature tutorial](https://www.youtube.com/watch?v=fq1r6AMjLA0) | Srce Cde | 2021-12 | Partial batch response for a Lambda consumer. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Messaging Masterclass: SQS Queues, DLQ, and Event Trigger Setup in Lambda](https://www.youtube.com/watch?v=a4B2Yj0LBM4) | codeonedigest | 2025-12 | Set up a queue, DLQ and Lambda event source in a full walkthrough. |
| [Dead-Letter Queues in .NET Explained with Amazon SQS](https://www.youtube.com/watch?v=ReW6V2DxQEI) | Milan Jovanović | 2025-09 | Independent dead-letter handling example for a .NET application. |
| [Event-Driven Architecture with AWS Services](https://aws.amazon.com/video/watch/39babe11395/) | Amazon Web Services | 2024-11 | Compare queue buffering with routing and fan-out in a service architecture. |
| [Back to Basics: Building Fan-Out Serverless Architectures Using SNS, SQS and Lambda](https://www.youtube.com/watch?v=CEj0yyubNgQ) | Amazon Web Services | 2024-08 | Follow one fan-out branch into a separate SQS queue and worker. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review `VisibilityTimeout`, `ReceiveMessageWaitTimeSeconds`, `MessageRetentionPeriod`, and `RedrivePolicy` together. Keep the source queue and its processing DLQ clearly named. If using Lambda, confirm the event source mapping's batch configuration and that the consumer returns the documented partial batch response when enabled. | [CloudFormation SQS Queue](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sqs-queue.html) · [Reporting batch item failures](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) |
| Terraform AWS provider | Review retention, visibility timeout, encryption and the dead-letter redrive policy. Confirm the expected queue name and FIFO settings. | [Terraform sqs_queue](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sqs_queue) |
| AWS CLI and SDK | Review queue attributes for visibility, retention and redrive. Keep application idempotency and retry history separate from queue metrics. | [CLI get-queue-attributes](https://docs.aws.amazon.com/cli/latest/reference/sqs/get-queue-attributes.html) · [Boto3 sqs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sqs.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation SQS Queue](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sqs-queue.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Grant producers permission to send only to intended queues and consumers permission to receive, change visibility, and delete only where needed. Restrict the DLQ and any redrive permissions. Define ownership for backlog alerts, concurrency limits, message recovery, and downstream capacity. Use a reference ID for an authorized lookup instead of putting sensitive checkout data in messages. [Security in SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace one receipt from enqueue through receive, visibility expiry, redelivery, and delete. |
| 2 | Work through the example | Explain when an ordering requirement would justify FIFO and how to choose a message group. |
| 3 | Check operational evidence | Diagnose the lost start response and distinguish an EventBridge target DLQ from the SQS processing DLQ. |

## Start-here bookmarks

- [Queue types](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-queue-types.html) for ordering and delivery trade-offs.
- [Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) for receipt behavior.
- [Lambda batch error handling](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) for safe batch retry design.
