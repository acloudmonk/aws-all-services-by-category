# Amazon PartyRock

[Machine Learning & Artificial Intelligence](README.md) · [Amazon Bedrock](amazon-bedrock.md) · [Amazon Nova](amazon-nova.md) · [AWS App Studio](../developer-tools/aws-app-studio.md)

PartyRock is a no-code playground powered by Amazon Bedrock. Use it to reason about prompt inputs, widget dependencies, and output evaluation. Prototype a no-code prompt workflow and review its behavior on a small synthetic input set. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS launch and application walkthrough](https://aws.amazon.com/blogs/aws/build-ai-apps-with-partyrock-and-amazon-bedrock/) | Review the service model and a first no-code app. |
| [PartyRock playground](https://partyrock.aws/) | Review the entry point and current access conditions. |
| [Official PartyRock workshop](https://catalog.workshops.aws/building-gen-ai-apps/en-US/partyrock) | Use the public instructions to sketch a workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Inputs, widgets and generated output](https://aws.amazon.com/blogs/aws/build-ai-apps-with-partyrock-and-amazon-bedrock/) | Identify the user input, prompt instructions and any dependency between widgets. Define what an acceptable output looks like before comparing prompt changes. |
| [Sharing a prototype](https://aws.amazon.com/blogs/publicsector/build-your-first-ai-assistant-with-partyrock/) | Review which inputs and outputs are visible and who can access the prototype. Use fictional examples for learning and review public sharing deliberately. |

### Sketch a fictional support reply assistant

**Design exercise** using fictional inputs.

A product team wants a simple no-code app for drafting an acknowledgment of a mock damaged-item ticket. The app receives a short fictional description and a selected tone.

Plan an input widget, one text output, and a conditional instruction for empty input. Ask for a short acknowledgment that avoids inventing a refund or delivery promise.

A low-code prototype is quick to change and depends on prompt behavior. Capture failed examples and pass criteria before moving the use case into a managed application.

A complete sample yields a neutral acknowledgment. The empty sample asks for the missing description. A request for an unapproved refund promise stays unconfirmed.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Output changes when changing another widget | Review references between widgets and run the two smallest test inputs. Compare old and new prompt text and confirm which widget supplied each input. | [AWS guidance](https://catalog.workshops.aws/building-gen-ai-apps/en-US/partyrock) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [PartyRock, an Amazon Bedrock Playground \| Everyone can build AI apps](https://www.youtube.com/watch?v=UQq1N1YaS9M) | Amazon Web Services | 2024-02 | Orient yourself to the no-code playground and its widget model. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Create AI Apps with PartyRock](https://aws.amazon.com/video/watch/85eae61bcb7/) | Amazon Web Services | 2024-11 | Review one AWS example of wiring prompt inputs to generated output. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Part7 Build your own Gen AI app in minutes \| No Code \| AWS PartyRock App Demo](https://www.youtube.com/watch?v=l4qoF3umrAM) | Neeraj Garg | 2024-03 | Follow an independent step-by-step no-code app demo. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Record widget relationships, prompt versions and acceptance cases in shared design notes. A production version can evaluate a managed Bedrock workflow separately. | [PartyRock workshop](https://catalog.workshops.aws/building-gen-ai-apps/en-US/partyrock) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [PartyRock workshop](https://catalog.workshops.aws/building-gen-ai-apps/en-US/partyrock) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Treat shared demos as public-facing artifacts. Keep credentials, private data, and proprietary prompts out of them and assign an owner to review what is shared. [PartyRock launch guide](https://aws.amazon.com/about-aws/whats-new/2023/11/partyrock-amazon-bedrock-playground/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the widget dependency graph on paper. |
| 2 | Work through the example | Write a complete and empty example input. |
| 3 | Check operational evidence | Evaluate the draft output against wording and factual criteria. |

## Start-here bookmarks

- [Overview](https://aws.amazon.com/blogs/aws/build-ai-apps-with-partyrock-and-amazon-bedrock/) for service boundaries and terminology.
- [Inputs, widgets and generated output](https://aws.amazon.com/blogs/aws/build-ai-apps-with-partyrock-and-amazon-bedrock/) for the first design decision.
- [Sharing a prototype](https://aws.amazon.com/blogs/publicsector/build-your-first-ai-assistant-with-partyrock/) for a workflow or operating concern to review next.
