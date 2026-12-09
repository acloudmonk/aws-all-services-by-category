# AWS PrivateLink

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [Amazon VPC Lattice](amazon-vpc-lattice.md) · [Elastic Load Balancing](elastic-load-balancing.md)

AWS PrivateLink provides private access to specific services or resources through VPC endpoints. Learn the provider and consumer responsibilities, how DNS and endpoint placement affect the path, and how to distinguish connection access from application authorization.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [PrivateLink guide](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html) · [FAQ](https://aws.amazon.com/privatelink/faqs/) · [Pricing](https://aws.amazon.com/privatelink/pricing/) | Learn which endpoint types connect the consumer to a service or resource and how each is billed. |
| [Create an interface endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) · [CreateVpcEndpoint API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateVpcEndpoint.html) · [PrivateLink quotas](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-limits-endpoints.html) | Find interface endpoint setup and API properties, and check applicable endpoint counts and quotas. |
| [VPC endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/vpc-service.html) · [Access VPC resources](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html) · [Access service networks](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-service-networks.html) | Compare resource and service-network endpoints with the broader VPC API limits. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Consumer path | In the interface endpoint model, private endpoint network interfaces receive connections from consumers. Check subnet and AZ placement, endpoint security groups and DNS. A private DNS name can map ordinary AWS service names to private addresses where supported and configured. | [Interface endpoint setup](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) |
| Provider path | For an endpoint service, verify service permissions, endpoint acceptance where required, supported zones and healthy backend targets. Resource and service-network endpoints represent different resource-sharing paths. Unlike a routed hub, an endpoint exposes a specified service or resource boundary. | [PrivateLink overview](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html) |
| Policy and cost | Check endpoint policies where supported, resource policies, the caller's IAM and application permissions. Compare hourly and data-processing costs with the workload's availability and traffic requirements. | [PrivateLink FAQ](https://aws.amazon.com/privatelink/faqs/) · [Pricing](https://aws.amazon.com/privatelink/pricing/) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Endpoint remains pending | Check endpoint service allowed principals and whether acceptance is required. | [PrivateLink overview](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html) |
| SDK or browser still uses the public hostname's public answer | Check private DNS, VPC DNS attributes and the resolver path. | [Interface endpoint setup](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) |
| Only one AZ's clients fail | Compare endpoint ENI placement, security groups and provider target health. | [Interface endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS PrivateLink Explained: Consumer VPC, Provider NLB, Endpoint Service — Full Animated Deep Dive](https://www.youtube.com/watch?v=j4aSEwg_NzI) | DevXOps Tech | 2026-03 | Trace consumer interfaces, a provider NLB and its endpoint service. |
| [AWS PrivateLink \| VPC Endpoint Service \| Demo](https://www.youtube.com/watch?v=0bHXWIM4_0o) | Pythoholic | 2020-12 | Follow the provider and consumer workflow in a third-party demo. |
| [AWS re:Invent 2024 -Simplify cross-VPC resource access with PrivateLink and VPC Lattice (NET218-NEW)](https://www.youtube.com/watch?v=SRgwjU18nvk) | AWS Events | 2024-12 | Compare resource and service-network connectivity patterns. |
| [How do I use an interface VPC endpoint to access an API Gateway private REST API in another account?](https://www.youtube.com/watch?v=k4Nh0o2GdGw) | Amazon Web Services | 2025-11 | Study a private API example to understand cross-account endpoint and policy boundaries. |
| [Keep Your Network Traffic in AWS with VPC Endpoints \| Overview and Tutorial](https://www.youtube.com/watch?v=jo3X_aay4Vs) | Be A Better Dev | 2023-06 | Compare gateway and interface endpoints, then identify the private DNS and endpoint interface settings that apply to a consumer VPC. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review endpoint type, service name, subnets, security groups and private DNS before proposing replacement. | [CloudFormation VPCEndpoint](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-vpcendpoint.html) |
| Terraform AWS provider | Verify endpoint type and selectors, and check the ownership boundary between the consumer endpoint and provider service. | [Terraform vpc_endpoint](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpc_endpoint) |
| AWS CLI and SDK | Read the consumer endpoint state, interfaces, subnet placement and private DNS settings. Check the provider endpoint service separately. | [CLI describe-vpc-endpoints](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-vpc-endpoints.html) · [Boto3 ec2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2.html) · [CLI describe-vpc-endpoint-service-configurations](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-vpc-endpoint-service-configurations.html) |
| CI/CD or operational review | Check a synthetic consumer in each approved AZ. Record endpoint state, private DNS, security group expectations and application health as separate review signals. | [Interface endpoint creation and configuration](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Provider and consumer controls | Approve provider principals explicitly and constrain consumer security groups and endpoint policy as supported. Preserve TLS and workload authorization because the endpoint is a network boundary. [PrivateLink FAQ](https://aws.amazon.com/privatelink/faqs/) |
| Availability and cost | Plan endpoint redundancy by AZ and validate the behavior of service discovery and backend health after a failure. [PrivateLink quotas](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-limits-endpoints.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw a provider endpoint service and consumer network interface from the [PrivateLink guide](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html). | Trace the DNS answer to the consumer endpoint network interface and the provider service. |
| 2 | Walk the [diagnostic example](#diagnose-a-fictional-endpoint-connection). | Identify the evidence owner for each layer. |
| 3 | Compare the interface endpoint model with a resource endpoint or a service-network endpoint. | Identify the supported target and owning team for an interface, resource or service-network endpoint. |

## Start-here bookmarks

- [Interface endpoint setup](https://docs.aws.amazon.com/vpc/latest/privatelink/create-interface-endpoint.html) for consumer details.
- [Access VPC resources](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html) for resource endpoints.
- [Pricing](https://aws.amazon.com/privatelink/pricing/) for capacity design.
