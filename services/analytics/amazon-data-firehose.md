# Amazon Data Firehose

[Analytics](README.md) · [AWS Glue](aws-glue.md) · [Amazon Kinesis (Data Streams and Video Streams)](amazon-kinesis.md) · [Amazon S3](../storage/amazon-s3.md)

Data Firehose buffers and delivers records to configured destinations. Producers and consumers still need an end-to-end plan for late, rejected, or duplicate data. Design buffered delivery to a supported destination and distinguish transformation, partition-routing, and delivery failures. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/firehose/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/firehose/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/firehose/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/fh.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/firehose/latest/dev/basic-create.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Source delivery and buffering](https://docs.aws.amazon.com/firehose/latest/dev/basic-deliver.html) | Identify the source and destination, buffering options, retry behavior and error handling. Measure the time between intake and visible destination data. |
| [Dynamic partitioning and format](https://docs.aws.amazon.com/firehose/latest/dev/dynamic-partitioning.html) | For supported S3 delivery, partition on useful keys and evaluate the number of active partitions. Review schema and transformation limits before choosing structured or columnar output. |

### Land checkout events in S3

**Design exercise** using fictional inputs.

A fictional producer publishes checkout events carrying stable event IDs. The analytics team needs raw S3 data grouped by event date with a visible repair path for invalid records.

Choose an S3 destination with date-based delivery prefixes and document a separate error path. Preserve event ID, original timestamps, and schema version. Let Glue reconcile new and replayed input.

Larger buffers and coarser partitions can reduce small objects and increase latency. Fine-grained partitions may create more active buffers and operational load.

Use the raw UTC event date from each decoded record for the daily prefix. Ordinary time-based S3 prefixes describe delivery time. A record accepted just after midnight can still belong to the previous event day. Compare the extracted date with the ingestion timestamp and sample both the normal and error paths.

Two events for the same day land in the same conceptual prefix. A malformed date goes to the selected error output and can be reviewed independently.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Expected records are absent from a partition | Check delivery delay, extracted key or transformation result, destination permissions, service metrics and the error prefix. Separate accepted input from successful delivery. | [AWS guidance](https://docs.aws.amazon.com/firehose/latest/dev/monitoring-with-cloudwatch-metrics.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

Older videos use the former Kinesis Data Firehose name. Confirm current delivery behavior and limits in the Amazon Data Firehose guide.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon Kinesis Firehose](https://www.youtube.com/watch?v=8L3lLSPPxpY) | Amazon Web Services | 2016-09 | Identify the delivery model in this older overview. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Feature Demo Video: Dynamic Partitioning with Amazon Kinesis Data Firehose \| Amazon Web Services](https://www.youtube.com/watch?v=HcOVAFn-KhM) | Amazon Web Services | 2021-10 | Plan dynamic partitioning when delivering to S3. |
| [Kinesis Data Firehose with AWS CDK - Lambda transformations](https://www.youtube.com/watch?v=CNe_zUQs3Lo) | FooBar Serverless | 2023-09 | Trace Lambda record transformations through a CDK deployment example. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Analyze Apache Parquet optimized data using Amazon Kinesis Data Firehose, Amazon Athena](https://www.youtube.com/watch?v=z4lv-PKlLvg) | Knowledge Amplifier | 2022-12 | Follow a Parquet delivery project with Athena queries. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review source, destination, processor and buffering settings. Version the input contract, error mapping and data privacy requirements with the stream configuration. | [CloudFormation Firehose DeliveryStream](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kinesisfirehose-deliverystream.html) |
| Terraform AWS provider | Trace buffering, destination, error output and their IAM or key dependencies before updating a stream. | [Terraform kinesis_firehose_delivery_stream](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kinesis_firehose_delivery_stream) |
| AWS CLI and SDK | Read destination configuration and stream status, then verify successful delivery and the error prefix using fixture records. | [CLI describe-delivery-stream](https://docs.aws.amazon.com/cli/latest/reference/firehose/describe-delivery-stream.html) · [Boto3 firehose](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/firehose.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Firehose DeliveryStream](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kinesisfirehose-deliverystream.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope delivery roles to destination and buffer resources. Assign ownership for delivery lag, rejected data, raw retention and replay reconciliation. [Firehose security](https://docs.aws.amazon.com/firehose/latest/dev/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map valid and invalid events to prefixes. |
| 2 | Work through the example | Explain how buffering affects freshness. |
| 3 | Check operational evidence | Compare data accepted, delivered and reconciled downstream. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html) for the service model and capabilities.
- [Source delivery and buffering](https://docs.aws.amazon.com/firehose/latest/dev/basic-deliver.html) for the first design decision.
- [Dynamic partitioning and format](https://docs.aws.amazon.com/firehose/latest/dev/dynamic-partitioning.html) for the next workflow or operating concern.
