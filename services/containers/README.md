# Containers

[All categories](../../README.md#categories) · [Learning roadmap](../../ROADMAP.md)

Start with [ECR](amazon-ecr.md) to approve a versioned image, then follow the checkout worker through [ECS](amazon-ecs.md) on [Fargate](../compute/aws-fargate.md). [EKS](amazon-eks.md) and [ROSA](red-hat-openshift-service-on-aws.md) use the same worker to explain Kubernetes and OpenShift operations. The queue and workflow follow the [Application Integration](../application-integration/README.md) checkout example.

## Services

Service names link to lessons as they are published. **Existing customers only** marks restricted onboarding. See the [AWS lifecycle sources](../../README.md#aws-sources) for details.

| S. No. | Service name | Description |
| ---: | --- | --- |
| 1 | [Amazon Elastic Container Registry (ECR)](amazon-ecr.md) | Stores and distributes container images and related artifacts to deployment environments. |
| 2 | [Amazon Elastic Container Service (ECS)](amazon-ecs.md) | Schedules and runs container tasks and services on AWS compute. |
| 3 | [Amazon Elastic Kubernetes Service (EKS)](amazon-eks.md) | Provides a managed Kubernetes control plane for deploying and operating containers. |
| 4 | [AWS App2Container](aws-app2container.md) | Analyzes existing applications and helps package them into containers for migration. |
| 5 | [AWS Fargate](../compute/aws-fargate.md) | Runs containers on ECS or EKS without operating an underlying fleet of servers. |
| 6 | [Red Hat OpenShift Service on AWS](red-hat-openshift-service-on-aws.md) | Runs Red Hat OpenShift as a managed platform on AWS. |

## Checkout worker designs

| Design | Managed components in this example | Work the application and platform teams own |
| --- | --- | --- |
| [ECS on Fargate](amazon-ecs.md) | ECS scheduling and Fargate compute | Task revisions, IAM roles, queue scaling, and rollback. |
| [EKS with managed node groups](amazon-eks.md) | Kubernetes control plane and managed node-group operations | Node and add-on choices, cluster access, Pod permissions, Deployment and queue-worker behavior. |
| [ROSA with hosted control planes](red-hat-openshift-service-on-aws.md) | Red Hat-managed hosted OpenShift control plane on AWS | Workload networking, projects and app permissions, image compatibility, rollout and escalation ownership. |
