# AWS WAF

[Security, Identity & Compliance](README.md) · [AWS Shield](aws-shield.md) · [Amazon CloudFront](../networking-content-delivery/amazon-cloudfront.md) · [Elastic Load Balancing](../networking-content-delivery/elastic-load-balancing.md)

AWS WAF filters supported web requests using web ACLs and rules. Learn to associate the intended target, evaluate rule and action ordering, and validate changes against normal traffic.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) | Understand where web ACLs evaluate requests and record outcomes. |
| [FAQ](https://aws.amazon.com/waf/faqs/) | Check supported resources, scope and integration options. |
| [Pricing](https://aws.amazon.com/waf/pricing/) | Separate web ACL, rule and request charges from optional features. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/wafv2/) | Look up web ACL, sampled request and logging configuration operations. |
| [Service quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html) | Check rule capacity, rate-based rules and resource association limits. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Web ACL, scope and rules | Associate an ACL with the supported target and choose the correct Regional or CloudFront scope. Record default action, rule order and the effect of terminal actions and count overrides. | [Web ACLs](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl.html) |
| Safe deployment | Compare managed groups, custom rules and rate-based rules against approved application behavior. Start with observation for a proposed restrictive change where appropriate. Review false positives in metrics and sampled or logged requests before enforcement. | [Testing and tuning](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing.html) · [Managed rule groups](https://docs.aws.amazon.com/waf/latest/developerguide/waf-using-managed-rule-groups.html) |
| Visibility and cost | Identify which rule decided a request and where logs and metrics are stored. Compare requests, rules, optional managed services and related logging costs. | [AWS WAF logs](https://docs.aws.amazon.com/waf/latest/developerguide/logging.html) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Expected counts are absent | Check ACL association, scope, rule metrics and actual request path. | [CLI get-web-acl](https://docs.aws.amazon.com/cli/latest/reference/wafv2/get-web-acl.html) |
| Legitimate requests are blocked | Confirm the terminating action, priority and relevant rule group before changing any exception. | [CLI get-sampled-requests](https://docs.aws.amazon.com/cli/latest/reference/wafv2/get-sampled-requests.html) |
| Log data is too broad | Review target, redaction and filtering settings and required evidence fields. | [CLI get-logging-configuration](https://docs.aws.amazon.com/cli/latest/reference/wafv2/get-logging-configuration.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS WAF Made Simple: Protect Your Web Apps In The Cloud \| Full Tutorial](https://www.youtube.com/watch?v=aDW2NDUBAOw) | Cybr | 2023-06 | Follow an independent introduction to web ACLs and rules. |
| [How do I configure AWS WAF to protect my resources from common attacks?](https://www.youtube.com/watch?v=oFOQb8Sd_xQ) | Amazon Web Services | 2022-04 | Trace the official association and control workflow. |

### Topic walkthroughs and architecture

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS WAF Managed Rules \| Amazon Web Services](https://www.youtube.com/watch?v=lFRvjGVZ8gY) | Amazon Web Services | 2022-05 | Review managed groups and confirm current behavior. |
| [How do I use AWS WAF to mitigate DDoS attacks?](https://www.youtube.com/watch?v=QIf09UT49Gg) | Amazon Web Services | 2025-12 | Study defensive traffic protection and observe the evidence used to validate it. |
| [AWS WAF cost budgeting & monitoring \| Amazon Web Services](https://www.youtube.com/watch?v=BkzMdh_9EPY) | Amazon Web Services | 2026-10 | Model the costs and metrics for a WAF rollout. |
| [AWS WAF - SCS-C03](https://www.youtube.com/watch?v=c-gHqq6ZJZo) | Cybr | Unknown | Use the independent coverage of AWS WAF to review rule matching and web ACL behavior before the synthetic request exercise. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review scope, rule priority, actions and changes that require replacing the web ACL. Version ACL and rule priorities. Review actual association, expected request matrix, rollback and log changes. | [CloudFormation webacl](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-wafv2-webacl.html) |
| Terraform | Review nested statements, rule priorities and visibility settings. Confirm the provider Region for the selected scope. | [AWS provider wafv2_web_acl](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/wafv2_web_acl) |
| AWS CLI and SDK | Review the request inputs and response fields for get sampled requests. Use synthetic values for any local readback checks. | [CLI get-sampled-requests](https://docs.aws.amazon.com/cli/latest/reference/wafv2/get-sampled-requests.html) · [Boto3 wafv2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/wafv2.html) |
| CI/CD or operational review | Use synthetic requests to check rule ordering, count versus block, approved exceptions and rollback. Include one case that exercises a log redaction requirement. Use synthetic requests and approved application fixtures to compare candidate and existing decisions. | [AWS WAF logging](https://docs.aws.amazon.com/waf/latest/developerguide/logging.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Separate ACL changes from application operations. Limit sensitive logging and scope permissions to the intended protected resources. |
| Design and operational trade-offs | Treat broad allow rules and exceptions as explicit design changes with expiry. Reconcile metrics and health after rollout. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw the web request's route to the associated ACL and application. | Identify where the web ACL evaluates a request and which settings apply to the association. |
| 2 | Work through [review a fictional web acl rollout](#review-a-fictional-web-acl-rollout). | Explain what evidence supports a change from Count to enforcement. |
| 3 | Write a rollback and metrics checklist for a fictional false positive. | Name the rule and metric to compare after rollback, the owner and the expected recovery signal. |

## Start-here bookmarks

- [WAF Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) for the operating model.
- [Service quotas](https://docs.aws.amazon.com/waf/latest/developerguide/limits.html) for service-specific constraints.
- [Review a fictional web ACL rollout](#review-a-fictional-web-acl-rollout) for a worked example.
