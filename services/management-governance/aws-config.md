# AWS Config

[Management & Governance](README.md) · [AWS CloudTrail](aws-cloudtrail.md) · [Amazon S3](../storage/amazon-s3.md)

AWS Config records resource configurations and evaluates them against rules. Explain the difference between recording resource state, evaluating a rule, and aggregating results. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) | Read the service model, supported workflows, and getting-started material. |
| [Official FAQ](https://aws.amazon.com/config/faqs/) | Check common questions, availability, and product scope. |
| [Config API](https://docs.aws.amazon.com/config/latest/APIReference/Welcome.html) | Check available operations, properties, or workflow prerequisites. |
| [Pricing](https://aws.amazon.com/config/pricing/) | Check billable use and costs of linked AWS resources. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/awsconfig.html) | Check the service limits, available endpoints, and related scope for the design. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Recorder and inventory](https://docs.aws.amazon.com/config/latest/developerguide/config-concepts.html) | A recorder captures changes for supported resource types. A configuration item can reconstruct state recorded at a point in time. |
| [Rules, packs, and aggregators](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html) | Rules evaluate resources. A conformance pack bundles rules and optional remediation. An aggregator reads configuration and compliance data across authorized sources. |

### Report bucket compliance

**Design exercise** using fictional inputs.

Two fictional accounts must record the state of report buckets and identify buckets that fail the private-access requirement.

Record supported S3 resources in the relevant accounts and Regions. Evaluate them with the selected rule and use an aggregator for visibility.

Broad recording improves coverage but increases the volume of chargeable items and evaluations. Record coverage assumptions explicitly.

The audit team can identify a noncompliant bucket and compare its recorded state before and after a change.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A bucket never receives a rule result | Check the recorder status, resource type, rule scope and trigger, and Region. If the local result exists, confirm aggregator source authorization. | [AWS guidance](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_view-rules.html) |
| A central dashboard shows no evaluation for a known resource | Check the source account and Region recorder and rule result first. Verify aggregator scope and account enrollment separately. | [AWS Config aggregators](https://docs.aws.amazon.com/config/latest/developerguide/aggregate-data.html) |

## Videos and training

Use public recordings as viewing material. Consult the linked AWS documentation for current service behavior and interface details.

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Config Tutorial for Beginners \| Monitor AWS Resources & Automate Compliance](https://www.youtube.com/watch?v=xfAgwg1Ffco) | KnoDAX | 2025-04 | Configuration recording and compliance workflow. |
| [AWS Config Explained \| Full Tutorial on AWS Config \| Beginner to Advanced \| @pathforit](https://www.youtube.com/watch?v=j2Q8zgYsb40) | Path For IT | Unknown | Rule and recorder walkthrough. |
| [AWS Config and Conformance Packs Tutorial](https://aws.amazon.com/video/watch/88b4c08f3ef/) | Amazon Web Services | 2024-11 | Conformance packs. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the role, recording group and cadence. Confirm deployment ordering with the relevant delivery channel and rules. | [Implementation reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-config-configurationrecorder.html) |
| Terraform AWS provider | Review recorder identity, recorded types and cadence. Check delivery channel, rule scope and aggregator access separately. | [Terraform config_configuration_recorder](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/config_configuration_recorder) |
| AWS CLI and SDK | Check recording status and errors separately from rule evaluations and aggregate views. Use source account and Region in the evidence record. | [CLI describe-configuration-recorder-status](https://docs.aws.amazon.com/cli/latest/reference/configservice/describe-configuration-recorder-status.html) · [Boto3 configservice](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/configservice.html) |
| CI/CD or operational review | Evaluate a synthetic inventory with one unrecorded type and one noncompliant resource. Verify that the report distinguishes unknown coverage from a rule outcome. | [AWS Config components](https://docs.aws.amazon.com/config/latest/developerguide/how-does-config-work.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Recorder permissions and compliance visibility | Keep remediation authority separate from visibility and protect configuration history in its delivery destination. [AWS architecture or security guidance](https://docs.aws.amazon.com/config/latest/developerguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read the service guide and compare the components in the topic table. | Read the user guide and explain the difference between recorder and inventory and rules, packs, and aggregators in this service. |
| 2 | Work through [Report bucket compliance](#report-bucket-compliance). | Explain which source answers who changed a bucket, what its recorded state was, and whether a rule found it compliant. |
| 3 | Review the troubleshooting evidence and the change decision. | Use the sample symptom, “A bucket never receives a rule result”, to choose the first check and explain how its result would change the next check. |

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html) for the supported workflow and the prerequisites.
- [Recorder and inventory](https://docs.aws.amazon.com/config/latest/developerguide/config-concepts.html) before sketching the worked design.
- [Troubleshooting reference](https://docs.aws.amazon.com/config/latest/developerguide/evaluate-config_view-rules.html) when reviewing the fictional symptom.
