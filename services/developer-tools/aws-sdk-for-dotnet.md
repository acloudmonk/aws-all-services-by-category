# AWS SDK for .NET

[Developer Tools](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Toolkit for Visual Studio](toolkit-for-visual-studio.md)

AWS SDK for .NET provides .NET clients for calling AWS services from C# and other .NET languages. Choose a supported SDK version, wire a reusable service client into .NET, and validate disposal and retry behavior with a fake. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/welcome.html) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/sdk-for-net/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/sdkfornet/v4/apidocs/) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Dependency injection](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-config-netcore.html) | Register AWS options and a service client at the appropriate lifetime. Keep the consuming service testable through its own narrow adapter. |
| [Version and result contracts](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-v4.html) | Review migration and nullability changes before upgrading. Model empty or absent collection fields explicitly. |

### Wire an ASP.NET worker health view

**Design exercise** using fictional inputs.

A fictional web app displays one generated report. The component should reuse service client configuration and distinguish a missing object from access failure.

Inject a narrow report store interface. Supply a fake with two success and failure shapes and keep SDK exception mapping at the adapter boundary.

Wrapping a small surface creates a focused unit test. The production adapter still requires correct role, timeout and supported SDK behavior.

The application returns the expected status when the fake reports an absent object and surfaces a reviewed error for denied access.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A migrated response causes a null reference | Compare the SDK version and documented collection defaults. Check whether the fake preserved a missing property separately from an empty collection. | [Reference](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-v4.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS SDK for .NET V4.0: Migrating from v3 and Breaking Changes Explained \| .NET on AWS](https://www.youtube.com/watch?v=9o_t6S_K9NE) | Rahul Nath | 2025-10 | SDK v4 migration and breaking changes. |
| [Dependency Injection in AWS SDK \| .NET ON AWS](https://www.youtube.com/watch?v=0EI1B3xApwE) | Rahul Nath | 2025-08 | Dependency injection and service client configuration. |
| [Introduction to Developing on .NET with AWS](https://www.youtube.com/watch?v=_ZgMwPKNSH0) | Amazon Web Services | 2019-01 | Application development on .NET and AWS service adapters. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Pin the SDK dependency and review client lifetime, cancellation and application role outside business logic. Test response mapping with fake results. | [.NET configuration](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-config-netcore.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [.NET configuration](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-config-netcore.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Keep the deployment role external to the app and redact request details in logs. Review secret loading and retries under the host configuration. [.NET credential configuration](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/creds-assign.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map a dependency injection lifetime to the scenario. |
| 2 | Work through the example | Compare a null and empty fake result. |
| 3 | Check operational evidence | Explain the adapter's error and cancellation behavior. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/welcome.html) for supported features and workflows.
- [Dependency injection](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-config-netcore.html) before tracing the worked design.
- [A migrated response causes a null reference](https://docs.aws.amazon.com/sdk-for-net/v4/developer-guide/net-dg-v4.html) for the first diagnostic.
