# AWS HealthScribe

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Transcribe](amazon-transcribe.md) · [Amazon Comprehend Medical](amazon-comprehend-medical.md) · [AWS HealthLake](aws-healthlake.md)

AWS HealthScribe creates drafts from recorded clinical conversations and links notes to transcript evidence. Keep reviewer approval separate from draft generation. Review draft note generation, transcript evidence links and the clinical approval boundary. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/transcribe/latest/dg/health-scribe.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/healthscribe/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/healthscribe/pricing/) | Review billing units and related charges. |
| [StartMedicalScribeJob API](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartMedicalScribeJob.html) | Inspect the batch request and output settings. |
| [Transcribe endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/transcribe.html) | Check HealthScribe-related availability alongside the service guide. |
| [Getting started](https://docs.aws.amazon.com/transcribe/latest/dg/health-scribe-job.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Transcript and draft documentation](https://docs.aws.amazon.com/transcribe/latest/dg/health-scribe-insights.html) | Follow the link from a draft note section to its transcript evidence. Distinguish model output, an authored correction, and an approved clinical note. |
| [Job status and input scope](https://docs.aws.amazon.com/transcribe/latest/dg/health-scribe-job.html) | Check supported audio, language, roles and outputs for the mode. Keep separate control over original audio, transcript and draft access. |

### Review a fictional appointment summary

**Design exercise** using fictional inputs.

A simulated appointment transcript says a follow-up was discussed but no date was agreed. The mock draft incorrectly says “Follow-up next Tuesday.”

Link each reviewed draft assertion to a supporting transcript span. Route unsupported text to manual correction and preserve the original draft separately.

Drafting saves writing time and adds a verification step. An evidence link makes review faster while leaving final clinical judgment with an authorized reviewer.

Compare the fictional transcript span “We should arrange a follow-up; let's decide on a date later” with the generated date. Record candidate note text, evidence span, reviewer decision and approved wording as separate fields.

The unsupported date is removed from the draft before approval. The example records the supporting excerpt and the correction as separate evidence.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Draft sentence has no usable evidence link | Compare the transcript segment IDs and draft output file. Review the full relevant exchange and send the statement back for human correction. | [AWS guidance](https://docs.aws.amazon.com/transcribe/latest/dg/health-scribe-insights.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Demo: Clinical note generation with AWS HealthScribe \| Amazon Web Services](https://www.youtube.com/watch?v=lmklf-yP50s) | Amazon Web Services | 2024-03 | Follow the progression from conversation audio to draft and evidence. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS HealthScribe: AI for Clinical Documentation](https://aws.amazon.com/video/watch/5e3354312d2/) | Amazon Web Services | 2024-11 | Review how clinical documentation uses draft generation and human review. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - Reclaiming Clinical Time: How Veradigm Uses AI to Transform Workflows (IND208)](https://www.youtube.com/watch?v=xCsyVhGAdzM) | AWS Events | 2025-12 | Compare operational ownership in a clinical documentation case study. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version the source format and output handling. Keep the job result separate from any later approval state and use a controlled retry handle. | [StartMedicalScribeJob API](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartMedicalScribeJob.html) |
| AWS CLI and SDK | Inspect the request and response for `get-medical-scribe-job`. Compare service state and identifiers with those expected in the worked example. | [CLI get-medical-scribe-job](https://docs.aws.amazon.com/cli/latest/reference/transcribe/get-medical-scribe-job.html) · [Boto3 transcribe](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/transcribe.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [StartMedicalScribeJob API](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartMedicalScribeJob.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign ownership for recording permission, data access, retention and review. Protect audio, transcript and draft artifacts and use only invented conversation data in training materials. [Transcribe security](https://docs.aws.amazon.com/transcribe/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify the audio, transcript and note artifacts. |
| 2 | Work through the example | Trace and correct one unsupported sentence. |
| 3 | Check operational evidence | Describe review responsibilities and a safe fallback on job failure. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/transcribe/latest/dg/health-scribe.html) for service boundaries and terminology.
- [Transcript and draft documentation](https://docs.aws.amazon.com/transcribe/latest/dg/health-scribe-insights.html) for the first design decision.
- [Job status and input scope](https://docs.aws.amazon.com/transcribe/latest/dg/health-scribe-job.html) for a workflow or operating concern to review next.
