# AWS Trusted Advisor

[Management & Governance](README.md) · [AWS Compute Optimizer](aws-compute-optimizer.md) · [AWS Well-Architected Tool](aws-well-architected-tool.md)

AWS Trusted Advisor inspects AWS environments and recommends improvements in areas such as cost and security. Triage a recommendation by applicability, impact, access plan, and owner. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/premiumsupport/technology/trusted-advisor/) | Check common questions, availability, and product scope. |
| [Trusted Advisor API](https://docs.aws.amazon.com/trustedadvisor/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/premiumsupport/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/trustedadvisor-pas.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Checks and recommendations](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor-check-reference.html) | Check the supported sources, refresh behavior and check criteria. Treat findings as triage inputs with documented assumptions. |
| [Access and organization view](https://docs.aws.amazon.com/awssupport/latest/user/organizational-view.html) | Confirm the current support plan, permissions, and organizational access before relying on a multi-account report. |

### Triage three fictional findings

**Design exercise** using fictional inputs.

A shared report flags a possible availability issue, a cost opportunity, and a warning already covered by a team exception.

Record the business impact, current evidence, and owner for each item. Prioritize the availability issue and validate the cost estimate.

Automatic ticketing saves time. Untuned filters can generate duplicate or misassigned work.

The backlog contains decisions and evidence, including the documented reason for a deferred item.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| A check is missing or stale | Verify the support plan and access, check refresh timestamp and criteria, and confirm organization or account scope. [AWS guidance](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Trusted Advisor \| Amazon Web Services](https://www.youtube.com/watch?v=uEIrFbesvP8) | Amazon Web Services | Trusted Advisor check overview. |
| [AWS Trusted Advisor - AWS SCS-C03](https://www.youtube.com/watch?v=6S7gfI9JnhQ) | Cybr | Exam-oriented explanation of check types. |
| [AWS re:Invent 2023 - Optimizing with AWS Trusted Advisor and AWS Well-Architected Framework (SUP311)](https://www.youtube.com/watch?v=oq8eppXs880) | AWS Events | Architecture improvement using Trusted Advisor and Well-Architected. |

## DevOps and infrastructure as code

Review available listing operations and prerequisite access. Map recommendation identifiers to your change backlog. [Implementation reference](https://docs.aws.amazon.com/trustedadvisor/latest/APIReference/Welcome.html)

## Security and enterprise architecture

Limit access to sensitive account metadata. Route approved changes to the workload owner and preserve evidence of closure. [AWS architecture or security guidance](https://docs.aws.amazon.com/awssupport/latest/user/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between checks and recommendations and access and organization view in this service. |
| 2 | Rank three fictional findings and explain what data is required before closing each one. |
| 3 | Use the sample symptom, “A check is missing or stale”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html) for the supported workflow and the prerequisites.
- [Checks and recommendations](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor-check-reference.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/awssupport/latest/user/trusted-advisor.html) when reviewing the fictional symptom.
