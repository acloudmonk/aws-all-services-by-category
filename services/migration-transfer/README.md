# Migration & Transfer

[All categories](../../README.md#categories) · [Learning roadmap](../../ROADMAP.md)

Start the fictional checkout migration with [AWS SCT](aws-schema-conversion-tool.md) to review the database schema, then [AWS DMS](aws-database-migration-service.md) to reconcile the final change boundary. Use [AWS DataSync](aws-datasync.md) to verify the file archive, [AWS Transfer Family](aws-transfer-family.md) for ongoing partner uploads, and [AWS Transform MGN](aws-transform-mgn.md) for the worker rehost.

## Services

**Existing customers only** marks restricted onboarding. Follow the service guide for runtime-specific notices and alternatives.

| S. No. | Service name | Description |
| ---: | --- | --- |
| 1 | [Amazon Elastic VMware Service](amazon-elastic-vmware-service.md) | Runs VMware Cloud Foundation environments on Amazon EC2 within a customer VPC. |
| 2 | [AWS Application Discovery Service](aws-application-discovery-service.md) | Inventories servers and application dependencies to inform migration planning. **Availability** existing customers only. |
| 3 | [AWS Data Transfer Terminal](aws-data-transfer-terminal.md) | Provides secure facilities where customers can connect equipment to upload data to AWS. |
| 4 | [AWS Database Migration Service (DMS)](aws-database-migration-service.md) | Replicates data between supported database engines to support migrations and ongoing replication. |
| 5 | [AWS DataSync](aws-datasync.md) | Transfers data between supported file systems and object stores on premises and in the cloud. |
| 6 | [AWS Mainframe Modernization](aws-mainframe-modernization.md) | Provides tools and runtime options for modernizing and operating mainframe applications. **Availability** the [managed and self-managed runtime experiences](https://docs.aws.amazon.com/m2/latest/userguide/mainframe-modernization-availability-change.html) are closed to new customers. |
| 7 | [AWS Migration Hub](aws-migration-hub.md) | Tracks migration progress across supported tools and workloads. **Availability** existing customers only. |
| 8 | [AWS Schema Conversion Tool](aws-schema-conversion-tool.md) | Converts database schemas and compatible database code for migration to a different engine. |
| 9 | [AWS Transfer Family](aws-transfer-family.md) | Provides managed file transfer endpoints for supported protocols such as SFTP and FTPS. |
| 10 | [AWS Transform](aws-transform.md) | Uses AI-assisted workflows to modernize supported application code and infrastructure. |
| 11 | [AWS Transform MGN (formerly AWS Application Migration Service)](aws-transform-mgn.md) | Replicates source servers and orchestrates test and cutover launches on AWS. |
