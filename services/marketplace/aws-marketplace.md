# AWS Marketplace

[Marketplace](README.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [AWS Organizations](../management-governance/aws-organizations.md) · [AWS Budgets](../cloud-financial-management/aws-budgets.md)

AWS Marketplace is a catalog for procuring software, data and professional services. Learn to choose an offer, trace its agreement through access and billing, and design a seller integration that assigns usage to the correct agreement. The worked example uses fictional usage records and local Python.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource |
| --- |
| [AWS Marketplace overview](https://aws.amazon.com/marketplace/) · [FAQ](https://aws.amazon.com/marketplace/resources/faqs) · [Buyer Guide](https://docs.aws.amazon.com/marketplace/latest/buyerguide/) · [Seller Guide](https://docs.aws.amazon.com/marketplace/latest/userguide/) |
| [Buyer getting started](https://aws.amazon.com/marketplace/getting-started) · [Seller listing overview](https://docs.aws.amazon.com/marketplace/latest/userguide/saas-create-product.html) |
| [Product pricing models](https://docs.aws.amazon.com/marketplace/latest/userguide/pricing-overview.html) · [Seller listing fees](https://docs.aws.amazon.com/marketplace/latest/userguide/listing-fees.html) · [Refunds and cancellations](https://docs.aws.amazon.com/marketplace/latest/userguide/refunds.html) |
| [API reference](https://docs.aws.amazon.com/marketplace/latest/APIReference/Welcome.html) · [Developer Guide](https://docs.aws.amazon.com/marketplace/latest/developerguide/) · [Agreement CLI reference](https://docs.aws.amazon.com/cli/latest/reference/marketplace-agreement/search-agreements.html) · [Regional endpoints and quotas by Marketplace API](https://docs.aws.amazon.com/general/latest/gr/aws-marketplace.html) |

## Topic-wise references

### From a listing to a purchase

- **Product, offer and agreement.** A product listing describes what the seller provides. An offer specifies pricing and terms, and an agreement records the accepted terms. Before acceptance, compare the intended subscribing account, seller, product, prices, offer expiration, service start date and renewal terms. Then record the agreement and the people who own it. [Marketplace overview](https://docs.aws.amazon.com/marketplace/latest/buyerguide/what-is-marketplace.html) · [Buyer private offers](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-offers.html) · [Subscription management](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-managing-subscriptions.html)
- **Public and private offers.** A public offer exposes standard terms through the listing. A private offer has buyer-specific terms, so the procurement team needs to verify that it is reviewing the offer in the intended account. A Channel Partner Private Offer adds a reseller. Confirm who supplies and resells the software and who owns support and renewal under the offer. [Buyer private offers](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-offers.html) · [Channel partner private offers](https://docs.aws.amazon.com/marketplace/latest/userguide/channel-partner-offers.html)
- **Private Marketplace approval.** Private Marketplace applies procurement governance through curated product catalogs called experiences. Check which experience applies to the account or organizational unit, whether it allows the product, and whether the purchaser has IAM permission to subscribe. Buying through a private offer and allowing a product through Private Marketplace are separate decisions. [Private Marketplace concepts](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace-concepts.html) · [Configuring Private Marketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/configure-private-marketplace.html) · [AWS Organizations integration](https://docs.aws.amazon.com/organizations/latest/userguide/services-that-can-integrate-private-marketplace.html)

### Product and pricing decisions

| Product or model | Buyer and operator questions |
| --- | --- |
| SaaS subscription | Which dimensions and units are metered, and what causes spend to grow? Compare the Marketplace price with the buyer's forecast. The vendor hosts the application. [SaaS subscription integration](https://docs.aws.amazon.com/marketplace/latest/userguide/saas-integrate-subscription.html) |
| SaaS contract or contract with consumption | Which units, capacities and dates are included? A contract with consumption can add metered usage under its terms. Compare committed cost, expected overage and renewal exposure. [SaaS contract pricing](https://docs.aws.amazon.com/marketplace/latest/userguide/saas-contracts.html) · [Contract with consumption](https://docs.aws.amazon.com/marketplace/latest/userguide/saas-integrate-contract-with-pay.html) |
| AMI or container product | Identify where workloads run, the applicable software pricing model, who maintains the workload and what infrastructure you pay for. In an AMI example, account for related EC2 and EBS costs in addition to applicable software charges. [Software and services in AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-software-and-services.html) · [AMI pricing](https://docs.aws.amazon.com/marketplace/latest/userguide/pricing-ami-products.html) |
| Data or professional services | For data, check licensing, updates and delivery method. For professional services, review deliverables, support boundaries and payment terms. [Software and services in AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-software-and-services.html) |

For example, a fictional SaaS listing offers $3 per use or a $250 monthly commitment that includes 100 uses, with $3 per additional use. At 80 uses the two models cost $240 and $250. At 140 uses they cost $420 and $370. State the included units, overage rules and forecast assumptions before making a recommendation. These are invented amounts in USD. [Pricing models](https://docs.aws.amazon.com/marketplace/latest/userguide/pricing-overview.html)

### Seller registration, access and usage

- **Resolve the registration context.** In the token-based SaaS registration flow, the seller exchanges the registration token with `ResolveCustomer`, then associates the returned Marketplace identifiers with a tenant. For integrations supporting concurrent agreements, store the agreement-specific `LicenseArn` with the buyer context. Multiple agreements can exist for the same buyer and product. [SaaS integration checklist](https://docs.aws.amazon.com/marketplace/latest/userguide/aws-marketplace-integration-checklist.html) · [Concurrent agreements guide](https://aws.amazon.com/blogs/awsmarketplace/complete-guide-to-upgrading-your-saas-product-to-aws-marketplace-concurrent-agreements/)
- **Use the purchased terms to govern access.** For a SaaS contract, read the purchased dimensions and quantities through the entitlement interface and handle changes and expiry. For a metered subscription, follow the seller guide's subscription lifecycle and metering workflow. Keep the user's login identity, Marketplace buyer and agreement mapping explicit. [Entitlement checks](https://docs.aws.amazon.com/marketplace/latest/userguide/checking-entitlements.html) · [SaaS subscription integration](https://docs.aws.amazon.com/marketplace/latest/userguide/saas-integrate-subscription.html)
- **Make usage traceable.** For SaaS metering, group usage records by UTC hour and applicable dimension and agreement identity. Keep original event IDs for your own deduplication and retain the final batch and response for reconciliation. For concurrent agreements, use the license-level metering model. During migration, avoid reporting both product-based and license-based usage for the same customer and hour because both records can be billed. [Metering guidance](https://docs.aws.amazon.com/marketplace/latest/userguide/metering-for-usage.html) · [BatchMeterUsage API](https://docs.aws.amazon.com/marketplace/latest/APIReference/API_marketplace-metering_BatchMeterUsage.html)

### Reconcile fictional SaaS usage by agreement

**Verification** Simulated.

- **Requirements.** A fictional usage-based service sells two agreements for the same buyer. Its local usage pipeline must track distinct hourly totals, ignore identical event replays and flag usage outside an agreement's active window.
- **Design.** Tag each event with its agreement. Use a fixed UTC date and hourly buckets. Deduplicate by source event ID before aggregating each buyer, agreement, hour and dimension.
- **Trade-off.** A per-event ledger makes retries and audits easier to explain. It requires storage and retention decisions in a production design. This model stops at local aggregation with synthetic identifiers.
- **Expected result.** Two agreements produce three hourly records totaling 105 usage units. One repeated event adds zero units. One event at the end of an agreement is held for review.

| Agreement | UTC hour | Dimension | Expected units |
| --- | --- | --- | ---: |
| `demo-a` | 10:00 | jobs | 70 |
| `demo-b` | 10:00 | jobs | 15 |
| `demo-a` | 11:00 | jobs | 20 |

Save the script to a local file and run it with Python 3. The script uses the standard library and requires no network, services or credentials.

```python
from collections import defaultdict
from datetime import datetime


def utc(clock):
    return datetime.fromisoformat(f"2026-01-15T{clock}:00+00:00")


# Both agreements belong to the same fictional buyer.
agreements = {
    "demo-a": ("demo-buyer", utc("10:00"), utc("12:00")),
    "demo-b": ("demo-buyer", utc("10:00"), utc("11:00")),
}
events = [
    ("event-1", "demo-a", utc("10:05"), "jobs", 40),
    ("event-2", "demo-a", utc("10:30"), "jobs", 30),
    ("event-2", "demo-a", utc("10:30"), "jobs", 30),
    ("event-3", "demo-b", utc("10:45"), "jobs", 15),
    ("event-4", "demo-a", utc("11:20"), "jobs", 20),
    ("event-5", "demo-b", utc("11:00"), "jobs", 99),
]

ledger = {}
hourly_units = defaultdict(int)
duplicates = 0
held = []

for event_id, agreement, timestamp, dimension, quantity in events:
    payload = (agreement, timestamp, dimension, quantity)
    if event_id in ledger:
        if ledger[event_id] != payload:
            raise ValueError(f"Conflicting usage payload for {event_id}")
        duplicates += 1
        continue

    ledger[event_id] = payload
    buyer, active_from, active_until = agreements[agreement]
    if not active_from <= timestamp < active_until:
        held.append(event_id)
        continue

    hour = timestamp.replace(minute=0, second=0)
    hourly_units[hour, buyer, agreement, dimension] += quantity

assert hourly_units == {
    (utc("10:00"), "demo-buyer", "demo-a", "jobs"): 70,
    (utc("10:00"), "demo-buyer", "demo-b", "jobs"): 15,
    (utc("11:00"), "demo-buyer", "demo-a", "jobs"): 20,
}
assert duplicates == 1 and held == ["event-5"]

for (hour, buyer, agreement, dimension), units in sorted(hourly_units.items()):
    print(f"{hour:%H:%M} UTC {buyer} {agreement} {dimension}: {units} units")
print(f"Total: {sum(hourly_units.values())} units in {len(hourly_units)} records")
print(f"Identical replays ignored: {duplicates}")
print("Held for review:", ", ".join(held))
```

```text
10:00 UTC demo-buyer demo-a jobs: 70 units
10:00 UTC demo-buyer demo-b jobs: 15 units
11:00 UTC demo-buyer demo-a jobs: 20 units
Total: 105 units in 3 records
Identical replays ignored: 1
Held for review: event-5
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A buyer cannot see a private offer | Check the signed-in account against the targeted account, the offer's expiration, and the buyer's permissions. Capture the offer ID and compare the buyer and seller views. | [Buyer private offers](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-offers.html) |
| An offer is visible but the subscription is blocked | Check the applicable Private Marketplace experience for product approval, then check the purchaser's IAM permissions. Inventory other controls on the account if both checks pass. | [Configuring Private Marketplace](https://docs.aws.amazon.com/marketplace/latest/buyerguide/configure-private-marketplace.html) · [Marketplace IAM actions](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsmarketplace.html) |
| A customer purchased a contract but the expected feature is absent | Compare the returned buyer and license identifiers with the tenant binding. Check the purchased dimension, quantity and expiration before changing the application feature flag. | [Entitlement checks](https://docs.aws.amazon.com/marketplace/latest/userguide/checking-entitlements.html) |
| An hourly batch is partially processed or a record is marked duplicate | Record the per-record results and inspect `UnprocessedRecords`. Retry eligible unprocessed records with the same payload within the documented limits. Compare the first submission with the seller's ledger before trying to correct an accepted record. | [BatchMeterUsage](https://docs.aws.amazon.com/marketplace/latest/APIReference/API_marketplace-metering_BatchMeterUsage.html) · [Metering guidance](https://docs.aws.amazon.com/marketplace/latest/userguide/metering-for-usage.html) |
| Charges persist after an application is decommissioned | Reconcile the subscription or agreement and its cancellation terms with the actual deployed workloads and other billable resources. Assign someone to confirm both contract closure and resource cleanup. | [Manage subscriptions](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-managing-subscriptions.html) · [Refunds and cancellations](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-refunds.html) |

## Videos and training

### Foundations and buyer controls

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS Marketplace](https://www.youtube.com/watch?v=HU_SJTFHcGU) | Amazon Web Services | 2023-06 | Trace discovery, purchasing and deployment and identify who owns each decision. |
| [Consolidated View for AWS Marketplace Private Offers](https://www.youtube.com/watch?v=85JYiEwwZBQ) | Amazon Web Services | 2023-01 | Find the buyer's offer inventory and review which terms to compare before accepting. |
| [How do I resolve private marketplace eligibility errors when accessing Amazon Bedrock models?](https://www.youtube.com/watch?v=kHAclp2YUSY) | Amazon Web Services | 2026-05 | Use this Bedrock-specific example to distinguish eligibility and curated product approval from other access failures. |

### Private offer and procurement walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [How Private Offers work on AWS Marketplace explained step by step](https://www.youtube.com/watch?v=h7liwzzA_-I) | Clazar | 2025-11 | Follow a third-party Marketplace vendor's walkthrough of the offer workflow. Use AWS documentation for requirements. |
| [Set up permissions for creating private offers on Marketplace](https://www.youtube.com/watch?v=At06ZtJlg1M) | Amazon Web Services | 2024-06 | Identify the permissions the seller needs to create and manage offers. |
| [Create an AWS Marketplace Future Dated Private Offer](https://www.youtube.com/watch?v=xLqQjXa2edo) | Amazon Web Services | 2024-01 | Watch the seller choose the start date and commercial terms. |
| [Accept an AWS Marketplace Future Dated Private Offer](https://www.youtube.com/watch?v=ERxqjYfFwj0) | Amazon Web Services | 2024-01 | Watch the buyer verify dates and terms before acceptance. |
| [Create Resale Authorizations Using the AWS Marketplace Catalog API](https://www.youtube.com/watch?v=vLIbvFYI974) | Amazon Web Services | 2023-12 | Trace the seller authorization that a reseller needs before preparing a channel partner offer. |

### Seller integration and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Create a SaaS Product Listing in AWS Marketplace](https://www.youtube.com/watch?v=Qk7O7IxeBmI) | Amazon Web Services | 2023-12 | Identify which catalog details and pricing dimensions the seller defines before integration testing. |
| [AWS Quick Start for AWS Marketplace Serverless SaaS Integration](https://www.youtube.com/watch?v=bfZHb8CMvnU) | Amazon Web Services | 2022-03 | Trace registration and asynchronous fulfillment in this older architecture walkthrough. Use the current concurrent-agreement guide for identifiers and API behavior. |
| [Create a Private Offer Using the AWS Marketplace Catalog API](https://www.youtube.com/watch?v=Gg9JR0tB330) | Amazon Web Services | 2023-12 | Follow the API-based offer workflow and pair it with the current change-set guide. |

Use the current guides alongside the console videos. Read the [Concurrent Agreements workshop module](https://catalog.workshops.aws/mpseller/en-US/saas/integration-for-concurrent-agreements) for deeper agreement, entitlement and metering coverage without running its cloud steps.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Review catalog changes as releases | Version product dimensions, test fixtures, and any infrastructure used by registration and usage workers. Use the Catalog API change-set model to plan product or offer changes. Track the change-set ID through completion and review failures before preparing a new change. | [Catalog API](https://docs.aws.amazon.com/marketplace/latest/developerguide/catalog-apis.html) · [Automate private offers](https://docs.aws.amazon.com/marketplace/latest/developerguide/work-with-private-offers.html) |
| Inspect a seller reference project | Read the serverless SaaS sample to locate registration, usage processing and fulfillment responsibilities. Compare its interfaces against the current seller integration checklist, then sketch where to add a durable event ledger and failure handling. | [AWS serverless SaaS integration sample](https://github.com/aws-samples/aws-marketplace-serverless-saas-integration) · [Integration checklist](https://docs.aws.amazon.com/marketplace/latest/userguide/aws-marketplace-integration-checklist.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Two agreements produce three hourly records totaling 105 usage units. One repeated event adds zero units. One event at the end of an agreement is held for review. | [Catalog API](https://docs.aws.amazon.com/marketplace/latest/developerguide/catalog-apis.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Separate approval, acceptance and operation | Procurement reviews terms and budget, a designated purchaser accepts in the intended account, and application operators deploy or integrate the purchased product. Scope Marketplace permissions per role and review the accounts affected by centrally managed Private Marketplace policies. [Marketplace IAM actions](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awsmarketplace.html) · [AWS Organizations integration](https://docs.aws.amazon.com/organizations/latest/userguide/services-that-can-integrate-private-marketplace.html) |
| Limit data exposure | Restrict fulfillment and metering roles to required actions. Bind each seller tenant to its verified buyer and agreement identifiers. Exclude registration tokens and raw customer payloads from logs. Record catalog writes through CloudTrail and retain agreement references and sanitized metering receipts for reconciliation. [Metering and entitlement API permissions](https://docs.aws.amazon.com/marketplace/latest/userguide/iam-user-policy-for-aws-marketplace-actions.html) · [Catalog API auditing with CloudTrail](https://docs.aws.amazon.com/marketplace/latest/developerguide/logging-catalog-api-calls-with-cloudtrail.html) |
| Assign a renewal and exit owner | Track agreement end dates, usage commitments and vendor support terms. Plan data export and workload cleanup before service access ends. Review product costs and supporting infrastructure costs together. [Manage subscriptions](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-managing-subscriptions.html) · [Modifying or unsubscribing from a private offer](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-offers-modifying.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Watch the [Marketplace introduction](https://www.youtube.com/watch?v=HU_SJTFHcGU) and read the [Buyer Guide](https://docs.aws.amazon.com/marketplace/latest/buyerguide/). Explain how a listing, offer and accepted agreement relate. |
| 2 | Review the [private offer guide](https://docs.aws.amazon.com/marketplace/latest/buyerguide/buyer-private-offers.html) and [Private Marketplace concepts](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace-concepts.html). Write an approval checklist for a fictional buyer with separate procurement and workload accounts. |
| 3 | Read [metering guidance](https://docs.aws.amazon.com/marketplace/latest/userguide/metering-for-usage.html), then run the [local reconciliation](#reconcile-fictional-saas-usage-by-agreement). Explain why the two agreements stay distinct and what a conflicting event replay would do. |
| 4 | Trace the [seller integration sample](https://github.com/aws-samples/aws-marketplace-serverless-saas-integration). Decide where to validate buyer identity, resolve entitlement state and recover a partial metering batch. |

## Start-here bookmarks

- [AWS Marketplace Buyer Guide](https://docs.aws.amazon.com/marketplace/latest/buyerguide/) for purchasing and subscription workflows.
- [Private Marketplace concepts](https://docs.aws.amazon.com/marketplace/latest/buyerguide/private-marketplace-concepts.html) for organization-wide purchasing controls.
- [SaaS integration checklist](https://docs.aws.amazon.com/marketplace/latest/userguide/aws-marketplace-integration-checklist.html) for seller registration and fulfillment.
- [Reconcile fictional SaaS usage by agreement](#reconcile-fictional-saas-usage-by-agreement) for a local worked example.
