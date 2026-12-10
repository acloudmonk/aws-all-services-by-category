# Amazon Elastic Container Service (ECS)

[Containers](README.md) · [Amazon ECR](amazon-ecr.md) · [AWS Fargate](../compute/aws-fargate.md) · [Amazon EKS](amazon-eks.md) · [Amazon SQS](../application-integration/amazon-sqs.md) · [AWS Step Functions](../application-integration/aws-step-functions.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon ECS runs containers as tasks and keeps services at their desired task count. Learn to choose how a service gets capacity, give the scheduler and application the right permissions, and trace a deployment from image pull through worker readiness and recovery. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [ECS overview](https://aws.amazon.com/ecs/) · [Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html) · [FAQ](https://aws.amazon.com/ecs/faqs/) | Learn tasks, services, capacity, and deployment features. |
| [Getting started with ECS on Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/getting-started-fargate.html) · [API reference](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/Welcome.html) · [CLI reference](https://docs.aws.amazon.com/cli/latest/reference/ecs/) | Review service and task definition configuration. Use documented workflows as reading material. |
| [ECS pricing](https://aws.amazon.com/ecs/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ecs-service.html) | Check task, networking, and capacity quotas and estimate compute, storage, logging, and network costs. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html) · [Services](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_services.html) | A task definition revision describes containers, resources, networking, and runtime roles. A service launches or replaces tasks to reach its desired count. Standalone tasks suit jobs with a bounded lifetime. |
| [Capacity providers](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/clusters.html#capacity-providers) | Review Fargate, managed instances and self-managed EC2 capacity options according to AWS support and the operating responsibility required. Check architecture, CPU and memory, capacity shortages, and cost. |
| [Task and execution roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html) · [Fargate task networking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-task-networking.html) | Use a task execution role for platform actions such as private ECR pulls and configured log delivery, and a task role for the application SDK. Assign network reachability and IAM permissions separately. |
| [Service deployment strategies](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs_service-options.html) · [Deployment failure detection](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-failure-detection.html) | Choose an eligible strategy for the workload and its traffic model. Review minimum healthy capacity, parallel capacity, health checks, rollback prerequisites and alarm ownership. |
| [Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html) · [Backlog per task](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-queue.html) | Separate task scaling from infrastructure capacity. A queue worker can use a backlog-per-running-task signal and age of oldest message. Check the signal and scaling limits against downstream throughput. |
| [Service Connect](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-connect.html) | Consider managed service-to-service discovery for networked ECS services. The checkout worker in this example pulls from SQS and uses AWS APIs, so its request boundaries and alerts focus on the queue and worker. |

### Run a pool of checkout workers on ECS and Fargate

**Design exercise** using fictional inputs.

The fulfillment service receives accepted orders from a standard SQS queue and starts the existing Step Functions fulfillment workflow. ECR contains the approved D1 image. The design sets a minimum of two workers and checks that healthy capacity spans the intended Availability Zones. The worker acknowledges a message after a durable handoff and reconciles a repeated message using its stable event ID.

| Requirement or event | Design and expected outcome |
| --- | --- |
| Start workers | Use a Fargate service and a task definition pinned to D1. Give the execution role access to the approved image and logs. Give the task role the minimal queue, workflow and state permissions. |
| Handle a burst | Suppose 240 messages are visible and 4 tasks are running. The backlog is 60 per task. A target of 30 suggests roughly 8 tasks as a starting estimate with steady arrivals and capacity. Verify age, throughput, headroom and the dependency's limits before setting scaling bounds. |
| Deploy D2 | Use an ECS rolling deployment and a circuit breaker with rollback where supported. Review service healthy capacity and the application's ability to stop taking new work when it is shutting down. Keep D1 pullable. |
| Recover from partial processing | On stop or failure, preserve the correct visibility and acknowledgement behavior. A message that was never acknowledged can be received again. Reconcile the existing workflow execution before starting another side effect. |
| Roll back | Restore the last completed deployment or approved D1 task definition when deployment failure detection or the release procedure calls for it. Confirm that a queue backlog recovers after task health does. |

An ECS service places and replaces work while SQS buffers it. A rolling deployment can temporarily run two revisions. Both must understand the queue contract. A controlled canary for a pull-based worker needs a deliberate way to route or limit the new workers' message intake. [ECS deployment circuit breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html) · [SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Tasks stop with a pull or initialization failure | Read the stopped reason and service event. Verify configured image digest, task execution role, VPC egress or endpoints, and access to logs and secrets used during initialization. | [ECS stopped tasks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/stopped-task-errors.html) |
| Tasks run but fail to consume the queue | Check the application logs and credentials from the task role, then queue policy, Region and network path. Compare recent service changes before raising task count. | [Task IAM role](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html) |
| A deployment stalls or keeps replacing tasks | Compare desired, running and pending tasks, deployment events, container health, capacity, and alarm reasons. Identify whether a prior completed deployment is available for rollback. | [ECS service event messages](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-event-messages.html) |
| Backlog grows despite scaling | Compare work completed per task, visible and in-flight messages, oldest-message age, and workflow throttles. Use service and task metrics to distinguish a slow dependency from lack of workers. | [Container Insights for ECS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/deploy-container-insights-ECS.html) |

## Videos and training

Use public recordings as viewing material. Review current AWS, Kubernetes or Red Hat documentation for current defaults, feature support and interface details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon ECS Fargate \| AWS ECS Tutorial \| Deploy Tasks & Services \| Hands-On Step-by-Step Guide \| #06](https://www.youtube.com/watch?v=4nvNxRjPCRM) | Learn It Right Way | 2025-08 | Independent Fargate task and service walkthrough. |
| [AWS ECS Task Definitions Explained \| Roles, Environment Variables & Versions](https://www.youtube.com/watch?v=Ru5Gfo2n-IM) | CloudWolf AWS | 2025-11 | Task definition structure, revision selection, and roles. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS ECS IAM: Task Role vs Execution Role & Secrets Manager Deep Dive \| Cloud & DevOps](https://www.youtube.com/watch?v=wpFJekMhYLk) | DheerajTechInsight | 2026-05 | Differentiate task and execution permissions and review runtime secret handling. |
| [How do I allow Amazon ECS tasks to pull images from an Amazon ECR image repository?](https://www.youtube.com/watch?v=mEo9VncIX8Q) | Amazon Web Services | 2025-08 | Diagnose and configure ECS access to ECR image pulls. |
| [How can I configure Amazon ECS Service Auto Scaling on Fargate?](https://www.youtube.com/watch?v=x_HIHycU08Q) | Amazon Web Services | 2022-06 | Configure service Auto Scaling on Fargate and distinguish desired count from capacity. |
| [Circuit Breakers for Amazon ECS](https://www.youtube.com/watch?v=Y2Ez9M7A95Y) | Containers from the Couch | 2020-11 | Use deployment failure detection and trace a circuit-breaker rollback. |
| [Amazon ECS: ECS Service Connect \| Amazon Web Services](https://www.youtube.com/watch?v=bcjqcv9zLwU) | Amazon Web Services | 2023-12 | Follow service-to-service connectivity with ECS Service Connect. |
| [Amazon CloudWatch Container Insights - Enhanced observability on ECS \| Amazon Web Services](https://www.youtube.com/watch?v=mH3m4XixjRg) | Amazon Web Services | 2025-03 | Use enhanced Container Insights to examine ECS workload and task health. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Back to Basics: Deploying Code to ECS](https://www.youtube.com/watch?v=lC_fxY9uBrw) | Amazon Web Services | 2024-05 | Follow a release through a container deployment to ECS. |
| [How can I perform Blue/Green deployments for services hosted on Amazon ECS?](https://www.youtube.com/watch?v=G8sLVIfZveY) | Amazon Web Services | 2021-02 | Review an example blue/green rollout and check which deployment controller the example uses. |
| [AWS re:Invent 2025 - Deep Dive: ECS Managed Instances & Blue/Green for Resilient Services (CNS416)](https://www.youtube.com/watch?v=88PFI55eKzs) | AWS Events | 2025-12 | Explore ECS Managed Instances and blue/green strategies for resilient services. |
| [How to Deploy a Docker App to AWS using Elastic Container Service (ECS)](https://www.youtube.com/watch?v=zs3tyVgiBQQ) | Be A Better Dev | 2020-09 | Independent deployment project from Docker image to AWS ECS. |
| [The Complete Guide to ECS Blue/Green Deployments on AWS](https://www.youtube.com/watch?v=xnHD_dCzE_E) | AWS Developers | 2025-08 | Independent blue/green deployment walkthrough. Use the current ECS guide for eligible controller and target configuration. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the task definition image digest, `TaskRoleArn`, `ExecutionRoleArn`, network mode, CPU and memory, and logging. Review the service's capacity provider strategy, deployment settings, scaling target and network configuration together. Keep fixture inputs for duplicate messages, a failing image, and a failed rollout. Record the last approved task definition revision and its image before changing the service. | [CloudFormation ECS TaskDefinition](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecs-taskdefinition.html) · [CloudFormation ECS Service](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecs-service.html) |
| Terraform AWS provider | Review deployment settings, task definition revision and health checks together. Identify the revision to restore after a failed release. | [Terraform ecs_service](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/ecs_service) |
| AWS CLI and SDK | Read deployment status, desired count and task definition. Use service events and task stop evidence to diagnose a failed rollout. | [CLI describe-services](https://docs.aws.amazon.com/cli/latest/reference/ecs/describe-services.html) · [Boto3 ecs](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ecs.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation ECS TaskDefinition](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecs-taskdefinition.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | The platform team owns task capacity, network boundaries, image access, deployment settings, and observability. The workload team owns queue access, acknowledgement, side-effect idempotency, and application health. Keep the runtime private where possible, scope task permissions to its resources, and map service scale to the capacity of Step Functions and other dependencies. Capture task failure and queue age alerts in the rollback plan. [ECS security](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace an approved ECR digest to a task definition and a running Fargate task. |
| 2 | Work through the example | Separate permissions for an image pull and log delivery from permissions to receive SQS messages and start a workflow. |
| 3 | Check operational evidence | Estimate the task count for the burst, then name the dependency and health signals that could change it. |
| 4 | Compare trade-offs and recovery | Walk a failed D2 rollout and a repeated queue delivery to their independent recovery paths. |

## Start-here bookmarks

- [Task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definitions.html) for the worker contract.
- [ECS IAM roles](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/security-iam-roles.html) for task and startup permissions.
- [Deployment failure detection](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-failure-detection.html) for rollback decisions.
