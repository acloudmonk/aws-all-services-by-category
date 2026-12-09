# AWS Audit Manager

[Security, Identity & Compliance](README.md) · [AWS Artifact](aws-artifact.md) · [AWS Config](../management-governance/aws-config.md) · [AWS Security Hub](aws-security-hub.md)

AWS Audit Manager collects evidence for assessments based on controls and frameworks. AWS restricts onboarding to existing customers. Learn to review coverage and preserve a reproducible audit record.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Audit Manager User Guide](https://docs.aws.amazon.com/audit-manager/latest/userguide/what-is.html) | Connect controls, assessments, evidence and reports. |
| [FAQ](https://aws.amazon.com/audit-manager/faqs/) | Check evidence sources, scope and assessment concepts for existing use. |
| [Pricing](https://aws.amazon.com/audit-manager/pricing/) | Understand charges when retaining or migrating an existing assessment. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/auditmanager/) | Look up assessment, evidence folder and report operations. |
| [Availability change](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) | Confirm current availability and read AWS migration options. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Framework, control and assessment | A framework groups controls and an assessment applies them to a defined scope. Track the control owner and evidence period. | [Audit Manager concepts](https://docs.aws.amazon.com/audit-manager/latest/userguide/concepts.html) |
| Evidence inputs | Distinguish automatically collected evidence from approved manual evidence. Check source configuration and missing periods before attaching a conclusion. | [Audit Manager evidence collection](https://docs.aws.amazon.com/audit-manager/latest/userguide/how-evidence-is-collected.html) |
| Assessment outcome | Evidence collection supports the assessor. Record the approval and any residual gap independently. For a migration, capture lineage, export permissions and retention before retiring an assessment. | [Availability change and migration resources](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) · [Assessment reports](https://docs.aws.amazon.com/audit-manager/latest/userguide/assessment-reports.html) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Assessment has little evidence | Check account and service scope, source settings, evaluation timing and permissions. | [CLI get-assessment](https://docs.aws.amazon.com/cli/latest/reference/auditmanager/get-assessment.html) |
| A control looks complete with wrong-period evidence | Verify evidence collection timestamps and audit-period filters. | [CLI get-evidence-by-evidence-folder](https://docs.aws.amazon.com/cli/latest/reference/auditmanager/get-evidence-by-evidence-folder.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Audit Manager Demo 2021 \| Amazon Web Services](https://www.youtube.com/watch?v=v2o1d76ZSf8) | Amazon Web Services | 2022-03 | Follow a historical AWS assessment demo and check present-day availability. |
| [Collect Evidence and Manage Audit Data Using AWS Audit Manager \| Amazon Web Services](https://www.youtube.com/watch?v=G4yRj4nLwFI) | Amazon Web Services | 2021-07 | Review evidence collection and audit data ownership. |
| [Running assessments with Audit Manager - SCS-C03](https://www.youtube.com/watch?v=JDaKwmiMMR4) | Cybr | 2026-03 | Use an independent assessment walkthrough to map controls and evidence. |
| [Evidence and generating reports with Audit Manager - SCS-C03](https://www.youtube.com/watch?v=Tx7LSMimCh4) | Cybr | Unknown | Use the independent evidence and report walkthrough to identify evidence scope, ownership and export requirements for an existing assessment. |

The historical walkthroughs describe assessment workflows. See the [current availability guidance](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) before planning an implementation.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect assessment scope and roles for eligible existing use. Review the latest availability and export guidance before relying on the assessment. Version framework and control mappings. Use a synthetic export register to compare source, artifact, date and owner. | [CloudFormation assessment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-auditmanager-assessment.html) |
| Terraform | Audit existing declarations against inventory, including scoped services and accounts. Confirm lifecycle eligibility before proposing changes. | [AWS provider auditmanager_assessment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/auditmanager_assessment) |
| AWS CLI and SDK | Review the request inputs and response fields for get assessment. Use synthetic values for any local readback checks. | [CLI get-assessment](https://docs.aws.amazon.com/cli/latest/reference/auditmanager/get-assessment.html) · [Boto3 auditmanager](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/auditmanager.html) |
| CI/CD or operational review | Reconcile synthetic evidence by control, source and assessment period. Record approvals, export ownership and evidence handoff before closing an assessment. Design an exit workflow for approved evidence and review status under the current service availability guidance. | [Audit Manager availability and alternatives](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Restrict evidence and reports. Separate collection, review and final audit decisions. |
| Design and operational trade-offs | Define evidence retention and egress before migrating; model the ongoing cost of evidence collection. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw a framework, control, assessment and evidence record. | Show how each evidence record is tied to scope, a dated control and an assessment. |
| 2 | Work through [reconcile fictional control evidence](#reconcile-fictional-control-evidence). | Identify which fictional artifact fails scope and why. |
| 3 | Plan a migration or evidence handoff for an existing deployment. | Record the export owner, lineage, retention and destination for each retained artifact. |

## Start-here bookmarks

- [Audit Manager User Guide](https://docs.aws.amazon.com/audit-manager/latest/userguide/what-is.html) for the operating model.
- [Availability change](https://docs.aws.amazon.com/audit-manager/latest/userguide/audit-manager-availability-change.html) for service-specific constraints.
- [Reconcile fictional control evidence](#reconcile-fictional-control-evidence) for a worked example.
