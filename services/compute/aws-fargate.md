# AWS Fargate

[Compute](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Fargate supplies isolated compute for containers scheduled by Amazon ECS or Amazon EKS. The orchestrator still defines how a workload is run. Use a small reporting worker to reason about task sizing, networking, permissions, and capacity choices. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/fargate/) · [User guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) · [FAQ](https://aws.amazon.com/fargate/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/fargate/pricing/) | Model requested CPU, memory, runtime, and applicable additional ephemeral storage. Verify orchestration and logging charges separately and review platform and Region limits. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ecs-service.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ecs/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| ECS and EKS | ECS runs tasks and services. In EKS, a Fargate profile selects eligible Kubernetes Pods using namespace and optional label selectors. | [EKS on Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) |
| Runtime network | ECS Fargate tasks use awsvpc networking. Check the task subnet's path to the image registry, logging destination, and dependencies, together with security group rules. | [ECS task networking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html) |
| Sizing and capacity | Choose a supported CPU and memory combination. Compare On-Demand with Fargate Spot for eligible ECS workloads that can recover from interruption. | [Fargate pricing and capacity](https://aws.amazon.com/fargate/pricing/) |

### Design example

Put the reporting worker in a private subnet. Identify how it reaches its image registry, reads a source object, and writes logs. Compare one larger task with multiple smaller tasks based on expected CPU, memory, throughput, and interruption tolerance.

## Development and troubleshooting tools

For an ECS task that never reaches RUNNING, review the stopped reason. Check image access, task execution permissions, subnet routes, and whether the selected task CPU and memory values are valid. [ECS stopped task errors](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/stopped-task-errors.html)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [Introduction to AWS Fargate](https://www.youtube.com/watch?v=4CHu1ErN51o) | Amazon Web Services | Relationship between Fargate and a container orchestrator. |
| [AWS Fargate: serverless container management](https://aws.amazon.com/video/watch/ef7b705bd03/) | Amazon Web Services | Container sizing and orchestration considerations. |
| [ECS on EC2 versus Fargate](https://www.youtube.com/watch?v=DVrGXjjkpig) | Be A Better Dev | Independent comparison of host ownership, scheduling, and fit. |

## DevOps and infrastructure as code

Find runtime compatibility, network mode, CPU and memory, and the execution and application roles in an ECS task definition. [CloudFormation ECS task definition](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecs-taskdefinition.html)

## Security and enterprise architecture

Keep ECS task execution permissions for operations such as pulling images separate from the task role used by application code. Scope application permissions and grant network access to required destinations. [ECS task IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)

## Study plan

1. Explain where scheduling ends and Fargate compute begins.
2. Trace an ECS task's path to its registry and storage.
3. Choose sizing and interruption handling for the reporting worker.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) · [FAQ](https://aws.amazon.com/fargate/faqs/)
- [EKS on Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) · [Pricing and cost reference](https://aws.amazon.com/fargate/pricing/)
