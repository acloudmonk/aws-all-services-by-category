# Game Development

[All categories](../../README.md#categories) · [Learning roadmap](../../ROADMAP.md)

## Services

Use a fictional co-op playtest to study multiplayer hosting and interactive game streaming. Verify supported hosting and streaming locations before designing a rollout.

| S. No. | Service name | Description |
| ---: | --- | --- |
| 1 | [Amazon GameLift Servers](amazon-gamelift-servers.md) | Runs and scales dedicated servers for multiplayer game sessions. |
| 2 | [Amazon GameLift Streams](amazon-gamelift-streams.md) | Streams playable games from cloud infrastructure to supported devices. |

## Suggested learning order

1. Start with [GameLift Servers](amazon-gamelift-servers.md). Follow a request from matchmaking to an available dedicated game process, then run the [regional placement simulation](amazon-gamelift-servers.md#simulate-matchmaking-and-regional-fallback-for-a-playtest).
2. Continue with [GameLift Streams](amazon-gamelift-streams.md). Trace a browser test session from an application build and configured stream group, then run the [capacity and retry simulation](amazon-gamelift-streams.md#simulate-browser-playtest-capacity-and-retry).
3. Compare the two capacity units. A hosted multiplayer game session can have several players. A stream session delivers one user's interactive view and input path. Test multiplayer placement and stream startup as independent constraints when a project uses both services.
