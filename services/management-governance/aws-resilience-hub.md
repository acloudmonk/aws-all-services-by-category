# AWS Resilience Hub

[Management & Governance](README.md) · [Amazon Data Lifecycle Manager](amazon-data-lifecycle-manager.md) · [AWS Well-Architected Tool](aws-well-architected-tool.md)

AWS Resilience Hub evaluates application resilience against recovery objectives and recommends improvements. Define workload recovery objectives and evaluate an assessment against real operational assumptions. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/resilience-hub/) | Check common questions, availability, and product scope. |
| [Resilience Hub API](https://docs.aws.amazon.com/resilience-hub/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/resilience-hub/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/resiliencehub.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Application model](https://docs.aws.amazon.com/resilience-hub/latest/userguide/applications.html) | Record the application components and dependencies the assessment covers. Check import and support limits before interpreting the result. |
| [Recovery objectives](https://docs.aws.amazon.com/resilience-hub/latest/userguide/resiliency-policies.html) | RTO is the allowable recovery duration. RPO is the allowable age of data loss. Compare each objective with the relevant disruption model. |

### Restore the reporting system

**Design exercise** using fictional inputs.

The fictional reporting workload has a 60-minute RTO and 15-minute RPO. Its only confirmed backup runs daily.

Map the app and stateful dependencies, then identify why a daily snapshot schedule cannot meet a 15-minute data-loss target by itself.

Frequent protection or replication adds expense and complexity. A daily backup provides a recovery path with different objectives.

A remediation decision identifies the gap and what a separate restore validation must measure.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Assessment appears more favorable than expected | Check application coverage, policy version, unsupported dependencies, and actual recovery timings. Review the evidence behind estimates. | [AWS guidance](https://docs.aws.amazon.com/resilience-hub/latest/userguide/resil-assessments.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS Resilience Hub \| Amazon Web Services](https://www.youtube.com/watch?v=_OTTCOjWqPo) | Amazon Web Services | 2021-11 | Service introduction. |
| [Manage Application Resilience with AWS Resilience Hub, Part 1 \| Amazon Web Services](https://www.youtube.com/watch?v=Hp9waMg2258) | Amazon Web Services | 2022-04 | Application resilience walkthrough, part 1. |
| [Manage Application Resilience with AWS Resilience Hub, Part 2 \| Amazon Web Services](https://www.youtube.com/watch?v=NTvtkWlosjo) | Amazon Web Services | 2022-04 | Application resilience walkthrough, part 2. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review disruption categories and RTO and RPO values as business requirements, then map outputs to operational tasks. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-resiliencehub-resiliencypolicy.html) |
| Terraform AWS provider | Version recovery objectives by disruption category. Review the application component inventory separately so a missing dependency cannot make the result appear healthier. | [Terraform resiliencehub_resiliency_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/resiliencehub_resiliency_policy) |
| AWS CLI and SDK | Compare assessment time, result and policy with the current modeled inventory. Treat a real restore drill as separate recovery evidence. | [CLI list-app-assessments](https://docs.aws.amazon.com/cli/latest/reference/resiliencehub/list-app-assessments.html) · [Boto3 resiliencehub](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/resiliencehub.html) |
| CI/CD or operational review | Compare a fictional application's RTO and RPO with a timed backup-and-restore sequence. Record the first failed dependency and the owner of the resulting improvement. | [Resiliency policy reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-resiliencehub-resiliencypolicy.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Recovery objectives and evidence ownership | Give app and data owners explicit recovery responsibilities. Validate backups and failover assumptions in the team’s approved process. [AWS architecture or security guidance](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between application model and recovery objectives in this service. |
| 2 | Work through [Restore the reporting system](#restore-the-reporting-system). | Compare fictional RTO and RPO with a backup and restoration timeline and explain the first gap. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Assessment appears more favorable than expected”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html) for the supported workflow and the prerequisites.
- [Application model](https://docs.aws.amazon.com/resilience-hub/latest/userguide/applications.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/resilience-hub/latest/userguide/resil-assessments.html) when reviewing the fictional symptom.
