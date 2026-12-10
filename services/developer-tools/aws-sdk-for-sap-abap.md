# SDK for SAP ABAP

[Developer Tools](README.md) · [AWS Coding Plugin for SAP ABAP](aws-coding-plugin-for-sap-abap.md) · [AWS B2B Data Interchange](../application-integration/aws-b2b-data-interchange.md)

SDK for SAP ABAP lets ABAP programs call supported AWS service APIs from SAP environments. Map an ABAP business operation to a supported AWS SDK call and handle retries without duplicating business state. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) | Review the current feature and setup model. |
| [Official product or workflow reference](https://aws.amazon.com/sdk-for-sap-abap/) | Check scope, prerequisites, and supported scenarios. |
| [Implementation reference](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) | Review supported operations, command options, and properties. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Environment and SDK support](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) | Check SAP environment and SDK prerequisites, selected service module, and authentication and network ownership. |
| [Exceptions and transaction boundary](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) | An AWS operation can be independent of the SAP business transaction. Define what success and retry mean at both boundaries. |

### Publish a fictional purchase order record

**Design exercise** using fictional inputs.

An ABAP workflow records a synthetic purchase order and raises a delivery request to a storage adapter. A response can be lost after delivery.

Use a stable order reference and a reviewed reconciliation policy before sending a retry. Check the supported SDK shape and model outcome handling with a fake ABAP adapter.

A distinct delivery step preserves the local transaction boundary and needs a process for delayed or duplicate outcomes.

The fixture maps both an accepted response and a lost response to a single logical delivery record.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A document retries after an apparent success | Check exception mapping, persistence and stable reference, and verify which system owns the current delivery status. | [Reference](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Accelerate business process innovation with the AWS SDK for SAP ABAP](https://www.youtube.com/watch?v=CHilVmOw81M) | ABAPConf | 2024-01 | SDK and SAP business process integration. |
| [Build Document Management solutions for SAP with AWS SDK for SAP ABAP and CxLink Documents](https://www.youtube.com/watch?v=6xEbdsVJLVM) | Amazon Web Services | 2023-06 | Document workflow and SDK integration example. |
| [🟢 Revolutionize SAP BTP Extensions with AWS SDK for ABAP to implement a Clean Core Strategy](https://www.youtube.com/watch?v=SNgrpU1Srf8) | SAP Developers | 2024-10 | SAP extension architecture and clean-core strategy. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep the adapter in a reviewed transport, map client settings separately and use synthetic request fixtures for retry and failure. | [SAP ABAP SDK guide](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [SAP ABAP SDK guide](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit the SDK runtime identity and protect SAP business data from logs and examples. Confirm support responsibilities and connection ownership. [SAP ABAP SDK documentation](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Trace a lost-response case. |
| 2 | Work through the example | Identify the SAP and AWS ownership boundary. |
| 3 | Check operational evidence | Choose the synthetic exception to drive reconciliation. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) for supported features and workflows.
- [Environment and SDK support](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) before tracing the worked design.
- [A document retries after an apparent success](https://docs.aws.amazon.com/sdk-for-sapabap/latest/developer-guide/) for the first diagnostic.
