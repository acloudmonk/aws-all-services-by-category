# Amazon Route 53

[Networking & Content Delivery](README.md) · [Amazon VPC](amazon-vpc.md) · [Amazon CloudFront](amazon-cloudfront.md) · [Amazon Application Recovery Controller](amazon-application-recovery-controller.md)

Route 53 provides authoritative DNS, domain registration, health-aware routing and DNS Resolver capabilities. Learn to distinguish delegation and recursion, choose record and routing policies, and reason about caches during migrations.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) · [FAQ](https://aws.amazon.com/route53/faqs/) · [Pricing](https://aws.amazon.com/route53/pricing/) | Review hosted zones, authoritative DNS and the pricing model before choosing a DNS design. |
| [API reference](https://docs.aws.amazon.com/Route53/latest/APIReference/) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/r53.html) · [Detailed service quotas](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DNSLimitations.html) | Look up record operations and limits for hosted zones, health checks and other resources. |
| [Getting started with Route 53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/getting-started.html) · [Route 53 Resolver CLI](https://docs.aws.amazon.com/cli/latest/reference/route53resolver/) | Follow the first hosted-zone setup and find Resolver administration operations for private and hybrid DNS. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Authority and delegation | A public hosted zone answers authoritative queries when the parent delegates to its name servers. Private hosted zones are visible according to VPC association and resolver context. Compare parent delegation, zone records and the recursive client view. An eligible alias can represent an AWS target at the zone apex. | [Route 53 guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) · [Alias versus CNAME](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-choosing-alias-non-alias.html) |
| Routing policy | Choose simple, weighted, latency or failover routing for the intended outcome. Health checks influence authoritative responses for configured records, while resolvers and clients can retain previous answers. Use traffic data and observed DNS state together during recovery. | [Routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) |
| Hybrid resolution and security | Resolver inbound endpoints support DNS queries into a VPC resolver. Outbound endpoints and forwarding rules send selected domains to another resolver. Review private zone overlap, forwarding loops, and separate DNSSEC signing from resolver validation. | [Route 53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html) · [DNSSEC signing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec.html) |

### Trace a cached answer through a cutover

**Verification** Simulated.

- **Requirements.** A public service changes origin at minute 1. Resolver A cached the old answer at minute 0 with a five-minute TTL. Resolver B first queries at minute 2.
- **Design.** Model a resolver using its stored answer before expiry and querying the current authoritative target afterward. Compare the two views during the cutover.
- **Trade-off.** Lower TTLs shorten normal cache retention but increase query volume. Existing cached answers keep their original TTL until the resolver refreshes.
- **Expected result.** A sees the old target at minute 2. B sees the new target at minute 2. A refreshes at minute 5.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
ttl_minutes = 5
cutover_minute = 1
cache = {}


def resolve(resolver, minute):
    cached = cache.get(resolver)
    if cached and minute < cached[1]:
        return cached[0]
    target = "old" if minute < cutover_minute else "new"
    cache[resolver] = (target, minute + ttl_minutes)
    return target


assert resolve("A", 0) == "old"
observations = [(name, minute, resolve(name, minute)) for name, minute in [
    ("A", 2), ("B", 2), ("A", 5),
]]
assert [target for _, _, target in observations] == ["old", "new", "new"]
for name, minute, target in observations:
    print(f"Resolver {name} at minute {minute}: {target}")
```

```text
Resolver A at minute 2: old
Resolver B at minute 2: new
Resolver A at minute 5: new
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| An edited record appears unchanged | Check the delegated zone and compare authoritative versus recursive answers and remaining TTL. | [Route 53 guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html) |
| Private names fail from one site | Check the VPC association, forwarding rule, resolver path, and response code. | [Route 53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html) |
| Failover behavior differs by client | Inspect record health and policy before checking cached DNS answers from each affected network. | [Routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Route 53 Explained: DNS, Hosted Zones, Routing Policies, Health Checks, and the Resolver](https://www.youtube.com/watch?v=vop7OlYw5Wc) | Kandi Brian | 2026-11 | Build a map of DNS, hosted zones, health checks and Resolver. |
| [Route 53 Routing Policy #2 — Failover Routing](https://www.youtube.com/watch?v=_z_zIDJArlU) | vCloudBitsBytes | 2026-05 | Watch a practical example of primary and secondary record selection. |

### Architecture and troubleshooting

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Route 53 Resolver Endpoints Explained: Hybrid DNS for AWS + On-Prem (Part 1)](https://www.youtube.com/watch?v=P159VMSR694) | CloudDeepDive | 2021-08 | Draw the inbound and outbound paths for hybrid resolution. |
| [Route 53 Resolver Endpoints Demo: Inbound + Outbound Hybrid DNS (Part 2)](https://www.youtube.com/watch?v=oddzx0JiukQ) | CloudDeepDive | 2021-08 | Compare the working hybrid design with resolver and forwarding evidence. |
| [Amazon Route 53 Profiles \| Amazon Web Services](https://www.youtube.com/watch?v=JhdXcdxMwYc) | Amazon Web Services | 2024-05 | Review centrally managed DNS configuration across VPCs. |
| [Secure Global DNS resolution: Introducing Route 53 Global Resolver](https://www.youtube.com/watch?v=HscizY_KU98) | AWS Events | 2026-02 | Review the additional Global Resolver scope separately from VPC Resolver endpoints. |
| [Amazon Route 53 Resolver Query Logging: VPC DNS Logs, Format, Destinations & Terraform Lab](https://www.youtube.com/watch?v=T_7W1U4LHVo) | Network Technician | 2026-11 | Follow a Terraform walkthrough for Resolver query logging. Identify the logged query fields, associated VPC and chosen destination. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the record type, set identifier, health check and alias destination. Check whether a change replaces the record. | [CloudFormation RecordSet](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-route53-recordset.html) |
| Terraform AWS provider | Inspect zone ownership, routing configuration and TTL where applicable. Identify who approves a change in delegation. | [Terraform route53_record](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_record) |
| AWS CLI and SDK | Use get-change to check authoritative propagation status and list-resource-record-sets to confirm zone contents. Include independent recursive lookups when assessing cached answers. | [CLI get-change](https://docs.aws.amazon.com/cli/latest/reference/route53/get-change.html) · [Boto3 route53](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/route53.html) · [CLI list-resource-record-sets](https://docs.aws.amazon.com/cli/latest/reference/route53/list-resource-record-sets.html) · [CLI list-resolver-endpoints](https://docs.aws.amazon.com/cli/latest/reference/route53resolver/list-resolver-endpoints.html) |
| CI/CD or operational review | Use fictional authoritative and cached answers to check the cutover schedule. Review the new target before approval, record TTLs, and verify recursive observations during rollback. | [Route 53 DNS query test](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-test.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Hosted zone ownership and signing | Separate registrar control, hosted-zone editing and Resolver administration. Protect DNSSEC key ownership and coordinate parent DS changes before retiring signing keys. [DNSSEC signing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec.html) |
| TTL, recovery and hybrid DNS | Keep forwarding rules scoped to intended namespaces. Evaluate hosted zones, queries, checks and Resolver costs for the actual topology. [Route 53 pricing](https://aws.amazon.com/route53/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Identify the registrar, delegated hosted zone and recursive resolver for a fictional domain. | Draw how a client reaches the authoritative service and show where the cached answer can outlive a change. |
| 2 | Run the [cutover simulation](#trace-a-cached-answer-through-a-cutover). | Change the old TTL and predict the next observed refresh. |
| 3 | Compare weighted and failover routing for a release versus a disruption. [Routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) | Explain how weighted records and health-based failover support different changes. |

## Start-here bookmarks

- [Routing policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html) for record behavior.
- [Route 53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html) for hybrid DNS.
- [DNSSEC signing](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec.html) for signing and delegation.
