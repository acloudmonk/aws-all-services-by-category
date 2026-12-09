# AWS Cloud Map

[Networking & Content Delivery](README.md) · [Amazon Route 53](amazon-route-53.md) · [Amazon ECS](../containers/amazon-ecs.md) · [Amazon VPC](amazon-vpc.md)

AWS Cloud Map is a registry for locating service instances by name and attributes. Learn to choose a namespace and discovery mechanism, evaluate client caching and respond safely when a deployment removes an instance.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer Guide](https://docs.aws.amazon.com/cloud-map/latest/dg/what-is-cloud-map.html) · [FAQ](https://aws.amazon.com/cloud-map/faqs/) · [Pricing](https://aws.amazon.com/cloud-map/pricing/) | Understand namespaces, registrations, discovery choices and pricing dimensions. |
| [Services and discovery settings](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-services.html) · [DiscoverInstances API](https://docs.aws.amazon.com/cloud-map/latest/api/API_DiscoverInstances.html) · [Quotas](https://docs.aws.amazon.com/cloud-map/latest/dg/cloud-map-limits.html) · [Endpoints](https://docs.aws.amazon.com/general/latest/gr/cloud_map.html) | Find service and discovery operations and check quota or endpoint constraints for the intended deployment. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Namespace, service and instance | The namespace defines the discovery domain. A service controls discovery configuration. Instance registrations hold endpoint information and optional attributes. Decide who creates and removes registrations when running tasks change. | [Cloud Map services](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-services.html) |
| DNS or API | DNS-based discovery provides records clients can resolve in the namespace's context. API discovery can filter by instance attributes and health status. A client with cached discovery data can observe an older instance after its registration changes. Check the service's health configuration and the client's retry behavior. | [DiscoverInstances](https://docs.aws.amazon.com/cloud-map/latest/api/API_DiscoverInstances.html) |
| Integration choices | ECS service discovery can maintain registrations for tasks. ECS Service Connect has additional traffic-handling components that use Cloud Map for naming. Document how the consuming workload expects to discover endpoints and where load balancing or retries occur. | [Amazon ECS service discovery](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-discovery.html) |

### Filter fictional instances during a rollout

**Verification** Simulated.

- **Requirements.** Read-only clients in release ring blue should discover only healthy blue instances.
- **Design.** Filter synthetic registry results by release ring and health. Repeat after withdrawing a registration. This local selection illustrates client expectations and has no registry or DNS timeout model.
- **Trade-off.** Filtering gives control over rollout rings, while stale client caches and failed connections still require retry and refresh behavior.
- **Expected result.** Blue discovers node A before withdrawal and has no healthy result afterward. The green result remains available for its own clients.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
registry = {
    "node-a": ("blue", True),
    "node-b": ("blue", False),
    "node-c": ("green", True),
}


def discover(ring):
    return [name for name, (release, healthy) in registry.items()
            if release == ring and healthy]


before = discover("blue")
del registry["node-a"]
after = discover("blue")
assert before == ["node-a"] and after == [] and discover("green") == ["node-c"]
print("Blue before withdrawal:", ", ".join(before))
print("Blue after withdrawal:", ", ".join(after) or "no healthy instances")
print("Green:", ", ".join(discover("green")))
```

```text
Blue before withdrawal: node-a
Blue after withdrawal: no healthy instances
Green: node-c
```

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Name resolves in one VPC only | Check namespace type, private zone association and VPC DNS settings before inspecting the registered port. | [Cloud Map services](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-services.html) |
| API discovery returns no instance | Confirm Region, namespace, service, filters and requested health behavior. | [DiscoverInstances](https://docs.aws.amazon.com/cloud-map/latest/api/API_DiscoverInstances.html) |
| A client calls an old target | Compare registry state with client timestamps and DNS or application cache TTL. Verify deregistration and graceful draining. | [ECS service discovery](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-discovery.html) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Tutorials - Service Discovery using  Amazon Cloud Map](https://www.youtube.com/watch?v=xO08vlkJI7g) | AWS Tutorials | 2020-08 | Follow an independent walkthrough of basic registration and discovery. |
| [AWS ECS Service Discovery & Networking For Cloud & DevOps](https://www.youtube.com/watch?v=ZIiZof-TXQg) | DheerajTechInsight | 2026-07 | Trace Cloud Map naming within an ECS deployment. |
| [Amazon ECS: ECS Service Connect \| Amazon Web Services](https://www.youtube.com/watch?v=bcjqcv9zLwU) | Amazon Web Services | 2023-12 | Study Service Connect as a related client and traffic path. |

Use the [DiscoverInstances API](https://docs.aws.amazon.com/cloud-map/latest/api/API_DiscoverInstances.html) for request-level attributes and health semantics beyond the videos.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review discovery type, DNS records and custom health checks. Keep runtime registrations under the deployment controller. | [CloudFormation Cloud Map Service](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-servicediscovery-service.html) |
| Terraform AWS provider | Inspect namespace, DNS TTL, health configuration and the effects of replacing a service. | [Terraform service_discovery_service](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/service_discovery_service) |
| AWS CLI and SDK | Use discovery results to check attributes, health and the returned endpoints for a known namespace and service. Compare empty results with the desired registrations. | [CLI discover-instances](https://docs.aws.amazon.com/cli/latest/reference/servicediscovery/discover-instances.html) · [Boto3 servicediscovery](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/servicediscovery.html) |
| CI/CD or operational review | Use fabricated registration events to review version attributes, health, cache expiry and behavior when no endpoint is returned. | [Registering Cloud Map instances](https://docs.aws.amazon.com/cloud-map/latest/dg/registering-instances.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Namespace ownership and discovery access | Keep registry-write access with deployers or service controllers. Use private discovery scope when intended, and protect the discovered applications through their own network and identity controls. [Cloud Map services](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-services.html) |
| Availability, health and discovery cost | Assign ownership of namespace, health checks, endpoint rotation and cache behavior. Keep resource metadata out of broadly accessible logs and registries. |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Compare a DNS namespace with API discovery using the [service guide](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-services.html). | Explain what a DNS result exposes and when the caller needs API-side attribute filters. |
| 2 | Run the [rollout filter](#filter-fictional-instances-during-a-rollout). | Write a policy for a client that receives no endpoints. |
| 3 | Explain what changes when ECS Service Connect also handles the traffic path. | Identify which parts of discovery and connectivity are owned by the application and which are handled by Service Connect. |

## Start-here bookmarks

- [Cloud Map services](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-services.html) for discovery configuration.
- [DiscoverInstances](https://docs.aws.amazon.com/cloud-map/latest/api/API_DiscoverInstances.html) for attributes and health.
- [ECS service discovery](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-discovery.html) for integration.
