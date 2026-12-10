# Amazon Athena

[Analytics](README.md) · [AWS Glue](aws-glue.md) · [Amazon Redshift](amazon-redshift.md) · [AWS Lake Formation](aws-lake-formation.md) · [Amazon S3](../storage/amazon-s3.md)

Athena runs SQL over compatible S3 data, and can query other sources through connectors. A workgroup controls how a team runs queries and handles results. Use AWS Glue table metadata to query S3 data, reason about bytes scanned, and diagnose wrong or unexpectedly expensive query results. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/athena/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/athena/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/athena/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/athena.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/athena/latest/ug/getting-started.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [External tables and catalog](https://docs.aws.amazon.com/athena/latest/ug/data-sources-glue.html) | A table describes columns, file format, and data location. Athena reads the selected external data at query time. Compare table metadata with the actual objects and partition layout. |
| [Partition selection and file format](https://docs.aws.amazon.com/athena/latest/ug/partitions.html) | Filter on the appropriate partition key and select needed columns. Partitioning, columnar formats, file sizes and data types influence scan volume and work. |
| [Query settings and results](https://docs.aws.amazon.com/athena/latest/ug/creating-workgroups.html) | Use a workgroup to manage relevant query settings and limits. Confirm result location and access rules and compare query statistics when reviewing cost or performance. |
| [Write and reuse query output](https://docs.aws.amazon.com/athena/latest/ug/ctas.html) | CTAS can create a table from query results. Review output paths, permissions, partition model, and ownership of generated data before setting a repeatable transformation. [Worked CTAS and INSERT INTO example](https://docs.aws.amazon.com/athena/latest/ug/ctas-insert-into-etl.html) |

### Query a fictional daily checkout snapshot

**Design exercise** using fictional inputs.

The Glue lesson produces curated rows with one row per order for the UTC report date and amount in integer minor units. The curated S3 table is partitioned by a string report_date. Finance needs a one-time count and sum of fulfilled USD orders on December 8.

Restrict the Athena query to the date and currency, select the fields needed by the aggregate and count only FULFILLED rows. Use a scoped workgroup and check that the table points to the reviewed snapshot location.

A query over external files is convenient for ad hoc analysis. Frequent joins and concurrent dashboards may merit a warehouse. Partition filters, selected columns and file formats influence recurring query cost.

Query the fictional Glue snapshot with the following SQL. The date string matches the partition contract in the [Glue example](aws-glue.md#build-a-checkout-snapshot-for-analytics).

```sql
SELECT count(*) AS fulfilled_orders,
       sum(amount_minor) AS amount_minor
FROM checkout_curated
WHERE report_date = '2026-12-08'
  AND currency = 'USD'
  AND status = 'FULFILLED';
```

If a loaded partition looks empty, compare the catalog's location and partition metadata with the published objects. If the total is high, check for duplicate order keys and whether the query includes superseded events. Inspect the actual bytes scanned before changing file layout.

The fixture returns 2 fulfilled USD orders totaling 3,750 cents. An expected tender in another currency stays outside the report, and a canceled order never contributes to the total.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Query scans more than expected | Compare predicates with the table's partition key types and catalog entries, and confirm how the data is laid out. Inspect the plan and data scanned rather than changing workgroup settings first. | [AWS guidance](https://docs.aws.amazon.com/athena/latest/ug/performance-tuning-data-optimization-techniques.html) |
| Filtered report is empty or shows an inconsistent total | Check selected report_date, expected snapshot and result settings. Compare Glue table schema and S3 partitions, then reconcile currency and status conditions with a reviewed fixture. | [AWS guidance](https://docs.aws.amazon.com/athena/latest/ug/data-sources-glue.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Data Preparation using Amazon Athena](https://www.youtube.com/watch?v=Dmw7HOOmiJQ) | Amazon Web Services | 2020-12 | Prepare S3 data for SQL analysis. |
| [AWS Tutorial for Data Analysts \| Day 11: AWS Athena Serverless SQL + Glue Crawler](https://www.youtube.com/watch?v=O8HxDTfuj0s) | Coding Analytics | 2026-03 | Connect Glue catalog data with Athena queries. |

### Query design and performance

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I create and use partitioned tables in Amazon Athena?](https://www.youtube.com/watch?v=qBOiUvGCM-8) | Amazon Web Services | 2025-07 | Learn how partition layout affects scanned data. |
| [Speed up Amazon Athena Queries using Partition Projection](https://www.youtube.com/watch?v=iUD5pPpcyZk) | Amazon Web Services | 2021-01 | Compare partition projection with catalog partitions. |
| [How do I use the results of an Amazon Athena query in another query?](https://www.youtube.com/watch?v=5PRJviAVVtw) | Amazon Web Services | 2022-09 | See ways to use a query result in another Athena query. |
| [Optimize Amazon Athena Queries with New Query Analysis Tools \| Amazon Web Services](https://www.youtube.com/watch?v=7JUyTqglmNU) | Amazon Web Services | 2022-07 | Use query analysis tools to investigate performance. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Analyze Cost and Usage Reports using Amazon Athena](https://www.youtube.com/watch?v=KEeJEZTYE8E) | Amazon Web Services | 2021-01 | Follow an Athena workflow for billing and usage data. |
| [Analyze Results of Federated Query in Amazon Athena in Amazon QuickSight](https://www.youtube.com/watch?v=HyM5d0TmwAQ) | Amazon Web Services | 2021-01 | Follow a federated analytics and BI example. |
| [Analyze Apache Parquet optimized data using Amazon Kinesis Data Firehose, Amazon Athena](https://www.youtube.com/watch?v=z4lv-PKlLvg) | Knowledge Amplifier | 2022-12 | Follow a Firehose-to-Athena example that writes Parquet to S3. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review result and encryption settings, data-usage controls, and workgroup ownership. Keep the table schema, test query and expected metrics under review. | [CloudFormation Athena WorkGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-athena-workgroup.html) |
| Terraform AWS provider | Review the result location, enforced workgroup settings, bytes-scanned controls and access to query results. | [Terraform athena_workgroup](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/athena_workgroup) |
| AWS CLI and SDK | Read workgroup configuration and its result location. Use the query execution record to verify bytes scanned and query outcome separately. | [CLI get-work-group](https://docs.aws.amazon.com/cli/latest/reference/athena/get-work-group.html) · [Boto3 athena](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/athena.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Athena WorkGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-athena-workgroup.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit access to source objects, catalog tables and results independently. Give WorkGroup and governance owners responsibility for review, queries, output retention and cost controls. [Athena security](https://docs.aws.amazon.com/athena/latest/ug/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Explain which filters define the fulfillment report. |
| 2 | Work through the example | Predict how partition filtering changes the intended read. |
| 3 | Check operational evidence | Trace an empty query to the metadata, data and permissions to inspect. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) for the service model and capabilities.
- [External tables and catalog](https://docs.aws.amazon.com/athena/latest/ug/data-sources-glue.html) for the first design decision.
- [Write and reuse query output](https://docs.aws.amazon.com/athena/latest/ug/ctas.html) for the next workflow or operating concern.
