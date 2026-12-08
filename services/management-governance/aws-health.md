# AWS Health

[Management & Governance](README.md) · [AWS User Notifications](aws-user-notifications.md) · [AWS Organizations](aws-organizations.md)

AWS Health reports AWS operational events and how they may affect accounts and resources. Distinguish public service health from account-specific impact and decide how impacted teams receive events. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/health/latest/ug/what-is-aws-health.html) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/health/) | Check common questions, availability, and product scope. |
| [Health API and access requirements](https://docs.aws.amazon.com/health/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/awshealth.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Public and account views](https://docs.aws.amazon.com/health/latest/ug/aws-health-dashboard-status.html) | The public status view helps identify broad service events. Account information provides context about affected resources or upcoming changes where available. |
| [Event routing](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) | Use EventBridge event details to route operational follow-up. Read deduplication and regional delivery guidance before designing the rule. |

### Scheduled maintenance

**Design exercise** using fictional inputs.

A fictional Health event names two affected resources in different teams’ inventory.

Map affected entity identifiers to ownership. Route scheduled changes separately from active incidents and preserve the event ARN in the handoff.

Broad filters simplify capture and increase noise. Narrow filters require testing against event variants and policy changes.

Both teams receive one translatable work item. Operators can reconcile updates from the same event rather than generating duplicate incidents.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| A Health notification did not reach the team | Check event type, scope and Region, filter pattern, target permissions, and whether an existing event update was deduplicated. [AWS guidance](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details. The written reference below covers topics with limited public video coverage.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Health \| Amazon Web Services](https://www.youtube.com/watch?v=pKpwN3dQSmo) | Amazon Web Services | AWS Health overview. |

Use the [AWS Health EventBridge guide](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) for event routing and deduplication cases.

## DevOps and infrastructure as code

Inspect EventPattern and target delivery settings. Define how the consumer handles repeated versions of a Health event. [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-events-rule.html)

## Security and enterprise architecture

Choose who can see organization Health detail and assign owners to scheduled maintenance before approving alert subscriptions. [AWS architecture or security guidance](https://docs.aws.amazon.com/health/latest/ug/aggregate-events.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between public and account views and event routing in this service. |
| 2 | Classify three fictional Health events by urgency and route each to an owner. |
| 3 | Use the sample symptom, “A Health notification did not reach the team”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/health/latest/ug/what-is-aws-health.html) for the supported workflow and the prerequisites.
- [Public and account views](https://docs.aws.amazon.com/health/latest/ug/aws-health-dashboard-status.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) when reviewing the fictional symptom.
