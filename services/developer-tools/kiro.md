# Kiro

[Developer Tools](README.md) · [Amazon Q Developer](amazon-q-developer.md) · [Amazon SQS](../application-integration/amazon-sqs.md)

Kiro provides an AI development environment for turning specifications into implementation plans and code. Turn a reviewed design change into scoped requirements and tasks, then validate it with repository-local tests. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://kiro.dev/docs/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://kiro.dev/docs/specs/) | Check scope, prerequisites, and supported scenarios. |
| [Pricing](https://kiro.dev/pricing/) | Check billable use for the intended configuration. |
| [Implementation reference](https://kiro.dev/docs/steering/) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Specs and implementation tasks](https://kiro.dev/docs/specs/) | Write a testable requirement and review the design and task boundaries before generating changes. |
| [Project steering](https://kiro.dev/docs/steering/) | Use reviewed project instructions for coding conventions and validation. Limit tool permissions and examine any generated assumptions. |

### Specify duplicate checkout behavior

**Design exercise** using fictional inputs.

A fictional checkout worker must preserve an order after a lost acknowledgement and avoid repeated fulfillment effects.

Describe expected behavior for success, retries and different bodies. Ask for bounded tests, review the proposed scope, and verify changes against the synthetic event contract.

A written specification improves review and can still encode bad assumptions if edge cases are missed. Keep the review tied to independent evidence.

The spec gives one observable test for each requested behavior and separates deployment from local validation.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A generated implementation ignores a safety requirement | Compare design, tasks, steering and tests with the original behavior contract. Add a failing fixture and narrow the implementation scope. | [Reference](https://kiro.dev/docs/specs/) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Spec driven development with Kiro \| How to Build with AWS](https://www.youtube.com/watch?v=YRbFUi7l3MA) | AWS Events | 2026-03 | Write and review a specification. |
| [AWS re:Invent 2025 - Spec-driven development with Kiro  (DEV314)](https://www.youtube.com/watch?v=4qcWgPb-8Fk) | AWS Events | 2025-12 | Spec-driven development workflow and implementation tasks. |
| [AWS Tech Tales \| Catching Up with Kiro](https://www.youtube.com/watch?v=w-fn-vELIEs) | AWS Events | 2026-05 | Recent Kiro tool and workflow changes to confirm in the current docs. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep specifications and reviewable rules alongside the work where appropriate. Run repository checks independently of agent suggestions and inspect generated config. | [Kiro project steering](https://kiro.dev/docs/steering/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Kiro project steering](https://kiro.dev/docs/steering/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Protect proprietary and credential material, approve connected actions separately, and assign a reviewer for generated changes. [Kiro documentation](https://kiro.dev/docs/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Write acceptance criteria for a duplicate event. |
| 2 | Work through the example | Identify a test that fails if the event is acknowledged early. |
| 3 | Check operational evidence | Review a proposed task list for excess scope. |

## Start-here bookmarks

- [Official guide](https://kiro.dev/docs/) for supported features and workflows.
- [Specs and implementation tasks](https://kiro.dev/docs/specs/) before tracing the worked design.
- [A generated implementation ignores a safety requirement](https://kiro.dev/docs/specs/) for the first diagnostic.
