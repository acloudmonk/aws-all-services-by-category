# Amazon Cloud Directory

[Security, Identity & Compliance](README.md) · [AWS Directory Service](aws-directory-service.md) · [Amazon DynamoDB](../databases/amazon-dynamodb.md)

Amazon Cloud Directory stores hierarchical application relationships using typed objects and links. AWS lists the service in maintenance for existing customers. Learn to inventory an existing directory and preserve its schema and relationships during migration.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer Guide](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/what_is_cloud_directory.html) | Review typed objects, facets and hierarchical links. |
| [FAQ](https://aws.amazon.com/cloud-directory/faqs/) | Look up legacy service behavior and common directory questions. |
| [Pricing](https://aws.amazon.com/cloud-directory/pricing/) | Check the cost basis for an existing directory while estimating migration. |
| [Getting started](https://aws.amazon.com/cloud-directory/getting-started/) | Trace how a schema is applied and objects are created in an existing environment. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/clouddirectory/) | Look up schema, object and relationship read operations. |
| [Cloud Directory availability change](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/cloud-directory-availability-change.html) | Confirm current support and plan the migration path. |
| [Cloud Directory quotas](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/limits.html) | Check limits that affect schema design and graph traversal. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Schemas and data | Schemas group facets that define roles and attributes. A directory holds objects created using its applied schema. Capture schema revisions and required attributes before exporting object data. | [Directory objects and their schemas](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/directory_objects.html) |
| Relationships | Directory paths describe a hierarchy, while links can represent distinct relationships. Preserve object identity, link type and direction when mapping to a replacement model. Treat paths as evidence about relationships, especially where an object appears under multiple parents. | [Directory links](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/directory_objects_links.html) |
| Migration checks | Compare object counts by facet and relationship counts by type, then check representative traversals. A matching aggregate count alone can hide a missing or incorrect edge. | [Cloud Directory lifecycle](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/cloud-directory-availability-change.html) |

### Plan a directory graph migration

**Verification** Design exercise.

- **Requirements.** A fictional inventory has warehouses, racks and assets. One asset is linked to two collections.
- **Design.** Export stable identifiers and typed relationships. Compare both memberships for the shared asset on the destination.
- **Trade-off.** A normalized edge list preserves relationships but may require a different query layout.
- **Expected result.** The result preserves both associations and flags an orphaned source link for review.

| Observation | First check or decision |
| --- | --- |
| Asset in two collections | Validate two links with the same persisted asset ID |
| Link points to an absent object | Hold the record for manual ownership review |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A destination traversal returns fewer objects | Compare link direction, source identifiers and pagination before treating the object export as complete. | [CLI list-object-children](https://docs.aws.amazon.com/cli/latest/reference/clouddirectory/list-object-children.html) |
| An object fails validation | Check the applied schema version, facet requirements and the destination's type mapping. | [CLI batch-read](https://docs.aws.amazon.com/cli/latest/reference/clouddirectory/batch-read.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is Amazon® Cloud Directory? \| JumpCloud Video](https://www.youtube.com/watch?v=OhaGbCeNLs0) | JumpCloud | 2018-12 | Compare the historical hierarchy and directory model with the current maintenance guidance. |

Direct videos for this legacy service are limited. Use the [directory objects guide](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/directory_objects.html) and [availability guidance](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/cloud-directory-availability-change.html) for typed relationships, operating constraints and migration context.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Migration and change review | Review the replacement schema and exported graph side by side. Independently reconcile missing edges before switching reads. | [AWS documentation](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/cloud-directory-availability-change.html) |
| Configuration review | Version the schema mapping and synthetic graph fixtures. Keep an idempotent ledger for objects and relationships and verify it before cutover. | [Migration and change review](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/cloud-directory-availability-change.html) |
| AWS CLI and SDK | Review the request inputs and response fields for list object children. Use synthetic values for any local readback checks. | [CLI list-object-children](https://docs.aws.amazon.com/cli/latest/reference/clouddirectory/list-object-children.html) · [Boto3 clouddirectory](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/clouddirectory.html) |
| CI/CD or operational review | Compare the node count, root reachability and required attributes before cutover. Keep the source-to-target ID map and the signed export manifest together. Use the public CLI reference for schemas and batch operations when designing readback. | [Migration and change review](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/cloud-directory-availability-change.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Restrict access to exported attributes and traversal data. Apply retention and access controls to staging files. |
| Design and operational trade-offs | Compare destination operating and migration costs before setting an exit date. Confirm current lifecycle and support for existing workloads. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read about schemas and facets and draw a hierarchy with one shared object. | A diagram shows the shared object once and both typed links. |
| 2 | Work through [plan a directory graph migration](#plan-a-directory-graph-migration). | Identify which record is lost if paths alone are exported. |
| 3 | Define integrity checks and a rollback point for the fictional migration. | Record which relationship and attribute checks must pass before cutover, plus what triggers rollback. |

## Start-here bookmarks

- [Developer Guide](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/what_is_cloud_directory.html) for the operating model.
- [Cloud Directory quotas](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/limits.html) for service-specific constraints.
- [Plan a directory graph migration](#plan-a-directory-graph-migration) for a worked example.
