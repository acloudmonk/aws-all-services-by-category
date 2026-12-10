# Amazon Simple Email Service (SES)

[Business Applications](README.md) · [Amazon Connect Customer](amazon-connect-customer.md) · [AWS End User Messaging SMS](aws-end-user-messaging-sms.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon SES sends and receives application email. Design a verified transactional sender and trace request acceptance, delivery, bounces and suppression separately.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service guide](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/ses/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/ses/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/ses/latest/APIReference-V2/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/ses/latest/dg/quotas.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/ses/latest/dg/getting-started-sending.html) | Read the service model and prerequisites. |
| [Regional endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ses.html) · [SES mailbox simulator](https://docs.aws.amazon.com/ses/latest/dg/send-an-email-from-console.html) | And . This lesson uses only local synthetic delivery evidence |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Verified identity and production access | Choose a domain or address identity in the target Region and review sandbox restrictions. Separate production access and quotas from domain ownership and permissions. | [Verified identity and production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) |
| Authentication and sender alignment | Review DKIM, SPF and DMARC and identify which domains are used for visible From and envelope sender. Verify alignment for the expected message path before enabling a real sender. | [Authentication and sender alignment](https://docs.aws.amazon.com/ses/latest/dg/email-authentication-methods.html) |
| Configuration sets and event handling | Attach a configuration set to the applicable send. Record acceptance and process delivery and negative feedback separately, with a durable application identifier linking events to the request. | [Configuration sets and event handling](https://docs.aws.amazon.com/ses/latest/dg/using-configuration-sets.html) |
| Bounces, complaints and suppression | Define retry rules for transient failures and suppress recipients when the signals require it. Reconcile asynchronous feedback and maintain a clear owner for suppression decisions. | [Bounces, complaints and suppression](https://docs.aws.amazon.com/ses/latest/dg/sending-email-suppression-list.html) |
| Inbound processing | Use receipt rules for supported Regions when an application needs inbound email handling. Treat inbound storage and processing permissions separately from the outbound transactional sender. | [Inbound processing](https://docs.aws.amazon.com/ses/latest/dg/receiving-email.html) |

### Review a synthetic receipt delivery trace

**Verification** Design exercise.

- **Requirements.** A closed support case emits a receipt intent. A fictional sender is verified, and the fixture includes one successful delivery and one permanent bounce from a different test identity.
- **Design.** Assign a stable intent key and record the send request result. Feed the synthetic delivery and bounce events into the event handler and suppress later send attempts for the bounced test identity according to policy.
- **Trade-off.** Event tracking adds operational work and lets the application distinguish rejection, acceptance and delivery. Suppression requires a defined process for investigating corrections.
- **Expected result.** The successful fixture is marked delivered. The permanent bounce updates the suppression decision, and a repeat notification for the first closed case creates no second intent.

| Input | Expected result |
| --- | --- |
| Accepted send and later delivery event | Store both timestamps for the same intent. |
| Permanent bounce | Update suppression eligibility under the approved policy. |
| Replayed case closure | Retain one intent and correlate the repeat. |

Use the [contact routing and follow-up fixture](amazon-connect-customer.md#simulate-order-support-routing-and-follow-up) as the shared source of abstract intents. This channel's provider responses are synthetic.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A send is accepted but the email never appears | Look for delivery, delay or bounce evidence, verify the applicable configuration set and recipient-side response, then check the sender's setup. The acceptance response identifies the request. | [Troubleshooting reference](https://docs.aws.amazon.com/ses/latest/dg/monitor-sending-activity.html) |
| Bounces increase after a sender change | Compare the domain, identity Region, authentication alignment and message evidence before changing retry settings or filtering metrics. | [Troubleshooting reference](https://docs.aws.amazon.com/ses/latest/dg/email-authentication-methods.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started on Amazon SES \| Amazon Web Services](https://www.youtube.com/watch?v=4pHhz6YL45I) | Amazon Web Services | 2023-03 | Follow identity, sandbox and initial-send concepts. Use current docs for production access. |
| [SES Deliverability learning series: Onboarding your email solution to Amazon SES](https://www.youtube.com/watch?v=ypOK8xi6OJs) | Amazon Web Services | 2025-09 | Identify sender onboarding decisions and which production signals need early monitoring. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon SES \| Email deliverability demystified \| AWS Events](https://www.youtube.com/watch?v=BjSI2HxQQuY) | AWS Events | 2024-08 | Compare delivery acceptance and deliverability factors before troubleshooting a missing email. |
| [How do I monitor and understand soft bounces in Amazon SES?](https://www.youtube.com/watch?v=lYxaQl40iqg) | Amazon Web Services | 2026-05 | Distinguish soft-bounce evidence from a permanent bounce and review policy before retrying. |
| [Mastering Email Deliverability: How to Handle Bounces and Boost Inbox Success \| Amazon Web Services](https://www.youtube.com/watch?v=bciZYnEj7V0) | Amazon Web Services | 2023-10 | Compare bounce handling with the fixture and identify which event updates suppression. |
| [Mastering email deliverability: Handling email unsubscribes \| Amazon Web Services](https://www.youtube.com/watch?v=B0dfo20p7QY) | Amazon Web Services | 2023-12 | Understand unsubscribe and preference handling separately from transport responses. |
| [Mastering Email Delivery: Choosing the Perfect IP Address for Email \| Amazon Web Services](https://www.youtube.com/watch?v=-zs0-bKvkTo) | Amazon Web Services | 2023-07 | Compare IP-pool selection and reputation management for different sending patterns. |
| [AWS On Air ft. Simple Email Service (SES) Virtual Deliverability Manager](https://www.youtube.com/watch?v=NmvmDNKv3_Y) | AWS Events | 2022-11 | Locate Virtual Deliverability Manager signals useful for investigating a sending trend. |
| [Introducing Amazon Simple Email Service Mail Manager \| Amazon Web Services](https://www.youtube.com/watch?v=WWNMk08fhN8) | Amazon Web Services | 2024-08 | Identify where mail processing and policy differ from an outbound transactional send. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Simple Email Service \| Audit Logs, Headers, and Deliverability Trends \| AWS Events](https://www.youtube.com/watch?v=P0hF2YHCyxo) | AWS Events | 2024-05 | Trace audit, header and deliverability evidence across a troubled sending workflow. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation SES ConfigurationSet | Version configuration sets and event destinations. Keep allowed sender policy and failure-handling expectations with the deployment review. | [CloudFormation SES ConfigurationSet](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ses-configurationset.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform sesv2_configuration_set](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sesv2_configuration_set) |
| AWS CLI and SDK | Inspect the request and response for `get-configuration-set`. Compare service state and identifiers with those expected in the worked example. | [CLI get-configuration-set](https://docs.aws.amazon.com/cli/latest/reference/sesv2/get-configuration-set.html) · [Boto3 sesv2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sesv2.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The successful fixture is marked delivered. The permanent bounce updates the suppression decision, and a repeat notification for the first closed case creates no second intent. | [CloudFormation SES ConfigurationSet](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ses-configurationset.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| SES sending authorization | Scope the sending role to the intended identities and purpose. Keep recipients and message contents out of broad logs and protect access to bounce and complaint streams. [SES sending authorization](https://docs.aws.amazon.com/ses/latest/dg/sending-authorization-overview.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Verified identity and production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) and watch [Getting Started on Amazon SES \| Amazon Web Services](https://www.youtube.com/watch?v=4pHhz6YL45I). Trace a send from verified identity to the destination event. Name the difference between API acceptance, a bounce and delivery. |
| 2 | Work through [Review a synthetic receipt delivery trace](#review-a-synthetic-receipt-delivery-trace). Apply the synthetic receipt events and reconcile them with the expected states. |
| 3 | Choose one piece of evidence to check for a permanent bounce, a suspected authentication issue and a missing status event. |

## Start-here bookmarks

- [Service guide](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) for service boundaries.
- [Verified identity and production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) for the first design decisions.
- [Review a synthetic receipt delivery trace](#review-a-synthetic-receipt-delivery-trace) for a worked example and expected evidence.
