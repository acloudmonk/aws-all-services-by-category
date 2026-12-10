# AWS Lake Formation

[Analytics](README.md) · [Amazon Athena](amazon-athena.md) · [AWS Glue](aws-glue.md) · [Amazon DataZone](amazon-datazone.md)

Lake Formation governs supported data lake resources through permissions integrated with the Glue Data Catalog. Connect grants to the consuming engine and its access path. Trace data-lake access through Lake Formation grants, catalog metadata, and the query integration. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/lake-formation/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/lake-formation/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/lake-formation/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/lake-formation.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/lake-formation/latest/dg/initial-lf-config.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Locations, principals and grants](https://docs.aws.amazon.com/lake-formation/latest/dg/permissions-reference.html) | Review who can register a data location and who is allowed to use a table or its columns. IAM and integrated-service behavior are part of the permission path. |
| [Tag policy and data filtering](https://docs.aws.amazon.com/lake-formation/latest/dg/tag-based-access-control.html) | Use LF-Tags or named resources where appropriate and validate scope. Review supported data filters and catalog configuration before depending on fine-grained restrictions. |

### Approve checkout reporting access

**Design exercise** using fictional inputs.

A fictional analyst needs completed-order amounts and date, while restricted raw events contain extra data the analyst should not read.

Grant access to the approved curated table or view and think through S3, IAM and Athena workgroup requirements. Keep raw objects and unrelated columns restricted by their owners.

Central access rules make sharing easier to review. Configuration, permission modes, and sharing paths require lifecycle ownership.

Review three requests from the same synthetic Finance identity. An approved query of the date and amount should succeed. A request for an ungranted raw table should fail. A direct S3 request should also fail under an independent bucket and IAM review.

The analyst can query the approved scope. A synthetic attempt to read the raw path or disallowed attributes fails the expected permission check.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Catalog table is visible but SELECT is denied | Check caller and workgroup role, Lake Formation permissions, data registration and IAM integration. Confirm which policy mode and effective grant apply to the selected table. | [AWS guidance](https://docs.aws.amazon.com/lake-formation/latest/dg/permissions-reference.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [DEA-C01 Course #9: AWS Lake Formation: Data Lake Governance and Fine-Grained Access](https://www.youtube.com/watch?v=m6ennBu0cTA) | StackLessons | 2026-05 | Review data lake governance and fine-grained access. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Lake Formation: Managing Permissions Through LF-Tags](https://www.youtube.com/watch?v=9kpkfz9QVGk) | DataEng Uncomplicated | 2022-01 | Study LF-Tag-based permissions with an independent walkthrough. |
| [How AWS Lake Formation Cross Account Feature Works](https://www.youtube.com/watch?v=MJ9_hsCk52w) | Amazon Web Services | 2020-10 | Trace the basic mechanics of a cross-account grant. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Simplify cross-account data sharing with AWS Lake Formation & AWS Orginization \| Amazon Web Services](https://www.youtube.com/watch?v=S-Mdcmq6oPM) | Amazon Web Services | 2022-05 | See a Lake Formation sharing and permissions example. |
| [AWS Lake Formation Redshift Datashare Management](https://aws.amazon.com/video/watch/7f473d80087/) | Amazon Web Services | 2024-11 | Follow a governed Redshift sharing example with Lake Formation. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review principal, data resource, grantable privileges and effective access. Keep tests for intended grants and unexpected direct data paths. | [CloudFormation Lake Formation permissions](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lakeformation-principalpermissions.html) |
| Terraform AWS provider | Review the principal, resource and grant options with the data owner. Check IAM separately from Lake Formation permissions. | [Terraform lakeformation_permissions](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lakeformation_permissions) |
| AWS CLI and SDK | Inspect the request and response for `list-permissions`. Compare service state and identifiers with those expected in the worked example. | [CLI list-permissions](https://docs.aws.amazon.com/cli/latest/reference/lakeformation/list-permissions.html) · [Boto3 lakeformation](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/lakeformation.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Lake Formation permissions](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lakeformation-principalpermissions.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign grant, revocation and audit ownership. Keep results separately governed and restrict where people can query sensitive data. [Lake Formation security](https://docs.aws.amazon.com/lake-formation/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace the permissions for one Athena query. |
| 2 | Work through the example | Choose a name-based or tag-based grant fixture. |
| 3 | Check operational evidence | Explain why seeing the catalog entry alone is weak evidence of access. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html) for the service model and capabilities.
- [Locations, principals and grants](https://docs.aws.amazon.com/lake-formation/latest/dg/permissions-reference.html) for the first design decision.
- [Tag policy and data filtering](https://docs.aws.amazon.com/lake-formation/latest/dg/tag-based-access-control.html) for the next workflow or operating concern.
