# AWS WAF

[Security, Identity & Compliance](README.md) · [AWS Shield](aws-shield.md) · [Amazon CloudFront](../networking-content-delivery/amazon-cloudfront.md) · [Elastic Load Balancing](../networking-content-delivery/elastic-load-balancing.md)

AWS WAF filters supported web requests using web ACLs and rules. Learn to associate the intended target, evaluate rule and action ordering, and validate changes against normal traffic.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)
- [FAQ](https://aws.amazon.com/waf/faqs/)
- [Pricing](https://aws.amazon.com/waf/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/wafv2/)
- [Service quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html)

## Topic-wise references

- **Web ACL, scope and rules.** Associate an ACL with the supported target and choose the correct Regional or CloudFront scope. Record default action, rule order and the effect of terminal actions and count overrides.
- **Safe deployment.** Compare managed groups, custom rules and rate-based rules against approved application behavior. Start with observation for a proposed restrictive change where appropriate. Review false positives in metrics and sampled or logged requests before enforcement. [Testing and tuning](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing.html)
- **Visibility and cost.** Identify which rule decided a request and where logs and metrics are stored. Compare requests, rules, optional managed services and related logging costs.

### Review a fictional web ACL rollout

**Verification** Simulated.

- **Requirements.** A team adds defensive checks to a public API and must preserve valid requests.
- **Design.** Evaluate simplified cases in priority order. Count a candidate match and continue to a known approved action or default. The input is a set of existing labels, not a request generator.
- **Trade-off.** Count mode provides observation. A terminal action short-circuits evaluation in this simplified model.
- **Expected result.** A candidate observation can coexist with a later allow. A known deny stops evaluation and an unmatched case uses the default.

Run the following example locally with Python 3 and the standard library.

```python
def evaluate(labels):
    counted = "observe" in labels
    if "reviewed-deny" in labels:
        return counted, "block"
    if "approved" in labels:
        return counted, "allow"
    return counted, "default allow"

cases = [("observe", "approved"), ("reviewed-deny", "approved"), ()]
results = [evaluate(case) for case in cases]
assert results == [(True, "allow"), (False, "block"), (False, "default allow")]
for counted, decision in results:
    print(f"Counted: {counted}, decision: {decision}")
```

```text
Counted: True, decision: allow
Counted: False, decision: block
Counted: False, decision: default allow
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Expected counts are absent | Check ACL association, scope, rule metrics and actual request path. |
| Legitimate requests are blocked | Confirm the terminating action, priority and relevant rule group before changing any exception. |
| Log data is too broad | Review target, redaction and filtering settings and required evidence fields. |

## Videos and training

### Foundations

- [AWS WAF Made Simple: Protect Your Web Apps In The Cloud | Full Tutorial](https://www.youtube.com/watch?v=aDW2NDUBAOw) · Cybr. Follow an independent introduction to web ACLs and rules.
- [How do I configure AWS WAF to protect my resources from common attacks?](https://www.youtube.com/watch?v=oFOQb8Sd_xQ) · Amazon Web Services. Trace the official association and control workflow.

### Topic walkthroughs and architecture

- [Introducing AWS WAF Managed Rules](https://www.youtube.com/watch?v=lFRvjGVZ8gY) · Amazon Web Services. Review managed groups and confirm current behavior.
- [How do I use AWS WAF to mitigate DDoS attacks?](https://www.youtube.com/watch?v=QIf09UT49Gg) · Amazon Web Services. Study defensive traffic protection and observe the evidence used to validate it.
- [AWS WAF cost budgeting & monitoring](https://www.youtube.com/watch?v=BkzMdh_9EPY) · Amazon Web Services. Model the costs and metrics for a WAF rollout.

## DevOps and infrastructure as code

- Version ACL and rule priorities. Review actual association, expected request matrix, rollback and log changes. [CloudFormation WebACL](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-wafv2-webacl.html)
- Use synthetic requests and approved application fixtures to compare candidate and existing decisions.

## Security and enterprise architecture

- Separate ACL changes from application operations. Limit sensitive logging and scope permissions to the intended protected resources.
- Treat broad allow rules and exceptions as explicit design changes with expiry. Reconcile metrics and health after rollout.

## Study plan

1. Draw the web request's route to the associated ACL and application.
2. Work through [review a fictional web acl rollout](#review-a-fictional-web-acl-rollout). Explain what evidence supports a change from Count to enforcement.
3. Write a rollback and metrics checklist for a fictional false positive.

## Start-here bookmarks

- [WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) for the operating model.
- [Service quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html) for service-specific constraints.
- [Review a fictional web ACL rollout](#review-a-fictional-web-acl-rollout) for a worked example.
