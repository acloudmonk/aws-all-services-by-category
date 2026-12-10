# AWS Partner Central

[Partner Central](README.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [Amazon EventBridge](../application-integration/amazon-eventbridge.md) · [AWS Marketplace](../marketplace/aws-marketplace.md)

AWS Partner Central is the workspace for organizations in the AWS Partner Network (APN). Use it to manage partner participation and collaborate on sales opportunities. This guide traces registration or migration, opportunity review, and integration with a customer relationship management system (CRM). A Python simulation models safe retries and concurrent updates using fictional records.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Partner Central overview](https://aws.amazon.com/partners/partner-central/) · [Getting Started Guide](https://docs.aws.amazon.com/partner-central/latest/getting-started/what-is-partner-central.html) · [Registration guide](https://docs.aws.amazon.com/partner-central/latest/getting-started/registering.html) | Read the service model and prerequisites. |
| [Registration FAQ](https://docs.aws.amazon.com/partner-central/latest/getting-started/registration-faq.html) · [Migration FAQ](https://docs.aws.amazon.com/partner-central/latest/getting-started/migration-faq.html) · [CRM connector FAQ](https://docs.aws.amazon.com/partner-central/latest/crm/crm-connector-faq.html) | Review common use cases and operating constraints. |
| [Sales Guide](https://docs.aws.amazon.com/partner-central/latest/sales-guide/getting-started.html) · [Selling API reference](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_Operations_Partner_Central_Selling_API.html) · [Account API guide](https://docs.aws.amazon.com/partner-central/latest/developer-guide/using-the-account-api.html) · [Selling API CLI example](https://docs.aws.amazon.com/cli/latest/reference/partnercentral-selling/get-opportunity.html) | Review the supported operations and the permissions they require. |
| [Supported Regions](https://docs.aws.amazon.com/partner-central/latest/developer-guide/supported-regions.html) · [Selling API Regions](https://docs.aws.amazon.com/partner-central/latest/developer-guide/selling-regions.html) · [Selling API quotas](https://docs.aws.amazon.com/partner-central/latest/developer-guide/quotas.html) · [Account API quotas](https://docs.aws.amazon.com/partner-central/latest/developer-guide/account-quotas.html) | Confirm limits, endpoint scope and Regional availability. |
| [APN Services tier requirements and annual fees](https://aws.amazon.com/partners/services-tiers/) · [Partner program terms](https://aws.amazon.com/partners/terms-and-conditions/) · [Funding benefits and eligibility](https://aws.amazon.com/partners/funding/) | Distinguish program fees and benefits from the cost of operating a CRM connector or custom integration |

## Topic-wise references

### Partner setup, ownership and migration

- **Register the organization or migrate its existing record.** Identify an authorized alliance lead and the organization account before choosing a workflow. If the organization already has an APN account, use the documented migration process and confirm ownership and post-migration IAM roles. As of the review date, AWS says legacy accounts have limited access and gives January 31, 2027 as the deadline before permanent deactivation. [Registering](https://docs.aws.amazon.com/partner-central/latest/getting-started/registering.html) · [Migration guide](https://docs.aws.amazon.com/partner-central/latest/getting-started/migrating-to-partner-central.html) · [Migration FAQ](https://docs.aws.amazon.com/partner-central/latest/getting-started/migration-faq.html)
- **Map responsibilities.** The alliance lead owns partner program decisions. Sales staff manage opportunities, while an integration role handles only the records and API actions the workflow needs. Check that the selected account, identity and permissions match the task. [Partner Central access control](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html) · [Selling API access](https://docs.aws.amazon.com/partner-central/latest/developer-guide/access-control.html)
- **Understand the Marketplace handoff.** An APN Customer Engagements (ACE) opportunity describes co-selling work, ownership and progress. An AWS Marketplace offer specifies commercial terms, and an accepted agreement governs the purchase. An opportunity stage alone gives no evidence of contract acceptance. Check the intended account relationship before designing a workflow that uses both. [Partner Central account linking](https://docs.aws.amazon.com/partner-central/latest/getting-started/account-linking.html) · [Marketplace private offers](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-offers.html)

### Opportunity lifecycle and integration choices

- **Distinguish a lead, an opportunity and an invitation.** A lead represents prospective interest. An opportunity represents a specific customer project and its sales activity. When AWS shares an engagement invitation, review the invitation and its status as its own object before updating the local pipeline. Map opportunity ownership and record IDs separately from the outcome of an invitation. [Managing leads](https://docs.aws.amazon.com/partner-central/latest/sales-guide/managing-leads.html) · [CRM business flows](https://docs.aws.amazon.com/partner-central/latest/crm/crm-integration-business-flows.html) · [Selling API operations](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_Operations_Partner_Central_Selling_API.html)
- **Separate sales stage from review status.** A team can track the sales stage for a project while AWS separately reviews its submitted opportunity. If the console shows **Action required**, the opportunity owner should read the requested changes and supply the missing information. Preserve both states in CRM mappings so review feedback stays visible. [Creating an opportunity](https://docs.aws.amazon.com/partner-central/latest/sales-guide/creating-opportunity.html) · [Opportunity review process](https://docs.aws.amazon.com/partner-central/latest/sales-guide/opportunity-review-process.html)
- **Plan API identity and concurrency.** Persist the returned opportunity ID and current modification timestamp alongside the CRM record ID. Keep a stable `ClientToken` for retrying the same creation request. On a stale update, fetch the latest record, compare the intended fields and reconcile the conflict before issuing another update. [CreateOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_CreateOpportunity.html) · [UpdateOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_UpdateOpportunity.html) · [API best practices](https://docs.aws.amazon.com/partner-central/latest/developer-guide/best-practices.html)

| Approach | When it fits and what to verify |
| --- | --- |
| Console and documented bulk actions | Fits a small partner team with occasional updates or a planned batch of reviewed changes. Confirm required fields, audit ownership and the feedback path for individual failures. [Manage opportunities](https://docs.aws.amazon.com/partner-central/latest/sales-guide/opportunities.html) · [Bulk actions](https://docs.aws.amazon.com/partner-central/latest/sales-guide/bulk-actions.html) |
| AWS Partner CRM connector | Review this option if Salesforce is the working CRM. Check supported features, field mappings, permissions, connector version and notification setup. Assign an owner to monitor errors and handle review feedback. [Connector overview](https://docs.aws.amazon.com/partner-central/latest/crm/connector-overview.html) · [Connector features](https://docs.aws.amazon.com/partner-central/latest/crm/crm-connector-feature-list.html) |
| Custom Selling API integration | Fits a CRM or workflow with its own mapping, approval or audit requirements. Budget for pagination, rate limits, durable retry state, notifications and reconciliation when events are missed or repeated. [Working with opportunities](https://docs.aws.amazon.com/partner-central/latest/developer-guide/working-with-your-opportunities.html) · [Selling API notifications](https://docs.aws.amazon.com/partner-central/latest/developer-guide/selling-api-events.html) |

### Reconcile fictional CRM opportunity updates

**Verification** Simulated.

- **Requirements.** A fictional partner needs to apply reviewed CRM updates once, preserve newer partner-side edits, and route opportunities needing review back to an owner.
- **Design.** Track the expected revision on each update. Use a local ledger of request IDs to ignore identical replays and detect changes to a request's content. Check the latest revision before applying an edit.
- **Trade-off.** Sending stale updates to an owner protects newer edits but increases review work. The simulation uses local integer revisions, a simplified review gate and in-memory state. The Selling API uses the returned `LastModifiedDate` for opportunity updates.
- **Expected result.** Apply one update, ignore one replay, flag one conflict and hold one opportunity for review. The conflicting edit and the held update leave the local copies unchanged.

| Fictional opportunity | Expected revision | Current revision before sync | Outcome |
| --- | ---: | ---: | --- |
| `demo-north` | 7 | 7 | Move to Qualified at revision 8. An identical replay adds no change. |
| `demo-east` | 11 | 12 | Preserve Technical Validation at revision 12 and flag a conflict. |
| `demo-west` | 3 | 3 | Hold the update for review and preserve Prospect at revision 3. |

Save the script in a local file and run it with Python 3. It uses only fictional fixtures in memory and requires no credentials or network connection.

```python
opportunities = {
    "demo-north": (7, "Prospect", False),
    "demo-east": (12, "Technical Validation", False),
    "demo-west": (3, "Prospect", True),
}
requests = [
    ("req-01", "demo-north", 7, "Qualified"),
    ("req-01", "demo-north", 7, "Qualified"),
    ("req-02", "demo-east", 11, "Business Validation"),
    ("req-03", "demo-west", 3, "Qualified"),
]

ledger = {}
outcomes = []
for request_id, opportunity_id, expected_revision, next_stage in requests:
    payload = (opportunity_id, expected_revision, next_stage)
    if request_id in ledger:
        if ledger[request_id] != payload:
            raise ValueError(f"Request ID reused with a different payload: {request_id}")
        outcomes.append(f"{request_id}: replay ignored")
        continue

    current_revision, current_stage, review_required = opportunities[opportunity_id]
    ledger[request_id] = payload
    if current_revision != expected_revision:
        outcomes.append(
            f"{request_id}: {opportunity_id} conflict ({expected_revision} vs {current_revision})"
        )
    elif review_required:
        outcomes.append(f"{request_id}: {opportunity_id} held for review")
    else:
        new_revision = current_revision + 1
        opportunities[opportunity_id] = (new_revision, next_stage, review_required)
        outcomes.append(
            f"{request_id}: {opportunity_id} {current_stage} -> {next_stage} (rev {new_revision})"
        )

assert opportunities == {
    "demo-north": (8, "Qualified", False),
    "demo-east": (12, "Technical Validation", False),
    "demo-west": (3, "Prospect", True),
}
assert len(ledger) == 3 and len(outcomes) == 4
print("\n".join(outcomes))
```

```text
req-01: demo-north Prospect -> Qualified (rev 8)
req-01: replay ignored
req-02: demo-east conflict (11 vs 12)
req-03: demo-west held for review
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A team member cannot access an opportunity after migration | Verify migration and the account used to enter Partner Central. Compare their IAM permissions and job responsibility with the documented access model. | [Migration FAQ](https://docs.aws.amazon.com/partner-central/latest/getting-started/migration-faq.html) · [Controlling access](https://docs.aws.amazon.com/partner-central/latest/getting-started/controlling-access-in-aws-partner-central.html) |
| An opportunity appears in the CRM but requires action in Partner Central | Inspect the opportunity's review status and any request for additional information. Compare review fields before changing a sales-stage mapping. | [Opportunity review](https://docs.aws.amazon.com/partner-central/latest/sales-guide/opportunity-review-process.html) |
| An update fails after two systems edit the same opportunity | Retrieve the current opportunity, compare its modification timestamp and inspect the differing fields. Route ownership conflicts for review and retry only a reconciled update. | [GetOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_GetOpportunity.html) · [UpdateOpportunity](https://docs.aws.amazon.com/partner-central/latest/APIReference/API_UpdateOpportunity.html) |
| Event-driven sync misses changes or hits throttling | Compare documented event types, EventBridge delivery and worker logs with current records from the API. Check regional operation quotas and use bounded retries and a periodic reconciliation pass. | [Selling events](https://docs.aws.amazon.com/eventbridge/latest/ref/events-ref-partnercentral-selling.html) · [Selling API quotas](https://docs.aws.amazon.com/partner-central/latest/developer-guide/quotas.html) |

## Videos and training

### Partner Network and opportunity fundamentals

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon Web Services Partner Network](https://www.youtube.com/watch?v=TqbpT9DHBfQ) | Amazon Web Services | 2015-04 | Use this overview to distinguish APN participation from operating cloud workloads. Read current program requirements alongside it. |
| [Accelerate the AWS Partner journey with self-guided experience](https://www.youtube.com/watch?v=W7_J_WrpByA) | AWS Events | 2023-12 | Follow the progression from onboarding to partner activities. Portal navigation in this recording is historical. |
| [Grow Your Business with the AWS Customer Engagement Program (ACE)](https://www.youtube.com/watch?v=IztX-XKVCC4) | AWS Partner Network | 2023-07 | Identify where co-selling starts and what information AWS and the partner exchange. |

### Co-selling workflows and CRM projects

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Launch and progress your AWS offering: 5 tips from APN Sales](https://www.youtube.com/watch?v=jtqBwepLwCY) | AWS Events | 2023-12 | Listen for how the partner prepares its offering and works with a sales team. Consult the current Sales Guide for workflow labels. |
| [AI-powered co-sell: Unlock partner success with AWS Partner Central](https://www.youtube.com/watch?v=Vj29vehr6wc) | AWS Events | 2025-12 | Compare the co-selling workflow and recommended next actions shown in the session with the current Sales Guide. |
| [Automating sales cycles](https://www.youtube.com/watch?v=92g5w2a2C60) | AWS Events | 2024-12 | Follow the automated CRM workflow and identify where a retry or review decision belongs. |
| [How Vectra scaled AWS co-sell with Clazar ACE and Salesforce integration ft. Eric Renner](https://www.youtube.com/watch?v=zaN_lTHt1cA) | Clazar | 2025-11 | Use this third-party case study to compare Salesforce workflow and handoff decisions with the AWS connector guide. |

Use the [current migration guide](https://docs.aws.amazon.com/partner-central/latest/getting-started/migrating-to-partner-central.html) for console migration and the [opportunity update guide](https://docs.aws.amazon.com/partner-central/latest/developer-guide/working-with-opportunity-updates.html) for request-level concurrency details. The public videos focus on workflow and architecture.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Version the integration contract | Keep field mappings, review-state rules, normalized synthetic fixtures and schema assumptions in source control. Record the CRM ID, Partner Central ID, creation token and observed modification timestamp in durable state. Use an outbox or equivalent state tracking so workers can retry safely and recover after partial failures. | [API best practices](https://docs.aws.amazon.com/partner-central/latest/developer-guide/best-practices.html) · [AWS CRM integration samples](https://github.com/aws-samples/partner-crm-integration-samples) |
| Define the worker and observability in infrastructure as code | Version its event rules, IAM role, diagnostics and failure routing. The Selling API notification guide specifies the default event bus in `us-east-1`. Treat event notifications as prompts to read the latest state. Review retries, quotas and notification permissions, and separate test configuration from production. AWS also documents a Selling API sandbox that requires AWS access for actual calls. This repository's exercise uses a local simulation. | [Selling API notifications](https://docs.aws.amazon.com/partner-central/latest/developer-guide/selling-api-events.html) · [AWS Selling API sandbox](https://docs.aws.amazon.com/partner-central/latest/developer-guide/testing.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Apply one update, ignore one replay, flag one conflict and hold one opportunity for review. The conflicting edit and the held update leave the local copies unchanged. | [API best practices](https://docs.aws.amazon.com/partner-central/latest/developer-guide/best-practices.html) |

## Security and enterprise architecture

- Scope automation permissions to required actions and supported resource boundaries. Review separate permissions for account administration and opportunity operations. Keep production CRM identities, credentials and customer records out of shared fixtures and logs. [Account API access](https://docs.aws.amazon.com/partner-central/latest/developer-guide/account-access-control.html) · [Selling API access](https://docs.aws.amazon.com/partner-central/latest/developer-guide/access-control.html)
- Assign ownership for customer-data approval, review escalations and conflict resolution. Capture sanitized correlation IDs, integration outcomes and queue age. Use CloudTrail for supported service actions and the CRM audit trail for the application side of a change. [CloudTrail logging](https://docs.aws.amazon.com/partner-central/latest/getting-started/aws-cloudtrail-logging.html) · [Opportunity review](https://docs.aws.amazon.com/partner-central/latest/sales-guide/opportunity-review-process.html)
- Before a CRM cutover or console migration, inventory owners, role mappings, open opportunities and integrations. Protect the identifiers that connect the systems, define expected reconciliation counts and audit exceptions before declaring the cutover complete. [Migration guide](https://docs.aws.amazon.com/partner-central/latest/getting-started/migrating-to-partner-central.html) · [Connector business flows](https://docs.aws.amazon.com/partner-central/latest/crm/crm-integration-business-flows.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read the [Partner Central overview](https://aws.amazon.com/partners/partner-central/) and [registration and migration guidance](https://docs.aws.amazon.com/partner-central/latest/getting-started/registering.html). Explain who owns onboarding and how that decision differs for an existing APN organization. |
| 2 | Watch the [ACE overview](https://www.youtube.com/watch?v=IztX-XKVCC4) and read the [opportunity review process](https://docs.aws.amazon.com/partner-central/latest/sales-guide/opportunity-review-process.html). Draft a fictional opportunity with an owner, a sales stage and a separate review state. |
| 3 | Run the [local opportunity reconciliation](#reconcile-fictional-crm-opportunity-updates). Explain why the newer edit survives and what should happen if a request ID is reused with different content. |
| 4 | Compare the [CRM connector](https://docs.aws.amazon.com/partner-central/latest/crm/connector-overview.html) with the [Selling API guide](https://docs.aws.amazon.com/partner-central/latest/developer-guide/aws-partner-central-api-reference-guide.html). Propose which fields each system owns and how you would recover from a missed notification. |

## Start-here bookmarks

- [Getting Started Guide](https://docs.aws.amazon.com/partner-central/latest/getting-started/what-is-partner-central.html) for current workspace terminology and onboarding.
- [Managing opportunities](https://docs.aws.amazon.com/partner-central/latest/sales-guide/opportunities.html) for stages and the day-to-day workflow.
- [Working with opportunities in the API](https://docs.aws.amazon.com/partner-central/latest/developer-guide/working-with-your-opportunities.html) for automation and reconciliation.
- [Reconcile fictional CRM opportunity updates](#reconcile-fictional-crm-opportunity-updates) for a locally reproducible example.
