# AWS Security Incident Response

[Security, Identity & Compliance](README.md) · [AWS Security Hub](aws-security-hub.md) · [Amazon Detective](amazon-detective.md) · [AWS Support](../customer-enablement-services/aws-support.md)

AWS Security Incident Response supports preparing for and coordinating cloud security incidents. Learn to define membership scope, triage findings, and maintain an auditable handoff.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User Guide](https://docs.aws.amazon.com/security-ir/latest/userguide/) | Review preparation, case coordination and responder responsibilities. |
| [FAQ](https://aws.amazon.com/security-incident-response/faqs/) | Check membership scope, integrations and case support. |
| [Pricing](https://aws.amazon.com/security-incident-response/pricing/) | Model membership-related charges separately from dependent services. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/security-ir/) | Look up membership and case operations for a fictional workflow. |
| [Onboarding and scope](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html) | Check organization scope, responder roles and onboarding prerequisites. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/securityir.html) | Verify supported endpoints and membership or case quotas. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Membership and account scope | Set in-scope accounts, responder contacts and the intended supported Region. Check capability and support-plan availability before including a workload in coverage claims. | [Incident Response onboarding and scope](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html) |
| Triage versus case response | Treat alert monitoring, membership case handling and workload remediation as distinct workflows. Define who can open a case and who can approve containment for a production application. | [Incident Response onboarding and scope](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html) |
| Evidence and recovery | Use an incident timeline with approved account and resource identifiers, source records and a record of decisions. Verify the recovery outcome and keep real case artifacts restricted. | [Incident Response team responsibilities](https://docs.aws.amazon.com/security-ir/latest/userguide/managing-my-incident-response-team.html) |

### Coordinate a fictional incident handoff

**Verification** Design exercise.

- **Requirements.** A finding affects a production workload. The operations lead can authorize changes, and the investigator needs to preserve evidence.
- **Design.** Record source evidence and scope, open a fictional case, then seek authorization for containment and confirm recovery separately.
- **Trade-off.** Coordination increases auditability and requires up-to-date contact and ownership data.
- **Expected result.** The case includes scope, timeline, owner, approval state and recovery check.

| Observation | First check or decision |
| --- | --- |
| Initial alert | Capture source and time and assign investigator |
| Proposed containment | Verify authority and dependency impact |
| Recovery evidence | Document outcome, owner and follow-up |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A new account is absent from coverage | Check membership, account scope and supporting roles. | [CLI get-membership](https://docs.aws.amazon.com/cli/latest/reference/security-ir/get-membership.html) |
| A delayed case has no owner | Inspect team notifications, fallback contact and case assignment. | [CLI get-case](https://docs.aws.amazon.com/cli/latest/reference/security-ir/get-case.html) |
| A reopened case lacks evidence | Compare case ID, source events and retained timeline. | [CLI list-cases](https://docs.aws.amazon.com/cli/latest/reference/security-ir/list-cases.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS Security Incident Response \| Amazon Web Services](https://www.youtube.com/watch?v=t8-HzxOw42A) | Amazon Web Services | 2024-12 | Distinguish preparation, triage and response responsibilities. |
| [Getting started with AWS Security Incident Response \| Amazon Web Services](https://www.youtube.com/watch?v=-GfiHIbfGfI) | Amazon Web Services | 2026-06 | Identify account scope and membership onboarding. |
| [AWS Security Incident Response Investigative Agent Demo \| Amazon Web Services](https://www.youtube.com/watch?v=k5f6sJkcVF8) | Amazon Web Services | 2025-11 | Review how investigation evidence supports a responder's case workflow. |

Use the [configuration guide](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html) for current account scope, role and workflow requirements.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Membership and approval workflow | Review scoped onboarding, delegation, contacts and case permissions. Verify any assumptions about membership automation against the documented API and approval path. | [AWS documentation](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html) |
| Configuration review | Version a synthetic incident case template, contact roles and escalation evidence. Review integrations with findings workflow on known fixtures. | [Membership and approval workflow](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html) |
| AWS CLI and SDK | Review the request inputs and response fields for get membership. Use synthetic values for any local readback checks. | [CLI get-membership](https://docs.aws.amazon.com/cli/latest/reference/security-ir/get-membership.html) · [Boto3 security-ir](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/security-ir.html) |
| CI/CD or operational review | Use a mock incident with a timestamped decision log to test handoff and after-action ownership. Keep operational contacts and case evidence protected. Exercise approval, handoff and after-action tasks in a tabletop. Use AWS public guidance for the real membership and API interface. | [Membership and approval workflow](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Scope responder access and protect incident artifacts. Avoid recording customer payloads, raw credentials or other secrets in shared logs. |
| Design and operational trade-offs | Keep containment and recovery authorization separate. Review support and membership pricing relative to existing processes. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read onboarding and identify the members and approved case owners. | Map membership, contacts, case ownership and containment authority. |
| 2 | Work through [coordinate a fictional incident handoff](#coordinate-a-fictional-incident-handoff). | Present a five-minute tabletop handoff with scope and next evidence. |
| 3 | Describe how incident records remain available during a partial outage. | Name which approved incident records remain reachable and who owns fallback access. |

## Start-here bookmarks

- [User Guide](https://docs.aws.amazon.com/security-ir/latest/userguide/) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/securityir.html) for service-specific constraints.
- [Coordinate a fictional incident handoff](#coordinate-a-fictional-incident-handoff) for a worked example.
