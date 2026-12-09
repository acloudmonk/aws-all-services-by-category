# Amazon Detective

[Security, Identity & Compliance](README.md) · [Amazon GuardDuty](amazon-guardduty.md) · [AWS Security Hub](aws-security-hub.md)

Amazon Detective organizes supported telemetry in a behavior graph so investigators can examine related findings and entities. Learn to scope an investigation and distinguish a correlation from corroborated evidence.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [User Guide](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html)
- [FAQ](https://aws.amazon.com/detective/faqs/)
- [Pricing](https://aws.amazon.com/detective/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/detective/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/detective.html)

## Topic-wise references

- **Behavior graph.** A Regional graph represents supported activity and relationships among entities such as accounts and roles. Check member coverage and data availability before comparing activity across accounts.
- **Investigation workflow.** Start from a finding or entity, choose the relevant time range and compare observed activity with an appropriate baseline. Review which evidence came from source telemetry and which is an inference. [Detective best practices](https://aws.github.io/aws-security-services-best-practices/guides/detective/)
- **Handoff.** Record the timeline, alternative explanations and an independent check. Detective helps investigate findings, while containment and remediation have their own owners and audit paths.

### Correlate a fictional role activity timeline

**Verification** Design exercise.

- **Requirements.** A finding identifies unusual activity by a reporting role during a scheduled release.
- **Design.** Compare the graph's role activity with release and access records. Ask whether a second event has the same principal and time window.
- **Trade-off.** Correlation narrows the search, while unrelated activity can share timestamps.
- **Expected result.** The planned release explains one action, and a second action remains open until a source audit record links it to an approved change.

| Observation | First check or decision |
| --- | --- |
| Release timestamp and approved role match | Record the corroborated explanation |
| Second action only shares the timestamp | Keep open and confirm the actual session and source audit event |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| A related entity is missing | Check graph Region, membership and ingestion history. |
| An activity group appears misleading | Match timestamps, principal identity and source events before grouping or closing the case. |

## Videos and training

- [AWS re:Invent 2019: [NEW LAUNCH!] Introducing Amazon Detective (SEC312)](https://www.youtube.com/watch?v=MPQe-4NvesM) · AWS Events. Use this launch-era overview for behavior graph fundamentals.
- [Getting started with investigations in Amazon Detective](https://www.youtube.com/watch?v=dPOG2GaJ1ME) · Amazon Web Services. Trace a finding to related activity, scope and evidence.
- [Demo: How to conduct security investigations with Amazon Detective (part 2)](https://www.youtube.com/watch?v=4hSaXsct4Ss) · Amazon Web Services. Follow an investigation and record how conclusions are corroborated.
- [Amazon Detective supports Amazon GuardDuty ECS Runtime Monitoring investigations](https://www.youtube.com/watch?v=RlCtFTK2Ngo) · Amazon Web Services. Connect a GuardDuty runtime finding with supporting Detective evidence.

## DevOps and infrastructure as code

- Keep a versioned triage checklist and synthetic event timeline. Use stable finding and entity identifiers in downstream case management.
- Review graph membership through the service's documented APIs or CLI and reconcile onboarding drift.

## Security and enterprise architecture

- Restrict graph access to investigators approved for the in-scope accounts. Minimize copied identifiers and sensitive event content.
- Plan owner handoff and data retention. Model graph ingest costs for the intended member scope.

## Study plan

1. Explain how graph evidence differs from action authorization.
2. Work through [correlate a fictional role activity timeline](#correlate-a-fictional-role-activity-timeline). Describe one independent record that confirms the release explanation.
3. Sketch a case handoff with timestamps, evidence and an explicit open question.

## Start-here bookmarks

- [User Guide](https://docs.aws.amazon.com/detective/latest/userguide/what-is-detective.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/detective.html) for service-specific constraints.
- [Correlate a fictional role activity timeline](#correlate-a-fictional-role-activity-timeline) for a worked example.
