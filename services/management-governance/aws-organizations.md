# AWS Organizations

[Management & Governance](README.md) · [AWS Control Tower](aws-control-tower.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

AWS Organizations groups AWS accounts for consolidated billing, centralized administration, and policy controls. Design an OU hierarchy and explain how permission policies and organization guardrails contribute to an authorization result. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/organizations/faqs/) | Check common questions, availability, and product scope. |
| [Organizations API](https://docs.aws.amazon.com/organizations/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/organizations/faqs/#Pricing) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ao.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Accounts and OUs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_ous.html) | Use OUs to group accounts that need common policies and governance. Isolate high-risk tests and apply account lifecycle conventions. |
| [Authorization guardrails](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_authorization_policies.html) | SCPs constrain permissions of applicable principals in member accounts. RCPs constrain access to supported member-account resources. An authorization policy does not grant an action. |
| [Delegation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_best-practices_mgmt-acct.html) | Limit management account usage and use supported delegated administration. Distinguish the organization’s management account from a member account used for operations. |

### Pilot a Region guardrail

**Design exercise** using fictional inputs.

The fictional organization wants workloads in two approved Regions while preserving access needed for global services.

Model a test OU, identify affected calls, global exceptions, and the expected impact on automation. Pilot the guardrail design before wider adoption.

Broad enforcement limits unwanted Regions and can break legitimate cross-Region or global-service workflows. Testing the exception list takes time.

For one sample denied action, trace the account’s path through the OU tree and identify the guardrail that constrains the allowed IAM action.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A member-account role is denied despite IAM Allow | Check parent and account SCPs, any resource-side guardrails, and the applicable request context. Verify the policy type, caller, and affected entity. | [AWS guidance](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html) |
| A newly moved account now denies a previously allowed operation | Compare the previous and current OU paths and their inherited policy attachments. Record the actual caller, action, resource and conditions before changing controls. | [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I get started with AWS Organizations?](https://www.youtube.com/watch?v=RXntlwGpe-s) | Amazon Web Services | 2023-07 | Organizations setup basics. |
| [AWS Organizations Tutorial \| Create AWS Organization \| Organization Units \| Service Control Policy](https://www.youtube.com/watch?v=7am_CWLJTTU) | KnoDAX | 2024-03 | OU and SCP walkthrough. |
| [How do I use SCPs and tag policies to restrict resource creation in AWS Organizations?](https://www.youtube.com/watch?v=UzwVyYORuO0) | Amazon Web Services | 2025-12 | SCPs and tag policies in context. |
| [How do I manage multiple AWS accounts together using AWS Organizations?](https://www.youtube.com/watch?v=9LkX3mb3ceQ) | Amazon Web Services | 2022-09 | Member-account administration. |
| [Managing organization policies with AWS Organizations Tag Policies \| Amazon Web Services](https://www.youtube.com/watch?v=rRoYOeh2AXs) | Amazon Web Services | 2025-09 | Tag standardization in an organization. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review policy Type, Content, and TargetIds. Treat an attachment to the root as an organization-wide change. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-organizations-policy.html) |
| Terraform AWS provider | Review policy type, content and attachment scope. Keep policies and account moves independently reviewable so an OU change cannot obscure authorization impact. | [Terraform organizations_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/organizations_policy) |
| AWS CLI and SDK | Check policies attached to the account and repeat the check up the OU hierarchy. Compare the applicable policy type and record the old and new parent for an account move. | [CLI list-policies-for-target](https://docs.aws.amazon.com/cli/latest/reference/organizations/list-policies-for-target.html) · [Boto3 organizations](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/organizations.html) |
| CI/CD or operational review | Trace a fictional principal through root, OU and account policy attachments. Review allowed and denied requests before attaching a policy to a broader organizational boundary. | [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Policy inheritance and governance ownership | Delegate supported services, keep policy ownership explicit, and review OU moves for changes in inherited controls. [AWS architecture or security guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/organizations-security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between accounts and ous and authorization guardrails in this service. |
| 2 | Work through [Pilot a Region guardrail](#pilot-a-region-guardrail). | Trace the policy path for three fictional accounts and predict the effect of an OU move. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “A member-account role is denied despite IAM Allow”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) for the supported workflow and the prerequisites.
- [Accounts and OUs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_ous.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html) when reviewing the fictional symptom.
