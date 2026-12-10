# AWS Cloud Digital Interface SDK

[Media Services](README.md) · [AWS Elemental MediaLive](aws-elemental-medialive.md) · [AWS Elemental MediaConnect](aws-elemental-mediaconnect.md) · [Amazon EC2](../compute/amazon-ec2.md)

The AWS Cloud Digital Interface (CDI) SDK carries uncompressed media between applications in AWS. Learn where an uncompressed contribution path fits and how to establish its bandwidth, timing and format requirements.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [SDK User Guide](https://docs.aws.amazon.com/CDI-SDK/latest/ug/what-is.html) | Read the service model and prerequisites. |
| [AWS CDI product and FAQ resources](https://aws.amazon.com/media-services/resources/cdi/) | Review common use cases and operating constraints. |
| [Related EC2 pricing](https://aws.amazon.com/ec2/pricing/) | Check the cost model and billing dimensions. |
| [SDK API documentation](https://aws.github.io/aws-cdi-sdk/mainline/index.html) | Review the supported operations and the permissions they require. |
| [EFA supported configurations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html) | Read the service model and prerequisites. |
| [Getting started with the SDK](https://docs.aws.amazon.com/CDI-SDK/latest/ug/getting-started.html) | Read the service model and prerequisites. |
| [AWS CDI SDK source and release notes](https://github.com/aws/aws-cdi-sdk) · [EFA instance and configuration requirements](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html) | And . Estimate the EC2 and attached infrastructure costs for the deployment |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Contribution path and audience delivery | CDI exchanges raw media between compatible cloud producers and consumers. Plan to encode before viewer distribution. A feed arriving across the public internet needs a contribution path designed for that network. | [Contribution path and audience delivery](https://docs.aws.amazon.com/CDI-SDK/latest/ug/what-is.html) |
| EFA and topology | Check Elastic Fabric Adapter support, compatible resources, operating system and placement. Read the documented topology before designing a raw feed. The network, producer and receiver each need capacity for the chosen format. | [EFA and topology](https://aws.amazon.com/blogs/hpc/how-we-enabled-uncompressed-live-video-with-cdi-over-efa/) |
| Media payload and timing | Review the Audio, Video and Metadata (AVM) representation and timestamps. Match sampling, image dimensions and frame rate at both ends, then check offsets and ordering at the receiver. | [Media payload and timing](https://aws.github.io/aws-cdi-sdk/mainline/AVM_home_page.html) |
| Managed downstream integration | Choose CDI when an adjacent graphics or production system exchanges uncompressed media with an encoder. Review supported managed input settings separately from the SDK API and leave room for downstream encoding. | [Managed downstream integration](https://docs.aws.amazon.com/medialive/latest/ug/setup-input-cdi-vpc.html) |

### Budget an uncompressed graphics feed

**Verification** Design exercise.

- **Requirements.** A fictional switcher must pass 1920 × 1080 video at 60 frames/s with 10-bit 4:2:2 active pixels to a second compatible component. The design estimates video payload only.
- **Design.** Use 20 bits per active pixel on average, then calculate 1920 × 1080 × 60 × 20. Reserve additional capacity for transport, audio, metadata, headroom and any implementation overhead.
- **Trade-off.** An uncompressed path preserves the source format through graphics processing and requires controlled placement, capacity and format agreement.
- **Expected result.** The lower-bound active video payload is about 2.49 Gbit/s. A one-gigabit path misses that threshold before overhead. Send encoded output onwards for distribution.

| Component | Design value |
| --- | --- |
| Active picture | 1920 × 1080 at 60 frames/s |
| Sample packing assumption | 10-bit 4:2:2 averages 20 bits per active pixel |
| Active-picture rate | 2,488,320,000 bits/s |
| Capacity review | Add headroom and all non-picture traffic, then test the actual host and format. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The receiver is connected but audio or picture is absent | Compare the negotiated application format and AVM metadata with a known fixture, then use SDK connection and transfer status to separate layout or timing issues from transfer errors. | [Troubleshooting reference](https://aws.github.io/aws-cdi-sdk/mainline/AVM_home_page.html) |
| Repeated drops begin as a second feed starts | Compare concurrent payload budgets, producer and consumer rates and available interface capacity. Check whether a simplified one-feed test stops the drops. | [Troubleshooting reference](https://aws.amazon.com/blogs/hpc/how-we-enabled-uncompressed-live-video-with-cdi-over-efa/) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [IP Oktoberfest 2021 - Thomas Edwards - Live Video in the Cloud with JPEG XS and AWS CDI](https://www.youtube.com/watch?v=GDbXSdcd6jY) | AIMS Alliance for IP Media Solutions | 2021-10 | Compare a mezzanine codec over a contribution link with CDI for raw media transfer inside a cloud production workflow. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Elastic Fabric Adapter - HPC Networking on AWS](https://www.youtube.com/watch?v=WZWlmAu2UZ0) | Amazon Web Services | 2021-01 | Understand EFA's networking role. Use the CDI setup guide for the media-specific prerequisites. |
| [What is the Elastic Fabric Adapter from AWS?](https://www.youtube.com/watch?v=inJxFXMMp0U) | HPC Tech Shorts | 2022-11 | Use the short EFA explanation to review instance and network assumptions. It provides networking context for the SDK. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2020: FOX: Uncompressed live sports in the cloud](https://www.youtube.com/watch?v=TSdkwA-id_U) | AWS Events | 2021-02 | Trace where an uncompressed link fits in an actual live-sports production architecture. Check current supported instances and SDK guidance before adopting older details. |

For current SDK installation, format interfaces and placement requirements, use the [CDI SDK documentation](https://aws.github.io/aws-cdi-sdk/mainline/index.html). The film examples cover the architecture and underlying network.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CDI SDK release and install instructions | Pin a reviewed SDK revision with compatible drivers and instance settings. Run build and synthetic format checks in CI, then document the target topology separately from unit tests. | [CDI SDK release and install instructions](https://github.com/aws/aws-cdi-sdk) |
| CI/CD or operational review | Use this expected result as the acceptance check. The lower-bound active video payload is about 2.49 Gbit/s. A one-gigabit path misses that threshold before overhead. Send encoded output onwards for distribution. | [CDI SDK release and install instructions](https://github.com/aws/aws-cdi-sdk) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| EC2 EFA prerequisites | Keep transport interfaces within the intended production boundary. The platform team owns placement, networking and instance capacity. The media team owns format compatibility, timing evidence and backup routing. [EC2 EFA prerequisites](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/efa.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the guidance on [Contribution path and audience delivery](https://docs.aws.amazon.com/CDI-SDK/latest/ug/what-is.html) and watch [IP Oktoberfest 2021 - Thomas Edwards - Live Video in the Cloud with JPEG XS and AWS CDI](https://www.youtube.com/watch?v=GDbXSdcd6jY). Draw the producer, EFA-enabled transport and consumer, then show where encoding starts. |
| 2 | Work through [Budget an uncompressed graphics feed](#budget-an-uncompressed-graphics-feed). Calculate the payload and explain which transport, audio and timing assumptions remain to be checked. |
| 3 | Choose one measurement that separates incompatible media parameters from network capacity pressure. |

## Start-here bookmarks

- [SDK User Guide](https://docs.aws.amazon.com/CDI-SDK/latest/ug/what-is.html) for the main components and supported workflows.
- [Contribution path and audience delivery](https://docs.aws.amazon.com/CDI-SDK/latest/ug/what-is.html) for the first design decision.
- [Budget an uncompressed graphics feed](#budget-an-uncompressed-graphics-feed) for an example with expected evidence.
