# Amazon Timestream for InfluxDB

[Databases](README.md) · [Amazon Timestream for LiveAnalytics](amazon-timestream-for-liveanalytics.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon Timestream for InfluxDB provides managed time-series database deployments for supported InfluxDB editions. Choose a supported InfluxDB version and time-series schema, then check write acceptance, retention and query behavior. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer guide](https://docs.aws.amazon.com/timestream/latest/developerguide/timestream-for-influxdb.html) | Read the service model and supported configurations. |
| [InfluxDB 3 FAQ](https://docs.aws.amazon.com/timestream/latest/developerguide/influxdb3-faq.html) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/timestream/pricing/) | Identify the billable dimensions relevant to the worked design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/timestream.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/ts-influxdb/latest/ts-influxdb-api/Welcome.html) | Review the available resource and management operations. |
| [InfluxDB 3 endpoints and connectivity](https://docs.aws.amazon.com/timestream/latest/developerguide/endpoints-and-connectivity.html) | Confirm availability and understand how the service fits the workload. |
| [InfluxDB 3 getting started](https://docs.aws.amazon.com/timestream/latest/developerguide/getting-started-with-timestream-for-influxdb-3.html) | Read the setup and connection steps using the design assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [InfluxDB 2 and 3](https://docs.aws.amazon.com/timestream/latest/developerguide/influxdb3.html) | Check the supported InfluxDB release, edition, endpoints and query languages. InfluxDB 3 Core and Enterprise have different capabilities. Review limits and data migration requirements before selecting an edition. |
| [Line protocol and time precision](https://docs.aws.amazon.com/timestream/latest/developerguide/writing-data-to-your-influxdb-3-cluster.html) | Check measurement or table name, tags, field types and timestamp precision. Changing engine versions can affect both the client interface and query implementation. |
| [Storage and retention](https://docs.aws.amazon.com/timestream/latest/developerguide/influxdb3-storage-engine.html) | Choose retention based on necessary resolution, then estimate write volume, read window and cardinality. Validate duplicate and late-arriving data behavior on the selected engine. |

### Collect temperature observations

**Design exercise** using fictional inputs.

A fictional plant sends temperature every minute for 50 sensors. Operators query the last hour at full resolution, and reports use a daily aggregate.

Attach stable site and device tags and store temperature as a numeric field. Choose a uniform UTC timestamp precision. Keep one hour of fine-grained visibility available while separately designing rollups and raw-data retention.

Higher resolution helps investigations, but increases storage and query demand. Rollups reduce long-range work and lose detail. Compare compatibility and ingestion cost if migrating historical data.

For one-minute samples of 20, 22, and 24 degrees, the expected three-minute mean is 22. A timestamp accidentally sent in different units appears outside the expected window and must be rejected or corrected.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Charts have a time gap after ingestion | Check write response, precision and time zones, field types, and query time bounds. Confirm which database, bucket or table the client writes and queries for that engine. [AWS guidance](https://docs.aws.amazon.com/timestream/latest/developerguide/writing-data-to-your-influxdb-3-cluster.html) |
| Version upgrade breaks a query | Inventory client, API and query language usage, then compare the target release support and record a fixture of representative aggregations. [AWS guidance](https://docs.aws.amazon.com/timestream/latest/developerguide/timestream-for-influx-getting-started-migrating-data.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Creating and working with Amazon Timestream for InfluxDB Instances \| Amazon Web Services](https://www.youtube.com/watch?v=8_hjlFC5zkU) | Amazon Web Services | Official instance creation and connection walkthrough. Check the target version and edition before mapping settings. |
| [InfluxDB For Beginners](https://www.youtube.com/watch?v=qR9s2Fw8D9I) | InfluxData | Independent InfluxDB primer. Use the AWS guide for engine-version differences. |
| [Amazon Timestream for InfluxDB Tutorial](https://aws.amazon.com/video/watch/e370f9cfb62/) | Amazon Web Services | AWS tutorial and database connectivity. |
| [Using TimeSeries Data with Amazon Timestream for InfluxDB](https://www.youtube.com/watch?v=yxlejP95ezM) | AWS Developers | Time-series workload and processing flow. Compare the recording with the current InfluxDB 3 guide. |

Older recordings show an earlier InfluxDB release. Use the [InfluxDB 3 getting-started guide](https://docs.aws.amazon.com/timestream/latest/developerguide/getting-started-with-timestream-for-influxdb-3.html) for current cluster, connection, and query details.

## DevOps and infrastructure as code

Choose whether the selected release uses a DB instance or cluster resource. Explicitly review private connectivity, parameter settings, edition and storage. Keep data-plane tokens outside code and state. [InfluxDB AWS API](https://docs.aws.amazon.com/ts-influxdb/latest/ts-influxdb-api/Welcome.html)

## Security and enterprise architecture

Separate operators who create database infrastructure from producers who write data or readers who query it. Define retention ownership and validation of a restored dataset. [InfluxDB 3 getting started](https://docs.aws.amazon.com/timestream/latest/developerguide/getting-started-with-timestream-for-influxdb-3.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Normalize timestamps for three fixture records and compute their expected mean. |
| 2 | Identify which endpoints and clients the selected InfluxDB version requires. |
| 3 | Design acceptance criteria for a version migration with both a normal and late observation. |

## Start-here bookmarks

- [Developer guide](https://docs.aws.amazon.com/timestream/latest/developerguide/timestream-for-influxdb.html) for the service model and setup requirements.
- [InfluxDB 2 and 3](https://docs.aws.amazon.com/timestream/latest/developerguide/influxdb3.html) before reviewing the worked design.
- [Charts have a time gap after ingestion](https://docs.aws.amazon.com/timestream/latest/developerguide/writing-data-to-your-influxdb-3-cluster.html) for the first troubleshooting scenario.
