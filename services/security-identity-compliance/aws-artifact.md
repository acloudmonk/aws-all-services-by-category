# AWS Artifact

[Security, Identity & Compliance](README.md) · [AWS Audit Manager](aws-audit-manager.md) · [AWS Organizations](../management-governance/aws-organizations.md)

AWS Artifact provides access to AWS compliance reports and selected legal agreements. Learn to match evidence to scope and route agreement actions to the authorized owner.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Artifact User Guide](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html) | Distinguish compliance reports from legal agreements. |
| [FAQ and cost](https://aws.amazon.com/artifact/faq/) | Check report access, availability and the cost of using Artifact. |
| [Getting started](https://aws.amazon.com/artifact/getting-started/) | Find the approved report access and agreement workflows. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/artifact/) | List reports and inspect report metadata using documented operations. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Reports | Match report date, audit period, services and Regions to the request. Check confidentiality and distribution terms before sharing. Treat provider evidence as one input to the organization's own control assessment. | [Downloading Artifact reports](https://docs.aws.amazon.com/artifact/latest/ug/downloading-documents.html) |
| Agreements | Separate report downloads from authority to accept or terminate applicable agreements. Verify account and organization scope with the accountable owner. | [Managing Artifact agreements](https://docs.aws.amazon.com/artifact/latest/ug/managing-agreements.html) |
| Evidence register | Record the report type, coverage, date and approved recipient. Use fictional metadata for training and keep restricted reports out of source control. | [Artifact report and agreement scope](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html) |

### Build a fictional audit evidence register

**Verification** Design exercise.

- **Requirements.** An assessor asks for provider evidence for a service and evidence that the customer rotates access regularly.
- **Design.** Record the provider report and customer-side evidence as separate records, each with a scope, date and owner.
- **Trade-off.** A central evidence register supports reuse but needs access control and expiry dates.
- **Expected result.** The assessor can see which requirement is supported by a report and which still needs workload evidence.

| Observation | First check or decision |
| --- | --- |
| AWS compliance evidence | Check scope, dates and allowed distribution |
| Customer key rotation evidence | Request approved operational audit record |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Report is missing | Check account access, report availability and prerequisites. | [CLI list-reports](https://docs.aws.amazon.com/cli/latest/reference/artifact/list-reports.html) |
| Report does not support the request | Compare covered scope and dates, and document the remaining evidence gap. | [CLI get-report-metadata](https://docs.aws.amazon.com/cli/latest/reference/artifact/get-report-metadata.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Artifact Compliance Reports & Agreements Explained](https://www.youtube.com/watch?v=QihkofOW-Tg) | Hired In IT | 2026-09 | Distinguish report retrieval from agreement management. |
| [Learn How to Use AWS Artifact to Retrieve Your Compliance Reports](https://www.youtube.com/watch?v=O307zdIOmWo) | Amazon Web Services | 2016-12 | Follow the steps an authorized reviewer uses to find a report. |
| [AWS re:Inforce 2025 - Simplify your AWS compliance insights using AWS Artifact (GRC322)](https://www.youtube.com/watch?v=qyhekkgHFxA) | AWS Events | 2025-06 | Compare a compliance evidence workflow with the current Artifact report scope. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Report and agreement review | Assign a reviewer to validate document terms and any acceptance or termination decision. Track metadata and evidence ownership with synthetic register entries. | [AWS documentation](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html) |
| Configuration review | Version the evidence schema and review cadence. Use synthetic report records to validate lookup and expiry handling. | [Report and agreement review](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html) |
| AWS CLI and SDK | Review the request inputs and response fields for get report metadata. Use synthetic values for any local readback checks. | [CLI get-report-metadata](https://docs.aws.amazon.com/cli/latest/reference/artifact/get-report-metadata.html) · [Boto3 artifact](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/artifact.html) |
| CI/CD or operational review | Validate a synthetic register for report series, revision, audit period and evidence owner. Require reviewer approval before any report is shared. Review current supported CLI operations before designing any approved report metadata automation. | [Report and agreement review](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Separate evidence access from legal authority. Restrict reports and agreement details according to their terms. |
| Design and operational trade-offs | Review expiry and withdrawal of access when an assessor or engagement changes. |
| Supporting constraints | Account access and permitted distribution are described in the official FAQ. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Distinguish a provider report from a customer-operated control. | Identify who supplies each type of evidence and which requested control it covers. |
| 2 | Work through [build a fictional audit evidence register](#build-a-fictional-audit-evidence-register). | Identify what scope is required before choosing a report. |
| 3 | Describe the approval path for an agreement and for controlled report distribution. | Name the agreement approver, evidence owner and allowed distribution path. |

## Start-here bookmarks

- [Artifact User Guide](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html) for the operating model.
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/artifact/) for service-specific constraints.
- [Build a fictional audit evidence register](#build-a-fictional-audit-evidence-register) for a worked example.
