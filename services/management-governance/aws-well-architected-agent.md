# AWS Well-Architected Agent

[Management & Governance](README.md) · [AWS Well-Architected Tool](aws-well-architected-tool.md) · [AWS Resilience Hub](aws-resilience-hub.md)

AWS Well-Architected Agent generates architecture optimization recommendations based on a workload and its business goals. The service is in preview. Evaluate an AI-assisted architecture finding against source evidence and workload requirements. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-well-architected-agent/) | Check common questions, availability, and product scope. |
| [Framework reference](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) | Check available operations, properties, or workflow prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Preview scope](https://aws.amazon.com/blogs/aws/announcing-aws-well-architected-agent-an-ai-powered-intelligence-to-optimize-your-cloud-environment-preview/) | Review supported integrations and preview terms before assuming production availability. Treat suggested changes as review inputs. |
| [Evidence and validation](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) | Map each finding to a workload requirement, its evidence, and an associated framework question or best practice. |

### Review a draft architecture finding

**Design exercise** using fictional inputs.

A fictional finding proposes changing a report pipeline deployment and claims the system will meet its availability target.

Compare the proposed change with the actual workload assumptions, failure modes, and recovery timeline. Request missing evidence before approving changes.

A faster first pass helps identify issues. Human review is needed to check local constraints and the effect of a proposal.

The finding becomes an actionable improvement, a documented exception, or an open question with evidence needed.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A recommendation references a resource outside scope | Check the inventory, context, integration scope, and the evidence behind the finding. Reclassify unsupported conclusions as open questions. | [AWS guidance](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Navigating Best Practices with the AWS Well-Architected Tool \| Amazon Web Services](https://www.youtube.com/watch?v=n4BTqappip0) | Amazon Web Services | 2021-10 | Related context on the Well-Architected Tool review process. |
| [AWS Well-Architected Agent Enters Public Preview](https://www.youtube.com/watch?v=_SYLpM7IC_0) | Inboxsmith | 2026-10 | Review the public preview announcement, then compare its scope with the current AWS guide before using the preview as evidence for a workload decision. |
| [AWS re:Invent 2024 - Are you well-architected? (TNC206)](https://www.youtube.com/watch?v=jtjEWlGkwjQ) | AWS Events | 2024-12 | Use this Well-Architected review session as background on gathering evidence and prioritizing trade-offs. Consult the preview guide for the agent workflow. |

The recording gives related context on structured reviews. Use the [official Agent preview walkthrough](https://aws.amazon.com/blogs/aws/announcing-aws-well-architected-agent-an-ai-powered-intelligence-to-optimize-your-cloud-environment-preview/) for the Agent workflow and current limitations.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and scope review | Identify supported ways to supply architecture context. Review any proposed changes through the workload’s existing IaC process. | [Implementation reference](https://aws.amazon.com/about-aws/whats-new/2026/11/transform-well-architected-agent/) |
| CI/CD or operational review | Use a fictional workload review to trace each recommended change to architecture evidence, a measurable acceptance criterion and an owner. Version the reviewed IaC change separately from the recommendation. | [Well-Architected Agent guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Review scope and evidence oversight | Keep sensitive architecture evidence scoped, record who accepts risk, and review recommended changes for impact before planning them. [AWS architecture or security guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between preview scope and evidence and validation in this service. |
| 2 | Work through [Review a draft architecture finding](#review-a-draft-architecture-finding). | Validate one sample finding against stated assumptions and propose a measurable acceptance test. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “A recommendation references a resource outside scope”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) for the supported workflow and the prerequisites.
- [Preview scope](https://aws.amazon.com/blogs/aws/announcing-aws-well-architected-agent-an-ai-powered-intelligence-to-optimize-your-cloud-environment-preview/) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) when reviewing the fictional symptom.
