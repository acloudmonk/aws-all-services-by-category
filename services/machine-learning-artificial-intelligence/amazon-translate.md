# Amazon Translate

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Transcribe](amazon-transcribe.md) · [Amazon Polly](amazon-polly.md)

Amazon Translate translates supported language pairs synchronously or in batch. Treat terminology, formatting and approved language review as part of the workflow. Choose translation mode and terminology controls and verify formatting and meaning in a human-reviewed sample. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/translate/latest/dg/what-is.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/translate/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/translate/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/translate/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/translate-service.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/translate/latest/dg/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Real-time and batch translation](https://docs.aws.amazon.com/translate/latest/dg/async-start.html) | Choose synchronous translation for short interactive text and review asynchronous jobs for supported files and longer workloads. Validate file types and application formatting needs. |
| [Custom terminology and parallel data](https://docs.aws.amazon.com/translate/latest/dg/using-ct.html) | Use a reviewed terminology list for approved names and phrases. Consider Active Custom Translation for supported batch workflows that require style examples, with separate evaluation. |

### Translate a fictional help article

**Design exercise** using fictional inputs.

A support team is localizing a synthetic page from English to Spanish. It contains a fictional product name, a placeholder and one neutral help message.

Keep the brand name and placeholder stable, apply an approved terminology entry where supported, and compare sample output with a bilingual review and a formatting check.

Machine translation speeds initial translation and may mishandle idioms or specialized names. Human review adds time and can prevent incorrect published steps.

The reviewed output preserves the placeholder and product spelling. A fixture with a missing placeholder is rejected before publication.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Glossary entry is ignored | Check source and target languages, terminology version, case or token matching, and whether the selected API and mode support that feature. [AWS guidance](https://docs.aws.amazon.com/translate/latest/dg/using-ct.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Episode 2a: Real-time Translation with Amazon Translate \| Amazon Web Services](https://www.youtube.com/watch?v=o7o5v01OOQM) | Amazon Web Services | See a real-time text translation request and response. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Episode 3: How to Customize your Translation Output with Amazon Translate \| Amazon Web Services](https://www.youtube.com/watch?v=DPmu8T9D4Ow) | Amazon Web Services | Compare customization options for translated text. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Episode 2b: Batch translation of documents with Amazon Translate \| Amazon Web Services](https://www.youtube.com/watch?v=qmrFzg5k-VY) | Amazon Web Services | Follow the document batch job and locate its output. |
| [Amazon Translate Tutorial \| Easy Language Translation with AWS (Step-by-Step Demo)](https://www.youtube.com/watch?v=WuSu7IGxrpY) | KnoDAX | Follow an independent introduction to configuring a language pair. |

## DevOps and infrastructure as code

Version the glossary, language pair, formatting fixtures and publish criteria. Keep consistent ownership for edits and rollback. [ImportTerminology API](https://docs.aws.amazon.com/translate/latest/APIReference/API_ImportTerminology.html)

## Security and enterprise architecture

Limit who can submit documents and access output. Review data sensitivity, approved locales and text retention with content owners. [Translate security](https://docs.aws.amazon.com/translate/latest/dg/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Pick a translation mode for chat and documents. |
| 2 | Define a terminology and placeholder test. |
| 3 | Review a localization change before publishing. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/translate/latest/dg/what-is.html) for service boundaries and terminology.
- [Real-time and batch translation](https://docs.aws.amazon.com/translate/latest/dg/async-start.html) for the first design decision.
- [Custom terminology and parallel data](https://docs.aws.amazon.com/translate/latest/dg/using-ct.html) for a workflow or operating concern to review next.
