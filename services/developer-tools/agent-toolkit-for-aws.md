# Agent Toolkit for AWS

[Developer Tools](README.md) · [AWS MCP Server](aws-mcp-server.md) · [Amazon SQS](../application-integration/amazon-sqs.md)

Agent Toolkit for AWS gives coding agents AWS documentation, reusable skills, and tools for AWS development tasks. Choose the documentation, reusable guidance, and tool permissions an agent needs for a bounded AWS design review. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/quick-start.html) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/mcp-server.html) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Documentation and skills](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/) | Use official service references as evidence and inspect what a reusable skill instructs an agent to do. |
| [Tool capability](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html) | Choose capabilities for the task and review the identity and approval boundaries before any AWS-connected work. |

### Review a queue design from a repository

**Design exercise** using fictional inputs.

A fictional agent is asked to explain which failure reaches an existing queue's DLQ. The repo contains design notes and synthetic events.

Limit the workflow to documentation and repository fixtures. Ask for direct verification of the retry rule and a paper failure trace. Protect the workspace from credentials and environment-specific values.

More tools can improve context and create more approval and access decisions. Public documentation is sufficient to resolve the intended design comparison.

The result explains the two failure paths with an official source and an identifiable assumption to review.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An agent cites an irrelevant parameter | Check the service version, resource type, evidence URL and configured tool scope. Compare the claim with the official parameter reference. | [Reference](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/quick-start.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing Agent Toolkit for AWS](https://www.youtube.com/watch?v=d1GHVtEFy2A) | AWS Developers | 2026-05 | Official toolkit introduction and capability boundaries. |
| [Agent Toolkit for AWS Explained in 2 Minutes](https://www.youtube.com/watch?v=PGrmbZ1TDmA) | AWS Developers | 2026-06 | Independent overview of the toolkit and its role. |
| [AWS MCP server \| Serverless Office Hours](https://www.youtube.com/watch?v=foYaB6_hd8w) | AWS Events | 2026-03 | Related walkthrough of the AWS MCP Server component. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Review which local instructions and tools a project makes available. Keep instructions versioned and validate the expected output against a synthetic case. | [Toolkit configuration](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/quick-start.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Toolkit configuration](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/quick-start.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit access to the information and tools needed for the task. Give high-impact changes a named reviewer and keep credentials out of prompts and outputs. [AWS MCP Server reference](https://docs.aws.amazon.com/aws-mcp/latest/userguide/understanding-mcp-server-tools.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | List evidence needed for the DLQ review. |
| 2 | Work through the example | Compare a reusable skill and an API tool by their permissions. |
| 3 | Check operational evidence | Validate one proposed action against the approved task scope. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/) for supported features and workflows.
- [Documentation and skills](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/) before tracing the worked design.
- [An agent cites an irrelevant parameter](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/quick-start.html) for the first diagnostic.
