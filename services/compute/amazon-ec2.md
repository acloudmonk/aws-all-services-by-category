# Amazon Elastic Compute Cloud (EC2)

[Compute](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [Amazon S3](../storage/amazon-s3.md)

EC2 provides virtual machines when you need control of the operating system, machine size, networking, and software installation. Use a fictional internal reporting API to connect a launch configuration to deployment, recovery, and cost decisions. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/ec2/) · [User guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) · [FAQ](https://aws.amazon.com/ec2/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/ec2/pricing/) | Compare instance usage, EBS volumes and snapshots, and network and public IPv4 charges. Stopping an eligible instance can end its instance usage charge while retained storage continues to cost money. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ec2/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Launch inputs | An AMI supplies the starting operating system and software. The instance type determines the compute profile. Specify the subnet, security groups, storage mappings, and instance profile separately. | [EC2 concepts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) |
| Capacity and pricing | Choose a family based on the workload. For interruptible jobs, design for Spot capacity loss before comparing the price with On-Demand or commitment-based options. | [Purchasing options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html) |
| Lifecycle and replacement | An EBS-backed EC2 stop terminates the underlying placement and retains EBS volumes. A reboot preserves the instance and attached storage. Termination removes volumes with DeleteOnTermination enabled. Instance store data is lost when the instance stops or terminates. | [AWS documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html) |
| Bootstrap and identity | On a typical Linux launch, user data runs at first boot. Keep initialization repeatable and obtain AWS credentials through an instance profile. Require IMDSv2 after ensuring the AMI and software support it. | [AWS documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) |

### Design example

**Verification** Design exercise.

A fictional team needs an internal API that returns reports from S3. It must survive the loss of one instance, while report data must survive replacement of the entire fleet. The VPC from the networking lesson supplies two private subnets in different Availability Zones.

| Decision | Reasoning |
| --- | --- |
| Choose the launch inputs | Start from a versioned Amazon Linux 2023 AMI on a general-purpose instance family. Measure CPU, memory, and request latency before switching to compute- or memory-optimized capacity. Verify that the AMI and instance use the same CPU architecture. |
| Put an internal load balancer in front | Let the load balancer send requests only to healthy targets. Allow the application port from the load balancer security group. Keep the instances private and plan a management path such as Systems Manager Session Manager. |
| Define replacement and data boundaries | Use a launch template and a multi-AZ Auto Scaling group. Keep the report objects in S3. A replacement instance recreates the runtime from the image and startup configuration. A root EBS volume is an instance boot device, and its delete-on-termination setting is part of the design. |
| Choose purchasing and recovery together | Compare On-Demand with commitments for steady baseline capacity. Evaluate Spot separately for a checkpointed report-generation worker that can tolerate interruptions. Budget separately for EBS, the load balancer, and data transfer. |

If an instance loses its application process, a load balancer can stop routing to it once health checks fail. Whether the Auto Scaling group replaces it depends on the health checks configured for the group. Durability comes from the backing services and recovery plan for state, plus the ability to recreate a stateless instance from its launch inputs.

[Launch templates](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-launch-template.html) · [Auto Scaling health checks](https://docs.aws.amazon.com/autoscaling/ec2/userguide/health-checks-overview.html) · [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)

## Development and troubleshooting tools

If the instance starts but is unreachable, distinguish a failed status check or startup script from a route, security group, or guest firewall problem. Work from the source subnet and the expected management path. [EC2 troubleshooting](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstances.html)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Instance is running but fails status checks | Identify whether the system check points to underlying AWS infrastructure or the instance check points to the guest. Use the distinction to decide whether to investigate OS startup or replace capacity. | [EC2 status checks](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/monitoring-system-instance-status-check.html) |
| A healthy VM gets no requests | Verify target health and the configured port, security groups in both tiers, and the application listener. An instance passing EC2 status checks can still fail an application health check. | [Application Load Balancer target health](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html) |
| A launch template update has no effect on existing instances | Compare the version used by the group with versions on running instances. A template change needs a replacement or instance refresh plan. | [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with EC2](https://www.youtube.com/watch?v=nJ-djerESW0) | AWS Developers | 2026-03 | **Instance launch.** Instance types and launch configuration. |
| [UPDATED - Amazon/AWS EC2 Basics \| Create an EC2 Instance \| AWS Tutorials for Beginners](https://www.youtube.com/watch?v=YH_DVenJHII) | Tiny Technical Tutorials | 2024-11 | **Instance configuration.** Independent walkthrough of choosing an AMI and instance type. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Auto Scaling AWS EC2 Instances Made Easy \| Autoscaling Groups & Launch Templates](https://www.youtube.com/watch?v=st4qpzz2FGc) | Cameron McKenzie | 2025-06 | **Launch templates.** Follow how the launch settings are reused when a group creates or replaces instances. |
| [AWS EC2 Auto Scaling - How it Works](https://www.youtube.com/watch?v=rcWgcFMlwFw) | Digital Cloud Training | 2024-09 | **Scaling and recovery.** Learn the relationship between group capacity, instance health, and replacement. |
| [Amazon EBS Tutorial: EC2 Storage Management](https://aws.amazon.com/video/watch/d2f5929a04c/) | Amazon Web Services | 2024-11 | **Block storage.** Trace how a root or data volume is selected at launch, attached, and cleaned up. |
| [Make IMDSv2 as Default for All New Amazon EC2 Instance Launches In Your AWS Account - Here's How!](https://www.youtube.com/watch?v=B9HPYzVk_dM) | SrcCodes | 2024-04 | **Instance metadata.** Find where account defaults apply and compare them with instance and launch-template settings. |
| [How can I use Session Manager to control access to my instances?](https://www.youtube.com/watch?v=BHUC1WGlR00) | Amazon Web Services | 2025-07 | **Operator access.** Identify the IAM and connectivity dependencies for an administrative session. |
| [Amazon EC2 Spot Instances: Instance Flexibility and Why it Matters?](https://www.youtube.com/watch?v=Q1reO81kqpY) | Amazon Web Services | 2018-07 | **Spot capacity.** Learn why flexibility in instance selection improves the capacity options available to an interruptible workload. |
| [Why is my EC2 Linux instance unreachable and failing its status checks?](https://www.youtube.com/watch?v=YttXHhPiAo0) | Amazon Web Services | 2025-02 | **Instance troubleshooting.** Follow the first checks for an unreachable instance and connect them to the system and guest status distinction. |

### Project walkthrough

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Deploy Scalable Web App on AWS with Application Load Balancer & Auto Scaling Groups \| AWS Project](https://www.youtube.com/watch?v=mH5yDF3PiaU) | Tech With Helen | 2025-06 | **Load-balanced web application.** Trace how the listener, target group, launch template, and Auto Scaling group work together in a complete deployment. |
| [☁️ AWS Auto Scaling Nedir? Terraform ile Otomatik Ölçeklendirme (Launch Template, ASG, Demo!)](https://www.youtube.com/watch?v=HOKLm4G1O8Q) | Hüseyin BABAL | Unknown | Use the Turkish-language Terraform walkthrough to trace the launch template and Auto Scaling group. Identify the inputs and which launch template version would be restored during rollback. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Read the subnet, image, instance profile, and block-device properties. Compare direct instances with a reusable launch template when instances must be replaced predictably. | [CloudFormation EC2 instance](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html) · [CloudFormation LaunchTemplate](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-launchtemplate.html) |
| Terraform AWS provider | Review AMI version, instance profile, metadata options, block-device mappings and subnet strategy. Set the intended version in the Auto Scaling group. | [Terraform launch_template](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/launch_template) |
| AWS CLI and SDK | Read instance and system status separately. Use launch-template version readback to determine which inputs produced an affected instance. | [CLI describe-instance-status](https://docs.aws.amazon.com/cli/latest/reference/ec2/describe-instance-status.html) · [Boto3 ec2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ec2.html) |
| CI/CD or operational review | Review a fictional replacement with a pinned AMI, target group health and a minimum healthy capacity. Define what pauses the rollout and which launch template version to restore. | [Instance refresh](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-instance-refresh.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Workload identity, management and replacement | Give workloads a scoped IAM role through an instance profile. Plan an approved management path, patching, encrypted persistent storage, and backup. For the sample API, define how you would replace an instance in a failed AZ. [EC2 security](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Select an AMI, instance family, subnet, and storage for the reporting API. | Record a compatible CPU architecture, privately routed placement and a versioned boot image. |
| 2 | Explain what remains after stop, start, or termination. | Distinguish persistent EBS, instance store and delete-on-termination behavior for each lifecycle action. |
| 3 | Identify which metrics would justify resizing and which workloads can tolerate Spot interruptions. | Name the capacity measurements and one checkpoint or retry requirement for an interruptible worker. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) · [FAQ](https://aws.amazon.com/ec2/faqs/)
- [EC2 concepts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) · [Pricing and cost reference](https://aws.amazon.com/ec2/pricing/)
