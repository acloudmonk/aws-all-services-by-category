# Amazon Nova

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Bedrock](amazon-bedrock.md) · [Amazon Nova Act](amazon-nova-act.md)

Nova includes Amazon foundation models with different modalities and deployment options. Confirm supported model and route in the current AWS guide. Pick a model family by modality, task and measured behavior while managing version and inference trade-offs. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html) | Read the core service model and supported workflows. |
| [Official model overview](https://aws.amazon.com/nova/) | Check the AWS product and model family information. |
| [Pricing](https://aws.amazon.com/nova/pricing/) | Review billing units and related charges. |
| [Bedrock API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/Welcome.html) | Review runtime operations for supported Nova models. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/bedrock.html) | Check regional connectivity and service limits. |
| [Getting started](https://aws.amazon.com/nova/getstarted/) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Nova 2 model families](https://aws.amazon.com/about-aws/whats-new/2025/12/nova-2-foundation-models-amazon-bedrock/) | Compare supported text, speech and embedding workloads using the current model documentation. Check whether a release supports the input format, response, and Region you need. |
| [Bedrock model selection and invocation](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html) | Check model IDs, modalities and supported inference methods. Keep model and test input version in the evaluation evidence. |
| [Current Nova 2 developer guide](https://docs.aws.amazon.com/nova/latest/nova2-userguide/what-is-nova-2.html) | Distinguish current model families and their supported use cases from the earlier Nova generations shown in recordings. |

### Compare two Nova configurations for product copy

**Design exercise** using fictional inputs.

A fictional stationery catalog needs a plain-text title and a short description grounded in an approved product record. Some records include a synthetic product image.

Evaluate text-only and supported multimodal inputs independently. Require the description to use the supplied facts. Reserve image generation or speech models for separate tasks.

More modalities can improve a suitable task and add input handling, privacy and output review. Measure format and factual consistency before choosing the larger input path.

A supported configuration describes the fictional blue notebook without asserting an unsupported paper count. Missing information stays unspecified.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Chosen model rejects an image | Check the exact model ID and input modalities, message format and size limits. Review regional availability before changing the application contract. [AWS guidance](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

Model capabilities and availability change across releases. Use current model IDs and limitations to interpret the examples.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Nova Multimodal Models \| Amazon Web Services](https://www.youtube.com/watch?v=JBlRpDGc6Zk) | Amazon Web Services | Compare image and text input at the model-family level. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Meet Amazon Nova Premier \| Amazon Web Services](https://www.youtube.com/watch?v=bUFKip3qHuM) | Amazon Web Services | Review this example of a previous Nova model and check current supported models. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS re:Invent 2025 - Nova 2: Enterprise intelligence optimized for the real world (AIM3342)](https://www.youtube.com/watch?v=6T7HkQ5OsKg) | AWS Events | Review Nova 2 design choices for enterprise workloads. |

## DevOps and infrastructure as code

Version model IDs and selection rules alongside prompt and response tests. Review whether a streaming, batch or on-demand interface fits each tested model. [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html)

## Security and enterprise architecture

Assign owners for input and output review. Limit media and prompt retention and review generated factual claims, rights and intended reuse before publication. [Nova responsible AI](https://docs.aws.amazon.com/nova/latest/userguide/responsible-use.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Map the sample task to a suitable modality. |
| 2 | Compare supported model IDs and test outcomes. |
| 3 | Write a fallback for missing facts or incompatible media. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html) for service boundaries and terminology.
- [Nova 2 model families](https://aws.amazon.com/about-aws/whats-new/2025/12/nova-2-foundation-models-amazon-bedrock/) for the first design decision.
- [Current Nova 2 developer guide](https://docs.aws.amazon.com/nova/latest/nova2-userguide/what-is-nova-2.html) for a workflow or operating concern to review next.
