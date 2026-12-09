# Amazon EC2 Auto Scaling

[Management & Governance](README.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon CloudWatch](amazon-cloudwatch.md)

Amazon EC2 Auto Scaling adjusts the number of EC2 instances in a group as demand or health changes. Choose group bounds, a scaling signal, and an instance replacement strategy for a multi-AZ workload. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/ec2/autoscaling/faqs/) | Check common questions, availability, and product scope. |
| [Auto Scaling API](https://docs.aws.amazon.com/autoscaling/ec2/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/ec2/autoscaling/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/as.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Group and launch template](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html) | Minimum, maximum, and desired capacity govern the group. The launch template supplies the AMI, instance profile, and network settings. |
| [Target tracking](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scaling-target-tracking.html) | Use a metric that changes with per-instance demand. Configure warmup so newly launched instances are not mistaken for stable capacity. |
| [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html) | Use a new launch template version and define healthy capacity during the replacement. Plan for alarm-based rollback where supported. |

### Evening checkout traffic

**Design exercise** using fictional inputs.

The app needs at least two healthy instances across two AZs and sees a predictable evening burst.

Use a launch template and a group with minimum two, desired two, and a reviewed maximum. Track request count per target with application warmup.

A larger minimum absorbs more bursts and incurs steady compute cost. Maximum capacity limits spend and can be reached during a surge.

When demand rises, desired capacity can increase. Check target health and group scaling activity before assuming the new capacity is serving traffic.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| New instances keep getting replaced | Read scaling activity and the target group health reason. Check the launch template version, application startup time, health grace period, and availability of capacity. | [AWS guidance](https://docs.aws.amazon.com/autoscaling/ec2/userguide/CHAP_Troubleshooting.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Auto Scaling \| Guia fácil para escalar EC2 automaticamente [Ideal para iniciantes]](https://www.youtube.com/watch?v=0oeV6NOZMmY) | Descomplicando Cloud | 2025-03 | Beginner guide to EC2 scaling. |
| [AWS Auto Scaling Explained – EC2 Auto Scaling Groups](https://www.youtube.com/watch?v=aJUsPKBymD4) | ExamPro | 2026-08 | Group bounds and behavior. |
| [AWS Auto Scaling Group Instance Refresh option for Zero Downtime configuration change](https://www.youtube.com/watch?v=08MuGliiCKE) | Aviz Academy \| AWS with Avinash Reddy | 2026-02 | Instance refresh and replacement planning. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect MinSize, MaxSize, health checks, and the launch-template version as one deployment contract. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-autoscaling-autoscalinggroup.html) |
| Terraform AWS provider | Review the launch template version, subnet set, health checks and capacity bounds together. Check how the group will react to a launch-template update. | [Terraform autoscaling_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group) |
| AWS CLI and SDK | Compare desired capacity, lifecycle states and health checks with the group's intended template version. Use scaling activities when a replacement reason is unclear. | [CLI describe-auto-scaling-groups](https://docs.aws.amazon.com/cli/latest/reference/autoscaling/describe-auto-scaling-groups.html) · [Boto3 autoscaling](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/autoscaling.html) |
| CI/CD or operational review | Trace a fictional instance refresh. Check the minimum healthy capacity and name the known-good launch-template version to restore if the rollout is stopped. | [EC2 Auto Scaling instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Instance identity, health and replacement | Own health probes with the app team. Keep N+1 capacity during maintenance and account for quotas and AZ disruption. [AWS architecture or security guidance](https://docs.aws.amazon.com/autoscaling/ec2/userguide/healthcheck.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between group and launch template and target tracking in this service. |
| 2 | Work through [Evening checkout traffic](#evening-checkout-traffic). | Trace a scaling and refresh timeline and decide whether the group remains above its availability floor. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “New instances keep getting replaced”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) for the supported workflow and the prerequisites.
- [Group and launch template](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-groups.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/autoscaling/ec2/userguide/CHAP_Troubleshooting.html) when reviewing the fictional symptom.
