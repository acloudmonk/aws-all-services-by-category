# AWS Firewall Manager

[Security, Identity & Compliance](README.md) · [AWS Network Security Manager](../networking-content-delivery/aws-network-security-manager.md) · [AWS WAF](aws-waf.md) · [AWS Organizations](../management-governance/aws-organizations.md)

AWS Firewall Manager applies supported protection policies at organization scale. Learn to scope policies, inspect compliance and plan remediation ownership across accounts.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Firewall Manager Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html) | Understand the delegated administrator, policy scope and compliance model. |
| [FAQ](https://aws.amazon.com/firewall-manager/faqs/) | Check supported policies, account scope and service prerequisites. |
| [Pricing](https://aws.amazon.com/firewall-manager/pricing/) | Estimate management costs and charges for underlying protections. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/fms/) | Look up policy, compliance and administration operations. |
| [WAF policy management](https://docs.aws.amazon.com/waf/latest/developerguide/how-fms-manages-web-acls.html) | Review how policies handle existing web ACLs and rule groups. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Policy and scope | Choose a supported type, configure administrator ownership and verify organization and resource prerequisites. Scope explicitly by account, organizational unit and applicable resource filters. | [Firewall Manager policy scope and lifecycle](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html) |
| Compliance and remediation | Compare what the service evaluates with the actual state of each resource. Pilot the policy and validate expected compliance before remediation; record exceptions and cleanup behavior. | [Policy compliance evidence](https://docs.aws.amazon.com/waf/latest/developerguide/fms-compliance.html) |
| Product comparison | Compare Firewall Manager policy types with the existing Network Security Manager guide for deployment hierarchy and support. Confirm the current structure and product availability before evaluating migration. | [How Firewall Manager manages web ACLs](https://docs.aws.amazon.com/waf/latest/developerguide/how-fms-manages-web-acls.html) |

### Pilot an organization protection policy

**Verification** Design exercise.

- **Requirements.** The organization needs consistent WAF coverage, with a test account and an approved temporary exception.
- **Design.** Evaluate only the pilot scope first. Compare expected and observed associations, and identify exclusions before enabling remediation.
- **Trade-off.** Central administration improves consistency but expands possible impact. A pilot narrows the rollback scope.
- **Expected result.** The pilot detects a missing association and leaves the documented exception reviewable.

| Observation | First check or decision |
| --- | --- |
| Test account missing WAF association | Review policy and approved remediation |
| Documented short-lived exception | Track expiry and owner |
| Protected production account outside pilot | Keep broad deployment approval separate |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A resource is absent from compliance status | Check administrator, Region, supported resource type and inclusion filters. | [CLI get-compliance-detail](https://docs.aws.amazon.com/cli/latest/reference/fms/get-compliance-detail.html) |
| An existing web ACL conflicts with policy | Read policy-specific behavior and compare the actual association to the rollout design. | [CLI get-policy](https://docs.aws.amazon.com/cli/latest/reference/fms/get-policy.html) |
| Remediation surprises a member account | Check auto-remediation and scope history and follow the approved rollback. | [Policy compliance evidence](https://docs.aws.amazon.com/waf/latest/developerguide/fms-compliance.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with AWS Firewall Manager \| Amazon Web Services](https://www.youtube.com/watch?v=FGhKpPDBvXc) | Amazon Web Services | 2023-04 | Identify organization and administrator setup requirements. |
| [Deploy WAF rules across multiple accounts using AWS Firewall Manager \| Amazon Web Services](https://www.youtube.com/watch?v=fwFHTxtSN2M) | Amazon Web Services | 2023-02 | Trace a scoped WAF policy across multiple accounts. |
| [Using AWS Firewall Manager to audit unrestricted IPv4 and IPv6 allow rules \| Amazon Web Services](https://www.youtube.com/watch?v=UZ6w0IG7npY) | Amazon Web Services | 2023-11 | Review audit findings before remediating security group rules. |
| [AWS Firewall Manager — Central Protection Across Accounts \| AWS Security Specialty SCS-C02](https://www.youtube.com/watch?v=5xxZXcXQ2CY) | Network Intelligence | 2026-06 | Use a third-party overview to distinguish scope, policy and compliance. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review resource selectors, remediation and cleanup settings together. Start with read-only compliance evidence as an approval input. Version policy scope and rules with named owners. Create a readback matrix and separate evaluation from enablement. | [CloudFormation policy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-fms-policy.html) |
| Terraform | Check include and exclude scopes and the managed service data before any remediation change. | [AWS provider fms_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/fms_policy) |
| AWS CLI and SDK | Review the request inputs and response fields for get compliance detail. Use synthetic values for any local readback checks. | [CLI get-compliance-detail](https://docs.aws.amazon.com/cli/latest/reference/fms/get-compliance-detail.html) · [Boto3 fms](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/fms.html) |
| CI/CD or operational review | Review an expected resource matrix for one in-scope and one out-of-scope account. Compare the generated remediation and cleanup plan with the resource owner. Review cleanup on scope removal and deployment update behavior before broad rollout. | [Firewall Manager documentation and lifecycle](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Limit delegated administrator roles. Separate approving exceptions, operating policy and auditing compliance. |
| Design and operational trade-offs | Review underlying protection charges with management pricing and account-specific operational ownership. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw organization, administrator, policy and attachment. | Show where the policy scope is declared and where compliance is evaluated. |
| 2 | Work through [pilot an organization protection policy](#pilot-an-organization-protection-policy). | Explain how to verify a pilot is safe before remediation. |
| 3 | Compare the current workflow with Network Security Manager for a migration assessment. | List the policies, resources and approval steps that need migration review. |

## Start-here bookmarks

- [Firewall Manager Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/fms-chapter.html) for the operating model.
- [WAF policy management](https://docs.aws.amazon.com/waf/latest/developerguide/how-fms-manages-web-acls.html) for service-specific constraints.
- [Pilot an organization protection policy](#pilot-an-organization-protection-policy) for a worked example.
