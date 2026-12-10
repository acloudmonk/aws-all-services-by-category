# AWS Ops Agent (formerly AWS DevOps Agent)

[Management & Governance](README.md) · [Amazon CloudWatch](amazon-cloudwatch.md) · [AWS CloudTrail](aws-cloudtrail.md)

AWS Ops Agent (formerly AWS DevOps Agent) investigates incidents and recommends reliability or operational improvements using workload context. Define an incident investigation scope and review the evidence that supports an agent’s proposed explanation. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/devopsagent/latest/userguide/) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/ops-agent/) | Check common questions, availability, and product scope. |
| [Product updates](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/ops-agent/pricing/) | Check billable use and costs of linked AWS resources. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Agent Space and context](https://aws.amazon.com/ops-agent/resources/) | Define the environment, incident context, and approved integrations. Review how operators can trace a finding back to source evidence. |
| [Product history](https://aws.amazon.com/blogs/mt/aws-ops-agent-evolution-of-aws-devops-agent/) | Older demos use the AWS DevOps Agent name. Read the current AWS Ops Agent documentation to confirm the scope and behavior described. |

### Competing release hypotheses

**Design exercise** using fictional inputs.

A fictional incident can be explained by a release change or a dependency outage. Sample logs include an incomplete timeline.

Give the simulated investigation the release, telemetry, and incident context. Require a human reviewer to check timestamps and verify the strongest evidence before acting.

More data sources may improve correlation and expand access scope. Start with evidence relevant to the incident.

The analysis records candidate causes and unknowns, with independent evidence required for any remedial change.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Relevant alert is absent from the summary | Review the connected data source, time window, access grants, and source coverage. Check the original event timeline. | [AWS guidance](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS DevOps Agent \| Amazon Web Services](https://www.youtube.com/watch?v=fMQfzwS0prQ) | Amazon Web Services | 2025-12 | Product introduction under the former AWS DevOps Agent name. |
| [How to Set Up AWS DevOps Agent: Complete Agent Space Configuration Tutorial](https://www.youtube.com/watch?v=uB77qXrM3jk) | CloudDeepDive | 2026-01 | Historical Agent Space setup walkthrough. |
| [Diving Deep on AWS DevOps Agent \| AWS Tech Tales](https://www.youtube.com/watch?v=uFgGARWSCWk) | AWS Events | 2026-04 | Detailed investigation workflow shown under the former AWS DevOps Agent name. |

Use the [current AWS Ops Agent resources](https://aws.amazon.com/ops-agent/resources/) for the renamed product and current integration coverage.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and scope review | Document Agent Space ownership, integration scope, and the approval path from a proposed action to an operational change. | [Implementation reference](https://aws.amazon.com/ops-agent/resources/) |
| AWS CLI and SDK | Read the Agent Space identity and configuration. Compare the associated telemetry sources and approved access before accepting evidence from an investigation. | [CLI get-agent-space](https://docs.aws.amazon.com/cli/latest/reference/devops-agent/get-agent-space.html) · [GetAgentSpace API](https://docs.aws.amazon.com/devopsagent/latest/APIReference/API_GetAgentSpace.html) |
| CI/CD or operational review | For a synthetic incident, review approved telemetry scope and reproduce one supporting observation from a separate source. Assign a human owner to accept, revise or close the proposed diagnosis. | [AWS Ops Agent resources](https://aws.amazon.com/ops-agent/resources/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Integration access and review authority | Limit telemetry access and separate incident investigation from approval to apply fixes. [AWS architecture or security guidance](https://docs.aws.amazon.com/devopsagent/latest/userguide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between agent space and context and product history in this service. |
| 2 | Work through [Competing release hypotheses](#competing-release-hypotheses). | Evaluate a fictional investigation summary and ask for evidence that could falsify its leading hypothesis. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Relevant alert is absent from the summary”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/devopsagent/latest/userguide/) for the supported workflow and the prerequisites.
- [Agent Space and context](https://aws.amazon.com/ops-agent/resources/) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html) when reviewing the fictional symptom.
