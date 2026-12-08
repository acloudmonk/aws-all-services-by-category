# AWS Outposts

[Compute](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS Local Zones](aws-local-zones.md)

Outposts brings selected AWS infrastructure and managed services to a customer site. Use a fictional factory application to study local data paths, parent-Region dependencies, ownership, and capacity. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/outposts/) · [User guide](https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html) · [Outposts rack FAQ](https://aws.amazon.com/outposts/rack/faqs) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/outposts/rack/pricing/) | Select the relevant rack or server offering, check the current ordering and payment model, and account for site networking, physical readiness, and associated AWS charges. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/outposts_region.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/outposts/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Site and Region | An Outpost is associated with an AWS Region. Outpost subnets extend a VPC's addressing to resources hosted at the site. | [Outposts overview](https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html) |
| Network paths | The service link connects an Outpost to its home Region. Review the local gateway for rack designs and local network interfaces for supported server designs. | [Outposts documentation](https://docs.aws.amazon.com/outposts/) |
| Capacity and operations | Treat local compute and storage as installed capacity. Review planned growth, recovery targets, hardware form factor, and which AWS services the selected Outpost supports. | [Outposts FAQ](https://aws.amazon.com/outposts/rack/faqs) |
| Service link and outage assumptions | Review service-link behavior for the selected rack or server and supported workload. Keep local data paths and dependencies on regional control-plane services explicit. | [AWS documentation](https://docs.aws.amazon.com/outposts/latest/network-userguide/how-outposts-works.html) |

### Design example

A factory needs a local alert when a production machine reports a fault. The alert must remain local during a temporary WAN outage. The compliance team also needs historical data delivered to a regional analytics service after connectivity returns.

| Path | What must be true |
| --- | --- |
| Device to processor | Put the processor near the equipment on the Outpost. Verify the local gateway or local network interface design for the selected form factor and scope routes to the required site networks. |
| Processor to regional analytics | Buffer messages locally when the regional destination is unreachable. Define a retry and reconciliation strategy so a returning connection does not create duplicate alerts or lose historical data. |
| Operations during degraded service | Check which resources and management functions remain available for the specific disconnected scenario. Own health monitoring, capacity headroom, and escalation at the site. |

The design review needs two diagrams: one for local device traffic and one for service-link and regional dependencies. Trace them independently and verify availability for the actual service combination and form factor.

[How Outposts works](https://docs.aws.amazon.com/outposts/latest/network-userguide/how-outposts-works.html) · [Service link for Outposts servers](https://docs.aws.amazon.com/outposts/latest/server-userguide/updates-service-link.html)

## Development and troubleshooting tools

When testing a design, distinguish local network failures from service-link failures and exhausted local capacity. Check the affected hardware form factor, subnet, routes, and expected service behavior. [AWS Outposts documentation](https://docs.aws.amazon.com/outposts/)

| Symptom | What to check | Reference |
| --- | --- | --- |
| Local traffic works but regional operations fail | Verify service-link alarms and the documented behavior of the affected AWS service for that hardware. Local application reachability alone does not establish that its regional control plane is healthy. | [Outposts documentation](https://docs.aws.amazon.com/outposts/) |

## Videos and training

| Topic | Video | Creator | What to watch for |
| --- | --- | --- | --- |
| Physical installation | [Unboxing AWS Outposts Servers](https://aws.amazon.com/video/watch/ef5d787f707/) | Amazon Web Services | Site installation context and physical server form factor. |
| Service link and local traffic | [AWS Outposts networking foundations](https://www.youtube.com/watch?v=mrnkvuH0--E) | AWS Events | Trace regional and local network paths. Check current specifications for the chosen hardware. |
| Hybrid architecture | [AWS Outposts hybrid cloud use cases](https://www.youtube.com/watch?v=ET_knLLb3HI) | AWS Events | Compare use cases that keep the application and data path at the customer site. |
| Hardware choices | [Next-generation AWS Outposts racks](https://www.youtube.com/watch?v=Mu231AhT1AE) | Amazon Web Services | Review the newer rack form factor and its fit for on-premises capacity planning. |

## DevOps and infrastructure as code

Review the Outpost ARN used to describe site placement. Keep network routes and regional dependencies visible alongside the subnet definition. [CloudFormation EC2 subnet](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-subnet.html)

## Security and enterprise architecture

Assign ownership for physical access, site power, network resilience, and AWS account controls. Define which traffic may leave the site and how operators would recognize a failed service link. [AWS Outposts User Guide](https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html)

## Study plan

1. Compare rack and server placement needs.
2. Draw local traffic and the service link as separate paths.
3. Describe the site's capacity and outage assumptions.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html) · [Outposts rack FAQ](https://aws.amazon.com/outposts/rack/faqs)
- [Outposts overview](https://docs.aws.amazon.com/outposts/latest/userguide/what-is-outposts.html) · [Pricing and cost reference](https://aws.amazon.com/outposts/rack/pricing/)
