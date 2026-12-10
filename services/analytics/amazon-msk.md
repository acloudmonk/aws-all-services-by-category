# Amazon Managed Streaming for Apache Kafka (MSK)

[Analytics](README.md) · [Amazon Kinesis (Data Streams and Video Streams)](amazon-kinesis.md) · [Amazon Managed Service for Apache Flink](amazon-managed-service-for-apache-flink.md)

Amazon MSK manages Apache Kafka brokers. Applications still own message keys, topic design, consumer group behavior, and replay semantics. Choose managed Kafka infrastructure based on application needs and diagnose partition, broker connection and consumer group differences. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/msk/latest/developerguide/) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/msk/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/msk/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/msk/1.0/apireference/welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/msk.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/msk/latest/developerguide/getting-started.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Cluster and connectivity](https://docs.aws.amazon.com/msk/latest/developerguide/serverless.html) | Compare provisioned and serverless requirements and supported client settings, auth, network paths and operational responsibilities. |
| [Topics, offsets and consumers](https://docs.aws.amazon.com/msk/latest/developerguide/consumer-lag.html) | Partition choice affects ordering and throughput. Consumer groups track progress independently and need a plan for offset reset, lag, rebalances and replay. |

### Move an existing Kafka checkout event integration

**Design exercise** using fictional inputs.

A fictional partner already uses Kafka clients and a worker group that counts order-status events. The team wants to preserve partition behavior while reviewing the managed broker fit.

Use an order-based key and model one consumer group for metrics and a separate group for raw archive. Set an explicit retention and replay policy, and test permissions and network access conceptually.

Existing Kafka clients reduce migration work. Broker, topic and client ownership still needs coordinated capacity and compatibility review.

Replay the metrics group's offsets for partition 0 from offset 120. The archive group at offset 180 has an independent checkpoint. A repeated checkout event is still possible in metrics, so compare the sink's key and deduplication behavior.

The metrics and archive groups can progress at different rates. Replaying metrics offsets leaves archive progress independently controlled.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A topic works for publishers but the consumer lags | Check bootstrap string, auth and permitted network paths, then compare assignment, partition skew, rebalance, offsets and downstream throughput. | [AWS guidance](https://docs.aws.amazon.com/msk/latest/developerguide/consumer-lag.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Get Started with Amazon Managed Streaming for Apache Kafka (MSK) \| Amazon Web Services](https://www.youtube.com/watch?v=5WaIgJwYpS8) | Amazon Web Services | 2022-11 | Review Kafka fundamentals in Amazon MSK. |
| [Get Started with MSK Serverless \| Amazon Web Services](https://www.youtube.com/watch?v=Ask0ajHnDgc) | Amazon Web Services | 2022-12 | Compare managed Kafka deployment choices in MSK. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon MSK Connect \| Amazon Web Services](https://www.youtube.com/watch?v=KtECJViknCM) | Amazon Web Services | 2022-11 | Learn when a managed connector fits an integration. |
| [Build your first connector for Amazon MSK Connect \| Amazon Web Services](https://www.youtube.com/watch?v=9H86aJixPmw) | Amazon Web Services | 2023-05 | See a connector-based integration path. |
| [Apache Kafka in 20 Minutes – Architecture, AWS MSK & Consumer Lag - DevWise SRE Tips](https://www.youtube.com/watch?v=AHJSA68Anx0) | DevWise | 2026-06 | Investigate consumer lag and the metrics behind it. |
| [Perform Common Operations on an Amazon MSK Cluster \| Amazon Web Services](https://www.youtube.com/watch?v=AUx5x_jrX6I) | Amazon Web Services | 2023-02 | Study day-to-day operations for managed Kafka. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon MSK Tutorial: Kafka Cluster Setup](https://aws.amazon.com/video/watch/e92add481e5/) | Amazon Web Services | 2024-11 | Identify the steps and configuration in an MSK cluster setup. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review connector version, task limits, IAM and connection properties where used. Keep producer schema and consumer checkpoints outside cluster creation. | [CloudFormation MSK Connect Connector](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kafkaconnect-connector.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved msk design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-msk-cluster.html) |
| Terraform AWS provider | Review broker topology, authentication and networking. Confirm how producer and consumer connections behave during a change. | [Terraform msk_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/msk_cluster) |
| AWS CLI and SDK | Inspect the request and response for `describe-cluster-v2`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-cluster-v2](https://docs.aws.amazon.com/cli/latest/reference/kafka/describe-cluster-v2.html) · [Boto3 kafka](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/kafka.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation MSK Connect Connector](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kafkaconnect-connector.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use scoped auth, access control and private connectivity where appropriate. Define who can modify topics, replay, and change retention. [Amazon MSK security](https://docs.aws.amazon.com/msk/latest/developerguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace two groups' positions in a topic. |
| 2 | Work through the example | Decide what partitions can preserve for an order. |
| 3 | Check operational evidence | Separate an authentication failure from sink-driven lag. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/msk/latest/developerguide/) for the service model and capabilities.
- [Cluster and connectivity](https://docs.aws.amazon.com/msk/latest/developerguide/serverless.html) for the first design decision.
- [Topics, offsets and consumers](https://docs.aws.amazon.com/msk/latest/developerguide/consumer-lag.html) for the next workflow or operating concern.
