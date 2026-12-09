# AWS Assurance

[Management & Governance](README.md) · [AWS Config](aws-config.md) · [AWS CloudTrail](aws-cloudtrail.md)

AWS Assurance assesses AWS workloads against supported compliance requirements and surfaces readiness gaps. Distinguish a compliance assessment finding from accepted audit evidence and assign remediation ownership. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/assurance/latest/userguide/what-is-service.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/assurance/faqs/) | Check common questions, availability, and product scope. |
| [Getting started](https://docs.aws.amazon.com/assurance/latest/userguide/getting-started.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/assurance/pricing/) | Check billable use and costs of linked AWS resources. |
| [AWS Assurance API](https://docs.aws.amazon.com/assurance/latest/APIReference/Welcome.html) | Check supported assessment and workflow operations. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Assessment scope](https://docs.aws.amazon.com/assurance/latest/userguide/assessments.html) | Choose the requirements and AWS environment in scope. Preserve the assessment date and source context when evaluating readiness. |
| [Readiness workflow](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/) | AWS describes compliance assessment and monitoring workflows. A control owner still evaluates evidence quality, exceptions, and applicability. |

### Fictional pre-audit review

**Design exercise** using fictional inputs.

A workload team has a governance review in six weeks and wants to identify missing evidence for an AWS-hosted application.

Scope an assessment to the fictional workload and applicable requirements. Assign each result to an owner and document where the supporting evidence lives.

A focused assessment reduces irrelevant findings. Controls with manual or off-platform evidence need a parallel review.

The reviewer receives an evidence register and tracked actions, with any uncertain result routed to a control owner.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An expected control has no evidence | Check the framework mapping, assessment scope, permissions, and which evidence sources were available. Ask the control owner for independent evidence where applicable. | [AWS guidance](https://docs.aws.amazon.com/assurance/latest/userguide/assessments.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details. The written reference below covers topics with limited public video coverage.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to Pass Your Compliance Audit With AWS \| Amazon Web Services](https://www.youtube.com/watch?v=mRU6HO1t0vg) | Amazon Web Services | 2023-07 | Related background on audit preparation. |
| [Think Like an Auditor: How to Measure Security Compliance \| Amazon Web Services](https://www.youtube.com/watch?v=qo5CZAtyniU) | Amazon Web Services | 2023-06 | Related background on measuring compliance. |

These videos cover audit preparation. Use the [AWS Assurance getting started guide](https://docs.aws.amazon.com/assurance/latest/userguide/getting-started.html) for the service-specific workflow.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and scope review | Review documented access and setup prerequisites and map the assessment scope to the workload’s existing inventory. | [Implementation reference](https://docs.aws.amazon.com/assurance/latest/userguide/getting-started.html) |
| AWS Assurance API | Read assessment inventory and status. Match the assessment scope and control evidence to the workload under review before drawing a readiness conclusion. | [ListAssessments API](https://docs.aws.amazon.com/assurance/latest/APIReference/API_ListAssessments.html) |
| CI/CD or operational review | Review a synthetic assessment scope, evidence status and assigned owner. Require a documented rationale before marking a readiness gap addressed. | [Compliance validation](https://docs.aws.amazon.com/assurance/latest/userguide/compliance-validation.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Evidence scope and remediation ownership | Keep evidence access limited, preserve evidence provenance, and document who can approve control exceptions. [AWS architecture or security guidance](https://docs.aws.amazon.com/assurance/latest/userguide/compliance-validation.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between assessment scope and readiness workflow in this service. |
| 2 | Work through [Fictional pre-audit review](#fictional-pre-audit-review). | Classify a fictional finding as supported, incomplete, or out of scope and name the next evidence request. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “An expected control has no evidence”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/assurance/latest/userguide/what-is-service.html) for the supported workflow and the prerequisites.
- [Assessment scope](https://docs.aws.amazon.com/assurance/latest/userguide/assessments.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/assurance/latest/userguide/assessments.html) when reviewing the fictional symptom.
