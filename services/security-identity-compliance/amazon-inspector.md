# Amazon Inspector

[Security, Identity & Compliance](README.md) · [AWS Security Hub](aws-security-hub.md) · [Amazon ECR](../containers/amazon-ecr.md)

Amazon Inspector reports supported vulnerability and exposure findings across eligible workloads and images. Learn to measure scan coverage, prioritize remediation and verify closure using defensive evidence.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html) | Map scan types to EC2, ECR and Lambda workloads. |
| [FAQ](https://aws.amazon.com/inspector/faqs/) | Check supported scanning modes and eligibility. |
| [Pricing](https://aws.amazon.com/inspector/pricing/) | Estimate cost separately for each resource and scan type. |
| [CLI](https://docs.aws.amazon.com/cli/latest/reference/inspector2/) | Find account status, coverage and finding operations. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/inspector2.html) | Check Inspector endpoints and API quotas. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Coverage | Compare eligible EC2, ECR and Lambda scan types and their prerequisites. Record image push and runtime scope, platform support and scan status before calculating a coverage percentage.  ·  · | [Assessing scan coverage](https://docs.aws.amazon.com/inspector/latest/user/assessing-coverage.html) · [ECR scan behavior](https://docs.aws.amazon.com/inspector/latest/user/scanning-ecr.html) · [Lambda scanning](https://docs.aws.amazon.com/inspector/latest/user/scanning-lambda.html) · [Supported Inspector scan types](https://docs.aws.amazon.com/inspector/latest/user/scanning-resources.html) |
| Prioritization | Compare package versions, fixed versions, deployment status, exposure and business impact. A finding for a dormant artifact has a different response from one affecting an exposed production service. | [Inspector finding fields](https://docs.aws.amazon.com/inspector/latest/user/findings-understanding.html) |
| Closure | Build or patch a supported fixed version, validate functionality, then verify the running workload or deployed image and updated scan results. Document exceptions with an expiry. | [Managing Inspector findings](https://docs.aws.amazon.com/inspector/latest/user/findings-managing.html) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An image has no recent result | Check ECR enhanced scanning settings, image age and supported coverage. | [CLI list-coverage](https://docs.aws.amazon.com/cli/latest/reference/inspector2/list-coverage.html) |
| A finding persists after patching | Check the running package or immutable image digest and allow for scan refresh. | [CLI list-findings](https://docs.aws.amazon.com/cli/latest/reference/inspector2/list-findings.html) |
| An account has fewer scans than expected | Check enablement, Region coverage, workload eligibility and the selected scan mode. | [CLI batch-get-account-status](https://docs.aws.amazon.com/cli/latest/reference/inspector2/batch-get-account-status.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Inspector deep inspection of EC2 instances \| Amazon Web Services](https://www.youtube.com/watch?v=o0TAwqYN5rI) | Amazon Web Services | 2023-06 | Identify coverage and package observations for EC2. |
| [Enhanced vulnerability intelligence on Amazon Inspector \| Amazon Web Services](https://www.youtube.com/watch?v=O5MN4QAlSrA) | Amazon Web Services | 2023-09 | Compare context used for prioritizing vulnerability findings. |

### Topic walkthroughs and architecture

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2022 - Detect vulnerabilities in AWS Lambda functions using Amazon Inspector (SEC217)](https://www.youtube.com/watch?v=gWoJqnRB3MA) | AWS Events | 2022-12 | Follow a Lambda scan and compare this launch-era interface with the current docs. |
| [Amazon Inspector Overview Demo \| Amazon Web Services](https://www.youtube.com/watch?v=Nx8s7lwapoE) | Amazon Web Services | 2022-01 | Trace useful dashboard and coverage evidence. |
| [Amazon Inspector - SCS-C03](https://www.youtube.com/watch?v=XFlL_PnayiE) | Cybr | 2026-02 | Use a third-party overview before comparing supported scan types. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Terraform | Review account IDs and enabled scan types. Check delegated administrator ownership before changing enrollment. | [AWS provider inspector2_enabler](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/inspector2_enabler) |
| AWS deployment architecture | Review delegated administration, scan coverage and ownership for Inspector before changing enablement. | [AWS documentation](https://aws.github.io/aws-security-services-best-practices/guides/inspector/) |
| Configuration review | Tie package and image updates to reviewed source changes. Use an exception record and a tracked remediated digest rather than allowing a report alone to gate closure. | [Inspector best practices](https://aws.github.io/aws-security-services-best-practices/guides/inspector/) |
| AWS CLI and SDK | Review the request inputs and response fields for list coverage. Use synthetic values for any local readback checks. | [CLI list-coverage](https://docs.aws.amazon.com/cli/latest/reference/inspector2/list-coverage.html) · [Boto3 inspector2](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/inspector2.html) |
| CI/CD or operational review | Compare the remediated image digest against the digest in a synthetic ECR finding. Keep missing scan evidence and an approved exception as separate outcomes. Use synthetic findings to validate routing and version attribution. | [Inspector best practices](https://aws.github.io/aws-security-services-best-practices/guides/inspector/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Separate scanning access, decision ownership and permissions to update workloads. Restrict summaries that expose resource inventories. |
| Design and operational trade-offs | Budget by activated scan type and eligible workloads. Keep discovery and remediation measurements distinct. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Describe where EC2, ECR and Lambda coverage differs. | Name one eligibility or scan-type condition for each workload. |
| 2 | Work through [build a fictional remediation queue](#build-a-fictional-remediation-queue). | Name the evidence required to close the production-image finding. |
| 3 | Design a scan coverage report with an explicit unknown state. | The report separates scanned, ineligible and unknown resources. |

## Start-here bookmarks

- [Inspector User Guide](https://docs.aws.amazon.com/inspector/latest/user/what-is-inspector.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/inspector2.html) for service-specific constraints.
- [Build a fictional remediation queue](#build-a-fictional-remediation-queue) for a worked example.
