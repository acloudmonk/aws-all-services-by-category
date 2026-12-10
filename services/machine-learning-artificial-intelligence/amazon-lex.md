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
| [Conversation state and response actions](https://docs.aws.amazon.com/lexv2/latest/dg/managing-conversations.html) | Trace a turn by session, intent state, dialog action and slot values. An elicitation should lead to another input turn. A completed fulfillment or fallback has its own user-visible message. |
| [Recognition confidence and fallback](https://docs.aws.amazon.com/lexv2/latest/dg/confidence-scores.html) | Use test utterances to compare intent confidence and wrong-intent selections. A recognition score helps route uncertain input. Validate the resolved slot and resource permission independently in the backend. |
| [Speech and streaming conversations](https://docs.aws.amazon.com/lexv2/latest/dg/start-stream-conversation.html) | Compare ordinary request-response with a streaming call for telephony or continuous audio. Test pauses, interruptions and spoken identifiers separately from typed utterances. |
| [Test Workbench and conversation logs](https://docs.aws.amazon.com/lexv2/latest/dg/test-workbench.html) | Build a test set with expected intent and slot values for representative turns. Review transcription and inference errors separately, and check how the bot version behaves before moving an alias. |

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

Use the following sequence to keep dialogue, authorization and the status lookup separate.

| Turn | Bot action | Backend evidence |
| --- | --- | --- |
| The user asks “Where is it?” | Elicit the order ID in the status intent. | Zero order reads. |
| The user responds “order-104.” | Normalize the ID, confirm its format and continue to fulfillment. | One authorized, read-only lookup returns the fictional `FULFILLED` status. |
| A second session asks for an order owned by someone else. | Use the same intent but take the authorization failure path. | Return a generic response. Keep the order status private. |
| The user asks to change an address. | Match the fallback path for this read-only bot. | Zero order reads or updates. |

Before promoting an alias, replay the phrases against the same bot locale and version. For voice, try an utterance that sounds like “order one oh four” and inspect whether the slot resolves correctly. If the status system times out, return a retry or handoff message and count it separately from an unrecognized utterance.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Bot recognizes a phrase but calls the wrong hook | Check the bot alias, active version, locale and the dialogue hook for the resolved intent. Compare the returned dialog action with the intended state. | [AWS guidance](https://docs.aws.amazon.com/lexv2/latest/dg/lambda.html) |
| Bot repeatedly asks for the order ID | Inspect the slot's raw value, resolved value and validation response. Check the session state and whether the dialog code hook returned the expected next action. | [AWS guidance](https://docs.aws.amazon.com/lexv2/latest/dg/managing-conversations.html) |
| Typed test passes and voice test fails | Compare the transcript, locale and speech settings before changing the intent. Capture the failing audio and expected slot value in a controlled test set. | [AWS guidance](https://docs.aws.amazon.com/lexv2/latest/dg/test-results-details-test-set.html) |
| Failure appears after an alias promotion | Compare both alias mappings and their Lambda configuration. Run the small regression test against the previous approved version before switching traffic back. | [AWS guidance](https://docs.aws.amazon.com/lexv2/latest/dg/versions-aliases.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Lex Hands-on Tutorial for Beginners \| Build Smart Chatbots with Amazon Lex](https://www.youtube.com/watch?v=6yOgjmlQOUU) | KnoDAX | 2025-04 | Follow the basic setup for intents and slots. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Associating a Lambda function to your Amazon Lex v2 bot \| Amazon Web Services](https://www.youtube.com/watch?v=57ZqpzHtQX4) | Amazon Web Services | 2023-11 | Locate the hook configuration for an alias and locale. |
| [Enabling dialog code hooks in Amazon Lex v2 \| Amazon Web Services](https://www.youtube.com/watch?v=xXwBu549G18) | Amazon Web Services | 2023-11 | Follow the dialog code hook as distinct from the fulfillment hook. |
| [Amazon Lex Test Workbench \| Amazon Web Services](https://www.youtube.com/watch?v=FNxm6wSD3i4) | Amazon Web Services | 2023-06 | Review expected and actual results in Test Workbench. |
| [AWS Lex Series (PART #5) \| Set Up Multiple Slots in a Lex Chatbot \| Step by Step Project Demo](https://www.youtube.com/watch?v=xhmc87tfIZA) | NextWork | 2025-05 | Follow slot setup for a multi-field conversation. |
| [Amazon Lex: Assisted NLU](https://www.youtube.com/watch?v=pqdWFHuwhJ0) | Amazon Connect Enablement | 2025-08 | Review assisted intent recognition and compare it with the bot's fallback decisions. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Lex Chatbot Tutorial - Introduction and Demo - with AWS Lambda \| Lex V2 Architecture Example](https://www.youtube.com/watch?v=Am0_8MKgft8) | Architecture Bytes - AI | 2022-12 | Follow a Lex V2 architecture example with Lambda fulfillment. |
| [Conversational Chatbot - Part II: Using Amazon Lex + Amazon Connect](https://www.youtube.com/watch?v=9g8MQKfE_XQ) | Saborni Bhattacharya | 2024-12 | Trace a voice chatbot from Lex into an Amazon Connect contact flow. Verify current integrations in the guides. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Version intents, locales, slot definitions and the bot alias mapping. Test utterance fixtures against the staged version before moving the production alias. | [CloudFormation Lex Bot](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lex-bot.html) |
| Configuration and change review | Include a test set for multi-turn slot capture, malformed and unauthorized IDs, and an unreachable fulfillment service. Give each deployment an alias and locale record. Approve the hook version and fallback behavior before switching a live alias. |  |
| Terraform AWS provider | Review bot locale and role separately from intent changes, aliases and acceptance tests. | [Terraform lexv2models_bot](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/lexv2models_bot) |
| AWS CLI and SDK | Compare bot status and versions with the session’s alias and locale. Isolate a fulfillment error from intent or slot resolution. | [CLI describe-bot](https://docs.aws.amazon.com/cli/latest/reference/lexv2-models/describe-bot.html) · [Boto3 lexv2-models](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/lexv2-models.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation Lex Bot](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lex-bot.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Keep authentication, status authorization and backend access separate. Minimize transcript fields and assign ownership for retention, fallback routing and rollback. [Lex security](https://docs.aws.amazon.com/lexv2/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Write two intent examples and specify the required slot and validation rule. |
| 2 | Work through the example | Trace the four example paths. Explain which requests call the backend and what the failure message should say. |
| 3 | Check operational evidence | Use an offline test matrix to separate intent, speech, and fulfillment errors. Document an alias rollback decision. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/lexv2/latest/dg/what-is.html) for service boundaries and terminology.
- [Intents, slots and fallback](https://docs.aws.amazon.com/lexv2/latest/dg/how-it-works.html) for the first design decision.
- [Fulfillment hooks](https://docs.aws.amazon.com/lexv2/latest/dg/lambda.html) for a workflow or operating concern to review next.
