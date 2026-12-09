# AWS Security Incident Response

[Security, Identity & Compliance](README.md) · [AWS Security Hub](aws-security-hub.md) · [Amazon Detective](amazon-detective.md) · [AWS Support](../customer-enablement-services/aws-support.md)

AWS Security Incident Response supports preparing for and coordinating cloud security incidents. Learn to define membership scope, triage findings, and maintain an auditable handoff.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [User Guide](https://docs.aws.amazon.com/security-ir/latest/userguide/)
- [FAQ](https://aws.amazon.com/security-incident-response/faqs/)
- [Pricing](https://aws.amazon.com/security-incident-response/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/security-ir/)
- [Onboarding and scope](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/securityir.html)

## Topic-wise references

- **Membership and account scope.** Set in-scope accounts, responder contacts and the intended supported Region. Check capability and support-plan availability before including a workload in coverage claims.
- **Triage versus case response.** Treat alert monitoring, membership case handling and workload remediation as distinct workflows. Define who can open a case and who can approve containment for a production application.
- **Evidence and recovery.** Use an incident timeline with approved account and resource identifiers, source records and a record of decisions. Verify the recovery outcome and keep real case artifacts restricted.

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

| Symptom | Evidence to inspect |
| --- | --- |
| A new account is absent from coverage | Check membership, account scope and supporting roles. |
| A delayed case has no owner | Inspect team notifications, fallback contact and case assignment. |
| A reopened case lacks evidence | Compare case ID, source events and retained timeline. |

## Videos and training

- [Introducing AWS Security Incident Response](https://www.youtube.com/watch?v=t8-HzxOw42A) · Amazon Web Services. Distinguish preparation, triage and response responsibilities.
- [Getting started with AWS Security Incident Response](https://www.youtube.com/watch?v=-GfiHIbfGfI) · Amazon Web Services. Identify account scope and membership onboarding.
- [AWS Security Incident Response Investigative Agent Demo](https://www.youtube.com/watch?v=k5f6sJkcVF8) · Amazon Web Services. Review how investigation evidence supports a responder's case workflow.

Use the [configuration guide](https://docs.aws.amazon.com/security-ir/latest/userguide/deploy-configure.html) for current account scope, role and workflow requirements.

## DevOps and infrastructure as code

- Version a synthetic incident case template, contact roles and escalation evidence. Review integrations with findings workflow on known fixtures.
- Exercise approval, handoff and after-action tasks in a tabletop. Use AWS public guidance for the real membership and API interface.

## Security and enterprise architecture

- Scope responder access and protect incident artifacts. Avoid recording customer payloads, raw credentials or other secrets in shared logs.
- Keep containment and recovery authorization separate. Review support and membership pricing relative to existing processes.

## Study plan

1. Read onboarding and identify the members and approved case owners.
2. Work through [coordinate a fictional incident handoff](#coordinate-a-fictional-incident-handoff). Present a five-minute tabletop handoff with scope and next evidence.
3. Describe how incident records remain available during a partial outage.

## Start-here bookmarks

- [User Guide](https://docs.aws.amazon.com/security-ir/latest/userguide/) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/securityir.html) for service-specific constraints.
- [Coordinate a fictional incident handoff](#coordinate-a-fictional-incident-handoff) for a worked example.
