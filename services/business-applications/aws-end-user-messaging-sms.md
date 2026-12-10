# AWS End User Messaging SMS

[Business Applications](README.md) · [Amazon Connect Customer](amazon-connect-customer.md) · [AWS End User Messaging Social](aws-end-user-messaging-social.md) · [Amazon Simple Email Service (SES)](amazon-simple-email-service.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

AWS End User Messaging SMS handles text and related communications capabilities. Trace channel consent, origination, constraints and delivery evidence for a transactional support notification.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/sms-voice/latest/userguide/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/end-user-messaging/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/end-user-messaging/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/pinpoint/latest/apireference_smsvoicev2/) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/end-user-messaging.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/sms-voice/latest/userguide/getting-started.html) | Read the service model and prerequisites. |
| [Country and origination resources](https://docs.aws.amazon.com/end-user-messaging/latest/userguide/features-phone-numbers.html) · [SMS best practices](https://docs.aws.amazon.com/sms-voice/latest/userguide/best-practices.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Sandbox and origination eligibility | Check which destination countries, origination identities and registration rules apply and whether the environment is in the sandbox. Keep phone numbers fictional in learning material and separate registration approval from sending authorization. | [Sandbox and origination eligibility](https://docs.aws.amazon.com/sms-voice/latest/userguide/sandbox.html) |
| Consent and opt-out | Check current preference and approved use case before queueing a message, and update consent state and opt-out handling consistently when records change. Keep transactional and promotional policies explicit. | [Consent and opt-out](https://docs.aws.amazon.com/sms-voice/latest/userguide/best-practices.html) |
| Configuration sets and events | Use a configuration set for appropriate delivery events and attach it to the relevant requests. Test which states operations can observe and which require a supplier or carrier investigation. | [Configuration sets and events](https://docs.aws.amazon.com/end-user-messaging/latest/userguide/features-configuration-sets.html) |
| Delivery and throughput | Plan per origination and country for throughput and cost. Review message encoding, segments and provider or carrier response. Apply expiry and bounded retries consistent with the use case. | [Delivery and throughput](https://docs.aws.amazon.com/sms-voice/latest/userguide/what-is-concepts.html) |

### Review a fictional support text workflow

**Verification** Design exercise.

- **Requirements.** A resolved case has an eligible SMS preference. A second customer opted out and a retry replays the first closure event. A third expected delivery outcome is still pending in the fixture.
- **Design.** Check the latest preference and approved routing identity before staging the intent. Key the intent by contact, template and channel. Keep the provider outcome separate from intent status.
- **Trade-off.** Rechecking preferences and deduplicating cost additional storage and validation and prevent repeated or stale requests from becoming new sends.
- **Expected result.** The eligible case creates one intent, the opted-out case creates none and the replay changes no count. The pending outcome remains distinct from delivered.

| Contact state | Expected result |
| --- | --- |
| Resolved and eligible | Stage one intent with an event key. |
| Opted out | Withhold the intent. |
| Retried closure event | Preserve the original intent count. |

Use the [contact routing and follow-up fixture](amazon-connect-customer.md#simulate-order-support-routing-and-follow-up) as the shared source of abstract intents. This channel's provider responses are synthetic.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The fixture shows an approved send but no delivery event | Check whether the request included the applicable configuration set and whether the event destination accepts writes. Compare delivery event status and the original intent key before retrying. | [Troubleshooting reference](https://docs.aws.amazon.com/end-user-messaging/latest/userguide/features-configuration-sets.html) |
| The same use case behaves differently across destinations | Compare supported origination and country requirements, registration state and opt-out evidence with the current AWS docs for the intended destination. | [Troubleshooting reference](https://docs.aws.amazon.com/sms-voice/latest/userguide/best-practices.html) |

## Videos and training

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I set up logging for AWS End User Messaging SMS?](https://www.youtube.com/watch?v=UZxeEohc940) | Amazon Web Services | 2026-06 | Follow the configuration set and delivery logging workflow and identify which events distinguish a provider response from application acceptance. |
| [How do I troubleshoot two-way SMS messaging issues in AWS End User Messaging SMS?](https://www.youtube.com/watch?v=3ilwpV6nCWE) | Amazon Web Services | 2026-09 | Compare inbound reply routing with outgoing delivery and inspect evidence at each boundary. |

Use the [SMS getting-started guide](https://docs.aws.amazon.com/sms-voice/latest/userguide/getting-started.html) for the onboarding steps and the [opt-out guide](https://docs.aws.amazon.com/sms-voice/latest/userguide/opt-out-list-self-managed.html) for preference handling. Review the guides alongside the synthetic messages without sending them.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation SMS configuration set | Version event configuration and agreed status mapping. Keep origination eligibility, preference checks and idempotency evidence in the application review. | [CloudFormation SMS configuration set](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-smsvoice-configurationset.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-configuration-sets`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-configuration-sets](https://docs.aws.amazon.com/cli/latest/reference/pinpoint-sms-voice-v2/describe-configuration-sets.html) · [Boto3 pinpoint-sms-voice-v2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/pinpoint-sms-voice-v2.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The eligible case creates one intent, the opted-out case creates none and the replay changes no count. The pending outcome remains distinct from delivered. | [CloudFormation SMS configuration set](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-smsvoice-configurationset.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| SMS operational boundaries | Scope who controls origination, message intent and delivery data. Protect phone records, monitor unexpected volume and preserve auditability of preference decisions. [SMS operational boundaries](https://docs.aws.amazon.com/sms-voice/latest/userguide/best-practices.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Sandbox and origination eligibility](https://docs.aws.amazon.com/sms-voice/latest/userguide/sandbox.html) and watch [How do I set up logging for AWS End User Messaging SMS?](https://www.youtube.com/watch?v=UZxeEohc940). Read the origination and sandbox requirements and draw identity, configuration set and delivery signals. |
| 2 | Work through [Review a fictional support text workflow](#review-a-fictional-support-text-workflow). Identify which synthetic intent is allowed and why an opt-out and duplicate must produce distinct states. |
| 3 | Trace where you would investigate a missing delivery event or an unexpected cost spike. |

## Start-here bookmarks

- [Service guide](https://docs.aws.amazon.com/sms-voice/latest/userguide/) for service boundaries.
- [Sandbox and origination eligibility](https://docs.aws.amazon.com/sms-voice/latest/userguide/sandbox.html) for the first design decisions.
- [Review a fictional support text workflow](#review-a-fictional-support-text-workflow) for a worked example and expected evidence.
