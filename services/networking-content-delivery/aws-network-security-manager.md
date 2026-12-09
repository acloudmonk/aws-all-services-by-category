# AWS Network Security Manager

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [AWS Organizations](../management-governance/aws-organizations.md) · [AWS Transit Gateway](aws-transit-gateway.md)

AWS Network Security Manager centralizes the definition and rollout of network protection policies. Learn the rule, template, policy, scope and deployment hierarchy, and review effective configuration before enabling automated changes.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Developer Guide](https://docs.aws.amazon.com/network-security-manager/latest/devguide/what-is.html) · [FAQ](https://aws.amazon.com/network-security-manager/faqs/) · [Pricing](https://aws.amazon.com/network-security-manager/pricing/)
- [Resource and precedence model](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html) · [CreatePolicy API](https://docs.aws.amazon.com/network-security-manager/latest/APIReference/API_CreatePolicy.html) · [CLI](https://docs.aws.amazon.com/cli/latest/reference/network-security-manager/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/network-security-manager.html) · [Product quotas](https://docs.aws.amazon.com/network-security-manager/latest/devguide/quotas.html)

## Topic-wise references

- **Policy workflow.** Rules define a supported traffic inspection or firewall setting. Templates optionally package rules. Policies order rules and templates and specify enforcement settings. A deployment binds policy to a scope based on resources and applicable filters or organization boundaries. [How it works](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html)
- **Precedence and scope.** Scope mode, delegated administrator priority and policy priority matter when two policies apply. Traffic inspection rules can be aggregated in order, while conflicting configuration values use effective priority. A lower-priority deployment can show an out-of-sync result because a higher-priority configuration applies. [How it works](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html)
- **Publishing and remediation.** Review draft and active versions, deployment state, discovery coverage and remediation settings. Publishing and automatic remediation are distinct decisions. Check cleanup implications before removing a deployment or taking accounts out of scope. [How it works](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html)

### Review conflicting policy settings on a pilot resource

**Verification** Design exercise.

- **Requirements.** A security team wants to pilot a protection policy in one organizational unit. Two policies from the same administrator set the same supported configuration attribute.
- **Design.** Model the higher-priority configuration rule winning on that attribute. Use one in-scope and one excluded fictional resource and compare recorded effective versus expected values. Assume no additional administrator or explicit rule interaction.
- **Trade-off.** Centralized policy improves consistency while broad scope can increase impact. Review the effective configuration in the pilot and inspect status before enabling remediation.
- **Expected result.** The priority-10 policy wins over priority 20 for the one conflicting attribute. The higher-priority effective result can explain the lower-priority deployment's out-of-sync state. The excluded resource follows its existing configuration.

| Resource | Scope and policies | Review decision |
| --- | --- | --- |
| Pilot resource | Two policies from one administrator, priorities 10 and 20 | Confirm priority 10 supplies the effective value |
| Excluded resource | No matching scope in this pilot | Preserve its own protection ownership |
| Pilot after rollout | Effective policy differs from priority 20 alone | Explain the priority interaction before treating this as drift |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Resources do not appear in status | Check Region, scope filtering, authorized administrator and resource discovery configuration. [How it works](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html) |
| Lower-priority deployment shows out of sync | Compare effective merged configuration and administrator or policy precedence. [How it works](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html) |
| Intended remediation did not occur | Check publish state, policy remediation and permission settings, and the destination resource's actual status. [CreatePolicy](https://docs.aws.amazon.com/network-security-manager/latest/APIReference/API_CreatePolicy.html) |

## Videos and training

- [AWS Network Security Manager: Centralizing Multi VPC Inspection Policies](https://www.youtube.com/watch?v=iembIbfFqr8) · Cloud Explainers. Use an independent introduction to centralized policy design. Verify exact scope and precedence with the current AWS guide.
- [Getting Started with AWS Firewall Manager](https://www.youtube.com/watch?v=FGhKpPDBvXc) · Amazon Web Services. Study the related AWS Firewall Manager policy model as background for centralized governance.
- [AWS re:Invent 2020: Which inspection architecture is right for you?](https://www.youtube.com/watch?v=6TY7Ev9PhuE) · AWS Events. Compare inspection locations and failure domains before choosing which resources to protect.

Dedicated videos for Network Security Manager are limited. The related Firewall Manager and inspection talks provide background. Use the [Network Security Manager resource model](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html) for actual deployment, precedence and remediation rules.

## DevOps and infrastructure as code

- Version rule and scope definitions and capture referenced configuration versions. Use [CLI](https://docs.aws.amazon.com/cli/latest/reference/network-security-manager/) readback to compare effective scope and state.
- Require a pilot, a dry decision table and a rollback or cleanup plan before expanding to additional accounts.

## Security and enterprise architecture

- Delegate administration by accountable boundary and review service-linked permissions and access to protected resources. [Service-linked roles](https://docs.aws.amazon.com/network-security-manager/latest/devguide/using-service-linked-roles.html)
- Compare management fees and underlying firewall or protection costs. Review resource discovery and cleanup paths when narrowing or removing policy scope. [Pricing](https://aws.amazon.com/network-security-manager/pricing/)

## Study plan

1. Draw the [rule-to-deployment hierarchy](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html).
2. Work through the [pilot conflict](#review-conflicting-policy-settings-on-a-pilot-resource) and identify what evidence distinguishes precedence from unexpected drift.
3. Specify who publishes the policy, who approves remediation and who verifies resource coverage.

## Start-here bookmarks

- [Resource model and precedence](https://docs.aws.amazon.com/network-security-manager/latest/devguide/concepts.html) for deployment reasoning.
- [Service-linked roles](https://docs.aws.amazon.com/network-security-manager/latest/devguide/using-service-linked-roles.html) for cross-account implications.
- [Pricing](https://aws.amazon.com/network-security-manager/pricing/) for policy costs.
