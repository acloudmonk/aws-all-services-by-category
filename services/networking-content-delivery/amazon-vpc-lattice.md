# Amazon VPC Lattice

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [AWS PrivateLink](aws-privatelink.md) · [Elastic Load Balancing](elastic-load-balancing.md)

VPC Lattice connects services and resources across VPCs and accounts. Learn to distinguish service networks, service listeners and resource configurations, and to verify connectivity separately from application authorization.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User Guide](https://docs.aws.amazon.com/vpc-lattice/latest/ug/what-is-vpc-lattice.html) · [FAQ](https://aws.amazon.com/vpc/lattice/faqs/) · [Pricing](https://aws.amazon.com/vpc/lattice/pricing/) | Review service networks, consumer and producer paths and Lattice pricing dimensions. |
| [How Lattice works](https://docs.aws.amazon.com/vpc-lattice/latest/ug/how-it-works.html) · [API reference](https://docs.aws.amazon.com/vpc-lattice/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/vpc-lattice-service.html) | Trace a request, choose the correct operation and confirm service limits for the intended Region. |
| [Hands-on with VPC Lattice workshop](https://catalog.workshops.aws/handsonwithvpclattice/en-US/getting-started) | Use the workshop as design reading to compare service associations, listeners, targets and access policies. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Network, association and routing | A service network groups access to services and resources. Connect consumer VPCs using an applicable association or service-network endpoint. For a Lattice service, trace its listener and rules to the target group and keep target health separate from the network association. | [How Lattice works](https://docs.aws.amazon.com/vpc-lattice/latest/ug/how-it-works.html) |
| Resource configuration | Use the documented resource types and a resource gateway when exposing a native resource by configuration. Compare service listener routing with access to a resource at its native protocol. | [Access VPC resources](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-resources.html) · [Lattice architecture](https://docs.aws.amazon.com/vpc-lattice/latest/ug/how-it-works.html) |
| Authorization | Review the authentication type and any service-network and service auth policies. With AWS IAM authentication, trace request signing, the caller's identity and applicable policy boundaries. Also check associations, security groups and targets. | [Auth policies](https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html) |

### Route and authorize a fictional service request

**Verification** Design exercise.

- **Requirements.** Orders and Billing each own a service. A Checkout VPC may call both, with a reporting principal permitted to call only Billing. A Lab VPC is outside the approved network.
- **Design.** Model an association or endpoint check, authorization for the named service, then target health. Use fictional policy results in a deterministic table.
- **Trade-off.** A shared service network simplifies reachability. Fine-grained service permissions are still needed to express ownership boundaries.
- **Expected result.** Report a different reason for a closed network path, a denied operation, and an unhealthy target.

| Caller and request | Available evidence | Result |
| --- | --- | --- |
| Checkout to Billing | Connected, identity allowed, healthy target | Forward to Billing |
| Reporting role to Orders | Connected and caller lacks Orders permission | Authorization denies |
| Lab to Billing | No approved network path | Resolve connectivity first |
| Checkout to Orders | Connected and allowed, target unhealthy | Investigate target health |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The service resolves but returns 403 | Validate supplied principal, request signing, and applicable network or service auth policies. | [Auth policies](https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html) |
| Requests never reach a service | Verify connected VPC or endpoint, security groups and service association before inspecting listeners. | [How it works](https://docs.aws.amazon.com/vpc-lattice/latest/ug/how-it-works.html) |
| Only one operation or path fails | Check listener/rule selection, target health and access logs for the relevant resource. | [How it works](https://docs.aws.amazon.com/vpc-lattice/latest/ug/how-it-works.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2023 - Amazon VPC Lattice architecture patterns and best practices (NET326)](https://www.youtube.com/watch?v=zQk9AIPVdXs) | AWS Events | 2023-12 | Compare service-network and multi-account architecture patterns. |
| [AWS Summit Sydney 2025: Zero-Trust Application Networking with VPC Lattice](https://www.youtube.com/watch?v=5Fus2zHgKg4) | AWS Events | 2025-11 | Identify the authorization boundaries in a service-network design. |
| [AWS re:Invent 2024 -Simplify cross-VPC resource access with PrivateLink and VPC Lattice (NET218-NEW)](https://www.youtube.com/watch?v=SRgwjU18nvk) | AWS Events | 2024-12 | Compare service-network and direct resource exposure patterns. |
| [Building a VPC Lattice Architecture on AWS with CloudFormation (Full Live Build + Troubleshooting)](https://www.youtube.com/watch?v=EVhiLUmiJ-M) | Brett Gillett | 2025-03 | Follow a third-party CloudFormation build and separate configuration from connectivity troubleshooting. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review service-network authorization type and its associations, listeners and auth policy resources. | [CloudFormation ServiceNetwork](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-vpclattice-servicenetwork.html) |
| Terraform AWS provider | Review service-network scope and track VPC and service associations as separate changes. | [Terraform vpclattice_service_network](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/vpclattice_service_network) |
| AWS CLI and SDK | List service-network VPC associations and check their status and pagination. Compare the results with the intended caller VPC and service network. | [CLI list-service-network-vpc-associations](https://docs.aws.amazon.com/cli/latest/reference/vpc-lattice/list-service-network-vpc-associations.html) · [Boto3 vpc-lattice](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/vpc-lattice.html) |
| CI/CD or operational review | Use fictional caller, service and path combinations to distinguish network association, authorization, listener routing and target health before approving the change. | [VPC Lattice access logs](https://docs.aws.amazon.com/vpc-lattice/latest/ug/monitoring-access-logs.html) · [Pricing](https://aws.amazon.com/vpc/lattice/pricing/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Service and platform ownership | Limit sharing to intended consumer accounts and require workload-level authentication where appropriate. Review the effect of IAM and resource policies before allowing a new principal. [Access management](https://docs.aws.amazon.com/vpc-lattice/latest/ug/access-management-overview.html) |
| Access evidence and request cost | Record which teams own DNS, networking, target health, sharing and policy. Use a small migration group before making service networking changes broadly. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Trace a request using the [service networking guide](https://docs.aws.amazon.com/vpc-lattice/latest/ug/how-it-works.html). | Identify the caller connection, applicable auth policy, listener and selected target. |
| 2 | Work through the [design exercise](#route-and-authorize-a-fictional-service-request). | Add a new service with its own access rule. |
| 3 | Explain when to use a resource configuration or [PrivateLink](aws-privatelink.md). | Choose the access model for a shared application service and for a named resource reached through private connectivity. |

## Start-here bookmarks

- [How VPC Lattice works](https://docs.aws.amazon.com/vpc-lattice/latest/ug/how-it-works.html) for component relationships.
- [Auth policies](https://docs.aws.amazon.com/vpc-lattice/latest/ug/auth-policies.html) for identity boundaries.
