# AWS Transit Gateway

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [AWS Direct Connect](aws-direct-connect.md) · [AWS VPN](aws-vpn.md)

AWS Transit Gateway provides a central routing layer for connected VPCs and hybrid networks. Learn how table association, route propagation, route preference and return paths affect segmentation.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Transit Gateway guide](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) · [FAQ](https://aws.amazon.com/transit-gateway/faqs/) · [Pricing](https://aws.amazon.com/transit-gateway/pricing/) | Review attachments, routing components and the charges for each type of path. |
| [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) · [CreateTransitGateway API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateTransitGateway.html) · [Transit Gateway quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html) | Trace attachment association and propagation, then find the create operation and resource limits. |
| [Amazon VPC endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/vpc-service.html) | Check the VPC API endpoints and quotas used for Transit Gateway operations. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Attachment and ingress table | An attachment is associated with a transit gateway route table used for traffic entering the transit gateway from that attachment. Propagation populates prefixes in selected tables. Validate the VPC subnet route, attachment association, destination lookup and return path in sequence. | [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) |
| Segmentation and priority | Separate tables for production, development and shared services where their access differs. Review static routes, propagation, blackholes and longest-prefix behavior. AWS documents additional preferences for equal prefixes and different attachment types. | [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) |
| Inspection and cost | When routing through a stateful inspection VPC, confirm return symmetry and documented appliance-mode requirements. Review attachment-hour and data-processing costs against expected paths. | [Transit Gateway guide](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) · [Pricing](https://aws.amazon.com/transit-gateway/pricing/) |

### Evaluate fictional segmented transit routes

**Verification** Simulated.

- **Requirements.** An isolated development attachment can reach shared services but must not reach production.
- **Design.** Model a development ingress table with a default inspection route, an explicit shared-services route and a more specific production blackhole. Check longest prefix, then separately check return routes during design review.
- **Trade-off.** An explicit discard can prevent fallback through a broader route. It also needs ownership and review when new production ranges are allocated.
- **Expected result.** Shared services use their attachment, production is discarded and unrelated addresses use the explicit default. The local model uses synthetic addresses and omits equal-prefix priority.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
from ipaddress import ip_address, ip_network

entries = [
    (ip_network("0.0.0.0/0"), "inspection"),
    (ip_network("10.20.0.0/16"), "shared services"),
    (ip_network("10.30.0.0/16"), "discard"),
]


def next_hop(destination):
    address = ip_address(destination)
    return max((entry for entry in entries if address in entry[0]),
               key=lambda entry: entry[0].prefixlen)[1]


cases = ["10.20.1.4", "10.30.1.4", "192.0.2.4"]
assert [next_hop(address) for address in cases] == ["shared services", "discard", "inspection"]
for address in cases:
    print(f"{address}: {next_hop(address)}")
```

```text
10.20.1.4: shared services
10.30.1.4: discard
192.0.2.4: inspection
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The attachment is available but unreachable | Verify source VPC subnet route, source table association and destination route, then verify the reverse path. | [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) |
| A new prefix reaches an unexpected domain | Review propagation scope, static routes and prefix specificity in the ingress table. | [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) |
| Stateful inspection observes only one direction | Compare both directions' routes and the relevant appliance-mode configuration. | [Transit Gateway guide](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Transit Gateway Tutorial (Hands On)](https://www.youtube.com/watch?v=-bbAXe9NS4c) | Cloud Guru | 2024-11 | Follow an independent attachment and route setup. |
| [AWS Networking: Cross-Account VPC Connectivity with Transit Gateway \| VPC Peering vs Transit Gateway](https://www.youtube.com/watch?v=0oFA85riqO4) | SuccPinn Cloud & DevOps + AI | 2025-09 | Compare multi-account attachments with VPC peering. |
| [AWS re:Invent 2024 - Dive into the depths of routing on AWS (NET318)](https://www.youtube.com/watch?v=2tHMnbTj4pw) | AWS Events | 2024-12 | Trace route selection and return paths in a detailed architecture session. |
| [AWS re:Invent 2020: Using AWS Transit Gateway for your multicast workloads](https://www.youtube.com/watch?v=7TOgcS4Uj2E) | AWS Events | 2021-02 | Review multicast as a specialized transit gateway design. Verify present-day support before adopting it. |
| [AWS re:Invent 2025 - Hybrid connectivity at scale: A deep dive into AWS Direct Connect (NET403)](https://www.youtube.com/watch?v=OXfOwjDd6lY) | AWS Events | 2025-12 | Map Direct Connect gateways and transit virtual interfaces into a multi-VPC hybrid design. Compare declared route propagation with advertised prefixes. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the ingress route table association for each attachment. Declare propagation separately to make segmentation visible. | [CloudFormation TransitGatewayRouteTableAssociation](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-transitgatewayroutetableassociation.html) |
| Terraform AWS provider | Check attachment ownership and explicitly applied associations. Compare provider results against an approved route matrix. | [Terraform ec2_transit_gateway_route_table_association](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ec2_transit_gateway_route_table_association) |
| AWS CLI and SDK | Query routes for the intended ingress table and compare matching routes, propagation and attachment targets against the planned path. | [CLI search-transit-gateway-routes](https://docs.aws.amazon.com/cli/latest/reference/ec2/search-transit-gateway-routes.html) · [Boto3 ec2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2.html) · [CLI get-transit-gateway-route-table-propagations](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-transit-gateway-route-table-propagations.html) |
| CI/CD or operational review | Compare fictional forward and reverse paths before and after changing association or propagation. Include expected isolation and an inspection path with deliberate asymmetry. | [Transit Gateway route tables](https://docs.aws.amazon.com/vpc/latest/tgw/tgw-route-tables.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Segmentation and route ownership | Separate network-table administration and attachment requests. Review shared routing approval, permitted prefixes and inspection owner before accepting a new account. |
| Inspection, visibility and cost | Design redundant paths and document asymmetric routing and overlapping CIDR risks. Include expected attachment and data processing charges. [Transit Gateway pricing](https://aws.amazon.com/transit-gateway/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw a traffic path using the [Transit Gateway guide](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) and label the ingress table. | Trace which table decides the outgoing attachment for a request and how the return route is chosen. |
| 2 | Run the [route lookup model](#evaluate-fictional-segmented-transit-routes). | Explain which reverse route the result assumes. |
| 3 | Design a production and development route-table matrix for two VPCs and a hybrid connection. | Produce a reachability matrix with one deliberate deny and explicit routing to the hybrid network. |

## Start-here bookmarks

- [How Transit Gateway works](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html) for propagation and preference.
- [Quotas](https://docs.aws.amazon.com/vpc/latest/tgw/transit-gateway-quotas.html) and [pricing](https://aws.amazon.com/transit-gateway/pricing/) for sizing.
