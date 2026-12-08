# Amazon Timestream for LiveAnalytics

[Databases](README.md) · [Amazon Timestream for InfluxDB](amazon-timestream-for-influxdb.md)

Amazon Timestream for LiveAnalytics stores and queries time-series data for existing eligible customers. Read an existing deployment’s ingestion, retention and query design and plan an account-free migration evaluation. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer guide](https://docs.aws.amazon.com/timestream/latest/developerguide/what-is-timestream.html) | Read the service model and supported configurations. |
| [FAQ](https://aws.amazon.com/timestream/faqs/) | Check common questions and product scope. |
| [Pricing](https://aws.amazon.com/timestream/pricing/) | Identify the billable dimensions relevant to the worked design. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/timestream.html) | Check Region, account, and service limits for the design. |
| [API reference](https://docs.aws.amazon.com/timestream/latest/APIReference/) | Review the available resource and management operations. |
| [Official availability notice](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html) | Confirm availability and understand how the service fits the workload. |
| [Existing-workload walkthrough](https://docs.aws.amazon.com/timestream/latest/developerguide/getting-started.html) | Read the setup and connection steps using the design assumptions. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Availability and workload history](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html) | AWS closed access to new customers on June 20, 2025. Existing eligible customers can keep using the service. AWS suggests evaluating Timestream for InfluxDB for new requirements. |
| [Records and retention](https://docs.aws.amazon.com/timestream/latest/developerguide/storage.html) | Understand a record’s dimensions, measures and timestamp, plus memory and magnetic store retention. Review the handling of late-arriving writes for the source table. |
| [Queries and rollups](https://docs.aws.amazon.com/timestream/latest/developerguide/scheduledqueries.html) | Scheduled queries can write aggregates used by longer-range reporting. Capture window boundaries and late-data rules before porting reports. |

### Compare an existing sensor dashboard with a replacement

**Design exercise** using fictional inputs.

A fictional legacy table keeps per-device temperature measurements and derives hourly site averages. The team needs to reproduce the report in an alternative service.

Map the source dimensions, measure, unit and timestamp to a target schema. Compare raw record counts and aggregates for a sparse device, a duplicate timestamp, and a sample that arrives after its usual window.

A migration that only checks dashboard appearance can miss changes in window alignment or deduplication. A fixture with late data adds review work and exposes semantic differences.

Given sample temperatures of 20, 22 and 24 in the same UTC hour, both designs should report 22 after any deduplication. Compare the late data case separately and record when its corrected aggregate is visible.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| An hour of data is absent from a rollup | Compare the source query window, retention, dimension and measure filters, and scheduled query runs. Check if samples arrived after the expected materialization window. [AWS guidance](https://docs.aws.amazon.com/timestream/latest/developerguide/scheduledqueries.html) |
| An ingestion report shows rejected old records | Check the table retention and magnetic-store write configuration. Review which errors are returned during the write and which rejected records are reported asynchronously. [AWS guidance](https://docs.aws.amazon.com/timestream/latest/developerguide/troubleshoot-rejectedrecords.html) |

## Videos and training

Use console and CLI recordings as viewing material. Check current AWS documentation for supported features and interface differences.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Introduction to Amazon Timestream –Time Series Database](https://www.youtube.com/watch?v=IsmhOkimHyI) | Amazon Web Services | Historical service introduction and time-series concepts. |
| [Using Scheduled Queries to Improve Performance and Reduce Cost in Timestream \| Amazon Web Services](https://www.youtube.com/watch?v=x8AgLhAydzY) | Amazon Web Services | Scheduled queries and rollup costs for existing workloads. |
| [Streaming data from your Kafka clusters to Amazon Timestream for LiveAnalytics \| Amazon Web Services](https://www.youtube.com/watch?v=gCWkE8h_7mc) | Amazon Web Services | Historical Kafka ingestion architecture to review when planning migration. |

These are historical walkthroughs for understanding existing workloads. Use the [official availability notice](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html) when evaluating a new design.

## DevOps and infrastructure as code

Review RetentionProperties and MagneticStoreWriteProperties in an existing configuration. For a migration plan, preserve credentials-free source query fixtures and destination checks. [CloudFormation Timestream Table](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-timestream-table.html)

## Security and enterprise architecture

Record who can access source records and export historical data. Apply the same retention and access constraints to the replacement and archive. [Timestream security](https://docs.aws.amazon.com/timestream/latest/developerguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the official availability note and classify the source deployment as an existing-customer scenario. |
| 2 | Calculate the sample hourly mean and compare results after a deliberate late update. |
| 3 | Define the minimum validation evidence required for replacement cutover. |

## Start-here bookmarks

- [Developer guide](https://docs.aws.amazon.com/timestream/latest/developerguide/what-is-timestream.html) for the service model and setup requirements.
- [Availability and workload history](https://docs.aws.amazon.com/timestream/latest/developerguide/AmazonTimestreamForLiveAnalytics-availability-change.html) before reviewing the worked design.
- [An hour of data is absent from a rollup](https://docs.aws.amazon.com/timestream/latest/developerguide/scheduledqueries.html) for the first troubleshooting scenario.
