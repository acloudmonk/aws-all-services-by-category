# Amazon WorkSpaces Core

[End User Computing](README.md) · [Amazon WorkSpaces](amazon-workspaces.md) · [Amazon DCV](amazon-dcv.md) · [Amazon EC2](../compute/amazon-ec2.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

WorkSpaces Core supplies virtual desktop infrastructure to supported third-party VDI platforms. Compare Core Bundles and Core Managed Instances, then trace which team owns desktop entitlements, provisioning, network access and recovery.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [WorkSpaces Core partner administration guide](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) | Read the service model and prerequisites. |
| [VDI partners FAQ](https://aws.amazon.com/workspaces/vdi-partners/faqs/) | Review common use cases and operating constraints. |
| [VDI partner pricing](https://aws.amazon.com/workspaces/vdi-partners/pricing/) | Check the cost model and billing dimensions. |
| [WorkSpaces Core partner integration guide](https://docs.aws.amazon.com/workspaces-core/latest/pg/) | Read the service model and prerequisites. |
| [WorkSpaces service quotas for Bundles](https://docs.aws.amazon.com/workspaces/latest/adminguide/workspaces-limits.html) | Confirm limits, endpoint scope and Regional availability. |
| [Managed Instances prerequisites](https://docs.aws.amazon.com/workspaces-core/latest/pg/prerequisites.html) | Read the service model and prerequisites. |
| [WorkSpaces Instances endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/wsp-instances.html) · [partner administration guides](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) | For Managed Instances. Confirm the partner and deployment option using the |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Core Bundles versus Core Managed Instances | Bundles combine compute, storage and an operating system and support persistent desktops in the documented partner integrations. Managed Instances uses EC2 instances in the customer's account and can support persistent and nonpersistent desktops. Match the deployment option to current partner support and Region before designing the image. | [Core Bundles versus Core Managed Instances](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) |
| Partner control plane and user profiles | The partner platform owns user entitlement and session routing for the selected deployment. Establish what happens to profiles after reassignment or nonpersistent session termination. Use the partner's deployment guidance for profile location, identity and application ownership. | [Partner control plane and user profiles](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) |
| Managed instance lifecycle | A Managed Instances deployment exposes EC2 resources in the customer account. The Core SDK handles lifecycle operations such as launching and terminating. Review which operations the partner and customer can perform using EC2 APIs and which require the Core interface. | [Managed instance lifecycle](https://docs.aws.amazon.com/workspaces-core/latest/pg/instance-architecture.html) |
| Partner IAM and reachability | Scope the partner integration roles and pass-role relationships for the chosen deployment. Record which network opens a session, where identity is evaluated and how both providers collect evidence when provisioning succeeds but access fails. | [Partner IAM and reachability](https://docs.aws.amazon.com/workspaces-core/latest/pg/auth-permissions.html) |
| Capacity and commercial boundary | Compare the Core fee, underlying infrastructure where applicable, and partner licensing. Review persistent and nonpersistent usage patterns and validate the required image, capacity, profile and networking options with the supported partner. | [Capacity and commercial boundary](https://aws.amazon.com/workspaces/vdi-partners/pricing/) |

### Plan a fictional partner VDI pilot

**Verification** Design exercise.

- **Requirements.** A group of ten developers uses an existing VDI broker, with user profiles and tools already governed there. The pilot needs a rollback path and an operational owner for each layer.
- **Design.** Use the current partner guide to choose a supported Core deployment option. Pilot two users with a versioned image and profile checks. Confirm how the partner broker registers hosts, allocates desktop sessions and signals underlying instance failures.
- **Trade-off.** Reusing the broker preserves existing operations and adds a partner-to-AWS provisioning boundary. It also requires support and cost visibility from both sides.
- **Expected result.** Both pilot users launch their assigned desktops and retain the expected profile behavior. A simulated host-registration failure escalates to the component owner with evidence.

| Stage | Owner or evidence |
| --- | --- |
| User assignment | Broker records the assigned policy and desktop or pool. |
| Underlying launch | WorkSpaces Core or partner operation evidence shows that a bundle or Managed Instance exists. |
| Host registration and user session | The broker sees the host as ready, and the user receives the expected desktop and profile. |
| Pilot rollback | Support returns users to their existing desktop path with the same profile validation. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The desktop exists and is missing from the broker inventory | Compare the supported placement, agent or registration health and partner control plane. Record the launch reference, registration status and instance or bundle state separately. | [Troubleshooting reference](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) |
| A fleet-wide permission error blocks new launches | Review the integration role, allowed operations and scope expected by the deployment. Identify whether the failing operation is a partner control action, a Core lifecycle operation or an EC2 read. | [Troubleshooting reference](https://docs.aws.amazon.com/workspaces-core/latest/pg/auth-permissions.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Workspot Webinar 7-10-25 Workspot + @amazonwebservices WorkSpaces Core Managed Instances](https://www.youtube.com/watch?v=nKIbb_K73e0) | Workspot | 2025-09 | Compare the Managed Instances and partner control boundaries and the workload shown by Workspot. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Citrix DaaS on Amazon WorkSpaces Core Guide - Step 1 Resource Locations \| Amazon Web Services](https://www.youtube.com/watch?v=_x5tlbe4MYA) | Amazon Web Services | 2025-04 | Identify the resource location that hosts the Citrix deployment. Follow the current Citrix guide for supported versions and requirements. |
| [Citrix DaaS on Amazon WorkSpaces Core Guide - Step 2 Connecting Accounts \| Amazon Web Services](https://www.youtube.com/watch?v=rxz8nZ6n-j8) | Amazon Web Services | Unknown | Trace which integration actions need permissions in each account in the Citrix example. |
| [Citrix DaaS on Amazon WorkSpaces Core Guide - Step 3 Directory Connections \| Amazon Web Services](https://www.youtube.com/watch?v=f1Eq0DLKw5g) | Amazon Web Services | 2025-06 | Review directory and broker dependencies in the Citrix workflow and distinguish provisioning from user authentication. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Workspot + Amazon WorkSpaces Core Managed Instances - Full Setup Tutorial](https://www.youtube.com/watch?v=aurqcs7DW0g) | Workspot | 2025-09 | Follow the Workspot partner setup and note how it tracks desktop registration and capacity. Confirm current support with the partner's documentation. |

Use the [current AWS partner guides](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) to confirm which options are supported for each partner and its versions. The videos illustrate two specific integrations.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| WorkSpaces Core Partner Integration Guide | Version the approved integration policy, image, supported instance or bundle and network assumptions as one change. Review the SDK and IAM operations that are responsible for Managed Instances lifecycle behavior. | [WorkSpaces Core Partner Integration Guide](https://docs.aws.amazon.com/workspaces-core/latest/pg/) |
| CI/CD or operational review | Use this expected result as the acceptance check. Both pilot users launch their assigned desktops and retain the expected profile behavior. A simulated host-registration failure escalates to the component owner with evidence. | [WorkSpaces Core Partner Integration Guide](https://docs.aws.amazon.com/workspaces-core/latest/pg/) |

## Security and enterprise architecture

- **WorkSpaces Core service-linked roles.** Separate operator roles and customer infrastructure approvals from the provider's service-linked permissions. Confirm the support split and recovery targets in an acceptance test that checks both the broker and underlying resources. [WorkSpaces Core service-linked roles](https://docs.aws.amazon.com/workspaces-core/latest/ag/using-service-linked-roles.html)
- Compare how the partner and AWS describe ownership for a user session, a desktop record and an instance. Preserve those identifiers in incident handoffs so an operator can correlate the two control planes. [VDI migration example](https://aws.amazon.com/blogs/desktop-and-application-streaming/migrating-an-on-premises-vdi-solution-to-aws-using-amazon-workspaces-core/)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Start with the [WorkSpaces Core partner administration guide](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) and [Workspot Webinar 7-10-25 Workspot + @amazonwebservices WorkSpaces Core Managed Instances](https://www.youtube.com/watch?v=nKIbb_K73e0). Draw the customer, partner and AWS responsibilities for the two supported deployment models. |
| 2 | Work through [Plan a fictional partner VDI pilot](#plan-a-fictional-partner-vdi-pilot). Work through the two-user pilot. Name lifecycle evidence and user-profile evidence you would collect before expanding the deployment. |
| 3 | Use the permissions and directory walkthroughs to write an incident handoff for a provisioned desktop that fails to appear in the broker inventory. |

## Start-here bookmarks

- [WorkSpaces Core partner administration guide](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) for the main components and dependencies.
- [Core Bundles versus Core Managed Instances](https://docs.aws.amazon.com/workspaces-core/latest/ag/partner-admin-guides.html) for the first design decisions.
- [Plan a fictional partner VDI pilot](#plan-a-fictional-partner-vdi-pilot) for a concrete design and its expected evidence.
