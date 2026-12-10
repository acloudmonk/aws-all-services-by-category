# AWS Schema Conversion Tool

[Migration & Transfer](README.md) · [AWS Database Migration Service (DMS)](aws-database-migration-service.md) · [Amazon RDS](../databases/amazon-rds.md) · [Amazon Redshift](../analytics/amazon-redshift.md)

AWS SCT assesses and converts supported database schemas and code. Build a conversion backlog and test behavior before handing the approved target schema to DMS. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_Welcome.html) | Read the core service model and supported workflows. |
| [Official AWS DMS feature overview](https://aws.amazon.com/dms/features/) | Compare SCT-assisted migration with the managed schema conversion path. |
| [Related DMS pricing](https://aws.amazon.com/dms/pricing/) | Estimate costs for the connected replication work. |
| [AWS SCT CLI reference](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_Reference.html) | Review the desktop tool's command-line integration. |
| [Getting started](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_GettingStarted.html) | Walk through the prerequisites and initial workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Select SCT or DMS Schema Conversion](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_SchemaConversion.html) | Check the supported source, target, and feature set for the desktop tool and the service-managed workflow. Use the assessment reports to scope the work for the actual engine pair. |
| [Assessment reports and action items](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_AssessmentReport.html) | Group output by tables, indexes and code objects, then assign owners to unsupported features. Review business impact and test effort separately from the percentage that converts automatically. |
| [Mappings and manually rewritten objects](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_Converting.Manual.html) | Check converted types, time semantics, constraints, identifiers and routines against documented application behavior. Review manually converted code before generating the deployment artifact. |
| [Extension packs and operating responsibilities](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_ExtensionPack.html) | When SCT proposes an extension pack, verify whether the target supports it and whether operators can maintain it. Compare a native rewrite for portability and ongoing support. |
| [Handoff and offline review](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_UserInterface.AssessmentReport.html) | Version the assessment, conversion settings, output and manual fixes. Validate the target schema in an isolated environment with representative rows. Pass a named schema version and key contract to DMS before replication. |

### Review a fictional checkout schema before replication

**Design exercise** using fictional inputs.

The checkout database is moving from a fictional MySQL-style source to PostgreSQL. The report needs stable order IDs, amounts in integer cents, and a consistent UTC reporting boundary. A vendor-specific stored routine needs review.

Approve how existing IDs and timestamp semantics survive conversion. Treat the stored routine as a manual action and test its behavior on known order rows. Keep inserts, deletes and constraints in scope for the DMS handoff.

A mechanically converted routine may compile but produce different rounding, filtering or timezone behavior. A native rewrite costs more review time and can reduce ongoing dependence on compatibility components.

| Source concept | Target mapping decision | Evidence before replication |
| --- | --- | --- |
| Numeric primary key | Keep existing values and confirm how the target generates future IDs. | Key equality across representative rows and a test insert using the target allocation rule. |
| Integer amount and currency | Keep minor units and currency distinct. | The approved fulfilled USD result matches the [DMS fixture](aws-database-migration-service.md#decide-whether-to-cut-over-a-fictional-checkout-database). |
| Legacy local datetime | Document the source time convention and chosen target representation. | Check values around a known date boundary with the application owner. |
| Vendor-specific reporting routine | Convert or rewrite and approve separately from table creation. | Test output and error conditions on the approved fixture. |

An approved mapping preserves existing IDs and the fulfilled USD report returns two orders totaling 3,750 cents on the final DMS fixture. The target schema is handed off only after the manual action and timezone behavior have evidence.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Schema conversion completes and application queries differ | Check actual type mapping, implicit conversions, identifier casing, timezone assumptions and the rewritten routine with fixtures. Compare query output before and after any manual fix. | [AWS guidance](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_Converting.Manual.html) |
| Deployment misses a dependency or target permission | Review assessment action items, dependency order and extension-pack requirements. Confirm that schema deployment and the replication user's privileges are configured independently. | [AWS guidance](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_AssessmentReport.ActionItems.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

Most recordings show the desktop SCT workflow. Use the DMS Schema Conversion recording as a comparison and verify support for the chosen source and target.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Migrating database workloads to the AWS Cloud with AWS SCT \| Amazon Web Services](https://www.youtube.com/watch?v=sXvHavpr7ZQ) | Amazon Web Services | 2022-11 | Map assessment and conversion into the database migration workflow. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Using AWS Schema Conversion Tool in an offline mode \| Amazon Web Services](https://www.youtube.com/watch?v=Skw78o88XWs) | Amazon Web Services | 2022-02 | Follow an offline SCT workflow and locate the project inputs that must be retained. |
| [AWS DMS Schema Conversion Overview](https://aws.amazon.com/video/watch/81b4fefc406/) | Amazon Web Services | 2024-11 | Compare the managed DMS Schema Conversion interface with the desktop SCT path. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Database Migration to AWS Cloud \| Migrate Oracle & SQL Server to AWS using DMS & SCT](https://www.youtube.com/watch?v=09Kc1g2JKM0) | CloudExpert Solutions | 2025-10 | Follow an independent or partner demonstration that hands an assessed schema to a separate DMS migration step. |
| [Migrating an Oracle database to PostgreSQL \| Amazon Web Services](https://www.youtube.com/watch?v=ibtNkChGFkw) | Amazon Web Services | 2022-01 | Review an Oracle-to-PostgreSQL example and identify where a conversion requires intervention. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review versioned SQL changes in source control, with an assessment-action owner and target regression checks. Record target schema version and mapping assumptions for replication. | [AWS SCT project and workflow](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_Installing.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [AWS SCT project and workflow](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_Installing.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Minimize database access during assessment. Protect schema exports and logs because table names or comments can disclose sensitive details. Separate conversion review, database deployment, and data replication responsibilities. [AWS SCT assessment workflow](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_AssessmentReport.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Read the assessment report and identify the manual routine rewrite. |
| 2 | Work through the example | Trace the approved column decisions and test the database report contract. |
| 3 | Check operational evidence | Define the acceptance evidence that DMS and application owners need before load. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_Welcome.html) for the service boundary.
- [Select SCT or DMS Schema Conversion](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_SchemaConversion.html) for the first design decision.
- [Handoff and offline review](https://docs.aws.amazon.com/SchemaConversionTool/latest/userguide/CHAP_UserInterface.AssessmentReport.html) for the related operational or lifecycle decision.
