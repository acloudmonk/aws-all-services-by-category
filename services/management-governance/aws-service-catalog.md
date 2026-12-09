# AWS Service Catalog

[Management & Governance](README.md) · [AWS CloudFormation](aws-cloudformation.md) · [AWS Organizations](aws-organizations.md)

AWS Service Catalog publishes approved infrastructure templates and products for repeatable self-service provisioning. Publish an approved infrastructure product with clear access, versioning, and launch constraints. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/introduction.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/servicecatalog/faqs/) | Check common questions, availability, and product scope. |
| [Service Catalog API](https://docs.aws.amazon.com/servicecatalog/latest/APIReference/) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/servicecatalog/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/servicecatalog.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Portfolio, product, and version](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/what-is_concepts.html) | A portfolio groups products and controls access. Versions capture provisioning artifacts. Users provision approved products under configured constraints. |
| [Launch constraints](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/constraints-launch.html) | An IAM role can supply authorized provisioning capabilities. Review the template’s actual required permissions and the end user’s permitted actions. |

### Standard application bucket

**Design exercise** using fictional inputs.

A platform team wants developers to request a private, encrypted report bucket with approved settings.

Publish a reviewed CloudFormation product version in a portfolio. Add a scoped launch role and validate retention parameters for production.

A curated product improves consistency. Platform owners must maintain versions and a migration path for provisioned products.

Developers can choose approved inputs. The portfolio owner can trace which version was available and what its launch role could change.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Product launches for an admin but fails for a developer | Check portfolio association, product version, constraints, launch role trust, and underlying stack events. | [AWS guidance](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/constraints-launch.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS Service Catalog](https://www.youtube.com/watch?v=A6-jv3gZa4U) | Amazon Web Services | 2021-06 | Portfolio and product overview. |
| [Using AWS Service Catalog - Part 1 - SCS-C03](https://www.youtube.com/watch?v=QCzKFcZFDDA) | Cybr | 2026-03 | Service Catalog walkthrough. |
| [AWS re:Invent 2020: Manage your AWS Service Catalog portfolios like an expert](https://www.youtube.com/watch?v=lVfXkWHAtR8) | AWS Events | 2021-02 | Portfolio design and administrative constraints at scale. |

Use the [AWS administrator guide to launch constraints](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/constraints-launch.html) for the role and provisioning workflow.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review ProductId, PortfolioId, and role identity as part of platform release review. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-servicecatalog-launchroleconstraint.html) |
| Terraform AWS provider | Review portfolio, product and launch role together. Check template changes and role trust before enabling an updated provisioning artifact. | [Terraform servicecatalog_constraint](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/servicecatalog_constraint) |
| AWS CLI and SDK | Inspect provisioned-product status and deployed artifact. Compare caller access, launch constraint and underlying stack events before retrying a failed launch. | [CLI describe-provisioned-product](https://docs.aws.amazon.com/cli/latest/reference/servicecatalog/describe-provisioned-product.html) · [Boto3 servicecatalog](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/servicecatalog.html) |
| CI/CD or operational review | Review one fictional developer launch and one denied request. Check the portfolio grant, launch role, artifact version and expected stack owner before publishing. | [Service Catalog launch constraints](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/constraints-launch.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Portfolio access and launch role | Keep portfolio publishing and artifact modification controlled. Review approved versions and constrain cross-account sharing. [AWS architecture or security guidance](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between portfolio, product, and version and launch constraints in this service. |
| 2 | Work through [Standard application bucket](#standard-application-bucket). | Map a sample developer request to portfolio access, launch role, and expected stack result. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Product launches for an admin but fails for a developer”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/introduction.html) for the supported workflow and the prerequisites.
- [Portfolio, product, and version](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/what-is_concepts.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/servicecatalog/latest/adminguide/constraints-launch.html) when reviewing the fictional symptom.
