# AWS Systems Manager Incident Manager

[Management & Governance](README.md) · [Amazon CloudWatch](amazon-cloudwatch.md) · [AWS Systems Manager](aws-systems-manager.md)

AWS Systems Manager Incident Manager coordinates incident response plans, responder contacts, and incident events. **Availability** existing customers only. This lesson applies to existing customers and covers transition planning. Review a legacy response plan and specify how the same escalation and evidence would work in another tool. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/incident-manager/latest/userguide/what-is-incident-manager.html) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/systems-manager/features/incident-manager/) | Check common questions, availability, and product scope. |
| [Incident Manager API](https://docs.aws.amazon.com/incident-manager/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/incident-manager.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Response plans and contacts](https://docs.aws.amazon.com/incident-manager/latest/userguide/response-plans.html) | Legacy response plans tie incident defaults, contact escalation, and runbooks to the event flow. Inventory how each plan is invoked. |
| [Onboarding constraints](https://docs.aws.amazon.com/incident-manager/latest/userguide/incident-manager-availability-change.html) | AWS stopped accepting new customers on November 7, 2025. Learn from public examples and use a migration design for new workflows. |

### Escalation transfer

**Design exercise** using fictional inputs.

A fictional existing installation pages primary and backup responders and passes an alarm URL to a runbook.

Compare the old response plan with the replacement workflow, preserving coverage, retries, acknowledgements, and a safe fallback.

Using both routes briefly can validate parity. It requires deduplication to avoid double paging.

A synthetic incident triggers the intended escalation in the paper design. Evidence and named ownership survive the handoff.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Escalation skips a responder | Review the plan’s contact order, schedule, target permissions, and whether the incident or notification reached an earlier acknowledgement state. [AWS guidance](https://docs.aws.amazon.com/incident-manager/latest/userguide/contacts.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Introducing Incident Manager from AWS Systems Manager \| Amazon Web Services](https://www.youtube.com/watch?v=I6lScgh4qds) | Amazon Web Services | Historical Incident Manager introduction. |
| [AWS Systems Manager Incident Manager \| Overview and Hands-on Demo](https://www.youtube.com/watch?v=iM06FdxPJDc) | ImTechnos | Historical response plan walkthrough. |
| [AWS Systems Manager Incident Manager - AWS Virtual Workshops](https://www.youtube.com/watch?v=KNOc0DxuBSY) | AWS Developers | Historical workshop demonstration. |

## DevOps and infrastructure as code

Translate engagements and runbook parameters into the replacement’s reviewed definitions. [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ssmincidents-responseplan.html)

## Security and enterprise architecture

Keep escalation contacts private and make runbook permissions independent of the right to acknowledge a page. [AWS architecture or security guidance](https://docs.aws.amazon.com/incident-manager/latest/userguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between response plans and contacts and onboarding constraints in this service. |
| 2 | Trace a fictional incident from trigger through escalation to handoff using sample timestamps. |
| 3 | Use the sample symptom, “Escalation skips a responder”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/incident-manager/latest/userguide/what-is-incident-manager.html) for the supported workflow and the prerequisites.
- [Response plans and contacts](https://docs.aws.amazon.com/incident-manager/latest/userguide/response-plans.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/incident-manager/latest/userguide/contacts.html) when reviewing the fictional symptom.
