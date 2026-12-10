# Amazon Comprehend

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Comprehend Medical](amazon-comprehend-medical.md) · [Amazon Textract](amazon-textract.md) · [AWS Glue](../analytics/aws-glue.md)

Comprehend extracts language signals from text and can train custom classifiers or entity recognizers. Review both the chosen feature and the input type. Choose low-latency or asynchronous text analysis and evaluate classification quality independently of deployment. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/comprehend/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/comprehend/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/comprehend/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Guidelines and quotas](https://docs.aws.amazon.com/comprehend/latest/dg/guidelines-and-limits.html) | Compare language, input, and service limits. |
| [Getting started](https://docs.aws.amazon.com/comprehend/latest/dg/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Built-in and custom models](https://docs.aws.amazon.com/comprehend/latest/dg/how-document-classification.html) | Distinguish general language signals from labels learned from a business taxonomy. Use an explicitly labeled held-out sample for custom models. |
| [Asynchronous analysis](https://docs.aws.amazon.com/comprehend/latest/dg/running-classifiers.html) | Compare batch file layout and job outputs with an online endpoint. Record the input set, model and output path so job retries can be reconciled. |
| [PII identification](https://docs.aws.amazon.com/comprehend/latest/dg/how-pii.html) | Separate entity detection and redaction. Validate supported language and input types, and review potential false negatives before sharing. |
| [Feature availability](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) | AWS lists Topic Modeling, Event Detection and Prompt Safety Classification in maintenance. Check feature-level availability while reviewing older examples. |
| [Custom named entity detection](https://docs.aws.amazon.com/comprehend/latest/dg/custom-entity-recognition.html) | Use a custom entity recognizer when the task requires finding typed spans such as product or ticket IDs. Keep offsets and original text for review. A classifier is more appropriate for assigning a whole document to a queue. |
| [Per-class evaluation](https://docs.aws.amazon.com/comprehend/latest/dg/cer-metrics.html) | Choose label-specific precision and recall thresholds based on error cost. Check whether the training and evaluation samples repeat customer phrasing or near-identical templates. |
| [Flywheel and promotion decisions](https://docs.aws.amazon.com/comprehend/latest/dg/flywheels-about.html) | Track dataset and model versions when planning retraining. Use fresh evaluation evidence before making a new model the active version and preserve a version for comparison. |

### Triage fictional support messages

**Design exercise** using fictional inputs.

Four sample messages include returns, delivery questions and one ambiguous request. The team expects the two unambiguous return requests to route consistently without exporting customer data.

Use synthetic text and a taxonomy with returns and delivery labels. Send predictions below a reviewed confidence cutoff to a general queue, and preserve message IDs when measuring results.

A catch-all queue protects uncertain cases and can add manual work. Tune the threshold against expected error cost by label, using a test set kept separate from training.

The two clear returns go to Returns. A low-confidence request stays in general triage and is counted separately during evaluation.

| Fixture | Whole-message routing | Entity decision |
| --- | --- | --- |
| “Return SKU-481, please.” | Returns | A reviewed recognizer identifies the product ID span. |
| “Can I send SKU-482 back?” | Returns | Check that the second product ID has an independent span. |
| “When will it arrive?” | Delivery | Expect no product ID. |
| “I need help with this.” | General triage | Do not infer a product or reason from missing evidence. |

If the recognizer for product IDs incorrectly highlights the word “Return,” count a false positive for the entity task while evaluating the document route separately. Compare review-queue volume and error counts per label before moving the new model to production.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Custom analysis completes with missing records | Check input file splitting and check errors against the expected ID list. Review job role and output access before rerunning. | [AWS guidance](https://docs.aws.amazon.com/comprehend/latest/dg/running-classifiers.html) |
| Aggregate score improves and a smaller queue gets worse | Compare per-class recall, sample counts and label confusion on the same holdout before promotion. | [AWS guidance](https://docs.aws.amazon.com/comprehend/latest/dg/concepts-custom.html) |
| Redaction misses some sensitive values | Inspect difficult text, supported language and offsets, then use human review for output where residual disclosure matters. | [AWS guidance](https://docs.aws.amazon.com/comprehend/latest/dg/how-pii.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Comprehend Tutorial for Beginners \| NLP, Sentiment Analysis, and Custom Classifier on AWS](https://www.youtube.com/watch?v=jR-ZQRglcfY) | KnoDAX | 2025-04 | Compare general sentiment with a custom classification workflow. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Classify documents with Amazon Comprehend - Part 1 \| Amazon Web Services](https://www.youtube.com/watch?v=QsqHvDPRSSQ) | Amazon Web Services | 2022-12 | Follow an AWS custom document classification walkthrough. |
| [Extract entities with Amazon Comprehend - Part 2 \| Amazon Web Services](https://www.youtube.com/watch?v=oDk5aOd400c) | Amazon Web Services | 2022-12 | Compare extraction of text entities with document-level labels. |
| [Detect PII Entities using Amazon Comprehend - Dabble Lab 283](https://www.youtube.com/watch?v=yxJDCtjazPs) | Dabble Lab | 2021-04 | Follow a PII detection example and inspect the returned offsets and categories. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2020: Discovering insights from customer surveys at McDonald’s](https://www.youtube.com/watch?v=la2dHBYJPoI) | AWS Events | 2021-02 | Review customer-survey analysis as an example of natural language processing connected to an operational workflow. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version label definitions, evaluation data and job configuration. Tie job output to a reviewed input manifest and model version to control reprocessing. | [Comprehend job API](https://docs.aws.amazon.com/comprehend/latest/APIReference/API_StartDocumentClassificationJob.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved comprehend design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-comprehend-documentclassifier.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform comprehend_document_classifier](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/comprehend_document_classifier) |
| AWS CLI and SDK | Inspect the request and response for `describe-document-classifier`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-document-classifier](https://docs.aws.amazon.com/cli/latest/reference/comprehend/describe-document-classifier.html) · [Boto3 comprehend](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/comprehend.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Comprehend job API](https://docs.aws.amazon.com/comprehend/latest/APIReference/API_StartDocumentClassificationJob.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate training, inference and review access. Set retention for input and output, and test language and quality limits before moving text to another service. [Comprehend security](https://docs.aws.amazon.com/comprehend/latest/dg/security-iam.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Pick built-in or custom analysis for the messages. |
| 2 | Work through the example | Define two ambiguous cases to review manually. |
| 3 | Check operational evidence | Trace one failed classification job by input ID and model version. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html) for service boundaries and terminology.
- [Built-in and custom models](https://docs.aws.amazon.com/comprehend/latest/dg/how-document-classification.html) for the first design decision.
- [Feature availability](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) for a workflow or operating concern to review next.
