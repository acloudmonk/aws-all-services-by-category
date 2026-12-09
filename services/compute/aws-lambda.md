# AWS Lambda

[Compute](README.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Serverless Application Model](aws-serverless-application-model.md)

Lambda runs application code in response to requests or events. Use a fictional report-upload event to compare invocation models, retry behavior, and concurrency controls. References reviewed December 9, 2026.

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
| Durable execution | Use checkpoints and replay for multi-step work that needs to resume. Keep external effects inside the durable step model and plan for retries or possible repeat effects. | [Lambda durable functions](https://docs.aws.amazon.com/lambda/latest/dg/durable-functions.html) |
| Cold-start tuning | Evaluate initialization time and steady-state duration separately. Check supported runtimes and the safety of restored initialization state before choosing SnapStart. | [Lambda SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html) |

### Design example

**Verification** Design exercise.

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Errors increase without throttles | Inspect the exception, timeout, and event payload in the function logs. Check the downstream request and the execution role to separate input errors from dependency or permission failures. | [Lambda monitoring and troubleshooting](https://docs.aws.amazon.com/lambda/latest/dg/lambda-monitoring.html) |
| Queue backlog grows after a failure | Compare consumer capacity, event source batch behavior, visibility timeout, and downstream latency. If a single bad message causes a whole batch to be returned, evaluate partial batch responses. | [SQS error handling](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) |
| A successful batch is partly processed again | Check whether the event source mapping and handler both support partial batch responses. Compare message identifiers to see which records are retried. | [Handling SQS errors with Lambda](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Lambda Introduction](https://www.youtube.com/watch?v=iUIWG0h2D84) | Be A Better Dev | 2020-02 | **Invocation overview.** Independent explanation of events and function execution. |
| [AWS Lambda for Absolute Beginners (2026) \| Create Your First Lambda Function](https://www.youtube.com/watch?v=QuMy8acc6eQ) | AWS with Jaymit | 2026-06 | **Function walkthrough.** Independent walkthrough of the function model and console. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Building Event-Driven Applications with EventBridge](https://aws.amazon.com/video/watch/72d88daae62/) | Amazon Web Services | 2024-11 | **Event-driven design.** Broader context for routing events to consumers. |
| [IDEMPOTENCY - Powertools for AWS Lambda \| .NET ON AWS \| Serverless \| Amazon](https://www.youtube.com/watch?v=v-A8iP0hSLQ) | Rahul Nath | 2023-12 | **Idempotency.** See how a .NET function can safeguard side effects against duplicate processing. |
| [AWS Lambda BATCH Processing From SQS \| Powertools for AWS Lambda \| .NET ON AWS \| Serverless \| Amazon](https://www.youtube.com/watch?v=vWYj6JwuiZ4) | Rahul Nath | 2023-12 | **Batch processing and retries.** Focus on how the consumer handles individual records and reports batch outcomes. |
| [AWS Lambda Concurrency Explained](https://www.youtube.com/watch?v=KHACnNKTefI) | James Eastham | 2023-01 | **Concurrency.** Work through concurrency concepts and compare the controls used to reserve or pre-initialize capacity. |
| [Debugging Lambda Functions in Console with CloudWatch Logs Live Tail](https://www.youtube.com/watch?v=g0i-Yu3XwdM) | AWS Developers | 2024-10 | **Observability.** See how the log stream helps connect a failing request with function output. |
| [How do I provide internet access to a Lambda function that’s connected to an Amazon VPC?](https://www.youtube.com/watch?v=vANJzXzh6cU) | Amazon Web Services | 2023-10 | **VPC reachability.** Trace private-subnet egress and the NAT path for a public dependency. |
| [AWS Lambda Performance Tuning \| Serverless Office Hours](https://www.youtube.com/watch?v=j5URBon7YiU) | AWS Events | 2026-04 | **Performance and cost.** Use the tuning workflow to connect memory settings, execution time, and cost. |
| [Lambda Versions and Aliases Explained with Demo \| Canary Deployment](https://www.youtube.com/watch?v=4SEXOJUmO9I) | AWS Tutorials | 2023-10 | **Releases.** Review how a stable alias can direct traffic during a version rollout. |
| [AWS re:Invent 2025 - [NEW LAUNCH] Deep Dive on AWS Lambda durable functions (CNS380)](https://www.youtube.com/watch?v=XJ80NBOwsow) | AWS Events | 2025-12 | Understand checkpoints and replay in durable functions. Identify the code that must tolerate re-execution before choosing the workflow model. |
| [AWS Lambda SnapStart for Java Applications](https://www.youtube.com/watch?v=2m-lNBDpvKk) | James Eastham | 2022-11 | Use an independent Java walkthrough to compare initialization, snapshot restoration and safeguards for initialization state. Check current SnapStart runtime support. |

### Project walkthrough

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS S3 File Upload + Lambda Trigger \| Step by Step Guide](https://www.youtube.com/watch?v=QpXcfxW_H4Q) | Cloud Guru | 2024-12 | **Report-upload workflow.** Use the walkthrough to trace an object upload to an invocation. Apply the guide's filtering and duplicate-delivery considerations to that flow. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review memory, timeout, runtime, and execution role settings. Connect event infrastructure in the same design and specify which function version receives traffic. | [CloudFormation Lambda function](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-function.html) · [CloudFormation Lambda EventSourceMapping](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lambda-eventsourcemapping.html) |
| Terraform AWS provider | Review event source, batching, filtering and failure options independently of the function and its permissions. | [Terraform lambda_event_source_mapping](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lambda_event_source_mapping) |
| AWS CLI and SDK | Read mapping state and configuration. Compare source queue or stream metrics with invocation, errors and throttles before changing concurrency. | [CLI list-event-source-mappings](https://docs.aws.amazon.com/cli/latest/reference/lambda/list-event-source-mappings.html) · [Boto3 lambda](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/lambda.html) |
| CI/CD or operational review | Review a fictional alias rollout with duplicate and failed batches. Require a defined alarm or rollback signal and test the previous version with identical event fixtures. | [Gradual deployments with SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/automating-updates-to-serverless-apps.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Invocation authority, workload identity and event data | Scope the function's execution role to required operations. Control who may invoke the function separately. Treat event payloads as inputs and avoid logging secrets or sensitive report content. [Lambda execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Trace a synchronous and asynchronous invocation. | Show who waits for a response and who owns retries in each path. |
| 2 | Choose a strategy for duplicate notifications. | Define a stable deduplication key and what the handler does on a repeat event. |
| 3 | Explain how demand, duration, and retries affect concurrency and cost. | Relate duration, retry behavior and concurrent demand to throttling and cost. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [FAQ](https://aws.amazon.com/lambda/faqs/)
- [Invoking Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-invocation.html) · [Pricing and cost reference](https://aws.amazon.com/lambda/pricing/)
