# AWS Resource Access Manager

[Security, Identity & Compliance](README.md) · [AWS Organizations](../management-governance/aws-organizations.md) · [AWS Transit Gateway](../networking-content-delivery/aws-transit-gateway.md) · [AWS IAM](aws-iam.md)

AWS RAM lets owners share supported resources across accounts and organization boundaries. Learn to evaluate what is shared, who can use it and which permissions still apply.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [RAM User Guide](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html) | Understand how a resource owner controls a share and its consumers. |
| [FAQ and cost](https://aws.amazon.com/ram/faqs/) | Check sharing eligibility and underlying resource charges. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/ram/) | Look up resource shares, principals, associations and permissions. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ram.html) | Check endpoints and sharing-related quotas. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Share, principals and permissions | A resource share associates supported resources with principals. Check supported resource types and managed permissions. The owner and consumer remain distinct actors with separate authorization responsibilities. | [Service overview](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html) |
| Organization and invitation | Review whether organization sharing is enabled and when recipients need to accept an invitation. Check for service-specific limits and the Region of the resource. | [Resource sharing workflow](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html) |
| Revocation and operations | Verify how removing a principal, leaving an organization or changing permissions affects resource access and existing dependent resources. Coordinate offboarding with owners. | [Resource sharing workflow](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html) |

### Share a fictional network resource

**Verification** Design exercise.

- **Requirements.** A network owner shares a supported resource with a development organizational unit. A separate account should remain outside scope.
- **Design.** List in-scope and excluded principals and the expected consumer actions. Review an offboarding event.
- **Trade-off.** A resource share avoids duplicate infrastructure and creates dependency on the owner's change process.
- **Expected result.** Development can request the supported action, the excluded account lacks the share and removal triggers review of dependencies.

| Observation | First check or decision |
| --- | --- |
| Development OU member with required IAM permission | Use the shared resource as supported |
| Excluded account | No share |
| Consumer removed from intended scope | Confirm how dependent resources are affected with the owning service's documentation |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Consumer sees no resource | Check principal scope, Region, invitation and supported resource type. | [CLI get-resource-shares](https://docs.aws.amazon.com/cli/latest/reference/ram/get-resource-shares.html) |
| Consumer sees a resource but cannot use it | Review the managed share permissions and consumer IAM and service-specific prerequisites. | [CLI list-resource-share-permissions](https://docs.aws.amazon.com/cli/latest/reference/ram/list-resource-share-permissions.html) |
| A share stops working after account changes | Compare organization membership, share scope and resource owner state. | [CLI list-principals](https://docs.aws.amazon.com/cli/latest/reference/ram/list-principals.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Resource Access Manager](https://www.youtube.com/watch?v=KL9SICG52zY) | Amazon Web Services | 2020-06 | Identify the resource owner, share and participant. |
| [Using AWS RAM to share resources across accounts - SCS-C03](https://www.youtube.com/watch?v=zk99xtmO0kg) | Cybr | 2026-03 | Trace a cross-account share in a separate walkthrough. |
| [How to Share AWS Resources Securely Using AWS Resource Access Manager (RAM) \| Hands-On Demo](https://www.youtube.com/watch?v=stjv_g2oZqI) | SuccPinn Cloud & DevOps + AI | 2025-10 | Identify eligibility and access checks through a hands-on design. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review resource ARNs, principals, permission ARNs and whether external principals are allowed. Version share definitions and ownership metadata. Review principal and permission changes with the consumer before rollout. | [CloudFormation resourceshare](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ram-resourceshare.html) |
| Terraform | Compare share definition with the separately declared principal and resource associations. | [AWS provider ram_resource_share](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ram_resource_share) |
| AWS CLI and SDK | Review the request inputs and response fields for get resource shares. Use synthetic values for any local readback checks. | [CLI get-resource-shares](https://docs.aws.amazon.com/cli/latest/reference/ram/get-resource-shares.html) · [Boto3 ram](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ram.html) |
| CI/CD or operational review | Exercise offboarding with a fictional consumer. Confirm who approves revocation and which workloads would lose access. Keep an offboarding readback test and inventory downstream dependencies. | [Sharing AWS resources](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Limit permission to change shares. Record owner, participants and approved actions, and audit least privilege. |
| Design and operational trade-offs | Allow for the underlying service's usage charges and coordinate recovery ownership across accounts. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Sketch resource owner, share and consumer. | Identify who creates the share, who consumes it and what limits access. |
| 2 | Work through [share a fictional network resource](#share-a-fictional-network-resource). | Identify the difference between membership and permission to use the resource. |
| 3 | Write acceptance and revocation checks for a shared subnet or transit resource. | State what is verified at acceptance and what dependencies must be checked before revocation. |

## Start-here bookmarks

- [RAM User Guide](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ram.html) for service-specific constraints.
- [Share a fictional network resource](#share-a-fictional-network-resource) for a worked example.
