# Amazon Polly

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Lex](amazon-lex.md) · [Amazon Transcribe](amazon-transcribe.md)

Amazon Polly turns text into speech. Confirm voice, engine, language and synthesis mode support for the output the application needs. Choose speech synthesis settings and evaluate pronunciation, timing and output storage. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/polly/latest/dg/what-is.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/polly/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/polly/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/polly/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/pol.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/polly/latest/dg/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Voices, languages and engines](https://docs.aws.amazon.com/polly/latest/dg/voicelist.html) | Review which features are supported by the selected voice and engine. Compare output format, request length, latency and language requirements. |
| [SSML, lexicons and timing](https://docs.aws.amazon.com/polly/latest/dg/ssml.html) | Use supported tags or lexicons for pauses and pronunciation. For timed captions or word highlights, review speech marks and keep their configuration aligned with audio generation. |

### Design a spoken fictional pickup announcement

**Design exercise** using fictional inputs.

A mocked pickup kiosk needs one short audio clip for a fictional order token. A review example includes hyphenated characters and a place name with unusual pronunciation.

Choose a compatible voice and language. Keep the order token fictional and design a pronunciation test for the place name. If word timing matters, request compatible speech marks under the same settings as the audio.

Reusable clips avoid repeated synthesis and need version and cache invalidation when wording, voice or lexicons change. On-demand synthesis supports variable text and incurs latency.

The expected test outcome is a correctly spoken place name with a pause before the token. A voice change invalidates older cached audio and timing data.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Pronunciation changes after deployment | Review voice, engine, locale, SSML support and applied lexicon version. Replay the smallest fictional phrase under both configurations. | [AWS guidance](https://docs.aws.amazon.com/polly/latest/dg/ssml.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Polly Overview and Demo: Convert Text to Speech with AWS \| AWS For Everyone](https://www.youtube.com/watch?v=6vi6qq35RR4) | Sahil Mahajan | 2024-10 | Identify basic voice, language and generated audio choices. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Polly Tutorial \| Convert Text to Speech with Lexicons & SSML \| AWS Text-to-Speech Demo](https://www.youtube.com/watch?v=oYoTGEheP4U) | KnoDAX | 2025-04 | Compare SSML and lexicon controls from an independent walkthrough. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2016: NEW LAUNCH! Introducing Amazon Polly (MAC204)](https://www.youtube.com/watch?v=zjMqimHis3U) | Amazon Web Services | 2016-12 | Use the historical launch session to review the original synthesis workflow. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version text, voice, locale and lexicon. Include all audio and timing settings in a cache key, and retain the test phrase with the release. | [SynthesizeSpeech API](https://docs.aws.amazon.com/polly/latest/APIReference/API_SynthesizeSpeech.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-voices`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-voices](https://docs.aws.amazon.com/cli/latest/reference/polly/describe-voices.html) · [Boto3 polly](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/polly.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [SynthesizeSpeech API](https://docs.aws.amazon.com/polly/latest/APIReference/API_SynthesizeSpeech.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Review user-facing voice, accessibility, and intended reuse. Restrict synthesis roles and protect generated audio that contains sensitive input. [Polly service card](https://docs.aws.amazon.com/ai/responsible-ai/amazon-polly/overview.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Select an eligible voice and output format. |
| 2 | Work through the example | Specify one pronunciation and pause check. |
| 3 | Check operational evidence | Trace stale audio to voice, text or cache state. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/polly/latest/dg/what-is.html) for service boundaries and terminology.
- [Voices, languages and engines](https://docs.aws.amazon.com/polly/latest/dg/voicelist.html) for the first design decision.
- [SSML, lexicons and timing](https://docs.aws.amazon.com/polly/latest/dg/ssml.html) for a workflow or operating concern to review next.
