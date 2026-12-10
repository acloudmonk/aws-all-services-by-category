# AWS Elemental MediaConvert

[Media Services](README.md) · [AWS Elemental MediaPackage](aws-elemental-mediapackage.md) · [AWS Deadline Cloud](aws-deadline-cloud.md) · [Amazon S3](../storage/amazon-s3.md)

MediaConvert transcodes media files into delivery outputs. Learn how input selectors, output groups and job queues interact, and verify the difference between a finished job and a playable asset.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service User Guide](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/mediaconvert/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/mediaconvert/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/mediaconvert/latest/apireference/jobs.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/mediaconvert.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/mediaconvert/latest/ug/setting-up-a-job.html) | Read the service model and prerequisites. |
| [Video on Demand guidance](https://docs.aws.amazon.com/solutions/latest/video-on-demand-on-aws/solution-overview.html) | For ingest, orchestration and publication |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Sources and selectors | Specify input media and the audio and caption sources needed by distribution. Separate input selectors from output track settings so the right language and caption source land in each deliverable. | [Sources and selectors](https://docs.aws.amazon.com/mediaconvert/latest/ug/setting-up-a-job.html) |
| Output groups and renditions | Use a file group for individual files and an HLS output group for adaptive delivery. Associate each output with the intended codec, resolution, audio and captions. Review player requirements before finalizing outputs. | [Output groups and renditions](https://docs.aws.amazon.com/mediaconvert/latest/ug/output-settings.html) |
| ABR and quality control | Compare a fixed bitrate ladder with Automated ABR for the target clients. Review quality-defined VBR settings, codec support, delivery bitrate and output cost. | [QVBR guidance](https://docs.aws.amazon.com/mediaconvert/latest/ug/qvbr-guidelines.html) · [ABR and quality control](https://docs.aws.amazon.com/mediaconvert/latest/ug/creating-an-automated-abr-stack.html) |
| Queue selection and retries | Check queue and throughput assumptions for a backlog. Decide how to identify a repeated input and avoid publishing multiple conflicting copies of the same output. | [Queue selection and retries](https://docs.aws.amazon.com/mediaconvert/latest/ug/working-with-queues.html) |
| Completion and publication | Use job status evidence to trigger output verification. Verify the expected manifest, renditions and track metadata before marking an asset ready for viewers. | [Completion and publication](https://docs.aws.amazon.com/mediaconvert/latest/ug/eventbridge_events.html) |

### Prepare a fictional event replay

**Verification** Design exercise.

- **Requirements.** A 30-minute event source includes English audio and WebVTT captions. The replay needs adaptive streaming plus a separate downloadable MP4.
- **Design.** Use separate HLS and file output groups. Validate the track and format compatibility up front, and create a small fixture describing the outputs expected after processing.
- **Trade-off.** Extra renditions add encoding, delivery and validation work. Fewer renditions simplify operations and leave viewers with fewer bitrate choices.
- **Expected result.** Publication becomes ready when the job succeeds, all expected rendition playlists are present, and the replay includes the expected English audio and caption track.

| Output | Review evidence |
| --- | --- |
| Adaptive HLS | Multivariant playlist names the expected renditions. Each media playlist references the correct segments. |
| English captions | The replay player exposes the expected language and timing. |
| MP4 download | The published file contains the approved audio and video tracks and matches the intended delivery metadata. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The job fails before encoding | Check that the job's service role can read input objects and write the output prefix, including KMS permissions where required. Use the reported error to distinguish permission denial from media format issues. | [Troubleshooting reference](https://docs.aws.amazon.com/mediaconvert/latest/ug/iam-role.html) |
| The job completes and captions are absent | Check the input selector, output caption destination and supported source-to-destination conversion. Compare output metadata with a small caption fixture before publishing. | [Troubleshooting reference](https://docs.aws.amazon.com/mediaconvert/latest/ug/including-captions.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Service Overview: AWS Elemental MediaConvert](https://www.youtube.com/watch?v=gkBSG-FOvnA) | AWS for Media & Entertainment | Unknown | Identify how a file source becomes one or more outputs. |
| [AWS Elemental MediaConvert Explained](https://www.youtube.com/watch?v=4k7Rra0DE7w) | AWS for Media & Entertainment | 2018-04 | Review where MediaConvert fits in a file-based pipeline and compare the overview with the hands-on topics below. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [File-based transcoding using Automated ABR Configuration with AWS Elemental MediaConvert](https://www.youtube.com/watch?v=QMs7fFKHPQw) | AWS for Media & Entertainment | 2022-06 | Follow Automated ABR and compare its output ladder with a fixed ladder designed for a target player. |
| [Accelerated Video Transcoding Explained](https://www.youtube.com/watch?v=mXcXlICumNY) | AWS for Media & Entertainment | 2019-11 | Identify where accelerated transcoding is useful, then check current input, output and pricing details for your job. |
| [Convert Video Digital Media Files with AWS Elemental MediaConvert using AWS .NET SDK](https://www.youtube.com/watch?v=EIBDzSUIDFA) | Amazon Web Services | 2020-12 | Trace programmatic job submission and where a client handles the job response. Check current SDK documentation for request fields. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Build Your Own VOD Series: Ingesting, Scheduling and Transcoding Data (Level 200)](https://www.youtube.com/watch?v=2OwNvsJIrUk) | Amazon Web Services | 2018-08 | Follow ingest, scheduling and transcode across the video-on-demand workflow. Use current endpoints and service guidance for older demo steps. |
| [Lucy Meets Lambda: CBS’ Media Supply Chain Goes Cloud-Native](https://www.youtube.com/watch?v=6wPCHw1Pdxo) | AWS for Media & Entertainment | 2019-12 | Look for job orchestration and asset handoffs in a real media supply chain. |
| [Building FAST Channels with AWS MediaLive, MediaTailor, & MediaConvert](https://www.youtube.com/watch?v=gNdJYtQTbJ8) | vBrownBag | Unknown | See where prepared file outputs become sources for a scheduled channel. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation MediaConvert JobTemplate | Review SettingsJson together with the rights to submit jobs and the S3 paths used in development and production. | [CloudFormation MediaConvert JobTemplate](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-mediaconvert-jobtemplate.html) |
| AWS CLI and SDK | Inspect the request and response for `get-job-template`. Compare service state and identifiers with those expected in the worked example. | [CLI get-job-template](https://docs.aws.amazon.com/cli/latest/reference/mediaconvert/get-job-template.html) · [Boto3 mediaconvert](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/mediaconvert.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Publication becomes ready when the job succeeds, all expected rendition playlists are present, and the replay includes the expected English audio and caption track. | [CloudFormation MediaConvert JobTemplate](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-mediaconvert-jobtemplate.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Video on Demand architecture guidance | Separate uploads from published assets and scope the service role to the relevant input and output paths. Operators own retry and validation decisions. Review storage and transfer charges along with encoding tier and output duration. [Video on Demand architecture guidance](https://docs.aws.amazon.com/solutions/latest/video-on-demand-on-aws/solution-overview.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the guidance on [Sources and selectors](https://docs.aws.amazon.com/mediaconvert/latest/ug/setting-up-a-job.html) and watch [Service Overview: AWS Elemental MediaConvert](https://www.youtube.com/watch?v=gkBSG-FOvnA). Choose which outputs should be packaged for adaptive playback and which should be files. |
| 2 | Work through [Prepare a fictional event replay](#prepare-a-fictional-event-replay). Specify the audio and caption readiness checks for the fictional replay, including what happens after a repeated job submission. |
| 3 | Use the troubleshooting examples to distinguish a blocked input read from a completed job with missing captions. |

## Start-here bookmarks

- [Service User Guide](https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html) for the main components and supported workflows.
- [Sources and selectors](https://docs.aws.amazon.com/mediaconvert/latest/ug/setting-up-a-job.html) for the first design decision.
- [Prepare a fictional event replay](#prepare-a-fictional-event-replay) for an example with expected evidence.
