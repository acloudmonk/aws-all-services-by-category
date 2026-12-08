# AWS Microservice Extractor for .NET

[Developer Tools](README.md) · [Porting Assistant for .NET](porting-assistant-for-dotnet.md) · [Toolkit for .NET Refactoring](toolkit-for-dotnet-refactoring.md)

AWS Microservice Extractor for .NET analyzes .NET applications to help identify and extract components for modernization. Use an extracted dependency graph to identify a candidate .NET service boundary and design parity checks. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/microservice-extractor-get-started.html) | Check scope, prerequisites, and supported scenarios. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Dependency map](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/microservice-extractor-get-started.html) | Review which code and relationships the tool can discover and note dependencies that appear only at runtime. |
| [Boundary selection](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/) | Group related responsibilities and identify interfaces, data ownership and state that must be shared or migrated deliberately. |

### Extract a fictional report formatter

**Design exercise** using fictional inputs.

A .NET monolith has a formatter, authentication handler, database layer, and reporting scheduler. Reporting wants its own release schedule.

Start with the formatter and an explicit input contract. Trace auth, persistence and scheduler calls, then require a result comparison for representative reports.

A small boundary reduces cross-service data coupling. Additional hops need versioned interfaces and failure handling.

The paper extraction keeps report formatting independent while preserving the scheduler and data owner and their expected output.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Dependency graph misses a database call | Check runtime dependency injection, reflection and generated code against a known fixture path. Review the candidate boundary before treating the graph as complete. [Reference](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/microservice-extractor-get-started.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Microservice Extractor for .NET \| Amazon Web Services](https://www.youtube.com/watch?v=JAx8kRk6bjg) | Amazon Web Services | Tool overview and dependency discovery. |
| [AWS Microservice Extractor for .NET: Demo \| Amazon Web Services](https://www.youtube.com/watch?v=p7PHUKPYiPc) | Amazon Web Services | Demonstration of the assessment and extraction workflow. |
| [.NET Application Modernization on AWS \| AWS Events](https://www.youtube.com/watch?v=GBQqUdCR9Nw) | AWS Events | Related modernization steps and architecture boundaries. |

## DevOps and infrastructure as code

Review generated code, interfaces and test artifacts separately. Use an explicit rollback across old and new code paths. [Extractor workflow](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/microservice-extractor-get-started.html)

## Security and enterprise architecture

Scope access to source and any diagnostic data. Keep service ownership, network reachability, identity and data retention clear after extraction. [Extractor guide](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Mark one candidate service boundary. |
| 2 | Identify a runtime-only dependency. |
| 3 | Write a parity check for the old and new result. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/) for supported features and workflows.
- [Dependency map](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/microservice-extractor-get-started.html) before tracing the worked design.
- [Dependency graph misses a database call](https://docs.aws.amazon.com/microservice-extractor/latest/userguide/microservice-extractor-get-started.html) for the first diagnostic.
