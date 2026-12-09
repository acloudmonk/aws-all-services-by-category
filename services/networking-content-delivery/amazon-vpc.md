# Amazon Virtual Private Cloud (VPC)

[Networking & Content Delivery](README.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [AWS Budgets](../cloud-financial-management/aws-budgets.md)

Amazon VPC gives AWS workloads a logically isolated network with a defined address space, routes, and traffic controls. Read this guide to trace where packets go, identify what permits or blocks them, and choose how workloads connect to the internet or AWS services. The network below is fictional and needs no AWS account or deployment. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Amazon VPC overview](https://aws.amazon.com/vpc/) · [VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) · [VPC FAQ](https://aws.amazon.com/vpc/faqs/) | Understand network scope, components, connectivity choices, and common questions. |
| [AWS two-AZ example with private subnets and NAT](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html) | Compare the fictional network below with an AWS reference design. Read the example for its architecture and route tables. |
| [VPC pricing](https://aws.amazon.com/vpc/pricing/) | The base VPC has no additional charge. Model NAT gateway time and data processing, applicable public IPv4 and data transfer charges, and optional components such as interface endpoints. |
| [VPC resource quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html) · [VPC endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/vpc-service.html) | Check VPCs per Region, subnet and route table limits, endpoint quotas, and the control-plane API endpoint. |
| [VPC API actions](https://docs.aws.amazon.com/ec2/latest/devguide/OperationList-query-vpc.html) · [AWS CLI EC2 reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/) | Find VPC, subnet, gateway, and routing operations under the Amazon EC2 API and CLI. |

## Topic-wise references

### Foundations

| Topic | What to know |
| --- | --- |
| [VPC and subnet scope](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) | A VPC is regional. A subnet is a range of addresses within that VPC and belongs to one Availability Zone (AZ). |
| [CIDR planning](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html) | Choose a range large enough for growth. Use non-overlapping ranges when you expect routed connectivity to other networks. |
| [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html) · [Route priority](https://docs.aws.amazon.com/vpc/latest/userguide/route-tables-priority.html) | Each subnet uses a route table. The local route covers the VPC address space. AWS chooses the most specific matching destination, so a more specific route can take precedence over the default route. |
| [Internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) | A public subnet has a direct route to an internet gateway. For direct IPv4 internet traffic, a workload also needs a public IPv4 address and applicable security rules must permit the flow. |
| [Security groups and network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html) | Security groups apply at the network interface and track allowed connections. Network ACLs apply at the subnet boundary and are stateless, so their rules must permit both directions of a flow. |

### Egress and private connectivity

| Topic | What to know |
| --- | --- |
| [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html) | A public NAT gateway allows resources with private IPv4 addresses to initiate connections to the internet. It supports return traffic for those connections while blocking unsolicited inbound internet connections. |
| [Regional NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html) | The walkthrough uses one zonal public NAT gateway per AZ. Regional NAT is another design option with different routing and availability characteristics. |
| [Gateway endpoint for Amazon S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) | Associate a gateway endpoint with selected route tables for access to S3 in the same Region without traversing NAT or the internet gateway. It has no additional endpoint charge. |
| [Interface endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) | Interface endpoints use private IP addresses on elastic network interfaces for supported services. Check private DNS, endpoint security group rules, and pricing. |
| [VPC peering and Transit Gateway](https://docs.aws.amazon.com/prescriptive-guidance/latest/secure-outbound-network-traffic/vpc-region-communication.html) | Peering directly connects two VPCs and does not provide transitive routing. Consider Transit Gateway when a central routing hub is needed. |

### A fictional two-AZ network

**Verification** Design exercise.

- **Requirements.** Two private application subnets need outbound IPv4 access and a private path to Amazon S3.
- **Design.** Compare the same-AZ egress path with the more specific S3 endpoint route.
- **Trade-off.** Zonal NAT gateways keep ordinary egress local to each AZ and introduce per-gateway cost and routing ownership.
- **Expected result.** Ordinary internet destinations use the configured NAT gateway. The S3 prefix list selects the gateway endpoint for applicable requests.

Use the private IPv4 range `10.20.0.0/16`. Each AZ has a public subnet for a zonal NAT gateway and a private subnet for application instances. Give each public NAT gateway an Elastic IP address. The application instances use private addresses. Both private route tables are associated with the same S3 gateway endpoint in this VPC.

```mermaid
flowchart LR
  Internet["Public internet"]
  S3["Amazon S3 in the same Region"]
  subgraph VPC["VPC 10.20.0.0/16"]
    IGW["Internet gateway"]
    EP["S3 gateway endpoint"]
    subgraph ZA["Availability Zone A"]
      A1["Private 10.20.10.0/24 — app"]
      A2["Public 10.20.0.0/24 — NAT A"]
      A1 -->|Default IPv4 route| A2
    end
    subgraph ZB["Availability Zone B"]
      B1["Private 10.20.11.0/24 — app"]
      B2["Public 10.20.1.0/24 — NAT B"]
      B1 -->|Default IPv4 route| B2
    end
    A2 --> IGW
    B2 --> IGW
    A1 -->|S3 prefix list route| EP
    B1 -->|S3 prefix list route| EP
  end
  IGW --> Internet
  EP --> S3
```

The arrows show outbound routes. The public subnets use `0.0.0.0/0` to reach the internet gateway. Each private subnet uses the same default destination with its own AZ's NAT gateway as the target. Each subnet's route table also retains the local VPC route.

| Example flow | Expected path |
| --- | --- |
| App A to a public package repository | Its private route table selects NAT A. The public subnet's default route takes the translated traffic to the internet gateway. |
| App B to an S3 bucket in the same Region | The route for the S3 prefix list takes precedence over the default route. Traffic goes to the gateway endpoint. IAM and applicable bucket and endpoint policies still govern access. |
| App A to App B at its private IP | The local VPC route handles the traffic. The relevant security group and network ACL rules still determine whether the flow is allowed. |
| A public internet client to an app instance | This design provides no direct inbound internet path to the private instance. An application that needs inbound HTTPS could use an internet-facing load balancer in the public subnets and allow app traffic from its security group. |

### Continue with connectivity and ingress

| Goal | Lesson |
| --- | --- |
| Privately expose one service or resource to consumers | [AWS PrivateLink](aws-privatelink.md) |
| Route between many networks and control propagation | [AWS Transit Gateway](aws-transit-gateway.md) |
| Resolve private or hybrid DNS names | [Amazon Route 53](amazon-route-53.md) |
| Distribute ingress to healthy targets | [Elastic Load Balancing](elastic-load-balancing.md) |

## Development and troubleshooting tools

| Question | First checks and evidence | References |
| --- | --- | --- |
| Which path should traffic take? | Identify the source subnet and its associated route table, then match the destination. Check the return path, relevant security group rules, and both directions in subnet ACLs. | [Route priority](https://docs.aws.amazon.com/vpc/latest/userguide/route-tables-priority.html) |
| Which network component blocks reachability? | Reachability Analyzer evaluates supported configuration paths without sending packets. Use its result to identify missing routes or restrictive rules. | [How Reachability Analyzer works](https://docs.aws.amazon.com/vpc/latest/reachability/how-reachability-analyzer-works.html) |
| What traffic was observed? | VPC Flow Logs capture network flow metadata such as addresses, ports, protocol, and accept or reject status. Read flow records as evidence of traffic rather than application content. | [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |
| Why does a private endpoint hostname fail? | Check how the name resolves from the workload network, whether the route and endpoint security rules permit the connection, and whether applicable endpoint or service policies allow the request. | [DNS for interface endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html) |

## Videos and training

Use console demos as viewing material. Check current AWS documentation for pricing, interface changes, and newer connectivity options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon VPC (with Console Tutorial)](https://www.youtube.com/watch?v=3FumWkHSusY) | Be A Better Dev | 2024-05 | Independent introduction to address spaces, subnets, route tables, and VPC concepts. |
| [AWS VPC Beginner to Pro - Virtual Private Cloud Tutorial](https://www.youtube.com/watch?v=g2JOHLHh4rI) | freeCodeCamp.org | 2021-10 | Longer independent walkthrough of VPC components. Use current AWS docs for feature and console differences. |
| [AWS Networking Foundations: VPC to Hybrid](https://aws.amazon.com/video/watch/93425b7df63/) | Amazon Web Services | 2024-11 | Relates VPC components to hybrid network design. |
| [AWS re:Invent 2025 - AWS Networking Fundamentals: Connect, secure and scale (NET208)](https://www.youtube.com/watch?v=nXBqxnp5ybY) | AWS Events | 2025-12 | Compare network access, segmentation and traffic distribution across an AWS architecture. |

### Connectivity, design and troubleshooting

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How can I connect to my Amazon VPC?](https://www.youtube.com/watch?v=gkJL1SnhwLA) | Amazon Web Services | 2023-09 | Reviews connectivity options, including VPC peering and Transit Gateway. |
| [Advanced VPC Designs and New Capabilities](https://aws.amazon.com/video/watch/b3869053f98/) | Amazon Web Services | 2024-11 | Explores IP address management, private connectivity, and larger network designs. |
| [AWS VPC Tutorial: Build Complete Network from Scratch with Public/Private Subnets \| Hands-On Lab](https://www.youtube.com/watch?v=1AUNE78UOco) | Namrata Mulwani | 2025-12 | Follow a complete VPC build and trace the public and private subnet route table associations before attempting the fictional two-AZ design. |
| [Keep Your Network Traffic in AWS with VPC Endpoints \| Overview and Tutorial](https://www.youtube.com/watch?v=jo3X_aay4Vs) | Be A Better Dev | 2023-06 | Compare a gateway endpoint with an interface endpoint. Trace the route table, endpoint network interface and DNS choices. |
| [AWS VPC Reachability Analyzer Tutorial \| Troubleshoot EC2 to RDS MySQL Connectivity](https://www.youtube.com/watch?v=-0lKPTXD_5Q) | IAAS Academy | 2025-12 | Use the EC2-to-RDS scenario to distinguish what Reachability Analyzer can infer from configuration from what an application probe measures. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Trace how a VPC and its routing resources fit together. Review explicit subnet route table associations so workloads use the intended routes. | [CloudFormation VPC](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-vpc.html) · [CloudFormation route table](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-routetable.html) |
| Terraform AWS provider | Read how CIDRs, AZs, subnet tiers, and gateway options appear as configuration inputs. | [Terraform AWS provider VPC resource](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc) · [Terraform AWS VPC module](https://github.com/terraform-aws-modules/terraform-aws-vpc) |
| AWS CLI and SDK | Use `describe-route-tables` to inspect subnet associations, route targets and route state. Check network interfaces and endpoints separately when a route alone does not explain the observed path. | [CLI describe-route-tables](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-route-tables.html) · [Boto3 ec2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2.html) · [VPC API actions](https://docs.aws.amazon.com/ec2/latest/devguide/OperationList-query-vpc.html) |
| CI/CD or operational review | Review a synthetic route table diff before promotion. Include a more specific S3 path, ordinary internet egress and an app subnet assigned to the wrong route table. Record the proposed rollback. | [VPC route priority](https://docs.aws.amazon.com/vpc/latest/userguide/route-tables-priority.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Network path and traffic controls | Use routing to define available paths and security controls to restrict what flows through them. Limit security group access to needed ports and sources. When applying custom network ACLs, account for the return path and relevant ephemeral ports. [VPC infrastructure security](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html) |
| Address planning and ownership | Plan address allocation before connecting workloads across accounts or on premises. Consider IP Address Manager when multiple teams need coordinated allocations. [Amazon VPC IPAM](https://docs.aws.amazon.com/vpc/latest/ipam/what-it-is-ipam.html) · [AWS Security Reference Architecture networking guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/network.html) |
| Egress availability and cost | Compare availability and operating cost together. A same-AZ zonal NAT path avoids depending on another AZ's gateway, while a gateway endpoint can handle eligible S3 traffic without NAT processing. Review the actual workload's public IPv4, NAT, endpoint, and data transfer requirements. [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/) |

## Study plan

| Session | Focus | Suggested activity |
| --- | --- | --- |
| 1 | VPC scope, CIDRs, and subnet placement | Check that each subnet in the fictional network fits within the VPC and that the ranges are disjoint. |
| 2 | Route tables, gateways, and endpoints | Trace the four example flows and name the route selected from the source subnet. |
| 3 | Security and troubleshooting | Explain how a routing error differs from a security group or ACL denial and choose the AWS tool that would help investigate each. |

## Start-here bookmarks

- [VPC User Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html) · [Subnet route tables](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html)
- [Two-AZ private subnet example](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-example-private-subnets-nat.html) · [VPC security controls](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)
- [VPC pricing](https://aws.amazon.com/vpc/pricing/) · [VPC resource quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
