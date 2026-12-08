# Amazon Kendra

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Bedrock](amazon-bedrock.md) · [Amazon OpenSearch Service](../analytics/amazon-opensearch-service.md)

Kendra indexes connected document sources and provides enterprise search with relevance and access filtering. AWS restricts current onboarding. Evaluate search results with relevance, document access, and index freshness considered together. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/kendra/latest/dg/what-is-kendra.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/kendra/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/kendra/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/kendra/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/kendra.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/kendra/latest/dg/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Indexes and sources](https://docs.aws.amazon.com/kendra/latest/dg/data-sources.html) | Verify connector coverage, sync timing and document metadata. Inspect sync results before optimizing ranking against a stale index. |
| [User-context filtering](https://docs.aws.amazon.com/kendra/latest/dg/user-context-filter.html) | Test retrieval and authorization together. Match the user or group attributes to the source access model before evaluating result relevance. |
| [Availability and transition](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html) | AWS restricts onboarding for Kendra. Use its transition guidance to compare alternatives against the same relevance and access fixtures. |

### Validate an internal handbook search

**Design exercise** using fictional inputs.

A fictional index contains a public returns policy and a private warehouse handbook. A finance user and warehouse operator both search for “return inspection.”

Build expected result sets per role and source timestamp. Inspect the connector and access mapping even when the ranking seems reasonable. Benchmark a supported replacement on the same query set.

More aggressive syncing can reduce stale content and raise processing and support costs. Strict source-based access can reduce recall for users with incomplete identity mappings.

Both users can discover the allowed policy. Only the warehouse operator can receive the restricted handbook. A stale result can be traced to a sync boundary.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Restricted title appears in search | Verify the source document permissions, identity mapping and user-context request. Check source sync before adjusting relevance settings. [AWS guidance](https://docs.aws.amazon.com/kendra/latest/dg/user-context-filter.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

The listed recordings show historical onboarding. Apply the relevance and access patterns when evaluating currently supported alternatives.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Kendra: Intelligent Enterprise Search Solution](https://aws.amazon.com/video/watch/44a75409319/) | Amazon Web Services | Orient yourself to the enterprise search pipeline. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AIF-C01 AWS Certified AI Practitioner : Building & Creating Index for Searching with Kendra - Part 5](https://www.youtube.com/watch?v=xULl0e0kr3Y) | Cloud Guru Amit | See index creation and compare the role of a source connector. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Kendra Overview and Demo: Intelligent Search for Enterprise Data with AWS \| AWS For Everyone](https://www.youtube.com/watch?v=jG1jqAeA1aI) | Sahil Mahajan | Trace an example from documents to search results. |

## DevOps and infrastructure as code

Review edition, role, document controls and capacity with a versioned access fixture. Inventory those choices before migrating an existing index. [CloudFormation Kendra Index](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-kendra-index.html)

## Security and enterprise architecture

Protect connector credentials and index permissions and restrict logs. Give source owners responsibility for access changes and define sync and revocation checks. [Kendra security](https://docs.aws.amazon.com/kendra/latest/dg/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Identify index, data source and query roles. |
| 2 | Write expected results for both users. |
| 3 | Separate source sync errors, access mismatches, and ranking issues. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/kendra/latest/dg/what-is-kendra.html) for service boundaries and terminology.
- [Indexes and sources](https://docs.aws.amazon.com/kendra/latest/dg/data-sources.html) for the first design decision.
- [Availability and transition](https://docs.aws.amazon.com/kendra/latest/dg/kendra-availability-change.html) for a workflow or operating concern to review next.
