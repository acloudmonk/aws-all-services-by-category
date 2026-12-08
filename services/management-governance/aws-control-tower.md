# AWS Control Tower

[Management & Governance](README.md) · [AWS Organizations](aws-organizations.md) · [AWS Config](aws-config.md) · [AWS CloudTrail](aws-cloudtrail.md)

AWS Control Tower sets up and governs a multi-account AWS environment with predefined controls. Plan a landing zone, organizational unit enrollment, and the placement of preventive and detective controls. References reviewed December 8, 2026.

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

| Symptom | First checks |
| --- | --- |
| Control or account operation fails | Check the target OU enrollment state, selected Regions, role access and prerequisites, and ongoing operations. Review the underlying service error before retrying. [AWS guidance](https://docs.aws.amazon.com/controltower/latest/userguide/troubleshooting.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Control Tower Tutorial (HANDS ON)](https://www.youtube.com/watch?v=IHJJ07avrNA) | Cloud Guru | Control Tower setup walkthrough. |
| [AWS Control Tower Tutorial: How to Set Up a Landing Zone](https://www.youtube.com/watch?v=qsrn_QuYWOI) | DevOps4Solutions | Landing zone setup. |
| [Scaling Compliance with AWS Control Tower](https://aws.amazon.com/video/watch/a0142a27cca/) | Amazon Web Services | Controls and compliance at scale. |
| [AWS re:Invent 2021 - Customizing and scaling your AWS Control Tower environment](https://www.youtube.com/watch?v=fDtxiBW_J8I) | AWS Events | Historical customization and scaling architecture. |

## DevOps and infrastructure as code

Review the control identifier, target OU, and any control parameters in a sample deployment diff. [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-controltower-enabledcontrol.html)

## Security and enterprise architecture

Keep landing zone administration small and define who maintains logging, audit, account vending, and drift response. [AWS architecture or security guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/designing-control-tower-landing-zone/)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between landing zone and account lifecycle and control behavior in this service. |
| 2 | Map three fictional governance requirements to control behaviors and explain onboarding order. |
| 3 | Use the sample symptom, “Control or account operation fails”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) for the supported workflow and the prerequisites.
- [Landing zone and account lifecycle](https://docs.aws.amazon.com/controltower/latest/userguide/planning-your-deployment.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/controltower/latest/userguide/troubleshooting.html) when reviewing the fictional symptom.
