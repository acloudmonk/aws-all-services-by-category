# Amazon OpenSearch Service

[Analytics](README.md) · [Amazon CloudSearch](amazon-cloudsearch.md) · [Amazon Data Firehose](amazon-data-firehose.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

OpenSearch Service provides managed domains and serverless collections for search and analytics. Both depend on appropriate mappings and ingestion design. Choose an indexing and query model, then troubleshoot ingestion backlog, mapping mismatches and data access. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html) | Learn the service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/opensearch-service/faqs/) | Check common questions, availability, and product scope. |
| [Pricing](https://aws.amazon.com/opensearch-service/pricing/) | Identify billable usage and charges for connected services. |
| [API reference](https://docs.aws.amazon.com/opensearch-service/latest/APIReference/Welcome.html) | Check operation inputs, status, and configuration options. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/opensearch-service.html) | Check supported Regions, connectivity, and design limits. |
| [Getting started](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/gsg.html) | Read through the first workflow and its prerequisites. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Domain and collection choices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless.html) | Compare managed domains and Serverless collections by supported features, capacity, authorization and lifecycle requirements. Check integration compatibility before selecting. |
| [Mappings, ingestion and document identity](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html) | Design mappings and stable document IDs. Confirm which pipeline transforms, retries or quarantines a record and what exact evidence shows that a document became searchable. |

### Search checkout incident evidence

**Design exercise** using fictional inputs.

Operations wants to find recent checkout errors by release and endpoint. The source logs remain in their approved storage.

Create a synthetic event index with explicit timestamp, release and endpoint mappings and a policy for stable event identity. Route incompatible records to a review path. Use a bounded result window.

An index speeds discovery and creates ingestion, retention and access work. A separate source remains useful for repair and audit.

Use source events `evt-42` and `evt-43` for release `v42`. Send `evt-42` twice with the same index document ID and add an older `v41` event. A bounded filter for `v42` should return two documents, assuming the write path replaces a repeated ID and all relevant documents are searchable.

One repeated fixture event has a documented deduplication outcome, and a query shows only the approved period and release.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Documents arrive but searches return nothing | Check target index or collection, ingest logs and mappings, document timestamp and query filters, and the caller's data access permissions. | [AWS guidance](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS documentation for current availability and behavior.

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing Amazon OpenSearch Ingestion: Webinar and Demo \| AWS Events](https://www.youtube.com/watch?v=dmVKpZxgVak) | AWS Events | 2023-05 | Study a walkthrough of managed ingestion and its pipeline model. |
| [AWS re:Invent 2023 - Improve your search with vector capabilities in OpenSearch Service (ANT210)](https://www.youtube.com/watch?v=y7pxKfq8vtg) | AWS Events | 2023-12 | Explore vector search design and its trade-offs. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to ingest data from S3 to OpenSearch Serverless using OSI](https://www.youtube.com/watch?v=l0Vv0vccxSc) | Amazon OpenSearch Service | 2024-08 | Follow an S3 ingestion pipeline targeting a serverless collection. |
| [Build the right ML search with OpenSearch Service \| Amazon Web Services](https://www.youtube.com/watch?v=A5AmrniMWqk) | Amazon Web Services | 2024-02 | Follow an OpenSearch application build. |
| [OpenSearch Vector Engine and Zero-ETL Integration](https://aws.amazon.com/video/watch/103911b1dd6/) | Amazon Web Services | 2024-11 | Study how a supported zero-ETL integration feeds the vector engine. |
| [Amazon OpenSearch Ingestion supports Amazon Security Lake event ingestion \| Amazon Web Services](https://www.youtube.com/watch?v=YHtXukqRAWM) | Amazon Web Services | 2023-08 | See how OpenSearch Ingestion integrates with Security Lake event data. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version network and auth configuration, mappings, index policies and ingest contracts. Review how a migration reindexes and rolls back. | [CloudFormation OpenSearch Service Domain](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-opensearchservice-domain.html) |
| Terraform AWS provider | Review version, access policies, node sizing and encryption. Document snapshot and client recovery before changing the domain. | [Terraform opensearch_domain](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/opensearch_domain) |
| AWS CLI and SDK | Inspect the request and response for `describe-domain`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-domain](https://docs.aws.amazon.com/cli/latest/reference/opensearch/describe-domain.html) · [Boto3 opensearch](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/opensearch.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation OpenSearch Service Domain](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-opensearchservice-domain.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope network and data permissions and keep sensitive payloads out of indexes and dashboards. Assign owners for mappings, retention and scale. [OpenSearch Service security](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Define a field mapping for release, time and endpoint. |
| 2 | Work through the example | Trace a malformed event through ingestion. |
| 3 | Check operational evidence | Choose an access and retention design for incident data. |

## Start-here bookmarks

- [Service overview](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html) for the service model and capabilities.
- [Domain and collection choices](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless.html) for the first design decision.
- [Mappings, ingestion and document identity](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ingestion.html) for the next workflow or operating concern.
