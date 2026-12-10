# Amazon Transcribe

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Polly](amazon-polly.md) · [Amazon Translate](amazon-translate.md) · [AWS HealthScribe](aws-healthscribe.md)

Amazon Transcribe turns supported recorded or streamed audio into text. Applications own how partial results, domain terms, and reviewed transcripts are used. Choose batch or streaming transcription and validate domain terms, timestamps, and downstream text handling. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/transcribe/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/transcribe/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/transcribe/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/transcribe.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/transcribe/latest/dg/how-it-works.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Batch and streaming transcription](https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html) | Choose the output deadline, codec, sample rate, and language settings. Distinguish partial streaming segments from completed segments before persisting final captions. |
| [Custom vocabularies and content handling](https://docs.aws.amazon.com/transcribe/latest/dg/custom-vocabulary.html) | Test the pronunciation and transcription of uncommon approved terms. Verify language and feature support, and handle possible redaction misses under a separate review rule. |
| [Content redaction](https://docs.aws.amazon.com/transcribe/latest/dg/pii-redaction.html) | Check mode and language coverage and verify redaction results before sharing text or audio. Redacted text still needs a separate sharing review. |
| [Partial-result stabilization](https://docs.aws.amazon.com/transcribe/latest/dg/streaming-partial-results.html) | Use a provisional view for live partial results and commit the finalized segment to the archive. Stabilization can reduce visible changes before completion. Compare the latency and accuracy trade-off on the same audio. |
| [Channels and speaker labels](https://docs.aws.amazon.com/transcribe/latest/dg/channel-id.html) | Use channel identification when the recording stores speakers on separate channels. Compare [diarization](https://docs.aws.amazon.com/transcribe/latest/dg/diarization.html) for supported recordings with mixed speakers. Assess attribution separately from word accuracy. |
| [Caption formats and timing](https://docs.aws.amazon.com/transcribe/latest/dg/subtitles.html) | Check whether the selected mode and output support SRT or WebVTT. Validate segment times, readable cue length, and how caption changes are released. |

### Evaluate captions for a fictional assembly demo

**Design exercise** using fictional inputs.

A mock recording names a tool “Arc Seven” three times. A streaming mock supplies two partial alternatives followed by a final text segment.

Commit only complete segments for the archive. Keep timeline and language settings with the test. Compare the base transcription against a version using a reviewed custom vocabulary.

Live partial text improves responsiveness and can change before a segment is final. A recording-based transcript can be reviewed later and has different latency expectations.

Only the final snapshot is archived for the segment. The sample measures whether all three mentions of the synthetic product name match the reviewed spelling.

| Segment stage | Mock text | Learner action |
| --- | --- | --- |
| First partial | “Use the arc” | Display provisionally in the current cue. |
| Revised partial | “Use the Arc Seven” | Replace the provisional cue. |
| Completed segment | “Use the Arc Seven.” | Store one final cue with its timing. |

Compare the final segment with its reference transcript. Then run a separate exercise with overlapping synthetic speakers. Channel labels have meaning only when the recorded channel mapping is known. Compare that mapping with the text a reviewer attributed to each speaker.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Caption timeline drifts or repeats | Review sample rate and encoding, segment timing and merge behavior. Check whether partial segments were appended as complete results. | [AWS guidance](https://docs.aws.amazon.com/transcribe/latest/dg/streaming-partial-results.html) |
| Speaker labels appear to swap | Check whether the source contains separate channels or a mixed recording. Verify the configured channel or speaker option against a known two-speaker segment. | [AWS guidance](https://docs.aws.amazon.com/transcribe/latest/dg/channel-id.html) |
| A readable transcript yields poor captions | Check final segment timing, cue length and expected subtitle format before adjusting recognition settings. | [AWS guidance](https://docs.aws.amazon.com/transcribe/latest/dg/subtitles.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Transcribe Tutorial: Convert Speech to Text Step by Step (AWS)](https://www.youtube.com/watch?v=Z7XhNUMaK8c) | Primus Learning  | 2025-01 | Follow a recorded-audio transcription workflow from upload to output. |
| [Getting Started with Amazon Transcribe \| Amazon Web Services](https://www.youtube.com/watch?v=NRlNQ9Szpzg) | Amazon Web Services | 2023-10 | Use the AWS walkthrough for core service settings and workflow terminology. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Transcribe video snacks: Using custom vocabulary \| Amazon Web Services](https://www.youtube.com/watch?v=oBgSJ7bsP2U) | Amazon Web Services | 2021-08 | Work through preparing and applying a custom vocabulary. |
| [Amazon Transcribe video snacks: Use content redaction to identify & redact PII \| Amazon Web Services](https://www.youtube.com/watch?v=4H8dQoeLkyM) | Amazon Web Services | 2021-10 | Review Transcribe's content redaction workflow and what to check before sharing output. |
| [Amazon Transcribe Video Snacks: Creating Video Subtitles Without Writing Any Code](https://www.youtube.com/watch?v=PZdfXGggcH4) | Amazon Web Services | 2022-04 | Follow subtitle output and check SRT or WebVTT timing. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Convert Speech to Text with Amazon Transcribe \| Step by Step Tutorial](https://www.youtube.com/watch?v=WS4UXwA5l40) | Be A Better Dev | 2022-11 | Use an independent end-to-end walkthrough to locate the result artifacts. |
| [Live translated streaming of a Pexip Infinity video conference - part 2](https://www.youtube.com/watch?v=iPy5IPeOYc8) | Matthieu LIENART | 2020-01 | Trace Transcribe and Translate in a historical live captioning architecture. Check present-day interface details in the streaming guide. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version vocabulary, audio config and output schema. Keep source and output identities linked so jobs can replay without overwriting a reviewed transcript. | [StartTranscriptionJob API](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) |
| AWS CLI and SDK | Inspect the request and response for `get-transcription-job`. Compare service state and identifiers with those expected in the worked example. | [CLI get-transcription-job](https://docs.aws.amazon.com/cli/latest/reference/transcribe/get-transcription-job.html) · [Boto3 transcribe](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/transcribe.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [StartTranscriptionJob API](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Document permitted recording use, access to audio and transcripts, retention, and human review. Use separate test and approved publication data. [Transcribe security](https://docs.aws.amazon.com/transcribe/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Match two audio workloads to the appropriate mode. |
| 2 | Work through the example | Trace one partial through its final segment. |
| 3 | Check operational evidence | Evaluate one domain term and one difficult audio fixture. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html) for service boundaries and terminology.
- [Batch and streaming transcription](https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html) for the first design decision.
- [Content redaction](https://docs.aws.amazon.com/transcribe/latest/dg/pii-redaction.html) for a workflow or operating concern to review next.
