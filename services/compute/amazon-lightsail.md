# Amazon Lightsail

[Compute](README.md) · [Amazon EC2](amazon-ec2.md)

Lightsail packages common application-hosting resources into simpler plans. Use a fictional small website to compare bundle convenience with the networking and scaling control available from individual AWS services. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Product overview](https://aws.amazon.com/lightsail/) · [User guide](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html) · [FAQ](https://aws.amazon.com/lightsail/faq/) | Start with the service model and current capabilities. |
| [Pricing and cost reference](https://aws.amazon.com/lightsail/pricing/) | Start with the bundle and its transfer allowance. Check extra resources such as snapshots, load balancers, databases, and charges beyond included usage. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/lightsail.html) | Check availability and relevant resource constraints before designing a workload. |
| [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/lightsail/) | Read parameter names and the API concepts behind common operations. |

## Topic-wise references

| Topic | What to know | Reference |
| --- | --- | --- |
| Instances and blueprints | A blueprint supplies an operating system or an application stack. A bundle sets the resources and included usage for the chosen plan. | [Lightsail concepts](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html) |
| Stable entry point | A static IP can keep a DNS target stable when an instance must be replaced or rebooted. Check the association and the instance firewall together. | [Lightsail documentation](https://docs.aws.amazon.com/lightsail/) |
| Recovery and growth | Plan snapshots and restores. If a site needs advanced VPC networking or a specialized instance family, review exporting eligible snapshots and moving to EC2. | [Lightsail FAQ](https://aws.amazon.com/lightsail/faq/) |

### Design example

For a small public site, sketch an instance blueprint, a static IP and DNS record, and a snapshot schedule. If recovery or scaling requires another instance, decide where state lives and how traffic switches over.

## Development and troubleshooting tools

For a site that works by IP and fails by name, compare the DNS record with the current static IP and check the listener and firewall. When restoring, verify the blueprint, OS, and architecture are supported. [Lightsail documentation](https://docs.aws.amazon.com/lightsail/)

## Videos and training

| Video | Creator | Focus |
| --- | --- | --- |
| [Introduction to Amazon Lightsail Tutorials](https://www.youtube.com/watch?v=AESGb6Juulw) | Amazon Web Services | Entry point for the product's guided learning series. |
| [AWS Lightsail getting started](https://www.youtube.com/watch?v=HycwRoU6lwk) | Doug's Coding Corner | Independent walkthrough of selecting and launching a small server. |

## DevOps and infrastructure as code

Review the blueprint, bundle, and networking properties and decide which site settings should live outside the instance definition. [CloudFormation Lightsail instance](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-lightsail-instance.html)

## Security and enterprise architecture

Limit exposed ports to the application's needs. Keep the OS and site software patched, allocate backups independently of DNS, and write down who owns the domain and its certificates. [Lightsail User Guide](https://docs.aws.amazon.com/lightsail/)

## Study plan

1. Choose a bundle and compare its limits with the site's expected traffic.
2. Trace name resolution, the static IP, and public firewall rules.
3. Describe how to restore service from a snapshot or move the site to EC2.

## Start-here bookmarks

- [User guide](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html) · [FAQ](https://aws.amazon.com/lightsail/faq/)
- [Lightsail concepts](https://docs.aws.amazon.com/lightsail/latest/userguide/what-is-amazon-lightsail.html) · [Pricing and cost reference](https://aws.amazon.com/lightsail/pricing/)
