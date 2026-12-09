# AWS Local Zones

[Compute](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS Wavelength](aws-wavelength.md) · [AWS Outposts](aws-outposts.md)

Local Zones extend selected AWS infrastructure from a parent Region into metro areas. Use a latency-sensitive rendering service to evaluate placement, supported features, and dependency paths. References reviewed December 9, 2026.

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

**Verification** Design exercise.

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Local compute is healthy but response time is unchanged | Break the timing down by client transit, application processing, and backend data requests. A regional data call can dominate the end-to-end time even when the application runs close to the client. | [AWS networking at the edge](https://docs.aws.amazon.com/prescriptive-guidance/latest/hybrid-cloud-best-practices/networking.html) |
| A subnet exists but the desired instance family cannot launch | Confirm whether the account has opted in, then compare instance offerings and service availability for the specific zone. | [Available Local Zones](https://docs.aws.amazon.com/local-zones/latest/ug/available-local-zones.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Local Zones Explainer Video \| Amazon Web Services](https://www.youtube.com/watch?v=gYezwKIEFTc) | Amazon Web Services | 2026-05 | **Service overview.** Metro-area placement and the relationship with the parent Region. |
| [AWS re:Invent 2024 - Delivering low-latency applications at the edge (HYB307)](https://www.youtube.com/watch?v=IwxDiDCJA7E) | AWS Events | 2024-12 | **Low-latency architecture.** Compare placement choices and look for how a local workload uses its parent Region. |
| [AWS re:Invent 2024 - AWS wherever you need it: From the cloud to the edge (HYB201)](https://www.youtube.com/watch?v=_1quMnn2TI0) | AWS Events | 2024-12 | **Workload selection.** Compare Local Zones and Outposts, using workloads such as gaming and latency-sensitive financial services. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review how the subnet specifies its zone and CIDR. Parameterize placement and keep a separate decision for regional fallback. | [CloudFormation EC2 subnet](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-subnet.html) |
| Terraform AWS provider | Review zone or zone ID and CIDR separately from routing and security. Keep a Regional fallback path in the network design. | [Terraform subnet](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/subnet) |
| AWS CLI and SDK | Read zone type, zone ID, zone group and opt-in status. Confirm instance and service support separately for the chosen Local Zone. | [CLI describe-availability-zones](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-availability-zones.html) · [Boto3 ec2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2.html) |
| CI/CD or operational review | Review a placement matrix with fictional latency and parent-Region dependencies. Require test results for the edge path and Regional fallback before committing to the Local Zone. | [Getting started with Local Zones](https://docs.aws.amazon.com/local-zones/latest/ug/getting-started.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Network ownership and Regional dependency | Check inbound entry points, subnet routing, and access to dependencies in the parent Region. Record how the system behaves if the local workload or a regional dependency loses connectivity. [Local Zones User Guide](https://docs.aws.amazon.com/local-zones/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Map the workload and its data path to metro and regional components. | Identify which components must be close to users and which stay in the parent Region. |
| 2 | Check feature availability for a hypothetical zone. | Record which features must be checked for a named zone and who verifies them. |
| 3 | Compare latency, cost, and fallback with a regional design. | Define a latency threshold and the condition that sends traffic to the Regional path. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/local-zones/latest/ug/what-is-aws-local-zones.html) · [FAQ](https://aws.amazon.com/about-aws/global-infrastructure/localzones/faqs/)
- [Local Zones overview](https://docs.aws.amazon.com/local-zones/latest/ug/what-is-aws-local-zones.html) · [Pricing and cost reference](https://aws.amazon.com/about-aws/global-infrastructure/localzones/pricing/)
