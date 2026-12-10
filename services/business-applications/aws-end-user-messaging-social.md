# AWS End User Messaging Social

[Business Applications](README.md) · [Amazon Connect Customer](amazon-connect-customer.md) · [AWS End User Messaging SMS](aws-end-user-messaging-sms.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md)

AWS End User Messaging Social integrates supported communication channels such as WhatsApp Business. Design a support messaging workflow around account onboarding, templates, consent and asynchronous events.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/social-messaging/latest/userguide/what-is-service.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/end-user-messaging/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/end-user-messaging/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/social-messaging/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/end-user-messaging.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/social-messaging/latest/userguide/getting-started-whatsapp.html) | Read the service model and prerequisites. |
| [Event destinations](https://docs.aws.amazon.com/social-messaging/latest/userguide/managing-event-destinations.html) · [managing message templates](https://docs.aws.amazon.com/social-messaging/latest/userguide/managing-templates.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Business account and sender onboarding | Distinguish the WhatsApp Business Account, approved sender and IAM permissions used by the processing application. Review responsibilities in AWS and at the provider before selecting an account or sender. | [Business account and sender onboarding](https://docs.aws.amazon.com/social-messaging/latest/userguide/getting-started-whatsapp.html) |
| Template and conversation context | Check template status, approved purpose and locale. Treat inbound replies and business-initiated notifications as separate workflows and evaluate provider restrictions before creating a request. | [Template and conversation context](https://docs.aws.amazon.com/social-messaging/latest/userguide/managing-templates.html) |
| Outbound result and inbound events | Use event destinations to process inbound messages and delivery status. Correlate the provider status with an application intent and treat repeat events as expected in downstream processing. | [Outbound result and inbound events](https://docs.aws.amazon.com/social-messaging/latest/userguide/managing-event-destinations.html) |
| Consent and human escalation | Decide how the app records recipient preferences and routes inquiries to approved staff. Keep a graceful path for provider failures and unapproved template or language combinations. | [Consent and human escalation](https://docs.aws.amazon.com/social-messaging/latest/userguide/whatsapp-send-message.html) |

### Review a synthetic delivery update template

**Verification** Design exercise.

- **Requirements.** A customer requests order updates on WhatsApp. The sample includes an approved template, one unapproved localization and a second user without the required preference.
- **Design.** Match message purpose and locale to the approved template before staging each eligible intent. Correlate the fictional accepted, delivered and rejected events to the corresponding request.
- **Trade-off.** Approved templates give the workflow clear content boundaries and require separate review for new purposes and languages. Use a staffed escalation path when the approved workflow is unavailable.
- **Expected result.** One allowed template intent is staged. The unapproved and preference-denied cases produce no send intent. A repeat delivery status updates the existing record.

| Inputs | Expected behavior |
| --- | --- |
| Approved template, supported locale and consent | Stage the message intent. |
| Unapproved locale template | Route for template review. |
| Missing preference | Withhold the intent. |

Use the [contact routing and follow-up fixture](amazon-connect-customer.md#simulate-order-support-routing-and-follow-up) as the shared source of abstract intents. This channel's provider responses are synthetic.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A message fails while inbound replies continue | Verify sender, account, template status and locale, then compare the request outcome with the expected event. The inbound route can stay healthy during an approved-content problem. | [Troubleshooting reference](https://docs.aws.amazon.com/social-messaging/latest/userguide/whatsapp-send-message.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Bring your conversations to WhatsApp with AWS End User Messaging Social](https://www.youtube.com/watch?v=iJJ8lbYJeE8) | shivam patel | 2024-10 | Identify the AWS and WhatsApp roles in the messaging flow and compare setup with the current official requirements. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [CTO Coffee Hour - AWS End User Messaging Social](https://www.youtube.com/watch?v=kR5tdFfqqWQ) | Schematical | 2026-06 | Review the provider integration and compare the demo with the current event and template docs. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - Scale Customer Engagement with WhatsApp Business on AWS (SEC101)](https://www.youtube.com/watch?v=oqbrV-4lISs) | AWS Events | 2025-12 | Follow a deployment and customer engagement case. Identify the business account, approved templates and delivery evidence. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Social Messaging API and event destinations | Version the template identifier and locale contract, status mapping and deduplication behavior with the application. Protect provider and cross-account credentials outside the repo. | [Social Messaging API and event destinations](https://docs.aws.amazon.com/social-messaging/latest/APIReference/Welcome.html) |
| AWS CLI and SDK | Inspect the request and response for `list-linked-whatsapp-business-accounts`. Compare service state and identifiers with those expected in the worked example. | [CLI list-linked-whatsapp-business-accounts](https://docs.aws.amazon.com/cli/latest/reference/socialmessaging/list-linked-whatsapp-business-accounts.html) · [Boto3 socialmessaging](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/socialmessaging.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. One allowed template intent is staged. The unapproved and preference-denied cases produce no send intent. A repeat delivery status updates the existing record. | [Social Messaging API and event destinations](https://docs.aws.amazon.com/social-messaging/latest/APIReference/Welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| WhatsApp business account management | Keep account onboarding and sending roles scoped independently. Record approvers for content and data retention, and keep raw customer messages out of broad operational dashboards. [WhatsApp business account management](https://docs.aws.amazon.com/social-messaging/latest/userguide/managing-waba_steps.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Business account and sender onboarding](https://docs.aws.amazon.com/social-messaging/latest/userguide/getting-started-whatsapp.html) and watch [Bring your conversations to WhatsApp with AWS End User Messaging Social](https://www.youtube.com/watch?v=iJJ8lbYJeE8). Draw the business account, approved sender, template and event destination. |
| 2 | Work through [Review a synthetic delivery update template](#review-a-synthetic-delivery-update-template). Review the approved locale, preference and template outcomes for the three fixture inputs. |
| 3 | Choose evidence to distinguish an invalid template request from a delivery problem after provider acceptance. |

## Start-here bookmarks

- [Service guide](https://docs.aws.amazon.com/social-messaging/latest/userguide/what-is-service.html) for service boundaries.
- [Business account and sender onboarding](https://docs.aws.amazon.com/social-messaging/latest/userguide/getting-started-whatsapp.html) for the first design decisions.
- [Review a synthetic delivery update template](#review-a-synthetic-delivery-update-template) for a worked example and expected evidence.
