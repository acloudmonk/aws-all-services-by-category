# AWS Professional Services

[Customer Enablement Services](README.md) · [AWS Managed Services](aws-managed-services.md) · [AWS Training and Certification](aws-training-and-certification.md) · [AWS Transform](../migration-transfer/aws-transform.md) · [AWS KMS](../cryptography-pki/aws-kms.md)

AWS Professional Services helps organizations deliver cloud initiatives through scoped consulting engagements. Define outcomes, acceptance evidence and ownership so the project can hand over to the operating team. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS Professional Services overview](https://aws.amazon.com/professional-services/) | Compare AWS consulting capabilities and engagement outcomes. |
| [Official business readiness guidance](https://aws.amazon.com/migration-and-modernization/business-readiness/) | Review preparation, roles, and operational handoff. |
| [Marketplace purchasing guidance](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-proserv-products.html) | If the engagement is transacted through AWS Marketplace, review private offer terms and billing. Confirm the engagement's agreed scope and rates separately. |
| [Migration readiness assessment guide](https://docs.aws.amazon.com/prescriptive-guidance/latest/evaluating-migration-readiness/introduction.html) | Review how to identify capability gaps and mobilize a team. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Scope, outcomes and engagement governance](https://aws.amazon.com/professional-services/) | Define the business result, scope and constraints, who decides, and which team accepts each deliverable. Use a signed scope and change control for any actual engagement. |
| [Readiness assessment](https://docs.aws.amazon.com/prescriptive-guidance/latest/evaluating-migration-readiness/introduction.html) | Evaluate organizational, platform and operational gaps against the proposed workload. Translate each material gap into an owner, dependency, and measurable action. |
| [Execution and delivery checkpoints](https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-migration/mobilize-phase.html) | Use a pilot to validate approach and team responsibilities before scaling a migration. Agree how to handle scope drift, approval delays and changes to planned cutover criteria. |
| [Handoff and organizational change](https://aws.amazon.com/migration-and-modernization/business-readiness/) | Plan operating ownership, rehearsal, training and follow-up from the start. A deliverable needs an accepting team able to use and support it after the engagement. |
| [Cloud Adoption Framework perspectives](https://aws.amazon.com/cloud-adoption-framework/) | Use business, people, governance, platform, security, and operations as review perspectives. Keep business outcomes and operational ownership visible alongside the technical design. |

### Scope a fictional checkout migration engagement

**Design exercise** using fictional inputs.

A retailer plans to move a checkout workload. The application team can test business behavior, while the platform team owns networking and the cutover bridge. An external team would help assess and rehearse a pilot.

Set a pilot deliverable with measurable acceptance for dependencies, data reconciliation and a rollback rehearsal. Record which knowledge artifacts transfer to internal owners. Agree how a newly discovered application changes cost and approval.

A narrow pilot makes acceptance and handoff verifiable. Scaling commits resources and can reveal additional legacy dependencies. Make the scope and dependencies explicit in the engagement agreement and review.

| Deliverable | Acceptance evidence | Owner |
| --- | --- | --- |
| Checkout dependency assessment | Every pilot dependency has an owner, test and recovery decision. | Platform lead with application owner review. |
| Migration pilot | Reviewed cutover rehearsal, validated data, and a defined rollback boundary. | Project lead and business owner. |
| Operations handoff | Internal responders can run the documented incident and recovery exercise. | Operations lead. |

Use the [DMS reconciliation example](../migration-transfer/aws-database-migration-service.md#decide-whether-to-cut-over-a-fictional-checkout-database) as the fictional data-evidence item and agree separately how the team proves operability. Keep a written change record if the assessment adds a second workload.

The pilot is accepted when the operating team can independently explain cutover evidence and rehearse rollback. An unplanned workload is recorded for change review and stays outside the pilot's approved work.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A milestone is marked complete without an evidence owner | Compare the acceptance checklist and deliverables with the working agreement. Ask who accepts the evidence, where it lives, and which operational gap must be resolved. | [AWS guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-program-implementation/) |
| The pilot works during the engagement but the operating team cannot repeat it | Have the accepting team rehearse from the supplied runbook using its own approved roles. Compare missing access, source artifacts, and decision authority against the handoff checklist. | [AWS guidance](https://aws.amazon.com/migration-and-modernization/business-readiness/) |

## Videos and training

Use public recordings as viewing material. Consult the AWS sources for current policy, availability, and configuration.

Use the customer and architecture examples to identify outcome, scope, and handoff decisions. A current engagement's responsibilities are defined by its agreed terms.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Achieving Business Results with AWS Professional Services](https://www.youtube.com/watch?v=spHw2tGEbaU) | Amazon Web Services | 2018-03 | Identify the expected business outcomes and the customer's role in an engagement. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Professional Services: How Do I Start My Cloud Migration?](https://www.youtube.com/watch?v=eNzRagLYK2I) | Amazon Web Services | 2018-10 | Review how a cloud migration initiative begins and which project questions require a clear owner. |
| [The AWS Playbook for Cloud Readiness & Large Scale Migrations](https://www.youtube.com/watch?v=Xf0KANz8CKc) | Amazon Web Services | 2019-06 | Compare a cloud readiness assessment with the scope and approvals needed before a migration wave. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Professional Services helps accelerate value to market \| Amazon Web Services](https://www.youtube.com/watch?v=4AlSnBcImzo) | Amazon Web Services | 2024-02 | Look for the business objective and evidence used to demonstrate value. |
| [Establishing Modernization Cloud Center of Excellence](https://aws.amazon.com/video/watch/56de96b85bb/) | Amazon Web Services | 2024-11 | Review a related operating-model example for the internal team's modernization ownership after a handoff. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Keep handoff artifacts, account-free test plans, and versioned migration decisions in approved tooling. Require the operating team to review acceptance and change evidence. | [Program delivery guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-program-implementation/) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Program delivery guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-program-implementation/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Limit temporary project access, review data handling and IP or ownership terms, and agree when access ends. Leave internal owners responsible for production changes and ongoing support. [AWS security foundations](https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture/foundations.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Write one measurable engagement outcome and pilot boundary. |
| 2 | Work through the example | Assign evidence and approval owners to each milestone. |
| 3 | Check operational evidence | Rehearse how the operating team accepts the runbook and who approves scope changes. |

## Start-here bookmarks

- [Overview](https://aws.amazon.com/professional-services/) for scope and supported workflows.
- [Scope, outcomes and engagement governance](https://aws.amazon.com/professional-services/) to prepare the first scenario decision.
- [Cloud Adoption Framework perspectives](https://aws.amazon.com/cloud-adoption-framework/) for an operational decision to review next.
