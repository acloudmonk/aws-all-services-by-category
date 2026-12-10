# Amazon Fraud Detector

[Machine Learning & Artificial Intelligence](README.md) · [Amazon SageMaker AI](amazon-sagemaker-ai.md) · [Amazon Kinesis](../analytics/amazon-kinesis.md)

Fraud Detector applies trained models and versioned decision rules to business events. New onboarding is closed. Interpret a legacy event risk score, versioned rules, and a controlled decision policy for manual review. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/frauddetector/latest/ug/what-is-frauddetector.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/fraud-detector/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/fraud-detector/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/frauddetector/latest/api/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/fraud-detector.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/frauddetector/latest/ug/get-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Events, labels and score](https://docs.aws.amazon.com/frauddetector/latest/ug/create-event-type.html) | Trace how an event becomes a training or inference record. Document what qualifies as a confirmed outcome and when its label becomes available. |
| [Detector versions and rules](https://docs.aws.amazon.com/frauddetector/latest/ug/create-a-detector-version.html) | Distinguish raw model output from the rules and outcomes the detector version applies. Review rule ordering and version selection when comparing decisions. |
| [Availability and alternatives](https://docs.aws.amazon.com/frauddetector/latest/ug/frauddetector-availability-change.html) | AWS stopped accepting new customers on November 7, 2025. Review its migration guidance and preserve the old rule and outcome fixtures during a transition. |

### Review fictional transaction risk decisions

**Design exercise** using fictional inputs.

A legacy detector receives three made-up transactions with scores 40, 420 and 920. An analyst wants to compare migration behavior against an approved existing policy.

Apply the fictional review threshold of 700. Record event type, detector version and outcome for each row. Replay the same inputs when testing a replacement decision pipeline.

A review threshold changes manual work and the chance of missed cases. Score distributions can drift, and a replacement model may use a different score scale.

Only the 920-score transaction reaches manual review. A versioned trace confirms exactly which rule produced that result before threshold changes are contemplated.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Unexpected outcome for a known score | Check the event schema, detector version and matching rule outcomes for the request. Compare score evidence with the business decision as separate values. | [AWS guidance](https://docs.aws.amazon.com/frauddetector/latest/api/API_GetEventPrediction.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

The recordings predate the onboarding restriction. Verify access and migration options before using the service in a design.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon Fraud Detector](https://www.youtube.com/watch?v=SYhGxn6ML0k) | Amazon Web Services | 2020-10 | Identify the legacy detector, score, and risk decision concepts. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Fraud Detector Overview and Demo: AI-Powered Fraud Detection with AWS \| AWS For Everyone](https://www.youtube.com/watch?v=c02i-pjMVRg) | Sahil Mahajan | 2024-11 | Follow the service demo and locate detector configuration. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Proactively Detect and Prevent Online Fraud with Amazon SageMaker and Amazon Fraud Detector](https://www.youtube.com/watch?v=viih7LpB1gg) | AWS Developers | 2021-09 | Compare model-based screening and detector integration in an AWS presentation. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Preserve detector and rule versions, the event contract and expected outcomes when assessing a replacement. Keep approval and rollback steps outside the model. | [GetEventPrediction API](https://docs.aws.amazon.com/frauddetector/latest/api/API_GetEventPrediction.html) |
| AWS CLI and SDK | Inspect the request and response for `get-detectors`. Compare service state and identifiers with those expected in the worked example. | [CLI get-detectors](https://docs.aws.amazon.com/cli/latest/reference/frauddetector/get-detectors.html) · [Boto3 frauddetector](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/frauddetector.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [GetEventPrediction API](https://docs.aws.amazon.com/frauddetector/latest/api/API_GetEventPrediction.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | The decision owner maintains thresholds and review capacity. Restrict access to labels and financial records, and define who can investigate false positives and approve migration. [Amazon Fraud Detector security](https://docs.aws.amazon.com/frauddetector/latest/ug/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace an event to one detector version. |
| 2 | Work through the example | Apply the threshold to the three sample records. |
| 3 | Check operational evidence | Define tests for version drift and a supported replacement. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/frauddetector/latest/ug/what-is-frauddetector.html) for service boundaries and terminology.
- [Events, labels and score](https://docs.aws.amazon.com/frauddetector/latest/ug/create-event-type.html) for the first design decision.
- [Availability and alternatives](https://docs.aws.amazon.com/frauddetector/latest/ug/frauddetector-availability-change.html) for a workflow or operating concern to review next.
