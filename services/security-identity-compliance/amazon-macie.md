# Amazon Macie

[Security, Identity & Compliance](README.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Security Hub](aws-security-hub.md)

Amazon Macie discovers and classifies sensitive data in supported S3 data and reports selected bucket security observations. Learn to choose discovery methods and triage findings without handling actual sensitive records.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html)
- [FAQ](https://aws.amazon.com/macie/faq/)
- [Pricing](https://aws.amazon.com/macie/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/macie2/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/macie.html)

## Topic-wise references

- **Bucket inventory and object discovery.** Separate bucket policy observations from sensitive data detections in objects. Compare sampling-based automated discovery with scoped jobs and verify supported formats, encryption access and exclusions. [Data protection and evidence handling](https://docs.aws.amazon.com/macie/latest/user/data-protection.html)
- **Detection scope.** Choose managed and custom identifiers for approved data categories and validate against synthetic examples. Limit false-positive reduction rules to the intended data patterns and contexts.
- **Handling a finding.** Start with metadata, location, owner and confidence. Authorize any retrieval of evidence separately. Confirm exposure and approved handling with the data owner.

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

| Symptom | Evidence to inspect |
| --- | --- |
| A job skips expected objects | Review object format, encryption access, exclusion rules and completed job metrics. |
| A probable false positive is reported | Compare identifier scope and contextual evidence using fictional data. |
| An account's buckets are absent | Check Region, organization configuration and member status. |

## Videos and training

- [What is Amazon Macie?](https://www.youtube.com/watch?v=RR4MtDl09Vk) · Amazon Web Services. Distinguish bucket posture and sensitive data discovery.
- [Amazon Macie Automated Data Discovery Overview](https://www.youtube.com/watch?v=PVnFYotwqyo) · Amazon Web Services. Trace automated discovery and determine which results need follow-up.
- [Deploying Amazon Macie - SCS-C03](https://www.youtube.com/watch?v=kn7aCqA_Nvc) · Cybr. Follow an independent deployment overview. Read current setup guidance alongside it.

## DevOps and infrastructure as code

- Version discovery scope and fictional detector fixtures. Track evaluated, skipped and inaccessible data independently.
- Record job IDs and sanitized disposition. Review notification routes and retention of discovery results.

## Security and enterprise architecture

- Limit who may view classification findings and any samples. Keep the original objects and sensitive data out of learning artifacts or ticket bodies.
- Model discovery volume and job frequency against cost and required visibility.

## Study plan

1. Compare a bucket policy finding and an object classification result.
2. Work through [classify three fictional storage findings](#classify-three-fictional-storage-findings). Explain which reviewer owns each case and why unknown remains visible.
3. Choose job criteria for a fictional high-risk prefix.

## Start-here bookmarks

- [Macie User Guide](https://docs.aws.amazon.com/macie/latest/user/what-is-macie.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/macie.html) for service-specific constraints.
- [Classify three fictional storage findings](#classify-three-fictional-storage-findings) for a worked example.
