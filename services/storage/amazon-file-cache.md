# Amazon File Cache

[Storage](README.md) · [Amazon FSx](amazon-fsx.md) · [Amazon S3](amazon-s3.md) · [AWS Storage Gateway](aws-storage-gateway.md)

Amazon File Cache provides a temporary high-speed file cache for data stored in supported repositories. Learn to plan the cache's source of truth, first-read behavior, file eviction and output publication.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [File Cache User Guide](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/what-is.html) · [FAQ](https://aws.amazon.com/filecache/faqs/) · [Pricing](https://aws.amazon.com/filecache/pricing/)
- [Managing caches](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/managing-caches.html) · [FSx API CreateFileCache](https://docs.aws.amazon.com/fsx/latest/APIReference/API_CreateFileCache.html) · [FSx endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/fsxn.html) · [File Cache-specific quotas](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/limits.html)

## Topic-wise references

- **Cache and repositories.** Assign the durable source of truth to the appropriate data repository. Use supported data repository associations to map source data into the cache namespace. Document which files the job reads and where its durable outputs must land. [File Cache guide](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/what-is.html)
- **Cold and warm access.** A listed file can require loading before its bytes are available locally. A warm file avoids that fetch while cached. Model repeated access, available capacity and eviction rather than sizing from the entire repository. [Cache eviction](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/cache-eviction.html)
- **Keep output publication explicit.** Verify the documented data repository behavior for updates and export. Check data has reached the durable destination and reconcile a manifest before removing a cache. [Managing caches](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/managing-caches.html)

### Model reuse with a two-file cache

**Verification** Simulated.

- **Requirements.** Compare repeated accesses to three fictional input files over a small two-file cache.
- **Design.** Use equal-size files and least-recently-used eviction as a teaching model. Check the actual File Cache behavior in the eviction guide when adapting the design.
- **Trade-off.** A smaller cache suits bursts but can reload inputs when working sets change. Cache hits alone give no evidence of output durability.
- **Expected result.** The input sequence A, B, A, C, B has one hit and four repository fetches.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
from collections import OrderedDict

cache = OrderedDict()
hits = 0
accesses = ("A", "B", "A", "C", "B")
for name in accesses:
    if name in cache:
        hits += 1
        cache.move_to_end(name)
    else:
        cache[name] = None
        if len(cache) > 2:
            cache.popitem(last=False)
assert hits == 1 and list(cache) == ["C", "B"]
print(f"Hits: {hits}, fetches: {len(accesses) - hits}")
print("Final cache:", ", ".join(cache))
```

```text
Hits: 1, fetches: 4
Final cache: C, B
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| File is visible but first read is slow | Inspect repository association, file-loading behavior and source throughput. [File Cache guide](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/what-is.html) |
| Later runs repeatedly fetch inputs | Compare the working set, available capacity and eviction behavior. [Cache eviction](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/cache-eviction.html) |
| Outputs are missing from the source | Verify export configuration, permissions and successful durable publication before deleting the cache. [Managing caches](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/managing-caches.html) |

## Videos and training

- [Getting Started With Amazon File Cache](https://www.youtube.com/watch?v=6G4DapCmNG4) · Amazon Web Services. Trace initial cache and repository setup.
- [Lustre has gone mainstream - How Amazon File Cache works](https://www.youtube.com/watch?v=I1-Vxwgzlbk) · HPC Tech Shorts. See Lustre's role in the caching architecture.
- [AWS re:Invent 2022 - Accelerate compute workloads with Amazon File Cache (STG218)](https://www.youtube.com/watch?v=n4G8qmKS_-k) · AWS Events. Review launch-era workloads and data flow. Check current supported configurations.

Use the [cache eviction guide](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/cache-eviction.html) and [File Cache performance](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/performance.html) for behavior beyond the introductory walkthroughs.

## DevOps and infrastructure as code

- Track cache lifetime, network and association properties in the deployment record. Inspect the data repository configuration alongside the [CreateFileCache API](https://docs.aws.amazon.com/fsx/latest/APIReference/API_CreateFileCache.html).
- Include output manifest checks, job completion status and cleanup ownership in the workflow.

## Security and enterprise architecture

- Limit client and repository access independently. Scope credentials and protected datasets to the job, and separate durable copies from short-lived cache state.
- Monitor fetch delays and cache usage. Include cache capacity, lifetime and applicable repository transfer charges in cost planning. [Pricing](https://aws.amazon.com/filecache/pricing/)

## Study plan

1. Draw the repository, association, cache and client path from the [File Cache User Guide](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/what-is.html).
2. Run the [reuse model](#model-reuse-with-a-two-file-cache) with three slots and compare fetches.
3. Define how to prove outputs reached durable storage before cache cleanup.

## Start-here bookmarks

- [What is Amazon File Cache?](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/what-is.html) for architecture.
- [Cache eviction](https://docs.aws.amazon.com/fsx/latest/FileCacheGuide/cache-eviction.html) for capacity assumptions.
