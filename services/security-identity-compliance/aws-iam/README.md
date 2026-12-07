# AWS Identity and Access Management (IAM)

**Level** Foundations · **Study time** 35–45 minutes · **Exercise verification** Design exercise

[Service references](references.md) · [Security, Identity & Compliance](../README.md)

## Learning objectives and prerequisites

By the end, you should be able to explain the difference between a role's trust policy and permissions policy, choose an identity approach for a person or workload, and predict whether an IAM policy allows a given action. You need a text editor and basic familiarity with reading JSON. The exercise uses fictional resources and can be completed offline.

## What IAM does and when to use it

IAM governs access to AWS resources. **Authentication** establishes who is making a request. **Authorization** evaluates whether that principal can perform the requested action on the target resource. For a workload that needs access to AWS APIs, use a role and temporary credentials. For employees who need central sign-in and access to AWS accounts, start with workforce federation through IAM Identity Center or an existing identity provider. The account root user is reserved for tasks that require it. [IAM overview](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) · [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

## How it works

| Concept | What to know |
| --- | --- |
| Principal | A person, workload, or session making a request. |
| IAM user and group | A user is an identity in one account. A group assigns permissions to its member users. Workforce federation is the preferred starting point for human access. |
| IAM role | An identity assumed by a trusted principal. The resulting role session uses temporary credentials. |
| Role trust policy | Defines who may assume the role and under which conditions. |
| Permissions policy | Defines which actions and resources are allowed or denied. Conditions can further restrict matching requests. |
| Identity- and resource-based policies | An identity policy attaches to an identity. A resource policy, such as an S3 bucket policy, attaches to the resource. Check both when diagnosing effective access. |

A workload allowed by the trust policy assumes the role and obtains temporary credentials through AWS STS. It uses those credentials to request an action. AWS evaluates the applicable policies and request context. A matching explicit deny takes precedence. When no applicable policy grants access, the outcome is an implicit deny. Session policies, permissions boundaries, and AWS Organizations policies can also affect effective permissions. [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) · [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

## Security and operations

- Scope permissions to the task, actions, and resources. For an application that reads known object keys, start with object reads under its assigned prefix. Bucket listing is a separate permission with a different resource scope.
- For an unexpected denial, identify the assumed role, exact API action, resource ARN, and request context. Check the relevant identity and resource policies, explicit denies, and applicable guardrails. CloudTrail records supported API activity according to the logging configuration.
- IAM changes are eventually consistent. Avoid putting policy changes in a workload's critical request path. AWS operates the IAM service, and the workload owner designs and reviews the permissions granted to people and applications. [IAM availability](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html#intro-availability) · [IAM and CloudTrail](https://docs.aws.amazon.com/IAM/latest/UserGuide/cloudtrail-integration.html) · [How Amazon S3 works with IAM](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html)

## Costs, quotas, and availability

Core IAM and STS have no additional service charge. Calls to other AWS services incur their normal charges, and IAM Access Analyzer has separately priced capabilities such as unused-access analysis. IAM is a global service within its partition. When designing a workload, check the STS endpoints and relevant limits on role count, policy size, and session duration. The exercise below has no AWS usage or cleanup. [IAM cost information](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) · [IAM Access Analyzer pricing](https://aws.amazon.com/iam/access-analyzer/pricing/) · [IAM and STS quotas](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_iam-quotas.html) · [IAM endpoints](https://docs.aws.amazon.com/general/latest/gr/iam-service.html)

## Account-free exercise

**Verification** Design exercise. The answer key follows the public IAM evaluation rules and S3 resource syntax. The results were derived from the documented rules.

A fictional reporting worker needs to read known object keys under `reports/` in a fictional S3 bucket. Assume the worker already has a valid role session in the same account. For this exercise the identity policy below is the only applicable grant, and there is no other policy restriction, bucket restriction, or customer-managed KMS key involved.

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

For each request, check whether the action and resource both match the statement. Predict the outcome before opening the answer key.

| Case | Action | Target |
| --- | --- | --- |
| A | `s3:GetObject` | `reports/weekly.csv` |
| B | `s3:GetObject` | `finance/payroll.csv` |
| C | `s3:PutObject` | `reports/weekly.csv` |
| D | `s3:ListBucket` | The bucket itself |

[Check the expected results and explanations](answers.md#exercise-answer-key).

## Knowledge check

1. Which policy controls whether a workload can assume a role? Which policy grants the assumed session permission to read a report?
2. Why can this worker read a known report key while a request to list the bucket is denied?
3. If an applicable bucket policy explicitly denies reading `reports/weekly.csv`, what happens to case A?
4. A teammate pastes an AWS key into a report worker's config file. What identity design would you propose for a workload running on AWS?

[Review the explanations](answers.md#knowledge-check-answers).
