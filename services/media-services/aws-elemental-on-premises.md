# AWS Elemental On-Premises

[Media Services](README.md) · [AWS Elemental MediaConnect](aws-elemental-mediaconnect.md) · [AWS Elemental MediaLive](aws-elemental-medialive.md) · [AWS Elemental MediaConvert](aws-elemental-mediaconvert.md)

AWS Elemental On-Premises covers software and appliances for media processing at a customer location. Learn how local live and file encoders fit a hybrid plant and where local operations hand off to cloud distribution.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [On-Premises User Guide](https://docs.aws.amazon.com/elemental-onprem/latest/ug/what-is.html) | Read the service model and prerequisites. |
| [Support FAQ](https://aws.amazon.com/elemental-appliances-software/support/faqs/) | Review common use cases and operating constraints. |
| [Elemental Live product and sales](https://aws.amazon.com/elemental-live/) | Read the service model and prerequisites. |
| [Elemental Live User Guide](https://docs.aws.amazon.com/elemental-live/latest/ug/) | Read the service model and prerequisites. |
| [On-Premises documentation](https://docs.aws.amazon.com/elemental-onprem/latest/ug/) | Read the service model and prerequisites. |
| [Elemental Server documentation](https://docs.aws.amazon.com/elemental-server/) · [Elemental on-premises support](https://aws.amazon.com/elemental-appliances-software/support/faqs/) | And . Obtain the current appliance or software terms through the product page and verify physical and network capacity for the installed version |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Live, Server and Conductor | Review Elemental Live for live encoding, Elemental Server for file processing, and Conductor products for managing supported deployments. Confirm current versions, procurement and support terms with the appropriate product documentation. | [Live, Server and Conductor](https://docs.aws.amazon.com/elemental-onprem/latest/ug/what-is.html) |
| Local source and output | Select supported local input and output interfaces and agree on media format with the downstream system. Check signal continuity, audio mapping and operator monitoring before connecting cloud outputs. | [Local source and output](https://docs.aws.amazon.com/elemental-live/latest/ug/) |
| Hybrid boundary | The production team owns source and local encoding. The cloud team owns contribution and distribution integration. Rehearse an alternate handoff and document which part of the event remains available if the WAN drops. | [Hybrid boundary](https://aws.amazon.com/blogs/media/how-to-stream-4k-hdr-live-video-youtube-using-aws-elemental-live-aws-elemental-medialive-hls-ingest/) |
| Appliance, Link and cloud encoders | Elemental Link is a capture device for supported MediaLive workflows. Elemental Live performs local encoding under local operational control. Compare source, encoding and management responsibilities before selecting equipment. | [Appliance, Link and cloud encoders](https://aws.amazon.com/elemental-link/) |

### Review a fictional venue encoder handoff

**Verification** Design exercise.

- **Requirements.** A venue needs a local program monitor and a contribution feed to the cloud. The backup route is connected to a separate network path. The fixture includes a network interruption at the handoff.
- **Design.** Keep the local program path independent of the WAN and prepare a supported cloud contribution output. Establish who switches routes, which timestamps to compare and how to recover the primary.
- **Trade-off.** Local control adds equipment, lifecycle and operator obligations. An independent backup route can preserve cloud contribution if capacity and failover are verified.
- **Expected result.** The local monitor keeps receiving program during the WAN interruption. The cloud team records whether the backup path receives an equivalent live contribution feed.

| Layer | What the operator verifies |
| --- | --- |
| Local production | Source preview, audio and timing remain correct. |
| Venue uplink | Primary stops and backup transport carries the intended program. |
| Cloud receiver | The cloud input and encoder timeline match the known good contribution. |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Local preview is healthy and the cloud input sees nothing | Check the selected output, network route and receiving settings before changing the source encoder. Compare the local output status with transport source evidence. | [Troubleshooting reference](https://docs.aws.amazon.com/elemental-live/latest/ug/) |
| A node change breaks a known profile | Compare software release, enabled interfaces and encoder configuration with the last accepted revision. Validate preset changes on a representative node before applying them across the deployment. | [Troubleshooting reference](https://aws.amazon.com/elemental-appliances-software/support/faqs/) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Elemental Live Explained](https://www.youtube.com/watch?v=CISzLx6TbXc) | AWS for Media & Entertainment | 2019-09 | Identify the controls and responsibilities that remain with the on-site encoder operator. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Elemental Link introduction](https://www.youtube.com/watch?v=0s98UkJ5YyM) | AWS for Media & Entertainment | 2022-06 | Distinguish capture equipment from on-site encoding and cloud channel management. |
| [Order, unbox, and start streaming live video with AWS Elemental Link](https://www.youtube.com/watch?v=5UeccDbrYVg) | AWS for Media & Entertainment | 2020-07 | Use the physical setup walkthrough to see which controls are at the venue and which live in MediaLive. Check current hardware availability. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2018: Building and Moving Live Broadcasting to AWS (CTD305)](https://www.youtube.com/watch?v=jH8yF8bJ4P0) | Amazon Web Services | Unknown | Study how an older production architecture hands off between the broadcast plant and AWS. Verify current appliance and service documentation before applying its configuration. |

For installed-release automation and local fleet management, use the [Elemental On-Premises documentation](https://docs.aws.amazon.com/elemental-onprem/latest/ug/) alongside the encoder and capture walkthroughs.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Elemental Live configuration and versioned API | Keep tested presets and release records in review. This versioned API example illustrates the shape of automation. Use the API reference for the installed release, then compare all input mappings, audio settings and destinations before a change. | [Elemental Live configuration and versioned API](https://docs.aws.amazon.com/elemental-onprem/latest/pdf/live_2.20_api.pdf) |
| CI/CD or operational review | Use this expected result as the acceptance check. The local monitor keeps receiving program during the WAN interruption. The cloud team records whether the backup path receives an equivalent live contribution feed. | [Elemental Live configuration and versioned API](https://docs.aws.amazon.com/elemental-onprem/latest/pdf/live_2.20_api.pdf) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| AWS Elemental Support FAQs | Assign responsibilities for equipment maintenance, release timing, network restrictions and backup routing. Review hardware, support, licensing and separate cloud service costs with the procurement team. [AWS Elemental Support FAQs](https://aws.amazon.com/elemental-appliances-software/support/faqs/) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the guidance on [Live, Server and Conductor](https://docs.aws.amazon.com/elemental-onprem/latest/ug/what-is.html) and watch [AWS Elemental Live Explained](https://www.youtube.com/watch?v=CISzLx6TbXc). Draw local capture, encoding, monitoring and contribution responsibilities. |
| 2 | Work through [Review a fictional venue encoder handoff](#review-a-fictional-venue-encoder-handoff). Trace the venue scenario and identify which preview, output and receiver evidence should be available after the handoff changes. |
| 3 | Use the versioned product references to identify the preset, interface and rollback records that would belong in a change review. |

## Start-here bookmarks

- [On-Premises User Guide](https://docs.aws.amazon.com/elemental-onprem/latest/ug/what-is.html) for the main components and supported workflows.
- [Live, Server and Conductor](https://docs.aws.amazon.com/elemental-onprem/latest/ug/what-is.html) for the first design decision.
- [Review a fictional venue encoder handoff](#review-a-fictional-venue-encoder-handoff) for an example with expected evidence.
