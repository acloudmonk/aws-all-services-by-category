# AWS Resource Access Manager

[Security, Identity & Compliance](README.md) · [AWS Organizations](../management-governance/aws-organizations.md) · [AWS Transit Gateway](../networking-content-delivery/aws-transit-gateway.md) · [AWS IAM](aws-iam.md)

AWS RAM lets owners share supported resources across accounts and organization boundaries. Learn to evaluate what is shared, who can use it and which permissions still apply.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [RAM User Guide](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html)
- [FAQ and cost](https://aws.amazon.com/ram/faqs/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/ram/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ram.html)

## Topic-wise references

- **Share, principals and permissions.** A resource share associates supported resources with principals. Check supported resource types and managed permissions. The owner and consumer remain distinct actors with separate authorization responsibilities.
- **Organization and invitation.** Review whether organization sharing is enabled and when recipients need to accept an invitation. Check for service-specific limits and the Region of the resource.
- **Revocation and operations.** Verify how removing a principal, leaving an organization or changing permissions affects resource access and existing dependent resources. Coordinate offboarding with owners.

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

| Symptom | Evidence to inspect |
| --- | --- |
| Consumer sees no resource | Check principal scope, Region, invitation and supported resource type. |
| Consumer sees a resource but cannot use it | Review the managed share permissions and consumer IAM and service-specific prerequisites. |
| A share stops working after account changes | Compare organization membership, share scope and resource owner state. |

## Videos and training

- [AWS Resource Access Manager](https://www.youtube.com/watch?v=KL9SICG52zY) · Amazon Web Services. Identify the resource owner, share and participant.
- [Using AWS RAM to share resources across accounts - SCS-C03](https://www.youtube.com/watch?v=zk99xtmO0kg) · Cybr. Trace a cross-account share in a separate walkthrough.
- [How to Share AWS Resources Securely Using AWS Resource Access Manager (RAM) | Hands-On Demo](https://www.youtube.com/watch?v=stjv_g2oZqI) · SuccPinn Cloud & DevOps + AI. Identify eligibility and access checks through a hands-on design.

## DevOps and infrastructure as code

- Version share definitions and ownership metadata. Review principal and permission changes with the consumer before rollout. [CloudFormation ResourceShare](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ram-resourceshare.html)
- Keep an offboarding readback test and inventory downstream dependencies.

## Security and enterprise architecture

- Limit permission to change shares. Record owner, participants and approved actions, and audit least privilege.
- Allow for the underlying service's usage charges and coordinate recovery ownership across accounts.

## Study plan

1. Sketch resource owner, share and consumer.
2. Work through [share a fictional network resource](#share-a-fictional-network-resource). Identify the difference between membership and permission to use the resource.
3. Write acceptance and revocation checks for a shared subnet or transit resource.

## Start-here bookmarks

- [RAM User Guide](https://docs.aws.amazon.com/ram/latest/userguide/what-is.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ram.html) for service-specific constraints.
- [Share a fictional network resource](#share-a-fictional-network-resource) for a worked example.
