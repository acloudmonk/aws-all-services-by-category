# AWS Global Accelerator

[Networking & Content Delivery](README.md) · [Amazon CloudFront](amazon-cloudfront.md) · [Amazon Route 53](amazon-route-53.md) · [Elastic Load Balancing](elastic-load-balancing.md)

AWS Global Accelerator provides static entry points and routes traffic over the AWS global network. Learn to evaluate standard accelerator routing, distinguish regional traffic dials from endpoint weights and verify endpoint health during a shift.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Developer Guide](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-how-it-works.html) · [FAQ](https://aws.amazon.com/global-accelerator/faqs/) · [Pricing](https://aws.amazon.com/global-accelerator/pricing/)
- [Components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html) · [API reference](https://docs.aws.amazon.com/global-accelerator/latest/api/Welcome.html) · [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/global_accelerator.html)
- [Traffic management design examples](https://aws.amazon.com/blogs/networking-and-content-delivery/traffic-management-with-aws-global-accelerator/)

## Topic-wise references

- **Entry points and endpoints.** A standard accelerator exposes static addresses. Listeners define accepted protocols and ports, endpoint groups represent Regions, and supported endpoints handle the traffic. Global Accelerator can help when targets need static entry IPs or TCP/UDP acceleration. CloudFront serves edge HTTP content and can cache responses. [Components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html) · [CloudFront](amazon-cloudfront.md)
- **Traffic dials and endpoint weights.** A traffic dial adjusts the share of traffic that would otherwise be directed to its endpoint group. A weight changes distribution among endpoints in a group. Actual placement also depends on routing proximity, health and existing flows. [Traffic dials](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-traffic-dial.html)
- **Standard and custom routing.** Standard acceleration selects supported endpoints with health-aware behavior. Custom routing uses deterministic listener port mappings to specific destinations for applicable applications. Review health and mapping responsibilities for the selected mode. [How Global Accelerator works](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-how-it-works.html)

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

| Symptom | Evidence to inspect |
| --- | --- |
| A healthy endpoint receives little traffic | Check listener, region group dial, endpoint weight and locality. Compare fresh connections from known regions. [Traffic dials](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-traffic-dial.html) |
| Requests fail at only one endpoint | Check endpoint type, health evidence, backend security groups and the application's client-IP assumptions. [Components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html) |
| Traffic stays in a Region after a change | Distinguish established flows from new connections and validate actual endpoints. [Traffic management](https://aws.amazon.com/blogs/networking-and-content-delivery/traffic-management-with-aws-global-accelerator/) |

## Videos and training

- [What is AWS Global Accelerator? How it works and when to use it](https://www.youtube.com/watch?v=K-zh-SKfjLA) · Digital Cloud Training. Compare routing acceleration with HTTP content delivery.
- [AWS New York Summit 2019: Introduction to AWS Global Accelerator (SVC212)](https://www.youtube.com/watch?v=L-mmnEbiTmc) · Amazon Web Services. Study the launch-era endpoint and routing model with current product docs.
- [AWS re:Invent 2023 - Improve web application performance using AWS Global Accelerator (NET327)](https://www.youtube.com/watch?v=ecNDlRNWW3w) · AWS Events. Review performance and availability design for a multi-Region application.
- [AWS Global Accelerator - Improve Global Application Availability and Performance for Your Traffic](https://www.youtube.com/watch?v=Docl4julOQw) · Amazon Web Services. Connect the static-address model with endpoint selection and operational use.

## DevOps and infrastructure as code

- Version listeners, endpoint groups and dials together. Use a staged change with endpoint readback before and after maintenance. [CloudFormation EndpointGroup](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-globalaccelerator-endpointgroup.html)
- Alarm on endpoint health and regional request rates, and correlate accelerated traffic with backend metrics and logs.

## Security and enterprise architecture

- Restrict accelerator configuration to platform operators, and preserve application and network-layer authentication controls on endpoints. Verify which mode and endpoint types support client IP preservation. [How it works](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-how-it-works.html)
- Compare hourly accelerator and transfer premiums with the need for static addresses, routing control and cross-Region capacity. [Pricing](https://aws.amazon.com/global-accelerator/pricing/)

## Study plan

1. Trace a connection through the accelerator, listener, endpoint group and endpoint.
2. Use the [regional shift design](#plan-a-regional-traffic-shift-behind-static-addresses) to describe new-flow and existing-flow observations.
3. Explain how a traffic dial differs from endpoint weight and how both differ from DNS changes.

## Start-here bookmarks

- [Global Accelerator components](https://docs.aws.amazon.com/global-accelerator/latest/dg/introduction-components.html) for service structure.
- [Traffic dials](https://docs.aws.amazon.com/global-accelerator/latest/dg/about-endpoint-groups-traffic-dial.html) for routing changes.
