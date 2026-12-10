# Amazon Augmented AI (A2I)

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Textract](amazon-textract.md) · [Amazon SageMaker AI](amazon-sagemaker-ai.md)

A2I is a SageMaker AI human review service in maintenance. A flow definition connects a workload to reviewers with a configured task interface and an output location. Design a human review workflow that routes uncertain predictions and captures reviewer evidence. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html) | Read the core service model and supported workflows. |
| [AWS feature overview](https://aws.amazon.com/augmented-ai/features/) | Compare built-in and custom task types and supported workforce options. |
| [Pricing](https://aws.amazon.com/augmented-ai/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-api-references.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/a2i.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Flow definitions and task UI](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-getting-started-core-components.html) | Trace the worker pool, task template, input fields and output location. Give reviewers the context to resolve uncertainty with minimal exposure to input records. |
| [Human review activation](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-create-flow-definition.html) | Compare task activation for built-in integrations with explicit decisions made by a custom application. Define thresholds and sampling against observed error rates. |
| [Availability](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html) | Read AWS's restriction on onboarding new customers. Use the exercise to understand an existing workflow and compare a replacement review process. |

### Route uncertain receipt fields to review

**Design exercise** using fictional inputs.

A fictional receipt parser returns confidence 0.98 for receipt R1 and 0.72 for R2. The queue has capacity for one review. The proposed local cutoff is 0.85.

Route R2 to a private reviewer. Hold downstream use until the review label and result identity are recorded. Preserve the original extraction separately from the corrected value.

A higher confidence cutoff increases the queue load and can catch more mistakes. Sample a small set of high-confidence records in a real evaluation to check for systematically missed errors.

| Receipt | Confidence | Expected routing |
| --- | ---: | --- |
| R1 | 0.98 | Automatic path under the exercise rule. |
| R2 | 0.72 | One private review task. |
| R2 retry | 0.72 | Reconcile the existing task using the receipt ID and source version. |

R1 proceeds under the sample rule. R2 starts one review even if a retry sees the same receipt and source version. The ledger distinguishes the reviewed result from the raw prediction.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A needed review never gets created | Check the application's routing condition, enabled workflow, expected task type and existing loop ID before changing confidence thresholds. | [AWS guidance](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-start-human-loop.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

The recordings show existing-customer workflows and use older console views. Use the service availability notice and official custom task design when comparing a replacement.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Augmented AI Overview and Demo: Combine Machine Learning with Human Review \| AWS For Everyone](https://www.youtube.com/watch?v=tdQPMdkXul4) | Sahil Mahajan | 2024-11 | See how the application connects a prediction to a human review task. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Human-in-the-Loop: Amazon Augmented AI (A2I)](https://www.youtube.com/watch?v=nX6xjptt4WI) | Cloud Explainers | 2026-02 | Follow a historical A2I demo and compare the worker and application responsibilities. |

The videos cover a historical service walkthrough and the human review loop. For custom routing and results, use the official [custom task guide](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-task-types-custom.html) and [human loop results guide](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-monitor-humanloop-results.html).

### Additional walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is Amazon Augmented AI?](https://www.youtube.com/watch?v=nMvJzJlhqws) | Amazon Web Services | 2020-11 | Compare model output, confidence criteria and human review in the historical A2I design. Consult the current AWS guide for supported workflows. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version task fields, activation conditions and result contracts. Use a stable application key for one review per source revision and explicitly track completed loops. | [Flow definition API](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateFlowDefinition.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Flow definition API](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_CreateFlowDefinition.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign ownership for reviewer access, queue age, escalation and output retention. Review the scope of task data and private workforce access before presenting confidential documents. [Human review workforce](https://docs.aws.amazon.com/sagemaker/latest/dg/sms-workforce-private.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify which part of the loop is automated. |
| 2 | Work through the example | Walk the two receipts through routing and review. |
| 3 | Check operational evidence | Review how the application finds and applies one result after retry. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html) for service boundaries and terminology.
- [Flow definitions and task UI](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-getting-started-core-components.html) for the first design decision.
- [Availability](https://docs.aws.amazon.com/sagemaker/latest/dg/a2i-use-augmented-ai-a2i-human-review-loops.html) for a workflow or operating concern to review next.
