# AWS Well-Architected Agent

[Management & Governance](README.md) · [AWS Well-Architected Tool](aws-well-architected-tool.md) · [AWS Resilience Hub](aws-resilience-hub.md)

AWS Well-Architected Agent generates architecture optimization recommendations based on a workload and its business goals. The service is in preview. Evaluate an AI-assisted architecture finding against source evidence and workload requirements. References reviewed December 8, 2026.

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

| Symptom | First checks |
| --- | --- |
| A recommendation references a resource outside scope | Check the inventory, context, integration scope, and the evidence behind the finding. Reclassify unsupported conclusions as open questions. [AWS guidance](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details. The written reference below covers topics with limited public video coverage.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Navigating Best Practices with the AWS Well-Architected Tool \| Amazon Web Services](https://www.youtube.com/watch?v=n4BTqappip0) | Amazon Web Services | Related context on the Well-Architected Tool review process. |

The recording gives related context on structured reviews. Use the [official Agent preview walkthrough](https://aws.amazon.com/blogs/aws/announcing-aws-well-architected-agent-an-ai-powered-intelligence-to-optimize-your-cloud-environment-preview/) for the Agent workflow and current limitations.

## DevOps and infrastructure as code

Identify supported ways to supply architecture context. Review any proposed changes through the workload’s existing IaC process. [Implementation reference](https://aws.amazon.com/about-aws/whats-new/2026/11/transform-well-architected-agent/)

## Security and enterprise architecture

Keep sensitive architecture evidence scoped, record who accepts risk, and review recommended changes for impact before planning them. [AWS architecture or security guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between preview scope and evidence and validation in this service. |
| 2 | Validate one sample finding against stated assumptions and propose a measurable acceptance test. |
| 3 | Use the sample symptom, “A recommendation references a resource outside scope”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) for the supported workflow and the prerequisites.
- [Preview scope](https://aws.amazon.com/blogs/aws/announcing-aws-well-architected-agent-an-ai-powered-intelligence-to-optimize-your-cloud-environment-preview/) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/wellarchitected/latest/userguide/agent.html) when reviewing the fictional symptom.
