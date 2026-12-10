# Amazon WorkSpaces Thin Client

[End User Computing](README.md) · [Amazon WorkSpaces](amazon-workspaces.md) · [Amazon WorkSpaces Applications](amazon-workspaces-applications.md) · [Amazon WorkSpaces Secure Browser](amazon-workspaces-secure-browser.md)

WorkSpaces Thin Client is a managed endpoint device for compatible cloud desktops, applications and browser sessions. Review device and environment operations for existing deployments and plan replacement before support ends March 31, 2027.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Thin Client Administration Guide](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/what-is-thin-client.html) | Review the supported operations and the permissions they require. |
| [Thin Client FAQ](https://aws.amazon.com/workspaces-family/thin-client/faqs/) | Review the supported operations and the permissions they require. |
| [Thin Client pricing](https://aws.amazon.com/workspaces/thin-client/pricing/) | Check the cost model and billing dimensions. |
| [Thin Client API reference](https://docs.aws.amazon.com/workspaces-thin-client/latest/api/Welcome.html) | Review the supported operations and the permissions they require. |
| [Thin Client architecture](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/architecture.html) | Review the supported operations and the permissions they require. |
| [Device set-up guide](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/setting-up.html) | Review the supported operations and the permissions they require. |
| [March 31, 2027 end-of-support and transition notice](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/workspacesthinclient-end-of-support.html) · [environment API parameters](https://docs.aws.amazon.com/workspaces-thin-client/latest/api/API_CreateEnvironment.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Environment and device assignment | An environment maps enrolled devices to a supported desktop, application or Secure Browser environment. Inventory registered devices, endpoint software, locations and environment mappings. Keep enrollment information in the approved administration system. | [Environment and device assignment](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/console-devices.html) |
| Endpoint versus remote session | Separate power, display, peripheral and local network problems from registration and sign-in or remote session errors. A user who can reach the service from another approved client helps isolate endpoint-specific causes. | [Endpoint versus remote session](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/device-troubleshooting.html) |
| Software releases and supported peripherals | Track the approved software set and maintenance schedule. Verify supported displays and peripherals for the tasks users actually perform. Use a pilot to check reconnect, sign-in and required input devices before replacing a group. | [Software releases and supported peripherals](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/environment-software-sets.html) |
| Retirement and replacement | AWS will end support on March 31, 2027, and the device stops providing access to the supported virtual desktops after that date. Use the official transition options and verify what replacement clients support. Include endpoint inventory, registration cleanup and physical asset disposition in the plan. | [Retirement and replacement](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/workspacesthinclient-end-of-support.html) |

### Prepare a fictional endpoint replacement wave

**Verification** Design exercise.

- **Requirements.** A branch has twelve shared desks using managed thin clients and approved USB keyboards. A new supported endpoint must connect to the current desktop or application service. Two desks can be piloted before a wider rollout.
- **Design.** Use the official replacement guidance and stage two candidate endpoints. Verify display, required peripherals, sign-in and assignment, reconnect, help desk workflow and endpoint administration for each pilot desk.
- **Trade-off.** A pilot limits disruption but gives two endpoint configurations to support briefly. Preserving a supported remoting path and scheduling delivery before end of support reduces the migration risk.
- **Expected result.** Both pilot desks must pass the same fixture before moving the remaining ten. Each old device is accounted for and removed from the service inventory after its replacement is accepted.

| Step | Acceptance evidence |
| --- | --- |
| Select two pilot desks | Verify required keyboard, display and network coverage. |
| Test each supported endpoint | Sign in, open the intended session, use the keyboard and reconnect successfully. |
| Approve the ten remaining desks | Verify support, rollout scheduling and the service's sunset date. |
| Retire old devices | Reconcile device and physical inventory after each replacement passes. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An endpoint starts but no remote desktop opens | Verify environment mapping, network access and remote service health independently. Try the same assigned user with an approved alternative client to distinguish the endpoint from assignment and remote platform problems. | [Troubleshooting reference](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/device-troubleshooting.html) |
| USB input fails at one desk | Compare the device and software set with support documentation. Test the approved keyboard on a known healthy endpoint and compare local input separately from application-specific input mapping. | [Troubleshooting reference](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/known-issues.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon WorkSpaces Thin Client Introduction](https://aws.amazon.com/video/watch/a93fafdcd27/) | Amazon Web Services | 2024-11 | Identify what runs on the endpoint and where the virtual desktop service runs. This is historical product material. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with the Amazon WorkSpaces Thin Client \| Amazon Web Services](https://www.youtube.com/watch?v=_fGOGmXEr9w) | Amazon Web Services | 2024-06 | Review wired and display connections and the enrollment responsibilities shown in the original setup workflow. |
| [Amazon WorkSpaces Thin Client End-user Setup Video \| Amazon Web Services](https://www.youtube.com/watch?v=lyTNqZewqe8) | Amazon Web Services | 2023-11 | Follow the user setup sequence to distinguish hardware, registration and remote sign-in evidence. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon WorkSpaces Thin Client: Secure Computing](https://aws.amazon.com/video/watch/f284dd517de/) | Amazon Web Services | 2024-11 | Review the endpoint security and management boundaries in a legacy deployment. Use the AWS end-of-support notice for current replacement decisions. |

Treat the videos as evidence of the existing endpoint workflow. Use the [AWS transition notice](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/workspacesthinclient-end-of-support.html) for supported replacement paths and the retirement deadline.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation resources and environment API | Record environment mapping, software policy and inventory reconciliation. For existing deployments review the CreateEnvironment schema or export approved inventory to plan the replacement. | [CloudFormation resources and environment API](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/creating-resources-with-cloudformation.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved workspaces thin client design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-workspacesthinclient-environment.html) |
| AWS CLI and SDK | Inspect the request and response for `get-device`. Compare service state and identifiers with those expected in the worked example. | [CLI get-device](https://docs.aws.amazon.com/cli/latest/reference/workspaces-thin-client/get-device.html) · [Boto3 workspaces-thin-client](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/workspaces-thin-client.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Both pilot desks must pass the same fixture before moving the remaining ten. Each old device is accounted for and removed from the service inventory after its replacement is accepted. | [CloudFormation resources and environment API](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/creating-resources-with-cloudformation.html) |

## Security and enterprise architecture

- **Thin Client transition guidance.** Assign responsibility for procurement, endpoint management, service retirement and user support. Track activated inventory and release decommissioned devices under the organization's asset disposal process. [Thin Client transition guidance](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/workspacesthinclient-end-of-support.html)
- Record a fallback endpoint and a documented replacement order by location. Verify display, network, approved peripherals and access to the same remote workload before deregistering the old device. [Thin Client device administration](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/console-devices.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Start with the [Thin Client Administration Guide](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/what-is-thin-client.html) and [Amazon WorkSpaces Thin Client Introduction](https://aws.amazon.com/video/watch/a93fafdcd27/). Diagram the managed endpoint, environment and remote desktop service. |
| 2 | Work through [Prepare a fictional endpoint replacement wave](#prepare-a-fictional-endpoint-replacement-wave). Apply the two-desk pilot criteria. Decide what endpoint, display or peripheral evidence would pause the wider rollout. |
| 3 | Use the troubleshooting references to triage a device that powers on while the same account can still connect through an approved alternate client. |

## Start-here bookmarks

- [Thin Client Administration Guide](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/what-is-thin-client.html) for the main components and dependencies.
- [Environment and device assignment](https://docs.aws.amazon.com/workspaces-thin-client/latest/ag/console-devices.html) for the first design decisions.
- [Prepare a fictional endpoint replacement wave](#prepare-a-fictional-endpoint-replacement-wave) for a concrete design and its expected evidence.
