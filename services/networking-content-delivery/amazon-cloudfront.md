# Amazon CloudFront

[Networking & Content Delivery](README.md) · [Amazon S3](../storage/amazon-s3.md) · [Amazon Route 53](amazon-route-53.md) · [Elastic Load Balancing](elastic-load-balancing.md) · [AWS Flat-Rate Plans](../cloud-financial-management/aws-flat-rate-plans.md)

CloudFront delivers content through edge locations and can cache selected responses near viewers. Learn to reason about cache identity, freshness, private origins and origin failures.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) · [FAQ](https://aws.amazon.com/cloudfront/faqs/) · [Pricing](https://aws.amazon.com/cloudfront/pricing/)
- [API reference](https://docs.aws.amazon.com/cloudfront/latest/APIReference/) · [CloudFront endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/cf_region.html) · [CloudFront service quotas](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-limits.html)
- [Create a distribution](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-web-creating-console.html) · [Flat-rate pricing plans](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html)

## Topic-wise references

- **Behaviors and origins.** CloudFront selects a cache behavior based on the request path and behavior order. Each behavior chooses an origin and policy set. Trace viewer HTTPS, behavior selection, cache lookup and an origin request on a miss. [Cache behavior settings](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)
- **Cache key, forwarding and freshness.** Include only values that materially change a cacheable response. Forward extra origin inputs using an origin request policy when those inputs do not change the cached response. Review TTL and origin cache controls together, especially for personalized responses. Prefer versioned assets when you control the name. [How cache and origin request policies work together](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-how-origin-request-policies-and-cache-policies-work-together.html)
- **Origin access and error handling.** Use Origin Access Control for supported private S3 bucket origins. Verify origin domain, TLS and authorization independently of viewer access. For origin groups, review the supported failover conditions and methods before treating them as a disaster recovery plan. [Restrict S3 access](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) · [Origin failover](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/high_availability_origin_failover.html)

### Compare two fictional cache keys

**Verification** Simulated.

- **Requirements.** A public catalog image varies by language. A campaign marker has no effect on the returned bytes.
- **Design.** Compare a key built from path, language and campaign with one built from path and language, using two language variants across four requests.
- **Trade-off.** Reducing key cardinality improves reuse only when the removed attributes have no effect on the response. This model omits TTL, eviction and distributed caches.
- **Expected result.** The full key gives no hits, while the scoped cache gives two hits and preserves the separation between languages.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
requests = [
    ("/catalog.png", "en", "one"),
    ("/catalog.png", "en", "two"),
    ("/catalog.png", "de", "one"),
    ("/catalog.png", "de", "two"),
]


def hit_count(key_length):
    stored = set()
    hits = 0
    for request in requests:
        key = request[:key_length]
        if key in stored:
            hits += 1
        stored.add(key)
    return hits


assert hit_count(3) == 0 and hit_count(2) == 2
print(f"Path, language, campaign: {hit_count(3)} hits")
print(f"Path and language: {hit_count(2)} hits")
```

```text
Path, language, campaign: 0 hits
Path and language: 2 hits
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| CloudFront returns 403 from a private S3 origin | Confirm which origin handled the path. Review OAC, bucket policies and key policy where applicable. [S3 origin access](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Hit ratio falls after a change | Compare cache keys, TTL, invalidations, behavior order and request distribution. [Cache policy behavior](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-how-origin-request-policies-and-cache-policies-work-together.html) |
| A 5xx appears only through the edge | Inspect origin connectivity, certificate and host configuration, and compare edge and origin access logs. [CloudFront troubleshooting](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/troubleshooting-response-errors.html) |

## Videos and training

### Foundations

- [Create an Amazon CloudFront Distribution and Website | Step-by-Step AWS CDN Tutorial for Beginners](https://www.youtube.com/watch?v=GUfAQUjA3a0) · Tiny Technical Tutorials. Follow an independent distribution and website setup.
- [AWS CloudFront Caching and Behaviors](https://www.youtube.com/watch?v=h2o3a2YhQa0) · Digital Cloud Training. Trace which request metadata reaches a behavior or cache key.
- [AWS re:Invent 2020: Improving website performance using Amazon CloudFront](https://www.youtube.com/watch?v=JUtM0hRoo8Q) · AWS Events. Compare website performance patterns with the current cache-policy documentation.

### Architecture and troubleshooting

- [AWS CloudFront Signed URLs Explained | Cache TTL, Signed Cookies & S3 Deep Dive](https://www.youtube.com/watch?v=rL3WLesgyus) · Ravi Kumar. Map viewer access and signed requests to the caching design.
- [How do I resolve the error "CloudFront wasn't able to connect to the origin"?](https://www.youtube.com/watch?v=VvQ0aZi59vQ) · Amazon Web Services. Identify the first evidence for an origin connection error.
- [How do I resolve the CloudFront error "No Access-Control-Allow-Origin header?](https://www.youtube.com/watch?v=8P9JvEURHO4) · Amazon Web Services. Inspect CORS policy and origin behavior for browser requests.
- [Amazon CloudFront Flat-Rate Pricing Plans](https://www.youtube.com/watch?v=MUlUUiAVzj0) · Amazon Web Services. Compare predictable bundle pricing with usage-based pricing.

## DevOps and infrastructure as code

- Version path behaviors, origin declarations, cache and header policies. Review path overlap and TTLs in the same change. [CloudFormation Distribution](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudfront-distribution.html)
- Deploy new immutable object paths before updating references. Verify edge and origin responses independently during a rollout and keep an explicit rollback path.

## Security and enterprise architecture

- Keep private origin access scoped to the distribution where possible. Apply appropriate viewer access and sensitive-cache handling. Set a retention policy for logs and minimize exposure of viewer identifiers. [Restrict S3 access](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- Compare cache savings with edge, origin and logging costs. Review requests, transfer, optional features and applicability of a flat-rate plan. [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)

## Study plan

1. Draw the request path for a cache hit and an origin miss using [behavior settings](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html).
2. Run the [cache-key comparison](#compare-two-fictional-cache-keys). Add a new response-varying field and decide whether it belongs in the key.
3. Sketch a rollout and rollback for versioned assets served from a private bucket.

## Start-here bookmarks

- [Cache and origin request policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-how-origin-request-policies-and-cache-policies-work-together.html) for edge behavior.
- [S3 origin access](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) for private serving.
- [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/) for cost model choices.
