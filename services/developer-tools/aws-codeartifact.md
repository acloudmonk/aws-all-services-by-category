# AWS CodeArtifact

[Developer Tools](README.md) · [AWS CodeBuild](aws-codebuild.md) · [AWS CodePipeline](aws-codepipeline.md)

AWS CodeArtifact hosts private packages and pulls dependencies from configured upstream repositories. Choose a repository and upstream policy, explain dependency provenance, and diagnose why a package resolve failed. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Official guide](https://docs.aws.amazon.com/codeartifact/latest/ug/welcome.html) | Review the current feature and setup model. |
| [Product and feature overview](https://aws.amazon.com/codeartifact/) | Check scope, prerequisites, and supported scenarios. |
| [Pricing](https://aws.amazon.com/codeartifact/pricing/) | Check billable use for the intended configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/codeartifact.html) | Review service limits and availability. |
| [Implementation reference](https://docs.aws.amazon.com/codeartifact/latest/APIReference/Welcome.html) | Review supported operations, command options, and properties. |
| [Getting-started walkthrough](https://docs.aws.amazon.com/codeartifact/latest/ug/get-set-up-for-codeartifact.html) | Read the setup or operation sequence using the fictional inputs. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Domains, repositories and upstreams](https://docs.aws.amazon.com/codeartifact/latest/ug/repos-upstream.html) | Group packages and access at the right boundary. Trace how a client resolves from its repository and configured upstreams. |
| [Package origin and authentication](https://docs.aws.amazon.com/codeartifact/latest/ug/package-origin-controls.html) | Review which origins may publish or provide versions for a package. Use supported scoped and temporary package-manager access. |

### Keep the checkout build on reviewed dependencies

**Design exercise** using fictional inputs.

The fictional build needs an internal package and a public dependency. It must create the same candidate from a locked dependency set.

Use an approved internal package repo and a controlled upstream. Pin expected versions and review origin controls so a protected internal name resolves from an allowed source.

An upstream cache improves reuse and needs explicit policy for new versions. A lockfile and recorded provenance make review and recovery repeatable.

Two builds resolve the same approved versions. An unexpected public version with an internal name fails the provenance check.

## Development and troubleshooting tools

| Symptom | First checks |
| --- | --- |
| Install is denied or package is missing | Check token lifetime, repository endpoint, permissions, format, retained version and upstream origin policy. Distinguish an auth error from a dependency resolution issue. [Reference](https://docs.aws.amazon.com/codeartifact/latest/ug/tokens-authentication.html) |

## Videos and training

Use public recordings as viewing material. Check the current official documentation for supported versions, behavior and interface details.

| Video | Creator | What to watch for |
| --- | --- | --- |
| [AWS Devops CodeArtifact Deep Dive \| Private Package Repository,Upstream Connections & Integration](https://www.youtube.com/watch?v=l0mYY2NUs08) | DheerajTechInsight | Repository and upstream patterns. |
| [Use CodeArtifact to manage private npm packages in your organization \| Amazon Web Services](https://www.youtube.com/watch?v=qZdX6cftED8) | Amazon Web Services | Publish and resolve private npm packages. |
| [Secure Access to External Package Repositories on AWS \| Amazon Web Services](https://www.youtube.com/watch?v=s_jMRs8yUQE) | Amazon Web Services | Controlled access to upstream package repositories. |

## DevOps and infrastructure as code

Review allowed publishers, upstreams and resource policies with the lockfile and package-promotion workflow. Keep package tokens out of configuration files. [CloudFormation CodeArtifact Repository](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-codeartifact-repository.html)

## Security and enterprise architecture

Separate approvers, package publishers and read-only builders. Review package retention, token scope and recovery of previous dependency sets. [CodeArtifact security](https://docs.aws.amazon.com/codeartifact/latest/ug/security.html)

## Study plan

| Session | Outcome |
| --- | --- |
| 1 | Trace an internal and public package through the allowed repositories. |
| 2 | Explain where lockfile and origin checks apply. |
| 3 | Diagnose an expired access token versus a missing version. |

## Start-here bookmarks

- [Official guide](https://docs.aws.amazon.com/codeartifact/latest/ug/welcome.html) for supported features and workflows.
- [Domains, repositories and upstreams](https://docs.aws.amazon.com/codeartifact/latest/ug/repos-upstream.html) before tracing the worked design.
- [Install is denied or package is missing](https://docs.aws.amazon.com/codeartifact/latest/ug/tokens-authentication.html) for the first diagnostic.
