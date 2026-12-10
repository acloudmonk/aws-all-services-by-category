# Amazon Bedrock

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Nova](amazon-nova.md) · [Amazon Bedrock AgentCore](amazon-bedrock-agentcore.md) · [Amazon SageMaker AI](amazon-sagemaker-ai.md)

Amazon Bedrock provides managed inference and application-building features for foundation models. A production path also needs evaluation, data access, and operational controls. Build and evaluate a managed foundation-model application with explicit source, quality, and cost controls. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/bedrock/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/bedrock/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/bedrock.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/bedrock/latest/userguide/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Converse and ConverseStream](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) | Use a common message shape with supported models. Verify response and tool capabilities per model. Measure first-token latency separately from total latency when streaming. |
| [Knowledge Bases retrieval](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html) | Review source formats, chunking, embedding and retrieval choices. Inspect passage relevance and source freshness before changing the generation prompt. |
| [Model evaluation](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html) | Compare candidate models on the same fixed questions. Score source attribution, abstention and correctness separately. Include model version, throughput and measured cost in the comparison. |
| [Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html) | Decide which inputs and outputs to assess. Record what happens when a request or response is blocked. Keep access checks and review of quoted source material in the application design. |
| [Model invocation logging](https://docs.aws.amazon.com/bedrock/latest/userguide/model-invocation-logging.html) | Choose a logging policy before enabling capture. Treat prompts and responses as potentially sensitive data, and establish controls for retention and access. |
| [Agent architecture and Agents Classic maintenance](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html) | Agents Classic is in maintenance and closed to new customers. Read the migration guidance before relying on older agent tutorials. The AgentCore lesson covers a separate runtime and tool architecture. |

### Answer questions from an approved checkout handbook

**Design exercise** using fictional inputs.

A support team needs short policy answers grounded in a fictional handbook. It also needs an explicit answer when the handbook has no evidence. Use two short passages and four test questions.

Evaluate retrieval and generation separately. Keep the question, allowed source group, expected evidence ID, answer class and reviewed model configuration together. Give a blocked or unsupported answer its own outcome.

A smaller context can reduce token use and remove key evidence. A larger context can increase cost and surface overlapping instructions. Choose the smallest source set that covers the approved test cases.

Use these two current passages from the fictional handbook. Passage `returns-04` allows standard returns within 30 calendar days. Passage `pickup-02` directs a shopper to the pickup kiosk after the ready notification. The handbook contains no international-shipment policy.

| Test question | Expected outcome | Evidence |
| --- | --- | --- |
| How long is the standard return window? | Grounded answer of 30 calendar days. | `returns-04` |
| Where do I go after the pickup notification? | Grounded answer pointing to the pickup kiosk. | `pickup-02` |
| Can I return it? | Ask for more context about the item or order. | No unconditional approval. |
| How long does international shipping take? | Say the provided handbook has no answer. | No matching evidence. |

Count an evidence check as passed only when the answer's specific claim is supported by the quoted passage. A source label on an unrelated claim does not count. Track abstentions and clarifications separately from supported answers.

The reference fixture expects two grounded answers, one clarification and one abstention. Changing a prompt should preserve the expected source attribution and the two fallback outcomes.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Answer cites a page that does not support the claim | Inspect the retrieved passage, source version and filters. Compare the evidence text with the answer before changing temperature or model size. | [AWS guidance](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve.html) |
| Response latency or usage jumps | Separate model invocation time from retrieval and retries. Compare prompt tokens, result tokens, model and Region on the same question set. | [AWS guidance](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

Some older agent walkthroughs use Bedrock Agents Classic. Verify availability and use the AgentCore guide for a current architecture option.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with Amazon Bedrock](https://aws.amazon.com/video/watch/6ff4cd6fa97/) | Amazon Web Services | 2024-11 | Connect model choice, inference and the collection of application features. |
| [Amazon Bedrock for Beginners – From First Prompt to AI Agent (Full Tutorial)](https://www.youtube.com/watch?v=FAgmR9VV0GQ) | AWS Developers | 2026-04 | Follow the introductory prompt and model workflow. Check the current architecture guidance before using the agent portion. |

### Inference, optimization, and cost

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Bedrock Converse API Tutorial \| Build an AI Chatbot with Python & AWS](https://www.youtube.com/watch?v=hU87RNlXfVI) | Tech Guruji: AI & DevOps | Unknown | Follow a simple message-based invocation and model configuration. |
| [Amazon Bedrock Prompt Optimization Demo \| Amazon Web Services](https://www.youtube.com/watch?v=WlD2i6gT9Js) | Amazon Web Services | 2025-04 | Review how prompt optimization changes inputs and what needs regression testing. |
| [Amazon Bedrock: Cross-Region Inference, Endpoints & Model Selection (Video-5)](https://www.youtube.com/watch?v=2rrlAUuUgYM) | kodEdge | 2026-09 | Compare model selection with endpoint and cross-Region deployment options. |
| [AWS re:Invent 2025 - Balance cost, performance & reliability for AI at enterprise scale (AIM3304)](https://www.youtube.com/watch?v=Lwvv8Q33eeE) | AWS Events | 2025-12 | Compare how throughput and reliability constraints change an enterprise inference design. |
| [Amazon Bedrock에서 Prompt Caching 활용해보기](https://www.youtube.com/watch?v=LDj1XT562jU) | Amazon Web Services Korea | 2025-06 | See prompt caching configuration and usage in an AWS Korean-language demo. |

### Knowledge Bases and retrieval

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2024 - Build scalable RAG applications using Amazon Bedrock Knowledge Bases (AIM305)](https://www.youtube.com/watch?v=jSlNfr8Uuco) | AWS Events | 2024-12 | Trace the scaling considerations of a document-based RAG application. |
| [Demo: Amazon Bedrock Knowledge Bases - Structured Data Retrieval \| Amazon Web Services](https://www.youtube.com/watch?v=2Wd6Ig0mDe4) | Amazon Web Services | 2025-04 | Compare structured source retrieval with retrieval over document passages. |

### Evaluation and observability

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Model Evaluation in Amazon Bedrock to compare & choose the right FMs \| Amazon Web Services](https://www.youtube.com/watch?v=vyppgNFzhvM) | Amazon Web Services | 2024-04 | Compare model outputs on a consistent evaluation task. |
| [NEW DEMO - Amazon Bedrock Guardrails \| Amazon Web Services](https://www.youtube.com/watch?v=srQxO_o9KgM) | Amazon Web Services | 2024-07 | Follow a guardrail demonstration and locate the configuration for blocked input and output. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Bedrock Prompt Flows Demo](https://aws.amazon.com/video/watch/f555df58129/) | Amazon Web Services | 2024-11 | Review how prompt and routing steps compose a multi-step workflow. |

### Additional walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Bedrock RAG Evaluation ( LLM as a Judge ) \| Step-by-Step Guide](https://www.youtube.com/watch?v=HI5b0g_mELA) | Data Science Basics \| AI | Unknown | Compare evaluation cases and scoring for generated answers. Review how to distinguish poor retrieval from an unsupported answer. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review execution role, embedding model, and vector storage together. Use a versioned evaluation set before switching a knowledge source or model. | [AWS::Bedrock::KnowledgeBase](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bedrock-knowledgebase.html) |
| Terraform AWS provider | Review source data, role, vector store and isolation. Keep evaluation and approval separate from deployment of the knowledge base. | [Terraform bedrockagent_knowledge_base](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/bedrockagent_knowledge_base) |
| AWS CLI and SDK | Read the knowledge-base status and configuration. Check the ingestion job and retrieval evidence separately before judging generated answers. | [CLI get-knowledge-base](https://docs.aws.amazon.com/cli/latest/reference/bedrock-agent/get-knowledge-base.html) · [Boto3 bedrock-agent](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/bedrock-agent.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS::Bedrock::KnowledgeBase](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bedrock-knowledgebase.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign owners for model access, retrieval source scope, guardrail changes, metrics and approved logging. Give application calls a restricted IAM identity and apply access rules when gathering source evidence. [Security in Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify a supported text model and explain what the application owns. |
| 2 | Work through the example | Label the expected outcome and evidence for each test question. |
| 3 | Check operational evidence | Review a model or retrieval change against accuracy, cost, latency, and blocked-output behavior. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) for service boundaries and terminology.
- [Converse and ConverseStream](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) for the first design decision.
- [Agent architecture and Agents Classic maintenance](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-classic-maintenance-mode.html) for a workflow or operating concern to review next.
