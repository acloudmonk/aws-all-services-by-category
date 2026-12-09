# AWS Shield

[Security, Identity & Compliance](README.md) · [AWS WAF](aws-waf.md) · [Amazon CloudFront](../networking-content-delivery/amazon-cloudfront.md) · [AWS Global Accelerator](../networking-content-delivery/aws-global-accelerator.md)

AWS Shield provides managed DDoS protection for applicable AWS resources. Learn how baseline protection, Shield Advanced enrollment and application-layer controls fit an availability plan.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Shield Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html) | Distinguish Standard, Advanced and the response workflow. |
| [FAQ](https://aws.amazon.com/shield/faqs/) | Check supported protected resources and eligibility for Advanced features. |
| [Pricing](https://aws.amazon.com/shield/pricing/) | Estimate subscription costs and related protection charges. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/shield/) | Look up protection, attack and emergency contact operations. |
| [AWS WAF and Shield overview](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) | Separate managed DDoS protection from web request filtering. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Standard and Advanced | Compare included baseline protection and Shield Advanced benefits, enrollment and supported resources. Check the actual front door and protection configuration before claiming coverage. | [AWS Shield protection options](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html) |
| Network and application layers | Application-layer protection depends on supported setup and approved WAF rules. Distinguish event evidence, application health, and workload scaling or availability. | [Automatic application-layer mitigation](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-automatic-app-layer-response.html) |
| Response readiness | Keep owner contact, health alarms, and the required permissions and support terms current. Plan access to an incident runbook outside the potentially affected workload. | [Responding to DDoS events](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-responding.html) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A resource is absent from Advanced visibility | Check protection eligibility, enrollment and resource ARN or integration path. | [CLI describe-protection](https://docs.aws.amazon.com/cli/latest/reference/shield/describe-protection.html) |
| Requests fail while metrics suggest elevated traffic | Compare health checks, application errors, WAF actions and available event evidence. | [Responding to DDoS events](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-responding.html) |
| Operational contact is unreachable | Use the approved escalation fallback and update the ownership record. | [CLI describe-emergency-contact-settings](https://docs.aws.amazon.com/cli/latest/reference/shield/describe-emergency-contact-settings.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [DDoS Protection on AWS with AWS Shield and AWS WAF \| Amazon Web Services](https://www.youtube.com/watch?v=-9YzrRCzaKM) | Amazon Web Services | 2024-05 | Compare Shield and WAF coverage at a public front door. |
| [Getting started with AWS Shield Advanced \| Amazon Web Services](https://www.youtube.com/watch?v=b1rOUehg4XA) | Amazon Web Services | 2021-11 | Trace eligible resource enrollment. |
| [Value added by AWS Shield Response Team \| Amazon Web Services](https://www.youtube.com/watch?v=SKAsnNMyXbY) | Amazon Web Services | 2023-02 | Review support and responder handoff. |
| [Automatic application layer DDoS mitigation with AWS Shield Advanced \| Amazon Web Services](https://www.youtube.com/watch?v=hyGuV2e8SDw) | Amazon Web Services | 2022-11 | Study defensive application-layer mitigation where supported. |

Use the current FAQ for eligible resources, feature scope and support requirements.

### Use-case walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Shield Advanced - SCS-C03](https://www.youtube.com/watch?v=ZKLbzuowiAs) | Cybr | Unknown | Use an independent walkthrough to compare Standard and Advanced coverage and map responsibilities during a DDoS incident. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Check the protected resource ARN and plan the ordering of any application-layer mitigation dependencies. Version protected-resource inventory and alert ownership. Review origin, front door and WAF dependencies together. | [CloudFormation protection](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-shield-protection.html) |
| Terraform | Review protected-resource inventory and the impact of removal before changing associations. | [AWS provider shield_protection](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/shield_protection) |
| AWS CLI and SDK | Review the request inputs and response fields for describe protection. Use synthetic values for any local readback checks. | [CLI describe-protection](https://docs.aws.amazon.com/cli/latest/reference/shield/describe-protection.html) · [Boto3 shield](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/shield.html) |
| CI/CD or operational review | Use a fictional incident to match each protected resource to an alert owner and an approved response contact. Walk through escalation with no customer data. Use fictional telemetry to exercise triage, contact and recovery paths. | [Responding to DDoS events](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-responding.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Scope protection management and responder access. Use layered controls and an approved process to act on alerts. |
| Design and operational trade-offs | Review pricing and conditions for Advanced benefits and associated services. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Compare Shield and WAF responsibilities for an internet-facing app. | Identify which services protect the entry point at each layer and who responds to alerts. |
| 2 | Work through [design protection for a fictional public storefront](#design-protection-for-a-fictional-public-storefront). | List evidence needed before escalating the fictional traffic event. |
| 3 | Describe how to verify the correct resource is protected after an architecture change. | The check verifies the intended protected resource identifier and records the response owner. |

## Start-here bookmarks

- [Shield Developer Guide](https://docs.aws.amazon.com/waf/latest/developerguide/shield-chapter.html) for the operating model.
- [AWS WAF and Shield overview](https://docs.aws.amazon.com/waf/latest/developerguide/what-is-aws-waf.html) for service-specific constraints.
- [Design protection for a fictional public storefront](#design-protection-for-a-fictional-public-storefront) for a worked example.
