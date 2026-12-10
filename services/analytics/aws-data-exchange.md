# AWS Data Exchange

[Analytics](README.md) · [AWS Glue](aws-glue.md) · [Amazon Redshift](amazon-redshift.md)

AWS Data Exchange delivers third-party data through products and entitled datasets. The product's asset and delivery types determine how consumers access updates. Review data product and revision state, then design controlled ingestion with explicit ownership and freshness checks. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/data-exchange/latest/userguide/what-is.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/data-exchange/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/data-exchange/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/data-exchange/latest/apireference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/dataexchange.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/data-exchange/latest/userguide/subscriber-getting-started.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Products, data sets, revisions and assets](https://docs.aws.amazon.com/data-exchange/latest/userguide/data-sets.html) | A product can publish data in revisions. Check access, format and the update publication schedule before indexing a snapshot as current. |
| [Consumption and terms](https://docs.aws.amazon.com/marketplace/latest/userguide/data-products.html) | Review published access terms, scope, lifecycle and consumption method for the chosen product. Track what a data product owner has actually approved. |

### Plan an external benchmark import

**Design exercise** using fictional inputs.

Analysts want to compare the fictional checkout report with a synthetic regional industry benchmark delivered periodically.

Identify which approved revision the comparison should use, preserve revision and asset identifiers, and validate expected fields and dates before updating reports.

A versioned import supports reproducibility. New revisions need freshness monitoring and can introduce schema or availability changes requiring a review.

Record `benchmark-2026-11` and `benchmark-2026-12` as fictional revisions. If the newer revision replaces `region` with a new grouping column, keep the approved November revision in the report while reviewing the December schema and attribution.

The fixture uses the approved dated revision and flags a schema change before it reaches the shared report.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Expected update is missing | Check subscription or entitlement status, revision publication and access settings, export job history and destination. Validate the product's expected schedule. | [AWS guidance](https://docs.aws.amazon.com/data-exchange/latest/userguide/data-sets.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Publish Products on AWS Data Exchange \| Amazon Web Services](https://www.youtube.com/watch?v=9D-w4oZ_jMY) | Amazon Web Services | 2022-05 | See product publication from a data provider's perspective. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [One-Time Exports of Third-Party Data Sets from AWS Data Exchange \| Amazon Web Services](https://www.youtube.com/watch?v=VpIdwc3zLlo) | Amazon Web Services | 2022-04 | Follow one-time export of a file-based dataset. |
| [Set up Automatic Export of Data from Data Exchange \| Amazon Web Services](https://www.youtube.com/watch?v=3sHbO5T45cE) | Amazon Web Services | 2021-11 | Compare automatic export with a manual revision export. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Review lifecycle identifiers and permitted export configuration. Keep imported data tagged with provenance and validation status. | [Data Exchange API](https://docs.aws.amazon.com/data-exchange/latest/apireference/Welcome.html) |
| AWS CLI and SDK | Inspect the request and response for `get-data-set`. Compare service state and identifiers with those expected in the worked example. | [CLI get-data-set](https://docs.aws.amazon.com/cli/latest/reference/dataexchange/get-data-set.html) · [Boto3 dataexchange](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dataexchange.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Data Exchange API](https://docs.aws.amazon.com/data-exchange/latest/apireference/Welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign an owner for the product's approved use, renewal, access and data retention. Keep test content synthetic and protect downstream exports. [Data Exchange security](https://docs.aws.amazon.com/data-exchange/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify a product, data set and revision. |
| 2 | Work through the example | Choose the validation required for a newly published revision. |
| 3 | Check operational evidence | Explain why a checked-by-date dashboard should identify its source version. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/data-exchange/latest/userguide/what-is.html) for the service model and capabilities.
- [Products, data sets, revisions and assets](https://docs.aws.amazon.com/data-exchange/latest/userguide/data-sets.html) for the first design decision.
- [Consumption and terms](https://docs.aws.amazon.com/marketplace/latest/userguide/data-products.html) for the next workflow or operating concern.
