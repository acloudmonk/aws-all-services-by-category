# Amazon Elastic Compute Cloud (EC2)

[Compute](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [Amazon S3](../storage/amazon-s3.md)

EC2 provides virtual machines when you need control of the operating system, machine size, networking, and software installation. Use a fictional internal reporting API to connect a launch configuration to deployment, recovery, and cost decisions. References reviewed December 8, 2026.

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
| Instance lifecycle | An EBS-backed instance can stop and start. Treat instance-store data as temporary and check each EBS volume's delete-on-termination setting. | [Instance lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html) |
| Capacity and pricing | Choose a family based on the workload. For interruptible jobs, design for Spot capacity loss before comparing the price with On-Demand or commitment-based options. | [Purchasing options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html) |

### Design example

For the reporting API, sketch two instances in private subnets in different Availability Zones. Use a launch template to record the AMI and instance settings, put health-based routing in front, and store reports in S3. Decide what a replacement instance must rebuild and what data must survive it.

## Development and troubleshooting tools

If the instance starts but is unreachable, distinguish a failed status check or startup script from a route, security group, or guest firewall problem. Work from the source subnet and the expected management path. [EC2 troubleshooting](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstances.html)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [Getting Started with EC2](https://www.youtube.com/watch?v=nJ-djerESW0) | AWS Developers | Instance types and launch configuration. |
| [Amazon EC2 basics](https://www.youtube.com/watch?v=YH_DVenJHII) | Tiny Technical Tutorials | Independent walkthrough of choosing an AMI and instance type. |

## DevOps and infrastructure as code

Read the subnet, image, instance profile, and block-device properties. Compare direct instances with a reusable launch template when instances must be replaced predictably. [CloudFormation EC2 instance](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html)

## Security and enterprise architecture

Give workloads a scoped IAM role through an instance profile. Plan an approved management path, patching, encrypted persistent storage, and backup. For the sample API, define how you would replace an instance in a failed AZ. [EC2 security](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security.html)

## Study plan

1. Select an AMI, instance family, subnet, and storage for the reporting API.
2. Explain what remains after stop, start, or termination.
3. Identify which metrics would justify resizing and which workloads can tolerate Spot interruptions.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) · [FAQ](https://aws.amazon.com/ec2/faqs/)
- [EC2 concepts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) · [Pricing and cost reference](https://aws.amazon.com/ec2/pricing/)
