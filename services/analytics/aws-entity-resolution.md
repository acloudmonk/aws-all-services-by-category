# AWS Entity Resolution

[Analytics](README.md) · [AWS Glue](aws-glue.md) · [AWS Clean Rooms](aws-clean-rooms.md)

AWS Entity Resolution matches records across datasets and returns grouped identifiers or mappings. Input quality and matching choices determine which records are linked. Choose appropriate identifiers and matching rules, and measure false matches and missed matches on fictional records. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/entityresolution/latest/userguide/what-is-service.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/entity-resolution/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/entity-resolution/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/entityresolution/latest/apireference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/entity-resolution.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/entityresolution/latest/userguide/creating-matching-workflow-rule-based.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Schema mapping and candidate keys](https://docs.aws.amazon.com/entityresolution/latest/userguide/create-schema-mapping.html) | Normalize and map columns deliberately. Choose stable record identifiers and separate deterministic keys from weaker hints. |
| [Matching workflows](https://docs.aws.amazon.com/entityresolution/latest/userguide/create-matching-workflow.html) | Compare rule-based and supported alternative matching methods. Review expected outputs, match groups and confidence evidence before adopting a rule. |

### Match duplicate supplier catalog records

**Design exercise** using fictional inputs.

Two fictional suppliers provide SKU and manufacturer fields. Capitalization differs and one description is shared by unrelated products.

Normalize trusted manufacturer and SKU values and use a reviewed exact rule. Route name-only links to a review fixture. Compare expected duplicate and unrelated records before sharing the result.

A strict rule can miss spelling and formatting variations. A broader expression may incorrectly merge records and needs a false-match review.

Normalize `Acme` with a trailing space and `ACME` to `acme`. Two rows with normalized manufacturer `acme` and SKU `SKU-481` should match. A third row with the same product description and SKU `SKU-482` should remain separate. Keep the expected match group and unmatched row for regression review.

The sample joins two normalized SKU records and leaves the shared-description pair separate. The reviewer can explain the matching condition.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Unrelated records share a match group | Inspect normalized input, rule configuration and which fields drove the match. Check duplicates, blank keys and fixture false positives before broadening the rule. | [AWS guidance](https://docs.aws.amazon.com/entityresolution/latest/userguide/creating-matching-workflow-rule-based.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS Entity Resolution \| Amazon Web Services](https://www.youtube.com/watch?v=LIFuWzPrprQ) | Amazon Web Services | 2023-07 | Orient yourself to how the service matches records. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with AWS Entity Resolution Integration with TransUnion \| Amazon Web Services](https://www.youtube.com/watch?v=AC_BkWU-kkg) | Amazon Web Services | 2024-02 | Compare the setup for an integration with the TransUnion provider. |
| [AWS Entity Resolution: Unify Customer Data](https://aws.amazon.com/video/watch/1fc20ae742a/) | Amazon Web Services | 2024-11 | Study a service demonstration on AWS Video. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS New York Summit 2023 - AWS Entity Resolution \| AWS Events](https://www.youtube.com/watch?v=nNliN6GThAE) | AWS Events | 2023-09 | Follow an AWS Entity Resolution workflow demonstration. |
| [Getting Started with AWS Entity Resolution Integration with Unified ID 2.0 \| Amazon Web Services](https://www.youtube.com/watch?v=ORbSsKMgVj8) | Amazon Web Services | 2024-02 | See one integration with the Unified ID 2.0 provider. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Keep normalization, rule, output configuration and known fixture groups together. Review the execution role and output access. | [CloudFormation EntityResolution MatchingWorkflow](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-entityresolution-matchingworkflow.html) |
| AWS CLI and SDK | Inspect the request and response for `get-matching-workflow`. Compare service state and identifiers with those expected in the worked example. | [CLI get-matching-workflow](https://docs.aws.amazon.com/cli/latest/reference/entityresolution/get-matching-workflow.html) · [Boto3 entityresolution](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/entityresolution.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation EntityResolution MatchingWorkflow](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-entityresolution-matchingworkflow.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Minimize record fields, restrict access to input and matched output and assign review ownership for corrections and retention. [Entity Resolution security](https://docs.aws.amazon.com/entityresolution/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare key-based and name-based samples. |
| 2 | Work through the example | Quantify a false and a missed match in the fixture. |
| 3 | Check operational evidence | Explain how a rule change would be reviewed. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/entityresolution/latest/userguide/what-is-service.html) for the service model and capabilities.
- [Schema mapping and candidate keys](https://docs.aws.amazon.com/entityresolution/latest/userguide/create-schema-mapping.html) for the first design decision.
- [Matching workflows](https://docs.aws.amazon.com/entityresolution/latest/userguide/create-matching-workflow.html) for the next workflow or operating concern.
