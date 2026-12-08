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

| Symptom | First checks |
| --- | --- |
| Pronunciation changes after deployment | Review voice, engine, locale, SSML support and applied lexicon version. Replay the smallest fictional phrase under both configurations. [AWS guidance](https://docs.aws.amazon.com/polly/latest/dg/ssml.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Polly Overview and Demo: Convert Text to Speech with AWS \| AWS For Everyone](https://www.youtube.com/watch?v=6vi6qq35RR4) | Sahil Mahajan | Identify basic voice, language and generated audio choices. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Polly Tutorial \| Convert Text to Speech with Lexicons & SSML \| AWS Text-to-Speech Demo](https://www.youtube.com/watch?v=oYoTGEheP4U) | KnoDAX | Compare SSML and lexicon controls from an independent walkthrough. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS re:Invent 2016: NEW LAUNCH! Introducing Amazon Polly (MAC204)](https://www.youtube.com/watch?v=zjMqimHis3U) | Amazon Web Services | Use the historical launch session to review the original synthesis workflow. |

## DevOps and infrastructure as code

Version text, voice, locale and lexicon. Include all audio and timing settings in a cache key, and retain the test phrase with the release. [SynthesizeSpeech API](https://docs.aws.amazon.com/polly/latest/APIReference/API_SynthesizeSpeech.html)

## Security and enterprise architecture

Review user-facing voice, accessibility, and intended reuse. Restrict synthesis roles and protect generated audio that contains sensitive input. [Polly service card](https://docs.aws.amazon.com/ai/responsible-ai/amazon-polly/overview.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Select an eligible voice and output format. |
| 2 | Specify one pronunciation and pause check. |
| 3 | Trace stale audio to voice, text or cache state. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/polly/latest/dg/what-is.html) for service boundaries and terminology.
- [Voices, languages and engines](https://docs.aws.amazon.com/polly/latest/dg/voicelist.html) for the first design decision.
- [SSML, lexicons and timing](https://docs.aws.amazon.com/polly/latest/dg/ssml.html) for a workflow or operating concern to review next.
