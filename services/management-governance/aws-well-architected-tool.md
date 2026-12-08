# AWS Well-Architected Tool

[Management & Governance](README.md) · [AWS Well-Architected Agent](aws-well-architected-agent.md) · [AWS Resilience Hub](aws-resilience-hub.md)

AWS Well-Architected Tool guides structured workload reviews against the AWS Well-Architected Framework. Run a structured workload review and turn identified risks into owned improvement items. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/tool.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/well-architected-tool/faqs/) | Check common questions, availability, and product scope. |
| [Well-Architected API](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/well-architected-tool/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/wellarchitected.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Workloads and lenses](https://docs.aws.amazon.com/wellarchitected/latest/userguide/) | Set a workload boundary and choose the lenses relevant to the workload. Attach reasoning and evidence to review answers. |
| [Milestones and improvement](https://docs.aws.amazon.com/wellarchitected/latest/userguide/) | Use a milestone for a point-in-time comparison and map improvement items to an owner, due date, and acceptance criteria. |

### Review a fictional checkout app

**Design exercise** using fictional inputs.

A team needs a design review before a seasonal release and has evidence for monitoring and backups but no recovery timing.

Answer the relevant questions from the workload evidence. Record missing recovery evidence and set a milestone before starting improvements.

A broad review reveals cross-pillar interactions. A focused first pass can produce actions faster when the scope is explicit.

The team creates an improvement list and knows which change or evidence is needed before reassessing risk.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Review answers are stale | Check workload owner, lens version, scope, and milestone dates. Ask for current workload evidence before reusing an old assessment. [AWS guidance](https://docs.aws.amazon.com/wellarchitected/latest/userguide/) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Navigating Best Practices with the AWS Well-Architected Tool \| Amazon Web Services](https://www.youtube.com/watch?v=n4BTqappip0) | Amazon Web Services | Official Well-Architected Tool walkthrough. |
| [Scaling AWS Well-Architected Best Practices](https://aws.amazon.com/video/watch/538ef2211a4/) | Amazon Web Services | Scaling architecture reviews. |
| [AWS Well-Architected Tool: 5 Things You Must Know](https://www.youtube.com/watch?v=Ak5k-DPBW48) | Gokce DB | Review concepts and practical considerations. |

## DevOps and infrastructure as code

Treat review state and milestones as evidence records. Reference the related change request or reviewed template property. [Implementation reference](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateMilestone.html)

## Security and enterprise architecture

Use explicit ownership and keep reliable evidence for the rationale and risk decisions. Review whether sharing these details exposes sensitive architecture. [AWS architecture or security guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between workloads and lenses and milestones and improvement in this service. |
| 2 | Score one fictional reliability question and name a measurable improvement and accountable owner. |
| 3 | Use the sample symptom, “Review answers are stale”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/tool.html) for the supported workflow and the prerequisites.
- [Workloads and lenses](https://docs.aws.amazon.com/wellarchitected/latest/userguide/) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/wellarchitected/latest/userguide/) when reviewing the fictional symptom.
