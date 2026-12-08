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

### Evaluate captions for a fictional assembly demo

**Design exercise** using fictional inputs.

A mock recording names a tool “Arc Seven” three times. A streaming mock supplies two partial alternatives followed by a final text segment.

Commit only complete segments for the archive. Keep timeline and language settings with the test. Compare the base transcription against a version using a reviewed custom vocabulary.

Live partial text improves responsiveness and can change before a segment is final. A recording-based transcript can be reviewed later and has different latency expectations.

Only the final snapshot is archived for the segment. The sample measures whether all three mentions of the synthetic product name match the reviewed spelling.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Caption timeline drifts or repeats | Review sample rate and encoding, segment timing and merge behavior. Check whether partial segments were appended as complete results. [AWS guidance](https://docs.aws.amazon.com/transcribe/latest/dg/streaming-partial-results.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Transcribe Tutorial: Convert Speech to Text Step by Step (AWS)](https://www.youtube.com/watch?v=Z7XhNUMaK8c) | Primus Learning | Follow a recorded-audio transcription workflow from upload to output. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Transcribe video snacks: Using custom vocabulary \| Amazon Web Services](https://www.youtube.com/watch?v=oBgSJ7bsP2U) | Amazon Web Services | Work through preparing and applying a custom vocabulary. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Convert Speech to Text with Amazon Transcribe \| Step by Step Tutorial](https://www.youtube.com/watch?v=WS4UXwA5l40) | Be A Better Dev | Use an independent end-to-end walkthrough to locate the result artifacts. |

## DevOps and infrastructure as code

Version vocabulary, audio config and output schema. Keep source and output identities linked so jobs can replay without overwriting a reviewed transcript. [StartTranscriptionJob API](https://docs.aws.amazon.com/transcribe/latest/APIReference/API_StartTranscriptionJob.html)

## Security and enterprise architecture

Document permitted recording use, access to audio and transcripts, retention, and human review. Use separate test and approved publication data. [Transcribe security](https://docs.aws.amazon.com/transcribe/latest/dg/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Match two audio workloads to the appropriate mode. |
| 2 | Trace one partial through its final segment. |
| 3 | Evaluate one domain term and one difficult audio fixture. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html) for service boundaries and terminology.
- [Batch and streaming transcription](https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html) for the first design decision.
- [Content redaction](https://docs.aws.amazon.com/transcribe/latest/dg/pii-redaction.html) for a workflow or operating concern to review next.
