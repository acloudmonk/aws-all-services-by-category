# AWS Resilience Hub

[Management & Governance](README.md) · [Amazon Data Lifecycle Manager](amazon-data-lifecycle-manager.md) · [AWS Well-Architected Tool](aws-well-architected-tool.md)

AWS Resilience Hub evaluates application resilience against recovery objectives and recommends improvements. Define workload recovery objectives and evaluate an assessment against real operational assumptions. References reviewed December 8, 2026.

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

| Symptom | First checks |
| --- | --- |
| Assessment appears more favorable than expected | Check application coverage, policy version, unsupported dependencies, and actual recovery timings. Review the evidence behind estimates. [AWS guidance](https://docs.aws.amazon.com/resilience-hub/latest/userguide/resil-assessments.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Introduction to AWS Resilience Hub \| Amazon Web Services](https://www.youtube.com/watch?v=_OTTCOjWqPo) | Amazon Web Services | Service introduction. |
| [Manage Application Resilience with AWS Resilience Hub, Part 1 \| Amazon Web Services](https://www.youtube.com/watch?v=Hp9waMg2258) | Amazon Web Services | Application resilience walkthrough, part 1. |
| [Manage Application Resilience with AWS Resilience Hub, Part 2 \| Amazon Web Services](https://www.youtube.com/watch?v=NTvtkWlosjo) | Amazon Web Services | Application resilience walkthrough, part 2. |

## DevOps and infrastructure as code

Review disruption categories and RTO and RPO values as business requirements, then map outputs to operational tasks. [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-resiliencehub-resiliencypolicy.html)

## Security and enterprise architecture

Give app and data owners explicit recovery responsibilities. Validate backups and failover assumptions in the team’s approved process. [AWS architecture or security guidance](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between application model and recovery objectives in this service. |
| 2 | Compare fictional RTO and RPO with a backup and restoration timeline and explain the first gap. |
| 3 | Use the sample symptom, “Assessment appears more favorable than expected”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html) for the supported workflow and the prerequisites.
- [Application model](https://docs.aws.amazon.com/resilience-hub/latest/userguide/applications.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/resilience-hub/latest/userguide/resil-assessments.html) when reviewing the fictional symptom.
