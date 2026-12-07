# AWS Identity and Access Management (IAM)

[Security, Identity & Compliance](README.md)

IAM controls who can access AWS resources and what they can do. Study the basics first, then move into policy evaluation, federation, cross-account access, and enterprise guardrails. All repository exercises use fictional resources and can be done offline with a text editor. Resources reviewed December 7, 2026.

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

## Policy development and troubleshooting tools

| Resource | Use it for |
| --- | --- |
| [AWS Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html) · [How Amazon S3 works with IAM](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html) | Look up actions, resource types, and conditions. S3 object reads and bucket listing use different actions and resource types. |
| [Policy Simulator guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html) · [IAM Policy Simulator](https://policysim.aws.amazon.com/) | Read how the simulator evaluates policies and where its results can differ from live authorization. The simulator is an external reference. |
| [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) · [IAM and CloudTrail](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html) · [IAM troubleshooting](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot.html) | Learn how policy validation, access findings, and recorded identity events inform troubleshooting. For a denial, identify the principal, action, ARN, and request context. |
| [AWS Policy Generator](https://awspolicygen.s3.amazonaws.com/policygen.html) · [Policy Sentry](https://github.com/salesforce/policy_sentry) · [Cloudsplaining](https://github.com/salesforce/cloudsplaining) · [Parliament](https://github.com/duo-labs/parliament) | Explore policy templates and community tools for authoring, reviewing, or linting policy documents. |

## Videos and training

Use console demos as viewing material. Older recordings can show a different interface. Confirm service behavior with the official documentation.

### Service overviews

| Video | Creator | Focus |
| --- | --- | --- |
| [AWS IAM Overview in 7 minutes](https://www.youtube.com/watch?v=y8cbKJAo3B4) | Be A Better Dev | A short introduction to IAM identities and policies. |
| [AWS IAM Deep Dive](https://www.youtube.com/watch?v=KVPI975y0LA) | Dheeraj Choudhary | A walkthrough of users, groups, roles, and policies. |
| [Security best practices with AWS IAM](https://www.youtube.com/watch?v=SMjvtxXOXdU) | AWS Events | Federation, permissions, and least privilege in practice. |

### Videos by topic

| Topic | Video | Creator |
| --- | --- | --- |
| Workload roles | [Secure access to AWS services using IAM roles](https://www.youtube.com/watch?v=wY7FOFaPNuE) | Amazon Web Services |
| Policy conditions | [IAM Policy Evaluation Series: Conditions](https://www.youtube.com/watch?v=4PJienr4gZI) | Amazon Web Services |
| Policy evaluation | [IAM policy power hour](https://www.youtube.com/watch?v=MKhkLqN0AyY) | AWS Events |
| Access reviews | [IAM Access Analyzer deep dive](https://www.youtube.com/watch?v=IJVe5GxEo44) | AWS Events |

- [AWS Skill Builder](https://skillbuilder.aws/) · [AWS Security training](https://aws.amazon.com/training/learn-about/security/) · [AWS Workshops](https://workshops.aws/) — look up identity courses, workshops, and learning paths. Some resources require sign-in or an AWS environment to complete.
- [AWS Events](https://www.youtube.com/@AWSEventsChannel) · [AWS Developers](https://www.youtube.com/@awsdevelopers) — follow AWS conference sessions and developer walkthroughs.
- [Browse re:Invent IAM sessions](https://www.youtube.com/results?search_query=AWS+reInvent+IAM+deep+dive) · [Browse re:Inforce IAM sessions](https://www.youtube.com/results?search_query=AWS+reInforce+IAM) — look for cross-account access, temporary credentials, IAM Identity Center, least privilege, and enterprise guardrails.

## DevOps and infrastructure as code

| Topic | References |
| --- | --- |
| Terraform | [AWS provider IAM role](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/iam_role) · [Terraform AWS IAM modules](https://github.com/terraform-aws-modules/terraform-aws-iam) |
| AWS infrastructure as code | [CloudFormation IAM resources](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/AWS_IAM.html) · [AWS CDK IAM constructs](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_iam-readme.html) |
| SDK and CI/CD | [Boto3 IAM](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/iam.html) · [GitHub Actions OIDC](https://github.com/aws-actions/configure-aws-credentials) · [Policy validation workshop resources](https://aws.amazon.com/iam/resources/) |
| Workload identity | [EKS IRSA](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) · [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html) · [ECS task roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) · [Lambda execution roles](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) · [EC2 roles](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) |

## Security and enterprise architecture

- Use [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) and the [Well-Architected Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html) to review identity, guardrails, and operational responsibilities.
- Review [AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html) and [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) for multi-account governance. See the [AWS Security Blog](https://aws.amazon.com/blogs/security/) for architecture examples.
- Map audit evidence to [AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html), configuration visibility to [AWS Config](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html), and security findings to [AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html).

## Account-free practice

**Verification** Design exercise. The exercise uses documented IAM evaluation rules with fictional resources and needs no sign-in, CLI call, or deployment.

A reporting worker with an existing role session in the same fictional account reads known keys under `reports/`. Assume the example policy supplies the only applicable grant and that there are no other policy restrictions or customer-managed KMS keys.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-iam-learning-reports/reports/*"
    }
  ]
}
```

Predict each result and explain which action and resource match. Then consider how an applicable explicit deny would change your analysis. Use the [policy evaluation guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) and [S3 IAM reference](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html) to check your reasoning.

| Action | Target |
| --- | --- |
| `s3:GetObject` | `reports/weekly.csv` |
| `s3:GetObject` | `finance/payroll.csv` |
| `s3:PutObject` | `reports/weekly.csv` |
| `s3:ListBucket` | The bucket itself |

For more practice, draw a trust relationship between two fictional accounts, compare federated workforce access with a workload role, or review a policy for permissions that could be narrowed.

## Seven-day study plan

| Day | Study focus | Account-free practice |
| --- | --- | --- |
| 1 | Users, groups, roles, and policies | Map people and workloads to identity choices. |
| 2 | Policy conditions and evaluation | Work through the reporting-worker example. |
| 3 | STS, federation, and cross-account access | Sketch a role assumption and temporary credential flow. |
| 4 | SCPs, RCPs, ABAC, and permissions boundaries | Identify which control addresses each fictional guardrail requirement. |
| 5 | IAM with Terraform, GitHub Actions, and EKS | Read the role and trust examples and trace what they declare. |
| 6 | Access Analyzer and CloudTrail | Identify what a finding or audit event would tell you during an access review. |
| 7 | Enterprise IAM | Design access for a multi-account environment and explain the trade-offs. |

## Start-here bookmarks

- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) · [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html) · [Global condition keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html) · [Policy Simulator](https://policysim.aws.amazon.com/) · [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/welcome.html) · [Official IAM resources](https://aws.amazon.com/iam/resources/) · [Terraform AWS IAM modules](https://github.com/terraform-aws-modules/terraform-aws-iam)
