# AWS Serverless Application Model (AWS SAM)

[Compute](README.md) · [AWS Lambda](aws-lambda.md) · [AWS Serverless Application Repository](aws-serverless-application-repository.md)

AWS SAM is a framework for describing serverless infrastructure and a CLI for developing it. Use a fictional event-driven application to learn how shorthand templates expand into CloudFormation resources. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/serverless/sam/) · [User guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) · [FAQ](https://aws.amazon.com/serverless/sam/faqs/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/lambda/pricing/) | SAM tooling does not have an independent compute price or endpoint. A deployed application uses the pricing, quotas, and endpoints of its underlying services. Review CloudFormation and workload service limits. |
| [Underlying AWS quotas](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cloudformation-limits.html) | Check the limits of the infrastructure that runs the workload. |
| [Technical reference](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html) | Review the configuration and operations relevant to the tool. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Transform and resources | The SAM transform expands serverless resource definitions into CloudFormation resources. Check what the shorthand creates for functions, events, APIs, and permissions. | [SAM template anatomy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html) |
| Local feedback | The SAM CLI can validate templates and support local invocation for suitable functions. Local behavior can help inspect logic and configuration while service integration behavior still needs a separate design review. | [SAM CLI command reference](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-command-reference.html) |
| Build and release | Build output describes the code and dependencies used by the deployment. Review generated infrastructure, artifacts, and the deployment permissions before deciding how a pipeline would promote a release. | [SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/) |

### Design example

Read the shape of a fictional template with an S3-triggered Lambda function and an output destination. Identify the function, invocation permission, execution role, and event source that the design requires.

## Development and troubleshooting tools

Separate template/schema errors, local runtime or dependency errors, and CloudFormation failures. Inspect the transform and generated resources to identify which underlying service would report a configuration or permissions error. [SAM validate command](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [Getting Started with AWS SAM](https://www.youtube.com/watch?v=1dzihtC5LJ0) | Amazon Web Services | Official introduction to SAM templates and the CLI. Review current command syntax in the docs. |
| [Mastering AWS SAM](https://www.youtube.com/watch?v=QBBewrKR1qg) | AWS Developers | Topic-specific view of the developer and deployment workflow. |

## DevOps and infrastructure as code

Read the generated resource and permission implications of each shorthand resource. Keep environment-specific values as references or parameters. [AWS SAM specification](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html)

## Security and enterprise architecture

Review generated roles and event invocation permissions. Use explicit, scoped policies when a shorthand grant is broader than expected, and keep real secrets out of templates and local event files. [SAM policy templates](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-policy-templates.html)

## Study plan

1. Identify the transform and three underlying resources in a sample template.
2. Describe what local invocation can and cannot verify.
3. Explain the difference between deployment authority and a function execution role.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) · [FAQ](https://aws.amazon.com/serverless/sam/faqs/)
- [SAM template anatomy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html) · [Pricing and cost reference](https://aws.amazon.com/lambda/pricing/)
