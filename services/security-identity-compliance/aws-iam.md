# AWS Identity and Access Management (IAM)

[Security, Identity & Compliance](README.md) · [IAM Identity Center](aws-iam-identity-center.md) · [AWS Security Token Service](aws-security-token-service.md)

IAM controls who can access AWS resources and what they can do. Study the basics first, then move into policy evaluation, federation, cross-account access, and enterprise guardrails. Resources reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [IAM product overview](https://aws.amazon.com/iam/) · [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) · [User Guide PDF](https://docs.aws.amazon.com/pdfs/IAM/latest/UserGuide/iam-ug.pdf) | Learn the service model or download the guide for offline reading. |
| [IAM FAQ](https://aws.amazon.com/iam/faqs/) · [Official IAM resources](https://aws.amazon.com/iam/resources/) · [IAM tutorials](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorials.html) | Find common questions, learning material, and worked examples. |
| [How IAM works](https://docs.aws.amazon.com/IAM/latest/UserGuide/intro-structure.html) · [IAM API](https://docs.aws.amazon.com/IAM/latest/APIReference/welcome.html) · [AWS CLI IAM reference](https://docs.aws.amazon.com/cli/latest/reference/iam/) | Connect authentication and authorization concepts to requests and operations. |
| [IAM cost and availability](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html#intro-availability) · [IAM Access Analyzer pricing](https://aws.amazon.com/iam/access-analyzer/pricing/) | Core IAM and AWS STS have no additional service charge. Other services are billed normally, and some Access Analyzer capabilities have separate charges. IAM changes are eventually consistent. |
| [IAM and STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html) · [IAM endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/iam-service.html) | IAM has a global scope within a partition. Check role and policy limits, session duration, and STS endpoints when designing a workload. |

## Topic-wise references

### Foundations

| Topic | What to study |
| --- | --- |
| [IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html) · [IAM groups](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_groups.html) | Users are account identities. Groups let you assign common permissions to users. |
| [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) · [IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html) | A role's trust policy governs who may assume it. A permissions policy governs what actions the resulting session can perform. |
| [Root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html) · [MFA](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) · [IAM credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials.html) · [Access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) | Understand credential types, protect root access, and recognize when federation or a workload role supplies temporary credentials. |

### Intermediate

| Topic | What to study |
| --- | --- |
| [Identity- and resource-based policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_identity-vs-resource.html) · [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) | Trace the principal, action, resource, and request context. An applicable explicit deny overrides an allow. |
| [JSON policy elements](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements.html) · [Global condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) · [Policy examples](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_examples.html) | Read policy statements and restrict grants using request context. |
| [Permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html) · [Service-linked roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/using-service-linked-roles.html) | Understand the maximum permissions set by a boundary and the predefined roles linked to AWS services. |
| [AWS STS API](https://docs.aws.amazon.com/STS/latest/APIReference/welcome.html) · [Temporary credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html) · [Cross-account access with roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html) | Trace how a trusted principal obtains a role session and uses temporary credentials. |

### Advanced and architecture

| Topic | What to study |
| --- | --- |
| [Federation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers.html) · [SAML 2.0](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_saml.html) · [OpenID Connect](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_oidc.html) · [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html) | Compare workforce access and workload federation patterns. |
| [Attribute-based access control](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html) · [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html) · [Resource control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.html) | Use tags and organization guardrails to govern permissions at scale. |
| [Cross-account policy evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic-cross-account.html) · [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) | Check the applicable controls on each side of a cross-account request and understand findings that flag access. |
| [Enterprise IAM architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/iam-resources.html) · [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) | Design identity management for multiple environments with least privilege and temporary credentials. |

### Trace a fictional policy decision

**Verification** Design exercise.

- **Requirements.** A reporting workload can read approved objects but cannot change them. Its identity also needs to stay within the team's permission boundary.
- **Design.** Check the principal, target and action. Review the applicable identity policy, permission boundary and explicit denies in each case. In this model the caller uses a role and has no resource-based grants.
- **Trade-off.** Narrow permissions reduce blast radius. Changes to an application path must include policy tests and an ownership review.
- **Expected result.** The approved read succeeds. A write outside the boundary and an explicit deny both produce a denial.

| Request | Evidence | Result |
| --- | --- | --- |
| Read a permitted report | Identity allow, within the boundary, no explicit deny | Allowed |
| Change a report | Identity allow, outside the boundary | Denied |
| Read a restricted report | Identity allow plus applicable explicit deny | Denied |

[Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

## Development and troubleshooting tools

| Resource | Use it for |
| --- | --- |
| [AWS Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html) · [How Amazon S3 works with IAM](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html) | Look up actions, resource types, and conditions. S3 object reads and bucket listing use different actions and resource types. |
| [Policy Simulator guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html) · [IAM Policy Simulator](https://policysim.aws.amazon.com/) | Read how the simulator evaluates policies and where its results can differ from live authorization. The simulator is an external reference. |
| [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) · [IAM and CloudTrail](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html) · [IAM troubleshooting](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot.html) | Learn how policy validation, access findings, and recorded identity events inform troubleshooting. For a denial, identify the principal, action, ARN, and request context. |
| [AWS Policy Generator](https://awspolicygen.s3.amazonaws.com/policygen.html) · [Policy Sentry](https://github.com/salesforce/policy_sentry) · [Cloudsplaining](https://github.com/salesforce/cloudsplaining) · [Parliament](https://github.com/duo-labs/parliament) | Explore policy templates and community tools for authoring, reviewing, or linting policy documents. |

## Videos and training

Use console demos as viewing material. Older recordings can show a different interface. Confirm service behavior with the official documentation.

### Service overviews

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS IAM Overview in 7 minutes \| Beginner Overview](https://www.youtube.com/watch?v=y8cbKJAo3B4) | Be A Better Dev | 2020-03 | A short introduction to IAM identities and policies. |
| [AWS IAM Deep Dive - Users, Groups, Roles & Policies Explained](https://www.youtube.com/watch?v=KVPI975y0LA) | DheerajTechInsight | 2025-10 | A walkthrough of users, groups, roles, and policies. |
| [AWS re:Inforce 2022 - Security best practices with AWS IAM (IAM201)](https://www.youtube.com/watch?v=SMjvtxXOXdU) | AWS Events | 2022-07 | Federation, permissions, and least privilege in practice. |

### Videos by topic

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Secure Access to AWS Services Using AWS Identity and Access Management (IAM) Roles](https://www.youtube.com/watch?v=wY7FOFaPNuE) | Amazon Web Services | 2018-04 | Trace an EC2 workload role from the instance profile to a permitted AWS call. |
| [IAM Policy Evaluation Series: Conditions \| Amazon Web Services](https://www.youtube.com/watch?v=4PJienr4gZI) | Amazon Web Services | 2024-08 | Follow the context keys and operators that determine whether an IAM statement applies. |
| [AWS re:Inforce 2024 - IAM policy power hour (IAM304)](https://www.youtube.com/watch?v=MKhkLqN0AyY) | AWS Events | 2024-06 | Reason through explicit deny and the combined effect of IAM policies, boundaries and organization controls. |
| [AWS re:Invent 2025 - IAM Access Analyzer Deep Dive: From Configuration to Remediation (SEC340)](https://www.youtube.com/watch?v=IJVe5GxEo44) | AWS Events | 2025-12 | Compare external access and policy validation use cases before reviewing a proposed permission change. |
| [Authenticate GitHub Actions with AWS Using OIDC — No Secrets Needed](https://www.youtube.com/watch?v=Sdzd4N6L5Hg) | Integrations Ninjas | Unknown | Review the trust relationship needed for a GitHub Actions job to request a short-lived AWS role session. Verify the repository and environment conditions against the current OIDC guidance. |

- [AWS Skill Builder](https://skillbuilder.aws/) · [AWS Security training](https://aws.amazon.com/training/learn-about/security/) · [AWS Workshops](https://workshops.aws/) — look up identity courses, workshops, and learning paths. Some resources require sign-in or an AWS environment to complete.
- [AWS Events](https://www.youtube.com/@AWSEventsChannel) · [AWS Developers](https://www.youtube.com/@awsdevelopers) — follow AWS conference sessions and developer walkthroughs.
- [Browse re:Invent IAM sessions](https://www.youtube.com/results?search_query=AWS+reInvent+IAM+deep+dive) · [Browse re:Inforce IAM sessions](https://www.youtube.com/results?search_query=AWS+reInforce+IAM) — look for cross-account access, temporary credentials, IAM Identity Center, least privilege, and enterprise guardrails.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Terraform | Review the trust policy, session limits and state impact. Read the module interfaces separately from the underlying role resource. | [AWS provider IAM role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) · [Terraform AWS IAM modules](https://github.com/terraform-aws-modules/terraform-aws-iam) |
| AWS infrastructure as code | Compare role trust and attached permissions. Use AWS CDK assertions to review synthesized IAM policy changes. | [CloudFormation IAM resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/AWS_IAM.html) · [AWS CDK IAM constructs](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_iam-readme.html) |
| Identity in delivery workflows | Review IAM API operations and OIDC setup for short-lived workflow sessions. Confirm scope before allowing deployment access. | [Boto3 IAM](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iam.html) · [GitHub Actions OIDC](https://github.com/aws-actions/configure-aws-credentials) · [Policy validation workshop resources](https://aws.amazon.com/iam/resources/) |
| Workload identity | Compare how Kubernetes, containers, functions and instances receive workload identity. Locate the trust or attachment that supplies each role. | [EKS IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) · [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) · [ECS task roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) · [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) · [EC2 roles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) |
| AWS CLI and SDK | Review the request inputs and response fields for policy validation. Use synthetic values for any local readback checks. | [CLI validate-policy](https://docs.aws.amazon.com/cli/latest/reference/accessanalyzer/validate-policy.html) · [Boto3 accessanalyzer](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/accessanalyzer.html) |
| CI/CD or operational review | Review a fictional OIDC trust change for issuer, audience, repository and branch or environment subject. Add Access Analyzer policy validation to the design review and inspect the findings before promotion. | [CLI validate-policy](https://docs.aws.amazon.com/cli/latest/reference/accessanalyzer/validate-policy.html) · [GitHub Actions OIDC](https://github.com/aws-actions/configure-aws-credentials) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Identity guardrails | Use [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) and the [Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) to review identity, guardrails, and operational responsibilities. |
| Multi-account governance | Review [AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) and [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) for multi-account governance. See the [AWS Security Blog](https://aws.amazon.com/blogs/security/) for architecture examples. |
| Operational and audit evidence | Map audit evidence to [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html), configuration visibility to [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html), and security findings to [AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html). |

## Study plan

| Day | Study focus | Suggested activity |
| --- | --- | --- |
| 1 | Users, groups, roles, and policies | Map people and workloads to identity choices. |
| 2 | Policy conditions and evaluation | Read an official policy example and trace which statements apply to a fictional request. |
| 3 | STS, federation, and cross-account access | Sketch a role assumption and temporary credential flow. |
| 4 | SCPs, RCPs, ABAC, and permissions boundaries | Identify which control addresses each fictional guardrail requirement. |
| 5 | IAM with Terraform, GitHub Actions, and EKS | Read the role and trust examples and trace what they declare. |
| 6 | Access Analyzer and CloudTrail | Identify what a finding or audit event would tell you during an access review. |
| 7 | Enterprise IAM | Design access for a multi-account environment and explain the trade-offs. |

## Start-here bookmarks

- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) · [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html) · [Global condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) · [Policy Simulator](https://policysim.aws.amazon.com/) · [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) · [Official IAM resources](https://aws.amazon.com/iam/resources/) · [Terraform AWS IAM modules](https://github.com/terraform-aws-modules/terraform-aws-iam)
