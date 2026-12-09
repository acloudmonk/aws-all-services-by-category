# Amazon WorkSpaces

[End User Computing](README.md) · [Amazon WorkSpaces Applications](amazon-workspaces-applications.md) · [Amazon WorkSpaces Core](amazon-workspaces-core.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

Amazon WorkSpaces provides managed virtual desktops. Use WorkSpaces Personal to design a persistent desktop workflow and distinguish directory, registration, streaming and desktop health. Review WorkSpaces Pools as an existing-customer migration scenario.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [WorkSpaces Administration Guide](https://docs.aws.amazon.com/workspaces/latest/adminguide/)
- [WorkSpaces FAQ](https://aws.amazon.com/workspaces-family/workspaces/faqs/)
- [WorkSpaces pricing](https://aws.amazon.com/workspaces/desktop-as-a-service/pricing/)
- [WorkSpaces API reference](https://docs.aws.amazon.com/workspaces/latest/api/Welcome.html)
- [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/wsp.html)
- [Get started with WorkSpaces](https://docs.aws.amazon.com/workspaces/latest/adminguide/getting-started.html)
- [WorkSpaces Personal monitoring](https://docs.aws.amazon.com/workspaces/latest/adminguide/amazon-workspaces-monitoring.html) and [WorkSpaces Pools end-of-support notice](https://docs.aws.amazon.com/workspaces/latest/adminguide/wsp-pools-end-of-support.html).

## Topic-wise references

- **Persistent desktop boundary.** A WorkSpaces Personal desktop is assigned to a user. Specify what user data and settings need to persist, which applications belong in the base image and how the delivery path differs from streamed applications. [Persistent desktop boundary](https://docs.aws.amazon.com/workspaces/latest/adminguide/)
- **Directory and identity.** Validate the chosen identity and directory option with the operating system, bundle, Region and client. Check directory association, DNS and connectivity before tracing desktop registration and user access. [Directory and identity](https://docs.aws.amazon.com/workspaces/latest/adminguide/manage-workspaces-directory.html)
- **Images, bundles and running mode.** Select compute and storage according to the workload. Estimate daily desktop use when comparing an AlwaysOn desktop with an AutoStop desktop. Distinguish startup delay from client authentication and session latency. [Images, bundles and running mode](https://docs.aws.amazon.com/workspaces/latest/adminguide/running-mode.html)
- **Client connectivity and troubleshooting.** Treat registration, directory sign-in, desktop state and display connection as different steps. Compare supported client and network requirements with the protocol and expected endpoint path before changing a password or rebuilding. [Client connectivity and troubleshooting](https://docs.aws.amazon.com/workspaces/latest/userguide/client_troubleshooting.html)
- **Recovery contracts.** A reboot, restore and rebuild affect workloads differently. Document what happens to the root and user volumes for the selected operation. Check snapshot eligibility and confirm the user's expected data before starting any recovery. [Restore reference](https://docs.aws.amazon.com/workspaces/latest/adminguide/restore-workspace.html) [Recovery contracts](https://docs.aws.amazon.com/workspaces/latest/adminguide/rebuild-workspace.html)
- **Pools transition.** WorkSpaces Pools is closed to new customers and reaches end of support December 31, 2027. Existing teams should evaluate [WorkSpaces Applications](amazon-workspaces-applications.md) using the documented transition and test application, identity, sign-in and persistence behavior. Keep this lifecycle separate from WorkSpaces Personal. [Pools transition](https://docs.aws.amazon.com/workspaces/latest/adminguide/wsp-pools-end-of-support.html)

### Match a persistent desktop to a fictional analyst group

**Verification** Design exercise.

- **Requirements.** Eight analysts need assigned desktops, approved software and a persistent workspace. Most work a full shift and one on-call analyst needs occasional access. The design must plan updates and recovery for both patterns.
- **Design.** Use WorkSpaces Personal with a reviewed bundle and user-data plan. Verify the supported OS, authentication path and Regional requirements. Compare AlwaysOn for steady use with AutoStop for the intermittent profile, using a documented current pricing model and acceptable start delay.
- **Trade-off.** Persistent desktops simplify continuity and add a per-user capacity and image maintenance obligation. Running-mode savings depend on real usage, startup tolerance and applicable pricing components.
- **Expected result.** The team can identify which desktop belongs to each user, predict the on-call restart experience and state which data and application baseline recovery must preserve.

| Profile | First design choice | Evidence to collect |
| --- | --- | --- |
| Standard analyst | Assigned desktop with a steady shift schedule | Ready-to-use time, application allowlist and expected files after reconnect |
| On-call analyst | Assigned desktop with intermittent use | Start delay on AutoStop and cost under a realistic schedule |
| Recovery test | Exercise a recovery operation on a fictional copy | Document which parts of the OS and user data each option preserves. |

## Development and troubleshooting tools

- **The client authenticates and no desktop opens.** Check user allocation, desktop state, client compatibility and network path for the display protocol. Check a known healthy user on the same network before assuming identity failed. [Troubleshooting reference](https://docs.aws.amazon.com/workspaces/latest/userguide/client_troubleshooting.html)
- **One desktop reconnects repeatedly while others stay connected.** Compare client network and transport evidence with desktop health, runtime and other users in the same directory. Establish whether the problem follows the client, network or assigned desktop. [Troubleshooting reference](https://docs.aws.amazon.com/workspaces/latest/adminguide/amazon-workspaces-monitoring.html)

## Videos and training

### Foundations

- [Ubuntu Desktop on Amazon Workspaces: A quick start guide](https://www.youtube.com/watch?v=oaVOJDIcBto) · Canonical Ubuntu. Follow the persistent Ubuntu desktop walkthrough and inspect how the user registers and connects. Check current bundles, directories and client versions.

### Topic deep dives

- [Cost Optimizer for Amazon WorkSpace no internet deployment | Amazon Web Services](https://www.youtube.com/watch?v=VyUIqPVz4Q8) · Amazon Web Services. Review how usage data can guide cost modeling for running modes and where network constraints affect the optimization workflow.
- [Why does my WorkSpace frequently disconnect and reconnect?](https://www.youtube.com/watch?v=z6w0wwsVNGo) · Amazon Web Services. Compare repeated reconnects against client network, protocol and desktop evidence.
- [Why is my Amazon WorkSpaces performance slow?](https://www.youtube.com/watch?v=23Apm1exRrs) · Amazon Web Services. Follow the performance investigation and record evidence that distinguishes network latency from resource contention.
- [AWS End User Computing Day: AWS On Air ft. Enabling any application in a virtual desktop environment](https://www.youtube.com/watch?v=wyjhosPNR4Y) · AWS Events. Review how application availability and deployment testing affect the desktop image. Use the current product guides for supported options.
- [AWS End User Computing Day: AWS On Air ft. Empowering the modern workforce with virtual meetings](https://www.youtube.com/watch?v=xdLWt3SYxtU) · AWS Events. Observe the dependencies for a collaboration workload and add the required client and peripheral checks to your desktop pilot.
- [How to Manage and Optimize your Amazon WorkSpaces and AppStream 2.0 Implementations](https://www.youtube.com/watch?v=uQf3d2OTK9U) · AWS Developers. Compare capacity and usage optimization for personal desktops and streamed applications. Use current product pricing when comparing configurations.

### Architecture and project walkthroughs

- [AWS re:Invent 2023 - Streamlining migration of virtual desktop infrastructure to AWS (EUC207)](https://www.youtube.com/watch?v=AVKRQh_h0gs) · AWS Events. Identify migration phases, image and directory decisions, and rollback considerations in a broader VDI project. Check current product availability.
- [AWS End User Computing Day: AWS On Air ft. Streamlining VDI migration](https://www.youtube.com/watch?v=9qlGu7hwMsY) · AWS Events. Trace stakeholder and pilot decisions for an existing VDI workload and identify what must remain compatible during cutover.
- [Getting the right Amazon Virtual App or Desktop](https://www.youtube.com/watch?v=FIIhL8KlrL4) · AWS Events. Use the workload selection criteria to compare a full desktop with a streamed application for the analyst and order desk profiles.

## DevOps and infrastructure as code

- **CloudFormation WorkSpaces Workspace.** Review BundleId, DirectoryId, UserName and volume encryption settings. Use an image promotion process and identify changes that replace the desktop before applying IaC changes. [CloudFormation WorkSpaces Workspace](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-workspaces-workspace.html)

## Security and enterprise architecture

- **WorkSpaces security and resiliency.** Assign directory and network owners separately from desktop operations. Review permitted clients, network controls, encryption and allowed device paths. Set recovery and cost goals by user group and validate monitoring independently of a sign-in test. [WorkSpaces security and resiliency](https://docs.aws.amazon.com/workspaces/latest/adminguide/security.html)
- Measure registration and sign-in separately from whether a user reaches a usable desktop. Review desktop encryption, permitted client networks and recovery instructions when planning a pilot by group. [WorkSpaces Personal networking](https://docs.aws.amazon.com/workspaces/latest/adminguide/workspaces-network-requirements.html)

## Study plan

1. Start with the [WorkSpaces Administration Guide](https://docs.aws.amazon.com/workspaces/latest/adminguide/) and [Ubuntu Desktop on Amazon Workspaces: A quick start guide](https://www.youtube.com/watch?v=oaVOJDIcBto). Identify which analyst state must persist across logins and host recovery.
2. Work through [Match a persistent desktop to a fictional analyst group](#match-a-persistent-desktop-to-a-fictional-analyst-group). Compare steady and intermittent desktop usage. Explain what evidence would justify the running mode and what a recoverable user volume means for the analyst.
3. Read the Pools notice. Plan a pilot comparison for an existing pooled workload, including how users recognize the new sign-in and desktop path.

## Start-here bookmarks

- [WorkSpaces Administration Guide](https://docs.aws.amazon.com/workspaces/latest/adminguide/) for the main components and dependencies.
- [Persistent desktop boundary](https://docs.aws.amazon.com/workspaces/latest/adminguide/) for the first design decisions.
- [Match a persistent desktop to a fictional analyst group](#match-a-persistent-desktop-to-a-fictional-analyst-group) for a concrete design and its expected evidence.
