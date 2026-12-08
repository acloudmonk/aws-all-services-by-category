# AWS Serverless Application Repository

[Compute](README.md) · [AWS Serverless Application Model](aws-serverless-application-model.md) · [AWS Lambda](aws-lambda.md)

The Serverless Application Repository (SAR) distributes deployable serverless applications. Use a fictional shared processing component to study publishing, version selection, and review of downstream resources. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/serverless/serverlessrepo/) · [User guide](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/what-is-serverlessrepo.html) · [FAQ](https://aws.amazon.com/serverless/serverlessrepo/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/serverless/serverlessrepo/faqs/) | AWS describes publication and use of the repository without an additional repository charge. Estimate the services created by the application and their usage. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/serverlessrepo.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/serverlessrepo/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Authoring and publishing | A publisher describes an application with a SAM template and application metadata. Review the difference between a publishable release and the stack an adopter creates. | [Publishing applications](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/serverlessrepo-publishing-applications.html) |
| Version and visibility | Pin the intended semantic version and review application sharing. A publication can be shared selectively or made public according to its resource policy and supported settings. | [SAR Developer Guide](https://docs.aws.amazon.com/serverlessrepo/) |
| Deployment review | Deployment creates AWS resources through CloudFormation. Review template parameters, dependencies, and requested capabilities before approving use. | [Deploying applications](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/serverlessrepo-consuming-applications.html) |

### Design example

A platform team packages an internal file-processing component. Propose a versioning scheme, an approval path for new parameters or IAM capabilities, and a rollback to the last reviewed release.

## Development and troubleshooting tools

Distinguish a publication visibility error from a CloudFormation deployment failure. Check the exact application version, access policy, template parameters, and requested capabilities. [SAR Developer Guide](https://docs.aws.amazon.com/serverlessrepo/)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [AWS Serverless Application Repository launch overview](https://www.youtube.com/watch?v=3KqAaXD72Tg) | Amazon Web Services | Publisher and consumer model. Treat the older interface as illustrative. |

## DevOps and infrastructure as code

Read how a parent SAM template points to an application and semantic version. Record defaults and permissions when reviewing a dependency upgrade. [CloudFormation nested serverless application](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-resource-application.html)

## Security and enterprise architecture

Review who publishes the application, its version, the template and artifacts, and any capabilities that create IAM resources. Grant publishing and consumption independently. [SAR Developer Guide](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/what-is-serverlessrepo.html)

## Study plan

1. Distinguish SAM authoring from SAR publication and consumption.
2. Explain why a pinned semantic version helps rollout review.
3. Define checks before allowing a shared application to create resources.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/what-is-serverlessrepo.html) · [FAQ](https://aws.amazon.com/serverless/serverlessrepo/faqs/)
- [SAR Developer Guide](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/what-is-serverlessrepo.html) · [Pricing and cost reference](https://aws.amazon.com/serverless/serverlessrepo/faqs/)
