# AWS SDK for Kotlin

[Developer Tools](README.md) · [AWS AppSync](../serverless/aws-appsync.md) · [AWS SDK for Java](aws-sdk-for-java.md)

AWS SDK for Kotlin provides Kotlin clients for invoking AWS services from Kotlin applications. Design a coroutine-aware AWS adapter and handle cancellation and client ownership for a Kotlin workload. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/sdk-for-kotlin/latest/developer-guide/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/sdk-for-kotlin/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/sdk-for-kotlin/api/latest/) | Review supported operations, command options, and properties. |
| [Getting-started walkthrough](https://docs.aws.amazon.com/sdk-for-kotlin/latest/developer-guide/get-started.html) | Read the setup or operation sequence using the fictional inputs. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Suspend calls and lifetime](https://docs.aws.amazon.com/sdk-for-kotlin/latest/developer-guide/get-started.html) | Keep service requests within the caller's coroutine lifetime. Close clients and any streaming resources with clear ownership. |
| [Typed request and response models](https://docs.aws.amazon.com/sdk-for-kotlin/api/latest/) | Review request builders, nullable response fields, and error handling for the chosen service. Keep the SDK adapter independent of UI data. |

### Cancel a fictional order-status refresh

**Design exercise** using fictional inputs.

The user returns to another view before a simulated status read completes. The adapter must avoid updating the closed view.

Use a coroutine-scoped adapter and a fake delayed response. Propagate cancellation and record terminal state through the view model.

Structured concurrency makes ownership visible. A shared client still requires a well-defined host lifetime and cleanup.

The quick fixture updates status. The cancelled fixture leaves the view state unchanged and records its outcome locally.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Requests keep running after a view is disposed | Check coroutine scope, exception flow and client lifetime. Compare fake and configured client cancellation behavior. | [Reference](https://docs.aws.amazon.com/sdk-for-kotlin/latest/developer-guide/get-started.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS SDK for Kotlin](https://www.youtube.com/watch?v=1o1G3QIkipI) | Kotlin by JetBrains | 2022-02 | Kotlin SDK orientation. |
| [AWS SDK for Kotlin overview by Ian Botsford](https://www.youtube.com/watch?v=S2uToSRi4s4) | Kotlin by JetBrains | 2023-05 | SDK overview and language-specific choices. |
| [AWS re:Invent 2021 - Building with the new AWS SDKs for Rust, Kotlin, and Swift](https://www.youtube.com/watch?v=Nhk1K1AjYvg) | AWS Events | 2021-12 | Historical Kotlin SDK design context, with current runtime docs for examples. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Pin versions, keep service calls behind a tested interface, and review dispatcher, timeout and cleanup choices with the host. | [Kotlin SDK API reference](https://docs.aws.amazon.com/sdk-for-kotlin/api/latest/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Kotlin SDK API reference](https://docs.aws.amazon.com/sdk-for-kotlin/api/latest/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Keep app clients free of embedded credentials and verify authorized access to order data separately from coroutine behavior. [Kotlin SDK developer guide](https://docs.aws.amazon.com/sdk-for-kotlin/latest/developer-guide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Model a successful and cancelled event. |
| 2 | Work through the example | Explain resource ownership for a shared client. |
| 3 | Check operational evidence | Choose a fake error response to review. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/sdk-for-kotlin/latest/developer-guide/) for supported features and workflows.
- [Suspend calls and lifetime](https://docs.aws.amazon.com/sdk-for-kotlin/latest/developer-guide/get-started.html) before tracing the worked design.
- [Requests keep running after a view is disposed](https://docs.aws.amazon.com/sdk-for-kotlin/latest/developer-guide/get-started.html) for the first diagnostic.
