# AWS License Manager

[Management & Governance](README.md) · [AWS Organizations](aws-organizations.md) · [Amazon EC2](../compute/amazon-ec2.md)

AWS License Manager tracks software license usage and applies license rules to supported AWS deployments. Choose how to model license limits and determine where inventory or enforcement is incomplete. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/license-manager/latest/userguide/license-manager.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/license-manager/faqs/) | Check common questions, availability, and product scope. |
| [License Manager API](https://docs.aws.amazon.com/license-manager/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/license-manager/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/licensemanager.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Self-managed license rules](https://docs.aws.amazon.com/license-manager/latest/userguide/license-configurations.html) | Model the license counting unit and scope from applicable terms. Keep inventory coverage and enforcement behavior visible. |
| [Organization inventory](https://docs.aws.amazon.com/license-manager/latest/userguide/settings.html) | Multi-account visibility requires the relevant integrations and permissions. Reconcile observed usage with the procurement system. |

### Licensed worker pool

**Design exercise** using fictional inputs.

The organization has a fictional per-core software agreement and wants to track eligible EC2 instances.

Represent the approved counting rules and link the right workload inventory. Review whether a soft alert or supported hard enforcement fits the change process.

Hard enforcement may block scale-out. Alerts provide flexibility and require an owner to respond.

The sample report shows accounted-for cores, inaccessible accounts, and who can approve remediation.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| License usage undercounts running hosts | Check association and discovery rules, regional organization coverage, and whether the inventory identifies the software and license unit correctly. | [AWS guidance](https://docs.aws.amazon.com/license-manager/latest/userguide/inventory.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS License Manager](https://www.youtube.com/watch?v=bmyizvdYYsQ) | Amazon Web Services | 2019-02 | License Manager foundation. |
| [Configuring Microsoft Remote Desktop Services using subscription licenses with AWS License Manager](https://www.youtube.com/watch?v=B9mFLC8uIFg) | Amazon Web Services | 2024-11 | RDS user-based subscription example. |
| [Deploy Microsoft Office on Amazon EC2](https://aws.amazon.com/video/watch/2afe0b7ce73/) | Amazon Web Services | 2024-11 | Microsoft Office license-backed deployment example. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and scope review | Review LicenseCountingType and LicenseCountHardLimit for impact on capacity and compliance workflows. | [Implementation reference](https://docs.aws.amazon.com/license-manager/latest/APIReference/API_CreateLicenseConfiguration.html) |
| Terraform AWS provider | Review counting type, affinity or tenancy rules and enforcement settings before connecting the policy to a workload. Reconcile untracked instances separately. | [Terraform licensemanager_license_configuration](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/licensemanager_license_configuration) |
| AWS CLI and SDK | Read license configuration state and counting rules. Reconcile associations and discovered usage with the license owner's authoritative inventory. | [CLI list-license-configurations](https://docs.aws.amazon.com/cli/latest/reference/license-manager/list-license-configurations.html) · [Boto3 license-manager](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/license-manager.html) |
| CI/CD or operational review | Compare usage from a fictional inventory with the declared license limit. Have the license owner review exceptions and whether a hard limit could block capacity. | [License configuration API](https://docs.aws.amazon.com/license-manager/latest/APIReference/API_CreateLicenseConfiguration.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| License rule ownership and enforcement | Give procurement owners read access and control rule changes. Keep agreement interpretation with the license owner. [AWS architecture or security guidance](https://docs.aws.amazon.com/license-manager/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between self-managed license rules and organization inventory in this service. |
| 2 | Work through [Licensed worker pool](#licensed-worker-pool). | Calculate usage from a small fictional host inventory and identify untracked coverage. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “License usage undercounts running hosts”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/license-manager/latest/userguide/license-manager.html) for the supported workflow and the prerequisites.
- [Self-managed license rules](https://docs.aws.amazon.com/license-manager/latest/userguide/license-configurations.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/license-manager/latest/userguide/inventory.html) when reviewing the fictional symptom.
