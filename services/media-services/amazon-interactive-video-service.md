# Amazon Interactive Video Service

[Media Services](README.md) · [AWS Elemental MediaLive](aws-elemental-medialive.md) · [AWS Elemental MediaPackage](aws-elemental-mediapackage.md) · [Amazon S3](../storage/amazon-s3.md)

Amazon IVS delivers live video for apps with interactive audiences. Choose a channel or a stage for each audience, then trace ingest, publishing credentials, playback authorization and recording.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Low-Latency Streaming User Guide](https://docs.aws.amazon.com/ivs/latest/LowLatencyUserGuide/what-is.html)
- [Service FAQ](https://aws.amazon.com/ivs/faqs/)
- [Pricing](https://aws.amazon.com/ivs/pricing/)
- [Low-Latency Streaming API](https://docs.aws.amazon.com/ivs/latest/LowLatencyAPIReference/Welcome.html)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ivs.html)
- [Get started with a channel](https://docs.aws.amazon.com/ivs/latest/LowLatencyUserGuide/getting-started.html)
- [IVS Real-Time API](https://docs.aws.amazon.com/ivs/latest/RealTimeAPIReference/Welcome.html) and [IVS Chat API](https://docs.aws.amazon.com/ivs/latest/ChatAPIReference/Welcome.html) for the separate stage and chat control planes.

## Topic-wise references

- **Channel versus stage.** A low-latency channel distributes a live stream to viewers. A real-time stage lets participants publish and subscribe to one another. Use a stage for guests who need to converse and a channel when the wider audience primarily watches. Review the workflow needed to send a composition to a channel. [Channel versus stage](https://docs.aws.amazon.com/ivs/latest/RealTimeUserGuide/what-is.html)
- **Encoder and player boundary.** Check supported ingest protocols, encoder settings and keyframe cadence. Keep an encoder’s ingest key confined to the publisher and use the IVS Player for the viewer experience. Capture both encoder and player signals during testing. [Encoder and player boundary](https://docs.aws.amazon.com/ivs/latest/LowLatencyUserGuide/streaming-config.html)
- **Stage permissions and role changes.** Issue short-lived participant tokens with the required capabilities. Plan what happens when a presenter goes offline or switches devices, and show participants their local microphone and camera state. [Stage permissions and role changes](https://docs.aws.amazon.com/ivs/latest/RealTimeUserGuide/getting-started-create-stage.html)
- **Private channel playback.** Separate a stream key from the signed viewer token for a private channel. Decide which server authorizes viewer playback and review token lifetime, start and expiry behavior. [Private channel playback](https://docs.aws.amazon.com/ivs/latest/LowLatencyUserGuide/private-channels.html)
- **Recording and audience interaction.** Evaluate recording and playback as separate workflows. A channel can record to S3 with a recording configuration. Check how delayed recording artifacts, storage access and retention affect replay. [IVS Chat documentation](https://docs.aws.amazon.com/ivs/latest/ChatUserGuide/what-is.html) [Recording and audience interaction](https://docs.aws.amazon.com/ivs/latest/LowLatencyUserGuide/record-to-s3.html)
- **Audience size and cost.** Model low-latency input and output usage using event duration and viewer demand. Model real-time participation separately. Check the relevant Regional quotas and whether viewers need to publish audio or video. [Audience size and cost](https://aws.amazon.com/ivs/pricing/)

### Design interactive streaming for a fictional event

**Verification** Design exercise.

- **Requirements.** Two hosts need a conversation. Most viewers watch and may send text messages. The event producer needs a replay later.
- **Design.** Use a real-time stage for the hosts and a low-latency channel for the audience by sending a stage composition to that channel. Give the app a separate chat path and configure recording for the channel.
- **Trade-off.** A combined workflow adds participant, publisher and audience identity flows. Keep a fallback source for a planned break and monitor the transition to the channel.
- **Expected result.** A guest token grants stage capabilities, the attendee can play the channel when authorized, and a recording destination is defined before the event.

| Role | Needs | Delivery path |
| --- | --- | --- |
| Hosts | Publish and receive the conversation | Real-time stage |
| Viewers | Watch with low latency and optionally send messages | Low-latency channel and separate chat room |
| Replay editor | Retrieve the recorded program | S3 recording destination |

## Development and troubleshooting tools

- **Viewers receive a playback authorization error.** Confirm that the channel requires authorization and that the viewer token binds the correct channel and expiry. Compare an authorized playback request with a failing one before changing the encoder. [Troubleshooting reference](https://docs.aws.amazon.com/ivs/latest/LowLatencyUserGuide/private-channels.html)
- **The player buffers while the channel is live.** Compare ingest bitrate and keyframes with player-side events and latency. Use another known connection to distinguish an ingest issue from a delivery issue for one viewer. [Troubleshooting reference](https://docs.aws.amazon.com/ivs/latest/LowLatencyUserGuide/troubleshooting-faqs.html)

## Videos and training

### Foundations

- [AWS What's Next ft. Amazon IVS](https://www.youtube.com/watch?v=bD_kpSNh50U) · Amazon Web Services. Identify the service components and distinguish the viewer path from production controls. Review the current docs for modes added after the recording.
- [Adding Live, Interactive Video to Your Application with Amazon IVS - Todd Sharp - NDC London 2023](https://www.youtube.com/watch?v=yUd798ly5-U) · NDC Conferences. Follow an application demo and identify the division between the client SDK and the control plane. This talk uses a 2023 interface.

### Topic deep dives

- [Getting Started with Real-Time Streaming in Amazon IVS](https://www.youtube.com/watch?v=Sftz-h4gngA) · AWS for Media & Entertainment. Trace the stage workflow and look for publishing and subscription capabilities.
- [Build a UGC Live Streaming App with Amazon IVS: Intro to Real-Time with Amazon IVS (Lesson 4.1)](https://www.youtube.com/watch?v=pWKeAN-9ykU) · AWS Developers. Apply real-time stages to a user-generated content application and identify where participant permissions belong.
- [Build a UGC Live Streaming App with Amazon IVS: Adding Chat to a User's Channel Page (Lesson 8.1)](https://www.youtube.com/watch?v=fmfQU4FSqA8) · AWS Developers. Trace the chat room and token path separately from playback.

### Architecture and project walkthroughs

- [Build a UGC Live Streaming App with Amazon IVS: Creating a User (Lesson 2.1)](https://www.youtube.com/watch?v=cdBtSqBAH-A) · AWS Developers. Identify the application-side user record and what belongs in the app's own identity model.

## DevOps and infrastructure as code

- **CloudFormation IVS Channel.** Review Authorized, LatencyMode and RecordingConfigurationArn. Keep stream keys and token-signing material out of configuration repositories. [CloudFormation IVS Channel](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ivs-channel.html)

## Security and enterprise architecture

- **Server-side compositing and private access.** Assign ownership for stage token issuance, producer access, recording retention and channel viewer claims. Monitor each stage-to-channel handoff and decide how operators fail back to a standby feed. [Server-side compositing and private access](https://docs.aws.amazon.com/ivs/latest/RealTimeUserGuide/server-side-composition.html)

## Study plan

1. Read the guidance on [Channel versus stage](https://docs.aws.amazon.com/ivs/latest/RealTimeUserGuide/what-is.html) and watch [AWS What's Next ft. Amazon IVS](https://www.youtube.com/watch?v=bD_kpSNh50U). Draw the path from hosts to stage, channel and player while keeping the audience chat path separate.
2. Work through [Design interactive streaming for a fictional event](#design-interactive-streaming-for-a-fictional-event). Explain which role grants the host token, encoding credentials and viewer access. Map both audiences from the fixture to the correct resource.
3. Use the troubleshooting section to separate failed authorization from poor playback on one network. Choose the evidence you would gather first.

## Start-here bookmarks

- [Low-Latency Streaming User Guide](https://docs.aws.amazon.com/ivs/latest/LowLatencyUserGuide/what-is.html) for the main components and supported workflows.
- [Channel versus stage](https://docs.aws.amazon.com/ivs/latest/RealTimeUserGuide/what-is.html) for the first design decision.
- [Design interactive streaming for a fictional event](#design-interactive-streaming-for-a-fictional-event) for an example with expected evidence.
