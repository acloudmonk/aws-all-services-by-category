# AWS Lambda

[Compute](README.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Serverless Application Model](aws-serverless-application-model.md)

Lambda runs application code in response to requests or events. Use a fictional report-upload event to compare invocation models, retry behavior, and concurrency controls. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/lambda/) · [User guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [FAQ](https://aws.amazon.com/lambda/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/lambda/pricing/) | For standard functions, estimate requests and billed duration at the chosen memory and architecture. Check optional configurations and charges for source, destination, and logging services. |
| [Endpoints and quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/lambda/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Execution environment | Initialization can be reused between invocations. Durable application state belongs in external storage because a later invocation may use a new environment. | [Execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html) |
| Concurrency and failures | Reserved concurrency allocates and caps available concurrency for a function. Review throttling and retries together with the event source, including duplicate delivery and downstream limits. | [Understanding Lambda concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html) |
| Invocation and retry boundary | A synchronous caller owns the retry decision. Lambda manages its asynchronous queue. Event source mappings poll queues or streams and apply source-specific batch and failure rules. | [AWS documentation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html) |
| Function limits and concurrency | Concurrency is the number of in-flight invocations. Estimate it from requests per second and average duration. Standard functions also have a configurable timeout constrained by service quotas. | [AWS documentation](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html) |

### Design example

The fictional reporting app from the S3 lesson saves confirmed uploads under the `reports/` prefix. A Lambda function writes a compact index entry for each uploaded version. Design the consumer for repeat delivery and for rapid uploads during a batch.

| Decision | Reasoning |
| --- | --- |
| Filter the input event | Filter for the source prefix and relevant object creation events. Keep metadata outputs in a different prefix or store so they do not re-enter the trigger. |
| Address repeat delivery | Use the input bucket, key, and version ID for reports in the versioning-enabled bucket. Write the index using a conditional or otherwise idempotent operation so processing the same notification twice has the same effect. If the index needs the newest report only, design for out-of-order events separately. |
| Size concurrency | At 40 events per second with mean processing time of 0.5 seconds, approximate steady concurrency is 20. Bursts, longer runtimes, and retries can increase it. Compare reserved concurrency and buffering behavior with the index store's accepted load. |
| Handle failure | If processing fails persistently, retain enough event identity to investigate and replay safely. For direct asynchronous invocation, review retry settings and failure destinations. If SQS is placed between S3 and Lambda, use the SQS event source rules and consider partial batch responses. |

A useful way to distinguish these patterns is to ask who controls the retry. In the direct design, Lambda handles the asynchronous invocation. When SQS buffers events, the event source mapping polls and acknowledges messages according to its processing result and queue configuration.

[S3 event delivery and ordering](https://aws.amazon.com/blogs/storage/manage-event-ordering-and-duplicate-events-with-amazon-s3-event-notifications/) · [Lambda retry behavior](https://docs.aws.amazon.com/lambda/latest/dg/invocation-retries.html) · [SQS error handling](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)

## Development and troubleshooting tools

Separate a handler error, a timeout, and a throttle. Inspect the metrics and logs for the function version and verify the source-specific retry and failure destination settings. [Lambda monitoring and troubleshooting](https://docs.aws.amazon.com/lambda/latest/dg/lambda-monitoring.html)

| Symptom | What to check | Reference |
| --- | --- | --- |
| Errors increase without throttles | Inspect the exception, timeout, and event payload in the function logs. Check the downstream request and the execution role to separate input errors from dependency or permission failures. | [Lambda monitoring and troubleshooting](https://docs.aws.amazon.com/lambda/latest/dg/lambda-monitoring.html) |
| Queue backlog grows after a failure | Compare consumer capacity, event source batch behavior, visibility timeout, and downstream latency. If a single bad message causes a whole batch to be returned, evaluate partial batch responses. | [SQS error handling](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) |

## Videos and training

### Foundations

| Topic | Video | Creator | What to watch for |
| --- | --- | --- | --- |
| Invocation overview | [AWS Lambda Introduction](https://www.youtube.com/watch?v=iUIWG0h2D84) | Be A Better Dev | Independent explanation of events and function execution. |
| Function walkthrough | [AWS Lambda for Absolute Beginners](https://www.youtube.com/watch?v=QuMy8acc6eQ) | AWS with Jaymit | Independent walkthrough of the function model and console. |

### Topic deep dives

| Topic | Video | Creator | What to watch for |
| --- | --- | --- | --- |
| Event-driven design | [Building event-driven applications with EventBridge](https://aws.amazon.com/video/watch/72d88daae62/) | Amazon Web Services | Broader context for routing events to consumers. |
| Idempotency | [Idempotency with Powertools for AWS Lambda](https://www.youtube.com/watch?v=v-A8iP0hSLQ) | Rahul Nath | See how a .NET function can safeguard side effects against duplicate processing. |
| Batch processing and retries | [Lambda SQS batch processing with Powertools](https://www.youtube.com/watch?v=vWYj6JwuiZ4) | Rahul Nath | Focus on how the consumer handles individual records and reports batch outcomes. |
| Concurrency | [AWS Lambda concurrency explained](https://www.youtube.com/watch?v=KHACnNKTefI) | James Eastham | Work through concurrency concepts and compare the controls used to reserve or pre-initialize capacity. |
| Observability | [Debug Lambda functions with CloudWatch Logs Live Tail](https://www.youtube.com/watch?v=g0i-Yu3XwdM) | AWS Developers | See how the log stream helps connect a failing request with function output. |
| VPC reachability | [Give a VPC-connected Lambda function internet access](https://www.youtube.com/watch?v=vANJzXzh6cU) | Amazon Web Services | Trace private-subnet egress and the NAT path for a public dependency. |
| Performance and cost | [AWS Lambda performance tuning](https://www.youtube.com/watch?v=j5URBon7YiU) | AWS Events | Use the tuning workflow to connect memory settings, execution time, and cost. |
| Releases | [Lambda versions, aliases, and canary deployment](https://www.youtube.com/watch?v=4SEXOJUmO9I) | AWS Tutorials | Review how a stable alias can direct traffic during a version rollout. |

### Project walkthrough

| Topic | Video | Creator | What to watch for |
| --- | --- | --- | --- |
| Report-upload workflow | [S3 file upload and Lambda trigger](https://www.youtube.com/watch?v=QpXcfxW_H4Q) | Cloud Guru | Use the walkthrough to trace an object upload to an invocation. Apply the guide's filtering and duplicate-delivery considerations to that flow. |

## DevOps and infrastructure as code

Review memory, timeout, runtime, and execution role settings. Connect event infrastructure in the same design and specify which function version receives traffic. [CloudFormation Lambda function](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-function.html)

## Security and enterprise architecture

Scope the function's execution role to required operations. Control who may invoke the function separately. Treat event payloads as inputs and avoid logging secrets or sensitive report content. [Lambda execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)

## Study plan

1. Trace a synchronous and asynchronous invocation.
2. Choose a strategy for duplicate notifications.
3. Explain how demand, duration, and retries affect concurrency and cost.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [FAQ](https://aws.amazon.com/lambda/faqs/)
- [Invoking Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-invocation.html) · [Pricing and cost reference](https://aws.amazon.com/lambda/pricing/)
