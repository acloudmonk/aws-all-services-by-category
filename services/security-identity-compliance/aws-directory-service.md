# AWS Directory Service

[Security, Identity & Compliance](README.md) · [AWS IAM Identity Center](aws-iam-identity-center.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [Amazon FSx](../storage/amazon-fsx.md)

AWS Directory Service provides managed directory options and connections to existing Microsoft Active Directory environments. Learn where identities reside, which paths are required and what must remain available during failover.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Administration Guide](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html) | Compare Managed Microsoft AD, AD Connector and legacy directory options. |
| [FAQ](https://aws.amazon.com/directoryservice/faqs/) | Check managed and connected directory use cases and integrations. |
| [Pricing](https://aws.amazon.com/directoryservice/pricing/) | Estimate directory and dependent network or compute charges. |
| [API reference](https://docs.aws.amazon.com/directoryservice/latest/devguide/) | Distinguish directory provisioning, forwarding and status operations. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ds_region.html) | Check available Regions, directory endpoints and service limits. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Managed Microsoft AD and AD Connector | Managed Microsoft AD runs a managed directory. AD Connector proxies supported requests to an existing directory, so the existing environment's reachability remains a design dependency. Choose based on identity placement, service compatibility and operational control. | [AD Connector getting started](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ad_connector_getting_started.html) · [Directory Service options](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html) |
| Directory topology | Model DNS resolution, required connectivity, directory administration, monitor ownership and healthy domain-controller paths separately. Compare trust or hybrid options as applicable to the deployment. | [Managed Microsoft AD prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_getting_started.html) |
| Legacy choices | Review the current availability of Simple AD and service-specific eligibility before selecting a directory type. | [Simple AD availability](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/simple-ad-availability-change.html) · [Directory Service options](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html) |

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

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Instances resolve application names but fail domain join | Check directory DNS records, network reachability, time and approved join credentials. | [CLI describe-directories](https://docs.aws.amazon.com/cli/latest/reference/ds/describe-directories.html) |
| Only connector-backed sign-in fails | Inspect the upstream domain controllers, DNS and hybrid path. [AD Connector troubleshooting](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ad_connector_troubleshooting.html) | [CLI describe-conditional-forwarders](https://docs.aws.amazon.com/cli/latest/reference/ds/describe-conditional-forwarders.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS Directory Service (AWS Managed Microsoft AD)](https://www.youtube.com/watch?v=4XeqotTYBtY) | Amazon Web Services | 2018-12 | Review the managed directory concept and responsibilities. |
| [AWS Directory Service: Configure and Administer Your AWS Managed Microsoft AD](https://www.youtube.com/watch?v=1p-waiW2xvQ) | Amazon Web Services | 2018-12 | Trace administration and directory connectivity. |

### Topic walkthroughs and architecture

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introducing AWS Managed Microsoft AD (Hybrid​ Edition) \| Amazon Web Services](https://www.youtube.com/watch?v=so64WCo2TMY) | Amazon Web Services | 2025-12 | Compare Hybrid Edition with the baseline managed option. |
| [AWS re:Inforce 2025 - AWS Managed Microsoft AD for enterprise identity (IAM223)](https://www.youtube.com/watch?v=lqGyxIU0ULc) | AWS Events | 2025-06 | Explore enterprise identity integration and managed directory architecture. |
| [Getting Started with AWS Directory Service](https://www.youtube.com/watch?v=XNTsmRe8k7Q) | Amazon Web Services | 2015-09 | Review a historical introductory overview and verify current directory options. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Inspect subnet placement and replacement effects. Reference a protected value for the administrator password. Version directory placement, role boundaries and documented DNS or forwarding decisions. Test application integration in infrastructure review. | [CloudFormation microsoftad](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-directoryservice-microsoftad.html) |
| Terraform | Check directory type, networking and how state protects sensitive inputs. | [AWS provider directory_service_directory](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/directory_service_directory) |
| AWS CLI and SDK | Review the request inputs and response fields for describe directories. Use synthetic values for any local readback checks. | [CLI describe-directories](https://docs.aws.amazon.com/cli/latest/reference/ds/describe-directories.html) · [Boto3 ds](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/ds.html) |
| CI/CD or operational review | Make directory placement and DNS review explicit. Use a fictional directory and approved DNS paths to check application join and recovery requirements. Record how directory events and backup or recovery checks reach operations. Keep real domain identifiers and credentials out of examples. | [Microsoft AD prerequisites](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_getting_started.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Ownership and access | Separate directory administrators from application operators. Scope domain-join privileges and verify logging and password management. |
| Design and operational trade-offs | Review domain connectivity and dependent service support, and model directory and connectivity charges. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Draw Managed Microsoft AD and AD Connector with the identity store marked. | Identify which directory owns identities and which DNS path each option uses. |
| 2 | Work through [select a directory path for a fictional workload](#select-a-directory-path-for-a-fictional-workload). | Identify which team owns each hop and where failure is first observable. |
| 3 | Define a health check for representative directory-dependent workloads. | Specify the signal and accountable team for one directory failure and one application join failure. |

## Start-here bookmarks

- [Administration Guide](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/what_is.html) for the operating model.
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ds_region.html) for service-specific constraints.
- [Select a directory path for a fictional workload](#select-a-directory-path-for-a-fictional-workload) for a worked example.
