# AWS PrivateLink

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [Amazon VPC Lattice](amazon-vpc-lattice.md) · [Elastic Load Balancing](elastic-load-balancing.md)

AWS PrivateLink provides private access to specific services or resources through VPC endpoints. Learn the provider and consumer responsibilities, how DNS and endpoint placement affect the path, and how to distinguish connection access from application authorization.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [PrivateLink guide](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html) · [FAQ](https://aws.amazon.com/privatelink/faqs/) · [Pricing](https://aws.amazon.com/privatelink/pricing/)
- [Create an interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) · [CreateVpcEndpoint API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateVpcEndpoint.html) · [PrivateLink quotas](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-limits-endpoints.html)
- [VPC endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/vpc-service.html) · [Access VPC resources](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html) · [Access service networks](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-service-networks.html)

## Topic-wise references

- **Consumer path.** In the interface endpoint model, private endpoint network interfaces receive connections from consumers. Check subnet and AZ placement, endpoint security groups and DNS. A private DNS name can map ordinary AWS service names to private addresses where supported and configured. [Interface endpoint setup](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html)
- **Provider path.** For an endpoint service, verify service permissions, endpoint acceptance where required, supported zones and healthy backend targets. Resource and service-network endpoints represent different resource-sharing paths. Unlike a routed hub, an endpoint exposes a specified service or resource boundary. [PrivateLink overview](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)
- **Policy and cost.** Check endpoint policies where supported, resource policies, the caller's IAM and application permissions. Compare hourly and data-processing costs with the workload's availability and traffic requirements. [PrivateLink FAQ](https://aws.amazon.com/privatelink/faqs/) · [Pricing](https://aws.amazon.com/privatelink/pricing/)

### Diagnose a fictional endpoint connection

**Verification** Design exercise.

- **Requirements.** Two VPCs consume a privately exposed inventory service. The server has healthy targets and TLS enabled. The consumer in each case must confirm private DNS resolution, endpoint reachability and application authorization.
- **Design.** Use a separate observation for each layer so the owner can fix the first failing dependency.
- **Trade-off.** Narrow service exposure avoids broad routed connectivity. Resolving shared DNS, endpoint lifecycle and costs becomes part of service operations.
- **Expected result.** A public DNS answer, a blocked TCP path and an application rejection are routed to different owners.

| Observation | First check | Interpretation |
| --- | --- | --- |
| Service name resolves to a public address in the expected private-DNS case | Verify DNS configuration from the consuming VPC | Check endpoint DNS context |
| Private address resolves but TCP fails | Inspect endpoint security group, network path, and provider health | Troubleshoot transport |
| TLS succeeds and service rejects the request | Verify workload identity and application permissions | Troubleshoot authorization |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Endpoint remains pending | Check endpoint service allowed principals and whether acceptance is required. [PrivateLink overview](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html) |
| SDK or browser still uses the public hostname's public answer | Check private DNS, VPC DNS attributes and the resolver path. [Interface endpoint setup](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) |
| Only one AZ's clients fail | Compare endpoint ENI placement, security groups and provider target health. [Interface endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) |

## Videos and training

- [AWS PrivateLink Explained: Consumer VPC, Provider NLB, Endpoint Service — Full Animated Deep Dive](https://www.youtube.com/watch?v=j4aSEwg_NzI) · DevXOps Tech. Trace consumer interfaces, a provider NLB and its endpoint service.
- [AWS PrivateLink | VPC Endpoint Service | Demo](https://www.youtube.com/watch?v=0bHXWIM4_0o) · Pythoholic. Follow the provider and consumer workflow in a third-party demo.
- [AWS re:Invent 2024 -Simplify cross-VPC resource access with PrivateLink and VPC Lattice (NET218-NEW)](https://www.youtube.com/watch?v=SRgwjU18nvk) · AWS Events. Compare resource and service-network connectivity patterns.
- [How do I use an interface VPC endpoint to access an API Gateway private REST API in another account?](https://www.youtube.com/watch?v=k4Nh0o2GdGw) · Amazon Web Services. Study a private API example to understand cross-account endpoint and policy boundaries.

## DevOps and infrastructure as code

- Version endpoint type, service name, subnets, endpoint policies and DNS choices. Review replacement implications for endpoint identities and private DNS. [CloudFormation VPCEndpoint](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-vpcendpoint.html)
- Define synthetic connectivity tests for approved consumers and separate service health from DNS or endpoint health.

## Security and enterprise architecture

- Approve provider principals explicitly and constrain consumer security groups and endpoint policy as supported. Preserve TLS and workload authorization because the endpoint is a network boundary. [PrivateLink FAQ](https://aws.amazon.com/privatelink/faqs/)
- Plan endpoint redundancy by AZ and validate the behavior of service discovery and backend health after a failure. [PrivateLink quotas](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-limits-endpoints.html)

## Study plan

1. Draw a provider endpoint service and consumer network interface from the [PrivateLink guide](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html).
2. Walk the [diagnostic example](#diagnose-a-fictional-endpoint-connection) and identify the evidence owner for each layer.
3. Compare the interface endpoint model with a resource endpoint or a service-network endpoint.

## Start-here bookmarks

- [Interface endpoint setup](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) for consumer details.
- [Access VPC resources](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html) for resource endpoints.
- [Pricing](https://aws.amazon.com/privatelink/pricing/) for capacity design.
