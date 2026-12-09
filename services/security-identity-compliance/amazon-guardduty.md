# Amazon GuardDuty

[Security, Identity & Compliance](README.md) · [Amazon Detective](amazon-detective.md) · [AWS Security Hub](aws-security-hub.md) · [AWS CloudTrail](../management-governance/aws-cloudtrail.md)

Amazon GuardDuty analyzes supported telemetry to report suspicious behavior. Learn to check detector and protection coverage, route a finding, and validate it without using any live account.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)
- [FAQ](https://aws.amazon.com/guardduty/faqs/)
- [Pricing](https://aws.amazon.com/guardduty/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/guardduty/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/guardduty.html)

## Topic-wise references

- **Coverage before findings.** Confirm organization delegation, detector Region and relevant protection plans. Review coverage for the actual resource type and the distinction between foundational and optional analysis. Absence of findings only describes the configured scope.
- **Finding evidence.** Read the finding ID, severity, resource, account, Region and timestamps. Correlate with approved changes and source records. Severity helps prioritize work, while workload criticality and corroboration drive the response.
- **Event and response.** Use a stable identifier to de-duplicate repeated findings. Track latest observed activity and assign a case owner. Automated actions need separate review, scope and authorization. [EventBridge integration and finding updates](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_findings_eventbridge.html)

### Prioritize fictional findings for review

**Verification** Design exercise.

- **Requirements.** A team receives two identical GuardDuty notices, one high-risk production finding and one lower-severity test finding.
- **Design.** Roll up by finding ID. Keep environment, observed behavior and missing evidence visible in the review queue.
- **Trade-off.** Deduplication reduces noise but can hide changes when updates are discarded. Preserve updated timestamps and counts.
- **Expected result.** One case is created for the repeated finding. Production is examined first and escalated only after the investigator records evidence.

| Observation | First check or decision |
| --- | --- |
| Repeated notification, same finding ID | Update observation history and existing case |
| Production role unusual activity | Check account, Region, timestamp, approved role use and source evidence |
| Test finding with independent explanation | Record the explanation and verify scope before closure |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Expected finding never appears | Check detector, account, Region, protection plan and coverage. Review the finding type's prerequisites. |
| An event is present but the case is missing | Check EventBridge routing, destination permissions, retry state and the deduplication key. |
| A suppression rule hides too much | Compare scope and criteria with intended exceptions. Review suppression decisions using synthetic cases. |

## Videos and training

### Foundations

- [About Amazon GuardDuty - AWS SCS-C03](https://www.youtube.com/watch?v=KvHOYBBntqA) · Cybr. Use an independent overview to map detectors, protection and findings.
- [Amazon GuardDuty: EC2 Runtime Monitoring](https://www.youtube.com/watch?v=fpShCxD8kFA) · Amazon Web Services. Review runtime protection coverage and prerequisites.

### Topic walkthroughs and architecture

- [AWS re:Invent 2024 - Uncovering sophisticated cloud threats with Amazon GuardDuty (SEC219)](https://www.youtube.com/watch?v=3fR2PMtW7fs) · AWS Events. Compare organization-scale detection and triage decisions.
- [AWS re:Invent 2025 - Detect and stop malware threats using Amazon GuardDuty (SEC350)](https://www.youtube.com/watch?v=E5p_WnP4pw8) · AWS Events. Review defensive detection and response approaches for malware findings.
- [Amazon Detective supports Amazon GuardDuty ECS Runtime Monitoring investigations](https://www.youtube.com/watch?v=RlCtFTK2Ngo) · Amazon Web Services. Follow a handoff from GuardDuty to an investigation.

Use the current guide for supported protection plans, Regional coverage and console steps.

## DevOps and infrastructure as code

- Version organization configuration, optional protection coverage and event routing. Review account joins and Region changes before assuming full coverage.
- Use synthetic findings to test routing and consistent case IDs. Read the [AWS Security Services Best Practices](https://aws.github.io/aws-security-services-best-practices/guides/guardduty/) for deployment context.

## Security and enterprise architecture

- Separate delegated administration, investigation and response duties. Restrict findings and log access to approved teams.
- Compare protection scope, data volume and add-on costs. Maintain a documented process to review false positives and coverage gaps.

## Study plan

1. Map a finding to its source resource, account and Region.
2. Work through [prioritize fictional findings for review](#prioritize-fictional-findings-for-review). Explain what information should survive a duplicate or update.
3. Write a coverage and notification audit for a fictional organization.

## Start-here bookmarks

- [GuardDuty User Guide](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/guardduty.html) for service-specific constraints.
- [Prioritize fictional findings for review](#prioritize-fictional-findings-for-review) for a worked example.
