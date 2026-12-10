# AWS Glue

[Analytics](README.md) · [Amazon Athena](amazon-athena.md) · [Amazon Redshift](amazon-redshift.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Lake Formation](aws-lake-formation.md)

AWS Glue catalogs data and runs serverless integration and ETL jobs. Its metadata, processing logic, and output layout define the contract consumed by downstream tools. Define the metadata and ETL contract for an analytics dataset, then explain how replay and data quality affect curated output. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/glue/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/glue/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/glue/latest/dg/aws-glue-api.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/glue.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/glue/latest/dg/setting-up.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Catalog and crawlers](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html) | The Data Catalog records table and partition metadata. A crawler can infer schema and partitions. Review expected data types, partition keys and schema-change policy before relying on automatic updates. |
| [Transform and store](https://docs.aws.amazon.com/glue/latest/dg/spark_and_pyspark.html) | Choose appropriate processing and source connectors. Keep raw events while publishing a curated schema and layout that downstream queries can rely on. |
| [Progress and reprocessing](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html) | Bookmarks track previously processed input for supported sources and methods. A replay or reset needs an output policy that updates or replaces affected results safely. |
| [Quality and drift](https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality.html) | Test required fields, valid values and intended grain. Quarantine conflicting versions or records with missing identifiers and publish enough evidence to reproduce issues. |

### Build a checkout snapshot for analytics

**Design exercise** using fictional inputs.

The fictional raw S3 feed contains event ID, order ID, status version, status, currency and amount in minor units. A producer retransmits one fulfilled event. The Finance report needs one row per order for its UTC reporting snapshot.

Remove identical events by event ID and review conflicting copies. Choose the latest supported status version per order for the report cutoff. Keep canceled and different-currency orders in the curated table so authorized analysts can query them with explicit filters. Validate the dataset before publishing Parquet partitioned by report_date.

Curating the data adds a processing step and makes query grain and replay behavior explicit. Reprocessing a day should replace or merge the intended snapshot instead of appending equivalent rows.

Each line carries an event ID, order ID, status version, status, currency, and amount in minor units. All six rows are available by the close of December 8 UTC in this fictional snapshot. In production, define how source times, late data, and conflicting status versions affect a snapshot.

```text
evt-104-accepted-v1  order-104  1  ACCEPTED  USD  1250
evt-104-fulfilled-v2  order-104  2  FULFILLED  USD  1250
evt-104-fulfilled-v2  order-104  2  FULFILLED  USD  1250
evt-105-canceled-v2  order-105  2  CANCELED  USD  800
evt-106-fulfilled-v2  order-106  2  FULFILLED  USD  2500
evt-107-fulfilled-v1  order-107  1  FULFILLED  EUR  700
```

After removing the identical retransmission, retain the highest status version for each order. Publish the four resulting rows with `report_date = '2026-12-08'` and a unique `(report_date, order_id)` key. Retain event IDs for traceability and use the same reviewed snapshot for Athena and Redshift.

A repeat input produces four curated order rows in the fixture. Athena and Redshift both report 2 fulfilled USD orders totaling 3,750 cents while preserving the separate canceled and non-USD rows.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A repeated run doubles the dashboard count | Check input checkpoint behavior, target write mode, partition or merge keys, and whether the authorized snapshot contains repeated order IDs. Review bookmark resets separately from replacement of output. | [AWS guidance](https://docs.aws.amazon.com/glue/latest/dg/monitor-continuations.html) |
| Athena reports a schema or partition mismatch after a crawler run | Compare catalog metadata with the actual file format, expected partition values and crawler schema-change policy. Review invalid events and job logs before loading more data. | [AWS guidance](https://docs.aws.amazon.com/glue/latest/dg/crawler-schema-changes-prevent.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Glue Tutorial for Beginners\| Learn everything about Glue in 30 mins\| Glue Data Catalog\| Glue ETL](https://www.youtube.com/watch?v=weWeaM5-EHc) | AWS Made Easy | 2024-06 | Follow a hands-on Glue pipeline demonstration. |
| [AWS Glue Introduction \| Amazon Web Services](https://www.youtube.com/watch?v=EIMf_xiZN18) | Amazon Web Services | 2024-05 | Connect the service's catalog and integration features. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [16. AWS Glue Crawler & data catalog - practical](https://www.youtube.com/watch?v=uY4drd9KBhM) | learn by doing it | Unknown | Use a crawler to produce and inspect Glue Data Catalog metadata. |
| [AWS Glue Data Integration Methods](https://aws.amazon.com/video/watch/b17f39da7a6/) | Amazon Web Services | 2024-11 | Choose an integration method for the workload. |
| [43. AWS Glue Job Bookmark Tutorial \| Reset, Rewind & Incremental Loads](https://www.youtube.com/watch?v=A855y2NeDEo) | SanjayBedwal | 2026-05 | Work through how bookmarks affect replay behavior. |
| [Tracking Processed Data Using AWS Glue Job Bookmarks \| Incremental ETL In-depth intuition](https://www.youtube.com/watch?v=AX2KC0_RZvA) | Knowledge Amplifier | 2022-06 | Configure incremental processing with job bookmarks. |
| [Measure and Monitor Data Quality in your ETL Pipeline \| Amazon Web Services](https://www.youtube.com/watch?v=DUd5s_CFtBM) | Amazon Web Services | 2023-06 | Monitor data quality results and evaluation history. |
| [AWS Glue Data Quality for ETL](https://aws.amazon.com/video/watch/396e6f6a4eb/) | Amazon Web Services | 2024-11 | Use AWS Glue Data Quality checks in an ETL flow. |
| [AWS Glue 6.0 Serverless Data Integration Simplified \| Amazon Web Services](https://www.youtube.com/watch?v=pl4MWkk5opM) | Amazon Web Services | 2026-08 | Review the runtime changes in AWS Glue 6.0. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Fast and Easy Spark ETL with AWS Glue](https://www.youtube.com/watch?v=ZlGOW4y8oSY) | Amazon Web Services | 2021-02 | Study managed Spark processing in Glue. |
| [Building Serverless ETL Pipeline on AWS](https://aws.amazon.com/video/watch/e03d62b97ae/) | Amazon Web Services | 2024-11 | Follow a serverless data integration project with AWS Glue. |

### Additional walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS Glue Data Quality for ETL Pipelines \| Amazon Web Services](https://www.youtube.com/watch?v=m4OKjfgsZ00) | Amazon Web Services | 2023-02 | Trace where data-quality rules run in ETL and what evidence a failure provides. Compare this with the fictional order pipeline. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review job script identity, worker or capacity settings, runtime version, role, bookkeeping and output policy. Keep schema and data quality checks versioned with the job definition. | [CloudFormation Glue Job](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-glue-job.html) |
| Terraform AWS provider | Review script version, role, temporary storage, job arguments and how bookmark state affects replay. | [Terraform glue_job](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/glue_job) |
| AWS CLI and SDK | Read job arguments, script location and role. Use run evidence to distinguish a failed job from one that completed with incomplete or rejected data. | [CLI get-job](https://docs.aws.amazon.com/cli/latest/reference/glue/get-job.html) · [Boto3 glue](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/glue.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Glue Job](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-glue-job.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope job and crawler access to approved prefixes and catalog namespaces. Share curated datasets through owned permissions and keep raw and rejected data restricted. [AWS Glue security](https://docs.aws.amazon.com/glue/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Use event ID and status version to select the expected rows. |
| 2 | Work through the example | Explain how to correct a late or replayed input safely. |
| 3 | Check operational evidence | Identify what the analyst should check before trusting the catalog table. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html) for the service model and capabilities.
- [Catalog and crawlers](https://docs.aws.amazon.com/glue/latest/dg/add-crawler.html) for the first design decision.
- [Quality and drift](https://docs.aws.amazon.com/glue/latest/dg/glue-data-quality.html) for the next workflow or operating concern.
