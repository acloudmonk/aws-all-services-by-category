# Research and Engineering Studio on AWS

[High Performance Computing](README.md) · [AWS Parallel Computing Service](../compute/aws-parallel-computing-service.md) · [AWS ParallelCluster](../compute/aws-parallelcluster.md) · [Amazon EC2](../compute/amazon-ec2.md) · [Amazon VPC](../networking-content-delivery/amazon-vpc.md)

Research and Engineering Studio on AWS (RES) is open-source software for operating a web portal with projects, shared storage, and Windows or Linux virtual desktops. A desktop runs on Amazon EC2 and is accessed through Amazon DCV. This guide follows workspace access, session cost, and migration evidence for an existing deployment. References reviewed December 9, 2026.

AWS closed RES to new supported adoption on September 29, 2026. RES 2026.09 is the final release and is supported through September 30, 2027. Earlier releases have their own support dates. Existing deployments continue operating after AWS support ends, with maintenance and security fixes becoming the operator's or a partner's responsibility. [AWS end-of-support notice](https://docs.aws.amazon.com/res/latest/ug/res-end-of-support.html) · [Per-release support policy](https://docs.aws.amazon.com/res/latest/ug/support-policy.html)

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [RES user guide](https://docs.aws.amazon.com/res/latest/ug/) | Understand projects, the portal, desktops, and administration. |
| [AWS product and pricing overview](https://aws.amazon.com/hpc/res/) | AWS lists no separate RES software charge. Budget for the AWS resources used by the environment and workstations. |
| [End-of-support FAQ](https://docs.aws.amazon.com/res/latest/ug/res-end-of-support.html) | Verify adoption and release dates, continued operation, and official transition options. |
| [Deployment planning, Regions, and quotas](https://docs.aws.amazon.com/res/latest/ug/plan-your-deployment.html) | Review supported Regions, capacity and prerequisite quotas, infrastructure dependencies, and cost drivers. |
| [RES source code and deployment tooling](https://github.com/aws/res) | Inspect the open-source release and deployment artifacts before maintaining an existing environment. |
| [Prerequisites and initial configuration](https://docs.aws.amazon.com/res/latest/ug/prerequisites.html) | Review the account, network, identity and storage dependencies required by the deployed version. |
| [AWS transition guidance](https://aws.amazon.com/blogs/hpc/whats-next-for-research-and-engineering-studio-on-aws/) | Compare self-management, partner support, or alternative workspace and compute paths. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Environment, portal, and session components](https://docs.aws.amazon.com/res/latest/ug/concepts-and-definitions.html) | Trace the user from the portal through the authorized project to a DCV desktop on EC2 and the mounted data. Identify which team maintains the environment, the desktop image, and the files. |
| [Directory and single sign-on](https://docs.aws.amazon.com/res/latest/ug/configure-id-federation.html) | Verify the deployed identity provider, sign-in configuration and directory synchronization independently. Check that the expected groups reach RES before troubleshooting project permissions. See the [IAM Identity Center setup](https://docs.aws.amazon.com/res/latest/ug/sso-idc.html) where applicable. |
| [Projects and permissions](https://docs.aws.amazon.com/res/latest/ug/create-project.html) | Map approved users and groups to each project. Review [permission profiles](https://docs.aws.amazon.com/res/latest/ug/permission-profiles.html) and the actions available to project members, project managers, and administrators. Use a test identity for each role. |
| [Software stacks and desktop sessions](https://docs.aws.amazon.com/res/latest/ug/software-stacks.html) | Review the approved AMI, supported instance types, and software stack assignment. Test a representative CPU desktop before adding GPU capacity. Check availability, quotas, license needs, and startup behavior for the installed application. |
| [File systems and project data](https://docs.aws.amazon.com/res/latest/ug/file-system.html) | Confirm the approved project mapping, mount target, network reachability, and file-system permissions. A user who can launch a desktop still needs the expected storage authorization. Identify where user and project data persist before editing or deleting a session. |
| [Schedule, idle action, and budgets](https://docs.aws.amazon.com/res/latest/ug/virtual-desktops-autostop.html) | Review the idle timeout, CPU threshold, and stop or terminate action. Test an idle session and an unattended computation before enforcing a policy. Compare the [desktop schedule](https://docs.aws.amazon.com/res/latest/ug/schedule-virtual-desktops.html), project budgets, and infrastructure costs. |
| [Configuration snapshots and recovery](https://docs.aws.amazon.com/res/latest/ug/snapshots.html) | Keep configuration restoration, desktop image recovery, and user data recovery as separately tested paths. Review snapshot compatibility and destination prerequisites before changing an environment. |
| [Interactive desktops and scheduled HPC](https://aws.amazon.com/blogs/hpc/on-demand-visual-login-nodes-using-res-with-aws-parallel-computing-service/) | Use a desktop for interactive analysis and visualization. Where a workflow needs a scheduler, evaluate the job platform separately. AWS documents examples for PCS and [ParallelCluster](https://aws.amazon.com/blogs/hpc/research-and-engineering-studio-integration-with-aws-parallelcluster/). Check identity, network, storage, and supported integration needs before treating either example as a migration plan. |

### Review an existing fictional research workspace

**Design exercise** using fictional inputs.

A university operates an existing RES workspace. The Watershed project uses a CPU workstation and a synthetic rainfall dataset. The separate Training project uses its own desktop and exercises. A lab operator needs to test the Watershed desktop image, while the approved researchers need read access to its dataset. Four desktops have an illustrative eight-hour weekday schedule.

Keep membership, approved software stacks, and data rights in distinct review records. Test each gate with a representative identity. Treat the cost calculation as a baseline for comparing runtime options, and review persistent storage and infrastructure separately.

| Request | Launch decision | Dataset decision |
| --- | --- | --- |
| Watershed researcher requests the approved Linux stack and synthetic rainfall data. | Allow. | Allow. |
| The same researcher requests an unapproved GPU stack. | Deny. | The independent grant still permits data access through an approved path. |
| A Training user requests a Watershed desktop and its dataset. | Deny. | Deny. |
| A lab operator tests the approved Watershed image. | Allow under the sample project membership. | Deny until data access is explicitly granted. |

#### Check the access and cost assumptions locally

Run the Python example with the standard library. It evaluates the two authorization gates as separate decisions. The hours model compares four desktops scheduled for eight hours on five weekdays with four continuously running desktops over the same seven days.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Project:
    members: frozenset[str]
    stacks: frozenset[str]
    datasets: frozenset[str]


projects = {
    "watershed": Project(
        frozenset({"researcher", "lab_operator"}),
        frozenset({"analysis_linux"}),
        frozenset({"synthetic_rainfall"}),
    ),
    "training": Project(
        frozenset({"trainee"}),
        frozenset({"training_linux"}),
        frozenset({"exercise_data"}),
    ),
}
dataset_readers = {
    "synthetic_rainfall": {"researcher"},
    "exercise_data": {"trainee"},
}


def decisions(user, project_name, stack, dataset):
    project = projects[project_name]
    member = user in project.members
    launch = member and stack in project.stacks
    dataset_access = (
        member and dataset in project.datasets and user in dataset_readers[dataset]
    )
    return launch, dataset_access


assert decisions("researcher", "watershed", "analysis_linux", "synthetic_rainfall") == (True, True)
assert decisions("researcher", "watershed", "gpu_linux", "synthetic_rainfall") == (False, True)
assert decisions("trainee", "watershed", "analysis_linux", "synthetic_rainfall") == (False, False)
assert decisions("lab_operator", "watershed", "analysis_linux", "synthetic_rainfall") == (True, False)

desktops = 4
scheduled_hours = desktops * 5 * 8
continuous_hours = desktops * 7 * 24
assert (scheduled_hours, continuous_hours) == (160, 672)
assert continuous_hours - scheduled_hours == 512
print("Four launch and storage authorization cases passed.")
print("160 scheduled versus 672 continuous workstation-hours. Difference: 512.")
```

The schedule models **160 workstation-hours per week**, compared with **672** for continuous operation. The **512-hour difference** is an illustrative runtime reduction. Estimate the actual bill with current EC2 and storage prices and include shared environment and networking costs. For an existing environment, test both stopping and starting a desktop before accepting a schedule or idle change. [Deployment cost guidance](https://docs.aws.amazon.com/res/latest/ug/plan-your-deployment.html) · [EC2 On-Demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/)

#### Rehearse the workspace transition

Record the current RES release, directory groups, project and stack assignments, mounted paths, and an approved data recovery point. Compare three options using the same pilot requirements.

| Option to evaluate | Acceptance evidence |
| --- | --- |
| Maintain the open-source environment internally or with an approved partner. | Name the support and patching owner. Verify desktop image updates, backups, and recovery can be carried out after AWS support ends. |
| Move interactive work to a supported desktop platform. | Demonstrate sign-in, application launch, GPU fit where required, and approved dataset access using the same test identities. |
| Move scheduled compute to a supported HPC platform. | Verify scheduler identity, access to required files, test-job results, and separation from the interactive desktop workflow. |

Keep the old path available through the agreed pilot and acceptance window. Document which roles, workstation hours, and datasets are in scope, who can approve a switch, and what recovery evidence is required. [AWS transition options](https://docs.aws.amazon.com/res/latest/ug/res-end-of-support.html)

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| The user signs in and the project is missing. | Compare the directory identity, synchronized group, project membership, and permission profile. Test an authorized user against the same project before changing the identity provider. | [Project management permissions](https://docs.aws.amazon.com/res/latest/ug/permission-profiles-permission-project-management.html) |
| The project is visible and desktop launch fails. | Check software stack and AMI state, allowed instance types, capacity, launch prerequisites, and RES component logs. Compare the failing stack with a previously approved one. | [RES debugging and monitoring](https://docs.aws.amazon.com/res/latest/ug/res-troubleshooting-general.html) |
| The desktop starts and the application cannot read shared data. | Check whether the target filesystem is associated with the project, the mount is present, and the user's OS or filesystem permissions allow the requested read. | [File systems](https://docs.aws.amazon.com/res/latest/ug/file-system.html) |
| A valid workload stops early or a quiet desktop continues running. | Check the idle timeout, CPU threshold, interaction state, stop versus terminate setting, and the applicable weekly schedule. Compare those settings to the job's behavior before changing the idle rule. | [VDI autostop](https://docs.aws.amazon.com/res/latest/ug/virtual-desktops-autostop.html) |
| A restored environment opens but useful data is missing. | Compare restored project and filesystem configuration with the data backup and mount evidence. Confirm storage recovery separately before redirecting users. | [Apply a snapshot](https://docs.aws.amazon.com/res/latest/ug/apply-snapshot.html) |

## Videos and training

Use the RES recordings to understand the portal and historical workflows. Check the current support notice, project and desktop guides, and [snapshot walkthrough](https://docs.aws.amazon.com/res/latest/ug/create-snapshot.html) for operational and transition details.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Announcing Research and Engineering Studio on AWS](https://www.youtube.com/watch?v=M0rc0Rwj6Tg) | HPC Tech Shorts | 2023-11 | Use the launch session to identify the original portal, project, and workstation model. |
| [A walk through Research and Engineering Studio on AWS](https://www.youtube.com/watch?v=2Nku6MWDwT0) | HPC Tech Shorts | 2024-03 | Follow the portal and virtual desktop walkthrough, then compare its interface with the installed release. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Research Flow and Engineering Studio on AWS (RES) Demo](https://www.youtube.com/watch?v=tB9ceixd_Sk) | Relevance Lab | 2025-06 | Follow a partner's research portal demo and identify which functions belong to RES and which belong to the partner workflow. |
| [At SC23: AWS's Research and Engineering Studio Suite for HPC-Class, Cloud-Based Environments](https://www.youtube.com/watch?v=6RYdz-hPjsQ) | insideHPC Connection | 2023-11 | Review an independent conference interview on the role of RES in HPC-class visual and interactive workflows. |

### Related HPC design

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Putting visual login nodes on your ParallelCluster the easy way](https://www.youtube.com/watch?v=U7zue5GJwco) | HPC Tech Shorts | 2024-07 | Compare the interactive login node boundary with scheduled jobs in a ParallelCluster architecture. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Use the RES release tag and CloudFormation parameters in the existing environment inventory. Review network and directory prerequisites, the software stack's image version, session policy and project filesystem mapping with their owners. Keep a pre-change snapshot and re-run the access matrix and a representative desktop launch before accepting a configuration or image change. Review the supported sequence for the installed release before applying an update. | [RES deployment steps](https://docs.aws.amazon.com/res/latest/ug/launch-the-product.html) · [Update the product](https://docs.aws.amazon.com/res/latest/ug/update-the-product.html) · [RES source and releases](https://github.com/aws/res) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [RES deployment steps](https://docs.aws.amazon.com/res/latest/ug/launch-the-product.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Separate environment administration, project management, and dataset access. Document how directory groups map to project roles, who can approve software stacks, how the desktop connects to its storage and management services, and where security evidence is retained. Protect images and shared data with the applicable IAM, filesystem, encryption, and network controls. Assign owners for backups, restore tests, vulnerability tracking, and maintenance after AWS support ends. [Security and deployment considerations](https://docs.aws.amazon.com/res/latest/ug/plan-your-deployment.html) · [Permission matrix](https://docs.aws.amazon.com/res/latest/ug/permission-matrix.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Draw the request path from sign-in to project, desktop, and shared data. Identify who grants each access decision. |
| 2 | Work through the example | Run the local fixture, explain the two independent access controls, and calculate the runtime difference. |
| 3 | Check operational evidence | Rehearse one failed launch and one failed storage request. Compare an open-source handoff with a move to a supported workspace or scheduled compute platform. |

## Start-here bookmarks

- [RES end of support](https://docs.aws.amazon.com/res/latest/ug/res-end-of-support.html) for current status and migration options.
- [Create a project](https://docs.aws.amazon.com/res/latest/ug/create-project.html) for ownership, access, and budget configuration.
- [VDI autostop](https://docs.aws.amazon.com/res/latest/ug/virtual-desktops-autostop.html) for idle detection and session actions.
- [Snapshot management](https://docs.aws.amazon.com/res/latest/ug/snapshots.html) for preserving environment configuration.
