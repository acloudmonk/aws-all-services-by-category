# Amazon EMR

[Analytics](README.md) · [AWS Glue](aws-glue.md) · [Amazon Redshift](amazon-redshift.md) · [Amazon EKS](../containers/amazon-eks.md)

Amazon EMR runs distributed data workloads such as Spark across EMR on EC2, EMR on EKS, or EMR Serverless. The deployment model determines which infrastructure and runtime settings the team owns. Select a Spark deployment model and trace a batch job's capacity, data access and output behavior. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/emr/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/emr/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/emr/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/emr.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-gs.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Deployment and operating model](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html) | Compare EMR on EC2, EMR on EKS and EMR Serverless against Spark workload duration, ownership, dependencies and load. Validate feature and version fit. |
| [Job and output model](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless.html) | Choose runtime configuration and job role and plan how output is published. Review Spark data distribution and retry behavior for the chosen engine and deployment model. |

### Recompute a monthly checkout aggregate

**Design exercise** using fictional inputs.

A fictional team must join curated checkout partitions and a reviewed product dimension for an irregular monthly report.

Model a Spark batch with explicit date filters and a stable join key. Validate input grain and inspect whether a popular category would create skew. Publish through a versioned output path and separately approve the replacement.

EMR Serverless can suit irregular work if its runtime options fit. A long-running cluster needs capacity and lifecycle ownership and may suit continuously shared work.

Use three daily input partitions and a dimension with two rows for one product key. The input-grain check should stop the join before that key doubles the reported amount. Compare input count, output grain and the published version during retry.

The fixture produces one row per report day and product group and a failed run leaves the previous report available.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Most tasks finish while a few run much longer | Inspect Spark stage and task metrics, input partition size and key distribution. Compare skew and shuffle with capacity limits before changing worker sizing. | [AWS guidance](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-troubleshoot.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

The EMR on EKS recording uses an older release. Check the EKS integration and runtime documentation before comparing it with current EMR Serverless.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing EMR Serverless \| Amazon Web Services](https://www.youtube.com/watch?v=iBDi6qFqG68) | Amazon Web Services | 2021-11 | Understand the EMR Serverless deployment model. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Supports You \| Reducing Costs with EMR Serverless Design Patterns](https://www.youtube.com/watch?v=-4Kk3LvtqO8) | Amazon Web Services | 2022-11 | Study how EMR deployment and worker choices affect cost. |
| [AWS re:Invent 2020: Run Spark on Kubernetes with Amazon EMR on Amazon EKS](https://www.youtube.com/watch?v=ANq4g01iLMM) | AWS Events | 2021-02 | See the EMR on EKS deployment model. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Manage and Monitor Amazon EMR Cluster](https://www.youtube.com/watch?v=-iVGPuKqNaM) | Amazon Web Services | 2020-07 | Follow monitoring and lifecycle choices on a managed EMR cluster. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Pin release and dependency versions and review job role, maximum capacity and output paths together. Keep fixture joins and report checks versioned. | [EMR Serverless job runs](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved emr design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-emr-cluster.html) |
| Terraform AWS provider | Review cluster release, bootstrap assumptions and where application artifacts and output live. | [Terraform emr_cluster](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/emr_cluster) |
| AWS CLI and SDK | Inspect the request and response for `describe-cluster`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-cluster](https://docs.aws.amazon.com/cli/latest/reference/emr/describe-cluster.html) · [Boto3 emr](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/emr.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [EMR Serverless job runs](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/jobs.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope job roles and environment access. Assign responsibility for submitted code, runtime patching, transient data and cleanup and rollback. [EMR security](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare three Spark operating models. |
| 2 | Work through the example | Locate a skewed join key in sample data. |
| 3 | Check operational evidence | Decide which output becomes authoritative after a retry. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html) for the service model and capabilities.
- [Deployment and operating model](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html) for the first design decision.
- [Job and output model](https://docs.aws.amazon.com/emr/latest/EMR-Serverless-UserGuide/emr-serverless.html) for the next workflow or operating concern.
