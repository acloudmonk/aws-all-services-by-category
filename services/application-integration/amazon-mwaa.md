# Amazon Managed Workflows for Apache Airflow (MWAA)

[Application Integration](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon RDS](../databases/amazon-rds.md) · [AWS Step Functions](aws-step-functions.md)

Amazon MWAA runs Apache Airflow workflows and manages the infrastructure for the selected operating model. Translate a dependency-based pipeline into a DAG, decide which Airflow deployment fits, and identify what prevents a task run from progressing. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/managed-workflows-for-apache-airflow/) | Check supported use cases and the service scope. |
| [User Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/) · [Official FAQ](https://aws.amazon.com/managed-workflows-for-apache-airflow/faqs/) | Read the core workflow and common configuration questions. |
| [Pricing](https://aws.amazon.com/managed-workflows-for-apache-airflow/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/mwaa.html) | Check billable usage dimensions and environment-specific limits. |
| [API reference](https://docs.aws.amazon.com/mwaa/latest/API/API_Operations.html) · [Getting-started reference](https://docs.aws.amazon.com/mwaa/latest/userguide/quick-start.html) | Review the resource model and workflow using the fictional scenario. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [DAGs and data intervals](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html) | Dependencies define what can run. A DAG run also has a data interval and scheduling behavior. Distinguish backfill or catchup from a routine run and confirm behavior for the chosen Airflow version. |
| [Managed environments](https://docs.aws.amazon.com/mwaa/latest/userguide/create-environment.html) | Review the environment's supported Airflow version, DAG artifacts, dependency requirements, networking and execution role. Task resourcing and concurrency affect workflow latency. |
| [MWAA Serverless](https://docs.aws.amazon.com/mwaa/latest/mwaa-serverless-userguide/what-is-mwaa-serverless.html) | Use the Serverless guide to compare workflow definitions, the supported operators and dependency constraints with managed environments. Verify pricing, availability and compatibility for the selected delivery model. |

### Build a daily checkout reconciliation DAG

**Design exercise** using fictional inputs.

At the end of each UTC day, a fictional audit job validates an order export, validates a payment export, then joins the two and writes a report keyed by the date.

Run both validation tasks independently. Start reconciliation only once both jobs succeed. Use an interval-based output key and idempotent upsert or replacement so a full day's rerun converges on one report.

A daily schedule is predictable and easier to backfill. It trades off freshness. Explicit dependency and backfill limits protect upstream capacity when several days need reruns.

If the payment file for December 7 is missing, validation fails for that interval and no reconciled report is published. A later rerun writes one report for that date after the file is available.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| DAG appears but tasks remain queued | Check scheduler and worker logs, pool limits, task and DAG concurrency and whether the deployment has worker capacity. Compare queued with running and blocked dependencies. | [AWS guidance](https://docs.aws.amazon.com/mwaa/latest/userguide/t-apache-airflow-202.html) |
| DAG import fails after a package upgrade | Check Airflow and Python compatibility, requirements and plugins, source object versions and deployment errors. Verify that the selected model supports the operator before changing task logic. | [AWS guidance](https://docs.aws.amazon.com/mwaa/latest/userguide/working-dags-dependencies.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon MWAA Tutorial: Run Apache Airflow on AWS (Setup + First DAG Demo)](https://www.youtube.com/watch?v=HQQr9QILAao) | CloudDeepDive | 2021-01 | Environment setup and a first DAG from an independent walkthrough. |
| [How do I resolve tasks that are stuck in the running state in my Amazon MWAA environment?](https://www.youtube.com/watch?v=o4HCCFL4lh8) | Amazon Web Services | 2026-10 | Diagnose Airflow tasks stuck in a running state. |
| [Serverless Apache Airflow \| Serverless Office Hours](https://www.youtube.com/watch?v=SvKXhFVVbGY) | AWS Events | 2026-04 | MWAA Serverless architecture and workflow fit. |
| [Want to Be an AWS Data Engineer? Orchestration- How to setup Airflow in AWS OR MWAA\| Top 25 Question](https://www.youtube.com/watch?v=rHnKcmTKXOA) | Mukesh Singh | Unknown | Relate a managed Airflow setup to a data engineering pipeline. |

The managed-environment and Serverless videos describe different deployment models. Review the [current Serverless operators](https://docs.aws.amazon.com/mwaa/latest/mwaa-serverless-userguide/operators.html) before mapping the example DAG.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review DagS3Path, ExecutionRoleArn, RequirementsS3ObjectVersion and networking for a managed environment. Review the Serverless workflow definition and supported operators separately when selecting that option. | [CloudFormation MWAA Environment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-mwaa-environment.html) |
| Terraform AWS provider | Review Airflow release, execution role, source bucket and the impact of replacing the environment. | [Terraform mwaa_environment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/mwaa_environment) |
| AWS CLI and SDK | Inspect the request and response for `get-environment`. Compare service state and identifiers with those expected in the worked example. | [CLI get-environment](https://docs.aws.amazon.com/cli/latest/reference/mwaa/get-environment.html) · [Boto3 mwaa](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/mwaa.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation MWAA Environment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-mwaa-environment.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Give task execution only the data access required by the pipeline and protect DAG publication. Model network access to data dependencies, classify logs, and set ownership for backfills and report publication. [MWAA security](https://docs.aws.amazon.com/mwaa/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the reconciliation DAG with both validation prerequisites. |
| 2 | Work through the example | Predict December 7's outcome before and after the missing file arrives. |
| 3 | Check operational evidence | Compare the managed environment and Serverless model for the sample DAG and its operators. |

## Start-here bookmarks

- [User Guide](https://docs.aws.amazon.com/mwaa/latest/userguide/) for supported configurations.
- [DAGs and data intervals](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/dags.html) before reviewing the worked design.
- [DAG appears but tasks remain queued](https://docs.aws.amazon.com/mwaa/latest/userguide/t-apache-airflow-202.html) for the sample diagnostic.
