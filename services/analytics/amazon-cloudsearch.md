# Amazon CloudSearch

[Analytics](README.md) · [Amazon OpenSearch Service](amazon-opensearch-service.md) · [Amazon S3](../storage/amazon-s3.md)

CloudSearch provides managed search domains with document upload, indexing, and a separate query endpoint. AWS limits onboarding to existing customers. Read the schema and indexing assumptions in an existing search domain and design a testable migration. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/what-is-cloudsearch.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/cloudsearch/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/cloudsearch/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/api-ref.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cloudsearch.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/getting-started.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Existing domain and field model](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/configuring-index-fields.html) | Inventory indexed, searched and returned fields, including language and faceting settings. Check current onboarding constraints in the service overview. |
| [Indexing and search evidence](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/uploading-and-indexing-data.html) | Compare uploaded documents and accepted changes with visible results. Test document counts, search terms and ranking before changing a domain. |

### Plan migration of an existing product search

**Design exercise** using fictional inputs.

A fictional CloudSearch domain indexes catalog names, descriptions, and category fields. The team has sample query and expected result fixtures.

Map field types, analyzer behavior and facets to the replacement design. Compare sample queries, filtering and last-update delay; include an approved fallback while validating the new index.

A managed replacement commonly requires schema, relevance and access changes. Query fixtures keep test scope focused and show which behavior is deliberate.

Use `winter gloves` as a fixture. The legacy query returns `product-101` when the category is `outdoor`. During comparison, an `apparel` filter also returns that result. Check whether the category is analyzed as text or stored for exact matching before opening a broader relevance review.

The migration review identifies a category filter mismatch and maintains a reversible read switch until corrected.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A document upload finishes but the expected product is absent | Check document ID, field choices, upload and indexing state, and query filters. Compare an exact fixture identifier before reviewing scoring. | [AWS guidance](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/uploading-and-indexing-data.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

Both recordings use the historical console and service behavior described at publication. Use the current documentation for availability and permissions.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started with Amazon CloudSearch](https://www.youtube.com/watch?v=mdj8RQhqOEg) | Amazon Web Services | 2012-07 | Use this historical introduction to identify search domains and queries. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Building a Search Application Using Amazon CloudSearch](https://www.youtube.com/watch?v=jYiNmoY088E) | Amazon Web Services | 2012-04 | See how a historical application submitted searches to a domain. |

The two available recordings cover the legacy domain and its search application. For migration planning, read the official [CloudSearch documentation and availability notice](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/what-is-cloudsearch.html) and compare the [OpenSearch getting-started guide](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gsg.html) with the legacy query fixtures.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version legacy domain settings and mock queries. Record expected indexing, relevance and permission outcomes for the planned migration. | [CloudSearch API reference](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/api-ref.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform cloudsearch_domain](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cloudsearch_domain) |
| AWS CLI and SDK | Inspect the request and response for `describe-domains`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-domains](https://docs.aws.amazon.com/cli/latest/reference/cloudsearch/describe-domains.html) · [Boto3 cloudsearch](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/cloudsearch.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudSearch API reference](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/api-ref.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Keep source and search endpoint permissions scoped and define when to stop dual delivery and retire access. [Configure access to CloudSearch](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/configuring-access.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare text, facet and return-field settings. |
| 2 | Work through the example | Choose migration checks for three queries. |
| 3 | Check operational evidence | Describe a failed-index update's recovery path. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/what-is-cloudsearch.html) for the service model and capabilities.
- [Existing domain and field model](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/configuring-index-fields.html) for the first design decision.
- [Indexing and search evidence](https://docs.aws.amazon.com/cloudsearch/latest/developerguide/uploading-and-indexing-data.html) for the next workflow or operating concern.
