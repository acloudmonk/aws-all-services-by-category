# Amazon Comprehend Medical

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Comprehend](amazon-comprehend.md) · [AWS HealthScribe](aws-healthscribe.md) · [AWS HealthLake](aws-healthlake.md)

Comprehend Medical extracts structured candidates from clinical text and can suggest terminology mappings. The output needs qualified human interpretation for clinical use. Interpret structure, score, and terminology suggestions extracted from fictional clinical text. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/comprehend-medical/latest/dev/) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/comprehend/medical/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/comprehend/medical/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/comprehend-medical/latest/api/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/comprehend-med_region.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/comprehend-medical/latest/dev/comprehendmedical-howitworks.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Entities, traits and offsets](https://docs.aws.amazon.com/comprehend-medical/latest/dev/textanalysis-entitiesv2.html) | Inspect how the output maps a finding back to source text, including negation traits and relationship evidence. Distinguish model confidence from clinical interpretation. |
| [Terminology suggestions](https://docs.aws.amazon.com/comprehend-medical/latest/dev/comprehendmedical-ontologies.html) | Review whether a supported terminology API returns candidates for the task. Keep entity text and model version alongside each proposed code. |
| [PHI detection and evidence](https://docs.aws.amazon.com/comprehend-medical/latest/dev/textanalysis-phi.html) | Review detected spans, categories and scores. Treat automated detection as one input to a de-identification workflow and review ambiguous or missed spans before sharing. |
| [Text analysis batch jobs](https://docs.aws.amazon.com/comprehend-medical/latest/dev/textanalysis-batchapi.html) | Match each batch result to its source object and capture job status. Compare with synchronous operations for short, interactive examples where supported. |

### Review synthetic note extraction

**Design exercise** using fictional inputs.

A made-up note says “No ankle swelling recorded” and includes a fictional administrative follow-up. An analyst wants a reliable search index for review, with traceable source spans.

Record the source offsets, negation trait, and confidence for each candidate. Route ambiguous extractions or unsupported codes to qualified review before any downstream use.

High thresholds can reduce review workload for obvious cases and omit low-confidence language. Preserve source evidence so a reviewer can correct the extraction.

An extracted span for ankle swelling is recognized as negated in the fixture. It does not become a confirmed finding.

Consider a second fictional input with placeholder `[[DEMO_NAME]]` and an invented internal reference. Review whether each detected span maps to exactly the intended characters. Keep a separate test for what may be shared. A terminology suggestion, a negation trait and a privacy decision each answer a different question about the same note.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Candidate looks affirmative in downstream search | Review negation traits and the exact substring. Check whether serialization dropped traits or converted an unknown state into a positive assertion. | [AWS guidance](https://docs.aws.amazon.com/comprehend-medical/latest/dev/textanalysis-entitiesv2.html) |
| A batch includes fewer outputs than source files | Match source keys with the job result record and check missing rows against the batch status and quotas. Review every failed item before using the aggregated output. | [AWS guidance](https://docs.aws.amazon.com/comprehend-medical/latest/dev/textanalysis-batchapi.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Comprehend Medical Overview and Demo: Extract Insights from Health Text \| AWS For Everyone](https://www.youtube.com/watch?v=-9wCZQ6L9FY) | Sahil Mahajan | 2024-12 | Follow entity extraction from a sample note and inspect the structure. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Comprehend Medical: Demo, Pricing, Data Limits \| AWS Tutorial](https://www.youtube.com/watch?v=McNnTATa0As) | Probabilistically | 2021-06 | See a demo and consult current AWS pages for pricing and limits. |
| [Extract Health Data - Amazon Comprehend Medical - AWS Online Tech Talks](https://www.youtube.com/watch?v=YPmU8vsDwXE) | AWS Developers | 2022-03 | Review an AWS technical session on entity extraction and the healthcare text workflow. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version schemas, confidence routing and source-span checks. Preserve note and model identifiers and check replay handling before updating an index. | [DetectEntitiesV2 operation](https://docs.aws.amazon.com/comprehend-medical/latest/api/API_DetectEntitiesV2.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [DetectEntitiesV2 operation](https://docs.aws.amazon.com/comprehend-medical/latest/api/API_DetectEntitiesV2.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict input and output records to authorized reviewers. Define access auditing, retention and review responsibility. Use synthetic notes for testing. [Comprehend Medical security](https://docs.aws.amazon.com/comprehend-medical/latest/dev/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace offsets and the negation flag. |
| 2 | Work through the example | Compare one entity and one terminology suggestion. |
| 3 | Check operational evidence | Explain when a reviewer must accept or correct the extraction. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/comprehend-medical/latest/dev/) for service boundaries and terminology.
- [Entities, traits and offsets](https://docs.aws.amazon.com/comprehend-medical/latest/dev/textanalysis-entitiesv2.html) for the first design decision.
- [Terminology suggestions](https://docs.aws.amazon.com/comprehend-medical/latest/dev/comprehendmedical-ontologies.html) for a workflow or operating concern to review next.
