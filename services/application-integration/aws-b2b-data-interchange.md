# AWS B2B Data Interchange

[Application Integration](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon EventBridge](amazon-eventbridge.md) · [AWS Step Functions](aws-step-functions.md)

AWS B2B Data Interchange transforms supported electronic data interchange (EDI) documents between X12 and formats used by applications. Design a trading-partner onboarding flow, validate document mappings, and separate EDI acknowledgements from business acceptance. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/b2b-data-interchange/) | Check supported use cases and the service scope. |
| [User Guide](https://docs.aws.amazon.com/b2bi/latest/userguide/) · [Official FAQ](https://aws.amazon.com/b2b-data-interchange/faqs/) | Read the core workflow and common configuration questions. |
| [Pricing](https://aws.amazon.com/b2b-data-interchange/pricing/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/b2bi-service.html) | Check billable usage dimensions and environment-specific limits. |
| [API reference](https://docs.aws.amazon.com/b2bi/latest/APIReference/Welcome.html) · [Getting-started reference](https://docs.aws.amazon.com/b2bi/latest/userguide/getting-started.html) | Review the resource model and workflow using the fictional scenario. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Profiles, partnerships and trading capabilities](https://docs.aws.amazon.com/b2bi/latest/userguide/b2bi-concepts.html) | The profile and partnership model the business and partner relationship. Trading capabilities associate the supported exchange direction and transformer with storage and operating settings. |
| [Inbound and outbound mapping](https://docs.aws.amazon.com/b2bi/latest/userguide/transform-inbound-variations.html) | Confirm transaction set, version, partner implementation guide and direction. Incoming X12 can be transformed to a structured format. For outbound communications, review the reverse mapping and supported exchange options. |
| [Acknowledgement and audit](https://docs.aws.amazon.com/b2bi/latest/userguide/edi-ack.html) | An EDI acknowledgement reports the supported interchange or functional validation outcome. Establish a separate business workflow that accepts or rejects an order after application validation. |

### Onboard a fictional wholesale partner

**Design exercise** using fictional inputs.

A fictional partner sends an X12 850 purchase order. The receiving application accepts structured order data after checking its schema, buyer agreement and quantity. The example uses no real partner IDs or purchase orders.

Review the partner's supported version, map the partner interchange and purchase-order reference, and limit the inbound S3 path to the expected contract. Keep a stable partner and document reference for application deduplication. Inspect acknowledgement requirements independently of downstream acceptance.

Shared mappings simplify onboarding. A partner-specific field may require a versioned variation and sample regression. Resubmissions need explicit duplicate and correction rules.

A valid sample document is transformed and can enter business review. An unsupported version or an invalid sensitive field is quarantined for review. Shipment requires separate business approval.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An incoming document fails to transform | Check transaction set, envelope and version, mapped fields, trading capability and the destination access policy. Compare a known-good synthetic document and reject fixture. | [AWS guidance](https://docs.aws.amazon.com/b2bi/latest/userguide/inbound-edi-tutorial.html) |
| Partner got an acknowledgement but no order appears | Check the transformation result and downstream application message and validation independently. Review whether a repeat partner document was correctly deduplicated or routed to review. | [AWS guidance](https://docs.aws.amazon.com/b2bi/latest/userguide/edi-ack.html) |

## Videos and training

Use public recordings as viewing material. Check the current AWS documentation for supported options and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS B2B Data Interchange Tech Talk \| Amazon Web Services](https://www.youtube.com/watch?v=Zo0Keev_oHA) | Amazon Web Services | 2023-12 | Tech talk on EDI transformation and trade-partner configuration. |
| [Transform and generate X12 EDI with AWS B2B Data Interchange generative AI \| Amazon Web Services](https://www.youtube.com/watch?v=KUhdqpXEvNg) | Amazon Web Services | 2025-03 | Map X12 and structured fields. Review any generated mapping against the partner specification. |
| [AWS re:Invent 2023 - AWS OnAir ft. AWS B2B Data Interchange: Accelerating EDI integrations](https://www.youtube.com/watch?v=31gh3KhUSDw) | AWS Events | 2024-01 | EDI exchange architecture and integration context from AWS On Air. |

Use generated mapping suggestions as draft material. Validate against the partner's specification and synthetic test documents before adopting a transformer.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review transformer direction, transaction set, version, mapping and status. Version synthetic samples and confirm the partnership and trading capability route to approved S3 prefixes. | [CloudFormation B2BI Transformer](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-b2bi-transformer.html) |
| AWS CLI and SDK | Inspect the request and response for `get-transformer`. Compare service state and identifiers with those expected in the worked example. | [CLI get-transformer](https://docs.aws.amazon.com/cli/latest/reference/b2bi/get-transformer.html) · [Boto3 b2bi](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/b2bi.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation B2BI Transformer](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-b2bi-transformer.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict partner-specific inputs and outputs and protect document retention and logs. Assign separate owners for transfer, mapping, acknowledgements and business review. [B2B Data Interchange security](https://docs.aws.amazon.com/b2bi/latest/userguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Map three fields from a fictional 850 to the internal purchase order contract. |
| 2 | Work through the example | Compare a structural reject, valid repeat, and business rejection. |
| 3 | Check operational evidence | Specify the evidence needed to approve changes to a trading capability or transformer. |

## Start-here bookmarks

- [User Guide](https://docs.aws.amazon.com/b2bi/latest/userguide/) for supported configurations.
- [Profiles, partnerships and trading capabilities](https://docs.aws.amazon.com/b2bi/latest/userguide/b2bi-concepts.html) before reviewing the worked design.
- [An incoming document fails to transform](https://docs.aws.amazon.com/b2bi/latest/userguide/inbound-edi-tutorial.html) for the sample diagnostic.
