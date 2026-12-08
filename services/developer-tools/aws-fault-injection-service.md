# AWS Fault Injection Service

[Developer Tools](README.md) · [Amazon ECS](../containers/amazon-ecs.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

AWS Fault Injection Service runs controlled failure experiments to test how AWS workloads respond to disruptions. Plan a resilience experiment around a measurable hypothesis, narrowly scoped targets and an explicit stopping condition. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/fis/latest/userguide/) | Review the current feature and setup model. |
| [Official FAQ](https://aws.amazon.com/fis/faqs/) | Check scope, prerequisites, and supported scenarios. |
| [Pricing](https://aws.amazon.com/fis/pricing/) | Check billable use for the intended configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/fis.html) | Review service limits and availability. |
| [Implementation reference](https://docs.aws.amazon.com/fis/latest/APIReference/Welcome.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Experiment templates](https://docs.aws.amazon.com/fis/latest/userguide/experiment-templates.html) | Targets, approved actions and the experiment role determine scope. Define baseline evidence, ownership and recovery before assessing a scenario. |
| [Stop conditions](https://docs.aws.amazon.com/fis/latest/userguide/stop-conditions.html) | Use a monitored failure threshold and a clear owner. Distinguish stopping new experimental actions from restoring an affected application or resource. |

### Model loss of a worker in development

**Design exercise** using fictional inputs.

A fictional worker pool processes a small SQS backlog. The hypothesis is that bounded capacity loss leaves oldest-message age below a stated threshold.

Use sample counts and metrics to simulate one unavailable worker. Trace recovery and stop the exercise when the hypothetical alarm breaches. Record what an authorized resilience test would have to validate separately.

A small scope improves attribution. It provides limited evidence about a Regional or multi-dependency failure.

The timeline shows the baseline, the simulated alarm condition, ownership of the stop decision and a return-to-baseline check.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| The paper stop condition never evaluates | Check the metric dimensions, whether the time series is present, evaluation period and what state triggers the stop rule. [Reference](https://docs.aws.amazon.com/fis/latest/userguide/stop-conditions.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS re:Invent 2023 - Improve application resilience with AWS Fault Injection Service (ARC317)](https://www.youtube.com/watch?v=N0aZZVVZiUw) | AWS Events | Application resilience goals and experiment guardrails. |
| [AWS FIS Tutorial \| Chaos Experiments using AWS Fault Injection Simulator](https://www.youtube.com/watch?v=9kzCDlgZqVA) | Cloud Guru | Experiment structure and test walkthrough for viewing. |
| [Breaking Things Purposefully With AWS Fault Injection Simulator](https://www.youtube.com/watch?v=sa4NTbzQG0w) | AWS Developers | Independent chaos engineering example and measurable outcomes. |

## DevOps and infrastructure as code

Review Targets, RoleArn, StopConditions and the monitored accounts or scope. Keep the case as a local design exercise. [CloudFormation FIS ExperimentTemplate](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-fis-experimenttemplate.html)

## Security and enterprise architecture

Put real experiment permissions under change review with narrow targets and explicit observers. Keep evidence of service recovery and any residual side effects. [FIS security](https://docs.aws.amazon.com/fis/latest/userguide/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | State one measurable hypothesis. |
| 2 | Mark the stopping point on a synthetic metric timeline. |
| 3 | Identify evidence needed to distinguish a stopped experiment from service recovery. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/fis/latest/userguide/) for supported features and workflows.
- [Experiment templates](https://docs.aws.amazon.com/fis/latest/userguide/experiment-templates.html) before tracing the worked design.
- [The paper stop condition never evaluates](https://docs.aws.amazon.com/fis/latest/userguide/stop-conditions.html) for the first diagnostic.
