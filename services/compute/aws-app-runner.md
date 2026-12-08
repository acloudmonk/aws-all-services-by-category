# AWS App Runner

[Compute](README.md) · [AWS Fargate](aws-fargate.md) · [AWS Elastic Beanstalk](aws-elastic-beanstalk.md)

App Runner operated a web service from source code or a container image with managed build, deployment, and request handling. AWS closed the service to new customers on April 30, 2026. Study this page for existing workloads and architecture comparisons. References reviewed December 8, 2026.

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

### Design example

A legacy reporting API runs on App Runner and reads a private data source. Sketch a replacement with the same DNS name and access profile. Define a health check, a cutover plan, and a way to return traffic if the new endpoint fails.

## Development and troubleshooting tools

For a deployment failure, separate image access or build issues from application startup, port, and health-check failures. For a private dependency, check the service's outbound networking configuration. [App Runner Developer Guide](https://docs.aws.amazon.com/apprunner/)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [Deploy a web app with AWS App Runner](https://aws.amazon.com/video/watch/5ff9f227de2/) | Amazon Web Services | Legacy service workflow and deployment settings. |
| [App Runner overview and console walkthrough](https://www.youtube.com/watch?v=TKirecwhJ2c) | Be A Better Dev | Independent explanation of source and image-based deployment. |

## DevOps and infrastructure as code

Read how a service definition captures source configuration, runtime sizing, networking, and health checks. Use those settings as input to a migration plan. [CloudFormation App Runner service](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-apprunner-service.html)

## Security and enterprise architecture

Distinguish the permissions needed to retrieve a build artifact from the workload role used by the running app. Inventory public or private ingress and connectivity requirements before changing platforms. [App Runner availability and migration guidance](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)

## Study plan

1. Describe how an existing image moves from a registry to a running service.
2. Find common failure points for a service with a private dependency.
3. Compare migration options and document a rollback.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html) · [FAQ](https://aws.amazon.com/apprunner/faqs/)
- [App Runner overview](https://docs.aws.amazon.com/apprunner/latest/dg/what-is-apprunner.html) · [Pricing and cost reference](https://aws.amazon.com/apprunner/pricing/)
