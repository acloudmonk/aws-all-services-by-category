# AWS Well-Architected Tool

[Management & Governance](README.md) · [AWS Well-Architected Agent](aws-well-architected-agent.md) · [AWS Resilience Hub](aws-resilience-hub.md)

AWS Well-Architected Tool guides structured workload reviews against the AWS Well-Architected Framework. Run a structured workload review and turn identified risks into owned improvement items. References reviewed December 9, 2026.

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Review answers are stale | Check workload owner, lens version, scope, and milestone dates. Ask for current workload evidence before reusing an old assessment. | [AWS guidance](https://docs.aws.amazon.com/wellarchitected/latest/userguide/) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Navigating Best Practices with the AWS Well-Architected Tool \| Amazon Web Services](https://www.youtube.com/watch?v=n4BTqappip0) | Amazon Web Services | 2021-10 | Official Well-Architected Tool walkthrough. |
| [Scaling AWS Well-Architected Best Practices](https://aws.amazon.com/video/watch/538ef2211a4/) | Amazon Web Services | 2024-11 | Scaling architecture reviews. |
| [AWS Well-Architected Tool: 5 Things You Must Know](https://www.youtube.com/watch?v=Ak5k-DPBW48) | Gokce DB | 2023-04 | Review concepts and practical considerations. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect workload scope, ownership, lenses and environment attributes before creating a review record. | [CloudFormation Workload](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-wellarchitected-workload.html) |
| Configuration and scope review | Treat review state and milestones as evidence records. Reference the related change request or reviewed template property. | [Implementation reference](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateMilestone.html) |
| Terraform AWS Cloud Control provider | Review the named workload and selected lenses against the approved inventory. Keep lens answers and milestones as separately reviewed records. | [Terraform wellarchitected_workload](https://registry.terraform.io/providers/hashicorp/awscc/latest/docs/resources/wellarchitected_workload) |
| AWS CLI and SDK | Read milestone dates and workload identity. Tie any answer changes to the architecture version reviewed and the owner of the associated improvement. | [CLI list-milestones](https://docs.aws.amazon.com/cli/latest/reference/wellarchitected/list-milestones.html) · [Boto3 wellarchitected](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/wellarchitected.html) |
| CI/CD or operational review | Review a fictional milestone against an architecture change and a known risk. Confirm when to update the answers and who owns each accepted improvement. | [CreateMilestone API](https://docs.aws.amazon.com/wellarchitected/latest/APIReference/API_CreateMilestone.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Workload review and improvement ownership | Use explicit ownership and keep reliable evidence for the rationale and risk decisions. Review whether sharing these details exposes sensitive architecture. [AWS architecture or security guidance](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between workloads and lenses and milestones and improvement in this service. |
| 2 | Work through [Review a fictional checkout app](#review-a-fictional-checkout-app). | Score one fictional reliability question and name a measurable improvement and accountable owner. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Review answers are stale”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/wellarchitected/latest/userguide/tool.html) for the supported workflow and the prerequisites.
- [Workloads and lenses](https://docs.aws.amazon.com/wellarchitected/latest/userguide/) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/wellarchitected/latest/userguide/) when reviewing the fictional symptom.
