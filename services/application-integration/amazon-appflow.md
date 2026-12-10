# Amazon AppFlow

[Application Integration](README.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS IAM](../security-identity-compliance/aws-iam.md)

Amazon AppFlow transfers records between supported SaaS and AWS services through configured flows. Choose a connector, transfer trigger, and incremental boundary, then diagnose missing or duplicated records in a downstream extract. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/appflow/) | Check supported use cases and the service scope. |
| [User Guide](https://docs.aws.amazon.com/appflow/latest/userguide/) · [Official FAQ](https://aws.amazon.com/appflow/faqs/) | Read the core workflow and common configuration questions. |
| [Pricing](https://aws.amazon.com/appflow/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/appflow.html) | Check billable usage dimensions and environment-specific limits. |
| [API reference](https://docs.aws.amazon.com/appflow/1.0/APIReference/Welcome.html) · [Getting-started reference](https://docs.aws.amazon.com/appflow/latest/userguide/getting-started.html) | Review the resource model and workflow using the fictional scenario. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Connectors and connection profiles](https://docs.aws.amazon.com/appflow/latest/userguide/connections.html) | Source and destination connectors define supported records, authentication and network options. Validate the needed SaaS permissions and private connectivity for the selected connector. |
| [Triggers and data selection](https://docs.aws.amazon.com/appflow/latest/userguide/flow-triggers.html) | Choose on-demand, scheduled or supported event triggers. For a scheduled incremental flow, confirm the connector's timestamp field, checkpoint behavior and what can happen to changes arriving late. |
| [Mappings, filters and output](https://docs.aws.amazon.com/appflow/latest/userguide/flows.html) | Map fields deliberately and use filters before delivery as appropriate. Verify handling of errors and duplicates at the destination before relying on a transfer for reporting. |

### Sync fictional customer tier data from a CRM

**Design exercise** using fictional inputs.

An analytics team needs updated customer tiers in S3 every hour. It can use a reporting key and tier value, with no names or contact information in the exported records.

Choose a supported Salesforce source configuration, a scheduled incremental flow and a selected updated timestamp. Write to a restricted landing prefix. Store the reporting key and update timestamp so downstream logic can reconcile repeated or late records.

A full extract is easier to compare with the source and generally transfers more data. Incremental loads reduce routine volume but depend on timestamp behavior, checkpoint semantics and an explicit plan for deletions.

If customer C-17 appears in two runs with different timestamps, the dataset keeps the newer tier under its merge rule. A transfer that succeeded without expected records still needs a source-filter and checkpoint review.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Flow succeeds with fewer records than expected | Compare the source query window, filters, timestamp used for incremental transfer, mapped records and run results. Check whether the connector user could see the expected source objects. | [AWS guidance](https://docs.aws.amazon.com/appflow/latest/userguide/flow-triggers.html) |
| Destination receives no data after a connection change | Check connector profile health and permissions, destination prefix, bucket and key policy, and run errors. Distinguish a denied delivery from an empty source result. | [AWS guidance](https://docs.aws.amazon.com/appflow/latest/userguide/flows-manage.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is Amazon AppFlow? \| Amazon Web Services](https://www.youtube.com/watch?v=6NSxo5syl40) | Amazon Web Services | 2022-11 | AWS overview of connectors, triggers, and managed data transfer. |
| [Copy Salesforce Data to S3 with AppFlow](https://aws.amazon.com/video/watch/0c7a6aa900c/) | Amazon Web Services | 2024-11 | Trace a Salesforce-to-S3 transfer and compare the mappings with the fictional reporting flow. |
| [How to Insert new Salesforce Records with Data in Amazon S3 Using Amazon AppFlow](https://www.youtube.com/watch?v=s6_Nczvb4Mc) | Amazon Web Services | 2020-09 | Review the reverse direction from S3 to Salesforce and how record creation differs from a reporting extract. |
| [How to Use Machine Learning to Enrich Salesforce Data Using Amazon AppFlow With Amazon Sagemaker](https://www.youtube.com/watch?v=A5lPDRkWONI) | Amazon Web Services | 2020-11 | Follow an AppFlow data path used by an enrichment application. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the trigger, source and destination configs and mapping tasks together. Keep connector authorizations outside template values and verify required platform permissions without exposing tokens. | [CloudFormation AppFlow Flow](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-appflow-flow.html) |
| Terraform AWS provider | Review source, connector permissions, trigger and field mappings against sample input. | [Terraform appflow_flow](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/appflow_flow) |
| AWS CLI and SDK | Inspect the request and response for `describe-flow`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-flow](https://docs.aws.amazon.com/cli/latest/reference/appflow/describe-flow.html) · [Boto3 appflow](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/appflow.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation AppFlow Flow](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-appflow-flow.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign the SaaS team ownership of connector authorization and the data team ownership of mapping, retention, and reconciliation. Restrict the landing prefix and check which connectors support private paths. [AppFlow security](https://docs.aws.amazon.com/appflow/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Choose a transfer frequency and a checkpoint field for the fictional CRM extract. |
| 2 | Work through the example | Compare full and incremental transfer after a late update with the same customer key. |
| 3 | Check operational evidence | Use the sample symptom table to separate a filter mismatch from a destination permission failure. |

## Start-here bookmarks

- [User Guide](https://docs.aws.amazon.com/appflow/latest/userguide/) for supported configurations.
- [Connectors and connection profiles](https://docs.aws.amazon.com/appflow/latest/userguide/connections.html) before reviewing the worked design.
- [Flow succeeds with fewer records than expected](https://docs.aws.amazon.com/appflow/latest/userguide/flow-triggers.html) for the sample diagnostic.
