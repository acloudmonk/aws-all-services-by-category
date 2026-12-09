# AWS Audit Manager

[Security, Identity & Compliance](README.md) · [AWS Artifact](aws-artifact.md) · [AWS Config](../management-governance/aws-config.md) · [AWS Security Hub](aws-security-hub.md)

AWS Audit Manager collects evidence for assessments based on controls and frameworks. AWS restricts onboarding to existing customers. Learn to review coverage and preserve a reproducible audit record.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Audit Manager User Guide](https://docs.aws.amazon.com/audit-manager/latest/userguide/what-is.html)
- [FAQ](https://aws.amazon.com/audit-manager/faqs/)
- [Pricing](https://aws.amazon.com/audit-manager/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/auditmanager/)
- [Availability change](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html)

## Topic-wise references

- **Framework, control and assessment.** A framework groups controls and an assessment applies them to a defined scope. Track the control owner and evidence period.
- **Evidence inputs.** Distinguish automatically collected evidence from approved manual evidence. Check source configuration and missing periods before attaching a conclusion.
- **Assessment outcome.** Evidence collection supports the assessor. Record the approval and any residual gap independently. For a migration, capture lineage, export permissions and retention before retiring an assessment. [Availability change and migration resources](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html)

### Reconcile fictional control evidence

**Verification** Design exercise.

- **Requirements.** An assessment expects three artifacts across two accounts. One artifact falls outside the requested audit period.
- **Design.** Compare evidence date and account for each control. Keep late evidence visible as out of scope and request the missing support.
- **Trade-off.** Manual review catches gaps that a raw evidence count misses. It requires ownership and a deadline.
- **Expected result.** Two artifacts are usable and one control remains open for current evidence.

| Observation | First check or decision |
| --- | --- |
| Current period and intended account | Review as in-scope evidence |
| Earlier period | Keep as history and request current evidence |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Assessment has little evidence | Check account and service scope, source settings, evaluation timing and permissions. |
| A control looks complete with wrong-period evidence | Verify evidence collection timestamps and audit-period filters. |

## Videos and training

- [AWS Audit Manager Demo 2021](https://www.youtube.com/watch?v=v2o1d76ZSf8) · Amazon Web Services. Follow a historical AWS assessment demo and check present-day availability.
- [Collect Evidence and Manage Audit Data Using AWS Audit Manager](https://www.youtube.com/watch?v=G4yRj4nLwFI) · Amazon Web Services. Review evidence collection and audit data ownership.
- [Running assessments with Audit Manager - SCS-C03](https://www.youtube.com/watch?v=JDaKwmiMMR4) · Cybr. Use an independent assessment walkthrough to map controls and evidence.

The historical walkthroughs describe assessment workflows. See the [current availability guidance](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) before planning an implementation.

## DevOps and infrastructure as code

- Version framework and control mappings. Use a synthetic export register to compare source, artifact, date and owner.
- Design an exit workflow for approved evidence and review status under the current service availability guidance.

## Security and enterprise architecture

- Restrict evidence and reports. Separate collection, review and final audit decisions.
- Define evidence retention and egress before migrating; model the ongoing cost of evidence collection.

## Study plan

1. Draw a framework, control, assessment and evidence record.
2. Work through [reconcile fictional control evidence](#reconcile-fictional-control-evidence). Identify which fictional artifact fails scope and why.
3. Plan a migration or evidence handoff for an existing deployment.

## Start-here bookmarks

- [Audit Manager User Guide](https://docs.aws.amazon.com/audit-manager/latest/userguide/what-is.html) for the operating model.
- [Availability change](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) for service-specific constraints.
- [Reconcile fictional control evidence](#reconcile-fictional-control-evidence) for a worked example.
