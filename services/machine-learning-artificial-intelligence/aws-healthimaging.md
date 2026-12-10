# AWS HealthImaging

[Machine Learning & Artificial Intelligence](README.md) · [AWS HealthLake](aws-healthlake.md) · [Amazon S3](../storage/amazon-s3.md)

AWS HealthImaging stores and serves medical imaging data. Treat input imports, imaging metadata, and viewer access as separate operational concerns. Trace how de-identified DICOM files become image sets and review import or retrieval issues. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/healthimaging/latest/devguide/what-is.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/healthimaging/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/healthimaging/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/healthimaging/latest/APIReference/) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/healthimaging.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/healthimaging/latest/devguide/getting-started-tutorial.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Data stores, DICOM import and image sets](https://docs.aws.amazon.com/healthimaging/latest/devguide/importing-imaging-data.html) | Follow sample objects from an input prefix into a data store and the resulting image sets. Track which input studies and series contribute to each output. |
| [Import job status and manifests](https://docs.aws.amazon.com/healthimaging/latest/devguide/understanding-import-jobs.html) | Use the job result and S3 output to distinguish success, warning, or failure at the object level. Compare manifest evidence before retrying the whole batch. |

### Review an import of fictional imaging data

**Design exercise** using fictional inputs.

A mock QA team prepares three synthetic DICOM metadata records with no real images or patient identifiers. Two represent one series and one fails a format check.

Map each input to the job and expected image set. Record the rejected object's reason and repair it separately. Check retrieval permissions and metadata before approving a viewer integration.

Retrying every input is simple and can repeat work or cloud costs. A manifest-driven retry helps isolate exceptions and requires durable record tracking.

The two valid records contribute to the expected mock series. The rejected record has an explicit repair owner and does not get counted as successfully imported.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Completed job has fewer usable image sets | Inspect the import manifest, source paths and object-specific errors. Check that the intended study and series identifiers and access scope are used for lookup. | [AWS guidance](https://docs.aws.amazon.com/healthimaging/latest/devguide/get-dicom-import-job.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS HealthImaging: Cloud-Native Medical Imaging Solution](https://aws.amazon.com/video/watch/1135fc1fb03/) | Amazon Web Services | 2024-11 | Identify the relationship between image data stores and consumers. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon HealthImaging Overview and Demo: Revolutionizing Healthcare with AI \| AWS For Everyone](https://www.youtube.com/watch?v=CB_ofeGsvhg) | Sahil Mahajan | 2024-11 | Use a separate demonstration to orient to import and access controls. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Demo: Medical Imaging in the cloud with AWS HealthImaging \| Amazon Web Services](https://www.youtube.com/watch?v=U4uApiTaowg) | Amazon Web Services | 2024-03 | Follow the AWS imaging integration walkthrough. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Version the import specification and manifest contract. Tie source and output prefixes to a reviewed data store and service role. | [HealthImaging StartDICOMImportJob](https://docs.aws.amazon.com/healthimaging/latest/APIReference/API_StartDICOMImportJob.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved healthimaging design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-healthimaging-datastore.html) |
| AWS CLI and SDK | Inspect the request and response for `get-datastore`. Compare service state and identifiers with those expected in the worked example. | [CLI get-datastore](https://docs.aws.amazon.com/cli/latest/reference/medical-imaging/get-datastore.html) · [Boto3 medical-imaging](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/medical-imaging.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [HealthImaging StartDICOMImportJob](https://docs.aws.amazon.com/healthimaging/latest/APIReference/API_StartDICOMImportJob.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict image and metadata access separately from administrative job permissions. Use only synthetic QA fixtures and assign owners for failures, retention, and viewer authorization. [HealthImaging security](https://docs.aws.amazon.com/healthimaging/latest/devguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map a mock study and series to expected import output. |
| 2 | Work through the example | Read one success and one failure from the fixture. |
| 3 | Check operational evidence | Define a retry and viewer access test. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/healthimaging/latest/devguide/what-is.html) for service boundaries and terminology.
- [Data stores, DICOM import and image sets](https://docs.aws.amazon.com/healthimaging/latest/devguide/importing-imaging-data.html) for the first design decision.
- [Import job status and manifests](https://docs.aws.amazon.com/healthimaging/latest/devguide/understanding-import-jobs.html) for a workflow or operating concern to review next.
