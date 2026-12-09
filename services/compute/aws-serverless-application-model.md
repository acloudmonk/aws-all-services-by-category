# AWS Serverless Application Model (AWS SAM)

[Compute](README.md) · [AWS Lambda](aws-lambda.md) · [AWS Serverless Application Repository](aws-serverless-application-repository.md)

AWS SAM is a framework for describing serverless infrastructure and a CLI for developing it. Use a fictional event-driven application to learn how shorthand templates expand into CloudFormation resources. References reviewed December 9, 2026.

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
| Validation layers | SAM validation can identify structural template problems. A locally invoked function helps inspect handler behavior against a sample event. Neither checks the permissions of a deployed stack or its live event delivery path. | [AWS documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) |

### Design example

**Verification** Design exercise.

The reporting team wants to define its S3-triggered Lambda indexer as code. Think through three layers: the SAM template the team reviews, the expanded CloudFormation resources, and the function invocation at runtime.

| Review question | What the team checks |
| --- | --- |
| What is declared in SAM? | Declare the function, event configuration, runtime, and output settings. Identify the bucket and object prefix in scope. For an S3 event authored directly through SAM, review the requirement that the bucket be declared in the same template. |
| What will CloudFormation create or modify? | Review the generated function, invocation permission, role or policies, and event source resources. Where an existing bucket must integrate without being owned by the new template, design that integration explicitly rather than relying on the same shorthand. |
| What would local validation establish? | Check template syntax and inspect the handler against a fictional notification. Review the resolved IAM and event relationships on paper. Write down which exact behaviors would require a permitted cloud validation in another project. |

SAM template validation is an authoring step. Release review still needs to account for changes to generated roles, event filters, and the deletion or replacement behavior of underlying resources.

[SAM S3 event source](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-property-function-s3.html) · [SAM local invocation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-local-invoke.html)

## Development and troubleshooting tools

Separate template/schema errors, local runtime or dependency errors, and CloudFormation failures. Inspect the transform and generated resources to identify which underlying service would report a configuration or permissions error. [SAM validate command](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Handler works with a local event file but the design has no invocation path | Review the expanded event source and permissions model. Local invocation proves the handler can process an input, while the event infrastructure controls whether that input reaches it. | [SAM template specification](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html) |
| The template validates but generates a broader role than intended | Inspect generated resource behavior and policy template expansion. Verify permissions for the function role and distinct permissions for the event source. | [Generated SAM resources](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-generated-resources.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with AWS SAM](https://www.youtube.com/watch?v=1dzihtC5LJ0) | Amazon Web Services | 2018-11 | **Template overview.** Official introduction to SAM templates and the CLI. Review current command syntax in the docs. |
| [Mastering the AWS Serverless Application Model (AWS SAM) - AWS Online Tech Talks](https://www.youtube.com/watch?v=QBBewrKR1qg) | AWS Developers | 2020-09 | **Development workflow.** Topic-specific view of the developer and deployment workflow. |
| [AWS SAM Tutorial (with a Lambda Example!)](https://www.youtube.com/watch?v=MipjLaTp5nA) | Be A Better Dev | 2021-01 | **Lambda application walkthrough.** Follow how the template connects application code and function configuration. |
| [How To Test your AWS Lambda Locally with SAM](https://www.youtube.com/watch?v=AUQRyl1SNcU) | Be A Better Dev | 2021-04 | **Local validation.** See how a sample event exercises a handler and where local testing fits in the workflow. |
| [CI/CD for AWS Lambda + API Gateway with GitHub Actions \| Deploy on Merge to main (OIDC + SAM)](https://www.youtube.com/watch?v=yQNUDzTrGak) | RegularPython | 2025-08 | Trace a SAM delivery pipeline from validation to deployment. Review the repository trust condition and distinguish the GitHub workflow role from the Lambda execution role. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS SAM and CloudFormation | Inspect the generated CloudFormation resources, invocation permissions and scoped roles before deploying a template. | [AWS SAM specification](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification.html) |
| AWS SAM CLI | Use a local event fixture with an isolated handler or mocked dependencies. Separate handler output from permissions, event delivery and managed runtime behavior. | [SAM CLI sam local invoke](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-local-invoke.html) |
| CI/CD or operational review | Use `sam validate --lint` for template checks and review a synthetic event fixture. Use the generated resource specification to inspect the permissions and event wiring. | [SAM CLI sam validate](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Generated permissions and deployment authority | Review generated roles and event invocation permissions. Use explicit, scoped policies when a shorthand grant is broader than expected, and keep real secrets out of templates and local event files. [SAM policy templates](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-policy-templates.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Identify the transform and three underlying resources in a sample template. | Trace SAM shorthand to three concrete CloudFormation resources. |
| 2 | Describe what local invocation can and cannot verify. | Describe which handler behavior a fixture exercises and which deployment checks still require separate design review. |
| 3 | Explain the difference between deployment authority and a function execution role. | Name which principal can create resources and which role the function assumes. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) · [FAQ](https://aws.amazon.com/serverless/sam/faqs/)
- [SAM template anatomy](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html) · [Pricing and cost reference](https://aws.amazon.com/lambda/pricing/)
