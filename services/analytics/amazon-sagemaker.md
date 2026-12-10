# Amazon SageMaker

[Analytics](README.md) · [Amazon DataZone](amazon-datazone.md) · [AWS Glue](aws-glue.md) · [Amazon Redshift](amazon-redshift.md)

Amazon SageMaker brings data, analytics, and AI workflows into a unified platform. SageMaker Unified Studio provides a workspace for projects across underlying services. SageMaker AI is a related service for model development, training, and inference. Review how a unified project organizes approved analytics data, identities and SQL or notebook tooling. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/next-generation-sagemaker/latest/userguide/what-is-sagemaker.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/sagemaker/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/sagemaker/pricing/) | Identify billable usage and charges for connected services. |
| [SageMaker Catalog API reference](https://docs.aws.amazon.com/datazone/latest/APIReference/Welcome.html) | Review catalog operations exposed through the Amazon DataZone API. |
| [SageMaker Unified Studio user guide](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/) | Follow project, discovery, and analysis workflows. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Domain and project workflow](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/adminguide/) | Review domain and project setup, which tools an approved project exposes and how identities reach data and compute. |
| [Unified discovery and compute](https://docs.aws.amazon.com/next-generation-sagemaker/latest/userguide/what-is-sagemaker.html) | Use discovery and governed access before selecting SQL, notebook or processing resources. Track access, billing and ownership at the integrated-service boundary. |

### Set up a fictional reporting project

**Design exercise** using fictional inputs.

Finance and data engineering want a shared workspace for the same curated checkout snapshot. A notebook and warehouse view need consistent metadata and access.

Model one approved project and dataset subscription, choose the supported query environment, and keep schema, result grain, and role identity reviewable. Record tool and underlying-service ownership.

A shared workspace reduces switching between services and still needs a deliberate access model, compute budget and artifact versioning.

Use a project owner, Finance analyst, and refresh identity as separate roles in the review. A successful catalog search establishes discoverability. For the first query, verify the analytics engine's access to the approved table and check how an unapproved project would fail.

The fixture shows an analyst using the approved checkout table and a producer refreshing it through controlled identities. The expected metric remains two USD orders.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Asset appears but a notebook or query cannot read it | Check project environment, asset subscription and fulfilled grant, and the selected compute service's role and supported data connection. | [AWS guidance](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/userguide/) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon SageMaker Unified Studio Overview \| Amazon Web Services](https://www.youtube.com/watch?v=f9Xhj635neM) | Amazon Web Services | 2025-03 | Orient yourself to the Unified Studio workspace. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon SageMaker demo: Semantic search capabilities \| Amazon Web Services](https://www.youtube.com/watch?v=14IgTPKc1fo) | Amazon Web Services | 2026-09 | See semantic search applied to catalog discovery. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon SageMaker demo: Data discovery \| Amazon Web Services](https://www.youtube.com/watch?v=FkrMtW01PQY) | Amazon Web Services | 2026-09 | Follow the data-discovery workflow in a unified project. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review domain and project profile configuration, deployment permissions and access paths. Keep data model and workload checks testable as fixtures. | [SageMaker Unified Studio administration](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/adminguide/) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved sagemaker design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-sagemaker-domain.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform sagemaker_domain](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/sagemaker_domain) |
| AWS CLI and SDK | Inspect the request and response for `describe-domain`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-domain](https://docs.aws.amazon.com/cli/latest/reference/sagemaker/describe-domain.html) · [Boto3 sagemaker](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sagemaker.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [SageMaker Unified Studio administration](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/adminguide/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign owners for workspace access, compute, catalog publication and spend. Keep scientific or personal data out of generic analytics examples. [SageMaker Unified Studio security](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/adminguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map a project to catalog and compute. |
| 2 | Work through the example | Separate visibility from permission in a failure example. |
| 3 | Check operational evidence | Choose evidence needed for a reviewed refresh. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/next-generation-sagemaker/latest/userguide/what-is-sagemaker.html) for the service model and capabilities.
- [Domain and project workflow](https://docs.aws.amazon.com/sagemaker-unified-studio/latest/adminguide/) for the first design decision.
- [Unified discovery and compute](https://docs.aws.amazon.com/next-generation-sagemaker/latest/userguide/what-is-sagemaker.html) for the next workflow or operating concern.
