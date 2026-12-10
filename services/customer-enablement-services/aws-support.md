# AWS Support

[Customer Enablement Services](README.md) · [AWS Incident Detection and Response](aws-incident-detection-and-response.md) · [AWS Managed Services](aws-managed-services.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [AWS CloudTrail](../management-governance/aws-cloudtrail.md)

AWS Support provides case-based help and operational guidance through eligible support plans. Choose a plan and case severity based on workload impact, then prepare useful, sanitized incident evidence. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/awssupport/latest/user/Welcome.html) | Review core capabilities and applicable workflows. |
| [Official FAQ](https://aws.amazon.com/premiumsupport/faqs/) | Check common questions, scope, and eligibility. |
| [Pricing](https://aws.amazon.com/premiumsupport/pricing/) | Review billing scope and cost assumptions. |
| [API reference](https://docs.aws.amazon.com/awssupport/latest/APIReference/Welcome.html) | Review operations and supported configurations. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/awssupport.html) | Check regional endpoints and service limits. |
| [Getting started](https://docs.aws.amazon.com/awssupport/latest/user/case-management.html) | Review prerequisites and the first workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Current plans and account scope](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html) | Compare Basic, Business Support+, Enterprise Support and AWS Unified Operations. Review technical-case eligibility, communication and escalation paths, access to designated roles and the plan's billing scope. Initial response targets describe first contact. Plan your own restore and fallback objectives. |
| [Legacy plan transitions](https://docs.aws.amazon.com/awssupport/latest/user/support-plans-eos.html) | AWS lists January 1, 2027 for discontinuing Developer Support, Business Support, and Enterprise On-Ramp. The notice separately lists continued availability for these plans in AWS GovCloud (US). Verify the applicable plan and transition timing for each account before using older comparisons. |
| [Case category, severity and urgency](https://docs.aws.amazon.com/awssupport/latest/user/case-management.html) | Separate account and billing inquiries from technical incidents. Choose an available severity based on actual business impact, environment, affected users and workarounds. Provide the timeline, expected behavior, observed evidence and a precise ask. |
| [AWS Health and operational evidence](https://docs.aws.amazon.com/health/latest/ug/what-is-aws-health.html) | Check relevant AWS Health events and independent workload telemetry. Treat an event as one input to the investigation and preserve its Region, service and observed scope for correlation. |
| [Programmable cases and collaboration](https://docs.aws.amazon.com/awssupport/latest/user/about-support-api.html) | Check plan eligibility and permissions for case operations. Record an approved case identity, trace related communications, and avoid duplicate case creation. For Slack workflows, verify which channels and members can access the case. |
| [Cost and ownership review](https://aws.amazon.com/premiumsupport/pricing/) | Compare the documented rate structure and minimums for the current plan and scope. Decide who can authorize a plan change, raise an urgent case, maintain escalation contacts, and authorize mitigation while support is engaged. |

### Write a case packet for a fictional checkout incident

**Design exercise** using fictional inputs.

Synthetic checkout failures rise from 5 of 1,000 requests to 48 of 800 after release v42. Some checkout requests still succeed. The team needs help interpreting errors during the affected window while it prepares an approved rollback.

Record the fictional UTC timeline, impact, affected component, changed release and evidence. Choose the eligible technical severity for the actual impairment. State the workaround, keep the case updating as facts change, and give AWS Support one answerable question.

Filing early can speed coordination but vague or overbroad cases add back-and-forth. A concise timeline with sanitized examples and a named decision owner makes investigation and handoff easier.

| Case field | Sample entry |
| --- | --- |
| Subject | Fictional checkout errors rose after release v42. |
| Impact | Checkout has 48 failures in 800 requests in the first sampled window, up from 5 in 1,000 before the change. Successful checkouts remain possible. |
| First observed | 14:10 UTC in the fictional exercise. |
| Evidence | Checkout error-rate window, affected application scope, release marker, and a short sanitized log sample. |
| Mitigation | The application owner is reviewing a rollback to the previous approved release. |
| Request for assistance | Can you help us interpret whether the reported service-side errors align with a known issue in this Region and window? |
| Next update | Record rollback evidence and new observed error rate in the same case thread. |

Treat the sample as a production impairment because errors are elevated and successful checkouts continue. Choose the matching description from the severity options available for that account, and update the case if impact or workaround status changes. The [IDR timeline](aws-incident-detection-and-response.md#rehearse-response-to-a-fictional-checkout-outage) gives the same case reference to the responding team.

The draft case shows a 6% failure rate, separates observations from suspected cause, and can be linked to the IDR timeline and rollback decision.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Cannot choose the intended severity or service | Check the account's support plan, the available case type and severity mapping, and the caller's permissions. Review the impact description before opening a duplicate. | [AWS guidance](https://docs.aws.amazon.com/awssupport/latest/user/case-management.html) |
| Case update reaches the wrong group | Check case contacts, Slack channel configuration where used, permissions and the incident team's own communications roster. | [AWS guidance](https://docs.aws.amazon.com/awssupport/latest/user/create-case-in-slack.html) |
| Workload symptoms persist after an AWS Health event clears | Compare the event scope with live symptoms, changed releases, and downstream dependency metrics. Send a new timeline update with the remaining impact. | [AWS guidance](https://docs.aws.amazon.com/health/latest/ug/what-is-aws-health.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS sources for current policy, availability, and configuration.

Older recordings use legacy plan names and console workflows. Check the current plans, eligibility and lifecycle notice when applying the case-management lessons.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Support Overview \| Amazon Web Services](https://www.youtube.com/watch?v=Fqvxafn91Y0) | Amazon Web Services | 2025-12 | Orient yourself to the role of AWS Support. Check current plan names and eligibility in the guide. |
| [AWS Unified Operations \| Amazon Web Services](https://www.youtube.com/watch?v=NFPJ7tWJGJE) | Amazon Web Services | 2025-12 | Compare the Unified Operations offering with the current plan comparison. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Open Support Case with AWS?](https://www.youtube.com/watch?v=UiJnlLh__3s) | Linux Wale Guruji | 2025-09 | See a sample case workflow and compare the proposed urgency with your incident evidence. |
| [AWS Knowledge Center Live: Getting the most from AWS Support](https://www.youtube.com/watch?v=2VPH2IgjNkw) | Amazon Web Services | 2020-08 | Follow practical recommendations for presenting case impact and supporting evidence. |
| [AWS Supports You \| Managing Support Cases in Slack with the AWS Support App](https://www.youtube.com/watch?v=z1Up4NlN6iA) | Amazon Web Services | 2022-11 | Locate Slack access and case management controls before choosing a collaboration workflow. |
| [AWS Supports You - Using Support Automation Workflows](https://www.youtube.com/watch?v=_iuEwRe9Q24) | Amazon Web Services | 2021-05 | Review a related support automation workflow and decide which actions require review. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Knowledge Center Live - Getting the most out of AWS Enterprise Support](https://www.youtube.com/watch?v=QvCs2a_uNzk) | Amazon Web Services | 2021-03 | Learn how teams work with Enterprise Support during investigations. Confirm current entitlements separately. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Keep the case-packet template, incident identifier and review steps in the team's runbook. If case handling is automated, validate plan eligibility, destination, allowed fields and duplicate suppression before sending. | [Support API CreateCase](https://docs.aws.amazon.com/awssupport/latest/APIReference/API_CreateCase.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-cases`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-cases](https://docs.aws.amazon.com/cli/latest/reference/support/describe-cases.html) · [Boto3 support](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/support.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Support API CreateCase](https://docs.aws.amazon.com/awssupport/latest/APIReference/API_CreateCase.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Grant case access to approved roles. Keep private details, raw application payloads and credentials out of case examples or broadly shared channels. Establish separate owners for support liaison, communications and mitigation approvals. [Controlling access to AWS Support](https://docs.aws.amazon.com/awssupport/latest/user/accessing-support.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare current plan options using one proposed workload and support requirement. |
| 2 | Work through the example | Draft the sample incident case and justify its severity from impact and workaround. |
| 3 | Check operational evidence | Walk through updates, handoff and closure as the workload recovers. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/awssupport/latest/user/Welcome.html) for scope and supported workflows.
- [Current plans and account scope](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html) to prepare the first scenario decision.
- [Cost and ownership review](https://aws.amazon.com/premiumsupport/pricing/) for an operational decision to review next.
