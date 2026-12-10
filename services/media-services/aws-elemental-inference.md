# AWS Elemental Inference

[Media Services](README.md) · [AWS Elemental MediaLive](aws-elemental-medialive.md) · [AWS Elemental MediaConvert](aws-elemental-mediaconvert.md) · [Amazon S3](../storage/amazon-s3.md)

AWS Elemental Inference adds AI capabilities to media workflows. Select the right feed and output, then define fallback and quality checks for an editorial workflow.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service User Guide](https://docs.aws.amazon.com/elemental-inference/latest/userguide/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/elemental-inference/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/elemental-inference/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/elemental-inference/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/elemental-inference.html) | Confirm limits, endpoint scope and Regional availability. |
| [Live reframing walkthrough](https://aws.amazon.com/blogs/aws/transform-live-video-for-mobile-audiences-with-aws-elemental-inference/) | Read the service model and prerequisites. |
| [Feed features and output setup](https://docs.aws.amazon.com/elemental-inference/latest/userguide/create-feed-outputs.html) · [custom functions](https://docs.aws.amazon.com/elemental-inference/latest/userguide/functions.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Feed and output model | Identify the source feed, attached AI capability and resulting media or metadata path. Use a versioned contract for what downstream systems consume. Check supported integrations and Regions before designing a dependency on the output. | [Feed and output model](https://docs.aws.amazon.com/elemental-inference/latest/userguide/) |
| Vertical reframing | AI crop decisions let a compatible workflow frame horizontal content for a vertical audience. Check shots with multiple speakers, small text, scoreboards or fast camera movement. Keep the primary program and plan a safe mobile fallback. | [Vertical reframing](https://aws.amazon.com/blogs/aws/transform-live-video-for-mobile-audiences-with-aws-elemental-inference/) |
| Contextual metadata and functions | Review contextual metadata, clipping, smart crop and smart subtitles as separate output choices. Treat labels and clip timing as derived signals and route high-impact editorial decisions to human review. Custom functions have separate quotas and processing costs. | [Functions quotas](https://docs.aws.amazon.com/elemental-inference/latest/userguide/functions-quotas.html) · [Contextual metadata and functions](https://docs.aws.amazon.com/elemental-inference/latest/userguide/create-feed-outputs.html) |
| Evaluation and delivery limits | Test representative scenes against explicit acceptance criteria. Budget inference throughput and output timing along with encoding, review queues and any extra renditions created for distribution. | [Evaluation and delivery limits](https://docs.aws.amazon.com/elemental-inference/latest/userguide/functions-costs.html) |

### Review a vertical companion feed

**Verification** Design exercise.

- **Requirements.** The 16:9 event program stays the primary feed. The mobile view needs a 9:16 composition where the current speaker remains visible. Two hosts occasionally share a wide shot.
- **Design.** Evaluate a reframed output against a synthetic storyboard. Use a producer-approved fallback layout when the crop obscures a speaker or important on-screen text.
- **Trade-off.** A reframed rendition improves full-screen mobile viewing on supported shots. Manual review and a standby layout add editorial and operational effort.
- **Expected result.** A single centered host passes. The two-host wide scene falls back to the approved layout. The primary widescreen program remains available throughout.

| Shot | Editorial check | Outcome |
| --- | --- | --- |
| Centered presenter | Face and caption area remain visible | Keep vertical crop |
| Two hosts at opposite edges | Both people need to remain visible | Switch to approved alternate layout |
| Wide scoreboard or lower third | Important text must remain readable | Review layout before enabling this shot in the mobile rendition |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The vertical output looks healthy but clips a speaker or captions | Compare the source frame, crop placement and final composition at the same timestamp. Review feed state and test difficult shots and captions before changing the primary program. | [Troubleshooting reference](https://docs.aws.amazon.com/elemental-inference/latest/userguide/monitoring-inference-via-console.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Elemental Inference – AI-powered vertical video in real time](https://www.youtube.com/watch?v=AugUiE1X7tw) | AWS for Media & Entertainment | 2026-05 | Identify the horizontal-to-vertical workflow and where to put a crop quality check. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Near-live highlights, every format, every screen with AWS Elemental Inference](https://www.youtube.com/watch?v=hOuXtGNtugk) | AWS for Media & Entertainment | 2026-05 | Distinguish event clipping from reframing and note where clip approval fits in the delivery path. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [From Broadcast to Every Screen: How AWS Partners Are Redefining Vertical Video with AI](https://www.youtube.com/watch?v=WEWZa4QWAV8) | AWS for Media & Entertainment | 2026-05 | Compare the partners’ uses of derived clips, vertical video and media operations in a real production discussion. |

For recent custom functions, service limits and output policies, use the [functions guide](https://docs.aws.amazon.com/elemental-inference/latest/userguide/functions.html) alongside the video demonstrations.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation ElementalInference Feed | Capture the feed and configured outputs in version control. Review Region, capacity and permissions and document how to disable the optional rendition during a rollout. | [CloudFormation ElementalInference Feed](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elementalinference-feed.html) |
| AWS CLI and SDK | Inspect the request and response for `get-feed`. Compare service state and identifiers with those expected in the worked example. | [CLI get-feed](https://docs.aws.amazon.com/cli/latest/reference/elementalinference/get-feed.html) · [Boto3 elementalinference](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/elementalinference.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. A single centered host passes. The two-host wide scene falls back to the approved layout. The primary widescreen program remains available throughout. | [CloudFormation ElementalInference Feed](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-elementalinference-feed.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| AWS Elemental Inference quotas and cost | Separate identity allowed to change feed configuration from staff responsible for editorial review. Minimize access to video and derived metadata, set retention and test the fallback before enabling downstream automation. [AWS Elemental Inference quotas and cost](https://docs.aws.amazon.com/elemental-inference/latest/userguide/quotas.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the guidance on [Feed and output model](https://docs.aws.amazon.com/elemental-inference/latest/userguide/) and watch [AWS Elemental Inference – AI-powered vertical video in real time](https://www.youtube.com/watch?v=AugUiE1X7tw). Choose which derived feature serves a mobile audience, then draw the feed and downstream review path. |
| 2 | Work through [Review a vertical companion feed](#review-a-vertical-companion-feed). Apply the acceptance criteria to each storyboard shot and choose the alternate layout where needed. |
| 3 | Define what timestamps, preview evidence and approvals would let an operator distinguish bad reframing from a delayed or unavailable output. |

## Start-here bookmarks

- [Service User Guide](https://docs.aws.amazon.com/elemental-inference/latest/userguide/) for the main components and supported workflows.
- [Feed and output model](https://docs.aws.amazon.com/elemental-inference/latest/userguide/) for the first design decision.
- [Review a vertical companion feed](#review-a-vertical-companion-feed) for an example with expected evidence.
