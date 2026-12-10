# Amazon CodeGuru

[Machine Learning & Artificial Intelligence](README.md) · [AWS CodeBuild](../developer-tools/aws-codebuild.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

The CodeGuru product family includes code quality review and runtime performance profiling. The Profiler and Reviewer workflows have separate service lifecycles. Interpret code review findings and measured runtime profiles during a defensive engineering review. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [CodeGuru documentation](https://docs.aws.amazon.com/codeguru/) | Find the official Reviewer and Profiler guides. |
| [Profiler FAQ](https://aws.amazon.com/codeguru/profiler/faqs/) | Review the purpose, supported runtimes, and behavior of Profiler. |
| [Profiler pricing](https://aws.amazon.com/codeguru/profiler/pricing/) | Review billing for application profiling. |
| [Profiler CLI reference](https://docs.aws.amazon.com/cli/latest/reference/codeguruprofiler/) | Review profiling groups and related operations. |
| [Profiler endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/codeguru-profiler.html) | Review limits and Region support for profiling. |
| [Getting started](https://docs.aws.amazon.com/codeguru/latest/profiler-ug/getting-started.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Profiler and flame graphs](https://docs.aws.amazon.com/codeguru/latest/profiler-ug/what-is-codeguru-profiler.html) | Trace a profiling group, sampled stack and deployment version. Compare equivalent traffic and runtime settings before acting on a change in CPU share. |
| [Reviewer availability and findings](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html) | AWS has closed Reviewer onboarding to new customers. Use findings from an existing workflow as review evidence alongside the relevant code and tests. Check each CodeGuru product's lifecycle independently. |

### Investigate a slower report worker

**Design exercise** using fictional inputs.

Two synthetic profile captures describe the same release canary workload. CPU share in the serialization path grows from 12% to 31%, and report p95 increases from 180 to 300 ms.

Check the capture window and sample counts, review what changed in the serialization path, and run a controlled benchmark with a fixed payload. Use review findings as separate evidence if available.

A profile reveals where CPU time accumulates. It may miss time spent waiting on dependencies. Correlate CPU samples with request duration and downstream latency.

The benchmark identifies repeated serialization in the slower build as the hypothesis to test. If the profile change disappears under equal inputs, widen the investigation to workload mix or dependency wait.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Profiling view is sparse | Confirm agent setup, profiling group, permissions and comparison window, then verify the worker served comparable load. | [AWS guidance](https://docs.aws.amazon.com/codeguru/latest/profiler-ug/troubleshooting.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

Legacy Reviewer examples are useful for existing repositories. Check the published lifecycle and the current console if following a demonstration.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to Amazon CodeGuru](https://www.youtube.com/watch?v=oUeSW1STqKY) | Amazon Web Services | 2020-10 | Learn the historical division between review and profiling. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Improve the Quality of Your Java Code Using Amazon CodeGuru Reviewer](https://www.youtube.com/watch?v=m2w5UdBqZ7E) | Amazon Web Services | 2020-10 | Review a historical static review example for Java code. |
| [Improve your application efficiency using CodeGuru Profiler \| Amazon Web Services](https://www.youtube.com/watch?v=XKhkVwKDFcQ) | Amazon Web Services | 2021-08 | Interpret how Profiler identifies a slow or expensive code path. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Keep the profiling group and reporting permissions under review, and record the release identity and scenario used for each benchmark. | [CodeGuru Profiler profiling group](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-codeguruprofiler-profilinggroup.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform codeguruprofiler_profiling_group](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/codeguruprofiler_profiling_group) |
| AWS CLI and SDK | Inspect the request and response for `describe-profiling-group`. Compare service state and identifiers with those expected in the worked example. | [CLI describe-profiling-group](https://docs.aws.amazon.com/cli/latest/reference/codeguruprofiler/describe-profiling-group.html) · [Boto3 codeguruprofiler](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/codeguruprofiler.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CodeGuru Profiler profiling group](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-codeguruprofiler-profilinggroup.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Restrict profile access to engineering roles and avoid sensitive identifiers in observed code paths and reports. Assign an owner for alert follow-up and service lifecycle review. [Profiler FAQ](https://aws.amazon.com/codeguru/profiler/faqs/) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Tell static findings and runtime evidence apart. |
| 2 | Work through the example | Compare two equivalent capture windows. |
| 3 | Check operational evidence | Write one controlled benchmark before recommending a code change. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/codeguru/) for service boundaries and terminology.
- [Profiler and flame graphs](https://docs.aws.amazon.com/codeguru/latest/profiler-ug/what-is-codeguru-profiler.html) for the first design decision.
- [Reviewer availability and findings](https://docs.aws.amazon.com/codeguru/latest/reviewer-ug/codeguru-reviewer-availability-change.html) for a workflow or operating concern to review next.
