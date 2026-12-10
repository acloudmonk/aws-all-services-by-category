# Amazon Keyspaces (for Apache Cassandra)

[Databases](README.md) · [Amazon DynamoDB](amazon-dynamodb.md) · [Amazon Timestream for InfluxDB](amazon-timestream-for-influxdb.md)

Amazon Keyspaces provides managed wide-column tables with an Apache Cassandra-compatible interface. Model Cassandra-style tables from access patterns and review scale, consistency, and schema choices for a wide-column workload. References reviewed December 10, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer guide](https://docs.aws.amazon.com/keyspaces/latest/devguide/what-is-keyspaces.html) | Read the service model and supported configurations. |
| [FAQ](https://aws.amazon.com/keyspaces/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/keyspaces/pricing/) | Identify the billable dimensions relevant to the worked design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/keyspaces.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/keyspaces/latest/APIReference/Welcome.html) | Review the available resource and management operations. |
| [Product overview](https://aws.amazon.com/keyspaces/) | Confirm availability and understand how the service fits the workload. |
| [Getting started](https://docs.aws.amazon.com/keyspaces/latest/devguide/getting-started.html) | Read the setup and connection steps using the design assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [CQL compatibility](https://docs.aws.amazon.com/keyspaces/latest/devguide/cassandra-apis.html) | Review supported Cassandra operations and drivers. Check connection settings, supported data types, and differences from a self-managed cluster. |
| [Partition and clustering keys](https://docs.aws.amazon.com/keyspaces/latest/devguide/data-modeling.html) | Choose the partition key from the equality filters and window boundaries, and the clustering columns from the in-partition ordering and range needs. |
| [Capacity and consistency](https://docs.aws.amazon.com/keyspaces/latest/devguide/ReadWriteCapacityMode.html) | Compare on-demand and provisioned throughput for the access pattern. Check supported consistency levels, per-partition limits, retries and timeouts. |

### Device observations by day

**Design exercise** using fictional inputs.

The application fetches the last hour of observations for one device. Devices have varied rates, and a whole-fleet dashboard is also requested.

Partition by device ID and UTC day. Cluster by observation time and an event ID that disambiguates matching times. Query the current and previous buckets when the window crosses midnight. Design a separate aggregate for the fleet dashboard.

Time buckets cap partition growth and make multi-bucket reads explicit. A single fast device can still exceed capacity. A shorter bucket or a write-shard design can change fan-out and ordering.

Two fixture events in one day return in order. The previous day requires its own query, and a dashboard cannot assume this table efficiently answers fleet-wide reads.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| One device causes repeated throttles | Check the estimated bytes and operations per hot partition, consistency and capacity settings, and table-level metrics. Compare that device’s key with a quieter one. | [AWS guidance](https://docs.aws.amazon.com/keyspaces/latest/devguide/bp-partition-key-design.html) |
| A supported-looking CQL statement is rejected | Check compatibility and schema constraints, then distinguish a query shape error from driver configuration, TLS trust or auth issues. | [AWS guidance](https://docs.aws.amazon.com/keyspaces/latest/devguide/cassandra-apis.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Keyspaces Getting Started Video \| Amazon Web Services](https://www.youtube.com/watch?v=ldutTZqj6SQ) | Amazon Web Services | 2023-10 | Official Keyspaces getting-started walkthrough. |
| [Overview of Amazon Keyspaces (for Apache Cassandra)](https://www.youtube.com/watch?v=PYdLIvBHe2E) | Amazon Web Services | 2020-11 | Keyspaces capabilities and Cassandra compatibility. |
| [Apache Cassandra Database for Beginners - Learn NoSQL (Full Course)](https://www.youtube.com/watch?v=9jigJQ5y8qg) | Caleb Curry | 2026-12 | Independent Cassandra and CQL data-modeling course. Check Keyspaces-specific compatibility independently. |
| [Amazon Keyspaces Overview and Demo: Managed Apache Cassandra on AWS \| AWS For Everyone](https://www.youtube.com/watch?v=p--gD436uL8) | Sahil Mahajan | 2024-09 | Managed Cassandra walkthrough and client configuration. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review PartitionKeyColumns, ClusteringKeyColumns, BillingMode, and PointInTimeRecoveryEnabled. Plan a new table and migration when a key model changes. | [CloudFormation Cassandra Table](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cassandra-table.html) |
| Terraform AWS provider | Review key columns, capacity mode and recovery. Plan a separate table and controlled data migration when access patterns require different keys. | [Terraform keyspaces_table](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/keyspaces_table) |
| AWS CLI and SDK | Read table schema and status. Verify prepared CQL compatibility, IAM or driver authentication and a representative cross-bucket read separately. | [CLI get-table](https://docs.aws.amazon.com/cli/latest/reference/keyspaces/get-table.html) · [Boto3 keyspaces](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/keyspaces.html) |
| CI/CD or operational review | Evaluate a synthetic day-boundary query and a hot device. Compare query fan-out and write spread before accepting a different bucket size. | [Keyspaces functional differences](https://docs.aws.amazon.com/keyspaces/latest/devguide/functional-differences.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| CQL access, capacity and recovery | Document application permissions, network access and TLS configuration. Define retention and recovery and verify whether multi-Region replication is appropriate for the workload. [Keyspaces security](https://docs.aws.amazon.com/keyspaces/latest/devguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Design the device key | Write the partition and clustering key for two fictional device records. |
| 2 | Trace a read across dates | Trace a one-hour read that crosses UTC midnight. |
| 3 | Compare time bucket sizes | Compare shorter time buckets with higher query fan-out for a very busy device. |

## Start-here bookmarks

- [Developer guide](https://docs.aws.amazon.com/keyspaces/latest/devguide/what-is-keyspaces.html) for the service model and setup requirements.
- [CQL compatibility](https://docs.aws.amazon.com/keyspaces/latest/devguide/cassandra-apis.html) before reviewing the worked design.
- [One device causes repeated throttles](https://docs.aws.amazon.com/keyspaces/latest/devguide/bp-partition-key-design.html) for the first troubleshooting scenario.
