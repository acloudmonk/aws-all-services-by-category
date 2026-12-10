# AWS Transform

[Migration & Transfer](README.md) · [AWS Transform MGN (formerly AWS Application Migration Service)](aws-transform-mgn.md) · [AWS Mainframe Modernization](aws-mainframe-modernization.md) · [AWS Application Discovery Service](aws-application-discovery-service.md) · [AWS CodePipeline](../developer-tools/aws-codepipeline.md)

AWS Transform supports assisted discovery, migration, and modernization workflows. Set a target and an evidence contract so reviewers can evaluate generated plans and code changes. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/transform/latest/userguide/) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/transform/faq/) | Check common questions, scope and availability. |
| [Pricing](https://aws.amazon.com/transform/pricing/) | Review billable usage and costs of related services. |
| [AWS Transform custom tooling](https://docs.aws.amazon.com/transform/latest/userguide/custom-get-started.html) | Review the official custom workflow and its supported interfaces. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/aws-transform.html) | Check regional endpoints and applicable limits. |
| [Getting started](https://docs.aws.amazon.com/transform/latest/userguide/getting-started.html) | Walk through the prerequisites and initial workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Migration discovery and planning](https://docs.aws.amazon.com/transform/latest/userguide/transform-migrations-discover-assess-plan.html) | Document inventories, dependencies, candidate waves, and acceptance criteria. Confirm current region and migration workflow support before committing to an implementation plan. |
| [.NET modernization](https://docs.aws.amazon.com/transform/latest/userguide/dotnet.html) | Review dependencies, runtime targets, database assumptions, and areas that require manual work. Compare generated changes with an approved baseline and regression tests. |
| [Mainframe modernization](https://docs.aws.amazon.com/transform/latest/userguide/transform-app-mainframe.html) | Review source intake, application understanding, target code, and sequencing at the program and job level. Preserve old outputs as evidence for parity reviews. |
| [Custom transformation](https://docs.aws.amazon.com/transform/latest/userguide/custom.html) | State the target transformation and scope using versioned input and approved test data. Reuse verified rules and require a human review for generated changes before release. |
| [Plan review and delivery handoff](https://docs.aws.amazon.com/transform/latest/launchguide/aws-transform.html) | Keep discovery, plan acceptance, source-code ownership and launch evidence traceable. Check prerequisites and a rollout method before moving from a recommendation to execution. |

### Review a fictional checkout application modernization

**Design exercise** using fictional inputs.

A legacy order status application has a dependency scanner result and a candidate runtime update. Its local fixture defines the API fields, known edge cases and a simple release rollback.

Use inventory to identify dependencies and scope a proposed transformation. Ask reviewers to compare changes to the runtime, configuration and API behavior with the approved plan and tests. Accept each change set independently.

Assistance can reduce mechanical changes and needs oversight where compatibility or design intent is ambiguous. A constrained pilot gives clearer evidence and can reveal undocumented dependencies before a wider rollout.

| Proposed change | Review evidence | Decision |
| --- | --- | --- |
| Replace a deprecated runtime dependency. | The locked dependency changes and the API regression suite passes. | Accept the pilot change. |
| Modify the storage destination in generated configuration. | The ticket approves runtime changes only. | Hold for owner review. |
| Move the worker before its nightly dependency is mapped. | The schedule and downstream dependency evidence are unresolved. | Keep the worker in its current wave pending assessment. |

The team accepts a routine compatibility change with passing tests, holds an unreviewed configuration change, and keeps an unresolved dependency assigned to an owner.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Generated changes compile but behavior differs | Run the baseline regression fixture. Compare inputs, outputs and environment assumptions with the approved scope before applying broad edits. | [AWS guidance](https://docs.aws.amazon.com/transform/latest/userguide/dotnet.html) |
| Wave suggestion misses a dependency | Compare source inventory, coverage period and manually reviewed dependency edges. Record uncertainty and assign it before accepting the plan. | [AWS guidance](https://docs.aws.amazon.com/transform/latest/userguide/transform-migrations-discover-assess-plan.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

Review current software versions, Regions, and workflow eligibility. The AWS Transform and Transform MGN guides cover their own tooling and control points.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Demolish Technical Debt with AWS Transform](https://www.youtube.com/watch?v=lmZ2NQWUNsA) | AWS Events | 2025-12 | Connect the modernizing workflow with application ownership and expected outcomes. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Transform for .NET (Demo) \| Amazon Web Services](https://www.youtube.com/watch?v=kLHwD0Bt1q0) | Amazon Web Services | 2025-05 | Trace assessment and modernization steps for a .NET application. |
| [AWS Transform for Mainframe \| Amazon Web Services](https://www.youtube.com/watch?v=eAKjiI9UdEg) | Amazon Web Services | 2025-05 | Study the mainframe workflow and the role of application understanding. |
| [Automate Lambda runtime upgrades at scale with AWS Transform custom \| Amazon Web Services](https://www.youtube.com/watch?v=gv5Gd4FI6PU) | Amazon Web Services | 2026-03 | Follow a custom transformation for a fleet of runtimes and compare it with the release-review gates. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - Agentic AI for VMware migrations with AWS Transform for VMware (MAM202)](https://www.youtube.com/watch?v=BHO_45PxguI) | AWS Events | 2025-12 | Review VMware discovery, assessment, and wave-planning decisions. |
| [AWS re:Invent 2025 - Breaking 25 years of tech debt using AWS Transform for .NET (MAM410)](https://www.youtube.com/watch?v=JF1KJkSpFeM) | AWS Events | 2025-12 | Study a .NET modernization example with existing dependencies and review evidence. |
| [AWS Transform AI Agents That Modernize Your Legacy Apps Live Demo](https://www.youtube.com/watch?v=xqvaVtbkQxs) | All in All | 2026-09 | Use an independent live demo to identify proposed changes that still need a human review. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review transformation inputs, generated diffs, tests, and acceptance as versioned artifacts. Keep changes isolated until application owners approve them. | [Custom transformation guide](https://docs.aws.amazon.com/transform/latest/userguide/custom.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Custom transformation guide](https://docs.aws.amazon.com/transform/latest/userguide/custom.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Scope repository and environment access and review what source materials the workspace may access. Use approved synthetic data for review and assign a human owner to release approval and rollback. [AWS Transform security](https://docs.aws.amazon.com/transform/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Compare supported discovery, rehost, and modernization paths. |
| 2 | Work through the example | Review three fictional proposed changes against their acceptance criteria. |
| 3 | Check operational evidence | Prepare a pilot release and a rollback decision with named owners. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/transform/latest/userguide/) for the service boundary.
- [Migration discovery and planning](https://docs.aws.amazon.com/transform/latest/userguide/transform-migrations-discover-assess-plan.html) for the first design decision.
- [Plan review and delivery handoff](https://docs.aws.amazon.com/transform/latest/launchguide/aws-transform.html) for the related operational or lifecycle decision.
