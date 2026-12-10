# Amazon GameLift Servers

[Game Development](README.md) · [Amazon GameLift Streams](amazon-gamelift-streams.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md)

Amazon GameLift Servers hosts dedicated game processes for multiplayer sessions. Learn how to choose a hosting model, compose a match, place it within latency and capacity constraints, and diagnose failures before the player can join.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer Guide](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/gamelift-intro.html) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/gamelift/servers/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/gamelift/servers/pricing/) | Check the cost model and billing dimensions. |
| [Service API](https://docs.aws.amazon.com/gameliftservers/latest/apireference/Welcome.html) | Read the service model and prerequisites. |
| [Endpoints, limits and quotas](https://docs.aws.amazon.com/general/latest/gr/gamelift.html) | Confirm limits, endpoint scope and Regional availability. |
| [Getting started](https://aws.amazon.com/gamelift/servers/getting-started/) | Read the service model and prerequisites. |
| [FlexMatch guide](https://docs.aws.amazon.com/gameliftservers/latest/flexmatchguide/match-intro.html) · [latency policies](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/queues-design-latency.html) · [pricing and cost planning](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/gamelift-intro-pricing.html) | ,  and |
| [Multiplayer session-based hosting architecture](https://docs.aws.amazon.com/solutions/multiplayer-session-based-game-hosting-on-aws/) | For the client, backend, fleet and supporting services |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Hosting models and deployment units | Decide who owns the underlying compute. Managed EC2 fleets run uploaded builds. Managed container fleets package server software and dependencies into container images. Anywhere fleets integrate player session management with compute you operate. Verify SDK, operating system, Regions, artifacts and instance support for the fleet type you select. | [Hosting models and deployment units](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/fleets-intro.html) |
| Server process and health | Trace server SDK initialization, readiness, the start-session callback, session activation, and shutdown. A host can be provisioned before a game process is ready. Measure process startup and avoid advertising capacity until the build is initialized. | [Server process and health](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/gamelift-sdk-server-api.html) |
| Ticket, game session, and player session | A game session identifies the match running on a server process. A player session reserves a player slot and can supply a player-session identifier the server validates at join. Trace matchmaking tickets, placements and player sessions separately so a match that exists in the control plane does not obscure a failed join. | [Ticket, game session, and player session](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/gamelift-sdk-interactions.html) |
| FlexMatch and rule sets | A matchmaking configuration uses a rule set to group suitable players. Check skill, team size, player acceptance, ticket timeout, expansion and backfill as applicable. Decide whether FlexMatch delivers a result for a separate hosting system or uses a queue to request managed placement. | [FlexMatch and rule sets](https://docs.aws.amazon.com/gameliftservers/latest/flexmatchguide/gamelift-match.html) |
| Queue priorities, latency and fallback | A game session queue evaluates configured locations and destinations for capacity. If latency is the ranking criterion, GameLift Servers uses average player latency for location ranking. Evaluate each player's ceiling separately with the configured latency policies, and consider cost, destination ordering and placement timeout. Avoid assuming that the best network location always has space. | [Queue priorities, latency and fallback](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/queues-design-priority.html) |
| Scaling and rollout | Compare CloudWatch `AvailableGameSessions`, pending request `QueueDepth` and process health ahead of a peak. If activations are capped, inspect `ConcurrentActivatableGameSessions` for slots that can start immediately. [Fleet and queue metrics](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/monitoring-cloudwatch.html) Compare a target-based spare-capacity policy with scheduled changes for a playtest. Roll a new build through a separate pilot destination, preserve active sessions during the transition and watch placement time and join success. | [Scaling and rollout](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/fleets-autoscaling.html) |
| Events and diagnostic identity | Record a ticket identifier, placement identifier and game session ID in the backend. Time the route from ticket creation to placement and validated join. Use aggregate queue and fleet evidence for capacity decisions, and use individual events to find the failed stage. | [Events and diagnostic identity](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/queues-placement-insights.html) |

### Simulate matchmaking and regional fallback for a playtest

**Verification** Simulated.

- **Requirements.** An original two-player cooperative playtest admits pairs whose skill ratings differ by no more than 100. The fictional east and west locations start with one free session each. The fixture rejects a location if any matched player exceeds 80 ms there.
- **Design.** Form pairs in request order. Filter placements with the per-player limit and rank eligible locations by average player latency. Reserve a session in the preferred location if available, or use the next eligible location. Let one preferred launch wait until returned capacity is available.
- **Trade-off.** A latency ceiling protects the expected experience but reduces fallback choices. A looser rule could reduce waiting at the cost of accepting worse connections. Additional warm server capacity incurs idle cost.
- **Expected result.** A+B uses east, C+D uses west after east fills, and E+F waits because west exceeds their ceiling. G and H remain unmatched. When one east slot returns, E+F uses it.

The fixture uses a simple, input-order pairing rule and two fictional locations. Production FlexMatch evaluates its actual rules and ticket lifecycle, and real queue placement also considers configured priorities, available destinations, and timeout. The exercise checks match eligibility and hosting capacity independently.

| Pair | East average | West average | Expected placement |
| --- | ---: | ---: | --- |
| A+B | 36 ms | 55 ms | East has the best average and one free session. |
| C+D | 38.5 ms | 61.5 ms | East is occupied. West stays within the ceiling. |
| E+F | 47 ms | 102.5 ms | West is ineligible for both players. Wait for an east slot. |

Run this Python 3 script locally.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Player:
    name: str
    skill: int
    latency_ms: dict[str, int]


def pair_players(players, max_skill_gap):
    waiting = list(players)
    pairs = []
    unmatched = []
    while waiting:
        first = waiting.pop(0)
        partner_index = next(
            (i for i, player in enumerate(waiting)
             if abs(first.skill - player.skill) <= max_skill_gap),
            None,
        )
        if partner_index is None:
            unmatched.append(first)
        else:
            pairs.append((first, waiting.pop(partner_index)))
    return pairs, unmatched


def place(pair, free_slots, max_latency_ms):
    eligible = []
    for location, slots in free_slots.items():
        if slots == 0 or any(location not in player.latency_ms for player in pair):
            continue
        latencies = [player.latency_ms[location] for player in pair]
        if max(latencies) <= max_latency_ms:
            eligible.append((sum(latencies) / len(latencies), location))
    if not eligible:
        return None
    _, chosen = min(eligible)
    free_slots[chosen] -= 1
    return chosen


players = [
    Player("A", 1000, {"east": 32, "west": 52}),
    Player("B", 1050, {"east": 40, "west": 58}),
    Player("C", 1060, {"east": 35, "west": 58}),
    Player("D", 1100, {"east": 42, "west": 65}),
    Player("E", 1250, {"east": 45, "west": 95}),
    Player("F", 1280, {"east": 49, "west": 110}),
    Player("G", 1450, {"east": 55, "west": 60}),
    Player("H", 1800, {"east": 60, "west": 58}),
]
pairs, unmatched = pair_players(players, max_skill_gap=100)
assert [(a.name, b.name) for a, b in pairs] == [("A", "B"), ("C", "D"), ("E", "F")]
assert [player.name for player in unmatched] == ["G", "H"]
free_slots = {"east": 1, "west": 1}
outcomes = [place(pair, free_slots, max_latency_ms=80) for pair in pairs]
assert outcomes == ["east", "west", None]
assert free_slots == {"east": 0, "west": 0}

for (first, second), location in zip(pairs, outcomes):
    print(f"{first.name}+{second.name}: {location or 'waiting for placement'}")
print("Unmatched: " + ", ".join(player.name for player in unmatched))

# East session ends and becomes available again.
free_slots["east"] += 1
recovered = place(pairs[-1], free_slots, max_latency_ms=80)
assert recovered == "east"
assert free_slots == {"east": 0, "west": 0}
print(f"After east frees capacity: E+F -> {recovered}")
```

The script prints the following output.

```text
A+B: east
C+D: west
E+F: waiting for placement
Unmatched: G, H
After east frees capacity: E+F -> east
```

The example stores free game sessions in memory. Its second placement attempt represents an application check after capacity becomes available. When configuring a real queue, evaluate its pending requests, retry strategy and timeout separately.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A ticket has no match before the playtest ends | Compare team size, skill spread, available players, latency, acceptance and rule expansion settings. Check ticket status before changing fleet capacity. | [Troubleshooting reference](https://docs.aws.amazon.com/gameliftservers/latest/flexmatchguide/gamelift-match.html) |
| A match exists but placement is delayed or times out | Check queue destinations, latency policies, ready fleet processes and placement events. Compare the intended destination and actual fleet capacity before assuming a matchmaking problem. | [Troubleshooting reference](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/queues-placement-insights.html) |
| Placement succeeds and the player cannot join | Verify the game process activated the session and look at the returned connection configuration, client reachability and server-side player-session validation. Correlate by the same session identifier. | [Troubleshooting reference](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/gamelift-sdk-interactions.html) |
| A new fleet stays unhealthy | Review build installation, launch configuration and process readiness before raising placement priority. Compare the new fleet with the approved build and retrieve the relevant provisioning evidence. | [Troubleshooting reference](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/fleets-creating-debug.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How Amazon GameLift increases operational flexibility](https://www.youtube.com/watch?v=O1A_IcKelGY) | AWS for Games | 2022-12 | Identify why a dedicated hosting service separates fleet operations and game development. Use the current fleet guide for supported hosting modes. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Deploying an Anywhere Fleet on Amazon GameLift (AWS for Games Tutorial Series)](https://www.youtube.com/watch?v=lzEnqemZV74) | AWS for Games | 2022-12 | Review the Anywhere registration and lifecycle demonstration. Compare process and host ownership with managed EC2 and containers. |
| [Amazon GameLift FlexMatch【AWS Black Belt】](https://www.youtube.com/watch?v=8sFv3nz3KsA) | Amazon Web Services Japan 公式 | 2023-07 | Review team rules, matchmaking requirements and wait trade-offs in this Japanese-language AWS Black Belt session. |
| [How To Make A Multiplayer Game With Unreal Engine and Amazon GameLift (Part 3 - Hosting Resources)](https://www.youtube.com/watch?v=_A4JiDY24gM) | Flopperam | 2020-04 | Trace build deployment and hosting resources in the independent Unreal example. Use current fleet and SDK guidance in place of prior setup steps. |
| [How To Make A Multiplayer Game With Unreal Engine and Amazon GameLift (Part 4 - FlexMatch)](https://www.youtube.com/watch?v=gbVohFwaeVU) | Flopperam | Unknown | Walk through FlexMatch integration in Unreal and trace the client and backend changes. This older independent tutorial uses prior engine and SDK interfaces. |
| [Amazon GameLift Servers를 이용한 개발 및 비용 최적화](https://www.youtube.com/watch?v=I38rMulVvAo) | Amazon Web Services Korea | 2026-01 | Study fleet cost and capacity trade-offs in this Korean-language session. Verify pricing, capacity and instance details in the current documentation. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2022: AWS On Air ft. Amazon GameLift Anywhere \| AWS Events](https://www.youtube.com/watch?v=tCum8vhJE5g) | AWS Events | 2023-01 | Use the Anywhere launch-era interview for hybrid hosting decisions and infrastructure ownership. Check current setup steps in the official guide. |
| [Odyssey Interactive Launches Debut Game with AWS and Unreal Engine](https://www.youtube.com/watch?v=z0zM_0HzTD0) | AWS for Games | 2023-09 | Observe how a studio prepared a multiplayer launch and identify its integration and operational decisions. |

For managed container deployments, use the current [managed container roadmap](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/gamelift-roadmap-containers.html). The videos cover SDK and fleet choices, matchmaking, capacity, cost and lead-up to launch.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation GameLift GameSessionQueue | Review Destinations, PriorityConfiguration, PlayerLatencyPolicies and TimeoutInSeconds as one rollout. Keep server build or container versions immutable and test that the backend follows the old and new placement result schemas during a rollout. | [CloudFormation GameLift GameSessionQueue](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-gamelift-gamesessionqueue.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform gamelift_game_session_queue](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/gamelift_game_session_queue) |
| AWS CLI and SDK | Inspect the request and response for `describe-game-session-queues`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-game-session-queues](https://docs.aws.amazon.com/cli/latest/reference/gamelift/describe-game-session-queues.html) · [Boto3 gamelift](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/gamelift.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. A+B uses east, C+D uses west after east fills, and E+F waits because west exceeds their ceiling. G and H remain unmatched. When one east slot returns, E+F uses it. | [CloudFormation GameLift GameSessionQueue](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-gamelift-gamesessionqueue.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Separation of host, player and operator permissions | Only the authorized backend should make service calls on behalf of players. Limit operations by role, use server-side session validation, and expose the expected game port with controlled transport and network configuration. Define who watches queue, fleet and client health, and which destination has spare capacity during a surge. [Separation of host, player and operator permissions](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/security.html) |

## Study plan

1. Watch [How Amazon GameLift increases operational flexibility](https://www.youtube.com/watch?v=O1A_IcKelGY). Read the hosting lifecycle and draw where client, backend, game process, match queue and player session meet.
2. Work through [Simulate matchmaking and regional fallback for a playtest](#simulate-matchmaking-and-regional-fallback-for-a-playtest). Run the script. Calculate the pair's average and per-player bound, then explain why C+D can use west while E+F waits.
3. Review the target-based scaling and queue monitoring references. Define the evidence that distinguishes a matchmaking backlog from an exhausted fleet or a failed client join.

Use the [related guide](amazon-gamelift-streams.md) to compare which capacity limit belongs to multiplayer hosting and which governs a streamed browser session.

## Start-here bookmarks

- [Developer Guide](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/gamelift-intro.html) for service scope and resource relationships.
- [Hosting models and deployment units](https://docs.aws.amazon.com/gameliftservers/latest/developerguide/fleets-intro.html) for decisions that affect initial deployment.
- [Simulate matchmaking and regional fallback for a playtest](#simulate-matchmaking-and-regional-fallback-for-a-playtest) for an offline validation using fictional inputs.
