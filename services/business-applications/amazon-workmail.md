# Amazon WorkMail

[Business Applications](README.md) · [Amazon Simple Email Service (SES)](amazon-simple-email-service.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon WorkMail provides managed employee email and calendars. Learn to inventory an existing organization, test mailbox migration, and plan acceptance and rollback before end of support on March 31, 2027.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/workmail/latest/adminguide/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/workmail/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/workmail/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/workmail/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/workmail.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/workmail/latest/adminguide/workmail-end-of-support.html) | Read the service model and prerequisites. |
| [WorkMail end of support](https://docs.aws.amazon.com/workmail/latest/adminguide/workmail-end-of-support.html) | AWS closed onboarding for new customers and will end support March 31, 2027 |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Organization and mailbox inventory | Inventory domains, active and inactive mailboxes, resources and groups, shared access and retention obligations. Separate mailbox data from directory and client settings that also need to be migrated. | [Organization and mailbox inventory](https://docs.aws.amazon.com/workmail/latest/adminguide/) |
| Domain records and mail flow | Identify which DNS records establish the current service and route inbound messages. A cutover tests both the new mailbox access path and inbound and outbound routing. | [Domain records and mail flow](https://docs.aws.amazon.com/workmail/latest/adminguide/add_domain.html) |
| Export, retention and permissions | Assess an approved export or migration tool and how it handles items, folders and metadata. Keep export storage protected and verify where delegated access, contacts or calendar resources require additional work. | [Export, retention and permissions](https://docs.aws.amazon.com/workmail/latest/APIReference/API_StartMailboxExportJob.html) |
| End-of-support transition | Review AWS's migration guidance. Design a pilot and define completion before retiring access to the source. Keep an inventory of failures and exceptions with a schedule and owner. | [End-of-support transition](https://docs.aws.amazon.com/workmail/latest/adminguide/workmail-end-of-support.html) |

### Plan a fictional mailbox cutover

**Verification** Design exercise.

- **Requirements.** A store has six staff mailboxes and one shared calendar resource. Two users can test a migrated mailbox before the mail-routing change.
- **Design.** Record expected folders, calendar and contacts, delegates and outbound identity. Verify import results, test incoming and outgoing mail as a design trace using fictional records, and agree a recovery window.
- **Trade-off.** A staged cutover requires the source and target to be compared for longer. Tracking shared resources and identity separately reduces the chance of a partial migration appearing complete.
- **Expected result.** Both pilot mailboxes and the calendar resource meet their acceptance checks. The owner can explain when to proceed and what evidence would pause cutover.

| Cutover check | Evidence |
| --- | --- |
| Mailbox folders and contacts | Expected content imports and is visible to the pilot user. |
| Shared calendar | Approved delegates can open the calendar and manage events. |
| Mail routing | Test records show inbound and outbound flow through the intended service. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| One mailbox has mail but its delegates are missing | Compare source and target permission inventories. Verify delegated access and shared resources as part of the pilot evidence in addition to item counts. | [Troubleshooting reference](https://docs.aws.amazon.com/workmail/latest/adminguide/mail_perms_overview.html) |
| Mail reaches the source after the planned cutover | Verify authoritative routing records, propagation, cached records and the actual headers in a controlled test message. Keep inventory and final-sync evidence aligned with the recovery window. | [Troubleshooting reference](https://docs.aws.amazon.com/workmail/latest/adminguide/workmail-end-of-support.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS WorkMail - $4 business class email Step by Step](https://www.youtube.com/watch?v=lm4yq14DWQw) | TechHelpForNonProfits | 2025-10 | Review how the legacy organization and mailbox setup worked. Use the end-of-support notice for migration and current terms. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I set up WorkMail domain verification?](https://www.youtube.com/watch?v=SFIZ1FeHm7o) | Amazon Web Services | 2023-07 | Identify DNS validation evidence that helps inventory an existing domain and plan cutover. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon WorkMail Backup Tool to Backup Amazon WorkMail Account Emails \| SysTools](https://www.youtube.com/watch?v=m4E3uezR8EE) | SysTools | Unknown | Review a vendor export example as one workflow. Validate contacts, calendar and delegation separately in any selected migration tool. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| WorkMail mailbox inventory and export API | Record export status and expected contents by mailbox and protect the export role and destination. Use the approved import mechanism for the target platform. | [WorkMail mailbox inventory and export API](https://docs.aws.amazon.com/workmail/latest/APIReference/Welcome.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-organization`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-organization](https://docs.aws.amazon.com/cli/latest/reference/workmail/describe-organization.html) · [Boto3 workmail](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/workmail.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Both pilot mailboxes and the calendar resource meet their acceptance checks. The owner can explain when to proceed and what evidence would pause cutover. | [WorkMail mailbox inventory and export API](https://docs.aws.amazon.com/workmail/latest/APIReference/Welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Amazon WorkMail security and transition | Name owners for retention, directory, DNS, email routing and delegated access. Include an auditable acceptance checklist and approved recovery path. [Amazon WorkMail security and transition](https://docs.aws.amazon.com/workmail/latest/adminguide/security.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Organization and mailbox inventory](https://docs.aws.amazon.com/workmail/latest/adminguide/) and watch [AWS WorkMail - $4 business class email Step by Step](https://www.youtube.com/watch?v=lm4yq14DWQw). Inventory the fictional mailboxes, calendar and domain records. |
| 2 | Work through [Plan a fictional mailbox cutover](#plan-a-fictional-mailbox-cutover). Select which items the pilot must prove, including delegate access and calendar recovery. |
| 3 | Outline the checks to pause or recover a cutover using the end-of-support notice and approved target documentation. |

## Start-here bookmarks

- [Service guide](https://docs.aws.amazon.com/workmail/latest/adminguide/) for service boundaries.
- [Organization and mailbox inventory](https://docs.aws.amazon.com/workmail/latest/adminguide/) for the first design decisions.
- [Plan a fictional mailbox cutover](#plan-a-fictional-mailbox-cutover) for a worked example and expected evidence.
