# AWS Elemental MediaLive

[Media Services](README.md) · [AWS Elemental MediaConnect](aws-elemental-mediaconnect.md) · [AWS Elemental MediaPackage](aws-elemental-mediapackage.md) · [AWS Elemental Inference](aws-elemental-inference.md) · [AWS Elemental On-Premises](aws-elemental-on-premises.md)

MediaLive encodes live inputs into streams for downstream packaging or distribution. Design an encoder output group, reason about pipeline redundancy and source failover, and diagnose where live delivery breaks.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Service User Guide](https://docs.aws.amazon.com/medialive/latest/ug/what-is.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/medialive/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/medialive/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/medialive/latest/apireference/channels.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/medialive_region.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/medialive/latest/ug/getting-started-tutorial.html) | Read the service model and prerequisites. |
| [Channel and feature rules](https://docs.aws.amazon.com/medialive/latest/ug/eml-limitations-and-rules.html) · [AWS lifecycle table](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html) | And . AWS lists an isolated-Region shutdown for MediaLive and MediaPackage. Review the Region and endpoint table for the workload you are designing |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Input, channel and output groups | Attach the intended source to the channel. Configure encoding and output groups according to the downstream receiver. Check audio selection, caption handling, keyframes and supported output destinations together. | [Input, channel and output groups](https://docs.aws.amazon.com/medialive/latest/ug/getting-started-tutorial.html) |
| Single pipeline and standard | A standard channel runs two encoding pipelines. Plan the corresponding inputs and delivery endpoints. A single-pipeline setup takes fewer resources and requires a different continuity design. | [Single pipeline and standard](https://docs.aws.amazon.com/medialive/latest/ug/standard-channel-procedure.html) |
| Source failover and switching | Automatic source failover responds to configured input failures. Scheduled switching serves planned changes such as going to a standby slate. Test encoder pipeline failure separately from source loss. | [Source failover and switching](https://aws.amazon.com/blogs/media/how-to-automatic-failover-of-file-and-live-inputs-in-aws-elemental-medialive/) |
| Packaging handoff | Agree on supported ingest, destination, permissions, codecs and segment behavior with MediaPackage. Align keyframes across renditions to aid switching. Validate both output paths when the origin has redundant ingest. | [Packaging handoff](https://docs.aws.amazon.com/mediapackage/latest/userguide/what-is-flow-gen.html) |
| Observability and operating cost | Compare input loss, encoding output status and origin requests on the same timeline. Estimate the runtime, channel class, input and output profile that the event requires. | [Observability and operating cost](https://aws.amazon.com/blogs/media/gain-observability-of-live-streaming-workflows-with-aws-elemental-medialive-and-aws-elemental-mediapackage/) |

### Choose two encoding paths for a live event

**Verification** Design exercise.

- **Requirements.** The event starts with two upstream contribution paths. It needs multiple bitrates and a rehearsal of both source loss and one encoder pipeline failure.
- **Design.** Use a standard channel with supported input and output settings. Design automatic input failover separately where supported, and map the two outputs to the corresponding MediaPackage ingest endpoints.
- **Trade-off.** Redundant encoding adds configuration and compute cost. Record which failures each redundancy layer covers and rehearse the required recovery time.
- **Expected result.** The rehearsal identifies whether a fault is upstream, inside one pipeline or at the origin. Each healthy output uses the agreed encoding and audio settings.

| Rehearsal fault | Signal to inspect | Expected design response |
| --- | --- | --- |
| Primary source goes silent | Source status and input alarms | Use the healthy source if the configured input pair supports the intended failover. |
| One encoder pipeline stops | Per-pipeline output health | The working pipeline continues to feed its destination. |
| Origin rejects output | Encoder output errors and origin ingest evidence | Diagnose authentication, endpoint mapping or format without changing a healthy source. |

Use the [offline HLS fixture](aws-elemental-mediapackage.md#validate-a-fictional-live-hls-playlist) to check the downstream playlist separately from encoder health.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Both pipelines show input loss | Begin with contribution evidence and the sender. Compare timestamps with MediaConnect source status and confirm that the intended inputs are attached and receiving data. | [Troubleshooting reference](https://docs.aws.amazon.com/medialive/latest/ug/monitoring-channels.html) |
| Encoder output is healthy and origin ingest fails | Compare the destination and connection error evidence with the origin policy, resource IDs and expected format. Check both output paths independently. | [Troubleshooting reference](https://docs.aws.amazon.com/mediapackage/latest/userguide/what-is-flow-gen.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How to use the Workflow Wizard in AWS Elemental MediaLive](https://www.youtube.com/watch?v=_qC6UOZIws0) | AWS for Media & Entertainment | Unknown | Identify the inputs, outputs and destination a wizard assembles. Use the current docs for its interface and supported options. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS for M&E Video Tutorials: Input Switching with AWS Elemental MediaLive](https://www.youtube.com/watch?v=nb3X0TLaiMA) | AWS for Media & Entertainment | 2022-02 | Trace a planned input switch and distinguish that schedule action from automatic failure handling. |
| [AWS for M&E Video Tutorials: Recommended AVC/H.264 Encoding Configurations for AWS Media Services](https://www.youtube.com/watch?v=QqUsxiVUO4o) | AWS for Media & Entertainment | 2022-02 | Review encoding choices such as keyframe cadence and AVC settings at the packaging boundary. |
| [AWS for M&E Video Tutorials: HTML5 Motion Graphics with AWS Media Services](https://www.youtube.com/watch?v=hgWx-Uz7urk) | AWS for Media & Entertainment | 2022-02 | Follow a motion graphics example and identify where title and graphics changes enter the production path. |
| [Broadcast distribution using statmux in the cloud](https://www.youtube.com/watch?v=xpzL9EoJSwQ) | AWS for Media & Entertainment | 2022-06 | Review statistical multiplexing in a broadcast workflow and identify whether the destination requires it. |
| [AWS Image Insertion and Input Switching with AWS Elemental MediaLive](https://www.youtube.com/watch?v=qrUkuUcW29w) | VSVDev | 2023-12 | Follow the practical image insertion example. Check service documentation for the input and feature requirements in the demo. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Building a Live Video Channel with MediaLive, MediaPackage and CloudFront](https://www.youtube.com/watch?v=HHZ48BQ8xc0) | VSVDev | 2023-12 | Trace source, encoder, packaging and CDN in an independent walkthrough. Use the V2 MediaPackage guide for current ingest and origin settings. |
| [How to livestream with AWS MediaLive, Amazon CloudFront, and Momento](https://www.youtube.com/watch?v=dwb8Qd7CDYw) | Momento | 2024-12 | Compare another delivery architecture and identify which observations come from the encoder and which come from the CDN. |
| [Building FAST Channels with AWS MediaLive, MediaTailor, & MediaConvert](https://www.youtube.com/watch?v=gNdJYtQTbJ8) | vBrownBag | Unknown | Identify which inputs need live encoding in a FAST channel and which assets can be prepared in advance. |
| [AWS re:Invent 2019: [REPEAT 1] Live broadcasting on AWS (MDS311-R1)](https://www.youtube.com/watch?v=om7Yk59mE5Q) | AWS Events | 2019-12 | Use the historical broadcast case to study redundancy and operational roles. Check current features and interfaces independently. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation MediaLive Channel | Review ChannelClass, InputAttachments, Destinations and EncoderSettings together. Keep an approved standby schedule and track which changes require a maintenance window. | [CloudFormation MediaLive Channel](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-medialive-channel.html) |
| Terraform AWS provider | Review input failover, channel class and output settings against the broadcast recovery plan. | [Terraform medialive_channel](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/medialive_channel) |
| AWS CLI and SDK | Inspect the request and response for `describe-channel`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-channel](https://docs.aws.amazon.com/cli/latest/reference/medialive/describe-channel.html) · [Boto3 medialive](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/medialive.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The rehearsal identifies whether a fault is upstream, inside one pipeline or at the origin. Each healthy output uses the agreed encoding and audio settings. | [CloudFormation MediaLive Channel](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-medialive-channel.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Standard channel design | Assign each boundary to a team. Production owns the source and planned switches, the encoder team owns channel configuration, and the distribution team owns origin reachability. Review runtime costs for the complete event window. [Standard channel design](https://docs.aws.amazon.com/medialive/latest/ug/standard-channel-procedure.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the guidance on [Input, channel and output groups](https://docs.aws.amazon.com/medialive/latest/ug/getting-started-tutorial.html) and watch [How to use the Workflow Wizard in AWS Elemental MediaLive](https://www.youtube.com/watch?v=_qC6UOZIws0). Draw the input, channel pipelines and packaging destinations. |
| 2 | Work through [Choose two encoding paths for a live event](#choose-two-encoding-paths-for-a-live-event). Walk both independent rehearsal faults and explain what the surviving component covers. |
| 3 | Pick the first signal to inspect for input loss, one failed pipeline and an origin rejection. Sketch how the metrics would line up over time. |

## Start-here bookmarks

- [Service User Guide](https://docs.aws.amazon.com/medialive/latest/ug/what-is.html) for the main components and supported workflows.
- [Input, channel and output groups](https://docs.aws.amazon.com/medialive/latest/ug/getting-started-tutorial.html) for the first design decision.
- [Choose two encoding paths for a live event](#choose-two-encoding-paths-for-a-live-event) for an example with expected evidence.
