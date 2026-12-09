# AWS Artifact

[Security, Identity & Compliance](README.md) · [AWS Audit Manager](aws-audit-manager.md) · [AWS Organizations](../management-governance/aws-organizations.md)

AWS Artifact provides access to AWS compliance reports and selected legal agreements. Learn to match evidence to scope and route agreement actions to the authorized owner.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Artifact User Guide](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html)
- [FAQ and cost](https://aws.amazon.com/artifact/faq/)
- [Getting started](https://aws.amazon.com/artifact/getting-started/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/artifact/)

## Topic-wise references

- **Reports.** Match report date, audit period, services and Regions to the request. Check confidentiality and distribution terms before sharing. Treat provider evidence as one input to the organization's own control assessment.
- **Agreements.** Separate report downloads from authority to accept or terminate applicable agreements. Verify account and organization scope with the accountable owner.
- **Evidence register.** Record the report type, coverage, date and approved recipient. Use fictional metadata for training and keep restricted reports out of source control.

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

| Symptom | Evidence to inspect |
| --- | --- |
| Report is missing | Check account access, report availability and prerequisites. |
| Report does not support the request | Compare covered scope and dates, and document the remaining evidence gap. |

## Videos and training

- [AWS Artifact Compliance Reports & Agreements Explained](https://www.youtube.com/watch?v=QihkofOW-Tg) · Hired In IT. Distinguish report retrieval from agreement management.
- [Learn How to Use AWS Artifact to Retrieve Your Compliance Reports](https://www.youtube.com/watch?v=O307zdIOmWo) · Amazon Web Services. Follow the steps an authorized reviewer uses to find a report.
- [AWS re:Inforce 2025 - Simplify your AWS compliance insights using AWS Artifact (GRC322)](https://www.youtube.com/watch?v=qyhekkgHFxA) · AWS Events. Compare a compliance evidence workflow with the current Artifact report scope.

## DevOps and infrastructure as code

- Version the evidence schema and review cadence. Use synthetic report records to validate lookup and expiry handling.
- Review current supported CLI operations before designing any approved report metadata automation.

## Security and enterprise architecture

- Separate evidence access from legal authority. Restrict reports and agreement details according to their terms.
- Review expiry and withdrawal of access when an assessor or engagement changes.
- Account access and permitted distribution are described in the official FAQ.

## Study plan

1. Distinguish a provider report from a customer-operated control.
2. Work through [build a fictional audit evidence register](#build-a-fictional-audit-evidence-register). Identify what scope is required before choosing a report.
3. Describe the approval path for an agreement and for controlled report distribution.

## Start-here bookmarks

- [Artifact User Guide](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html) for the operating model.
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/artifact/) for service-specific constraints.
- [Build a fictional audit evidence register](#build-a-fictional-audit-evidence-register) for a worked example.
