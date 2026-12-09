# AWS App Runner

[Compute](README.md) · [AWS Fargate](aws-fargate.md) · [AWS Elastic Beanstalk](aws-elastic-beanstalk.md)

App Runner operated a web service from source code or a container image with managed build, deployment, and request handling. AWS closed the service to new customers on April 30, 2026. Study this page for existing workloads and architecture comparisons. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/apprunner/) · [User guide](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html) · [FAQ](https://aws.amazon.com/apprunner/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/apprunner/pricing/) | Existing workloads should model provisioned and active capacity, builds where applicable, and downstream resources. Review the current availability notice before planning a deployment. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/apprunner.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/apprunner/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Source or image | A source deployment needs build and start settings. An image deployment consumes a prebuilt image that must start the web process and listen on the configured port. | [App Runner overview](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html) |
| Health and scaling | Review health checks, instance size, and auto scaling for a request-driven service. Separate application startup from steady-state request handling. | [Developer Guide](https://docs.aws.amazon.com/apprunner/) |
| Migration decision | Inventory the service URL, custom domains, dependencies, secrets, and VPC access before selecting an alternative such as Amazon ECS Express Mode. | [Availability and migration guidance](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html) |
| Outbound VPC access | A VPC connector routes application outbound traffic through selected subnets. Treat access to a private dependency and access to public destinations as separate paths. The connector does not make an incoming service endpoint private. | [AWS documentation](https://docs.aws.amazon.com/apprunner/latest/dg/network-vpc.html) |

### Design example

**Verification** Design exercise.

An existing App Runner service exposes the reporting API over HTTPS and calls a private database. Its replacement must keep the request contract and resolve the same dependency. Work through the AWS migration guidance before choosing the destination.

| Migration decision | What to preserve or verify |
| --- | --- |
| Image and workload identity | Record the exact deployable image, listening port, health path, and workload permissions. Verify that the replacement's role can access the same dependency without reusing long-lived credentials. |
| Routing and failures | Define the public entry point and the private database path separately. Test health from the new entry point and check that the database allows traffic from the replacement network configuration. |
| Metrics and cutover | Check the error rate and latency, review any custom domain or certificate changes, and agree on the rollback point before moving production traffic. Keep the existing endpoint available while cutover is reversible. |

AWS closed App Runner to new customers. For a new design, compare the recommended ECS Express Mode option with the team's need for HTTP ingress, application scaling, network visibility, and deployment ownership. Existing service documentation is useful for migration inventory and troubleshooting.

[App Runner availability and migration guidance](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)

## Development and troubleshooting tools

For a deployment failure, separate image access or build issues from application startup, port, and health-check failures. For a private dependency, check the service's outbound networking configuration. [App Runner Developer Guide](https://docs.aws.amazon.com/apprunner/)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Health checks fail after replacing the image | Check the configured port and path against the new container. A successful image pull only verifies the artifact, and an unhealthy process can still prevent deployment. | [App Runner Developer Guide](https://docs.aws.amazon.com/apprunner/) |
| The service is healthy but a private dependency times out | Review whether the VPC connector selects the intended subnets and whether its security group, routes and dependency firewall allow the outbound path. | [App Runner outbound VPC access](https://docs.aws.amazon.com/apprunner/latest/dg/network-vpc.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Deploy Web App with AWS App Runner](https://aws.amazon.com/video/watch/5ff9f227de2/) | Amazon Web Services | 2024-11 | **Existing deployment.** Legacy service workflow and deployment settings. |
| [AWS App Runner Explained \| Overview and Console Walkthrough](https://www.youtube.com/watch?v=TKirecwhJ2c) | Be A Better Dev | 2021-05 | **Service walkthrough.** Independent explanation of source and image-based deployment. |
| [Build production-ready applications with Amazon ECS Express Mode](https://www.youtube.com/watch?v=z9JUEQjpGgY) | Containers from the Couch | 2025-11 | **Migration destination.** Evaluate the AWS-recommended destination’s service setup, ingress, and deployment model. This covers the target platform. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Read how a service definition captures source configuration, runtime sizing, networking, and health checks. Use those settings as input to a migration plan. | [CloudFormation App Runner service](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-apprunner-service.html) |
| Terraform AWS provider | For an eligible existing service, read source, auto scaling and VPC connector settings to inventory the workload before migration. | [Terraform apprunner_service](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/apprunner_service) |
| AWS CLI and SDK | Read service status, health settings, image or source configuration and outbound networking. Compare those fields with the intended replacement contract. | [CLI describe-service](https://docs.aws.amazon.com/cli/latest/reference/apprunner/describe-service.html) · [Boto3 apprunner](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/apprunner.html) |
| CI/CD or operational review | Use a fictional HTTPS API and private dependency to compare a replacement endpoint with the original. Review health, DNS, permission boundaries and when to reverse the cutover. | [App Runner availability and migration guidance](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Artifact access and migration ownership | Distinguish the permissions needed to retrieve a build artifact from the workload role used by the running app. Inventory public or private ingress and connectivity requirements before changing platforms. [App Runner availability and migration guidance](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Describe how an existing image moves from a registry to a running service. | Trace image access, process startup and health approval for the existing service. |
| 2 | Find common failure points for a service with a private dependency. | Separate container health, outbound VPC access and private dependency authorization. |
| 3 | Compare migration options and document a rollback. | Identify the cutover and rollback criteria for the existing endpoint. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html) · [FAQ](https://aws.amazon.com/apprunner/faqs/)
- [App Runner overview](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html) · [Pricing and cost reference](https://aws.amazon.com/apprunner/pricing/)
