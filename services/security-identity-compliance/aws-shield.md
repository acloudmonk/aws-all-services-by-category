# AWS Shield

[Security, Identity & Compliance](README.md) · [AWS WAF](aws-waf.md) · [Amazon CloudFront](../networking-content-delivery/amazon-cloudfront.md) · [AWS Global Accelerator](../networking-content-delivery/aws-global-accelerator.md)

AWS Shield provides managed DDoS protection for applicable AWS resources. Learn how baseline protection, Shield Advanced enrollment and application-layer controls fit an availability plan.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Shield Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html)
- [FAQ](https://aws.amazon.com/shield/faqs/)
- [Pricing](https://aws.amazon.com/shield/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/shield/)
- [AWS WAF and Shield overview](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html)

## Topic-wise references

- **Standard and Advanced.** Compare included baseline protection and Shield Advanced benefits, enrollment and supported resources. Check the actual front door and protection configuration before claiming coverage.
- **Network and application layers.** Application-layer protection depends on supported setup and approved WAF rules. Distinguish event evidence, application health, and workload scaling or availability.
- **Response readiness.** Keep owner contact, health alarms, and the required permissions and support terms current. Plan access to an incident runbook outside the potentially affected workload.

### Design protection for a fictional public storefront

**Verification** Design exercise.

- **Requirements.** A storefront uses a global front door, and the team needs to detect and triage an unusual traffic burst.
- **Design.** List the actual protected entry points, relevant metrics and the owner for WAF policy changes and response escalation.
- **Trade-off.** Advanced features add cost and setup. A protection decision should include downtime objectives and operational readiness.
- **Expected result.** The team can distinguish a suspected protection event from ordinary demand and can escalate with current evidence.

| Observation | First check or decision |
| --- | --- |
| Public entry point protected | Capture applicable protection and health state |
| Backend errors during load increase | Investigate health and dependency saturation with the responder |
| No current operational contact | Hold readiness assessment until escalation is verified |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| A resource is absent from Advanced visibility | Check protection eligibility, enrollment and resource ARN or integration path. |
| Requests fail while metrics suggest elevated traffic | Compare health checks, application errors, WAF actions and available event evidence. |
| Operational contact is unreachable | Use the approved escalation fallback and update the ownership record. |

## Videos and training

- [DDoS Protection on AWS with AWS Shield and AWS WAF](https://www.youtube.com/watch?v=-9YzrRCzaKM) · Amazon Web Services. Compare Shield and WAF coverage at a public front door.
- [Getting started with AWS Shield Advanced](https://www.youtube.com/watch?v=b1rOUehg4XA) · Amazon Web Services. Trace eligible resource enrollment.
- [Value added by AWS Shield Response Team](https://www.youtube.com/watch?v=SKAsnNMyXbY) · Amazon Web Services. Review support and responder handoff.
- [Automatic application layer DDoS mitigation with AWS Shield Advanced](https://www.youtube.com/watch?v=hyGuV2e8SDw) · Amazon Web Services. Study defensive application-layer mitigation where supported.

Use the current FAQ for eligible resources, feature scope and support requirements.

## DevOps and infrastructure as code

- Version protected-resource inventory and alert ownership. Review origin, front door and WAF dependencies together.
- Use fictional telemetry to exercise triage, contact and recovery paths.

## Security and enterprise architecture

- Scope protection management and responder access. Use layered controls and an approved process to act on alerts.
- Review pricing and conditions for Advanced benefits and associated services.

## Study plan

1. Compare Shield and WAF responsibilities for an internet-facing app.
2. Work through [design protection for a fictional public storefront](#design-protection-for-a-fictional-public-storefront). List evidence needed before escalating the fictional traffic event.
3. Describe how to verify the correct resource is protected after an architecture change.

## Start-here bookmarks

- [Shield Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html) for the operating model.
- [AWS WAF and Shield overview](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) for service-specific constraints.
- [Design protection for a fictional public storefront](#design-protection-for-a-fictional-public-storefront) for a worked example.
