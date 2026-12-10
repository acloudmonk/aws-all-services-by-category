# AWS Elemental MediaPackage

[Media Services](README.md) · [AWS Elemental MediaLive](aws-elemental-medialive.md) · [AWS Elemental MediaConvert](aws-elemental-mediaconvert.md) · [AWS Elemental MediaTailor](aws-elemental-mediatailor.md) · [Amazon S3](../storage/amazon-s3.md)

MediaPackage packages encoded media at an origin for delivery as streaming manifests and segments. Learn the V2 live workflow, the encoder and CDN boundaries, and how to diagnose a broken playback path.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [V2 User Guide](https://docs.aws.amazon.com/mediapackage/latest/userguide/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/mediapackage/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/mediapackage/pricing/) | Check the cost model and billing dimensions. |
| [V2 Live API](https://docs.aws.amazon.com/mediapackage/latest/APIReference/Welcome.html) | Read the service model and prerequisites. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/mediapackage.html) | Confirm limits, endpoint scope and Regional availability. |
| [General live processing flow](https://docs.aws.amazon.com/mediapackage/latest/userguide/what-is-flow-gen.html) | Read the service model and prerequisites. |
| [V2 documentation](https://docs.aws.amazon.com/mediapackage/latest/userguide/) · [AWS lifecycle table](https://docs.aws.amazon.com/general/latest/gr/full_shutdown_services.html) | For new design decisions and  for the MediaPackage and MediaLive isolated-Region shutdown. Check the General Reference for Regional availability |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Channel groups, channels and endpoints | A channel receives upstream live feeds. An origin endpoint configures the viewer-facing packaged outputs at the origin. Verify the ingest contract, package format and endpoint policy together before connecting a CDN. | [Channel groups, channels and endpoints](https://docs.aws.amazon.com/mediapackage/latest/userguide/endpoints.html) |
| Manifests, segments and renditions | In HLS, a multivariant playlist points to media playlists, which in turn describe ordered segments. In a live media playlist, the first media sequence advances as old segments leave the window. Confirm that the listed URIs resolve and the retained window covers playback needs. | [Manifests, segments and renditions](https://datatracker.ietf.org/doc/html/rfc8216) |
| Origin security and delivery | Use the documented V2 CDN authorization and restrict direct origin requests. Configure cache keys and lifetimes around the distinct needs of manifests and segments. | [CDN recommendations](https://docs.aws.amazon.com/mediapackage/latest/userguide/cdn-recommendations.html) · [Origin security and delivery](https://docs.aws.amazon.com/mediapackage/latest/userguide/cdn-auth.html) |
| Input redundancy | Use the recommended pair of matching inputs for redundant ingest. Track encoder and origin timestamps and validate origin and CDN separately during a failover rehearsal. | [Input redundancy](https://docs.aws.amazon.com/mediapackage/latest/userguide/what-is-flow-gen.html) |
| Live-to-VOD, encryption and versions | Review how a bounded clip from a live stream becomes a VOD asset. Check the selected version before reusing earlier endpoint examples. Compare the timeline, format, time-shift window and encryption requirements for live and replay. | [MediaPackage V2 quotas](https://docs.aws.amazon.com/mediapackage/latest/userguide/quotas.html) · [Live-to-VOD, encryption and versions](https://docs.aws.amazon.com/mediapackage/latest/userguide/live-to-vod.html) |

### Validate a fictional live HLS playlist

**Verification** Simulated.

- **Requirements.** One rendition uses six-second media segments. A client polls two consecutive windows. Each window should cover 18 seconds and every listed segment name should refer to an available object.
- **Design.** Use two synthetic media playlists and a set representing the available segments. Check durations, the next sequence number and the sequence-to-segment identity across windows. Deliberately remove a referenced segment from the fixture.
- **Trade-off.** This small parser checks the declared fixture contract. A production playback check also covers multiple renditions, real HTTP responses, codec and timing compatibility, and player behavior.
- **Expected result.** The first sequence advances from 101 to 102. Both windows cover 18 seconds, two entries overlap consistently, and a missing segment fails validation.

The fixture checks two consecutive media playlists for one rendition. Run the script with Python 3. Neither segment files nor AWS access are required.

```python
from dataclasses import dataclass
from decimal import Decimal


@dataclass(frozen=True)
class Segment:
    sequence: int
    uri: str
    seconds: Decimal


def read_fixture(playlist, available):
    lines = playlist.strip().splitlines()
    if lines[0] != "#EXTM3U":
        raise ValueError("Missing HLS header")
    target = int(lines[1].removeprefix("#EXT-X-TARGETDURATION:"))
    start = int(lines[2].removeprefix("#EXT-X-MEDIA-SEQUENCE:"))
    entries = lines[3:]
    if len(entries) != 6:
        raise ValueError("Expected three duration and URI pairs")
    segments = []
    for offset in range(0, len(entries), 2):
        duration, uri = entries[offset:offset + 2]
        seconds = Decimal(duration.removeprefix("#EXTINF:").rstrip(","))
        if not 0 < seconds <= target:
            raise ValueError(f"Duration outside the fixture budget: {uri}")
        if uri not in available:
            raise ValueError(f"Missing segment: {uri}")
        segments.append(Segment(start + offset // 2, uri, seconds))
    if sum(segment.seconds for segment in segments) != 18:
        raise ValueError("Expected an 18-second fixture window")
    return segments


def compare_windows(earlier, later):
    if later[0].sequence != earlier[0].sequence + 1:
        raise ValueError("Expected the next media sequence")
    if earlier[1:] != later[:-1]:
        raise ValueError("Overlapping segment identity changed")


def fixture(sequence, names):
    header = ["#EXTM3U", "#EXT-X-TARGETDURATION:6",
              f"#EXT-X-MEDIA-SEQUENCE:{sequence}"]
    rows = [row for name in names for row in ("#EXTINF:6,", name)]
    return "\n".join(header + rows)


available = {"shot-101.ts", "shot-102.ts", "shot-103.ts", "shot-104.ts"}
first_names = ["shot-101.ts", "shot-102.ts", "shot-103.ts"]
second_names = ["shot-102.ts", "shot-103.ts", "shot-104.ts"]
first = read_fixture(fixture(101, first_names), available)
second = read_fixture(fixture(102, second_names), available)
compare_windows(first, second)
print("Media sequence 101 -> 102, 18 seconds per window, two retained segments")

tests = [
    (
        "Missing segment: shot-104.ts",
        fixture(102, second_names),
        available - {"shot-104.ts"},
    ),
    (
        "Expected the next media sequence",
        fixture(104, second_names),
        available,
    ),
    (
        "Overlapping segment identity changed",
        fixture(102, ["shot-103.ts", "shot-102.ts", "shot-104.ts"]),
        available,
    ),
    (
        "Expected an 18-second fixture window",
        fixture(102, second_names).replace("#EXTINF:6,", "#EXTINF:5,", 1),
        available,
    ),
]
for expected, playlist, objects in tests:
    try:
        compare_windows(first, read_fixture(playlist, objects))
    except ValueError as error:
        assert str(error) == expected, error
        print(f"Rejected: {error}")
    else:
        raise AssertionError(f"Expected failure: {expected}")
```

The script produces the following output.

```text
Media sequence 101 -> 102, 18 seconds per window, two retained segments
Rejected: Missing segment: shot-104.ts
Rejected: Expected the next media sequence
Rejected: Overlapping segment identity changed
Rejected: Expected an 18-second fixture window
```

The available-segment set models object availability. A real playback check resolves actual URLs, inspects HTTP and cache behavior, and verifies segments against a player.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The live playlist loads and a segment returns an error | Check the absolute URL obtained from the playlist URI and the base path. Compare authorized origin evidence with the CDN response to catch stale manifests, cache rules or path mismatches. | [Troubleshooting reference](https://docs.aws.amazon.com/mediapackage/latest/userguide/cdn-recommendations.html) |
| Playback freezes during a contribution interruption | Compare both upstream encoder paths, current origin playlist sequence and CDN cache age over the same interval. Confirm the secondary input carries matching media and observe whether the live window advances. | [Troubleshooting reference](https://docs.aws.amazon.com/mediapackage/latest/userguide/what-is-flow-gen.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Service Overview: AWS Elemental MediaPackage](https://www.youtube.com/watch?v=x7yaqWvncz8) | AWS for Media & Entertainment | Unknown | Identify the packager's position after an upstream encoder. Use the current V2 docs for resource and API names. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS for M&E Video Tutorials: CDN Authorization for AWS Elemental MediaPackage](https://www.youtube.com/watch?v=UQDUnsGmXOE) | AWS for Media & Entertainment | 2022-02 | Review the motivation for protecting the origin. Follow current V2 CDN authorization guidance when implementing it. |
| [WWDC21: Improve global streaming availability with HLS Content Steering \| Apple](https://www.youtube.com/watch?v=n0BZtYIQUmg) | Apple Developer | 2025-04 | Review how HLS content steering relates to client delivery paths. This is protocol context from Apple. |
| [WWDC21: Transition media gaplessly with HLS \| Apple](https://www.youtube.com/watch?v=V68mBdrjtXk) | Apple Developer | 2025-01 | Review timeline and switching concepts for HLS transitions. Compare them with the manifest fixture's overlapping segments. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Building a Live Video Channel with MediaLive, MediaPackage and CloudFront](https://www.youtube.com/watch?v=HHZ48BQ8xc0) | VSVDev | 2023-12 | Trace the independent MediaLive-to-CDN example. Check the current V2 ingest and authorization documentation for config details. |
| [AWS re:Invent 2019: [REPEAT 1] Hotstar: Live streaming at record scale (MDS313-R1)](https://www.youtube.com/watch?v=cd40-l-6EmI) | AWS Events | 2019-12 | Identify the origin and CDN responsibilities in this historical large-event case study. Use it for design, with the V2 guide for current setup. |
| [AWS re:Invent 2018: How Pac-12 Streams Hundreds of Live Events (CTD306)](https://www.youtube.com/watch?v=v3N2x2s3PWM) | Amazon Web Services | Unknown | Look for operational decisions about origination and delivery across many scheduled events. Current APIs and console steps may differ. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation MediaPackageV2 OriginEndpoint | Review segment and manifest properties, startover window and channel identity. Test endpoint policy and route changes before production traffic is switched. | [CloudFormation MediaPackageV2 OriginEndpoint](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-mediapackagev2-originendpoint.html) |
| AWS CLI and SDK | Inspect the request and response for `get-origin-endpoint`. Compare service state and identifiers with those expected in the worked example. | [CLI get-origin-endpoint](https://docs.aws.amazon.com/cli/latest/reference/mediapackagev2/get-origin-endpoint.html) · [Boto3 mediapackagev2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/mediapackagev2.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The first sequence advances from 101 to 102. Both windows cover 18 seconds, two entries overlap consistently, and a missing segment fails validation. | [CloudFormation MediaPackageV2 OriginEndpoint](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-mediapackagev2-originendpoint.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| CDN authorization setup | Assign production staff ownership of ingest identity, origin endpoint policy and CDN access. Test restricted direct access as well as viewer playback. Model recurring CDN and origin usage alongside media settings. [CDN authorization setup](https://docs.aws.amazon.com/mediapackage/latest/userguide/cdn-auth-setup.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the guidance on [Channel groups, channels and endpoints](https://docs.aws.amazon.com/mediapackage/latest/userguide/endpoints.html) and watch [Service Overview: AWS Elemental MediaPackage](https://www.youtube.com/watch?v=x7yaqWvncz8). Trace the live media path from encoder to origin endpoint, CDN and player. |
| 2 | Work through [Validate a fictional live HLS playlist](#validate-a-fictional-live-hls-playlist). Run the playlist fixture locally and explain why each of the four broken inputs is rejected. |
| 3 | Read the origin authorization and cache guidance. Identify what you would check if a current manifest references a segment that the viewer cannot retrieve. |

## Start-here bookmarks

- [V2 User Guide](https://docs.aws.amazon.com/mediapackage/latest/userguide/) for the main components and supported workflows.
- [Channel groups, channels and endpoints](https://docs.aws.amazon.com/mediapackage/latest/userguide/endpoints.html) for the first design decision.
- [Validate a fictional live HLS playlist](#validate-a-fictional-live-hls-playlist) for an example with expected evidence.
