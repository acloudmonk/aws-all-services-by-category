# AWS Data Pipeline

[Analytics](README.md) · [Amazon EMR](amazon-emr.md) · [AWS Glue](aws-glue.md) · [AWS Step Functions](../application-integration/aws-step-functions.md)

AWS Data Pipeline schedules data movement and processing with dependencies and execution resources. AWS limits onboarding to existing customers. Existing definitions can inform migration to supported alternatives. Read a legacy scheduled pipeline and plan a testable, reversible transfer to supported orchestration. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/what-is-datapipeline.html) | Learn the service model and supported workflows. |
| [Availability and migration guidance](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/migration.html) | Review onboarding restrictions and supported migration options. |
| [Pricing](https://aws.amazon.com/datapipeline/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/datapipeline/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/datapipeline.html) | Check supported Regions, connectivity, and design limits. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Existing schedules and resources](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/what-is-datapipeline.html) | Identify schedule, activation, data nodes, activities and runtime ownership in an existing pipeline. Check current availability before deciding how to learn a workflow. |
| [Migration path](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/migration.html) | Choose orchestration, execution and schedule components for the replacement. Compare retries, dependencies, output naming and failure evidence. |

### Move a fictional nightly report from a legacy pipeline

**Design exercise** using fictional inputs.

A synthetic pipeline starts an EMR transformation after a daily S3 input lands and publishes a report. The team wants a supported replacement with equivalent cutoffs.

Inventory the dependency, activity and execution identity, then model an alternative such as Step Functions with scheduled triggers. Compare output and retry behavior across two synthetic days before retiring the old schedule.

A period of comparison costs extra operations. Cutover requires explicit ownership and should prevent duplicate processing and ambiguous report publication.

Draw the path from an input-readiness check to the EMR job and report publish step. For the synthetic missing-input day, the replacement should stop before the job. After retry, only one approved output version should be advertised. Compare these paths before disabling the legacy trigger.

The fixture compares valid output, a missing input day, and rerun convergence. The replacement can take over on a known boundary.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Legacy report did not run | Check schedule time and activation, expected input path and dependency checks, activity logs and role access. Compare that behavior with the replacement design. | [AWS guidance](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/migration.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

Use the historical recordings to inspect an existing workflow. Use the AWS migration guide for current replacement choices.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Data pipeline \| AWS Tutorial](https://www.youtube.com/watch?v=jvdgnWZZiQo) | Rai Gurukul | 2020-10 | Review the legacy pipeline model in a historical tutorial. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Process Web Logs with AWS Data Pipeline, Amazon EMR, and Hive](https://www.youtube.com/watch?v=rsh5F66wI9c) | Amazon Web Services | 2013-01 | Read an older pipeline definition alongside the worked example. |
| [Building ETL Pipelines on AWS](https://aws.amazon.com/video/watch/70a2e19f5a3/) | Amazon Web Services | 2024-11 | Compare modern ETL pipeline choices as background for migration. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Use the legacy definition as evidence for dependencies and execution scopes. Map the resulting transition and rollback into the replacement workflow’s reviewed files. | [Data Pipeline CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-datapipeline-pipeline.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform datapipeline_pipeline](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/datapipeline_pipeline) |
| AWS CLI and SDK | Inspect the request and response for `describe-pipelines`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-pipelines](https://docs.aws.amazon.com/cli/latest/reference/datapipeline/describe-pipelines.html) · [Boto3 datapipeline](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/datapipeline.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Data Pipeline CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-datapipeline-pipeline.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Protect old execution identities and outputs until migration is reviewed. Assign ownership for validation, cutover, and retiring scheduled resources and access. [Data Pipeline migration](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/migration.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | List the legacy schedule and dependency contract. |
| 2 | Work through the example | Compare missing-file behavior in two orchestration designs. |
| 3 | Check operational evidence | Define a cutover and rollback condition. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/what-is-datapipeline.html) for the service model and capabilities.
- [Existing schedules and resources](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/what-is-datapipeline.html) for the first design decision.
- [Migration path](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/migration.html) for the next workflow or operating concern.
