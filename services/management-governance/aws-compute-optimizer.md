# AWS Compute Optimizer

[Management & Governance](README.md) · [Amazon CloudWatch](amazon-cloudwatch.md) · [Amazon EC2](../compute/amazon-ec2.md) · [AWS Budgets](../cloud-financial-management/aws-budgets.md)

AWS Compute Optimizer analyzes usage to recommend better-sized resources and reduce unnecessary spend. Interpret resource recommendations and decide what needs workload validation before a resize. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/compute-optimizer/faqs/) | Check common questions, availability, and product scope. |
| [Recommendations API](https://docs.aws.amazon.com/compute-optimizer/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/compute-optimizer/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/compute-optimizer.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Recommendation inputs](https://docs.aws.amazon.com/compute-optimizer/latest/ug/metrics.html) | Check which utilization metrics support the recommendation. Available data and configuration vary by resource type. |
| [Estimated impact](https://docs.aws.amazon.com/compute-optimizer/latest/ug/view-ec2-recommendations.html) | Compare performance risk, utilization history, and projected savings. Check the rate basis and any requirement for memory telemetry. |

### Rightsize a reporting worker

**Design exercise** using fictional inputs.

A fictional recommendation suggests a smaller EC2 instance after a low-utilization week, with a month-end peak outside that window.

Ask for a representative observation period and review memory and peak demand before recommending a resize. Use a canary and record rollback criteria in the design.

Sizing for the highest rare peak may leave idle capacity. Sizing from a quiet period can cause throttling or slow jobs.

The review classifies the recommendation as ready for a canary or needing more evidence, with a stated reason.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Recommendation is missing or stale | Check opt-in status, supported resource type, metric history, and when the recommendation was refreshed. | [AWS guidance](https://docs.aws.amazon.com/compute-optimizer/latest/ug/requirements.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to use AWS Compute Optimizers new features \| Amazon Web Services](https://www.youtube.com/watch?v=jH0qCvMP7ms) | Amazon Web Services | 2025-02 | Recommendation capabilities. |
| [AWS Tutorial - AWS Compute Optimizer - Overview](https://www.youtube.com/watch?v=6nMmJMMzaPo) | NamrataHShah | 2022-05 | Service workflow overview. |
| [AWS Supports You - Optimizing Your Storage and Compute Costs](https://www.youtube.com/watch?v=VYagtXPMRa8) | Amazon Web Services | 2021-10 | Related cost optimization context for evaluating recommendation trade-offs. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and scope review | Read performanceRisk, projectedUtilizationMetrics, and savings fields before feeding recommendations into a review queue. | [Implementation reference](https://docs.aws.amazon.com/compute-optimizer/latest/APIReference/API_GetEC2InstanceRecommendations.html) |
| AWS CLI and SDK | Inspect recommendation IDs, lookback and projected utilization; compare coverage and performance risk before acting on a recommendation. | [CLI get-ec2-instance-recommendations](https://docs.aws.amazon.com/cli/latest/reference/compute-optimizer/get-ec2-instance-recommendations.html) · [Boto3 compute-optimizer](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/compute-optimizer.html) |
| CI/CD or operational review | Compare a fictional recommended size against peak CPU, memory, latency and workload schedule. Record who approves the resize and which observations trigger rollback. | [EC2 recommendations API](https://docs.aws.amazon.com/compute-optimizer/latest/APIReference/API_GetEC2InstanceRecommendations.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Recommendation access and resize ownership | Separate people who review recommendations from those who change production capacity. Check budget, SLA, and architecture compatibility. [AWS architecture or security guidance](https://docs.aws.amazon.com/compute-optimizer/latest/ug/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between recommendation inputs and estimated impact in this service. |
| 2 | Work through [Rightsize a reporting worker](#rightsize-a-reporting-worker). | Read a fictional recommendation and list two measurements needed before accepting it. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Recommendation is missing or stale”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/compute-optimizer/latest/ug/what-is-compute-optimizer.html) for the supported workflow and the prerequisites.
- [Recommendation inputs](https://docs.aws.amazon.com/compute-optimizer/latest/ug/metrics.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/compute-optimizer/latest/ug/requirements.html) when reviewing the fictional symptom.
