# Amazon CodeCatalyst

[Developer Tools](README.md) · [AWS CodeCommit](aws-codecommit.md) · [AWS CodePipeline](aws-codepipeline.md)

Amazon CodeCatalyst provides a shared space for source code, development environments, and delivery workflows. Map an existing collaboration workspace to its source, build, and approval dependencies and plan a reversible transition. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/codecatalyst/latest/userguide/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://docs.aws.amazon.com/codecatalyst/latest/userguide/migration.html) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/codecatalyst/latest/APIReference/Welcome.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Spaces and projects](https://docs.aws.amazon.com/codecatalyst/latest/userguide/) | Review repository, environment and workflow ownership. An approved connection and role can be part of the delivery path. |
| [Existing-customer transition](https://docs.aws.amazon.com/codecatalyst/latest/userguide/migration.html) | Inventory repositories and workflows alongside manually managed approvals, secrets and connections. Verify current availability before planning a workspace. |

### Move an existing checkout project

**Design exercise** using fictional inputs.

A fictional team has one source repository, a build workflow and a production approval. It needs to recreate this workflow in a new Git and CI environment.

Mirror source history on paper, map the trigger and artifact contract, and rehearse the manual approval and rollback with test fixtures. Reconfigure secret access through the receiving system's approved identities.

A staged transition allows output comparison and costs extra short-term operations. A single cutover is faster and gives less time to find broken triggers.

The team can trace a sample commit to an approved digest in both designs and switch release ownership at an agreed checkpoint.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| New pipeline produces no candidate | Check source revision, trigger and connection identity, artifact paths and repository visibility. Check migrated permissions apart from build execution. | [Reference](https://docs.aws.amazon.com/codecatalyst/latest/userguide/migration.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon CodeCatalyst \| Amazon Web Services](https://www.youtube.com/watch?v=4_nQONMQ1ao) | Amazon Web Services | 2022-12 | Historical project and workspace model. |
| [From Zero to CodeCatalyst Hero - becoming an expert in less than 15 minutes #codecatalyst #code](https://www.youtube.com/watch?v=0RqD1q6sn6Y) | Build. Automate. Ship Smarter in the Cloud. | 2024-01 | Historical project workflow walkthrough. |
| [Building an Amazon CodeCatalyst CI/CD workflow for serverless ASP.NET Core \| Amazon Web Services](https://www.youtube.com/watch?v=inOWNrz8nkk) | Amazon Web Services | 2023-10 | Inspect a historical .NET build and delivery workflow before planning migration. |

These recordings document earlier onboarding and workflow screens. Use the official migration guidance for the existing-customer exercise.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Translate runtime, environment variables, reports and approvals into target automation. Preserve documented rollback and credential boundaries throughout. | [Migration guidance](https://docs.aws.amazon.com/codecatalyst/latest/userguide/migration.html) |
| AWS CLI and SDK | Inspect the request and response for `get-project`. Compare service state and identifiers with those expected in the worked example. | [CLI get-project](https://docs.aws.amazon.com/cli/latest/reference/codecatalyst/get-project.html) · [Boto3 codecatalyst](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/codecatalyst.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Migration guidance](https://docs.aws.amazon.com/codecatalyst/latest/userguide/migration.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign source, workflow and connection ownership and revoke obsolete access after the validated cutover. Use synthetic inputs for review. [CodeCatalyst documentation](https://docs.aws.amazon.com/codecatalyst/latest/userguide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Inventory a fictional workspace and its dependencies. |
| 2 | Work through the example | Map a trigger and approval to a target pipeline. |
| 3 | Check operational evidence | Write a cutover and rollback condition. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/codecatalyst/latest/userguide/) for supported features and workflows.
- [Spaces and projects](https://docs.aws.amazon.com/codecatalyst/latest/userguide/) before tracing the worked design.
- [New pipeline produces no candidate](https://docs.aws.amazon.com/codecatalyst/latest/userguide/migration.html) for the first diagnostic.
