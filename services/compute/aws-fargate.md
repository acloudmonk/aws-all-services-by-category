# AWS Fargate

[Compute](README.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Fargate supplies isolated compute for containers scheduled by Amazon ECS or Amazon EKS. The orchestrator still defines how a workload is run. Use a small reporting worker to reason about task sizing, networking, permissions, and capacity choices. References reviewed December 9, 2026.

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
| Platform limits | Check CPU and memory combinations, platform version, and workload requirements before choosing Fargate. When using ECS, awsvpc networking gives each task a network interface and private address in the chosen subnet. | [AWS documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) |

### Design example

**Verification** Design exercise.

A reporting worker runs every 10 minutes as an ECS task and writes to S3. The task has no public IP. Define the OCI-compatible image, CPU and memory requests, container command, output location, and the subnet it uses.

| Dependency | Configuration and design choice |
| --- | --- |
| Image registry | The execution role allows eligible image pulls. Provide a route through NAT or the applicable registry endpoints and other endpoint dependencies. If the task cannot pull its image, the application role is not the first permission to investigate. |
| Report objects | Scope the task role to the designated S3 prefix. Route eligible same-Region S3 traffic through the VPC gateway endpoint. Verify that the endpoint policy and bucket policy permit the required actions. |
| Scaling and cost | Compare measured duration, CPU and memory pressure, and overlap between runs. A smaller task may run longer or exhaust memory. Use requested resources and measured runtime to estimate the cost trade-off. |

If one private subnet runs out of usable addresses, the scheduler may have compute capacity but still be unable to start a task there. Include address capacity in placement planning and review other subnet dependencies.

[Fargate task networking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html) · [Task execution role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_execution_IAM_role.html)

## Development and troubleshooting tools

For an ECS task that never reaches RUNNING, review the stopped reason. Check image access, task execution permissions, subnet routes, and whether the selected task CPU and memory values are valid. [ECS stopped task errors](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/stopped-task-errors.html)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Task never starts in only one of two subnets | Compare subnet route tables and available IPv4 addresses, then check the stopped reason for an image pull or networking failure. Shared role settings make a configuration difference between zones a useful first clue. | [ECS stopped task errors](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/stopped-task-errors.html) |
| The task starts, then is replaced repeatedly | Compare the container and load balancer health evidence with the service events and task stop reason. Identify whether application health or an essential container exit triggers replacement. | [ECS stopped task errors](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/stopped-task-errors.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS Fargate](https://www.youtube.com/watch?v=4CHu1ErN51o) | Amazon Web Services | 2019-04 | **Service overview.** Relationship between Fargate and a container orchestrator. |
| [AWS Fargate: Serverless Container Management](https://aws.amazon.com/video/watch/ef7b705bd03/) | Amazon Web Services | 2024-11 | **Container sizing.** Container sizing and orchestration considerations. |
| [AWS EC2 on ECS vs Fargate \| Whats the Difference and When To Use What?](https://www.youtube.com/watch?v=DVrGXjjkpig) | Be A Better Dev | 2021-11 | **Compute model comparison.** Independent comparison of host ownership, scheduling, and fit. |
| [Deploy a Production Microservices App on AWS ECS Fargate \| Private Subnets, ALB & RDS PostgreSQL](https://www.youtube.com/watch?v=OGAKPr_UfB0) | RealWorldDevOps | 2026-05 | **Private-subnet project.** Trace which components face the load balancer and which stay in private subnets. |
| [Tutorial - AWS ECS Fargate: Alternativa ao NAT Gateway - VPC Endpoints](https://www.youtube.com/watch?v=68cERUTP2kE) | Cleber Gasparoto | 2023-01 | **Private dependencies.** Follow image and service connectivity through endpoints. This walkthrough is in Portuguese. |
| [Amazon ECS: ECS Capacity Provider Overview \| Amazon Web Services](https://www.youtube.com/watch?v=mVRhgze0gGU) | Amazon Web Services | 2023-10 | Review how an ECS service uses capacity providers. Compare workload placement and replacement on Fargate and Fargate Spot. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Find runtime compatibility, network mode, CPU and memory, and the execution and application roles in an ECS task definition. | [CloudFormation ECS task definition](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecs-taskdefinition.html) |
| Terraform AWS provider | Review ECS task CPU, memory, execution role and task role alongside the service networking and intended capacity provider. | [Terraform ecs_task_definition](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_task_definition) |
| AWS CLI and SDK | Read stoppedReason, stopCode and container reason. Correlate those fields with ECS service events and private subnet access to image registries and logs. | [CLI describe-tasks](https://docs.aws.amazon.com/cli/latest/reference/ecs/describe-tasks.html) · [Boto3 ecs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ecs.html) |
| CI/CD or operational review | Review a fictional service replacement and an interrupted worker. Confirm healthy application capacity and test that interrupted work can resume without writing a duplicate result. | [Fargate capacity providers](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Execution and application role boundaries | Keep ECS task execution permissions for operations such as pulling images separate from the task role used by application code. Scope application permissions and grant network access to required destinations. [ECS task IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Explain where scheduling ends and Fargate compute begins. | Identify the scheduler's responsibility and which compute and networking settings Fargate supplies. |
| 2 | Trace an ECS task's path to its registry and storage. | Show how permissions and private networking jointly enable logs and image pulls. |
| 3 | Choose sizing and interruption handling for the reporting worker. | Document resource sizes and the retry behavior for an interrupted reporting task. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) · [FAQ](https://aws.amazon.com/fargate/faqs/)
- [EKS on Fargate](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html) · [Pricing and cost reference](https://aws.amazon.com/fargate/pricing/)
