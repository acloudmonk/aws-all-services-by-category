# AWS Launch Wizard

[Management & Governance](README.md) · [AWS CloudFormation](aws-cloudformation.md) · [AWS License Manager](aws-license-manager.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

AWS Launch Wizard guides the sizing and deployment of supported applications on AWS. Evaluate whether a supported application pattern fits the workload’s sizing, network, and operational requirements. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/launchwizard/latest/userguide/) | Read the service model, supported workflows, and getting-started material. |
| [Official product or reference page](https://aws.amazon.com/launchwizard/) | Check common questions, availability, and product scope. |
| [Launch Wizard API](https://docs.aws.amazon.com/launchwizard/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Workload and Region availability](https://docs.aws.amazon.com/launchwizard/latest/userguide/launch-wizard-workload-availability.html) | Check workload support. Model the provisioned resources and license costs separately. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/launchwizard.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Workload placement](https://docs.aws.amazon.com/launchwizard/latest/userguide/launch-wizard-workload-availability.html) | Start from a supported pattern and review the prerequisites for Region, networking, licenses, and identity. |
| [Sizing and generated resources](https://aws.amazon.com/launchwizard/) | Treat the proposed infrastructure, sizing assumptions, and cost estimate as inputs to architecture review. |

### Plan a fictional SQL Server workload

**Design exercise** using fictional inputs.

A team has a legacy SQL Server application with a required multi-AZ design and a licensed edition.

Compare the workload configuration and location constraints with the supported template. Review subnet layout, estimated instance count and storage, and license model.

A supported pattern expedites deployment. Custom licensing, hard dependencies, and recovery needs can require design changes.

The review resolves prerequisites and assigns validation owners before any provisioning would be considered.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Preflight fails on missing network choices | Check the workload pattern’s prerequisite VPC, subnet and AZ topology, routes, and allowed instance types and quotas. [AWS guidance](https://docs.aws.amazon.com/launchwizard/latest/userguide/) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [Use AWS Launch Wizard to Deploy Enterprise Applications Including SAP and Microsoft SQL](https://www.youtube.com/watch?v=T078mkY6hCY) | Amazon Web Services | Enterprise deployment examples. |
| [What is AWS Launch Wizard? \| AWS Cloud Practitioner CLF-C02](https://www.youtube.com/watch?v=AWjUiuASpJc) | TheCloudsGuru | Launch Wizard overview. |
| [AWS Launch Wizard for SAP \| Amazon Web Services](https://www.youtube.com/watch?v=uAH9nIkNlws) | Amazon Web Services | SAP deployment pattern. |

## DevOps and infrastructure as code

Use a documented workload lookup as design input. Review any generated stacks and track ongoing patch and recovery ownership. [Implementation reference](https://docs.aws.amazon.com/launchwizard/latest/APIReference/API_ListWorkloads.html)

## Security and enterprise architecture

Review permissions for provisioning, data access, encryption and licenses. Hand over the workload runbook to its owning team. [AWS architecture or security guidance](https://docs.aws.amazon.com/launchwizard/latest/userguide/launch-wizard-security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Read the user guide and explain the difference between workload placement and sizing and generated resources in this service. |
| 2 | Compare a supported pattern with three fictional workload requirements and identify missing evidence. |
| 3 | Use the sample symptom, “Preflight fails on missing network choices”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/launchwizard/latest/userguide/) for the supported workflow and the prerequisites.
- [Workload placement](https://docs.aws.amazon.com/launchwizard/latest/userguide/launch-wizard-workload-availability.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/launchwizard/latest/userguide/) when reviewing the fictional symptom.
