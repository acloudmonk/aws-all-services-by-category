# End User Computing

[All categories](../../README.md#categories) · [Learning roadmap](../../ROADMAP.md)

## Services

The guides cover desktop, application, browser and endpoint choices. Follow the official notices for deployment restrictions and migration timelines.

| S. No. | Service name | Description |
| ---: | --- | --- |
| 1 | [Amazon DCV](amazon-dcv.md) | Streams remote desktops and graphical applications with a remote display protocol. |
| 2 | [Amazon WorkSpaces](amazon-workspaces.md) | Delivers managed virtual desktops. [WorkSpaces Pools end-of-support notice](https://docs.aws.amazon.com/workspaces/latest/adminguide/wsp-pools-end-of-support.html). |
| 3 | [Amazon WorkSpaces Applications](amazon-workspaces-applications.md) | Streams managed desktop applications to users through supported clients or browsers. |
| 4 | [Amazon WorkSpaces Core](amazon-workspaces-core.md) | Provides managed virtual desktop infrastructure for use with third-party desktop management solutions. |
| 5 | [Amazon WorkSpaces Secure Browser](amazon-workspaces-secure-browser.md) | Provides managed browser sessions for accessing private sites and applications. **Availability** [existing customers only](https://docs.aws.amazon.com/workspaces-web/latest/adminguide/workspaces-secure-browser-maintenance-mode.html). |
| 6 | [Amazon WorkSpaces Thin Client](amazon-workspaces-thin-client.md) | Provides a managed endpoint device that connects users to cloud desktops and applications. **Availability** [support ends March 31, 2027](https://docs.aws.amazon.com/workspaces-thin-client/latest/ug/workspacesthinclient-end-of-support.html). |

## Suggested learning order

1. Start with [WorkSpaces](amazon-workspaces.md) for the analysts' assigned persistent desktops. Then study [WorkSpaces Applications](amazon-workspaces-applications.md) for the order desk's streamed apps and run the [local capacity and launch exercise](amazon-workspaces-applications.md#simulate-shift-start-capacity-and-session-failures).
2. Use [Amazon DCV](amazon-dcv.md) for the CAD workstation and [WorkSpaces Core](amazon-workspaces-core.md) when a supported partner platform manages the desktops. Compare where each design runs applications and who owns session placement.
3. Study [Secure Browser](amazon-workspaces-secure-browser.md) and [Thin Client](amazon-workspaces-thin-client.md) through their existing deployment and migration cases. Check application permissions, browser controls, endpoint support and network reachability as separate acceptance criteria.
