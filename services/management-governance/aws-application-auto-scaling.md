# AWS Application Auto Scaling

[Management & Governance](README.md) · [Amazon EC2 Auto Scaling](amazon-ec2-auto-scaling.md) · [Amazon CloudWatch](amazon-cloudwatch.md) · [AWS Fargate](../compute/aws-fargate.md)

AWS Application Auto Scaling adjusts scalable resource capacity for supported AWS services based on demand or schedules. Select the supported resource dimension, scaling policy, and safeguards for a service outside EC2 Auto Scaling groups. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/autoscaling/application/userguide/what-is-application-auto-scaling.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/autoscaling/faqs/) | Check common questions, availability, and product scope. |
| [Application Auto Scaling API](https://docs.aws.amazon.com/autoscaling/application/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/autoscaling/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/as-app.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Scalable targets](https://docs.aws.amazon.com/autoscaling/application/userguide/integrated-services-list.html) | A target has a service namespace, resource ID, and dimension. Check the service’s supported scalable properties and limits. |
| [Scaling policies](https://docs.aws.amazon.com/autoscaling/application/userguide/target-tracking-scaling-policy-overview.html) | Target tracking adjusts capacity toward an observed utilization target. Scheduled scaling can prepare for a known demand change. |

### ECS worker service

**Design exercise** using fictional inputs.

A fictional worker service needs capacity before a scheduled batch and otherwise follows demand.

Register the ECS service desired count as a scalable target. Pick bounds, a reviewed utilization metric, and a scheduled minimum for the known batch.

A high minimum makes the batch less sensitive to startup time and raises cost. A low maximum can leave work queued.

The desired count moves within configured bounds. The platform still needs capacity to place new tasks.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Desired count does not increase | Check target registration, dimension, minimum and maximum, scaling activity, metrics, cooldowns, and service placement events. | [AWS guidance](https://docs.aws.amazon.com/autoscaling/application/userguide/application-auto-scaling-scaling-activities.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [ECS Auto Scaling Overview and Demo](https://aws.amazon.com/video/watch/52bf5a22b77/) | Amazon Web Services | 2024-11 | Application Auto Scaling in ECS. |
| [How do I resolve throttling issues on my Amazon DynamoDB table?](https://www.youtube.com/watch?v=MR9RGZOcyrY) | Amazon Web Services | 2026-09 | Related DynamoDB example for diagnosing throttling and scaling limits. |
| [AWS ECS Auto Scaling Explained \| Target Tracking, Step Scaling & Fargate Simplified](https://www.youtube.com/watch?v=FJPE-fAkCM0) | CloudWolf AWS | 2025-10 | Compare target tracking, step scaling and Fargate task capacity. Identify which service dimension and metric would govern the fictional worker. |

Use the [supported integrations list](https://docs.aws.amazon.com/autoscaling/application/userguide/integrated-services-list.html) and [scaling tutorial](https://docs.aws.amazon.com/autoscaling/application/userguide/application-auto-scaling-tutorial.html) for a second workload.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review ServiceNamespace, ResourceId, ScalableDimension, MinCapacity, and MaxCapacity against the target service documentation. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-applicationautoscaling-scalabletarget.html) |
| Terraform AWS provider | Review the service namespace, resource ID, scalable dimension, and min and max capacity. Version the scaling policy with the target workload. | [Terraform appautoscaling_target](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appautoscaling_target) |
| AWS CLI and SDK | Inspect scaling activity status and cause against the target registration and policy. Check the intended Region and resource dimension before adjusting bounds. | [CLI describe-scaling-activities](https://docs.aws.amazon.com/cli/latest/reference/application-autoscaling/describe-scaling-activities.html) · [Boto3 application-autoscaling](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/application-autoscaling.html) |
| CI/CD or operational review | Trace a fictional backlog increase past a target value. Verify the expected scaling activity and identify where cooldown or maximum capacity affects the outcome. | [Application Auto Scaling documentation](https://docs.aws.amazon.com/autoscaling/application/userguide/what-is-application-auto-scaling.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Capacity bounds and operating ownership | Grant the supported service-linked access and coordinate autoscaling limits with budgets and service quotas. [AWS architecture or security guidance](https://docs.aws.amazon.com/autoscaling/application/userguide/application-auto-scaling-service-linked-roles.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between scalable targets and scaling policies in this service. |
| 2 | Work through [ECS worker service](#ecs-worker-service). | Choose bounds and a scaling signal for a numeric fictional worker backlog. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “Desired count does not increase”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/autoscaling/application/userguide/what-is-application-auto-scaling.html) for the supported workflow and the prerequisites.
- [Scalable targets](https://docs.aws.amazon.com/autoscaling/application/userguide/integrated-services-list.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/autoscaling/application/userguide/application-auto-scaling-scaling-activities.html) when reviewing the fictional symptom.
