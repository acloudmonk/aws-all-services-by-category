# AWS Elastic Beanstalk

[Compute](README.md) · [Amazon EC2](amazon-ec2.md) · [AWS App Runner](aws-app-runner.md)

Elastic Beanstalk deploys application versions to managed runtime environments backed by AWS resources. Use a fictional web app to study how platform versions, health, and rollout policies affect a deployment. References reviewed December 8, 2026.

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

### Design example

A team is replacing a web application version while preserving its database. Place persistent state outside the application environment and sketch a rollout with application health checks and a defined rollback trigger.

## Development and troubleshooting tools

If an environment turns unhealthy after a release, inspect deployment events, platform logs, and the load balancer health check. Compare the failing settings with the last known-good application and environment configuration. [Elastic Beanstalk troubleshooting](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/troubleshooting.html)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [Deploy ASP.NET Core on Elastic Beanstalk](https://aws.amazon.com/video/watch/bb4f4c5ba7c/) | Amazon Web Services | Official walkthrough of a platform deployment. |
| [Deploy a web application with Elastic Beanstalk](https://www.youtube.com/watch?v=Ht1COADOsNI) | Tiny Technical Tutorials | Independent console walkthrough of application and environment settings. |

## DevOps and infrastructure as code

Review environment configuration alongside source versions. Keep options reproducible so another environment can be created from the same application version. [CloudFormation Beanstalk environment](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elasticbeanstalk-environment.html)

## Security and enterprise architecture

Separate environment service permissions from instance workload permissions. Review supported platform versions, managed platform updates, secret handling, and how inbound traffic reaches the environment. [Elastic Beanstalk security](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/security.html)

## Study plan

1. Map an application version to the web and worker tiers.
2. Compare an all-at-once release with an immutable release.
3. Describe how to investigate a health-check regression.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/Welcome.html) · [FAQ](https://aws.amazon.com/elasticbeanstalk/faqs/)
- [Beanstalk concepts](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/concepts.html) · [Pricing and cost reference](https://aws.amazon.com/elasticbeanstalk/pricing/)
