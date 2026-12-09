# Amazon Elastic Block Store (EBS)

[Storage](README.md) · [Amazon EC2](../compute/amazon-ec2.md) · [AWS Backup](aws-backup.md) · [Amazon EFS](amazon-efs.md)

Amazon EBS supplies persistent block volumes for supported compute workloads. Learn to choose a volume from workload measurements and recover a usable file system or application from a snapshot.

References reviewed December 9, 2026.

## Official documentation and service essentials

- [EBS User Guide](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html) · [FAQ](https://aws.amazon.com/ebs/faqs/) · [Pricing](https://aws.amazon.com/ebs/pricing/)
- [EC2 endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ec2-service.html) · [CreateVolume API](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_CreateVolume.html) · [Create an EBS volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-volume.html)

## Topic-wise references

- **Boundaries and access.** Attach a volume to an eligible instance in the same Availability Zone. Check the instance and volume limits together. The guest filesystem, mount options and persistence after instance termination need separate review. [Create a volume](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-creating-volume.html)
- **Volume selection.** Measure random IOPS, sequential throughput, latency, capacity and access patterns. General Purpose SSD supports common workloads, while Provisioned IOPS SSD is for demanding workloads. For supported sequential HDD designs, verify minimum size and boot constraints. Also check the instance's EBS throughput capacity. [EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- **Snapshot and restore readiness.** Coordinate application writes to establish the required consistency level. A snapshot is incremental in storage, while a volume restored from it exposes a full logical volume. Evaluate first-read initialization, a provisioned initialization rate, or Fast Snapshot Restore when recovery must meet a performance deadline. [Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) · [Initialize a volume](https://docs.aws.amazon.com/ebs/latest/userguide/initalize-volume.html) · [Fast Snapshot Restore](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-fast-snapshot-restore.html)

### Check volume and instance capacity together

**Verification** Simulated.

- **Requirements.** The application performs 6,000 operations per second at 32 KiB each. The selected volume and instance path must both support the resulting IOPS and throughput.
- **Design.** Compare two fictional capacity sets. Assume both paths support at least 6,000 IOPS. Use MiB/s consistently and take the lower of the provisioned volume and instance throughput limits.
- **Trade-off.** This assumes uniform I/O with no extra overhead. Production sizing also needs latency, queue depth and peak measurements.
- **Expected result.** Demand is 187.5 MiB/s. A volume rated at 250 MiB/s behind a 150 MiB/s instance path fails. A path that can sustain 250 MiB/s passes.

Save the example locally and run it with Python 3. It uses synthetic inputs and the standard library without network access.

```python
operations = 6000
kib_per_operation = 32
demand = operations * kib_per_operation / 1024
paths = {"instance-limited": (250, 150), "balanced": (250, 300)}
outcomes = {name: min(limits) >= demand for name, limits in paths.items()}
assert demand == 187.5 and outcomes == {"instance-limited": False, "balanced": True}
print(f"Demand: {demand:.1f} MiB/s")
for name, sufficient in outcomes.items():
    print(f"{name}: {'passes' if sufficient else 'insufficient throughput'}")
```

```text
Demand: 187.5 MiB/s
instance-limited: insufficient throughput
balanced: passes
```

## Development and troubleshooting tools

| Symptom | Evidence to inspect |
| --- | --- |
| Disk latency rises despite unused volume capacity | Compare queue and throughput metrics against instance and volume limits. Check application I/O size. [EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html) |
| A restored volume reads slowly at first | Verify restore method and initialization progress before changing volume type. [Initialize a volume](https://docs.aws.amazon.com/ebs/latest/userguide/initalize-volume.html) |
| A restored filesystem looks damaged or empty | Verify the correct snapshot, filesystem visibility and application consistency. Record whether the snapshot group covered all dependent volumes. [Snapshots](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) |

## Videos and training

### Foundations and volume selection

- [Introduction to Amazon EBS](https://www.youtube.com/watch?v=b6vaNi1SD7Y) · Amazon Web Services. Connect the volume, instance and snapshot concepts.
- [AWS EBS Volumes Explained - Create, Attach, Snapshot & Backup](https://www.youtube.com/watch?v=9zE2Tmlhi7E) · DheerajTechInsight. Follow an independent volume attachment and snapshot walkthrough.
- [AWS EBS GP3 volume types | 20% savings over gp2 and performance independent of volume size](https://www.youtube.com/watch?v=RNQFrkUZ2wg) · Will Brock. Focus on separate performance provisioning and verify current pricing independently.

### Restore and performance

- [Instant performance on Amazon EBS volumes restored from snapshots using Fast Snapshot Restore](https://www.youtube.com/watch?v=Do4BHPjGDuM) · Amazon Web Services. Trace readiness when restoring volumes from snapshots.
- [How do I identify when my Amazon EBS volume micro-bursts and keep it from affecting performance?](https://www.youtube.com/watch?v=hZ6ERwQS04Y) · Amazon Web Services. Look for metrics that distinguish bursts from sustained volume pressure.
- [Amazon EBS: Scale enterprise workloads with enhanced block storage](https://www.youtube.com/watch?v=kczfTlHayps) · Amazon Web Services. Review newer block storage capabilities and consult current docs for regional limits.

## DevOps and infrastructure as code

- Version size, volume type, IOPS, throughput, encryption and snapshot source. Review changes that replace a volume and how the application expands its filesystem. [CloudFormation Volume](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-volume.html)
- Test a snapshot restore and application-level verification in recovery design. Track volume and snapshot retention separately.

## Security and enterprise architecture

- Scope snapshot sharing, attachment and encryption permissions. Ensure the recovery account can use the intended KMS key and review the destination copies before a drill.
- Budget for provisioned capacity, optional performance, snapshots and initialization features. Review whether orphaned volumes or snapshots have accountable owners. [Pricing](https://aws.amazon.com/ebs/pricing/)

## Study plan

1. Choose a volume family from [EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html) for random and sequential workloads.
2. Run the [capacity model](#check-volume-and-instance-capacity-together) and repeat with half the operation size.
3. Trace how a snapshot becomes an initialized volume and a verified application.

## Start-here bookmarks

- [EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html) for workload sizing.
- [Snapshot guide](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-snapshots.html) and [initialization](https://docs.aws.amazon.com/ebs/latest/userguide/initalize-volume.html) for restore design.
