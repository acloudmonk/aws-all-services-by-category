# AWS re:Post Private

[Customer Enablement Services](README.md) · [AWS Support](aws-support.md) · [AWS Managed Services](aws-managed-services.md) · [AWS Identity and Access Management](../security-identity-compliance/aws-iam.md)

AWS re:Post Private provides an organization-specific knowledge and collaboration space. Review publishing, identity and support-case sharing, then plan how existing teams preserve approved knowledge as the service approaches end of support. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/repostprivate/latest/userguide/) | Review core capabilities and applicable workflows. |
| [Official FAQ](https://aws.amazon.com/repost-private/faqs/) | Check common questions, scope, and eligibility. |
| [Pricing](https://aws.amazon.com/repost-private/pricing/) | Review billing scope and cost assumptions. |
| [API reference](https://docs.aws.amazon.com/repostprivate/latest/APIReference/) | Review operations and supported configurations. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/repostprivate.html) | Check regional endpoints and service limits. |
| [Getting started](https://docs.aws.amazon.com/repostprivate/latest/adminguide/configure-repost.html) | Review prerequisites and the first workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Private space and identity](https://docs.aws.amazon.com/repostprivate/latest/caguide/onboard-iam-identity-center.html) | Check eligible identities and allowed groups. Distinguish administration, publication and consumption privileges. Review whether the intended access boundary survives any transition. |
| [Organization and publishing](https://docs.aws.amazon.com/repostprivate/latest/adminguide/add-custom-tags.html) | Use reviewed tags, topics and article ownership to help readers find reliable material. Track the date when an answer or runbook was last checked and who can retire it. |
| [Support-case collaboration](https://docs.aws.amazon.com/repostprivate/latest/userguide/convert-question-support-case.html) | Review which information can be shared and which cases need restricted handling. Keep the durable runbook and the raw customer-specific case material under different review rules. |
| [End of support and content transition](https://docs.aws.amazon.com/repostprivate/latest/userguide/repost-private-end-of-support.html) | AWS lists June 30, 2027 as end of support and says to arrange export before that date through the Technical Account Manager. Inventory approved content and validate the delivered copies, audience and destination before decommissioning. |
| [Export verification and destination](https://docs.aws.amazon.com/repostprivate/latest/userguide/repost-private-end-of-support.html) | Prepare a designated S3 location and validate the delivered export against an inventory. Separate receiving, content review, and final publication. Check record counts, metadata, access and links before replacing the old reference. |

### Plan a transition for a fictional support knowledge base

**Design exercise** using fictional inputs.

The team has a public-source troubleshooting checklist shared internally, a current restricted checkout runbook, and a raw incident export with sensitive identifiers. It needs an approved destination for useful knowledge.

Assign a steward and intended audience to each item. Move a reviewed copy of approved guidance to a controlled knowledge store, test access and links, and process sensitive incident evidence according to retention and access policy.

Copying every item saves triage time and can carry over stale or sensitive material. Selective review takes longer and gives readers a more reliable and appropriate collection.

| Inventory item | Review result | Acceptance check |
| --- | --- | --- |
| Troubleshooting checklist derived from public material | Retain after editorial review. | Readers open the replacement article and its official links. |
| Current checkout runbook | Keep in a restricted collection. | Approved responders can read it and unrelated users cannot. |
| Raw case export | Assign to the incident evidence owner for retention review. | Document who can read the raw file and whether the general collection can link to a sanitized summary. |

AWS directs existing teams to arrange a data export through their Technical Account Manager to a designated S3 bucket before June 30, 2027. In the example, simulate a delivery manifest with topic, article, timestamp, owner, and expected audience. Reconcile counts and attachments, test access to selected articles, and preserve the source-to-destination link map.

The team approves sanitized guidance and a restricted runbook copy, verifies the destination access, and assigns the raw case export to the incident evidence owner.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A migrated runbook opens for the wrong group | Compare destination membership and inherited access, then test with representative reader and administrator identities. Validate access before retiring the original reference. | [AWS guidance](https://docs.aws.amazon.com/repostprivate/latest/adminguide/user-roles.html) |
| Export arrives and the inventory does not reconcile | Compare the delivered metadata, record counts, and sample items against the approved inventory. Record gaps and coordinate with the Technical Account Manager before the service deadline. | [AWS guidance](https://docs.aws.amazon.com/repostprivate/latest/userguide/repost-private-end-of-support.html) |

## Videos and training

Use public recordings as viewing material. Consult the AWS sources for current policy, availability, and configuration.

Two dedicated recordings cover the historical product and setup. For content preservation, role mapping and offboarding, use the official [export plan](https://docs.aws.amazon.com/repostprivate/latest/userguide/repost-private-end-of-support.html) and [role guide](https://docs.aws.amazon.com/repostprivate/latest/adminguide/user-roles.html).

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Post Private \| Amazon Web Services](https://www.youtube.com/watch?v=7iZBU1PfTgs) | Amazon Web Services | 2023-12 | Learn the historical private knowledge-space model and intended users. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How do I create a new private re:Post in AWS re:Post Private?](https://www.youtube.com/watch?v=Ty33HCIorSA) | Amazon Web Services | 2024-11 | Review the legacy setup and administration process. Use the lifecycle notice for current availability and export instructions. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Version the inventory and destination mappings. Keep acceptance checks for owner, approved view, canonical link, and retention. Confirm any transfer mechanism against the official lifecycle notice. | [re:Post Private Administration Guide](https://docs.aws.amazon.com/repostprivate/latest/adminguide/manage-repost.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [re:Post Private Administration Guide](https://docs.aws.amazon.com/repostprivate/latest/adminguide/manage-repost.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate knowledge publication and case access. Review audience and confidentiality before sharing attachments, copied case summaries or internal evidence. Assign an owner to archive or remove content after transition. [User roles in re:Post Private](https://docs.aws.amazon.com/repostprivate/latest/adminguide/user-roles.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Inventory the three fictional knowledge items and their intended audience. |
| 2 | Work through the example | Decide what can be retained and who approves each copy. |
| 3 | Check operational evidence | Verify destination access, ownership and replacement links before the transition. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/repostprivate/latest/userguide/) for scope and supported workflows.
- [Private space and identity](https://docs.aws.amazon.com/repostprivate/latest/caguide/onboard-iam-identity-center.html) to prepare the first scenario decision.
- [Export verification and destination](https://docs.aws.amazon.com/repostprivate/latest/userguide/repost-private-end-of-support.html) for an operational decision to review next.
