# AWS Database Migration Service (DMS)

[Migration & Transfer](README.md) · [AWS Schema Conversion Tool](aws-schema-conversion-tool.md) · [AWS DataSync](aws-datasync.md) · [Amazon RDS](../databases/amazon-rds.md) · [Amazon CloudWatch](../management-governance/amazon-cloudwatch.md)

AWS DMS migrates and replicates data between supported sources and targets. Design the migration mode, prove the target is consistent, and rehearse the cutover and recovery decisions. References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/dms/faqs/) | Check common questions, scope and availability. |
| [Pricing](https://aws.amazon.com/dms/pricing/) | Review billable usage and costs of related services. |
| [API reference](https://docs.aws.amazon.com/dms/latest/APIReference/Welcome.html) | Review operations and supported configuration. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/dms.html) | Check regional endpoints and applicable limits. |
| [Getting started](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_GettingStarted.html) | Walk through the prerequisites and initial workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Choose the migration path](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Introduction.html) | Compare full load, full load plus ongoing change data capture (CDC), and CDC-only tasks. Check native or homogeneous migration options for supported same-engine cases. Treat heterogeneous schema conversion as a separately reviewed deliverable. |
| [Source, target and connectivity](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Endpoints.html) | Check engine and version support, network reachability, TLS, and the database user's source and target privileges. Verify source log retention and replication prerequisites before starting CDC. |
| [Capacity modes and cost](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Serverless.html) | Compare a provisioned replication instance with an eligible serverless configuration. Review compute, storage, logs, duration, and the workload's ability to absorb bursts. Include source and target service costs. |
| [Mappings, keys and large objects](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Tasks.CustomizingTasks.TableMapping.html) | Explicitly choose schema and table rules. Review key choice, target constraints, table preparation mode, and relevant LOB settings. Use a large-value test case when payload length varies. |
| [Full load and change capture](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html) | Track full-load progress separately from ongoing source and target changes. Preserve source log positions and check whether changes are being read, queued, or applied before deciding to resume or restart. |
| [Data validation and reconciliation](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html) | Use supported DMS validation, then compare source and target keys, totals, and business invariants at the same boundary. Include rejected and suspended tables in review and plan validation resource load. |
| [Monitoring and cutover](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Monitoring.html) | Compare source and target CDC latency with task logs, throughput, and target write activity. Use a source write freeze, evidence that the final changes reached the target, an application smoke test, and a timed fallback decision. |

### Decide whether to cut over a fictional checkout database

**Design exercise** using fictional inputs.

The source starts with three synthetic orders. After the full load, the source fulfills order 104, deletes order 105 and inserts order 107. The target must preserve the source's final business state when writes are frozen.

Use the reviewed order key and integer minor-unit amount contract from the SCT guide. Apply the three changes in order. Before switching the writer, compare the final source boundary, target rows, and the fulfilled USD total. Keep a tested fallback that accounts for any new writes made on the target.

A longer write freeze allows more time to validate and affects checkout availability. Reducing the freeze requires earlier verification and reliable final catch-up. Once the target accepts new writes, switching back requires a plan to reconcile or reverse those writes.

| Checkpoint | Expected evidence | Decision |
| --- | --- | --- |
| Full load at sample position 100 | Three baseline orders are present. | Hold the write switch until later changes reach the target. |
| Freeze and replay through position 103 | Orders 104, 106, and 107 match the final source fixture. | Proceed to the application smoke test. |
| Retry the same three changes | Checkpoint and resulting rows stay consistent. | Count the retried events once. |
| Three target rows with a different order key | The count matches and the row comparison fails. | Hold cutover and reconcile the key. |

The following Python exercise runs in SQLite. It models a baseline, an approved change boundary and an application check. Documented DMS engine support, logging and validation behavior govern a real migration.

```python
import sqlite3
from contextlib import closing

baseline = [
    (104, "USD", 1250, "ACCEPTED"),
    (105, "USD", 800, "ACCEPTED"),
    (106, "USD", 2500, "FULFILLED"),
]
final_source = [
    (104, "USD", 1250, "FULFILLED"),
    (106, "USD", 2500, "FULFILLED"),
    (107, "USD", 1500, "ACCEPTED"),
]
changes = [
    (101, "UPDATE orders SET status = ? WHERE order_id = ?", ("FULFILLED", 104)),
    (102, "DELETE FROM orders WHERE order_id = ?", (105,)),
    (103, "INSERT INTO orders VALUES (?, ?, ?, ?)", (107, "USD", 1500, "ACCEPTED")),
]


def apply_changes(db, events):
    with db:
        position = db.execute("SELECT position FROM checkpoint").fetchone()[0]
        for offset, sql, args in events:
            if offset <= position:
                continue
            if offset != position + 1:
                raise ValueError("Missing change before the next offset")
            if db.execute(sql, args).rowcount != 1:
                raise ValueError("Change did not affect exactly one row")
            db.execute("UPDATE checkpoint SET position = ?", (offset,))
            position = offset


def ready_for_cutover(db):
    position = db.execute("SELECT position FROM checkpoint").fetchone()[0]
    target = db.execute("SELECT * FROM orders ORDER BY order_id").fetchall()
    return position == 103 and target == final_source


with closing(sqlite3.connect(":memory:")) as db:
    db.execute(
        "CREATE TABLE orders (order_id INTEGER PRIMARY KEY, currency TEXT, "
        "amount_minor INTEGER, status TEXT)"
    )
    db.execute("CREATE TABLE checkpoint (position INTEGER)")
    db.execute("INSERT INTO checkpoint VALUES (100)")
    db.executemany("INSERT INTO orders VALUES (?, ?, ?, ?)", baseline)
    db.commit()
    assert not ready_for_cutover(db)
    apply_changes(db, changes)
    assert ready_for_cutover(db)
    apply_changes(db, changes)
    assert ready_for_cutover(db)
    fulfilled = db.execute(
        "SELECT count(*), sum(amount_minor) FROM orders "
        "WHERE currency = 'USD' AND status = 'FULFILLED'"
    ).fetchone()
    assert fulfilled == (2, 3750)
    db.execute("UPDATE orders SET order_id = 108 WHERE order_id = 107")
    assert db.execute("SELECT count(*) FROM orders").fetchone()[0] == len(final_source)
    assert not ready_for_cutover(db)
    print("2 fulfilled USD orders, 3750 cents. Equal counts with a wrong key failed.")
```

The validated target contains orders 104, 106 and 107. Orders 104 and 106 are fulfilled, totaling 3,750 cents. The fixture rejects cutover before CDC and when the total row count matches but an order key is wrong.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| CDC source latency grows | Check source log availability, permissions, long transactions and source capacity. Compare with the target-latency metric before changing target resources. | [AWS guidance](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Monitoring.html) |
| Target latency rises while source latency stays low | Check target write throughput, locks, long apply operations and task resource usage. Inspect table and task status to find whether a particular mapping or replica bottleneck is involved. | [AWS guidance](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Monitoring.html) |
| Counts match and validation fails | Compare normalized keys and row values at the same cutoff. Inspect DMS validation status, unsupported tables, and target-side updates separately. | [AWS guidance](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Validating.html) |

## Videos and training

Use public recordings as viewing material. Review the official documentation for current options and availability.

Use the recordings for their specific workflow or tuning decisions. Check current source and target support, version and connection requirements in the DMS guide.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Database Migration Strategies on AWS](https://aws.amazon.com/video/watch/b5d7bbc2104/) | Amazon Web Services | 2024-11 | Compare migration patterns and how source and target engines influence the selection. |
| [AWS DMS Migration Options Deep Dive](https://aws.amazon.com/video/watch/e6bce0f993a/) | Amazon Web Services | 2024-11 | Review DMS migration modes and when a different path may be appropriate. |

### Schema conversion

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS DMS Schema Conversion Overview](https://aws.amazon.com/video/watch/81b4fefc406/) | Amazon Web Services | 2024-11 | Treat schema conversion as a separate workflow with assessment and review evidence. |

### Replication and performance

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS Database Migration Service (DMS) Tutorial \| Hands-On Demo with Full Load & CDC](https://www.youtube.com/watch?v=vY_wcqbKn-Q) | SimplyDanTech | 2026-06 | Trace an independent full-load and CDC example from source to target. |
| [CDC Replication with AWS DMS](https://aws.amazon.com/video/watch/ea4618992d6/) | Amazon Web Services | 2024-11 | Review the relationship between source logs, DMS replication and target changes. |
| [How can I improve the speed of an AWS DMS task that has LOB data?](https://www.youtube.com/watch?v=jTPXd4VKQCQ) | Amazon Web Services | 2025-07 | Inspect the settings and workload properties that affect LOB migration throughput. |
| [Ep 3: AWS Database Migration Service Best Practices & Performance Tuning \| Amazon Web Services](https://www.youtube.com/watch?v=cq1y8Mwxw08) | Amazon Web Services | 2021-11 | Study resource sizing, configuration, and operational signals when a task falls behind. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Building Near Real-Time Data Pipelines with AWS DMS Full Load + CDC \| AWS Summit Bengaluru 2026](https://www.youtube.com/watch?v=YDKte_7OkqE) | Nirmal Chhodvadiya | 2026-05 | Follow a full-load-plus-CDC pipeline design and consider latency at the consumption boundary. |
| [Migrate MySQL from Google Cloud to Amazon Aurora using DMS Serverless \| Amazon Web Services](https://www.youtube.com/watch?v=L7FAK5HDziA) | Amazon Web Services | 2025-08 | Trace a serverless migration from an external MySQL source to Amazon Aurora. |
| [Migrating your PostgreSQL database to Amazon RDS for PostgreSQL with AWS Database Migration Service](https://www.youtube.com/watch?v=HOJfrR6lcuU) | Amazon Web Services | 2023-06 | Review a PostgreSQL-to-RDS migration and verify which steps and privileges the example needs. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AWS CloudFormation | Review endpoint identifiers, migration type, target preparation settings, table mappings, and changes to resume behavior. Version the validation and cutover runbook. Manage database secrets outside the template. | [CloudFormation DMS ReplicationTask](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-dms-replicationtask.html) |
| Terraform AWS provider | Review migration type, mappings and task restart behavior. Require source and target reconciliation before cutover. | [Terraform dms_replication_task](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/dms_replication_task) |
| AWS CLI and SDK | Read task status, mappings and migration type. Compare replication lag, validation and cutover evidence independently. | [CLI describe-replication-tasks](https://docs.aws.amazon.com/cli/latest/reference/dms/describe-replication-tasks.html) · [Boto3 dms](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/dms.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [CloudFormation DMS ReplicationTask](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-dms-replicationtask.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Use scoped connection identities and private network paths where appropriate. Review encryption, data access, CloudWatch log exposure, and ownership of freeze, cutover, and rollback. Preserve a recovery point before allowing target writes. [AWS DMS security](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Choose a task mode and list what the selected engines and source logs must support. |
| 2 | Work through the example | Run the fixture and describe why count-only or pre-CDC validation fails. |
| 3 | Check operational evidence | Outline go, hold, and rollback criteria at the write-freeze boundary. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) for the service boundary.
- [Choose the migration path](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Introduction.html) for the first design decision.
- [Monitoring and cutover](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Monitoring.html) for the related operational or lifecycle decision.
