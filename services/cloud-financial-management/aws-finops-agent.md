# AWS Ops Agent for FinOps (preview)

[Cloud Financial Management](README.md) · [AWS Cost Explorer](aws-cost-explorer.md) · [AWS Cost Anomaly Detection](aws-cost-anomaly-detection.md) · [AWS Organizations](../management-governance/aws-organizations.md)

AWS Ops Agent for FinOps, formerly AWS FinOps Agent, is an agent for investigating cost changes and evaluating optimization opportunities. The service remained in preview when reviewed. Learn to scope an investigation, check which evidence supports its conclusions and hand off actions to the responsible owner.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Current preview guide](https://docs.aws.amazon.com/finops-agent/latest/userguide/what-is.html) · [FinOps FAQ](https://aws.amazon.com/finops-agent/faqs/) · [December 2026 rename and organization support](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) | Confirm the current service name, availability and supported workflows. |
| [Getting started and prerequisites](https://docs.aws.amazon.com/finops-agent/latest/userguide/getting-started.html) · [Using the web application](https://docs.aws.amazon.com/finops-agent/latest/userguide/how-do-i-interact-with-the-agent.html) · [Adding the FinOps specialist](https://docs.aws.amazon.com/finops-agent/latest/userguide/connecting-to-ops-agent.html) | Read the service model and prerequisites. |
| [AWS Ops Agent pricing](https://aws.amazon.com/ops-agent/pricing/) · [FinOps FAQ](https://aws.amazon.com/finops-agent/faqs/) · [current preview announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) | And the  for preview and access-path terms. AWS lists the preview in US East (N. Virginia). Use the  to verify availability and access |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Cost questions and investigations | Give the agent a precise period and cost scope. Ask it to show billing dimensions, cost basis and evidence. A ranked driver identifies where to investigate. Workload or deployment evidence is needed to confirm causation. | [Asking about costs](https://docs.aws.amazon.com/finops-agent/latest/userguide/cost-inquiry.html) |
| Agent scope and integration surface | Compare the dedicated web application with the FinOps specialist in AWS Ops Agent. Review supported data and allowed interactions for the selected setup. In an organization, confirm which accounts are included and scope the agent's delegated access deliberately. | [Web application](https://docs.aws.amazon.com/finops-agent/latest/userguide/how-do-i-interact-with-the-agent.html) · [FinOps specialist](https://docs.aws.amazon.com/finops-agent/latest/userguide/connecting-to-ops-agent.html) · [Organization support](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) |
| Validate optimization proposals | Check measurement coverage, resource ownership, whether the change affects capacity, and the baseline used for a savings estimate. Compare the recommendation with operational constraints and existing commitments before passing it to someone who can approve it. | [FinOps use cases](https://docs.aws.amazon.com/finops-agent/latest/userguide/chatting-with-finops-agent.html) |

### Review an agent cost finding with independent evidence

**Verification** Design exercise.

- **Requirements.** A fictional team needs to explain a $120 increase in weekly costs and prioritize a follow-up without changing production.
- **Design.** Compare the proposed explanations with a paper billing report. The fictional report shows Compute up $100 and Storage up $20. It has complete account scope but has no resource saturation metrics and no deployment evidence.
- **Trade-off.** Billing groups can narrow the search quickly. Infrastructure changes still need service evidence, a named owner and approval.
- **Expected result.** Accept Compute as the primary observed driver. Hold a deployment claim until someone checks change records. Route a proposed resize to capacity and change review.

| Prepared finding | Evidence to request | Decision |
| --- | --- | --- |
| Compute accounts for $100 of the $120 increase | Match period, billing basis and account in the report. Reconcile contributions to the total. | Accept the observed driver |
| A deployment caused the increase | Find deployment timing and usage changes for the affected workload | Gather causal evidence |
| Resizing will save $65 next week | Inspect capacity and traffic history, discounts and the sizing recommendation | Send for engineering review and approval |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The agent's total differs from Cost Explorer | Compare time period, date boundaries, billing scope, metric and freshness. Validate grouped totals independently. | [Asking about costs](https://docs.aws.amazon.com/finops-agent/latest/userguide/cost-inquiry.html) |
| A member account is missing | Check enabled organization scope, role permissions and selected account context. | [Organization support](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) |
| The proposed savings lack an identifiable baseline | Ask for resource scope and assumptions, then compare with workload data and commitment coverage before acting. | [FinOps use cases](https://docs.aws.amazon.com/finops-agent/latest/userguide/chatting-with-finops-agent.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS FinOps Feature Launches & Enhancements: Idle Recommendations, Credit Controls, AWS FinOps Agent](https://www.youtube.com/watch?v=P5CC-WMwm8w) | FinOps Foundation | 2026-07 | Focus on the preview discussion and the cost-analysis scenarios. |
| [Agentic Operations Foundations - Module 4 - Cost Management](https://www.youtube.com/watch?v=eflczOYnqxQ) | Amazon Web Services | 2026-11 | Place agent-assisted cost investigations in an operating workflow. |
| [How can I use Cost Explorer to analyze my spending and usage?](https://www.youtube.com/watch?v=8oF4yDWA3qA) | Amazon Web Services | 2023-10 | Use it as a companion walkthrough for verifying cost claims independently. |

The launch and training videos cover the preview and cost workflow. Use the [current organization announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) and [FinOps specialist guide](https://docs.aws.amazon.com/finops-agent/latest/userguide/connecting-to-ops-agent.html) for newer cross-account behavior and setup details.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version investigation prompts, expected evidence fields and synthetic evaluation cases. Record billing scope, period, cost metric and tool version with each investigation. |  |
| Configuration and change review | Keep optimization changes in the affected workload repository. Review diffs and rollback plans in the usual pipeline. Use the [FinOps specialist guide](https://docs.aws.amazon.com/finops-agent/latest/userguide/connecting-to-ops-agent.html) to confirm which interfaces support the intended workflow. |  |
| CI/CD or operational review | Use this expected result as the acceptance check. Accept Compute as the primary observed driver. Hold a deployment claim until someone checks change records. Route a proposed resize to capacity and change review. | [FinOps specialist guide](https://docs.aws.amazon.com/finops-agent/latest/userguide/connecting-to-ops-agent.html) |

## Security and enterprise architecture

- Review the agent permission model and restrict organization scope to approved accounts. Validate reviewer access to evidence and protect monetary reports and account identifiers before sharing findings. [Creating an agent](https://docs.aws.amazon.com/finops-agent/latest/userguide/creating-an-agent.html)
- Separate investigation from authorization to resize or purchase commitments. Keep approved changes and their actual cost and reliability effects traceable. [FinOps use cases](https://docs.aws.amazon.com/finops-agent/latest/userguide/chatting-with-finops-agent.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the [current preview guide](https://docs.aws.amazon.com/finops-agent/latest/userguide/what-is.html) and compare the web application and specialist entry points. |
| 2 | Work through the [local design review](#review-an-agent-cost-finding-with-independent-evidence), then specify a query and one independent observation that could confirm or disprove the deployment claim. |
| 3 | List who can view findings, approve the suggested resize and verify its outcome. |

## Start-here bookmarks

- [Current preview guide](https://docs.aws.amazon.com/finops-agent/latest/userguide/what-is.html) for service scope.
- [Asking about costs](https://docs.aws.amazon.com/finops-agent/latest/userguide/cost-inquiry.html) for investigation design.
- [Organization announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-finops/) for the name and cross-account scope.
