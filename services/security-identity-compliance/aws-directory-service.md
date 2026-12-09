# AWS Directory Service

[Security, Identity & Compliance](README.md) · [AWS IAM Identity Center](aws-iam-identity-center.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [Amazon FSx](../storage/amazon-fsx.md)

AWS Directory Service provides managed directory options and connections to existing Microsoft Active Directory environments. Learn where identities reside, which paths are required and what must remain available during failover.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Administration Guide](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html)
- [FAQ](https://aws.amazon.com/directoryservice/faqs/)
- [Pricing](https://aws.amazon.com/directoryservice/pricing/)
- [API reference](https://docs.aws.amazon.com/directoryservice/latest/devguide/)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ds_region.html)

## Topic-wise references

- **Managed Microsoft AD and AD Connector.** Managed Microsoft AD runs a managed directory. AD Connector proxies supported requests to an existing directory, so the existing environment's reachability remains a design dependency. Choose based on identity placement, service compatibility and operational control. [AD Connector getting started](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ad_connector_getting_started.html)
- **Directory topology.** Model DNS resolution, required connectivity, directory administration, monitor ownership and healthy domain-controller paths separately. Compare trust or hybrid options as applicable to the deployment.
- **Legacy choices.** Review the current availability of Simple AD and service-specific eligibility before selecting a directory type. [Simple AD availability](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/simple-ad-availability-change.html)

### Select a directory path for a fictional workload

**Verification** Design exercise.

- **Requirements.** A Windows application requires domain identity. One team can host managed directory capacity while another must reuse identities from an existing directory.
- **Design.** Compare the managed and connector options, then model a loss of the existing site link.
- **Trade-off.** Connector avoids creating a separate directory but preserves reliance on source DNS and network health.
- **Expected result.** For the connector design, the lost site path blocks successful use until redundant connectivity or the directory path is restored.

| Observation | First check or decision |
| --- | --- |
| New managed directory chosen | Validate onboarding, DNS and service support |
| Existing identities via connector | Verify source DNS and redundant hybrid reachability |

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Instances resolve application names but fail domain join | Check directory DNS records, network reachability, time and approved join credentials. |
| Only connector-backed sign-in fails | Inspect the upstream domain controllers, DNS and hybrid path. [AD Connector troubleshooting](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ad_connector_troubleshooting.html) |

## Videos and training

### Foundations

- [Introduction to AWS Directory Service (AWS Managed Microsoft AD)](https://www.youtube.com/watch?v=4XeqotTYBtY) · Amazon Web Services. Review the managed directory concept and responsibilities.
- [AWS Directory Service: Configure and Administer Your AWS Managed Microsoft AD](https://www.youtube.com/watch?v=1p-waiW2xvQ) · Amazon Web Services. Trace administration and directory connectivity.

### Topic walkthroughs and architecture

- [Introducing AWS Managed Microsoft AD (Hybrid​ Edition)](https://www.youtube.com/watch?v=so64WCo2TMY) · Amazon Web Services. Compare Hybrid Edition with the baseline managed option.
- [AWS re:Inforce 2025 - AWS Managed Microsoft AD for enterprise identity (IAM223)](https://www.youtube.com/watch?v=lqGyxIU0ULc) · AWS Events. Explore enterprise identity integration and managed directory architecture.
- [Getting Started with AWS Directory Service](https://www.youtube.com/watch?v=XNTsmRe8k7Q) · Amazon Web Services. Review a historical introductory overview and verify current directory options.

## DevOps and infrastructure as code

- Version directory placement, role boundaries and documented DNS or forwarding decisions. Test application integration in infrastructure review.
- Record how directory events and backup or recovery checks reach operations. Keep real domain identifiers and credentials out of examples.

## Security and enterprise architecture

- Separate directory administrators from application operators. Scope domain-join privileges and verify logging and password management.
- Review domain connectivity and dependent service support, and model directory and connectivity charges.

## Study plan

1. Draw Managed Microsoft AD and AD Connector with the identity store marked.
2. Work through [select a directory path for a fictional workload](#select-a-directory-path-for-a-fictional-workload). Identify which team owns each hop and where failure is first observable.
3. Define a health check for representative directory-dependent workloads.

## Start-here bookmarks

- [Administration Guide](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ds_region.html) for service-specific constraints.
- [Select a directory path for a fictional workload](#select-a-directory-path-for-a-fictional-workload) for a worked example.
