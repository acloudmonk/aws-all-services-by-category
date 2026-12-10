# AWS assistant

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Q Developer](../developer-tools/amazon-q-developer.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

The AWS assistant is the conversational assistant in the AWS Management Console. AWS previously called the console experience Amazon Q Developer. Use the AWS Management Console assistant as a reference and diagnostic aid with explicit verification of proposed actions. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/assistant/latest/userguide/what-is.html) | Read the core service model and supported workflows. |
| [Product overview and pricing](https://aws.amazon.com/products/assistant/) | AWS lists console conversation at no additional charge. Related AWS resource costs depend on the resources used. |
| [Getting started](https://docs.aws.amazon.com/assistant/latest/userguide/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Console assistant abilities](https://docs.aws.amazon.com/assistant/latest/userguide/using-assistant.html) | Distinguish a documentation question from a resource or operational investigation. A user needs the appropriate account and permissions to see resource-specific evidence. |
| [Naming and documentation](https://aws.amazon.com/about-aws/whats-new/2026/11/q-developer-renamed-aws-assistant/) | Use current console documentation for workflows previously shown as Amazon Q Developer in the console. IDE-focused tooling has its own guide. |

### Review a fictional billing investigation response

**Design exercise** using fictional inputs.

A team asks why a training environment's sample spend increased. A mock answer offers two unsupported estimates and links to an official billing topic. There is no live account access in the exercise.

Mark each response claim as supported by the mock cost report, linked documentation, or requiring more evidence. Move any proposed action through normal review before it could affect resources.

A conversational summary can reduce time spent finding references and can confuse Regions, services, or time windows. Ask for scope and reconcile numbers with the report owner.

The reviewer discards the unsupported estimates and records which report dimensions would verify the cost change.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Resource answer conflicts with the provided evidence | Compare the timeframe, Region, resource scope and permissions in the request. Open the authoritative source and verify whether it supports the specific claim. | [AWS guidance](https://docs.aws.amazon.com/assistant/latest/userguide/using-assistant.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

The recordings are historical console walkthroughs under the Amazon Q name. Refer to the current AWS assistant guide for supported behavior and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Q: AI Assistant for AWS](https://aws.amazon.com/video/watch/19ae78412a5/) | Amazon Web Services | 2024-11 | Study the historical console assistant overview under the Amazon Q name. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Q Developer operational investigations \| Amazon Web Services](https://www.youtube.com/watch?v=Yvv056_RVqs) | Amazon Web Services | 2025-03 | Review operational investigation evidence in the older console walkthrough. |

The console videos use the previous service name. For current navigation and resource investigation, use the [AWS assistant user guide](https://docs.aws.amazon.com/assistant/latest/userguide/using-assistant.html).

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Record reviewed troubleshooting steps in a version-controlled runbook. Keep any console or resource changes in the relevant service workflow. | [AWS assistant getting started](https://docs.aws.amazon.com/assistant/latest/userguide/getting-started.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS assistant getting started](https://docs.aws.amazon.com/assistant/latest/userguide/getting-started.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Set review ownership for resource access and suggested changes. Keep account identifiers and sensitive support details out of shared examples or screenshots. [AWS assistant user guide](https://docs.aws.amazon.com/assistant/latest/userguide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Classify a documentation question versus an account investigation. |
| 2 | Work through the example | Verify three sample claims from independent evidence. |
| 3 | Check operational evidence | Identify the proper review path for a proposed change. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/assistant/latest/userguide/what-is.html) for service boundaries and terminology.
- [Console assistant abilities](https://docs.aws.amazon.com/assistant/latest/userguide/using-assistant.html) for the first design decision.
- [Naming and documentation](https://aws.amazon.com/about-aws/whats-new/2026/11/q-developer-renamed-aws-assistant/) for a workflow or operating concern to review next.
