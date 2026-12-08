# Amazon Lex

[Machine Learning & Artificial Intelligence](README.md) · [AWS Lambda](../compute/aws-lambda.md) · [Amazon Polly](amazon-polly.md) · [Amazon Transcribe](amazon-transcribe.md)

Lex V2 recognizes an intent from input and gathers fields needed to complete it. An application owns validation and fulfillment. Check the [V1 migration guide](https://docs.aws.amazon.com/lexv2/latest/dg/migration.html) for older assets. Design a Lex V2 dialogue with typed slots, deliberate fallback, and pinned runtime aliases. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/lexv2/latest/dg/what-is.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/lex/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/lex/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/lexv2/latest/APIReference/Welcome.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/lex.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/lexv2/latest/dg/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Intents, slots and fallback](https://docs.aws.amazon.com/lexv2/latest/dg/how-it-works.html) | Use example utterances to predict intent and prompt for required slots. Keep distinct paths for missing data, fallback, and confirmed fulfillment. |
| [Versions and aliases](https://docs.aws.amazon.com/lexv2/latest/dg/versions-aliases.html) | Pin a release alias to a reviewed version and check locale and hook configuration. Retain an approved previous version for rollback. |
| [Fulfillment hooks](https://docs.aws.amazon.com/lexv2/latest/dg/lambda.html) | Separate dialogue state from a backend action. Give the backend its own validation and authorization and design for retries. |

### Model a read-only shipping-status bot

**Design exercise** using fictional inputs.

A fictional customer wants the status of order-104. The bot asks for a missing order ID or escalates ambiguous input. Use a mock status provider.

Define one status intent, a required order ID slot, validation, and a fallback path. Keep fulfillment read-only and return a generic result when access cannot be confirmed.

Permissive slot matching makes typing easier and creates more ambiguous inputs. Constrain and validate the order format while allowing a user to correct misrecognition.

| Synthetic input | Expected bot behavior |
| --- | --- |
| Where is order-104? | Resolve the status intent, validate the slot and invoke the mock read. |
| Where is it? | Ask the user for an order ID. |
| Can you change my delivery address? | Use fallback and do not invoke the status backend. |

“Where is order-104?” reaches the mocked status path. “Where is it?” elicits the order ID. An unrelated query never calls the status provider.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Bot recognizes a phrase but calls the wrong hook | Check the bot alias, active version, locale and the dialogue hook for the resolved intent. Compare the returned dialog action with the intended state. [AWS guidance](https://docs.aws.amazon.com/lexv2/latest/dg/lambda.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Lex Hands-on Tutorial for Beginners \| Build Smart Chatbots with Amazon Lex](https://www.youtube.com/watch?v=6yOgjmlQOUU) | KnoDAX | Follow the basic setup for intents and slots. |

### Topic deep dives

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Associating a Lambda function to your Amazon Lex v2 bot \| Amazon Web Services](https://www.youtube.com/watch?v=57ZqpzHtQX4) | Amazon Web Services | Locate the hook configuration for an alias and locale. |

### Architecture and project walkthroughs

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Amazon Lex Chatbot Tutorial - Introduction and Demo - with AWS Lambda \| Lex V2 Architecture Example](https://www.youtube.com/watch?v=Am0_8MKgft8) | Architecture Bytes - AI | Follow a Lex V2 architecture example with Lambda fulfillment. |

## DevOps and infrastructure as code

Version intents, locales, slot definitions and the bot alias mapping. Test utterance fixtures against the staged version before moving the production alias. [CloudFormation Lex Bot](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lex-bot.html)

## Security and enterprise architecture

Keep authentication, status authorization and backend access separate. Minimize transcript fields and assign ownership for retention, fallback routing and rollback. [Lex security](https://docs.aws.amazon.com/lexv2/latest/dg/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Draw the intent-to-slot conversation. |
| 2 | Trace the three synthetic utterances. |
| 3 | Review how to roll back alias or hook configuration. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/lexv2/latest/dg/what-is.html) for service boundaries and terminology.
- [Intents, slots and fallback](https://docs.aws.amazon.com/lexv2/latest/dg/how-it-works.html) for the first design decision.
- [Fulfillment hooks](https://docs.aws.amazon.com/lexv2/latest/dg/lambda.html) for a workflow or operating concern to review next.
