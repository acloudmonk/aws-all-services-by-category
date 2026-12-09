# AWS IAM Identity Center

[Security, Identity & Compliance](README.md) · [AWS IAM](aws-iam.md) · [AWS Sign-In](../aws-management-console/aws-sign-in.md) · [AWS Organizations](../management-governance/aws-organizations.md)

IAM Identity Center centralizes workforce access to AWS accounts and supported applications. Learn how identity sources, groups, permission sets and account assignments combine to create a usable session.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [IAM Identity Center guide](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
- [FAQ and pricing](https://aws.amazon.com/iam/identity-center/faqs/)
- [CLI administration](https://docs.aws.amazon.com/cli/latest/reference/sso-admin/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sso.html)
- [Service limits](https://docs.aws.amazon.com/singlesignon/latest/userguide/limits.html)

## Topic-wise references

- **Choose the identity source.** Compare the built-in identity store, an external identity provider and supported Active Directory selection. An external identity provider owns its authentication and provisioning workflow. Check group reconciliation and lifecycle ownership during onboarding. [Identity sources](https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source.html)
- **Permission sets and assignments.** A permission set defines a reusable access configuration. Assign principals to a specific AWS account and permission set, and verify provisioning to the target account. Track group membership, assignment and resulting AWS role as distinct evidence. [Permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)
- **Session and recovery.** Separate portal sign-in from CLI profile, account role selection and session duration. Plan identity provider outage, account recovery and offboarding procedures. [CLI SSO configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)

### Review an account assignment matrix

**Verification** Design exercise.

- **Requirements.** The analyst group may read billing operations in a shared account. A development group can deploy to development. Neither group requires production administration.
- **Design.** Map group, account and permission set explicitly. Check case evidence from the identity store through the assignment and role.
- **Trade-off.** Group assignments simplify reviews, while provisioning and group changes may need separate convergence checks.
- **Expected result.** Analysts see the shared role, developers see their development role and neither sees production administration.

| Observation | First check or decision |
| --- | --- |
| Analyst in shared account | ReadOnlyBilling permission set assigned; read the published portal role |
| Developer in development account | DevelopmentDeploy only in named target account |
| Either group in production | No production assignment; investigate identity or assignment drift if a role is visible |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Workforce identity signs in but has no account tile | Check group membership, target account assignment and permission-set provisioning. |
| One CLI profile selects the wrong permissions | Confirm the SSO session configuration, account and role before changing policies. |
| Permission-set changes are absent in one account | Check the modified permission set, provisioning status and account-specific policy dependencies. |

## Videos and training

- [AWS IAM Identity Center Explained | SSO, Permission Sets & Multi-Account Access](https://www.youtube.com/watch?v=_22Exwuw_yQ) · Amitabh Soni. Follow an independent explanation of permission sets and accounts.
- [How do I use IAM Identity Center permission sets?](https://www.youtube.com/watch?v=WHBw9QxYQkY) · Amazon Web Services. Trace official permission-set provisioning and assignments.
- [AWS IAM Identity Center 導入 デモンストレーション編【AWS Black Belt】](https://www.youtube.com/watch?v=WuSLTxlAqIw) · Amazon Web Services Japan 公式. Use this Japanese-language implementation demo to verify the access portal workflow.
- [How do I sign in to the AWS Management Console?](https://www.youtube.com/watch?v=vv8tWpoB1-M) · Amazon Web Services. Use the sign-in walkthrough to separate portal authentication from account session selection.

## DevOps and infrastructure as code

- Review group-to-account assignments and administrative changes in version control. Inspect principal, target and permission set with the [CloudFormation Assignment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sso-assignment.html).
- Test a removal and a permission-set revision with synthetic inputs. Record expected provisioning and session evidence.

## Security and enterprise architecture

- Restrict identity source and administrative access. Use workforce MFA and named emergency-access owners and exercise the recovery procedure.
- Audit group membership, workload versus workforce roles and access duration. Avoid long-lived credentials in the training or delivery workflow.

## Study plan

1. Write the identity source to account-role flow.
2. Work through [review an account assignment matrix](#review-an-account-assignment-matrix). Explain why authenticating to the portal can succeed before an account assignment exists.
3. Compare an externally provisioned group and a locally managed group through offboarding.

## Start-here bookmarks

- [IAM Identity Center guide](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html) for the operating model.
- [Service limits](https://docs.aws.amazon.com/singlesignon/latest/userguide/limits.html) for service-specific constraints.
- [Review an account assignment matrix](#review-an-account-assignment-matrix) for a worked example.
