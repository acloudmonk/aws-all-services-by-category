# AWS HealthOmics

[Machine Learning & Artificial Intelligence](README.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS Glue](../analytics/aws-glue.md)

AWS HealthOmics provides managed storage and compute for omics analysis. This guide focuses on reproducibility and run evidence using a fictional plant metadata manifest. Review workflow definition, run artifacts and reproducibility for a benign bioinformatics workload. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/healthomics/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/healthomics/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/omics/latest/api/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/healthomics-quotas.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/omics/latest/dev/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Workflow definitions and versions](https://docs.aws.amazon.com/omics/latest/dev/workflow-defn-requirements.html) | Keep workflow version, dependencies, parameters and input evidence linked. Review supported workflow engines and resource or storage needs. |
| [Run artifacts and logs](https://docs.aws.amazon.com/omics/latest/dev/monitoring-runs.html) | Compare queued, running, failed and completed stages. Distinguish failures caused by input contracts, access, storage and task runtime. |
| [Variant and annotation store lifecycle](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html) | AWS lists the variant and annotation stores in maintenance. Read the separate availability notice while planning existing store transitions. The exercise uses the workflow runner and a synthetic metadata manifest. |

### Trace a fictional plant metadata quality check

**Design exercise** using fictional inputs.

A teaching lab wants to check manifests for a synthetic plant research dataset. It has two fake sample IDs and a third record with a duplicate identifier. The exercise uses metadata only.

Model a workflow that validates the manifest, records an input manifest hash and emits a summary. Keep a fresh output version per run and compare the same inputs under a reviewed workflow version.

Strict validation blocks early and can require data-provider follow-up. Tracking workflow and input versions makes reruns comparable without changing the original evidence.

The expected summary lists two unique sample IDs and one duplicate. The duplicate produces a validation failure and no approved downstream output.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Run stops before the first processing stage | Check workflow requirements, required parameters, input access and initial task logs. Compare the run with the last known good configuration. | [AWS guidance](https://docs.aws.amazon.com/omics/latest/dev/monitoring-runs.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Demo: Multi-modal data analysis with AWS HealthOmics \| Amazon Web Services](https://www.youtube.com/watch?v=GqUgMvYOlzU) | Amazon Web Services | 2024-03 | Review where managed analysis fits in a larger research data architecture. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [NYU Langone Health Accelerates Genomics Research with AWS HealthOmics \| Amazon Web Services](https://www.youtube.com/watch?v=hu20R2wC64c) | Amazon Web Services | 2026-09 | Examine how a healthcare research organization uses the service as an architecture case study. |

For a deeper workflow walkthrough, use the official [workflow definition requirements](https://docs.aws.amazon.com/omics/latest/dev/workflow-defn-requirements.html) and [run monitoring guide](https://docs.aws.amazon.com/omics/latest/dev/monitoring-runs.html). They cover evidence and failure diagnostics beyond the available overview and case study.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version the workflow definition, dependency digests, input manifest and expected outputs. Distinguish task retries from publishing a new approved result. | [StartRun and run lifecycle](https://docs.aws.amazon.com/omics/latest/dev/starting-a-run.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [StartRun and run lifecycle](https://docs.aws.amazon.com/omics/latest/dev/starting-a-run.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use least-privilege workflow and storage identities, protect sensitive data, and review workflow and artifact retention. Assign owners for cost limits and repeated-run review. [HealthOmics security](https://docs.aws.amazon.com/omics/latest/dev/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify what belongs in the workflow and what belongs in the manifest. |
| 2 | Work through the example | Explain why the duplicate fails validation. |
| 3 | Check operational evidence | Review enough evidence to distinguish identical and changed reruns. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/omics/latest/dev/what-is-healthomics.html) for service boundaries and terminology.
- [Workflow definitions and versions](https://docs.aws.amazon.com/omics/latest/dev/workflow-defn-requirements.html) for the first design decision.
- [Variant and annotation store lifecycle](https://docs.aws.amazon.com/omics/latest/dev/variant-store-availability-change.html) for a workflow or operating concern to review next.
