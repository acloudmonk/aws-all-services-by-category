# Amazon DevOps Guru

[Machine Learning & Artificial Intelligence](README.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [AWS CloudTrail](../management-governance/aws-cloudtrail.md)

DevOps Guru analyzes resource telemetry and creates operational insights. Existing customers should plan the alert and evidence migration before end of support. Read an existing operational insight and plan the transition of monitoring as the service approaches end of support. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/devops-guru/latest/userguide/) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/devops-guru/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/devops-guru/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/devops-guru/latest/APIReference/) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/devops-guru.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-transition.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Insight scope and evidence](https://docs.aws.amazon.com/devops-guru/latest/userguide/working-with-insights.html) | Trace the resource scope, signal and timestamp in a reactive or proactive insight. Compare the insight with deployment and dependency evidence before assigning cause. |
| [Lifecycle and migration](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-end-of-support.html) | AWS says DevOps Guru stopped accepting new customers on October 29, 2026 and will reach end of support on September 30, 2027. Inventory covered resources, destinations and escalation paths before moving to supported observability tools. |

### Recreate an existing checkout alert before retirement

**Design exercise** using fictional inputs.

A fictional incident at 14:10 UTC shows checkout latency and elevated dependency errors. A legacy insight alerted the operations team. The team needs evidence that the replacement still catches the symptom.

Record the insight time, resource, severity and recipient. Model the replacement in CloudWatch and compare an independent synthetic dependency alarm plus the related deployment event.

Direct metric alarms are easy to review and may cover fewer correlated symptoms than an automatically generated insight. Run a comparison period and agree how to measure missed and duplicate alerts.

Compare two moments in the fixture. The deployment event lands at 14:07 UTC, and latency plus dependency errors cross the fictional alert rule at 14:10 UTC. The difference establishes a sequence for investigation. It leaves the cause open until the related dependency evidence is reviewed.

The replacement raises one actionable alert for the synthetic window. The incident handoff includes a dependency graph and an independent source for the release timestamp.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Expected resource is absent from the insight | Check resource collection and Region coverage, then compare the monitored metric timestamps with the incident evidence. | [AWS guidance](https://docs.aws.amazon.com/devops-guru/latest/userguide/coverage.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

Treat the videos as historical service walkthroughs and check the current transition guide for a supported observability design.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Episode 1: Introduction to Amazon DevOps Guru \| Amazon Web Services](https://www.youtube.com/watch?v=2uA8q-8mTZY) | Amazon Web Services | 2022-02 | Identify the components of a historical DevOps Guru insight. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Episode 2: Using Amazon DevOps Guru to Monitor Containers on Amazon ECS \| Amazon Web Services](https://www.youtube.com/watch?v=orPYMYCSbR8) | Amazon Web Services | 2022-02 | Review resource coverage for a container workload. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [DevOps Guru for RDS Performance Monitoring](https://aws.amazon.com/video/watch/d3d6f81911f/) | Amazon Web Services | 2024-11 | Compare the database performance example with the migration signal inventory. |
| [AWS re:Invent 2020: Improve application availability w ML-powered insights using Amazon DevOps Guru](https://www.youtube.com/watch?v=aTWhDYmc6H8) | AWS Events | 2021-02 | Study the early incident workflow and compare it with current CloudWatch guidance. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Use the existing configuration as migration input. Version the replacement resource scope, signal thresholds, notification ownership and rollback steps. | [DevOps Guru resource collection](https://docs.aws.amazon.com/devops-guru/latest/APIReference/API_GetResourceCollection.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform devopsguru_resource_collection](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/devopsguru_resource_collection) |
| AWS CLI and SDK | Inspect the request and response for `get-resource-collection`. Compare service state and identifiers with those expected in the worked example. | [CLI get-resource-collection](https://docs.aws.amazon.com/cli/latest/reference/devops-guru/get-resource-collection.html) · [Boto3 devops-guru](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/devops-guru.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [DevOps Guru resource collection](https://docs.aws.amazon.com/devops-guru/latest/APIReference/API_GetResourceCollection.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Keep read access to existing evidence during migration. Assign owners for alert testing, routing, retention and removal of old integrations after approval. [Transition guidance](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-transition.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Read the end-of-support guidance and list dependent resources. |
| 2 | Work through the example | Compare the historical insight with raw telemetry. |
| 3 | Check operational evidence | Document a reproducible cutover test and handoff. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/devops-guru/latest/userguide/) for service boundaries and terminology.
- [Insight scope and evidence](https://docs.aws.amazon.com/devops-guru/latest/userguide/working-with-insights.html) for the first design decision.
- [Lifecycle and migration](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-end-of-support.html) for a workflow or operating concern to review next.
