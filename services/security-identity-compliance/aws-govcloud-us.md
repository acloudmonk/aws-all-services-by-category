# AWS GovCloud (US)

[Security, Identity & Compliance](README.md) · [AWS IAM](aws-iam.md) · [AWS Organizations](../management-governance/aws-organizations.md) · [AWS Artifact](aws-artifact.md)

AWS GovCloud (US) is an isolated AWS partition for eligible workloads and customers. Learn to compare service availability, identity and endpoint boundaries, and to design a migration with approved data flows.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [GovCloud User Guide](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/whatis.html) | Understand the separate AWS partition, account linkage and operating model. |
| [FAQ and eligibility](https://aws.amazon.com/govcloud-us/faqs/) | Check eligibility, access and data-handling requirements. |
| [Product details and pricing](https://aws.amazon.com/govcloud-us/details/) | Review AWS GovCloud offerings and pricing guidance. |
| [Differences from standard Regions](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-differences.html) | Compare service and feature behavior with commercial AWS Regions. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Partition and identity | Recognize the GovCloud partition and its separate identities, ARN namespace and service endpoints. Review the linked account model and the allowed administrative workflow. | [GovCloud partition and service differences](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-differences.html) |
| Service design | Check support for the required service and feature in the intended GovCloud Region. Evaluate any dependency that crosses a partition boundary and use environment-specific criteria before migrating. | [GovCloud endpoints](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/using-govcloud-endpoints.html) |
| Compliance evidence | Map eligibility and data handling to the organization’s requirements. Confirm the services and controls actually used and collect approved evidence for the customer-operated parts. | [GovCloud overview](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/whatis.html) |

### Review a fictional regulated workload migration

**Verification** Design exercise.

- **Requirements.** A service stores regulated files and relies on a processing feature used in a standard Region.
- **Design.** Create a dependency list with GovCloud availability and partition behavior. Assign an owner to approve outbound data flows and test a fictional alternate feature.
- **Trade-off.** Partition separation supports isolation, while migration requires verifying services and operating prerequisites individually.
- **Expected result.** One unavailable feature becomes a design blocker and a separate data flow awaits approval.

| Observation | First check or decision |
| --- | --- |
| Commercial service feature absent in GovCloud | Hold that dependency until an approved design resolves it |
| Template synthesizes an ordinary commercial ARN | Correct partition-aware references |
| Cross-partition data flow | Send data-flow scope for approval |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A deployment references the wrong partition | Check synthesized ARNs, endpoints and credential profile before retrying. | [GovCloud partition and service differences](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-differences.html) |
| A service exists but a feature is missing | Compare documented differences and Regional service support. | [GovCloud endpoints](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/using-govcloud-endpoints.html) |
| Audit evidence is incomplete | Compare approved data flows, services used and workload control ownership. | [GovCloud overview](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/whatis.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS GovCloud (US) Regions \| AWS Public Sector](https://www.youtube.com/watch?v=koVXGP-95OE) | AWS Public Sector | 2020-08 | Identify the partition and common workload considerations. |
| [AWS re:Invent 2016: AWS GovCloud (US) for Highly Regulated Workloads (WWPS301)](https://www.youtube.com/watch?v=M54sicOXCOk) | Amazon Web Services | 2016-11 | Use this historical architecture session for foundations and verify current eligibility and details separately. |
| [AWS re:Invent 2024 - Accelerate business and mission outcomes with AWS Government Regions (WPS315)](https://www.youtube.com/watch?v=rewe47vq8xM) | AWS Events | 2024-12 | Review a more recent public sector design context, focusing on workload and partition choices. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation and Terraform | Use `AWS::Partition` in CloudFormation and the partition data source in Terraform. Keep example exports and destination accounts partition-scoped. | [AWS documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/pseudo-parameter-reference.html) · [Terraform partition data source](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/partition) |
| Configuration review | Use partition-aware ARN and endpoint resolution in deployment templates. Validate with synthetic data and partition-specific inventory. | [GovCloud differences](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-differences.html) |
| AWS CLI and SDK | Review the request inputs and response fields for get caller identity. Use synthetic values for any local readback checks. | [CLI get-caller-identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) · [Boto3 sts](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/sts.html) |
| CI/CD or operational review | Use fabricated inventory to check that every endpoint, service feature, destination and ARN belongs to the intended partition and Region. Review access and data-flow preflight checks in the deployment pipeline. | [GovCloud differences](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-differences.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Protect identities and confirm eligibility with the responsible organization. Review cross-partition operational dependencies explicitly. |
| Design and operational trade-offs | Verify applicable costs and operational controls in the current public documentation. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Identify partition, Region and account as separate dimensions. | Label a fictional ARN and endpoint with their partition and Region and identify the responsible account. |
| 2 | Work through [review a fictional regulated workload migration](#review-a-fictional-regulated-workload-migration). | Give a pass or hold decision for each fictional migration dependency. |
| 3 | Write a list of evidence that a workload assessor needs after migration. | The evidence list connects each approved data flow and deployed dependency to an owner. |

## Start-here bookmarks

- [GovCloud User Guide](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/whatis.html) for the operating model.
- [Differences from standard Regions](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-differences.html) for service-specific constraints.
- [Review a fictional regulated workload migration](#review-a-fictional-regulated-workload-migration) for a worked example.
