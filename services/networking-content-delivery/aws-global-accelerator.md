# AWS Global Accelerator

[Networking & Content Delivery](README.md) · [Amazon CloudFront](amazon-cloudfront.md) · [Amazon Route 53](amazon-route-53.md) · [Elastic Load Balancing](elastic-load-balancing.md)

AWS Global Accelerator provides static entry points and routes traffic over the AWS global network. Learn to evaluate standard accelerator routing, distinguish regional traffic dials from endpoint weights and verify endpoint health during a shift.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Developer Guide](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-how-it-works.html) · [FAQ](https://aws.amazon.com/global-accelerator/faqs/) · [Pricing](https://aws.amazon.com/global-accelerator/pricing/) | Understand the static entry point, endpoint health and the charges for acceleration. |
| [Components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html) · [API reference](https://docs.aws.amazon.com/global-accelerator/latest/api/Welcome.html) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/global_accelerator.html) | Find listener, endpoint-group and endpoint operations plus the constraints for the deployment. |
| [Traffic management design examples](https://aws.amazon.com/blogs/networking-and-content-delivery/traffic-management-with-aws-global-accelerator/) | Review traffic dial and weight examples before designing Regional rollouts. |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Entry points and endpoints | A standard accelerator exposes static addresses. Listeners define accepted protocols and ports, endpoint groups represent Regions, and supported endpoints handle the traffic. Global Accelerator can help when targets need static entry IPs or TCP/UDP acceleration. CloudFront serves edge HTTP content and can cache responses. | [Components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html) · [CloudFront](amazon-cloudfront.md) |
| Traffic dials and endpoint weights | A traffic dial adjusts the share of traffic that would otherwise be directed to its endpoint group. A weight changes distribution among endpoints in a group. Actual placement also depends on routing proximity, health and existing flows. | [Traffic dials](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-traffic-dial.html) |
| Standard and custom routing | Standard acceleration selects supported endpoints with health-aware behavior. Custom routing uses deterministic listener port mappings to specific destinations for applicable applications. Review health and mapping responsibilities for the selected mode. | [How Global Accelerator works](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-how-it-works.html) |

### Plan a regional traffic shift behind static addresses

**Verification** Design exercise.

- **Requirements.** A fictional service uses fixed public allowlisted addresses and two Regions. Region A normally receives most new connections. Region B is healthy and proven to carry the total peak.
- **Design.** Use a standard accelerator with a Region B endpoint group. Use a planned dial change to drain Region A for maintenance, and inspect connection and request metrics on both groups before starting work.
- **Trade-off.** Clients keep the same entry addresses. Long-lived connections can require application-level draining. Regional capacity and application state still need validation.
- **Expected result.** Fresh test connections reach Region B under the planned configuration. Historical connections are evaluated separately before maintenance.

| Check | Expected evidence |
| --- | --- |
| Preflight | Region B healthy and provisioned for peak |
| Shift | New Region A traffic drops and Region B traffic grows with the same entry addresses |
| Restore | Reintroduce Region A gradually and verify health, traffic and application responses |

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A healthy endpoint receives little traffic | Check listener, region group dial, endpoint weight and locality. Compare fresh connections from known regions. | [Traffic dials](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-traffic-dial.html) |
| Requests fail at only one endpoint | Check endpoint type, health evidence, backend security groups and the application's client-IP assumptions. | [Components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html) |
| Traffic stays in a Region after a change | Distinguish established flows from new connections and validate actual endpoints. | [Traffic management](https://aws.amazon.com/blogs/networking-and-content-delivery/traffic-management-with-aws-global-accelerator/) |

## Videos and training

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [What is AWS Global Accelerator? How it works and when to use it](https://www.youtube.com/watch?v=K-zh-SKfjLA) | Digital Cloud Training | 2026-02 | Compare routing acceleration with HTTP content delivery. |
| [AWS New York Summit 2019: Introduction to AWS Global Accelerator (SVC212)](https://www.youtube.com/watch?v=L-mmnEbiTmc) | Amazon Web Services | 2019-07 | Study the launch-era endpoint and routing model with current product docs. |
| [AWS re:Invent 2023 - Improve web application performance using AWS Global Accelerator (NET327)](https://www.youtube.com/watch?v=ecNDlRNWW3w) | AWS Events | 2023-11 | Review performance and availability design for a multi-Region application. |
| [AWS Global Accelerator - Improve Global Application Availability and Performance for Your Traffic](https://www.youtube.com/watch?v=Docl4julOQw) | Amazon Web Services | 2020-08 | Connect the static-address model with endpoint selection and operational use. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review the endpoint group Region, health parameters and traffic dial with the backend owner. | [CloudFormation EndpointGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-globalaccelerator-endpointgroup.html) |
| Terraform AWS provider | Compare configured endpoint weights, health settings and Regional traffic dials. | [Terraform globalaccelerator_endpoint_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/globalaccelerator_endpoint_group) |
| AWS CLI and SDK | Read endpoint groups, weights, health and traffic dials. Compare the observed group Region and backend health with the delivery plan. | [CLI describe-endpoint-group](https://docs.aws.amazon.com/cli/latest/reference/globalaccelerator/describe-endpoint-group.html) · [Boto3 globalaccelerator](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/globalaccelerator.html) |
| CI/CD or operational review | Review representative new and in-flight flows separately. Define the endpoint health and Regional error observations for promotion and rollback. | [AWS Global Accelerator traffic management](https://aws.amazon.com/blogs/networking-and-content-delivery/traffic-management-with-aws-global-accelerator/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Endpoint and routing ownership | Restrict accelerator configuration to platform operators, and preserve application and network-layer authentication controls on endpoints. Verify which mode and endpoint types support client IP preservation. [How it works](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-how-it-works.html) |
| Failover evidence and cost | Compare hourly accelerator and transfer premiums with the need for static addresses, routing control and cross-Region capacity. [Pricing](https://aws.amazon.com/global-accelerator/pricing/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Trace a connection through the accelerator, listener, endpoint group and endpoint. | Identify where the traffic dial and endpoint health affect the connection path. |
| 2 | Use the [regional shift design](#plan-a-regional-traffic-shift-behind-static-addresses). | To describe new-flow and existing-flow observations. |
| 3 | Explain how a traffic dial differs from endpoint weight and how both differ from DNS changes. | Choose the control to change for a region, an endpoint within that region or a DNS mapping. |

## Start-here bookmarks

- [Global Accelerator components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html) for service structure.
- [Traffic dials](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-traffic-dial.html) for routing changes.
