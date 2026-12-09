# AWS GovCloud (US)

[Security, Identity & Compliance](README.md) · [AWS IAM](aws-iam.md) · [AWS Organizations](../management-governance/aws-organizations.md) · [AWS Artifact](aws-artifact.md)

AWS GovCloud (US) is an isolated AWS partition for eligible workloads and customers. Learn to compare service availability, identity and endpoint boundaries, and to design a migration with approved data flows.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [GovCloud User Guide](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/whatis.html)
- [FAQ and eligibility](https://aws.amazon.com/govcloud-us/faqs/)
- [Product details and pricing](https://aws.amazon.com/govcloud-us/details/)
- [Differences from standard Regions](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-differences.html)

## Topic-wise references

- **Partition and identity.** Recognize the GovCloud partition and its separate identities, ARN namespace and service endpoints. Review the linked account model and the allowed administrative workflow.
- **Service design.** Check support for the required service and feature in the intended GovCloud Region. Evaluate any dependency that crosses a partition boundary and use environment-specific criteria before migrating.
- **Compliance evidence.** Map eligibility and data handling to the organization’s requirements. Confirm the services and controls actually used and collect approved evidence for the customer-operated parts.

### Review a fictional regulated workload migration

**Verification** Design exercise.

- **Requirements.** A service stores regulated files and relies on a processing feature used in a standard Region.
- **Design.** Create a dependency list with GovCloud availability and partition behavior. Assign an owner to approve outbound data flows and test a fictional alternate feature.
- **Trade-off.** Partition separation supports isolation, while migration requires verifying services and operating prerequisites individually.
- **Expected result.** One unavailable feature becomes a design blocker and a separate data flow awaits approval.

| Observation | First check or decision |
| --- | --- |
| Commercial service feature absent in GovCloud | Hold that dependency until an approved design resolves it |
| Template synthesizes an ordinary commercial ARN | Correct partition-aware references |
| Cross-partition data flow | Send data-flow scope for approval |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| A deployment references the wrong partition | Check synthesized ARNs, endpoints and credential profile before retrying. |
| A service exists but a feature is missing | Compare documented differences and Regional service support. |
| Audit evidence is incomplete | Compare approved data flows, services used and workload control ownership. |

## Videos and training

- [Introduction to AWS GovCloud (US) Regions | AWS Public Sector](https://www.youtube.com/watch?v=koVXGP-95OE) · AWS Public Sector. Identify the partition and common workload considerations.
- [AWS re:Invent 2016: AWS GovCloud (US) for Highly Regulated Workloads (WWPS301)](https://www.youtube.com/watch?v=M54sicOXCOk) · Amazon Web Services. Use this historical architecture session for foundations and verify current eligibility and details separately.
- [AWS re:Invent 2024 - Accelerate business and mission outcomes with AWS Government Regions (WPS315)](https://www.youtube.com/watch?v=rewe47vq8xM) · AWS Events. Review a more recent public sector design context, focusing on workload and partition choices.

## DevOps and infrastructure as code

- Use partition-aware ARN and endpoint resolution in deployment templates. Validate with synthetic data and partition-specific inventory.
- Review access and data-flow preflight checks in the deployment pipeline.

## Security and enterprise architecture

- Protect identities and confirm eligibility with the responsible organization. Review cross-partition operational dependencies explicitly.
- Verify applicable costs and operational controls in the current public documentation.

## Study plan

1. Identify partition, Region and account as separate dimensions.
2. Work through [review a fictional regulated workload migration](#review-a-fictional-regulated-workload-migration). Give a pass or hold decision for each fictional migration dependency.
3. Write a list of evidence that a workload assessor needs after migration.

## Start-here bookmarks

- [GovCloud User Guide](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/whatis.html) for the operating model.
- [Differences from standard Regions](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/govcloud-differences.html) for service-specific constraints.
- [Review a fictional regulated workload migration](#review-a-fictional-regulated-workload-migration) for a worked example.
