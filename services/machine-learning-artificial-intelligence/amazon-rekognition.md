# Amazon Rekognition

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Textract](amazon-textract.md) · [Amazon S3](../storage/amazon-s3.md)

Amazon Rekognition returns analysis of supported image and video inputs. Assess the confidence threshold and downstream behavior with benign labeled images. Evaluate image or video labels on benign sample media and design confidence-based review. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/rekognition/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/rekognition/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/rekognition/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/rekognition.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/rekognition/latest/dg/how-it-works.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Image labels and confidence](https://docs.aws.amazon.com/rekognition/latest/dg/labels.html) | Read category, confidence and location evidence where returned. Measure precision and misses on a labeled sample that resembles the intended image conditions. |
| [Image and video workflows](https://docs.aws.amazon.com/rekognition/latest/dg/how-it-works-operations-intro.html) | Choose an operation according to media type, turnaround and how an application consumes results. Keep supported formats and request limits in the ingestion contract. |
| [Feature lifecycle](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) | Verify feature availability separately. AWS lists Streaming Events and Batch Image Content Moderation in maintenance. Ordinary image-label evaluation in this lesson uses separate capabilities. |
| [Custom Labels evaluation](https://docs.aws.amazon.com/rekognition/latest/customlabels-dg/im-metrics-use.html) | Evaluate class-level precision and recall on held-out images. Keep similar product photos and repeated camera views together when splitting data so the evaluation represents new inputs. |
| [Stored-video job lifecycle](https://docs.aws.amazon.com/rekognition/latest/dg/api-video.html) | Use the job ID to correlate completion with numbered results and timestamps. Check source permissions, notification status and pagination independently of recognition confidence. |
| [Operating a Custom Labels model](https://docs.aws.amazon.com/rekognition/latest/customlabels-dg/running-model.html) | Review when hosted capacity starts accruing cost, when the inference model is ready, and who stops it after a test. Keep start and stop decisions separate from label acceptance. |

### Review product images for visible packaging

**Design exercise** using fictional inputs.

A warehouse proposes tagging made-up product photos. One fixture shows a parcel with high-confidence packaging labels and one poorly lit image returns an uncertain class.

Use a labeled fixture and route uncertain images to review. Keep confidence decisions and verified ground truth distinct, and record the photo and label metadata separately.

A higher threshold can reduce incorrect automatic tags and increase manual review. Compare results on difficult lighting, angles and backgrounds before choosing a policy.

The clear parcel image is tagged under the toy threshold. The dim image remains unverified and can be corrected by the reviewer.

| Fixture | Packaging label confidence | Expected route at a sample cutoff of 85 |
| --- | ---: | --- |
| Clear parcel | 96 | Record the candidate label and its evidence. |
| Dim parcel | 63 | Send to the review queue. |
| No label returned | No score | Keep the result unresolved and inspect the input. |

For a stored video, model a 15-second clip with the parcel first visible at second 8. Keep the timestamp with the label and reconcile all paginated results before comparing detection timing. A completion notification confirms job status. The labeled fixture establishes whether the result is correct.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An expected label disappears across a batch | Check media quality, exact operation filters and label threshold, then compare against the labeled fixture before modifying the workflow. | [AWS guidance](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_DetectLabels.html) |
| Custom class accuracy drops on a new photo set | Compare labels and representative examples by camera and lighting. Check threshold and model version, then look for classes missing from the holdout. | [AWS guidance](https://docs.aws.amazon.com/rekognition/latest/customlabels-dg/im-metrics-use.html) |
| Job completes and the output is incomplete | Retrieve every page for the expected job and inspect the sort mode and timestamps. Compare the returned items with the approved sample video. | [AWS guidance](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_GetLabelDetection.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Rekognition Overview and Demo: Image and Video Analysis with AWS \| AWS For Everyone](https://www.youtube.com/watch?v=pttoTUgsqRw) | Sahil Mahajan | 2024-10 | Compare image and video processing workflows. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Rekognition Explained: Labels, Text, Faces, Content Moderation \| AIF-C01 Ch 7](https://www.youtube.com/watch?v=KOR94wTfO-s) | Technical Syntax | 2026-11 | Focus on label and moderation concepts covered in the overview. |
| [Quickly Create Rekognition Custom Labels Dataset Using Images In Amazon S3](https://www.youtube.com/watch?v=AXK3rhe1_FI) | Amazon Web Services | 2021-04 | Focus on dataset setup and labels before a training run. |
| [Training A Rekognition Custom Labels Model \| Amazon Web Services](https://www.youtube.com/watch?v=662YN3jeJWU) | Amazon Web Services | 2021-10 | Follow a Custom Labels training workflow and locate the evaluation step. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Create Amazon Rekognition Custom Labels Project using Images in Amazon S3 \| Amazon Web Services](https://www.youtube.com/watch?v=Mse5Jgh9n3M) | Amazon Web Services | 2021-10 | See how an S3 image dataset fits a custom label project. |
| [AWS Supports You \| Diving Deep into Amazon Rekognition](https://www.youtube.com/watch?v=hH63wn0Y4QI) | Amazon Web Services | 2022-07 | Compare image and stored-video operations using an AWS technical session. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Pin requested features and filter settings and retain the source version and resulting job context. Write tests for missing response fields and routing. | [DetectLabels API](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_DetectLabels.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform rekognition_collection](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/rekognition_collection) |
| AWS CLI and SDK | Inspect the request and response for `describe-collection`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-collection](https://docs.aws.amazon.com/cli/latest/reference/rekognition/describe-collection.html) · [Boto3 rekognition](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rekognition.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [DetectLabels API](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_DetectLabels.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit media sources and output retention, restrict S3 and inference permissions, and assign human review ownership for decisions that depend on a classification. [Rekognition security](https://docs.aws.amazon.com/rekognition/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare input and output contracts for images and video. |
| 2 | Work through the example | Set a provisional confidence threshold using the fixture. |
| 3 | Check operational evidence | Explain how to investigate a false positive and a missing label. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/rekognition/latest/dg/what-is.html) for service boundaries and terminology.
- [Image labels and confidence](https://docs.aws.amazon.com/rekognition/latest/dg/labels.html) for the first design decision.
- [Feature lifecycle](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) for a workflow or operating concern to review next.
