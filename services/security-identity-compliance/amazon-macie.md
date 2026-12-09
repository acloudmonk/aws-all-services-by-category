# Amazon Macie

[Security, Identity & Compliance](README.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Security Hub](aws-security-hub.md)

Amazon Macie discovers and classifies sensitive data in supported S3 data and reports selected bucket security observations. Learn to choose discovery methods and triage findings without handling actual sensitive records.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) | Distinguish S3 inventory, bucket policy findings and sensitive data discovery. |
| [FAQ](https://aws.amazon.com/macie/faq/) | Check the supported data types, data discovery and S3 integration. |
| [Pricing](https://aws.amazon.com/macie/pricing/) | Estimate inventory, automated discovery and job charges. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/macie2/) | Look up classification jobs, member accounts and findings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/macie.html) | Check quotas relevant to jobs, findings and Regions. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Bucket inventory and object discovery | Separate bucket policy observations from sensitive data detections in objects. Compare sampling-based automated discovery with scoped jobs and verify supported formats, encryption access and exclusions. | [Data protection and evidence handling](https://docs.aws.amazon.com/macie/latest/user/data-protection.html) · [Macie S3 inventory](https://docs.aws.amazon.com/macie/latest/user/monitoring-s3.html) |
| Detection scope | Choose managed and custom identifiers for approved data categories and validate against synthetic examples. Limit false-positive reduction rules to the intended data patterns and contexts. | [Macie discovery terminology](https://docs.aws.amazon.com/macie/latest/user/macie-terms.html) |
| Handling a finding | Start with metadata, location, owner and confidence. Authorize any retrieval of evidence separately. Confirm exposure and approved handling with the data owner. | [Review Macie findings](https://docs.aws.amazon.com/macie/latest/user/findings.html) |

### Classify three fictional storage findings

**Verification** Design exercise.

- **Requirements.** A broad bucket policy, a synthetic identifier match and an inaccessible sample appear in a review queue.
- **Design.** Assign policy and classification findings to their owners. Keep inaccessible content classified as unknown pending authorization.
- **Trade-off.** Sampling controls discovery cost, while incomplete visibility can hide coverage gaps.
- **Expected result.** The bucket policy is reviewed separately, the match is confirmed with a synthetic fixture and the inaccessible item remains unknown.

| Observation | First check or decision |
| --- | --- |
| Policy concern | Review access statements with bucket owner |
| Sensitive data match | Validate intended detector using synthetic evidence |
| Object skipped | Record coverage gap |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A job skips expected objects | Review object format, encryption access, exclusion rules and completed job metrics. | [CLI describe-classification-job](https://docs.aws.amazon.com/cli/latest/reference/macie2/describe-classification-job.html) |
| A probable false positive is reported | Compare identifier scope and contextual evidence using fictional data. | [CLI list-findings](https://docs.aws.amazon.com/cli/latest/reference/macie2/list-findings.html) |
| An account's buckets are absent | Check Region, organization configuration and member status. | [CLI list-members](https://docs.aws.amazon.com/cli/latest/reference/macie2/list-members.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is Amazon Macie? \| Amazon Web Services](https://www.youtube.com/watch?v=RR4MtDl09Vk) | Amazon Web Services | 2022-11 | Distinguish bucket posture and sensitive data discovery. |
| [Amazon Macie Automated Data Discovery Overview \| Amazon Web Services](https://www.youtube.com/watch?v=PVnFYotwqyo) | Amazon Web Services | 2023-01 | Trace automated discovery and determine which results need follow-up. |
| [Deploying Amazon Macie - SCS-C03](https://www.youtube.com/watch?v=kn7aCqA_Nvc) | Cybr | 2026-03 | Follow an independent deployment overview. Read current setup guidance alongside it. |
| [Retrieving and revealing sensitive data samples with Amazon Macie \| Amazon Web Services](https://www.youtube.com/watch?v=Js08sHGpxtI) | Amazon Web Services | Unknown | Review who can reveal sensitive data samples and how sample access differs from viewing finding metadata. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review Macie status and finding publication frequency for the Region. Version discovery scope and fictional detector fixtures. Track evaluated, skipped and inaccessible data independently. | [CloudFormation session](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-macie-session.html) |
| Terraform | Review bucket scope, sampling percentage and scheduling before approving scan changes. | [AWS provider macie2_classification_job](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/macie2_classification_job) |
| AWS CLI and SDK | Review the request inputs and response fields for describe classification job. Use synthetic values for any local readback checks. | [CLI describe-classification-job](https://docs.aws.amazon.com/cli/latest/reference/macie2/describe-classification-job.html) · [Boto3 macie2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/macie2.html) |
| CI/CD or operational review | Use synthetic buckets to test that the intended include and exclude selectors resolve to the expected inventory. Track skipped buckets separately from scanned buckets without findings. Record job IDs and sanitized disposition. Review notification routes and retention of discovery results. | [Managing sensitive data discovery jobs](https://docs.aws.amazon.com/macie/latest/user/discovery-jobs-manage.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Limit who may view classification findings and any samples. Keep the original objects and sensitive data out of learning artifacts or ticket bodies. |
| Design and operational trade-offs | Model discovery volume and job frequency against cost and required visibility. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Compare a bucket policy finding and an object classification result. | Identify which result describes bucket access and which describes data discovered in an object. |
| 2 | Work through [classify three fictional storage findings](#classify-three-fictional-storage-findings). | Explain which reviewer owns each case and why unknown remains visible. |
| 3 | Choose job criteria for a fictional high-risk prefix. | State the include and exclude scope, sampling decision and expected review owner. |

## Start-here bookmarks

- [Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/macie.html) for service-specific constraints.
- [Classify three fictional storage findings](#classify-three-fictional-storage-findings) for a worked example.
