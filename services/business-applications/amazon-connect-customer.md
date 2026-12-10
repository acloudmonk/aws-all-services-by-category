# Amazon Connect Customer

[Business Applications](README.md) · [Amazon Simple Email Service (SES)](amazon-simple-email-service.md) · [AWS End User Messaging SMS](aws-end-user-messaging-sms.md) · [Amazon Chime SDK](amazon-chime-sdk.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon Connect Customer provides a managed contact center for customer service. Design how a contact enters a flow, reaches an eligible agent, and produces a measurable outcome across queues and channels.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Connect Customer Administrator Guide](https://docs.aws.amazon.com/connect/latest/adminguide/) | Read the service model and prerequisites. |
| [Product overview and support references](https://aws.amazon.com/products/connect/customer/) | Read the service model and prerequisites. |
| [Pricing](https://aws.amazon.com/products/connect/customer/pricing/) | Check the cost model and billing dimensions. |
| [API reference](https://docs.aws.amazon.com/connect/latest/APIReference/Welcome.html) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/connect_region.html) | Confirm limits, endpoint scope and Regional availability. |
| [Set up a contact center](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-connect-contact-centers.html) | Read the service model and prerequisites. |
| [Service quotas](https://docs.aws.amazon.com/connect/latest/adminguide/amazon-connect-service-limits.html) · [routing profiles](https://docs.aws.amazon.com/connect/latest/adminguide/routing-profiles.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Flows and contact attributes | A flow evaluates input, sets contact context, and chooses how to continue. Version supported voice and chat branches and handle missing or invalid input explicitly. Keep personal data out of attributes that do not need it. | [Flows and contact attributes](https://docs.aws.amazon.com/connect/latest/adminguide/connect-contact-flows.html) |
| Queues, agents and routing profiles | A queue holds waiting contacts. Routing profiles link agents to eligible queues and channels and define priorities and delays. Compare an agent's current availability with the requested channel and queue when debugging a wait. | [Queues, agents and routing profiles](https://docs.aws.amazon.com/connect/latest/adminguide/routing-profiles.html) |
| Business hours and fallback | Plan each queue's operating hours and what should happen when a route is closed, in error or fully occupied. Keep a callback or alternate workflow available where it satisfies the business requirement. | [Business hours and fallback](https://docs.aws.amazon.com/connect/latest/adminguide/set-up-queue-based-routing.html) |
| Skills and transfer decisions | Use routing criteria for required agent proficiencies. Define what happens when no agent meets the criteria and test transfers with synthetic context, including missing attributes. | [Skills and transfer decisions](https://docs.aws.amazon.com/connect/latest/adminguide/set-routing-criteria.html) |
| Reporting and service objectives | Define waiting, abandonment and resolution separately. On-call staff need queue state and contact timestamps, while a supervisor needs aggregated trends. Review the metrics, Contact Records and quotas for the selected workload. | [Reporting and service objectives](https://docs.aws.amazon.com/connect/latest/adminguide/operational-excellence.html) |
| Follow-up authorization and delivery | Treat the contact outcome as an input to a downstream notification policy. Evaluate the destination channel's eligibility, customer preference, event identity and retries before creating any send request. | [Follow-up authorization and delivery](https://docs.aws.amazon.com/connect/latest/adminguide/contact-events.html) |

### Simulate order support routing and follow-up

**Verification** Simulated.

- **Requirements.** A fictional store has one Returns position and one Delivery position. Calls and chats arrive during open hours or after closing. Follow-up requires case resolution and an allowed channel preference.
- **Design.** Route daytime contacts by reason and compatible channel, leave excess contacts waiting, and create a callback request after hours in the fixture. Generate an abstract follow-up intent once per eligible resolved contact and channel.
- **Trade-off.** Restricting follow-ups to eligible resolved contacts means fewer automatic messages. A managed duplicate key keeps replays from producing extra intents and requires durable state in a real system.
- **Expected result.** Two contacts reach an agent, one waits, one receives a callback disposition, and one reaches clarification. The independent follow-up evidence creates two intents, suppresses one preference-denied contact, and ignores one replay.

The first fixture models a single snapshot of agent slots. The second fixture models later resolution evidence independently. Run the script locally with Python 3. It only creates in-memory records.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Contact:
    key: str
    reason: str
    channel: str
    open_hours: bool


routes = {"return": "returns", "delivery": "delivery"}
channels = {"returns": {"voice", "chat"}, "delivery": {"chat"}}


def route(contact, available_agents):
    queue = routes.get(contact.reason)
    if queue is None or contact.channel not in channels[queue]:
        return "clarify"
    if not contact.open_hours:
        return "callback"
    if available_agents[queue] == 0:
        return f"wait: {queue}"
    available_agents[queue] -= 1
    return f"assigned: {queue}"


agents = {"returns": 1, "delivery": 1}
contacts = [
    Contact("case-01", "return", "voice", True),
    Contact("case-02", "delivery", "chat", True),
    Contact("case-03", "return", "chat", True),
    Contact("case-04", "return", "voice", False),
    Contact("case-05", "unknown", "chat", True),
]
expected_routes = [
    "assigned: returns", "assigned: delivery", "wait: returns",
    "callback", "clarify",
]
actual_routes = [route(contact, agents) for contact in contacts]
assert actual_routes == expected_routes, actual_routes
for contact, outcome in zip(contacts, actual_routes):
    print(f"{contact.key}: {outcome}")


def follow_up(contact_key, channel, resolved, allowed, recorded):
    if not resolved:
        return "unresolved"
    if not allowed:
        return "suppressed"
    intent_key = (contact_key, "resolution-summary-v1", channel)
    if intent_key in recorded:
        return "duplicate"
    recorded.add(intent_key)
    return "intent"


recorded = set()
outcomes = [
    follow_up("case-01", "email", True, True, recorded),
    follow_up("case-02", "sms", True, True, recorded),
    follow_up("case-03", "sms", True, False, recorded),
    follow_up("case-01", "email", True, True, recorded),
    follow_up("case-04", "email", False, True, recorded),
]
assert outcomes == ["intent", "intent", "suppressed", "duplicate", "unresolved"]
assert len(recorded) == 2
print("2 follow-up intents, 1 suppressed, 1 duplicate, 1 unresolved")
```

The script prints the following output.

```text
case-01: assigned: returns
case-02: assigned: delivery
case-03: wait: returns
case-04: callback
case-05: clarify
2 follow-up intents, 1 suppressed, 1 duplicate, 1 unresolved
```

A production workflow needs durable state, explicit queue and channel concurrency, a staffed callback process and delivery status. The fixture generates abstract intents, so no contact details or messages leave the process.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The queue has idle agents and a chat waits | Check that the queue is in the agents' routing profile, chat is enabled and agent channel capacity is available. Compare contact attributes and active routing criteria and delays before increasing staffing. | [Troubleshooting reference](https://docs.aws.amazon.com/connect/latest/adminguide/troubleshoot-contact-routing.html) |
| A closed-hours contact enters an agent queue | Check the flow version, the hours-of-operation mapping and the contact timestamp. Review the flow's error and closed branches on the same contact timeline. | [Troubleshooting reference](https://docs.aws.amazon.com/connect/latest/adminguide/connect-contact-flows.html) |
| Contact volume grows and follow-up totals disagree | Compare resolved contact events with the downstream delivery state, preferences and duplicate keys. An accepted request and a delivered message are different accounting milestones. | [Troubleshooting reference](https://docs.aws.amazon.com/connect/latest/adminguide/contact-events.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Connect Customer - Omnichannel Customer Experience \| Amazon Web Services](https://www.youtube.com/watch?v=X2LkopQ33ug) | Amazon Web Services | 2026-10 | Identify the voice, chat and agent workspace components of an omnichannel service. |
| [Amazon Connect End-to-End Demo](https://www.youtube.com/watch?v=JTUwY4fDPyg) | Amazon Connect Enablement | 2024-02 | Follow a contact from entry to agent handling and note which actions change the contact state. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Connect Contact Flows Explained (Beginner's Guide to the Core Blocks)](https://www.youtube.com/watch?v=r7z5nCqmGR8) | Tech With Kobina | 2026-08 | Study the core flow blocks and choose where to place hours, queue and error branches. |
| [Creating Contact Flow Part I](https://www.youtube.com/watch?v=4oNrZZ1xB4k) | E's Cloud Labs | 2026-09 | Trace an independent flow build and compare the routing order with the fixture. |
| [AWS re:Invent 2025 - Cochlear enhances contact center observability with Amazon Connect (BIZ215)](https://www.youtube.com/watch?v=xWVhvJuhfdU) | AWS Events | 2025-12 | Link contact center signals to actionable operational evidence in a real observability example. |
| [AWS re:Invent 2025 - Traeger accelerates contact center agent productivity with agentic AI (BIZ214)](https://www.youtube.com/watch?v=fa6DqyaRMaI) | AWS Events | 2025-12 | Review the agent workflow and identify where automation requires quality and escalation checks. |
| [AWS re:Invent 2025 - Agentic AI advancements in customer experience with Amazon Connect (BIZ221)](https://www.youtube.com/watch?v=sq5FNe2_JzI) | AWS Events | 2025-12 | Identify boundaries around AI assistance and compare them with the deterministic flow used in the exercise. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2025 - Transforming contact centers in financial services with Amazon Connect (BIZ220)](https://www.youtube.com/watch?v=JvIumEVg-_M) | AWS Events | 2025-12 | Study governance and implementation requirements in a regulated example. |
| [AWS re:Invent 2025 - Global tourism brand transforms customer service with Amazon Connect (BIZ217)](https://www.youtube.com/watch?v=LCS1h_WOuOc) | AWS Events | 2025-12 | Compare operations across multiple service locations and channels. |
| [TUI Cuts Customer Experience Fragmentation with Amazon Connect \| Amazon Web Services](https://www.youtube.com/watch?v=Jme645Tfe9w) | Amazon Web Services | 2026-03 | Observe how a migration reduces fragmented tooling and which agent workflow must be preserved. |
| [Singapore’s CPFB: Modernizing Customer Service with Amazon Connect \| AWS Public Sector](https://www.youtube.com/watch?v=zQ7R31_VE2A) | AWS Public Sector | 2025-11 | Identify servicing dependencies, migration outcomes and sources of operating evidence. |
| [AWS re:Invent 2025 - So Energy streamlines customer service with AI-powered automation (BIZ211)](https://www.youtube.com/watch?v=FiifFvLV3e4) | AWS Events | 2025-12 | Review what the real workload automates and how to define failure and escalation behavior around it. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| CloudFormation Connect ContactFlow | Track flow content, instance reference and queue dependencies together. Test contact states before publishing a flow. Apply distinct version and approval ownership to downstream notification rules. | [CloudFormation Connect ContactFlow](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-connect-contactflow.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform connect_contact_flow](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/connect_contact_flow) |
| AWS CLI and SDK | Inspect the request and response for `describe-contact-flow`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-contact-flow](https://docs.aws.amazon.com/cli/latest/reference/connect/describe-contact-flow.html) · [Boto3 connect](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/connect.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. Two contacts reach an agent, one waits, one receives a callback disposition, and one reaches clarification. The independent follow-up evidence creates two intents, suppresses one preference-denied contact, and ignores one replay. | [CloudFormation Connect ContactFlow](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-connect-contactflow.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Connect Customer workload layers | Separate platform operations, queue supervisors and downstream messaging owners. Limit access to records, recordings and transcripts, and review concurrency quotas and cost for deployed channels. [Connect Customer workload layers](https://docs.aws.amazon.com/connect/latest/adminguide/workload-layers.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read about [Flows and contact attributes](https://docs.aws.amazon.com/connect/latest/adminguide/connect-contact-flows.html) and watch [Amazon Connect Customer - Omnichannel Customer Experience \| Amazon Web Services](https://www.youtube.com/watch?v=X2LkopQ33ug). Draw contact entry, flow, queue, routing profile and an eligible agent. |
| 2 | Work through [Simulate order support routing and follow-up](#simulate-order-support-routing-and-follow-up). Run the local fixture. Explain why a waiting contact and a callback request are distinct, then identify the two eligible follow-up intents. |
| 3 | Select evidence for an agent eligibility issue, a closed-hours routing mistake and a downstream notification discrepancy. |

## Start-here bookmarks

- [Connect Customer Administrator Guide](https://docs.aws.amazon.com/connect/latest/adminguide/) for service boundaries.
- [Flows and contact attributes](https://docs.aws.amazon.com/connect/latest/adminguide/connect-contact-flows.html) for the first design decisions.
- [Simulate order support routing and follow-up](#simulate-order-support-routing-and-follow-up) for a worked example and expected evidence.
