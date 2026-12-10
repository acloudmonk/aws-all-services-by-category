# AWS Greenlight

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md) · [Amazon Nova Act](amazon-nova-act.md) · [AWS Context](../analytics/aws-context.md)

AWS Greenlight for Agents is in preview. It helps review proposed tool policies and validate their enforcement when used with supported integrations. Review policy drafts, verified boundaries and approval evidence for a bounded AI agent while the service is in preview. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/greenlight/faqs/) | Check common questions and service scope. |
| [First agent policy walkthrough](https://docs.aws.amazon.com/greenlight/latest/userguide/getting-started.html) | Review the steps and constraints of a supported preview workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Preview scope and deployment targets](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) | Check current supported Regions, integrations and policy deployment targets before designing a production dependency. |
| [Rule drafting and verification](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html) | Review generated policy drafts against approved business rules and sample tool calls. Check combinations of authorized actions as well as individual calls, and resolve conflicts before approval. |
| [Limitations and enforcement boundaries](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html) | Verify which tools, network paths and policy targets are within scope. Review an explicit approval and rollback approach for policy changes during preview. |

### Review read-only inventory policy rules

**Design exercise** using fictional inputs.

A mock catalog assistant may read stock level for approved stores. It may not alter stock records or transfer data to another destination. A conflicting draft would permit general requests to the stock tool.

Write an allow rule for the specific read action and scope and review the conflict using synthetic tool traces. Bring update and out-of-scope destination actions to the approval table.

A restrictive scope protects the data boundary and may block legitimate new workflows until owners approve changes. Record deliberate exceptions before allowing additional scope.

| Synthetic agent action | Expected decision |
| --- | --- |
| Read inventory in the approved store. | Allow. |
| Change the inventory quantity. | Deny. |
| Send inventory data outside the approved destination. | Deny. |

The table is a design fixture to review an intended policy. A live deployment additionally needs the relevant policy verification and a permitted execution target.

The approved-store read is permitted by the toy policy. The update and unapproved destination are blocked and recorded for review.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Expected read is blocked | Compare the requested tool, scope, generated policy and deployment target. Check preview limitations before broadening any approved access. | [AWS guidance](https://docs.aws.amazon.com/greenlight/latest/userguide/troubleshooting.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

The introductory video covers the preview launch. Current requirements, capabilities and limits are documented in the user guide and FAQ.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Greenlight - Trust agents for your most complex tasks](https://www.youtube.com/watch?v=nbVJU3Egxbc) | Amazon Web Services | 2026-12 | See the AWS preview introduction to drafting, checking and enforcing agent rules. |

Dedicated recordings beyond the preview introduction were scarce. Read the official [first policy walkthrough](https://docs.aws.amazon.com/greenlight/latest/userguide/getting-started.html) and [preview limitations](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html) for deeper coverage.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version source policies and expected tool decisions. Require review before publishing a changed policy and preserve the prior approved version for comparison. | [Greenlight setup and review workflow](https://docs.aws.amazon.com/greenlight/latest/userguide/setting-up.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Greenlight setup and review workflow](https://docs.aws.amazon.com/greenlight/latest/userguide/setting-up.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign a rule owner, review identity and execution boundaries, and monitor rejected or ambiguous tool requests. Keep the backing service authorization in place. [Greenlight limitations](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Turn one business instruction into a testable rule. |
| 2 | Work through the example | Compare three simulated tool decisions and resolve the conflict. |
| 3 | Check operational evidence | Identify who can approve and deploy a policy change. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html) for service boundaries and terminology.
- [Preview scope and deployment targets](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/) for the first design decision.
- [Limitations and enforcement boundaries](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html) for a workflow or operating concern to review next.
