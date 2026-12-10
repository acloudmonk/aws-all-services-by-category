# AWS Control Tower

[Management & Governance](README.md) · [AWS Organizations](aws-organizations.md) · [AWS Config](aws-config.md) · [AWS CloudTrail](aws-cloudtrail.md)

AWS Control Tower sets up and governs a multi-account AWS environment with predefined controls. Plan a landing zone, organizational unit enrollment, and the placement of preventive and detective controls. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/controltower/faqs/) | Check common questions, availability, and product scope. |
| [Control Tower API](https://docs.aws.amazon.com/controltower/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/controltower/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/controltower.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Landing zone and account lifecycle](https://docs.aws.amazon.com/controltower/latest/userguide/planning-your-deployment.html) | Choose governed Regions, account and OU structure, and operational owners. Account provisioning and enrollment have explicit prerequisites. |
| [Control behavior](https://docs.aws.amazon.com/controltower/latest/controlreference/controls.html) | Preventive controls block covered actions, detective controls report noncompliance, and proactive controls evaluate covered resource configurations before provisioning. |

### Govern an existing development OU

**Design exercise** using fictional inputs.

A fictional company has a clean test OU and an older development OU with uncertain configuration.

Pilot required controls in the test OU and inspect account-enrollment prerequisites before extending them to existing accounts. Agree on evidence ownership and exceptions.

A wider initial enrollment improves coverage sooner and raises the risk of conflicts. A phased rollout takes longer and limits disruption.

The design identifies which control applies where and which conflicts must be resolved before enrollment.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Control or account operation fails | Check the target OU enrollment state, selected Regions, role access and prerequisites, and ongoing operations. Review the underlying service error before retrying. | [AWS guidance](https://docs.aws.amazon.com/controltower/latest/userguide/troubleshooting.html) |
| A delegated platform team cannot bring a new account under governance | Check the target OU enrollment, account eligibility and affected operation status. Determine whether the issue belongs to Account Factory, a baseline or the control itself. | [Enrolling accounts](https://docs.aws.amazon.com/controltower/latest/userguide/enroll-account.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Control Tower Tutorial (HANDS ON)](https://www.youtube.com/watch?v=IHJJ07avrNA) | Cloud Guru | 2022-06 | Control Tower setup walkthrough. |
| [AWS Control Tower Tutorial: How to Set Up a Landing Zone](https://www.youtube.com/watch?v=qsrn_QuYWOI) | DevOps4Solutions | 2025-06 | Landing zone setup. |
| [Scaling Compliance with AWS Control Tower](https://aws.amazon.com/video/watch/a0142a27cca/) | Amazon Web Services | 2024-11 | Controls and compliance at scale. |
| [AWS re:Invent 2021 - Customizing and scaling your AWS Control Tower environment](https://www.youtube.com/watch?v=fDtxiBW_J8I) | AWS Events | 2021-12 | Historical customization and scaling architecture. |
| [Provision and Customize Accounts in Control Tower Using Terraform \| Amazon Web Services](https://www.youtube.com/watch?v=eDbNvHz02dk) | Amazon Web Services | 2021-12 | Follow the Account Factory for Terraform customization workflow. Identify the account request input, pipeline ownership and evidence for a successful customization. |
| [AWS AFT Tutorial for Beginners \| Automating Account Creation with Terraform](https://www.youtube.com/watch?v=Y5zKAjKibEU) | DevOps4Solutions | 2025-06 | Use an independent AFT walkthrough to trace an account request and subsequent customization. Verify current Control Tower and Terraform prerequisites in the AWS guide. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the control identifier, target OU, and any control parameters in a sample deployment diff. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-controltower-enabledcontrol.html) |
| Terraform AWS provider | Review control identifier, OU and parameters together. Verify the Control Tower version and baseline requirements before enabling the control. | [Terraform controltower_control](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/controltower_control) |
| AWS CLI and SDK | Read the enabled controls on the target OU. Review current control state, drift and any account or enrollment operation separately. | [CLI list-enabled-controls](https://docs.aws.amazon.com/cli/latest/reference/controltower/list-enabled-controls.html) · [Boto3 controltower](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/controltower.html) |
| CI/CD or operational review | Map fictional account requests to enrolled OUs and approved controls. Review how a failed enrollment or drift detection affects the account handoff. | [Control Tower controls](https://docs.aws.amazon.com/controltower/latest/userguide/controls.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Administrative roles and organizational control scope | Keep landing zone administration small and define who maintains logging, audit, account vending, and drift response. [AWS architecture or security guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/designing-control-tower-landing-zone/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between landing zone and account lifecycle and control behavior in this service. |
| 2 | Work through [Govern an existing development OU](#govern-an-existing-development-ou). | Map three fictional governance requirements to control behaviors and explain onboarding order. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Control or account operation fails”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) for the supported workflow and the prerequisites.
- [Landing zone and account lifecycle](https://docs.aws.amazon.com/controltower/latest/userguide/planning-your-deployment.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/controltower/latest/userguide/troubleshooting.html) when reviewing the fictional symptom.
