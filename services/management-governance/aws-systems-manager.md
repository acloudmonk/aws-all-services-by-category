# AWS Systems Manager

[Management & Governance](README.md) · [Amazon EC2](../compute/amazon-ec2.md) · [AWS CloudTrail](aws-cloudtrail.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

AWS Systems Manager provides operational tools for managing fleets, applying patches, and automating maintenance. Choose managed-node connectivity, patch coordination, and controlled operational access for a fleet. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/systems-manager/faq/) | Check common questions, availability, and product scope. |
| [Systems Manager API](https://docs.aws.amazon.com/systems-manager/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/systems-manager/pricing/) | Check billable use and costs of linked AWS resources. |
| [Systems Manager getting started](https://aws.amazon.com/systems-manager/getting-started/) | Review configuration and operations scenarios using the examples as reading material. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ssm.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Managed nodes](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html) | Agent health, IAM permissions, and network connectivity determine whether a node can register and receive work. |
| [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) | Prefer scoped sessions with explicit session logging requirements. Review log availability for the intended session type. |
| [Patch Manager and Automation](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager.html) | Separate patch baselines, scan and install choices, maintenance windows, and automation concurrency or error thresholds. |

### Patch a three-zone fleet

**Design exercise** using fictional inputs.

A fictional three-AZ app needs patches while keeping two healthy capacity slices. One node is managed but another has no recent check-in.

Scan baseline compliance and model staggered installation in canary then production groups. Diagnose the unmanaged node before claiming fleet coverage.

Wider parallelism shortens the window and increases disruption risk. Staging delays completion and makes rollback easier to isolate.

The plan reports managed scope, expected reboot behavior, health gates, and an owner for each excluded node.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An instance never registers | Check service Region, agent state, instance profile or approved management configuration, endpoint connectivity, and DNS. Verify the node is supported. | [AWS guidance](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-troubleshooting-managed-nodes.html) |
| A patch task targets fewer nodes than expected | Check managed-node registration, the window target filter and patch-group or baseline configuration separately. Review the invocation results before widening scope. | [Systems Manager Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Ep 1 \| AWS Systems Manager (SSM) Tutorial for Beginners \| Session Manager Hands-On Demo](https://www.youtube.com/watch?v=pMM16EMCx7Y) | Anything Cloud | 2026-07 | Session Manager walkthrough. |
| [AWS Systems Manager Tutorial - AWS SSM Concept + Demo](https://www.youtube.com/watch?v=XGnYZz8j4ng) | Cloud Guru | Unknown | Systems Manager tool overview. |

### Topic deep dives and walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Systems Manager: Manage at Scale](https://aws.amazon.com/video/watch/f600ef28976/) | Amazon Web Services | 2024-11 | Fleet management at scale. |
| [Install SSM Agent on EC2 Linux](https://aws.amazon.com/video/watch/07c0ffc2f1c/) | Amazon Web Services | 2025-08 | SSM Agent installation and registration. |
| [Automate Patching with AWS Systems Manager](https://aws.amazon.com/video/watch/6d5ece9fe39/) | Amazon Web Services | 2024-11 | Patch automation. |
| [Back to Basics: Automating Patching of EC2 Instances Using Systems Manager](https://www.youtube.com/watch?v=MhfKh35fols) | Amazon Web Services | 2022-07 | Patch workflow and fleet operating choices. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review MaxConcurrency, MaxErrors, and targets. Use separate roles for interactive access and approved automation. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ssm-maintenancewindowtask.html) |
| Terraform AWS provider | Review task targets, implementation role, concurrency and error threshold. Keep patch and interactive access policies independent. | [Terraform ssm_maintenance_window_task](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ssm_maintenance_window_task) |
| AWS CLI and SDK | Read managed-node registration, agent version, platform and ping status. Use task invocations to investigate patch and automation outcomes separately. | [CLI describe-instance-information](https://docs.aws.amazon.com/cli/latest/reference/ssm/describe-instance-information.html) · [Boto3 ssm](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ssm.html) |
| CI/CD or operational review | Review a fictional patch run with a canary batch, an error threshold and a local rollback decision. Verify the intended fleet membership before widening the rollout. | [Systems Manager Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Node permissions, patch and session boundaries | Restrict Run Command and Session Manager permissions to approved scope. Consider endpoint dependencies, session evidence, and changes during incident recovery. [AWS architecture or security guidance](https://docs.aws.amazon.com/systems-manager/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between managed nodes and session manager in this service. |
| 2 | Work through [Patch a three-zone fleet](#patch-a-three-zone-fleet). | Identify why a sample node is unmanaged and sequence a fictional patch rollout with a rollback checkpoint. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “An instance never registers”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html) for the supported workflow and the prerequisites.
- [Managed nodes](https://docs.aws.amazon.com/systems-manager/latest/userguide/ssm-agent.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/systems-manager/latest/userguide/fleet-manager-troubleshooting-managed-nodes.html) when reviewing the fictional symptom.
