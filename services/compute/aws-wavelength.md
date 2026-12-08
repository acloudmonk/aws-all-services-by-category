# AWS Wavelength

[Compute](README.md) · [AWS Local Zones](aws-local-zones.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Wavelength places selected AWS infrastructure in telecommunications provider networks for latency-sensitive applications. Use a fictional carrier-connected application to reason about zone placement, access paths, and failure handling. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/wavelength/) · [User guide](https://docs.aws.amazon.com/wavelength/latest/developerguide/what-is-wavelength.html) · [FAQ](https://aws.amazon.com/wavelength/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/wavelength/pricing/) | Check current prices and supported resources for the target Wavelength Zone. Model network traffic and any dependencies running in the parent Region. |
| [Available zones](https://docs.aws.amazon.com/wavelength/latest/developerguide/available-wavelength-zones.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-availability-zones.html) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Zone and parent Region | A Wavelength subnet is part of a VPC in an associated AWS Region. Evaluate which compute and storage options are available locally and where other services run. | [What is AWS Wavelength?](https://docs.aws.amazon.com/wavelength/latest/developerguide/what-is-wavelength.html) |
| Carrier network path | Where supported, a carrier gateway provides connectivity between the subnet and the telecommunications provider network. Trace which users can reach the application and which network carries return traffic. | [Wavelength Developer Guide](https://docs.aws.amazon.com/wavelength/) |
| Placement comparison | Compare Wavelength and Local Zones based on where users connect, whether the relevant carrier and location support the workload, and what latency remains through regional dependencies. | [Available Wavelength Zones](https://docs.aws.amazon.com/wavelength/latest/developerguide/available-wavelength-zones.html) |
| Connectivity is location-specific | Check zone support and the relevant telecommunications provider before designing access. Use the service documentation to decide where carrier addressing and carrier gateway routing apply. | [AWS documentation](https://docs.aws.amazon.com/wavelength/latest/developerguide/available-wavelength-zones.html) |

### Design example

A mobile app needs near-real-time feedback for users on a supported carrier. Use an edge processor near the client and a regional service for state that must persist.

| Stage | Expected flow |
| --- | --- |
| Discover the destination | Use an application entry point that can select the edge endpoint only where supported. The client can choose the regional endpoint if it is outside the intended provider path or the edge health check fails. |
| Process a request locally | Trace client traffic through the carrier network to the Wavelength workload. Review the relevant subnet route, carrier gateway if applicable, and the application security rules. |
| Persist shared data | Send state that must outlive the edge process to the regional dependency. Compare end-to-end performance if this requires a synchronous regional round trip. |

The same endpoint can behave differently for a test from a regional VPC and for a device on the intended carrier. A meaningful design review states the client network, direction, and failover behavior for both scenarios.

[Wavelength zones](https://docs.aws.amazon.com/wavelength/latest/developerguide/available-wavelength-zones.html) · [Wavelength Developer Guide](https://docs.aws.amazon.com/wavelength/)

## Development and troubleshooting tools

If a user cannot reach the edge application, check provider coverage and the chosen zone, then review subnet routes, addressing, and security rules. Avoid confusing regional network tests with the end user's carrier path. [Wavelength Developer Guide](https://docs.aws.amazon.com/wavelength/)

| Symptom | What to check | Reference |
| --- | --- | --- |
| Regional test succeeds but a carrier-connected client cannot connect | Check the client's provider and intended zone, then trace carrier connectivity, subnet routing, and the application's listener and authentication settings. | [Wavelength Developer Guide](https://docs.aws.amazon.com/wavelength/) |

## Videos and training

| Topic | Video | Creator | What to watch for |
| --- | --- | --- | --- |
| Carrier networking | [AWS Wavelength technical deep dive](https://www.youtube.com/watch?v=bgIGR88yOQ0) | Amazon Web Services | Carrier connectivity and a reference architecture. Recheck current locations and provider support. |
| Edge design comparison | [Delivering low-latency applications at the edge](https://www.youtube.com/watch?v=IwxDiDCJA7E) | AWS Events | Compare Wavelength Zones with other AWS placement options and follow the latency-sensitive request path. |
| Carrier-connected workloads | [AWS Wavelength at the 5G edge](https://www.youtube.com/watch?v=AQ-GbAFDvpM) | AWS Events | Use the launch-era examples to understand the carrier placement model. Recheck today's locations and providers. |

## DevOps and infrastructure as code

Review the VPC and gateway relationship and keep the zone-specific subnet and route settings distinct from the regional fallback. [CloudFormation carrier gateway](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-carriergateway.html)

## Security and enterprise architecture

Restrict application entry points to intended clients and require application-layer authentication. Decide which data may be processed at the edge and what is sent to the parent Region. [AWS Wavelength FAQs](https://aws.amazon.com/wavelength/faqs/)

## Study plan

1. Trace the carrier and regional network paths.
2. Compare which users would benefit from Local Zones or Wavelength.
3. Describe a fallback when the local carrier path is unavailable.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/wavelength/latest/developerguide/what-is-wavelength.html) · [FAQ](https://aws.amazon.com/wavelength/faqs/)
- [What is AWS Wavelength?](https://docs.aws.amazon.com/wavelength/latest/developerguide/what-is-wavelength.html) · [Pricing and cost reference](https://aws.amazon.com/wavelength/pricing/)
