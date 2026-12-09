# AWS CloudTrail

[Management & Governance](README.md) · [Amazon CloudWatch](amazon-cloudwatch.md) · [AWS Organizations](aws-organizations.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [Amazon S3](../storage/amazon-s3.md)

AWS CloudTrail records supported AWS API calls and account activity for auditing and investigation. Choose the event type and retention needed for an investigation, then use a sample event to identify the caller, operation, and outcome. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/cloudtrail/faqs/) | Check common questions, availability, and product scope. |
| [API reference](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/cloudtrail/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ct.html) | Check supported Regions, endpoints, and applicable limits for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Management and data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-events.html) | Control-plane API activity, such as a configuration update, is typically a management event. Object-level reads or writes are data events for supported resources and require appropriate logging configuration. |
| [Event history and trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html) | Use regional event history for recent management events. Use a trail with an S3 destination when the team needs longer retention or selected data events. |
| [Organization trails](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/creating-trail-organization.html) | Choose centralized delivery for multiple accounts and verify organization membership, destination permissions, event selectors, and Region coverage. Restrict changes to audit operators. |
| [CloudTrail Lake onboarding](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html) | AWS closed CloudTrail Lake to new customers on May 31, 2026. Existing customers can continue to use it. Review the documented alternatives for a new deployment. |

### Attribute the fictional checkout change

**Design exercise** using fictional inputs.

CloudWatch marks an increase in fictional checkout failures around 14:05 UTC. The app runs on Lambda and the operations team wants to know who changed its configuration.

Search the workload Region for Lambda management events around that time. A synthetic event has eventSource lambda.amazonaws.com, eventName UpdateFunctionConfiguration20150331v2, userIdentity.type AssumedRole, and session issuer CheckoutDeploymentRole. Verify the target function and error fields and correlate the role session with the release record.

A recent regional lookup is quick. A centralized trail keeps auditable evidence longer and across accounts, with storage and optional logging costs. Capture data events only where a requirement justifies them, such as writes to a selected audit bucket prefix.

The sample links the change to an assumed deployment role. The release record and application telemetry are needed to explain the failure and identify the pipeline run. A CloudTrail event confirms the recorded API action and outcome.

The following fictional event is abridged. The prefix and suffix of an AWS API name can differ from its CloudTrail event name. [Lambda event name mappings](https://docs.aws.amazon.com/lambda/latest/dg/logging-using-cloudtrail.html)

```json
{
  "eventTime": "2026-12-08T14:04:51Z",
  "eventSource": "lambda.amazonaws.com",
  "eventName": "UpdateFunctionConfiguration20150331v2",
  "eventCategory": "Management",
  "awsRegion": "us-east-1",
  "userIdentity": {
    "type": "AssumedRole",
    "sessionContext": {
      "sessionIssuer": { "userName": "CheckoutDeploymentRole" }
    }
  },
  "requestParameters": { "functionName": "fictional-checkout" }
}
```

The change occurred shortly before the first breaching CloudWatch window. The full event and release record should identify the session and confirm the configuration change. The application logs and dependency telemetry inform the cause.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Expected object read is absent | Distinguish an S3 GetObject data event from a bucket configuration management event. Check selectors, resource type and ARN, time range, and delivery destination. | [AWS guidance](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html) |
| Trail stopped delivering | Check trail status and delivery errors, bucket policy, and any KMS permissions. Use log file integrity validation to check a delivered file and its digest chain. | [AWS guidance](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html) |
| The event names a role rather than a person | Read the session issuer and available session context. Correlate the role session and timestamp with approved identity provider or CI/CD evidence. | [AWS guidance](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-user-identity.html) |
| A digest is present but integrity validation reports a missing log file | Compare the digest chain, referenced object and archive retention. Determine whether the object was never delivered, moved, expired or changed. | [CloudTrail log file validation](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS CloudTrail Basics \| Step-by-Step Tutorial for Beginners](https://www.youtube.com/watch?v=CXbdsp9ThvM) | Tiny Technical Tutorials | 2025-03 | Getting started and event history. |
| [AWS CloudTrail – API Auditing, Events, and Monitoring](https://www.youtube.com/watch?v=IIgMX2ILK6g) | Digital Cloud Training | Unknown | API event categories and auditing. |
| [Monitor IAM Activity with CloudTrail](https://aws.amazon.com/video/watch/63a81e6e6fb/) | Amazon Web Services | 2025-08 | IAM activity and attribution. |
| [Log file integrity - AWS SCS-C03](https://www.youtube.com/watch?v=WmbXOrWmGp0) | Cybr | 2026-02 | Integrity validation and digest concepts. |
| [CloudTrail log file Integrity Validation](https://www.youtube.com/watch?v=rk0RHxQCD8Q) | LearnCantrill | 2022-08 | Walkthrough of log-file integrity validation. |
| [How can I change my CloudTrail trail to an AWS Organization trail?](https://www.youtube.com/watch?v=G-Y3pttRwSI) | Amazon Web Services | 2021-01 | Review the permissions and delivery changes involved in converting a trail to an organization trail. Compare resulting coverage with a fictional two-account design. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect IsMultiRegionTrail, IsOrganizationTrail, S3BucketName, IncludeGlobalServiceEvents, EnableLogFileValidation, and the event selectors as one coverage decision. | [CloudFormation CloudTrail trail](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-trail.html) |
| Terraform AWS provider | Review management and data event selectors, organization ownership, log validation and archive encryption. Verify the trail scope against the investigation requirements. | [Terraform cloudtrail](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudtrail) |
| AWS CLI and SDK | Compare event selectors with the intended audit questions. Check `get-trail-status` for delivery, then examine an actual delivered event separately. | [CLI get-event-selectors](https://docs.aws.amazon.com/cli/latest/reference/cloudtrail/get-event-selectors.html) · [Boto3 cloudtrail](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cloudtrail.html) |
| CI/CD or operational review | Evaluate synthetic management and S3 object events against the proposed selectors. Check log delivery and retention separately before treating the trail as an evidence source. | [CloudTrail data event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Audit archive and event access | Delegate trail administration to the audit team, restrict writes to the destination, and separate read access from the workload team. Define retention and review the evidence-access process before an incident. [AWS architecture or security guidance](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/best-practices-security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Classify the Lambda configuration change and an S3 GetObject request by event type. |
| 2 | Work through [Attribute the fictional checkout change](#attribute-the-fictional-checkout-change). | Read the synthetic event and identify the role session, target, and additional evidence needed. |
| 3 | Review the troubleshooting evidence and the change decision. | Choose a trail, event selectors, and retention for a fictional two-account team. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) for the supported workflow and the prerequisites.
- [Management and data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-events.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html) when reviewing the fictional symptom.
