# Amazon Kinesis (Data Streams and Video Streams)

[Analytics](README.md) · [Amazon Data Firehose](amazon-data-firehose.md) · [Amazon Managed Service for Apache Flink](amazon-managed-service-for-apache-flink.md)

The Kinesis name covers Data Streams for application records and Video Streams for media. Match transport, retention, and consumer behavior to the workload. Choose between application record streams and media streams, and design independent retention, consumer and recovery assumptions. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/kinesis/) | Learn the service model and supported workflows. |
| [Data Streams FAQ](https://aws.amazon.com/kinesis/data-streams/faqs/) | Check common questions, availability, and product scope. |
| [Data Streams pricing](https://aws.amazon.com/kinesis/data-streams/pricing/) | Identify billable usage and charges for connected services. |
| [Data Streams API reference](https://docs.aws.amazon.com/kinesis/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Data Streams endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ak.html) | Check supported Regions, connectivity, and design limits. |
| [Data Streams developer guide](https://docs.aws.amazon.com/streams/latest/dev/introduction.html) | Read through the first workflow and its prerequisites. |
| [Video Streams FAQ](https://aws.amazon.com/kinesis/video-streams/faqs/) | Check supported media and playback scenarios. |
| [Video Streams pricing](https://aws.amazon.com/kinesis/video-streams/pricing/) | Review ingest, consumption, and storage charges. |
| [Video Streams API reference](https://docs.aws.amazon.com/kinesisvideostreams/latest/APIReference/) | Distinguish media operations and control plane calls. |
| [Video Streams endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/akv.html) | Review regional endpoints and limits for media traffic. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Data Streams records and partitions](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html) | A record has a partition key. Shard placement, consumer checkpoints and retention affect throughput and replay. Review on-demand and provisioned capacity and consumer throughput sharing. |
| [Video Streams media path](https://docs.aws.amazon.com/kinesisvideostreams/latest/dg/what-is-kinesis-video.html) | Media producers send time-indexed content. Compare fragment retention, consumer access, playback latency and video pricing separately from the record stream. |
| [Consumer progress and replay](https://docs.aws.amazon.com/streams/latest/dev/monitoring-with-cloudwatch.html) | Compare incoming records, consumer lag and processing outcomes. Durable checkpoints and downstream idempotency address distinct parts of repeat handling. |

### Route checkout events and synthetic media

**Design exercise** using fictional inputs.

An analytics team needs serialized order events for rolling metrics. A separate demo makes short synthetic packing videos available to authorized reviewers.

Use Data Streams for events with an order-based partition key justified by access patterns and observe hot-key risk. Use Video Streams for the illustrative media path, with short retention and explicit access controls.

Independent streams keep payload, access and runtime costs aligned with each workload. A skewed order partition still needs load review and a slow media consumer needs a separate response plan.

Send `order-104` versions 1 and 2 with the same key, then assume the consumer sees version 2 again after restart. Use the application event ID to recognize the repeated action. For the media stream, keep the camera clock and requested playback time basis explicit.

The application pipeline can replay fixtures using event IDs and the media exercise can locate a separate time range without putting video blobs in order records.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Record consumer falls behind or playback is incomplete | For records check lag, checkpoint, shard skew and downstream capacity. For video check fragment timestamps, data availability and selected retention and playback path. | [AWS guidance](https://docs.aws.amazon.com/kinesisvideostreams/latest/dg/getting-started.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

The AWS Lambda and video architecture sessions use older interfaces and examples. Confirm current supported destinations and limits in the respective guides.

### Kinesis Data Streams

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with Kinesis Data Streams \| Amazon Web Services](https://www.youtube.com/watch?v=1I1DcJvmd4w) | Amazon Web Services | 2023-01 | Orient yourself to Data Streams and streaming workloads. |
| [AWS Kinesis Data Streams Explained \| Shards, Partition Keys & On-Demand Mode](https://www.youtube.com/watch?v=pPnadQAL_k8) | CloudWolf AWS | 2025-09 | Connect partition keys, shards and on-demand mode. |
| [AWS re:Invent 2020: Deep dive on AWS Lambda consumers for Amazon Kinesis](https://www.youtube.com/watch?v=tCYwc7-wwsU) | AWS Events | 2021-02 | Study AWS Lambda as a Data Streams consumer. |
| [Kinesis Data Streams Consumer Options](https://aws.amazon.com/video/watch/85babdcc137/) | Amazon Web Services | 2024-11 | Compare consumer patterns for stream processing. |

### Kinesis Video Streams

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2018: Serverless Video Ingestion & Analytics with Amazon Kinesis Video Streams ANT208](https://www.youtube.com/watch?v=mrLsGq0HFVk) | Amazon Web Services | 2018-11 | See how Video Streams ingests a media feed. |
| [Streaming Video Analytics](https://www.youtube.com/watch?v=AMDtJnEtJVE) | Amazon Web Services | 2018-04 | Follow a Video Streams application example. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review record partition and consumer settings separately from media retention and permissions. Keep fixture references and replay expectations under review. | [Kinesis service references](https://docs.aws.amazon.com/kinesis/) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved kinesis design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kinesis-stream.html) |
| Terraform AWS provider | Review capacity mode and retention. Compare shard or partition-key behavior with consumer recovery requirements. | [Terraform kinesis_stream](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/kinesis_stream) |
| AWS CLI and SDK | Inspect the request and response for `describe-stream-summary`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-stream-summary](https://docs.aws.amazon.com/cli/latest/reference/kinesis/describe-stream-summary.html) · [Boto3 kinesis](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/kinesis.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Kinesis service references](https://docs.aws.amazon.com/kinesis/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope producers and consumers to each data path. Treat media authorization and retention as their own decision and use synthetic content in examples. [Kinesis Data Streams security](https://docs.aws.amazon.com/streams/latest/dev/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw application and media data paths. |
| 2 | Work through the example | Explain how consumer lag can exceed a replay window. |
| 3 | Check operational evidence | Compare record and video evidence after a simulated delivery problem. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/kinesis/) for the service model and capabilities.
- [Data Streams records and partitions](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html) for the first design decision.
- [Consumer progress and replay](https://docs.aws.amazon.com/streams/latest/dev/monitoring-with-cloudwatch.html) for the next workflow or operating concern.
