# AWS assistant (formerly Amazon Q Developer in the console)

[AWS Management Console category](README.md) · [AWS Management Console](../management-governance/aws-management-console.md) · [Amazon Q Developer](../developer-tools/amazon-q-developer.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

The AWS assistant helps operators ask about AWS documentation, inspect supported resources, understand costs and investigate console errors. AWS renamed the Amazon Q Developer experience in the AWS Management Console and AWS Console Mobile Application in November 2026. Use this guide for that experience and the [Amazon Q Developer lesson](../developer-tools/amazon-q-developer.md) for developer tooling.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AWS assistant product overview](https://aws.amazon.com/products/assistant/) · [User Guide](https://docs.aws.amazon.com/assistant/latest/userguide/what-is.html) · [AWS rename announcement](https://aws.amazon.com/about-aws/whats-new/2026/11/q-developer-renamed-aws-assistant/) | Confirm the current service name, availability and supported workflows. |
| [Getting started and tier access](https://docs.aws.amazon.com/assistant/latest/userguide/getting-started.html) · [AWS assistant troubleshooting and common questions](https://docs.aws.amazon.com/assistant/latest/userguide/troubleshooting.html) · [Amazon Q Developer FAQ](https://aws.amazon.com/q/developer/faqs/) | For shared subscription questions |
| [Free and Pro pricing](https://aws.amazon.com/q/developer/pricing/) · [Conversation and usage quotas](https://docs.aws.amazon.com/assistant/latest/userguide/quotas.html) · [Supported Regions](https://docs.aws.amazon.com/assistant/latest/userguide/regions.html) | Check the cost model and billing dimensions. |
| [Permissions and API actions](https://docs.aws.amazon.com/assistant/latest/userguide/permissions-reference.html) | For repeatable resource changes, use the affected service's documented API, CLI or infrastructure definitions |

## Topic-wise references

### Choose the right scope for the question

| Goal | Useful context and evidence |
| --- | --- |
| Understand a service | Name the service, Region and decision. Open the official guide to verify claimed features, limits or supported configurations before reuse. [Using the AWS assistant](https://docs.aws.amazon.com/assistant/latest/userguide/using-assistant.html) |
| Inspect AWS resources | Specify the intended account, Region, resource and time window when relevant. Compare the returned scope with the service's actual inventory, configuration or telemetry. [Chatting about AWS resources](https://docs.aws.amazon.com/assistant/latest/userguide/resources.html) |
| Diagnose a console error | Start with the exact sanitized error, failed action and resource type. Use the supported diagnosis workflow, then confirm the hypothesis using authoritative service evidence. [Diagnosing console errors](https://docs.aws.amazon.com/assistant/latest/userguide/diagnose-errors.html) |
| Explain a cost change | Specify the period, cost metric and grouping. Check filters and units in Cost Explorer, especially when comparing invoice totals with a subset of spend. [Service-specific insights](https://docs.aws.amazon.com/assistant/latest/userguide/service-insights.html) · [Cost Management security](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-q-security.html) |

Tool availability varies by console surface and Region. Account-aware answers depend on access to the underlying AWS data. Investigate missing evidence by checking both assistant permissions and the relevant service permissions. The rename preserves the `q` service prefix. Inspect `q:PassRequest` and the underlying read actions when the assistant needs to look up resource data on the operator's behalf. Review the applicable Free or Pro entitlements and usage limits separately from any costs associated with the underlying workloads. [AWS assistant scope](https://docs.aws.amazon.com/assistant/latest/userguide/what-is.html) · [Permissions reference](https://docs.aws.amazon.com/assistant/latest/userguide/permissions-reference.html) · [Quotas](https://docs.aws.amazon.com/assistant/latest/userguide/quotas.html)

### Review a fictional incident summary

**Verification** Simulated.

- **Requirements.** An operator has a read-only incident role and needs to evaluate claims about higher HTTP errors after a rollout. The intended scope is the fictional checkout application and a 15-minute incident window.
- **Design.** Treat the prepared assistant-style claims as suggestions. Calculate the before-and-during error rates from request counters. Require matching application scope and time window for an observation, further evidence for causation, and change approval for any proposed mutation.
- **Trade-off.** Evidence checks add a step to incident triage. They keep supportable observations available while routing guesses and changes to the appropriate owners. A confirmed error increase can justify opening an investigation without proving a cause.
- **Expected result.** One observation is supported. A causal claim and a claim from the wrong scope need more evidence. A proposed restart requires approval.

| Fictional claim | Evidence available | Decision |
| --- | --- | --- |
| Error rate increased during the incident | Correct application and window, with metrics showing 1% before and 5% during | Supported observation |
| Deployment caused the increase | Same deployment window, with no causal evidence | Gather more evidence |
| A worker module was saturated | Metrics for a different application | Gather more evidence |
| Restart the service immediately | Proposed change during incident triage | Route for change approval |

Save this script to a local file and run it with Python 3. The claims and evidence are synthetic. The script does not invoke an assistant, an AWS API or a model.

```python
# Each tuple contains total requests and error responses for one window.
request_counts = {
    "checkout": {"baseline": (1000, 10), "incident": (1200, 60)},
    "warehouse": {"incident": (400, 8)},
}
claims = [
    ("Error rate increased", "rate_increase", "checkout", "incident"),
    ("Deployment caused the increase", "cause", "checkout", "incident"),
    ("Worker module was saturated", "saturation", "warehouse", "incident"),
    ("Restart the service", "change", "checkout", "incident"),
]


def review(claim_type, application, window):
    if claim_type == "change":
        return "route for change approval"
    if (application, window) == ("checkout", "incident") and claim_type == "rate_increase":
        before_requests, before_errors = request_counts[application]["baseline"]
        after_requests, after_errors = request_counts[application][window]
        before = before_errors / before_requests
        after = after_errors / after_requests
        if after > before:
            return f"supported finding ({before:.0%} to {after:.0%})"
        return "contradicted by request counts"
    return "gather more evidence"


outcomes = {
    claim: review(claim_type, application, window)
    for claim, claim_type, application, window in claims
}
assert list(outcomes.values()) == [
    "supported finding (1% to 5%)",
    "gather more evidence",
    "gather more evidence",
    "route for change approval",
]
for claim, decision in outcomes.items():
    print(f"{claim}: {decision}")
```

```text
Error rate increased: supported finding (1% to 5%)
Deployment caused the increase: gather more evidence
Worker module was saturated: gather more evidence
Restart the service: route for change approval
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The assistant can answer general questions but sees no resources | Confirm account, Region and resource type. Check the console surface and the operator's required actions on the underlying service. | [Resource questions](https://docs.aws.amazon.com/assistant/latest/userguide/resources.html) · [Permission errors](https://docs.aws.amazon.com/assistant/latest/userguide/troubleshooting.html) |
| Error diagnosis gives a plausible source but lacks confirming evidence | Compare request timing and the exact error with service logs, metrics and recent changes. Record uncertainties before escalating. | [Diagnosing console errors](https://docs.aws.amazon.com/assistant/latest/userguide/diagnose-errors.html) |
| A reported cost total disagrees with a dashboard | Check the date range, cost metric, grouping, linked-account scope and filters in Cost Explorer. | [Cost Management security and access](https://docs.aws.amazon.com/cost-management/latest/userguide/ce-q-security.html) |
| A request reports a limit or feature unavailability | Check the conversation limit, usage quota, Region and tier access for the current surface. | [Quotas](https://docs.aws.amazon.com/assistant/latest/userguide/quotas.html) · [Supported Regions](https://docs.aws.amazon.com/assistant/latest/userguide/regions.html) |

## Videos and training

### Foundations and historical naming

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Q: Your new assistant and expert guide for building with AWS (DOP228)](https://www.youtube.com/watch?v=lBJHJmkotcI) | AWS Events | 2023-12 | Compare documentation and account-aware use cases. The interface and Amazon Q naming are historical. |
| [Amazon Q Developer - Your generative AI-powered assistant for work](https://www.youtube.com/watch?v=_1HbJeoij6g) | Amazon Web Services | 2024-05 | See the earlier boundaries between console questions and developer workflows. Use the current guide for product scope. |
| [Amazon Q - Build on AWS like a Pro using Amazon's new AI coding assistant](https://www.youtube.com/watch?v=cA8KrHFm4So) | TechWorld with Nana | 2024-04 | Use this independent overview to distinguish console assistance from code assistance. Check current docs for interface and availability. |

### Troubleshooting walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Streamlining operational troubleshooting with Amazon Q Developer](https://www.youtube.com/watch?v=T_YR8EqwpCM) | AWS Events | 2025-03 | Trace a diagnostic question through service-level evidence and a proposed next check. |
| [Amazon Q network troubleshooting - VPC Reachability Analyzer](https://www.youtube.com/watch?v=W51JYnGahCk) | Amazon Web Services | 2024-01 | Compare the assistant's explanation with a network-analysis tool's output. Check current service integrations and permissions before using the workflow. |

For updated naming, feature availability and tier details, use the [rename announcement](https://aws.amazon.com/about-aws/whats-new/2026/11/q-developer-renamed-aws-assistant/) and [current user guide](https://docs.aws.amazon.com/assistant/latest/userguide/what-is.html). The walkthroughs predate the rename.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Keep changes in the normal deployment workflow | Translate an assistant suggestion into a reviewed change for the affected service. Have CI validate the IaC diff and confirm the account, action and operational goal before approval. Use CloudWatch metrics and CloudTrail events to verify the result separately. | [CloudFormation change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) · [Assistant security](https://docs.aws.amazon.com/assistant/latest/userguide/security.html) |
| Version access and evaluation | Keep reviewer prompts, synthetic cases and assistant IAM policy changes in source control. Where appropriate, inspect `q` actions and policies limiting on-behalf-of calls, then test a read-only investigation role before evaluating broader access. | [Permissions reference](https://docs.aws.amazon.com/assistant/latest/userguide/permissions-reference.html) · [Identity-based policy examples](https://docs.aws.amazon.com/assistant/latest/userguide/security-iam-examples.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. One observation is supported. A causal claim and a claim from the wrong scope need more evidence. A proposed restart requires approval. | [CloudFormation change sets](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |

## Security and enterprise architecture

- Give operators only the assistant and underlying service actions they need. Review the account and Region in every account-aware session. Distinguish a suggested action, a dry run and an actual service call when examining audit evidence. [Permissions reference](https://docs.aws.amazon.com/assistant/latest/userguide/permissions-reference.html) · [Assistant security](https://docs.aws.amazon.com/assistant/latest/userguide/security.html)
- Keep customer data, raw tokens and confidential log payloads out of learning prompts. Before enabling the assistant for a team, check documented data storage and protection behavior and your organization's handling requirements. Maintain independent logs and metrics so operators can validate findings and recover without relying on the conversation history. [Data storage](https://docs.aws.amazon.com/assistant/latest/userguide/data-storage.html) · [Data protection](https://docs.aws.amazon.com/assistant/latest/userguide/data-protection.html)

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [What is the AWS assistant?](https://docs.aws.amazon.com/assistant/latest/userguide/what-is.html) and watch the [Amazon Q launch-era session](https://www.youtube.com/watch?v=lBJHJmkotcI). Match each example to the current console or developer experience. |
| 2 | Review [Diagnosing console errors](https://docs.aws.amazon.com/assistant/latest/userguide/diagnose-errors.html). Draft a fictional incident prompt with an action, Region, time range and sanitized symptom. |
| 3 | Run the [local claim review](#review-a-fictional-incident-summary). Name the evidence missing from each unsupported statement and the approval needed for the proposed change. |

## Start-here bookmarks

- [What is the AWS assistant?](https://docs.aws.amazon.com/assistant/latest/userguide/what-is.html) for current scope and features.
- [Assistant troubleshooting](https://docs.aws.amazon.com/assistant/latest/userguide/troubleshooting.html) for permission and response errors.
- [Permissions reference](https://docs.aws.amazon.com/assistant/latest/userguide/permissions-reference.html) for service actions and dependencies.
- [Review a fictional incident summary](#review-a-fictional-incident-summary) for the local example.
