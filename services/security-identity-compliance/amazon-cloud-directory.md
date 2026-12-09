# Amazon Cloud Directory

[Security, Identity & Compliance](README.md) · [AWS Directory Service](aws-directory-service.md) · [Amazon DynamoDB](../databases/amazon-dynamodb.md)

Amazon Cloud Directory stores hierarchical application relationships using typed objects and links. AWS lists the service in maintenance for existing customers. Learn to inventory an existing directory and preserve its schema and relationships during migration.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Developer Guide](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/what_is_cloud_directory.html)
- [FAQ](https://aws.amazon.com/cloud-directory/faqs/)
- [Pricing](https://aws.amazon.com/cloud-directory/pricing/)
- [Getting started](https://aws.amazon.com/cloud-directory/getting-started/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/clouddirectory/)
- [Cloud Directory availability change](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/cloud-directory-availability-change.html)
- [Cloud Directory quotas](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/limits.html)

## Topic-wise references

- **Schemas and data.** Schemas group facets that define roles and attributes. A directory holds objects created using its applied schema. Capture schema revisions and required attributes before exporting object data. [Directory objects and their schemas](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/directory_objects.html)
- **Relationships.** Directory paths describe a hierarchy, while links can represent distinct relationships. Preserve object identity, link type and direction when mapping to a replacement model. Treat paths as evidence about relationships, especially where an object appears under multiple parents.
- **Migration checks.** Compare object counts by facet and relationship counts by type, then check representative traversals. A matching aggregate count alone can hide a missing or incorrect edge.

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

| Symptom | Evidence to inspect |
| --- | --- |
| A destination traversal returns fewer objects | Compare link direction, source identifiers and pagination before treating the object export as complete. |
| An object fails validation | Check the applied schema version, facet requirements and the destination's type mapping. |

## Videos and training

- [What is Amazon® Cloud Directory? | JumpCloud Video](https://www.youtube.com/watch?v=OhaGbCeNLs0) · JumpCloud. Compare the historical hierarchy and directory model with the current maintenance guidance.

Direct videos for this legacy service are limited. Use the [directory objects guide](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/directory_objects.html) and [availability guidance](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/cloud-directory-availability-change.html) for typed relationships, operating constraints and migration context.

## DevOps and infrastructure as code

- Version the schema mapping and synthetic graph fixtures. Keep an idempotent ledger for objects and relationships and verify it before cutover.
- Use the public CLI reference for schemas and batch operations when designing readback.

## Security and enterprise architecture

- Restrict access to exported attributes and traversal data. Apply retention and access controls to staging files.
- Compare destination operating and migration costs before setting an exit date. Confirm current lifecycle and support for existing workloads.

## Study plan

1. Read about schemas and facets and draw a hierarchy with one shared object.
2. Work through [plan a directory graph migration](#plan-a-directory-graph-migration). Identify which record is lost if paths alone are exported.
3. Define integrity checks and a rollback point for the fictional migration.

## Start-here bookmarks

- [Developer Guide](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/what_is_cloud_directory.html) for the operating model.
- [Cloud Directory quotas](https://docs.aws.amazon.com/clouddirectory/latest/developerguide/limits.html) for service-specific constraints.
- [Plan a directory graph migration](#plan-a-directory-graph-migration) for a worked example.
