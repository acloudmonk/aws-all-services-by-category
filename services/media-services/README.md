# Media Services

[All categories](../../README.md#categories) · [Learning roadmap](../../ROADMAP.md)

## Services

The guides cover cloud media workflows, developer tools and on-premises products. Review the linked service documentation for Regional and version-specific availability.

| S. No. | Service name | Description |
| ---: | --- | --- |
| 1 | [Amazon Interactive Video Service](amazon-interactive-video-service.md) | Provides live video streaming infrastructure for interactive applications. |
| 2 | [AWS Cloud Digital Interface SDK](aws-cloud-digital-interface-sdk.md) | Provides an SDK to transport high-bandwidth uncompressed video between cloud applications. |
| 3 | [AWS Deadline Cloud](aws-deadline-cloud.md) | Schedules render jobs and manages compute capacity for graphics and media pipelines. |
| 4 | [AWS Elemental Inference](aws-elemental-inference.md) | Applies machine learning to video, audio, or images to classify and analyze media in real time. |
| 5 | [AWS Elemental MediaConnect](aws-elemental-mediaconnect.md) | Transports live video feeds between production sites, cloud workflows, and distribution partners. |
| 6 | [AWS Elemental MediaConvert](aws-elemental-mediaconvert.md) | Transcodes media files into formats and renditions for playback and distribution. |
| 7 | [AWS Elemental MediaLive](aws-elemental-medialive.md) | Encodes and processes live video streams in real time. |
| 8 | [AWS Elemental MediaPackage](aws-elemental-mediapackage.md) | Packages live or on-demand video into streaming formats for playback devices. |
| 9 | [AWS Elemental MediaTailor](aws-elemental-mediatailor.md) | Personalizes streams through features such as server-side ad insertion and channel assembly. |
| 10 | [AWS Elemental On-Premises](aws-elemental-on-premises.md) | Provides AWS Elemental appliances and software for running media workflows on premises. |

## Suggested learning order

1. Trace the live event from [MediaConnect](aws-elemental-mediaconnect.md) through [MediaLive](aws-elemental-medialive.md) and [MediaPackage](aws-elemental-mediapackage.md) to [MediaTailor](aws-elemental-mediatailor.md). Run the [offline HLS fixture](aws-elemental-mediapackage.md#validate-a-fictional-live-hls-playlist) at the packaging step.
2. Compare that delivery path with [Amazon Interactive Video Service](amazon-interactive-video-service.md) for hosts and an interactive audience.
3. Use [MediaConvert](aws-elemental-mediaconvert.md) for the replay, [Deadline Cloud](aws-deadline-cloud.md) for rendered graphics and [Elemental Inference](aws-elemental-inference.md) for a vertical companion feed.
4. Review [AWS Cloud Digital Interface SDK](aws-cloud-digital-interface-sdk.md) and [Elemental On-Premises](aws-elemental-on-premises.md) for the cloud and venue production boundaries.
