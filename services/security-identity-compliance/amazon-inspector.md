# Amazon Inspector

[Security, Identity & Compliance](README.md) · [AWS Security Hub](aws-security-hub.md) · [Amazon ECR](../containers/amazon-ecr.md)

Amazon Inspector reports supported vulnerability and exposure findings across eligible workloads and images. Learn to measure scan coverage, prioritize remediation and verify closure using defensive evidence.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html)
- [FAQ](https://aws.amazon.com/inspector/faqs/)
- [Pricing](https://aws.amazon.com/inspector/pricing/)
- [CLI](https://docs.aws.amazon.com/cli/latest/reference/inspector2/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/inspector2.html)

## Topic-wise references

- **Coverage.** Compare eligible EC2, ECR and Lambda scan types and their prerequisites. Record image push and runtime scope, platform support and scan status before calculating a coverage percentage. [Assessing scan coverage](https://docs.aws.amazon.com/inspector/latest/user/assessing-coverage.html) · [ECR scan behavior](https://docs.aws.amazon.com/inspector/latest/user/scanning-ecr.html) · [Lambda scanning](https://docs.aws.amazon.com/inspector/latest/user/scanning-lambda.html)
- **Prioritization.** Compare package versions, fixed versions, deployment status, exposure and business impact. A finding for a dormant artifact has a different response from one affecting an exposed production service.
- **Closure.** Build or patch a supported fixed version, validate functionality, then verify the running workload or deployed image and updated scan results. Document exceptions with an expiry.

### Build a fictional remediation queue

**Verification** Design exercise.

- **Requirements.** Three findings exist in a deployed production image, an inactive image and a workload with uncertain scan coverage.
- **Design.** Rank the production issue first, keep the inactive image under retention review and route the unknown coverage case to service ownership.
- **Trade-off.** A severity-only queue is simple. Adding deployment and coverage makes the order more useful but requires current inventory.
- **Expected result.** Verify a rebuilt deployed image and new scan evidence before closing the first case.

| Observation | First check or decision |
| --- | --- |
| Deployed production image with an available fix | Prioritize rebuild and verify running digest |
| Inactive artifact with a finding | Assign artifact owner and decide retention or promotion restrictions |
| Service has unknown coverage | Resolve eligibility or configuration before reporting the workload clean |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| An image has no recent result | Check ECR enhanced scanning settings, image age and supported coverage. |
| A finding persists after patching | Check the running package or immutable image digest and allow for scan refresh. |
| An account has fewer scans than expected | Check enablement, Region coverage, workload eligibility and the selected scan mode. |

## Videos and training

### Foundations

- [Amazon Inspector deep inspection of EC2 instances](https://www.youtube.com/watch?v=o0TAwqYN5rI) · Amazon Web Services. Identify coverage and package observations for EC2.
- [Enhanced vulnerability intelligence on Amazon Inspector](https://www.youtube.com/watch?v=O5MN4QAlSrA) · Amazon Web Services. Compare context used for prioritizing vulnerability findings.

### Topic walkthroughs and architecture

- [AWS re:Invent 2022 - Detect vulnerabilities in AWS Lambda functions using Amazon Inspector (SEC217)](https://www.youtube.com/watch?v=gWoJqnRB3MA) · AWS Events. Follow a Lambda scan and compare this launch-era interface with the current docs.
- [Amazon Inspector Overview Demo](https://www.youtube.com/watch?v=Nx8s7lwapoE) · Amazon Web Services. Trace useful dashboard and coverage evidence.
- [Amazon Inspector - SCS-C03](https://www.youtube.com/watch?v=XFlL_PnayiE) · Cybr. Use a third-party overview before comparing supported scan types.

## DevOps and infrastructure as code

- Tie package and image updates to reviewed source changes. Use an exception record and a tracked remediated digest rather than allowing a report alone to gate closure.
- Use synthetic findings to validate routing and version attribution. [Inspector best practices](https://aws.github.io/aws-security-services-best-practices/guides/inspector/)

## Security and enterprise architecture

- Separate scanning access, decision ownership and permissions to update workloads. Restrict summaries that expose resource inventories.
- Budget by activated scan type and eligible workloads. Keep discovery and remediation measurements distinct.

## Study plan

1. Describe where EC2, ECR and Lambda coverage differs.
2. Work through [build a fictional remediation queue](#build-a-fictional-remediation-queue). Name the evidence required to close the production-image finding.
3. Design a scan coverage report with an explicit unknown state.

## Start-here bookmarks

- [Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/inspector2.html) for service-specific constraints.
- [Build a fictional remediation queue](#build-a-fictional-remediation-queue) for a worked example.
