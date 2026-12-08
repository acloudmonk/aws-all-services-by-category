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
| Invocation models | A synchronous caller waits for the response. An asynchronous invocation places the event in Lambda's queue. In an event source mapping, Lambda polls supported queues or streams, so retry and batching behavior depend on the source. | [Invoking Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-invocation.html) |
| Execution environment | Initialization can be reused between invocations. Durable application state belongs in external storage because a later invocation may use a new environment. | [Execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html) |
| Concurrency and failures | Reserved concurrency allocates and caps available concurrency for a function. Review throttling and retries together with the event source, including duplicate delivery and downstream limits. | [Understanding Lambda concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html) |

### Design example

An S3 upload event invokes a function that writes an index entry. Key the result by object identity and version so repeat delivery can be handled consistently. Design the notification filter so function outputs do not trigger the same workflow again.

## Development and troubleshooting tools

Separate a handler error, a timeout, and a throttle. Inspect the metrics and logs for the function version and verify the source-specific retry and failure destination settings. [Lambda monitoring and troubleshooting](https://docs.aws.amazon.com/lambda/latest/dg/lambda-monitoring.html)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [AWS Lambda Introduction](https://www.youtube.com/watch?v=iUIWG0h2D84) | Be A Better Dev | Independent explanation of events and function execution. |
| [AWS Lambda for Absolute Beginners](https://www.youtube.com/watch?v=QuMy8acc6eQ) | AWS with Jaymit | Independent walkthrough of the function model and console. |
| [Building event-driven applications with EventBridge](https://aws.amazon.com/video/watch/72d88daae62/) | Amazon Web Services | Broader context for routing events to consumers. |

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
