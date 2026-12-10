# Amazon SageMaker AI

[Machine Learning & Artificial Intelligence](README.md) · [Amazon SageMaker](../analytics/amazon-sagemaker.md) · [AWS Glue](../analytics/aws-glue.md) · [AWS Deep Learning Containers](aws-deep-learning-containers.md) · [Amazon Bedrock](amazon-bedrock.md)

SageMaker AI provides infrastructure for model development, training, and inference. This guide covers the model lifecycle and builds on the shared analytics data concepts in SageMaker Unified Studio. Plan the processing, training, evaluation, release, and monitoring stages of a managed machine learning workflow. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/sagemaker/ai/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/sagemaker/ai/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/sagemaker/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/sagemaker.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/sagemaker/latest/dg/gs.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Processing and data splits](https://docs.aws.amazon.com/sagemaker/latest/dg/processing-job.html) | Keep input version, feature rules and split cutoffs alongside the processing artifact. Exclude features that would only be available after a prediction is made. |
| [Managed training](https://docs.aws.amazon.com/sagemaker/latest/dg/train-model.html) | Pin the image version, inputs and hyperparameters. Track which training output corresponds to the experiment and compare it with a transparent baseline. |
| [Pipelines and model registry](https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html) | Connect data preparation, training and evaluation steps to model registration. Keep approval evidence distinct from the ability to train or register artifacts. |
| [Inference options](https://docs.aws.amazon.com/sagemaker/latest/dg/deploy-model-options.html) | Compare real-time, serverless, asynchronous and batch inference against latency, traffic, payload and model constraints. |
| [Monitoring predictions and model quality](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-availability-change.html) | Choose the monitoring data and evaluation windows that match the endpoint and outcome-label latency. Model Monitor is limited to existing customers. AWS documents other monitoring workflows in its availability guidance. |

### Evaluate a checkout-delay risk model

**Design exercise** using fictional inputs.

A fictional fulfillment team wants to flag an order for manual review before shipment if it may ship late. Positive means late. Freeze four chronological evaluation rows and compare a candidate score with a threshold of 0.50 and a simple baseline.

Use only features available at order acceptance and hold out later orders. Score precision, recall and the cost of missed late orders. Set a release requirement of recall at least 0.75 and precision at least 0.50 on the toy fixture.

A lower threshold can catch more late orders and produce more reviews. A higher threshold can lower work and miss preventable delays. Production approval requires more representative slices and sufficient sample sizes.

| Chronological holdout order | Actual late flag | Candidate score | Flagged at threshold 0.50 |
| --- | ---: | ---: | --- |
| order-104 | 1 | 0.90 | Yes |
| order-105 | 0 | 0.65 | Yes |
| order-106 | 0 | 0.25 | No |
| order-107 | 1 | 0.40 | No |

Precision is the share of flagged orders that were actually late. Recall is the share of late orders that were flagged. Compare with an always-review baseline, which catches both late orders and sends all four to staff. Record the toy results in the format you would attach to a Model Registry approval. Expand the time range and cohorts before using a score for a real approval.

The candidate yields 1 true positive, 1 false positive, 1 true negative and 1 false negative. Both precision and recall are 0.50, so the candidate stays unapproved.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Offline scores look better than post-release behavior | Check feature availability at prediction time, chronological split boundaries and drift. Compare label lag and measurement windows before interpreting a drop. | [AWS guidance](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-model-quality.html) |
| Inference fails after switching artifacts | Compare model artifact, container version, model input signature and execution role. Check the invocation and endpoint variant metrics before changing instance capacity. | [AWS guidance](https://docs.aws.amazon.com/sagemaker/latest/dg/monitoring-cloudwatch.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

Some recordings use the earlier Amazon SageMaker name. Model Monitor and other features have onboarding restrictions. Check the availability notice before relying on those examples.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Build, Train, and Deploy Machine Learning Models using Amazon SageMaker \| Amazon Web Services](https://www.youtube.com/watch?v=Z6Y9VIc6nkk) | Amazon Web Services | 2021-12 | Trace data preparation, training and inference at a service level. |

### Training, pipelines, and model registry

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Train ML Models on Amazon SageMaker](https://aws.amazon.com/video/watch/90cac7f03b4/) | Amazon Web Services | 2024-11 | Review inputs and infrastructure choices for managed training. |
| [AWS re:Invent 2023 - Train and tune state-of-the-art ML models on Amazon SageMaker (AIM335)](https://www.youtube.com/watch?v=i2-M7x9dJXQ) | AWS Events | 2023-12 | Compare training and tuning factors for more demanding workloads. |
| [Pre-training foundation models on Amazon SageMaker \| Step 2: Train model \| Amazon Web Services](https://www.youtube.com/watch?v=tplozWwQDds) | Amazon Web Services | 2024-07 | See a specialized pre-training job and distinguish it from ordinary supervised training. |
| [Centrally track and manage your model versions in Amazon SageMaker \| Amazon Web Services](https://www.youtube.com/watch?v=KzwSVsZ4nlc) | Amazon Web Services | 2022-06 | Track model versions and approval metadata in a central registry. |
| [SageMaker Pipelines Autopilot ML Workflow](https://aws.amazon.com/video/watch/f2ed03696ea/) | Amazon Web Services | 2024-11 | Follow a versioned workflow using Pipelines and Autopilot. |

### Inference, optimization, and cost

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Back to Basics: Best Practices for Selecting Inference Options to Deploy SageMaker ML Models](https://www.youtube.com/watch?v=QQKOhwZHPAI) | Amazon Web Services | 2024-09 | Choose an inference path by traffic and latency characteristics. |
| [Types of Inference in SageMaker Explained \| Fundamentals of AI, ML and DL](https://www.youtube.com/watch?v=BNDPmfJI1Hc) | CloudWolf AWS | 2026-03 | Compare inference modes in an independent walkthrough. |
| [Deploy Machine Learning Models for Predictions](https://aws.amazon.com/video/watch/9844472baad/) | Amazon Web Services | 2024-11 | Trace model serving and prediction configuration. |

### Evaluation and observability

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon SageMaker Model Monitor Explained \| Hands-on Demo - Part 1](https://www.youtube.com/watch?v=phbB3S8UFqo) | ImTechnos | 2026-06 | Review a historical data-drift setup and check Model Monitor availability before adopting it. |
| [Amazon SageMaker Model Monitor Explained \| Hands-on Demo - Part 2](https://www.youtube.com/watch?v=AJqF2TZmgsU) | ImTechnos | 2026-06 | Use the follow-up monitoring demonstration to interpret alert evidence. Check current onboarding restrictions. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2022 - Productionize ML workloads using Amazon SageMaker MLOps, feat. NatWest (AIM321)](https://www.youtube.com/watch?v=mRNcVKJ6UNo) | AWS Events | 2022-12 | Compare the case study's model development and release responsibilities. |
| [Getting started with MLOps on Amazon SageMaker AI \| Amazon Web Services](https://www.youtube.com/watch?v=ZMUT8EmjmMA) | Amazon Web Services | 2025-12 | Trace a SageMaker AI MLOps workflow distinct from a one-off training run. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version processing and training definitions, artifact locations, evaluation outputs and endpoint configuration. Require reviewed approval before an inference rollout and keep a previous artifact eligible for rollback. | [Model Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved sagemaker ai design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sagemaker-endpoint.html) |
| Terraform AWS provider | Review the endpoint configuration feeding the deployed endpoint. Check traffic shift and rollback against evaluation results. | [Terraform sagemaker_endpoint](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sagemaker_endpoint) |
| AWS CLI and SDK | Inspect the request and response for `describe-endpoint`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-endpoint](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/describe-endpoint.html) · [Boto3 sagemaker](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sagemaker.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Model Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate experimentation, processing, training, model approval and release roles. Protect artifacts and feature data, and schedule review for failed jobs, monitoring gaps and stale endpoints. [Security in SageMaker AI](https://docs.aws.amazon.com/sagemaker/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Sketch an offline training and evaluation DAG with data and model versions. |
| 2 | Work through the example | Compute precision and recall and explain the failed approval gate. |
| 3 | Check operational evidence | Choose a supported serving mode for the workload and identify its rollback signal. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html) for service boundaries and terminology.
- [Processing and data splits](https://docs.aws.amazon.com/sagemaker/latest/dg/processing-job.html) for the first design decision.
- [Monitoring predictions and model quality](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-availability-change.html) for a workflow or operating concern to review next.
