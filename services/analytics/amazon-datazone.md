# Amazon DataZone

[Analytics](README.md) · [AWS Glue](aws-glue.md) · [AWS Lake Formation](aws-lake-formation.md) · [Amazon SageMaker](amazon-sagemaker.md)

DataZone is a catalog and workflow for publishing and subscribing to data assets. Access depends on how the underlying asset grants permission. Model publication, discovery, subscription and actual data access as separate stages with explicit owners. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/datazone/latest/userguide/) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/datazone/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/datazone/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/datazone/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/datazone.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/datazone/latest/userguide/getting-started.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Domains, projects and assets](https://docs.aws.amazon.com/datazone/latest/userguide/datazone-concepts.html) | Use domain and project boundaries to organize owners, metadata, and approved consumption environments. Link technical schema to a business meaning people can discover. |
| [Subscriptions and actual grants](https://docs.aws.amazon.com/datazone/latest/userguide/discover-subscribe-consume-data.html) | A published asset can receive subscription requests and approvals. Check how grants are fulfilled and which underlying permissions the consumer actually receives. |

### Publish the curated checkout report

**Design exercise** using fictional inputs.

The analytics producer has a one-row-per-order snapshot. The Finance team wants to discover it and request approved use.

Publish the schema, owner, refresh policy, grain and intended use. Model approval in a consumer project and trace how permissions are granted for the selected asset type.

A catalog helps discovery and ownership. The workspace and underlying data authorization need their own checks and review.

Walk the same test identity through discovery, approval, and a first query. A visible `checkout_curated` entry confirms publication. An approved request paired with a failed query should send the reviewer to the grant status and the underlying table's owner.

The fixture can identify the correct catalog asset and distinguish a pending subscription from a completed approved access path.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Subscription is approved but the query is denied | Check the subscriber project and environment identity, asset publication state, the grant's fulfillment, and the integration's permission layers. | [AWS guidance](https://docs.aws.amazon.com/datazone/latest/userguide/discover-subscribe-consume-data.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon DataZone \| Amazon Web Services](https://www.youtube.com/watch?v=4bSM12nPynE) | Amazon Web Services | 2023-10 | Orient yourself to business catalogs and data consumers. |
| [What is Amazon DataZone? \| Amazon Web Services](https://www.youtube.com/watch?v=CnWuS-KNjPM) | Amazon Web Services | 2023-10 | Connect domains, data producers, and consumers. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Publish AWS Glue Tables to Amazon DataZone \| Amazon Web Services](https://www.youtube.com/watch?v=JiaIL7ftMH0) | Amazon Web Services | 2023-10 | See how a producer publishes an asset to the catalog. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Build a data catalog solution for both business and technical users with Amazon DataZone & AWS Glue](https://www.youtube.com/watch?v=33Ixkts1FZw) | Amazon Web Services | 2024-04 | Walk through a data governance use case. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review domain and project ownership, environment configuration and technical metadata sources. Keep review and access evidence attached to the asset lifecycle. | [CloudFormation DataZone Project](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-datazone-project.html) |
| Terraform AWS provider | Review the domain, project ownership and any dependent environment or subscription setup. | [Terraform datazone_project](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/datazone_project) |
| AWS CLI and SDK | Inspect the request and response for `get-project`. Compare service state and identifiers with those expected in the worked example. | [CLI get-project](https://docs.aws.amazon.com/cli/latest/reference/datazone/get-project.html) · [Boto3 datazone](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/datazone.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation DataZone Project](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-datazone-project.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit publisher and grant permissions and treat raw data as a separately governed asset. Document revocation and who audits access or updates business definitions. [DataZone security](https://docs.aws.amazon.com/datazone/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Write owner, grain and freshness metadata. |
| 2 | Work through the example | Walk a subscription approval and grant check. |
| 3 | Check operational evidence | Explain what the consumer can inspect before receiving data access. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/datazone/latest/userguide/) for the service model and capabilities.
- [Domains, projects and assets](https://docs.aws.amazon.com/datazone/latest/userguide/datazone-concepts.html) for the first design decision.
- [Subscriptions and actual grants](https://docs.aws.amazon.com/datazone/latest/userguide/discover-subscribe-consume-data.html) for the next workflow or operating concern.
