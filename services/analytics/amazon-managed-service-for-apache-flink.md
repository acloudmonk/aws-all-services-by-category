# Amazon Managed Service for Apache Flink

[Analytics](README.md) · [Amazon Kinesis (Data Streams and Video Streams)](amazon-kinesis.md) · [Amazon Managed Streaming for Apache Kafka (MSK)](amazon-msk.md) · [AWS Glue](aws-glue.md)

Managed Service for Apache Flink runs stateful stream-processing applications. Applications own the event-time, state, and sink behavior needed to produce correct results. Choose a bounded streaming state model and predict how watermarks, checkpoints and late-event policy affect the result. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/managed-service-apache-flink/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/managed-service-apache-flink/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/managed-flink/latest/apiv2/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ka.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/managed-flink/latest/java/getting-started.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Event time and windows](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/) | Choose event time for timestamped business events. A watermark estimates event-time progress, while the app defines what to do with late records. |
| [State, checkpoint and recovery](https://docs.aws.amazon.com/managed-flink/latest/java/how-fault.html) | Review state backup and restoration. End-to-end effect on outputs depends on source and sink guarantees and the application’s retry design. |

### Count fulfillments by five-minute window

**Design exercise** using fictional inputs.

A fictional stream emits OrderFulfilled events at different ingestion delays. The app needs provisional totals plus an explicit plan for an event that arrives after its cutoff.

Use event timestamps, stable IDs and a bounded key and window. Choose a lateness policy and update or reconcile the aggregate by a stable window key. Keep the raw record for audit.

Waiting longer helps capture late events and delays final reports. A larger state window increases memory and checkpoint work.

Consider the window from 14:00 to 14:05 UTC. Compare an event stamped 14:04 that arrives at 14:06 before the watermark closes the window with one that arrives after closure. The first can contribute to the running window. Route the second to the chosen correction path and compare the revised aggregate with the raw events.

The fixture assigns a delayed event to its correct event-time window and the replay path can identify a duplicate action instead of double-counting it.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Window stalls or duplicated updates appear | Check source watermark progress and idle partitions, application logs and checkpoint state, task backpressure and the sink's key and replay behavior. | [AWS guidance](https://docs.aws.amazon.com/managed-flink/latest/java/monitoring.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon Managed Service for Apache Flink \| Amazon Web Services](https://www.youtube.com/watch?v=vI1GiMSHuxM) | Amazon Web Services | 2023-08 | Orient yourself to managed Flink applications. |
| [Welcome to Amazon Managed Service for Apache Flink learning series \| Amazon Web Services](https://www.youtube.com/watch?v=PUmRMf8vqrE) | Amazon Web Services | 2025-02 | Use this as an orientation to the AWS service learning series. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Managed Services for Apache Flink - Getting Started Series](https://www.youtube.com/watch?v=6PFupKFM8ys) | AWS Mastery Labs | 2025-06 | Follow an independent introduction to the managed application workflow. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review input identity, parallelism, application properties and checkpoint strategy. Coordinate connector changes with consistent state and sink updates. | [CloudFormation Managed Service for Apache Flink application](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kinesisanalyticsv2-application.html) |
| Terraform AWS provider | Review application code, checkpoint settings, log configuration and how the application resumes saved state. | [Terraform kinesisanalyticsv2_application](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kinesisanalyticsv2_application) |
| AWS CLI and SDK | Inspect the request and response for `describe-application`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-application](https://docs.aws.amazon.com/cli/latest/reference/kinesisanalyticsv2/describe-application.html) · [Boto3 kinesisanalyticsv2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/kinesisanalyticsv2.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Managed Service for Apache Flink application](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kinesisanalyticsv2-application.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope application permissions to approved streams, logs and sinks. Assign ownership for failed checkpoints, data freshness, state recovery and secure replay. [Flink security](https://docs.aws.amazon.com/managed-flink/latest/java/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Assign sample records to time windows. |
| 2 | Work through the example | Explain which late record needs reconciliation. |
| 3 | Check operational evidence | Compare failure evidence from input, state and sink. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html) for the service model and capabilities.
- [Event time and windows](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/) for the first design decision.
- [State, checkpoint and recovery](https://docs.aws.amazon.com/managed-flink/latest/java/how-fault.html) for the next workflow or operating concern.
