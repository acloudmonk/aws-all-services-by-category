# Amazon GameLift Streams

[Game Development](README.md) · [Amazon GameLift Servers](amazon-gamelift-servers.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Amazon GameLift Streams runs a build on cloud compute and streams an interactive session to a compatible browser. Design the application, stream group, location capacity and session lifecycle for a playtest, then separate provisioning delay from browser or application failures.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer Guide](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/gamelift/streams/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/gamelift/streams/pricing/) | Check the cost model and billing dimensions. |
| [Service API](https://docs.aws.amazon.com/gameliftstreams/latest/apireference/Welcome.html) | Read the service model and prerequisites. |
| [Endpoints, limits and quotas](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/regions-quotas.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/streaming-process.html) | Read the service model and prerequisites. |
| [Web SDK setup](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/setting-up-web-sdk.html) · [browser and input compatibility](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/sdk-browsers-input.html) · [regional endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/gameliftstreams.html) | ,  and |
| [AWS instant play demo guidance](https://aws.amazon.com/blogs/gametech/best-practices-for-instant-play-demos-powered-by-amazon-gamelift-streams/) | Covers start time, client experience and capacity planning |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Application builds and runtime | Package the executable and its required files in S3, configure the application runtime and launch path, and verify game startup under the selected stream class. Keep build versions reproducible and review storage access independently from the browser path. | [Application builds and runtime](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/applications.html) |
| Stream group, class and location | A stream group allocates streaming capacity for its associated application or applications. The stream class defines compute characteristics and how many sessions share the available GPU resource. Choose a primary Region and supported locations near players, then verify application replication. | [Stream group, class and location](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/stream-groups.html) |
| Minimum, maximum and target-idle capacity | Always-on capacity defines the minimum kept allocated. Maximum capacity limits allocation. Target idle capacity keeps extra streaming capacity ready for bursts where sizing and quotas allow it. Verify compatible tenancy increments and per-location GPU quotas, and measure wait and idle costs together. | [Minimum, maximum and target-idle capacity](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/stream-groups.html) |
| Session placement and connection | The backend authorizes a player and requests a stream session. Use the Web SDK integration for browser signaling and establish the browser connection after session setup. A session request can prioritize supported locations; keep placement and connection statuses in separate telemetry. | [Session placement and connection](https://docs.aws.amazon.com/gameliftstreams/latest/apireference/API_StartStreamSession.html) |
| Browser and input compatibility | Validate the required browser, input devices, audio and network conditions. Test both normal wired and constrained networks. A reporting plan should distinguish the game's rendering and input loop from WebRTC connection and playback quality. | [Browser and input compatibility](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/sdk-browsers-input.html) |
| Session lifecycle and artifact export | Use `ConnectionTimeoutSeconds` for the browser connect or reconnect window and `SessionLengthSeconds` for the maximum total session length. [StartStreamSession parameters](https://docs.aws.amazon.com/gameliftstreams/latest/apireference/API_StartStreamSession.html) Terminate sessions deliberately and define what should persist at end of session. If exporting diagnostic files, grant only approved destination access and confirm when exports can occur. | [Session file export](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/stream-sessions-export-files.html) · [Session lifecycle and artifact export](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/stream-sessions.html) |
| Provisioning and player experience | Measure available capacity, time to session readiness, connection success and session duration. Estimate the billed footprint of always-on, held idle and newly allocated capacity. Decide whether to reserve capacity for predictable arrivals or tolerate more startup time in a sparse playtest. | [Provisioning and player experience](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/monitoring-cloudwatch.html) |

### Simulate browser playtest capacity and retry

**Verification** Simulated.

- **Requirements.** Four testers request sessions for an original build. The fixture has two ready slots, an overall limit of three, and an explicit startup delay for the third slot. One tester retries during startup.
- **Design.** Assign the two ready slots first. Track the third request as starting and count it against the limit. Ask the fourth tester to wait and retry. Use a stable request identity to avoid allocating another slot on the repeated third request.
- **Trade-off.** Keeping two slots ready reduces initial waits and creates idle cost. Scaling toward the limit can take time, and release and reuse in this fixture are simplified for teaching.
- **Expected result.** A and B get ready slots, C waits for startup, and D is asked to retry. The duplicate request for C creates no new allocation. After C starts and A ends, D receives the released slot.

The fixture uses one slot per tester. It models both ready capacity and a pending allocation. **Wait and retry** is a response from this fictional application. Actual stream sessions have AWS placement timeouts and status codes, and a shared stream class also has tenancy and quota constraints.

| Request | Capacity decision |
| --- | --- |
| A and B | Each takes one ready slot. |
| C | Third allocation starts and counts toward the hard limit. |
| D | No additional capacity is available in the fixture. |
| Repeat of C | Same player already has a pending allocation. |
| D after A ends | The fixture assigns the released ready slot. |

Run this Python 3 script locally.

```python
from dataclasses import dataclass, field


@dataclass
class PlaytestCapacity:
    ready_slots: int
    limit: int
    active: set[str] = field(default_factory=set)
    starting: set[str] = field(default_factory=set)

    def request(self, player):
        if player in self.active or player in self.starting:
            return "already assigned"
        if self.ready_slots:
            self.ready_slots -= 1
            self.active.add(player)
            return "ready slot assigned"
        allocated = len(self.active) + len(self.starting)
        if allocated >= self.limit:
            return "wait and retry"
        self.starting.add(player)
        return "startup pending"

    def finish_startup(self, player):
        self.starting.remove(player)
        self.active.add(player)

    def end(self, player):
        self.active.remove(player)
        self.ready_slots += 1


capacity = PlaytestCapacity(ready_slots=2, limit=3)
requests = ["A", "B", "C", "D", "C"]
results = [capacity.request(player) for player in requests]
assert results == [
    "ready slot assigned", "ready slot assigned", "startup pending",
    "wait and retry", "already assigned",
]
assert capacity.active == {"A", "B"}
assert capacity.starting == {"C"}

for player, outcome in zip(requests, results):
    print(f"{player}: {outcome}")

capacity.finish_startup("C")
assert capacity.active == {"A", "B", "C"}
capacity.end("A")
retry = capacity.request("D")
assert retry == "ready slot assigned"
assert capacity.active == {"B", "C", "D"}
assert capacity.ready_slots == 0 and not capacity.starting
print("C: startup completed")
print(f"D retry: {retry}")
```

The script prints the following output.

```text
A: ready slot assigned
B: ready slot assigned
C: startup pending
D: wait and retry
C: already assigned
C: startup completed
D retry: ready slot assigned
```

In production, the application would check actual AWS session state and ready capacity before allowing a retry. The Python state changes are driven by the fixture and perform no timed provisioning.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A stream request waits or fails before the browser connects | Check stream group state, replicated application state and usable capacity in the chosen locations. Compare the request's location preference, capacity quota and session status before investigating the browser. | [Troubleshooting reference](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/troubleshoot.html) |
| The stream starts but the browser cannot connect or loses input | Compare compatible browser and input support, network and signaling evidence, and session state. Try a known compatible client before changing graphics settings or scaling capacity. | [Troubleshooting reference](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/sdk-browsers-input.html) |
| The browser session opens but the build exits | Review launch path, runtime compatibility, dependencies and optional exported diagnostics. Compare one known working build with the failing build on the same compatible configuration. | [Troubleshooting reference](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/troubleshoot.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon GameLift Streams \| Amazon Web Services](https://www.youtube.com/watch?v=-CBOk0spp-Q) | Amazon Web Services | 2025-04 | Identify the hosted build, streamed session and compatible browser. Read the current docs for supported locations and stream classes. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Game streaming using Amazon GameLift Streams](https://www.youtube.com/watch?v=Owy3tvf6Jto) | AWS for Games | 2025-04 | Follow the game streaming demonstration and identify where app packaging, stream group setup and client launch happen. |
| [Unleash Game Streaming with Amazon GameLift Streams (Presented by Amazon Web Services)](https://www.youtube.com/watch?v=BWu33HtbHO4) | AWS for Games | 2025-04 | Review the architecture for deploying a runnable build and streaming it to players. Compare the tutorial's capacity settings with the current minimum, maximum and target-idle model. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Cloud Report: Playable Demos on GameLift Streams \| Amazon Web Services](https://www.youtube.com/watch?v=Nulv3cSORQg) | Amazon Web Services | 2026-08 | Follow the instant-play demo use case and identify which player steps matter before a playable stream appears. |
| [AWS re:Invent 2025 - Amazon GameLift Streams Powers Bandai Namco Entertainment's Metaverse (IND394)](https://www.youtube.com/watch?v=fOP_Or2gv8I) | AWS Events | 2025-12 | Review a production case that uses browser streaming. Identify its reach, startup experience and operational concerns. |

Use the [current capacity guide](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/stream-groups.html) and [Web SDK integration](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/setting-up-web-sdk.html) for configuration details. Older videos may use the former on-demand capacity field.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| GameLift Streams UpdateStreamGroup API | Review location capacity and application association during deployments. Use MaximumCapacity for current API changes where an older tutorial uses OnDemandCapacity. Version the Web SDK integration and authorize session starts on the backend. Use a stable `ClientToken` for retries of the same start request and correlate it with the resulting session identifier. | [GameLift Streams UpdateStreamGroup API](https://docs.aws.amazon.com/gameliftstreams/latest/apireference/API_UpdateStreamGroup.html) |
| AWS CLI and SDK | Inspect the request and response for `get-stream-group`. Compare service state and identifiers with those expected in the worked example. | [CLI get-stream-group](https://docs.aws.amazon.com/cli/latest/reference/gameliftstreams/get-stream-group.html) · [Boto3 gameliftstreams](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/gameliftstreams.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. A and B get ready slots, C waits for startup, and D is asked to retry. The duplicate request for C creates no new allocation. After C starts and A ends, D receives the released slot. | [GameLift Streams UpdateStreamGroup API](https://docs.aws.amazon.com/gameliftstreams/latest/apireference/API_UpdateStreamGroup.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| GameLift Streams access controls | Separate the role that publishes apps and edits capacity from the backend that starts player sessions. Keep application content and diagnostic exports in approved locations, limit who can retrieve them, set session limits, and review costs and user impact of failed starts. [GameLift Streams access controls](https://docs.aws.amazon.com/service-authorization/latest/reference/list_gameliftstreams.html) |

## Study plan

1. Watch [Introduction to Amazon GameLift Streams | Amazon Web Services](https://www.youtube.com/watch?v=-CBOk0spp-Q). Read the application/runtime and stream group guides. Draw where the build runs, what the backend authorizes and what the browser displays.
2. Work through [Simulate browser playtest capacity and retry](#simulate-browser-playtest-capacity-and-retry). Run the script and separate ready, starting and occupied capacity. Explain when a retry is appropriate and how the application can suppress duplicate requests.
3. Read the Web SDK and troubleshooting guides. Choose evidence for a full group, a build launch failure and a browser connection issue.

Use the [related guide](amazon-gamelift-servers.md) to compare which capacity limit belongs to multiplayer hosting and which governs a streamed browser session.

## Start-here bookmarks

- [Developer Guide](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/) for service scope and resource relationships.
- [Application builds and runtime](https://docs.aws.amazon.com/gameliftstreams/latest/developerguide/applications.html) for decisions that affect initial deployment.
- [Simulate browser playtest capacity and retry](#simulate-browser-playtest-capacity-and-retry) for an offline validation using fictional inputs.
