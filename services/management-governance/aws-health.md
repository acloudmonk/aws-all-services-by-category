# AWS Health

[Management & Governance](README.md) · [AWS User Notifications](aws-user-notifications.md) · [AWS Organizations](aws-organizations.md)

AWS Health reports AWS operational events and how they may affect accounts and resources. Distinguish public service health from account-specific impact and decide how impacted teams receive events. References reviewed December 9, 2026.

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A Health notification did not reach the team | Check event type, scope and Region, filter pattern, target permissions, and whether an existing event update was deduplicated. | [AWS guidance](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) |
| An already routed maintenance event returns as another ticket | Compare event ARN, affected account and update time. Distinguish a later update to the same event from a new issue in the destination. | [Health events with EventBridge](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Health \| Amazon Web Services](https://www.youtube.com/watch?v=pKpwN3dQSmo) | Amazon Web Services | 2025-03 | AWS Health overview. |
| [AWS Supports You \| Exploring AWS Health Aware ServiceNow Integration](https://www.youtube.com/watch?v=NRtWX9Ijt9Y) | Amazon Web Services | 2023-01 | Follow an integration example to identify the Health event, delivery owner and evidence that an authorized response workflow received it. |
| [AWS Supports You - Getting Started with AWS Health Aware (AHA)](https://www.youtube.com/watch?v=v3Pobmx9zIg) | Amazon Web Services | 2021-09 | Review the historical AWS Health Aware routing example. Map event updates to team ownership and use current EventBridge documentation for exact delivery and filter behavior. |

Use the [AWS Health EventBridge guide](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) for event routing and deduplication cases.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect EventPattern and target delivery settings. Define how the consumer handles repeated versions of a Health event. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-events-rule.html) |
| Terraform AWS provider | Declare the EventBridge routing rule and its destinations. Compare account and organization event handling, destination permissions and duplicate-event logic. | [Terraform cloudwatch_event_rule](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudwatch_event_rule) |
| AWS CLI and SDK | Check event scope, lifecycle and event ARN. Research affected entities separately for an account-specific event and verify destination delivery using EventBridge evidence. | [CLI describe-events](https://docs.aws.amazon.com/cli/latest/reference/health/describe-events.html) · [Boto3 health](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/health.html) |
| CI/CD or operational review | Replay synthetic event updates, including a changed status and a duplicate delivery. Check owner routing, account impact and deduplication before promotion. | [Monitoring Health events with EventBridge](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Account visibility and event ownership | Choose who can see organization Health detail and assign owners to scheduled maintenance before approving alert subscriptions. [AWS architecture or security guidance](https://docs.aws.amazon.com/health/latest/ug/aggregate-events.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between public and account views and event routing in this service. |
| 2 | Work through [Scheduled maintenance](#scheduled-maintenance). | Classify three fictional Health events by urgency and route each to an owner. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “A Health notification did not reach the team”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/health/latest/ug/what-is-aws-health.html) for the supported workflow and the prerequisites.
- [Public and account views](https://docs.aws.amazon.com/health/latest/ug/aws-health-dashboard-status.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/health/latest/ug/cloudwatch-events-health.html) when reviewing the fictional symptom.
