# AWS Serverless Application Repository

[Compute](README.md) · [AWS Serverless Application Model](aws-serverless-application-model.md) · [AWS Lambda](aws-lambda.md)

The Serverless Application Repository (SAR) distributes deployable serverless applications. Use a fictional shared processing component to study publishing, version selection, and review of downstream resources. References reviewed December 9, 2026.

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
| Version and deployment authority | Review application sharing separately from deployment permissions. A caller able to discover an application can still lack privileges or sufficient capabilities to create its resources. | [AWS documentation](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/serverlessrepo-consuming-applications.html) |

### Design example

**Verification** Design exercise.

A central platform team publishes an application that generates record summaries. Two internal application teams adopt the release through a SAM template, and the platform team wants to add a new permission in the next version.

| Decision | Review outcome |
| --- | --- |
| Who can publish and see it? | The build team publishes versioned artifacts. The platform owner controls application visibility and shares with intended adopters only. |
| Which release do adopters consume? | Pin the reviewed semantic version in the consuming template. Read the version's parameters and requested IAM capabilities before allowing an upgrade. |
| What does rollback mean? | Revert to a known-good version only after checking changes to persistent resources and outputs. Inspect whether replacement or deletion would affect data created by the newer release. |

Treat the repository as the distribution channel. The repository stores the application definition and versions, while the adopter's CloudFormation deployment creates resources that need their own security, cost, and recovery review.

[Publishing applications](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/serverlessrepo-publishing-applications.html) · [Deploying applications](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/serverlessrepo-consuming-applications.html)

## Development and troubleshooting tools

Distinguish a publication visibility error from a CloudFormation deployment failure. Check the exact application version, access policy, template parameters, and requested capabilities. [SAR Developer Guide](https://docs.aws.amazon.com/serverlessrepo/)

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The application is visible but deployment does not start | Check the specific version, input parameters, and required capabilities. The deployment identity still needs permission for CloudFormation and supported downstream operations. | [Deploying applications](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/serverlessrepo-consuming-applications.html) |
| A version upgrade requests an additional IAM capability | Compare the old and new publisher templates before acknowledging the capability. Identify which additional resource or permission caused the change. | [Using SAM with the repository](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/using-aws-sam.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent Launchpad 2017 - AWS Serverless Application Repository](https://www.youtube.com/watch?v=3KqAaXD72Tg) | Amazon Web Services | 2017-12 | **Service overview.** Publisher and consumer model. Treat the older interface as illustrative. |
| [AWS re:Invent 2017: NEW LAUNCH! AWS Serverless Application Repository (SRV215)](https://www.youtube.com/watch?v=ZguvcM_wqoo) | Amazon Web Services | 2017-12 | **Publishing and adoption.** Use the full launch-era session for the publication and consumption model. Check current docs for the workflow. |
| [Deep Dive into AWS SAM](https://www.youtube.com/watch?v=CIdUU6rNdk4) | Amazon Web Services | 2019-02 | **Related template authoring.** Background on authoring and reviewing the SAM templates that repository applications package. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS SAM and CloudFormation | Review publisher and application identity, semantic version, parameters and the resources created by the nested application. | [CloudFormation nested serverless application](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-resource-application.html) |
| Terraform AWS provider | Pin the application version and review stack parameters and any IAM capabilities. Compare the publisher template at each proposed version. | [Terraform serverlessapplicationrepository_cloudformation_stack](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/serverlessapplicationrepository_cloudformation_stack) |
| AWS CLI and SDK | Review publisher details, the selected semantic version and capability requirements before consuming the application. | [CLI get-application](https://docs.aws.amazon.com/cli/latest/reference/serverlessrepo/get-application.html) · [Boto3 serverlessrepo](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/serverlessrepo.html) |
| CI/CD or operational review | Review a fictional version upgrade as a dependency change. Check the template, artifacts, IAM capabilities and parameter differences before allowing the nested stack to update. | [Using SAM with the Serverless Application Repository](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/using-aws-sam.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Publisher identity, artifacts and IAM capabilities | Review who publishes the application, its version, the template and artifacts, and any capabilities that create IAM resources. Grant publishing and consumption independently. [SAR Developer Guide](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/what-is-serverlessrepo.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Distinguish SAM authoring from SAR publication and consumption. | Trace the template from source through publishing to a consumer's nested application. |
| 2 | Explain why a pinned semantic version helps rollout review. | Show what dependency identity and version must be reviewed before changing a deployment. |
| 3 | Define checks before allowing a shared application to create resources. | List parameter, IAM capability and artifact checks for adoption. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/what-is-serverlessrepo.html) · [FAQ](https://aws.amazon.com/serverless/serverlessrepo/faqs/)
- [SAR Developer Guide](https://docs.aws.amazon.com/serverlessrepo/latest/devguide/what-is-serverlessrepo.html) · [Pricing and cost reference](https://aws.amazon.com/serverless/serverlessrepo/faqs/)
