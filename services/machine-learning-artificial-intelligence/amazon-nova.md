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
| [Speech-to-speech with Nova 2 Sonic](https://docs.aws.amazon.com/nova/latest/nova2-userguide/what-is-nova-2.html) | Compare a bidirectional audio conversation with a text-only request. In a voice design, review interruption behavior, response timing, and the product facts the model is allowed to use. |
| [Multimodal embeddings](https://docs.aws.amazon.com/nova/latest/nova2-userguide/embeddings.html) | Use embeddings to represent supported media or text for retrieval. Keep the embedding version and index configuration aligned between documents and queries. Evaluate retrieval relevance on known pairs. |
| [Image and video generation](https://docs.aws.amazon.com/nova/latest/userguide/video-generation.html) | Choose a dedicated generation model when the output is media. Compare draft review, generation time, and provenance requirements with the baseline text workflow. |
| [Endpoint and model availability](https://docs.aws.amazon.com/bedrock/latest/userguide/models-endpoint-availability.html) | Check the specific model ID and permitted deployment route. If a workload uses an inference profile, review the allowed geographic scope and compare measurements across the intended route. |

### Compare two Nova configurations for product copy

**Design exercise** using fictional inputs.

A fictional stationery catalog needs a plain-text title and a short description grounded in an approved product record. Some records include a synthetic product image.

Evaluate text-only and supported multimodal inputs independently. Require the description to use the supplied facts. Reserve image generation or speech models for separate tasks.

More modalities can improve a suitable task and add input handling, privacy and output review. Measure format and factual consistency before choosing the larger input path.

A supported configuration describes the fictional blue notebook without asserting an unsupported paper count. Missing information stays unspecified.

| Fictional catalog requirement | Model capability to evaluate | Acceptance check |
| --- | --- | --- |
| Write a notebook description from product fields. | Text inference. | The description contains only supplied attributes. |
| Locate catalog images matching a text description. | Multimodal embeddings and retrieval. | The matching notebook ranks above an unrelated item. |
| Read an approved pickup message in a conversational assistant. | Speech input and output. | Handle a spoken interruption without inventing a pickup status. |
| Draft a short product animation. | Supported video generation. | A human verifies the visual content and how it will be used. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Chosen model rejects an image | Check the exact model ID and input modalities, message format and size limits. Review regional availability before changing the application contract. | [AWS guidance](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html) |
| Search quality changes after an embedding upgrade | Compare the model ID and index used for the query and stored records. Evaluate known matches before promoting the replacement index. | [AWS guidance](https://docs.aws.amazon.com/nova/latest/nova2-userguide/embeddings.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

Model capabilities and availability change across releases. Use current model IDs and limitations to interpret the examples.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Nova Multimodal Models \| Amazon Web Services](https://www.youtube.com/watch?v=JBlRpDGc6Zk) | Amazon Web Services | 2025-01 | Compare image and text input at the model-family level. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Meet Amazon Nova Premier \| Amazon Web Services](https://www.youtube.com/watch?v=bUFKip3qHuM) | Amazon Web Services | 2025-04 | Review this example of a previous Nova model and check current supported models. |
| [Introducing Amazon Nova 2 Sonic \| Amazon Web Services](https://www.youtube.com/watch?v=pO2rZ6MoN1Y) | Amazon Web Services | 2025-12 | Compare speech-to-speech interaction, interruptions and response timing. |
| [Nova Multimodal Embeddings Session \| AWS Show and Tell - Generative AI](https://www.youtube.com/watch?v=zgd86PW6a1I) | AWS Events | 2025-11 | Follow a multimodal embedding workflow and compare it with text generation. |
| [Amazon Nova Creative Models \| Amazon Web Services](https://www.youtube.com/watch?v=lgB5sXJytec) | Amazon Web Services | 2025-03 | Distinguish image and video generation with the Nova creative models. |
| [Introducing Amazon Nova 2 Reasoning Models \| Amazon Web Services](https://www.youtube.com/watch?v=zHLHvBEeRMU) | Amazon Web Services | 2025-12 | Review the reasoning use cases in the Nova 2 model family. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - Nova 2: Enterprise intelligence optimized for the real world (AIM3342)](https://www.youtube.com/watch?v=6T7HkQ5OsKg) | AWS Events | 2025-12 | Review Nova 2 design choices for enterprise workloads. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version model IDs and selection rules alongside prompt and response tests. Review whether a streaming, batch or on-demand interface fits each tested model. | [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign owners for input and output review. Limit media and prompt retention and review generated factual claims, rights and intended reuse before publication. [Nova responsible AI](https://docs.aws.amazon.com/nova/latest/userguide/responsible-use.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map the sample task to a suitable modality. |
| 2 | Work through the example | Compare supported model IDs and test outcomes. |
| 3 | Check operational evidence | Write a fallback for missing facts or incompatible media. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/nova/latest/userguide/what-is-nova.html) for service boundaries and terminology.
- [Nova 2 model families](https://aws.amazon.com/about-aws/whats-new/2025/12/nova-2-foundation-models-amazon-bedrock/) for the first design decision.
- [Current Nova 2 developer guide](https://docs.aws.amazon.com/nova/latest/nova2-userguide/what-is-nova-2.html) for a workflow or operating concern to review next.
