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

### Design example

A factory's telemetry processor needs low latency to on-premises machines. Draw a local data path and the separate path to the AWS Region. State what must keep working during a WAN outage and which functions require regional connectivity.

## Development and troubleshooting tools

When testing a design, distinguish local network failures from service-link failures and exhausted local capacity. Check the affected hardware form factor, subnet, routes, and expected service behavior. [AWS Outposts documentation](https://docs.aws.amazon.com/outposts/)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [Unboxing AWS Outposts Servers](https://aws.amazon.com/video/watch/ef5d787f707/) | Amazon Web Services | Site installation context and physical server form factor. |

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
