# AWS Quick

[Analytics](README.md) · [Amazon Athena](amazon-athena.md) · [Amazon Redshift](amazon-redshift.md) · [AWS Context](aws-context.md)

AWS Quick is an AI-assisted workspace that includes Quick Sight business intelligence. This lesson follows the dataset, dashboard, and viewer access path. Choose a dataset, refresh and sharing model for a trustworthy dashboard, and validate a metric from a documented grain. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/quick/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/quick/pricing/) | Identify billable usage and charges for connected services. |
| [Quick Sight API reference](https://docs.aws.amazon.com/quicksight/latest/APIReference/Welcome.html) | Review dataset, dashboard, and access operations. |
| [Quick Sight data source limits](https://docs.aws.amazon.com/quick/latest/userguide/data-source-limits.html) | Review limits on Direct Query and imported datasets. |
| [Getting started](https://docs.aws.amazon.com/quick/latest/userguide/) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Quick Sight business intelligence](https://docs.aws.amazon.com/quick/latest/userguide/quick-bi.html) | Locate dataset, analysis, dashboard and sharing guidance within the wider AWS Quick workspace. |
| [Chat and organizational data](https://docs.aws.amazon.com/quick/latest/userguide/using-quick-chat.html) | Ground chat questions in an approved source. Use the reviewed dataset and published dashboard for a shared metric with explicit filters and viewer scope. |
| [Dataset refresh and SPICE](https://docs.aws.amazon.com/quick/latest/userguide/refreshing-data.html) | Compare freshness for direct queries and imported data. If the team uses SPICE, document how to monitor refreshes and when to check the source snapshot. |

### Publish a fictional checkout dashboard

**Design exercise** using fictional inputs.

Finance wants a daily fulfilled order dashboard that ties out to the approved Athena and Redshift worksheets. Regional viewers have different data scopes.

Use one row per order and report date, filter to fulfilled USD orders, and compare a reviewed sample total before publishing. Document ingest or query freshness and test authorized viewer slices.

Imported data can improve responsiveness and needs a refresh plan. Direct queries can use current source data and depend more directly on source concurrency and latency.

Before publishing, use a dashboard test persona for two regions and a data author. Check the warehouse result and the selected dashboard filters. With imported data, confirm the successful refresh includes the intended snapshot and test permissions as each viewer.

The Finance view shows two fulfilled USD orders totaling 3,750 cents. An otherwise valid query for another region returns only the approved viewer scope.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Dashboard shows an unexpected total | Check the dataset refresh time, grain and double-counting joins, currency and status filters, and row-level permissions before changing a visual. | [AWS guidance](https://docs.aws.amazon.com/quick/latest/userguide/joining-data.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

Keep older QuickSight and Quick Suite recordings for their design patterns. Use the current AWS Quick guide for naming and navigation.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Quick Sight \| Unlock AI-powered business intelligence \| Amazon Web Services](https://www.youtube.com/watch?v=dGWbzNfEhzk) | Amazon Web Services | 2026-04 | Orient yourself to the Quick Sight BI experience. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Quick Suite: Getting Started Guide \| AWS Show and Tell](https://www.youtube.com/watch?v=3TPVSsXQlDY) | AWS Events | 2026-01 | Review the workspace using the former Quick Suite name. |

### Quick Sight datasets and security

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Deep Dive - Row Level and Column Level Security: 2024 Amazon QuickSight Learning Series](https://www.youtube.com/watch?v=xMatRWX58qc) | AWS Quick | 2024-09 | Compare row-level and column-level dashboard access. |
| [Deep Dive - Securing your Account for the Public Sector: 2024 Amazon QuickSight Learning Series](https://www.youtube.com/watch?v=53aWZiP_tPA) | AWS Quick | 2024-09 | Review account security and governance in the older QuickSight interface. |
| [2022 QuickSight Learning Series: Keep your data fresh with incremental SPICE refresh](https://www.youtube.com/watch?v=jl_91ahT-P8) | AWS Quick | Unknown | Design an incremental refresh window for a SPICE dataset. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Review data source, dataset, dashboard and sharing definitions together. Keep a canonical measure and approved fixture under version control. | [Quick Sight API reference](https://docs.aws.amazon.com/quicksight/latest/APIReference/Welcome.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Quick Sight API reference](https://docs.aws.amazon.com/quicksight/latest/APIReference/Welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate source and viewer permissions and assign measure, refresh and publication ownership. Check what data can be seen through dashboard shares and summaries. [AWS Quick row-level security](https://docs.aws.amazon.com/quick/latest/userguide/restrict-access-to-a-data-set-using-row-level-security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare an approved and restricted viewer. |
| 2 | Work through the example | Reconcile the dashboard count to the snapshot. |
| 3 | Check operational evidence | Choose a refresh and validation policy. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/quick/latest/userguide/what-is.html) for the service model and capabilities.
- [Quick Sight business intelligence](https://docs.aws.amazon.com/quick/latest/userguide/quick-bi.html) for the first design decision.
- [Datasets, refresh and security](https://docs.aws.amazon.com/quick/latest/userguide/row-level-security.html) for the next workflow or operating concern.
