# AWS HealthLake

[Machine Learning & Artificial Intelligence](README.md) · [AWS HealthImaging](aws-healthimaging.md) · [Amazon Comprehend Medical](amazon-comprehend-medical.md) · [AWS Lake Formation](../analytics/aws-lake-formation.md)

AWS HealthLake is a managed FHIR data store. Evaluate storage, import and query boundaries with invented data and a clearly scoped reader. Model a FHIR data store and validate import, search and access using synthetic records. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/healthlake/latest/devguide/) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/healthlake/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/healthlake/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/healthlake/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/Amazon-HealthLake.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/healthlake/latest/devguide/getting-started-concepts.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [FHIR relationships and data stores](https://docs.aws.amazon.com/healthlake/latest/devguide/managing-data-stores-create.html) | Describe the store and supported FHIR version, including how resource IDs and references connect synthetic records. Separate administrative calls from authorized FHIR data access. |
| [FHIR bulk import](https://docs.aws.amazon.com/healthlake/latest/devguide/importing-fhir-data.html) | Review file layout, validation, and job result evidence. Document the difference between imported input count and resources available to a filtered query. |

### Validate a made-up records import

**Design exercise** using fictional inputs.

Two synthetic Patient records and three synthetic Observation records are planned for a FHIR data store. One Observation references a different fictitious ID than expected.

Trace the intended patient-to-observation relationships and validate each reference offline against the fixture. Compare the expected result set for a scoped test query.

Bulk import accelerates transfer. Syntax checks and relationship checks answer different questions, so keep a separate acceptance rule for references and query access.

Example resources are `Patient/demo-a`, `Patient/demo-b`, and three Observation records. Two reference `Patient/demo-a`, and the third unexpectedly references `Patient/demo-z`. Mark the last row as an unresolved reference before publication. No medical values are needed for the exercise.

The scoped query is expected to return the two correctly associated observations. The mismatched reference is sent back for review before the fixture is approved.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Scoped search returns fewer records than expected | Check the data store, resource type and supported search parameters, then use the import manifest and sample reference values to verify the expected relationship. | [AWS guidance](https://docs.aws.amazon.com/healthlake/latest/devguide/searching-fhir-resources.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon HealthLake](https://www.youtube.com/watch?v=HM-7YkMt9Y4) | Amazon Web Services | 2020-12 | Learn the role of a managed FHIR data store. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Set up FHIR Server on AWS HealthLake](https://www.youtube.com/watch?v=nIdmE72fqZI) | Sidharth Ramesh | 2026-01 | Follow a datastore setup and check for changes in current documentation. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Demo: Enhancing health data interoperability with AWS HealthLake FHIR APIs \| Amazon Web Services](https://www.youtube.com/watch?v=QgwI0sNTx5U) | Amazon Web Services | 2024-03 | Review the use of FHIR APIs in an interoperability example. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version input manifest, validation assumptions, role, encryption and output status. Review schema and referential tests along with job settings. | [HealthLake StartFHIRImportJob API](https://docs.aws.amazon.com/healthlake/latest/APIReference/API_StartFHIRImportJob.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved healthlake design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-healthlake-fhirdatastore.html) |
| AWS CLI and SDK | Inspect the request and response for `describe-fhir-datastore`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-fhir-datastore](https://docs.aws.amazon.com/cli/latest/reference/healthlake/describe-fhir-datastore.html) · [Boto3 healthlake](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/healthlake.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [HealthLake StartFHIRImportJob API](https://docs.aws.amazon.com/healthlake/latest/APIReference/API_StartFHIRImportJob.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Keep store and query identities scoped, review access and auditing, and separate input and derived data retention. Use synthetic health records for the lesson. [HealthLake security](https://docs.aws.amazon.com/healthlake/latest/devguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map each fixture resource to its expected references. |
| 2 | Work through the example | Compare a bulk import check with a filtered search check. |
| 3 | Check operational evidence | Describe appropriate permissions for an importer and a reader. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/healthlake/latest/devguide/) for service boundaries and terminology.
- [FHIR relationships and data stores](https://docs.aws.amazon.com/healthlake/latest/devguide/managing-data-stores-create.html) for the first design decision.
- [FHIR bulk import](https://docs.aws.amazon.com/healthlake/latest/devguide/importing-fhir-data.html) for a workflow or operating concern to review next.
