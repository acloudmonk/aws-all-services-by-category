# AWS Elastic Beanstalk

[Compute](README.md) · [Amazon EC2](amazon-ec2.md) · [AWS App Runner](aws-app-runner.md)

Elastic Beanstalk deploys application versions to managed runtime environments backed by AWS resources. Use a fictional web app to study how platform versions, health, and rollout policies affect a deployment. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/elasticbeanstalk/) · [User guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) · [FAQ](https://aws.amazon.com/elasticbeanstalk/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/elasticbeanstalk/pricing/) | Elastic Beanstalk adds no separate service charge. Estimate the resources that the selected environment runs, including instances, load balancers, and storage. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/elasticbeanstalk.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/elasticbeanstalk/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Versions and environments | An application can have multiple versions and environments. A version is a deployable bundle, and an environment supplies a specific runtime configuration and capacity. | [Beanstalk concepts](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts.html) |
| Environment tiers | A web server environment serves HTTP requests. A worker environment processes work from a queue configured for that tier. | [Elastic Beanstalk Developer Guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) |
| Release strategy | Choose a deployment policy based on capacity, failure isolation, and rollback requirements. Immutable and traffic-splitting policies use additional capacity during release. | [Deployment policies](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.rolling-version-deploy.html) |
| Application health versus infrastructure health | Review load balancer and application health signals along with platform events. A healthy instance can run an application version that fails to answer the configured health check. | [AWS documentation](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/health-enhanced.html) |

### Design example

**Verification** Design exercise.

A fictional reporting web app runs in a load-balanced environment with its database managed separately. The team wants a new release with a reversible traffic switch.

| Option | What changes during rollout |
| --- | --- |
| Rolling update | The existing environment replaces or updates batches of instances. Check capacity during each batch and how requests behave if old and new versions coexist. |
| Immutable deployment | Beanstalk launches new instances before replacing the old set. Check the temporary capacity and cost. The rollback boundary is the old fleet, as long as persistent state remains compatible. |
| Blue/green environments | Deploy to a second environment, check its health and dependencies, then switch user traffic using the supported environment URL swap. Plan for DNS caching and keep the original environment available during the verification window. |

An external database lets either environment continue to use the intended persistent state. If the release includes database changes, plan a schema transition compatible with both versions before assuming a traffic rollback also restores application behavior.

[Deployment policies](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.rolling-version-deploy.html) · [Blue/green deployments](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.CNAMESwap.html)

## Development and troubleshooting tools

If an environment turns unhealthy after a release, inspect deployment events, platform logs, and the load balancer health check. Compare the failing settings with the last known-good application and environment configuration. [Elastic Beanstalk troubleshooting](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/troubleshooting.html)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| New environment serves the health path but application requests fail | Check actual request routes, database access, and environment properties. A minimal health response can succeed while business requests depend on a missing resource. | [Enhanced health reporting](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/health-enhanced.html) |
| A rollout stalls after the new version is uploaded | Correlate environment events, deployment policy, enhanced health and application startup logs. Determine which instances have received the version. | [Elastic Beanstalk deployment policies](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.rolling-version-deploy.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Deploy ASP.NET Core on AWS Elastic Beanstalk](https://aws.amazon.com/video/watch/bb4f4c5ba7c/) | Amazon Web Services | 2024-11 | **Platform deployment.** Official walkthrough of a platform deployment. |
| [UPDATED - Deploy a Web Application Using Elastic Beanstalk \| AWS Tutorial for Beginners](https://www.youtube.com/watch?v=Ht1COADOsNI) | Tiny Technical Tutorials | 2025-02 | **Application walkthrough.** Independent console walkthrough of application and environment settings. |
| [AWS Elastic Beanstalk Deployment Policies Explained](https://www.youtube.com/watch?v=Lt5FNegTJLQ) | Advanced Tech Tutor (ATT) | 2026-08 | **Release policies.** Compare release policies by temporary capacity, exposure to bad versions, and rollback implications. |
| [AWS Elastic Beanstalk \| Blue-Green Deployment \| Elastic Beanstalk Deployment Using Blue-Green](https://www.youtube.com/watch?v=T1N2KwGxGsY) | K21Academy | 2021-03 | **Blue/green cutover.** Follow the two-environment release pattern and the traffic switch. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review environment configuration alongside source versions. Keep options reproducible so another environment can be created from the same application version. | [CloudFormation Beanstalk environment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticbeanstalk-environment.html) |
| Terraform AWS provider | Review the selected application version, platform, options and deployment policy together with environment-owned resources. | [Terraform elastic_beanstalk_environment](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/elastic_beanstalk_environment) |
| AWS CLI and SDK | Read environment events and deployment outcome alongside the named application version. Use health history to distinguish deployment and instance failures. | [CLI describe-events](https://docs.aws.amazon.com/cli/latest/reference/elasticbeanstalk/describe-events.html) · [Boto3 elasticbeanstalk](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/elasticbeanstalk.html) |
| CI/CD or operational review | Review compatibility, application health and rollback for a fictional version. Keep the previous artifact and define when to switch back from an immutable or blue/green release. | [Elastic Beanstalk deployment policies](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.rolling-version-deploy.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Service permissions, instance roles and updates | Separate environment service permissions from instance workload permissions. Review supported platform versions, managed platform updates, secret handling, and how inbound traffic reaches the environment. [Elastic Beanstalk security](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Map an application version to the web and worker tiers. | Identify the artifact and configuration each tier runs. |
| 2 | Compare an all-at-once release with an immutable release. | Explain the capacity, downtime and rollback trade-offs for the selected policy. |
| 3 | Describe how to investigate a health-check regression. | Identify the first signal separating a failed deployment from an unhealthy application. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) · [FAQ](https://aws.amazon.com/elasticbeanstalk/faqs/)
- [Beanstalk concepts](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts.html) · [Pricing and cost reference](https://aws.amazon.com/elasticbeanstalk/pricing/)
