# AWS Elemental MediaConnect

[Media Services](README.md) · [AWS Elemental MediaLive](aws-elemental-medialive.md) · [AWS Elemental On-Premises](aws-elemental-on-premises.md) · [AWS Cloud Digital Interface SDK](aws-cloud-digital-interface-sdk.md)

MediaConnect transports live contribution feeds from an event site to AWS or partners. Design source and output boundaries, compare failover choices and diagnose where the transport path breaks.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service User Guide](https://docs.aws.amazon.com/mediaconnect/latest/ug/what-is.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/mediaconnect/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/mediaconnect/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/mediaconnect/latest/api/) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/mediaconnect.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/mediaconnect/latest/ug/getting-started.html) | Read the service model and prerequisites. |
| [MediaConnect protocol guidance](https://docs.aws.amazon.com/mediaconnect/latest/ug/protocols.html) · [MediaConnect Router getting started](https://docs.aws.amazon.com/mediaconnect/latest/ug/getting-started-router.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Flows, sources, outputs and entitlements | A flow accepts a source and distributes it through outputs. Use an entitlement when a supported workflow shares a flow with another AWS account. Review which team controls each end of the transport. | [Flows, sources, outputs and entitlements](https://docs.aws.amazon.com/mediaconnect/latest/ug/using-mediaconnect-flows.html) |
| Protocol and network design | Check supported transport, caller or listener roles, destination reachability, compatible settings and encryption. On a lossy contribution network, latency allowance and retransmission behavior affect delivery. | [Protocol and network design](https://docs.aws.amazon.com/mediaconnect/latest/ug/flows-create.html) |
| Source failover | For the chosen flow type and protocol, check available failover modes and source requirements. Verify the alternate path carries the same program and identify shared power, routing and equipment dependencies. | [Source failover](https://docs.aws.amazon.com/mediaconnect/latest/ug/source-failover.html) |
| Router and dynamically connected destinations | Use the router when the event team needs to change source-to-destination connections during production. Verify input and output protocol roles, lifecycle and Regional availability. Use the fixed flow and source failover guidance for the worked example. | [Router and dynamically connected destinations](https://docs.aws.amazon.com/mediaconnect/latest/ug/using-mediaconnect-router.html) |
| Hybrid transport | For supported on-premises sources or destinations, evaluate Gateway bridges. Account for the local host, network and service deployment in the same readiness check. | [Hybrid transport](https://docs.aws.amazon.com/mediaconnect/latest/ug/gateway-components-bridges.html) |
| Transport evidence and cost | Baseline input health and output evidence before the event. Measure when the source becomes unhealthy, when a backup takes over and when the downstream receiver resumes. Estimate flow runtime and transfer usage. | [Transport evidence and cost](https://docs.aws.amazon.com/mediaconnect/latest/ug/monitor-with-cloudwatch.html) |

### Choose redundant contribution paths for a live event

**Verification** Design exercise.

- **Requirements.** The venue sends the same live program from two network paths to a transport flow. The encoding team wants evidence of continued contribution when the primary falls silent.
- **Design.** Use a supported source failover configuration and rehearse a primary interruption while the secondary transmits the same program. Monitor MediaConnect and the MediaLive input at the same time.
- **Trade-off.** A backup increases equipment and transport costs. Independent failure domains improve continuity and require more operational testing.
- **Expected result.** The backup carries the program after a primary interruption. The runbook records switch time and checks for gaps at the encoder input.

| Injected condition | First evidence | Success criterion |
| --- | --- | --- |
| Primary contribution stops | Source health changes first | Secondary source supplies the planned program. |
| Receiver misconfiguration | Flow source stays healthy | Identify the affected output or receiver without changing the source. |
| Common venue power loss | Both senders stop | Document the current shared failure domain and the operator fallback. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Input is transmitting and the flow shows no source data | Compare protocol, caller/listener role, addresses and ports. Check whether the sender and flow agree on the configuration before looking at the MediaLive encoder. | [Troubleshooting reference](https://docs.aws.amazon.com/mediaconnect/latest/ug/flows-create.html) |
| Source stays healthy and one destination goes dark | Compare output state and the destination's reachability and transport configuration. Other working outputs help narrow the fault to one path or receiver. | [Troubleshooting reference](https://docs.aws.amazon.com/mediaconnect/latest/ug/monitor-with-cloudwatch.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Service Overview: AWS Elemental MediaConnect](https://www.youtube.com/watch?v=3kMqz9ncCqE) | AWS for Media & Entertainment | 2019-08 | Find the source, flow and output in the contribution overview. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Elemental MediaConnect Router: Simplifying live contribution workflows](https://www.youtube.com/watch?v=IC3CymzGVzQ) | AWS for Media & Entertainment | 2026-05 | Compare the router's dynamic connection controls with the fixed flow in the worked example. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Dynamic routing and AI assistants for live cloud production](https://www.youtube.com/watch?v=yetQjQ_78aU) | AWS for Media & Entertainment | 2026-05 | Follow how production routing changes are coordinated. Use the current MediaConnect guide for exact protocol support. |
| [AWS re:Invent 2019: [REPEAT 1] Optimizing live video feeds to the cloud and the consumer (MDS202-R1)](https://www.youtube.com/watch?v=XaDJHU4SJTI) | AWS Events | 2019-12 | Follow the acquisition-to-distribution boundary in this historical reference architecture. Check current protocol and product documentation before mapping that design to a new system. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation MediaConnect Flow | Review source configuration and failover properties in version control. Treat output and receiver changes as a coordinated release. | [CloudFormation MediaConnect Flow](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-mediaconnect-flow.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-flow`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-flow](https://docs.aws.amazon.com/cli/latest/reference/mediaconnect/describe-flow.html) · [Boto3 mediaconnect](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/mediaconnect.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The backup carries the program after a primary interruption. The runbook records switch time and checks for gaps at the encoder input. | [CloudFormation MediaConnect Flow](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-mediaconnect-flow.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| MediaConnect access and deployment | Scope source and output administration to network operations. Review endpoint exposure, encryption permissions, allowed locations and transport recovery when a source or a destination goes down. [MediaConnect access and deployment](https://docs.aws.amazon.com/mediaconnect/latest/ug/security.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the guidance on [Flows, sources, outputs and entitlements](https://docs.aws.amazon.com/mediaconnect/latest/ug/using-mediaconnect-flows.html) and watch [Service Overview: AWS Elemental MediaConnect](https://www.youtube.com/watch?v=3kMqz9ncCqE). Map a source, flow and output, then identify which team owns the sending and receiving interfaces. |
| 2 | Work through [Choose redundant contribution paths for a live event](#choose-redundant-contribution-paths-for-a-live-event). List the shared dependencies of the two venue paths and define which switch and receiver evidence must agree. |
| 3 | Compare an example source outage with a single output failure. Identify which layer you would inspect first for each. |

## Start-here bookmarks

- [Service User Guide](https://docs.aws.amazon.com/mediaconnect/latest/ug/what-is.html) for the main components and supported workflows.
- [Flows, sources, outputs and entitlements](https://docs.aws.amazon.com/mediaconnect/latest/ug/using-mediaconnect-flows.html) for the first design decision.
- [Choose redundant contribution paths for a live event](#choose-redundant-contribution-paths-for-a-live-event) for an example with expected evidence.
