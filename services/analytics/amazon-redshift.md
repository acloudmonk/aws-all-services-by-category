# Amazon Redshift

[Analytics](README.md) · [Amazon Athena](amazon-athena.md) · [AWS Glue](aws-glue.md) · [Amazon S3](../storage/amazon-s3.md)

Amazon Redshift is an analytical data warehouse. Use provisioned clusters or Serverless to combine loaded tables with supported external query and sharing options. Choose a warehouse deployment and ingestion pattern, model a repeatable reporting grain, and troubleshoot loads and queries separately. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/redshift/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/redshift/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/redshift-service.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/redshift/latest/gsg/getting-started.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Workload choice and compute](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-serverless.html) | Compare Serverless namespace and workgroup configuration with provisioned clusters. Estimate load windows, query concurrency, compute use and storage before choosing. |
| [Warehouse ingestion and staging](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY.html) | Use an authorized COPY pattern for batch files where appropriate. Stage data, validate count and grain, and preserve a recovery point before merging into reporting tables. |
| [Spectrum and catalog data](https://docs.aws.amazon.com/redshift/latest/dg/c-getting-started-using-spectrum.html) | External tables can query cataloged data in S3 with supported access configuration. Use warehouse tables where the data model, concurrency or query pattern warrants loading them. |
| [Model and performance](https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html) | Distribution, sort order, stats, join grain and workload management can affect analytical performance. Compare queue wait and actual execution as separate causes of latency. |

### Serve a recurring daily checkout report

**Design exercise** using fictional inputs.

The Finance dashboard refreshes repeatedly throughout the day. The Glue checkout snapshot uses one row per order and report date, and the Athena design can confirm the expected total.

Load the approved snapshot into a staging table. Verify source date, currency and order uniqueness. Merge into the warehouse on report date and order ID so a reload can converge without adding duplicate rows. Prepare a dashboard view that filters FULFILLED USD rows.

A warehouse supports a governed model for repeat reporting and introduces load, refresh, access and compute costs. External query paths can still help investigate the underlying S3 files without changing the dashboard model.

| Stage | Evidence before continuing |
| --- | --- |
| Load the approved snapshot into staging | Check that the chosen report date contains four rows with four distinct order keys. Compare the approved source version and quarantine duplicate keys. |
| Merge on report date and order ID | A second load of the same source brings the target to the same four rows. Handle removed source rows through a separate, reviewed replacement rule if the snapshot contract allows removals. |
| Publish the reporting view | Verify two fulfilled USD orders and 3,750 cents. Reconcile against the [Athena query](amazon-athena.md#query-a-fictional-daily-checkout-snapshot) before refreshing the dashboard. |

The dashboard matches the illustrative Athena result of 2 fulfilled USD orders and 3,750 cents. Reloading the same approved snapshot leaves the count and total unchanged.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| COPY completes with missing or rejected rows | Check source prefix or manifest, data format, IAM role, target schema and the system load error evidence. Compare staged rows with the snapshot version before running a merge. [AWS guidance](https://docs.aws.amazon.com/redshift/latest/dg/SYS_LOAD_ERROR_DETAIL.html) |
| Dashboard slows down while loads succeed | Compare queue wait and query runtime. Inspect filters, join grain, data distribution and workload concurrency before changing compute capacity. [AWS guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/query-best-practices-redshift/query-performance-factors.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

The 2015 tuning session covers older provisioned behavior. Check current AWS documentation for defaults and Serverless differences.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Getting Started with Amazon Redshift Serverless \| Amazon Web Services](https://www.youtube.com/watch?v=eq4o26Hpuac) | Amazon Web Services | See the Serverless deployment model and interface. |
| [Amazon Redshift in Action: Key features and live demo \| AWS Public Sector](https://www.youtube.com/watch?v=lZf4g2YBprc) | AWS Public Sector | Follow a demonstration of the main warehouse features. |

### Query design and performance

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AI-Powered Scaling for Redshift Serverless](https://aws.amazon.com/video/watch/66562b06614/) | Amazon Web Services | Study automatically scaling Redshift Serverless workloads. |
| [AWS re:Invent 2015 \| (BDT401) Amazon Redshift Deep Dive: Tuning and Best Practices](https://www.youtube.com/watch?v=fmy3jCxUliM) | Amazon Web Services | Study an older tuning workflow and use current AWS docs for configuration defaults. |
| [Managing Concurrent Workloads with Amazon Redshift](https://www.youtube.com/watch?v=TsHyT-BrSOI) | Amazon Web Services | Evaluate competing queries and workload isolation. |
| [AWS Tutorials - Access S3 Data in Amazon Redshift using Redshift Spectrum](https://www.youtube.com/watch?v=W_NVHdwptDM) | AWS Tutorials | Query an S3 source using a Spectrum external table. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [ETL \| Auto Data Load from Amazon S3 to Amazon Redshift With S3 Event Integration \| AWS Datawarehouse](https://www.youtube.com/watch?v=pV9gcJesXvs) | Cloud Quick Labs | Follow a load from S3 into Redshift. |
| [AWS Tutorials - Continuous S3 data ingestion to Amazon Redshift](https://www.youtube.com/watch?v=2reIpdRYscM) | AWS Tutorials | Explore continuous ingestion from S3. |
| [AWS re:Invent 2025 - Seamless data sharing in Amazon Redshift (ANT348)](https://www.youtube.com/watch?v=82XldgCK414) | AWS Events | See how Redshift data sharing works across consumers. |
| [AWS Lake Formation Redshift Datashare Management](https://aws.amazon.com/video/watch/7f473d80087/) | Amazon Web Services | Follow a Lake Formation-governed sharing example. |

## DevOps and infrastructure as code

Review source uniqueness and target match keys before updating the warehouse. Version SQL, input snapshot identity and the release checks together. [MERGE statement](https://docs.aws.amazon.com/redshift/latest/dg/r_MERGE.html)

## Security and enterprise architecture

Separate loading, warehouse operation and reporting access. Protect network access, secrets and query output. Define refresh, reconciliation and data recovery owners. [Amazon Redshift security](https://docs.aws.amazon.com/redshift/latest/dg/c_security-overview.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Compare an external query and a repeat warehouse workload. |
| 2 | Walk a repeat load while preserving the intended grain. |
| 3 | Distinguish COPY rejection, query queueing and a slow join. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html) for the service model and capabilities.
- [Workload choice and compute](https://docs.aws.amazon.com/redshift/latest/mgmt/working-with-serverless.html) for the first design decision.
- [Model and performance](https://docs.aws.amazon.com/redshift/latest/dg/t_Distributing_data.html) for the next workflow or operating concern.
