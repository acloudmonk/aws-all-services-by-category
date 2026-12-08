# AWS Local Zones

[Compute](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS Wavelength](aws-wavelength.md) · [AWS Outposts](aws-outposts.md)

Local Zones extend selected AWS infrastructure from a parent Region into metro areas. Use a latency-sensitive rendering service to evaluate placement, supported features, and dependency paths. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/about-aws/global-infrastructure/localzones/) · [User guide](https://docs.aws.amazon.com/local-zones/latest/ug/what-is-aws-local-zones.html) · [FAQ](https://aws.amazon.com/about-aws/global-infrastructure/localzones/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/about-aws/global-infrastructure/localzones/pricing/) | Check the chosen zone, supported instance type, storage, and data path. Include cross-zone and parent-Region traffic where it is relevant. |
| [Available zones](https://docs.aws.amazon.com/local-zones/latest/ug/available-local-zones.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-availability-zones.html) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Parent Region and local placement | A subnet in a Local Zone belongs to a VPC in the parent Region. Place the latency-sensitive runtime locally and identify dependencies that remain in the Region. | [Local Zones overview](https://docs.aws.amazon.com/local-zones/latest/ug/what-is-aws-local-zones.html) |
| Availability and capacity | Check which zones, services, resource dimensions, and availability options exist for the target metro. Treat the zone as a placement choice with its own constraints. | [Available Local Zones](https://docs.aws.amazon.com/local-zones/latest/ug/available-local-zones.html) |
| Comparing edge choices | Use Local Zones to be closer to metro users, Wavelength to study carrier-network placement, and Outposts when running AWS infrastructure at a customer site is required. | [Local Zones FAQs](https://aws.amazon.com/about-aws/global-infrastructure/localzones/faqs/) |
| Local network design | Consult the feature inventory for the specific zone and plan local and regional dependencies separately. Reserve a non-overlapping subnet CIDR before adding the placement. | [AWS documentation](https://docs.aws.amazon.com/local-zones/latest/ug/available-local-zones.html) |

### Design example

An interactive rendering API serves users in one metro and reads scene metadata from its parent Region. Its fictional budget is 35 ms end to end. Moving one component nearer to users only helps when the remaining calls fit the same budget.

| Design question | Decision |
| --- | --- |
| Which work moves locally? | Put the rendering process and latency-sensitive cache in the local subnet if those services and instance types are offered. Keep slower background jobs regional. |
| What still crosses the region? | Fetch scene metadata and persistent assets from the parent Region. If every frame makes several synchronous calls to that Region, reduce those calls or move the read path before claiming a latency benefit. |
| What happens if local capacity is unavailable? | Define a regional fallback and which cache state is safe to reconstruct. Compare expected latency and recovery behavior with a regional-only architecture. |

Check the correct AWS Local Zone and its parent Region before estimating deployment or transfer costs. A load balancer or storage capability available in a Region may have a different availability profile in a Local Zone.

[Available Local Zones](https://docs.aws.amazon.com/local-zones/latest/ug/available-local-zones.html) · [AWS networking at the edge](https://docs.aws.amazon.com/prescriptive-guidance/latest/hybrid-cloud-best-practices/networking.html)

## Development and troubleshooting tools

If the requested placement fails, check account opt-in, zone name, supported instance or volume type, and the subnet. If latency is still high, trace the full request path, including regional dependencies. [Local Zones User Guide](https://docs.aws.amazon.com/local-zones/)

| Symptom | What to check | Reference |
| --- | --- | --- |
| Local compute is healthy but response time is unchanged | Break the timing down by client transit, application processing, and backend data requests. A regional data call can dominate the end-to-end time even when the application runs close to the client. | [AWS networking at the edge](https://docs.aws.amazon.com/prescriptive-guidance/latest/hybrid-cloud-best-practices/networking.html) |

## Videos and training

| Topic | Video | Creator | What to watch for |
| --- | --- | --- | --- |
| Service overview | [AWS Local Zones explainer](https://www.youtube.com/watch?v=gYezwKIEFTc) | Amazon Web Services | Metro-area placement and the relationship with the parent Region. |
| Low-latency architecture | [Delivering low-latency applications at the edge](https://www.youtube.com/watch?v=IwxDiDCJA7E) | AWS Events | Compare placement choices and look for how a local workload uses its parent Region. |
| Workload selection | [AWS from the cloud to the edge](https://www.youtube.com/watch?v=_1quMnn2TI0) | AWS Events | Compare Local Zones and Outposts, using workloads such as gaming and latency-sensitive financial services. |

## DevOps and infrastructure as code

Review how the subnet specifies its zone and CIDR. Parameterize placement and keep a separate decision for regional fallback. [CloudFormation EC2 subnet](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-subnet.html)

## Security and enterprise architecture

Check inbound entry points, subnet routing, and access to dependencies in the parent Region. Record how the system behaves if the local workload or a regional dependency loses connectivity. [Local Zones User Guide](https://docs.aws.amazon.com/local-zones/)

## Study plan

1. Map the workload and its data path to metro and regional components.
2. Check feature availability for a hypothetical zone.
3. Compare latency, cost, and fallback with a regional design.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/local-zones/latest/ug/what-is-aws-local-zones.html) · [FAQ](https://aws.amazon.com/about-aws/global-infrastructure/localzones/faqs/)
- [Local Zones overview](https://docs.aws.amazon.com/local-zones/latest/ug/what-is-aws-local-zones.html) · [Pricing and cost reference](https://aws.amazon.com/about-aws/global-infrastructure/localzones/pricing/)
