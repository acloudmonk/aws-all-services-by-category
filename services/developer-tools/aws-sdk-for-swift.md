# SDK for Swift

[Developer Tools](README.md) · [AWS AppSync](../serverless/aws-appsync.md) · [AWS SDK for Kotlin](aws-sdk-for-kotlin.md)

SDK for Swift provides Swift clients for using AWS APIs in supported Swift environments. Choose a Swift client or backend boundary and test async request cancellation and error mapping. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/sdk-for-swift/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/getting-started.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Packages and async clients](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/getting-started.html) | Use the selected service package and supported Swift platform. Review async APIs, configuration and client lifetime. |
| [Client authorization](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/) | Decide whether the service adapter belongs on a trusted server or in a client with appropriate scoped access. Keep long-lived secrets out of app bundles. |

### Refresh a fictional order status

**Design exercise** using fictional inputs.

A Swift view starts a status read and the user navigates away while it is pending.

Use a cancellable adapter returning typed status and errors. Replace it with a fake in local tests and check that late results do not update an inactive view.

Task cancellation helps UI responsiveness and requires independent server-side request and identity handling.

The fixture applies a timely result to the active request and discards a stale response after leaving the view.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| App fails during package resolution or request initialization | Check platform and package version, local configuration and where the adapter obtains service identity. [Reference](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/getting-started.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS re:Invent 2021 - Building with the new AWS SDKs for Rust, Kotlin, and Swift](https://www.youtube.com/watch?v=Nhk1K1AjYvg) | AWS Events | Historical Swift SDK introduction alongside other language SDKs, with current written material for async client details. |

The recording illustrates the early SDK design.

Public video coverage for this workflow is limited. Use the [Swift SDK developer guide](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/) for current client behavior and setup.

## DevOps and infrastructure as code

Lock compatible package versions and test an approved async boundary with controlled inputs, deadlines and cancellation. [Swift SDK setup](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/getting-started.html)

## Security and enterprise architecture

Give backend and client separate permissions and review data retained by the app. Use synthetic identity and responses in tests. [Swift SDK documentation](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Compare app and backend scopes. |
| 2 | Replay an out-of-order response. |
| 3 | Specify an adapter lifetime and cancellation fixture. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/) for supported features and workflows.
- [Packages and async clients](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/getting-started.html) before tracing the worked design.
- [App fails during package resolution or request initialization](https://docs.aws.amazon.com/sdk-for-swift/latest/developer-guide/getting-started.html) for the first diagnostic.
