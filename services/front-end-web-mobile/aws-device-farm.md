# AWS Device Farm

[Front-End Web & Mobile](README.md) · [AWS Amplify](aws-amplify.md) · [Amazon Silk](amazon-silk.md) · [AWS CodePipeline](../developer-tools/aws-codepipeline.md)

AWS Device Farm provides remote access to supported real mobile devices, automated mobile testing, and desktop browser testing. Learn to select a test mode and practical device matrix, use comparable artifacts, and tell an application failure from a test environment or fixture failure. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [Device Farm overview](https://aws.amazon.com/device-farm/) · [Mobile Developer Guide](https://docs.aws.amazon.com/devicefarm/latest/developerguide/welcome.html) · [FAQ](https://aws.amazon.com/device-farm/faqs/) | Compare test modes, supported devices and test packaging. |
| [Desktop browser testing](https://docs.aws.amazon.com/devicefarm/latest/testgrid/what-is-testgrid.html) · [Supported desktop capabilities](https://docs.aws.amazon.com/devicefarm/latest/testgrid/techref-support.html) | Check the current desktop browser and platform combinations before designing a WebDriver matrix. |
| [Getting started](https://docs.aws.amazon.com/devicefarm/latest/developerguide/getting-started.html) · [API reference](https://docs.aws.amazon.com/devicefarm/latest/APIReference/) | Read how projects, runs, uploads, device pools, and results relate. |
| [Pricing](https://aws.amazon.com/device-farm/pricing/) · [Limits](https://docs.aws.amazon.com/devicefarm/latest/developerguide/limits.html) | Check usage, capacity, concurrency and retention assumptions for the test plan. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Mobile device support](https://docs.aws.amazon.com/devicefarm/latest/developerguide/devices.html) · [Test types](https://docs.aws.amazon.com/devicefarm/latest/developerguide/test-types.html) | Choose devices and a supported framework matching the app or mobile browser flow. Select based on actual user coverage and likely failures. |
| [Remote access](https://docs.aws.amazon.com/devicefarm/latest/developerguide/remote-access.html) | Use an authorized manual session to investigate an interaction or device-specific problem. Record device model, OS, app revision and reproducible steps in the test result. |
| [Desktop browser testing](https://docs.aws.amazon.com/devicefarm/latest/testgrid/techref-support.html) | Review supported combinations for the desktop application. Treat desktop browsing, touchscreen workflows and device-specific input as separate test cases when they affect behavior. |
| [Runs and results](https://docs.aws.amazon.com/devicefarm/latest/developerguide/test-runs.html) · [Artifacts](https://docs.aws.amazon.com/devicefarm/latest/developerguide/artifacts.html) | Bind a run to the application and test artifact revisions. Use logs, screenshots and reports to locate failures and identify evidence that might contain sensitive data. |

### Design an order-status test matrix

**Design exercise** using fictional inputs.

The Amplify checkout frontend needs coverage for a successful sign-in, a denied order, and reconnect after missed status events. The team wants a small release matrix with readable evidence. All results below are mock observations.

| Test path | Environment to select | Acceptance evidence |
| --- | --- | --- |
| Sign in and open an owned order | One supported desktop browser and one representative mobile configuration | Visible focus, a correctly labeled status, and the agreed synthetic order ID. |
| Try to open an unrelated order | One representative browser per affected app surface | The expected access state and an empty private status payload in the fixture. |
| Restore connection after v2 arrives | Supported mobile browser or app configuration, plus one desktop baseline | A fresh authorized query displays `FULFILLED` v2. A subsequent v1 replay leaves v2 visible. |
| Investigate a mobile-only issue | Manual session on a matching available device, with the same build | Reproduction steps, OS and browser or app version, and a redacted screenshot or trace. |

A small repeatable matrix helps isolate regressions on the chosen combinations. Add more coverage according to customer usage, risk and failure evidence. Confirm availability before selecting device models. Define a local fixture for target devices or input modes outside the documented inventory. [Mobile web app test guidance](https://docs.aws.amazon.com/devicefarm/latest/developerguide/test-types-web-app-tests.html) · [Desktop capability matrix](https://docs.aws.amazon.com/devicefarm/latest/testgrid/techref-support.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Run fails before the first assertion | Check app and test upload status, compatible framework and versions, test package structure, and setup logs. Distinguish a test harness failure from behavior in the app. | [Viewing test reports](https://docs.aws.amazon.com/devicefarm/latest/developerguide/how-to-use-reports.html) |
| Only one device shows a reconnect failure | Compare revision, OS, network fixture, all session timestamps, and the test's wait condition. Inspect client errors and screenshots around the first behavioral divergence. | [Device Farm artifacts](https://docs.aws.amazon.com/devicefarm/latest/developerguide/artifacts.html) |
| Test results appear to refer to a different release | Verify the run's application and test upload references and compare them with the approved build revision. Use the same fixture inputs when repeating the run. | [Device Farm runs](https://docs.aws.amazon.com/devicefarm/latest/developerguide/test-runs.html) |

## Videos and training

Use these recordings as viewing material. Consult the current documentation for supported versions, configuration and availability.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Introduction to AWS Device Farm \| Amazon Web Services](https://www.youtube.com/watch?v=UiJo_PEZkD4) | Amazon Web Services | 2021-10 | Official test mode and mobile device orientation. |
| [Getting Started with AWS Device Farm](https://www.youtube.com/watch?v=ZWAUAerFB6s) | Amazon Web Services | 2016-09 | Inspect the project, device pool, and test workflow. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Appium Comprehensive Walkthrough: Local Setup through AWS Device Farm Setup - Client Demo](https://www.youtube.com/watch?v=QNUa2V4aB3w) | Jeremy Callahan | 2024-09 | Follow an Appium framework from local setup to a Device Farm test case. |
| [How to use AWS Device Farm for testing a mobile application?](https://www.youtube.com/watch?v=iv6wwtOsT_M) | Cloud Guru | 2024-10 | Independent mobile app test workflow and interpretation of the run outcome. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2024 - Optimizing the world's top apps: How Meta tests using AWS Device Farm (FWM204)](https://www.youtube.com/watch?v=oOBKnkE8w0Y) | AWS Events | 2024-12 | See how a larger team chooses tests, devices and evidence for releases. |
| [AWS re:Invent 2023 - Running AWS Device Farm tests from Amazon CodeCatalyst (FWM208)](https://www.youtube.com/watch?v=BqlekBinWuA) | AWS Events | 2023-11 | Historical CodeCatalyst integration and automated test gating. Review current pipeline and tool availability. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Service API or SDK | Keep application and test package versions reproducible, review the target device pool or desktop capability selection, and record expected artifact names and test results. Use a release gate that identifies the application revision and fixture set. Keep remote test access and authorization separate from the package used for release. | [Device Farm API operations](https://docs.aws.amazon.com/devicefarm/latest/APIReference/) · [Test specification](https://docs.aws.amazon.com/devicefarm/latest/developerguide/custom-test-environments.html) |
| AWS CloudFormation | Review the resource properties and update behavior before applying a change. Compare them with the approved device farm design. | [CloudFormation resource](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-devicefarm-project.html) |
| Terraform AWS provider | Review the resource arguments, state and documented update behavior alongside the guide’s design requirements. | [Terraform devicefarm_project](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/devicefarm_project) |
| AWS CLI and SDK | Inspect the request and response for `get-project`. Compare service state and identifiers with those expected in the worked example. | [CLI get-project](https://docs.aws.amazon.com/cli/latest/reference/devicefarm/get-project.html) · [Boto3 devicefarm](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/devicefarm.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Device Farm API operations](https://docs.aws.amazon.com/devicefarm/latest/APIReference/) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Assign owners for test data, device sessions, retries, artifact access, and release failure decisions. Use synthetic accounts and payloads for test design, scope access to logs and videos, and define retention and redaction before sharing result evidence. Review private connectivity prerequisites when an authorized environment uses them. [Device Farm security](https://docs.aws.amazon.com/devicefarm/latest/developerguide/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Choose a test mode for each of the four paths in the matrix. |
| 2 | Work through the example | Trace the evidence expected for authentication failure and reconnect. |
| 3 | Check operational evidence | Diagnose an incompatible test package and a device-specific assertion using sample observations. |

## Start-here bookmarks

- [Device support](https://docs.aws.amazon.com/devicefarm/latest/developerguide/devices.html) for mobile matrix design.
- [Desktop browser capability matrix](https://docs.aws.amazon.com/devicefarm/latest/testgrid/techref-support.html) for browser choices.
- [Test reports](https://docs.aws.amazon.com/devicefarm/latest/developerguide/how-to-use-reports.html) for the evidence review.
