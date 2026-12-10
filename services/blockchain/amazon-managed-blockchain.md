# Amazon Managed Blockchain

[Blockchain](README.md) · [AWS Blockchain Templates](aws-blockchain-templates.md) · [Amazon S3](../storage/amazon-s3.md) · [AWS IAM](../security-identity-compliance/aws-iam.md) · [AWS KMS](../cryptography-pki/aws-kms.md)

Amazon Managed Blockchain (AMB) provides managed blockchain access and data APIs. Learn when an existing application needs node RPC, indexed query results or a permissioned network, and design a migration with verifiable data parity. AWS closed the service to new customers on October 29, 2026, and ends support on September 29, 2027.

References reviewed December 9, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [AMB management documentation](https://docs.aws.amazon.com/managed-blockchain/latest/managementguide/) | Read the service model and prerequisites. |
| [Service FAQ](https://aws.amazon.com/managed-blockchain/faqs/) | Review common use cases and operating constraints. |
| [Pricing](https://aws.amazon.com/managed-blockchain/pricing/) | Check the cost model and billing dimensions. |
| [Managed Blockchain API reference](https://docs.aws.amazon.com/managed-blockchain/latest/APIReference/) | Review the supported operations and the permissions they require. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/managedblockchain.html) | Confirm limits, endpoint scope and Regional availability. |
| [End of support and migration overview](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html) | Read the service model and prerequisites. |
| [AMB Query API](https://docs.aws.amazon.com/managed-blockchain/latest/AMBQ-APIReference/Welcome.html) · [Query migration](https://docs.aws.amazon.com/managed-blockchain/latest/ambq-dg/migrating-query-workloads.html) · [node and RPC migration](https://docs.aws.amazon.com/managed-blockchain/latest/ethereum-dev/migrating-node-rpc-workloads.html) | ,  and |
| [Fabric network components](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/network-components.html) · [private data collection guide](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-hyperledger-create-pdc.html) | And |

## Topic-wise references

| Topic | What to learn | References |
| --- | --- | --- |
| Choose an access, query or Fabric workflow | Inventory the job each workload performs. For node RPC, identify the methods and networks used. For indexed queries, inventory historical lookups and data contracts. For Fabric, record organizations, identities, channels, peers and chaincode. Choose migration acceptance criteria separately for each workload. | [Choose an access, query or Fabric workflow](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html) |
| AMB Access and public-network RPC | Distinguish a managed Ethereum node from the documented Bitcoin and Polygon RPC endpoints. Verify the supported network, method, authentication, rate limits and required history depth. A replacement's chain-head response can differ from historical or archive coverage. | [AMB Access and public-network RPC](https://docs.aws.amazon.com/managed-blockchain/latest/ethereum-dev/migrating-node-rpc-workloads.html) |
| AMB Query and indexed data | Query APIs expose indexed, normalized views with service-specific pagination, ordering, network coverage and confirmation fields. Track the provider cursor separately from the application checkpoint. Review errors and results for the same network, time window and finality boundary before a cutover. | [AMB Query and indexed data](https://docs.aws.amazon.com/managed-blockchain/latest/ambq-dg/migrating-query-workloads.html) |
| Hyperledger Fabric and member governance | A permissioned Fabric network has organizations and policies for who can participate and endorse transactions. Map peer and channel roles and distinguish ledger contents, world state, private data and identity. Rehearse the destination's identity and replay process with participating organizations before switching applications. | [Hyperledger Fabric and member governance](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/what-is-managed-blockchain.html) |
| Normalization, identity and confirmation | Choose identifiers appropriate to each network and event type, and store network, event identity, block identity and numeric precision. Use an agreed canonical checkpoint to avoid comparing unsettled tips. Normalize duplicate events without silently merging conflicting values. | [Normalization, identity and confirmation](https://docs.aws.amazon.com/managed-blockchain/latest/ambq-dg/migrating-query-workloads.html) |
| Cost, capacity and incident ownership | Model the current workload and the replacement separately by request volume, indexed data or compute and storage. Evaluate quota, retention, provider support and recovery against peak throughput. Record who owns provider access, reconciliation and cutover decisions. | [Cost, capacity and incident ownership](https://aws.amazon.com/managed-blockchain/pricing/) |

### Reconcile a fictional ledger migration

**Verification** Simulated.

- **Requirements.** Two fictional networks are scanned at a fixed canonical checkpoint. The replacement feed repeats a transfer, carries an orphaned row and includes a record beyond the checkpoint. It initially omits one finalized transfer.
- **Design.** Normalize both feeds to network, transaction and event identity. Filter by the approved block identities, compare missing, extra and changed records, and replay the missing transfer from the source fixture.
- **Trade-off.** A fixed checkpoint yields a reproducible comparison and introduces lag relative to the live tip. A production adapter must model each chain's finality and provider semantics, so cutoff and rollback rules need review.
- **Expected result.** The first pass reports one missing transfer, one duplicate and two excluded rows. A deliberately wrong amount is detected. After replay, three transfers match, with totals of 65 and 10 fictional units on the two networks.

The fixture uses made-up networks, block IDs and transfer records. An application-supplied checkpoint maps a network and block height to an approved block ID. Records outside that checkpoint are deferred, and a conflicting block ID is excluded. The event key in this fixture is a network, transaction ID and event index. Define the key and finality rules separately for each real dataset.

| Input or result | Expected evidence |
| --- | --- |
| Repeated event and matching data | One canonical transfer is retained. |
| Event beyond the checkpoint or from another block at the same height | Excluded from the comparison. |
| A missing event or a changed amount | Report the parity gap before approving cutover. |
| Fixed data replayed across both networks | The same three transfer records and per-network totals. |

Copy the script into a local file and run it with Python 3.9 or later.

```python
from collections import Counter
from dataclasses import dataclass, replace


@dataclass(frozen=True)
class Transfer:
    network: str
    height: int
    block_id: str
    transaction_id: str
    event_index: int
    units: int

    @property
    def key(self):
        return (self.network, self.transaction_id, self.event_index)


def normalize(records, approved_blocks):
    result = {}
    outcomes = Counter()
    for row in records:
        approved_id = approved_blocks.get((row.network, row.height))
        if approved_id is None:
            outcomes["outside checkpoint"] += 1
            continue
        if row.block_id != approved_id:
            outcomes["non-canonical"] += 1
            continue
        prior = result.get(row.key)
        if prior is not None:
            if prior != row:
                raise ValueError(f"Conflicting record: {row.key}")
            outcomes["duplicate"] += 1
            continue
        result[row.key] = row
    return result, outcomes


def compare(source, target):
    missing = source.keys() - target.keys()
    extra = target.keys() - source.keys()
    changed = {
        key for key in source.keys() & target.keys()
        if source[key] != target[key]
    }
    return missing, extra, changed


approved_blocks = {
    ("demo-a", 100): "a100",
    ("demo-a", 101): "a101",
    ("demo-b", 55): "b55",
}
first = Transfer("demo-a", 100, "a100", "tx-1", 0, 40)
second = Transfer("demo-a", 101, "a101", "tx-2", 1, 25)
another_network = Transfer("demo-b", 55, "b55", "tx-1", 0, 10)
orphaned = replace(second, block_id="former-a101", units=99)
unconfirmed = Transfer("demo-a", 102, "a102", "tx-3", 0, 8)

source, _ = normalize([first, second, another_network], approved_blocks)
replacement_feed = [another_network, first, first, orphaned, unconfirmed]
target, excluded = normalize(replacement_feed, approved_blocks)
missing, extra, changed = compare(source, target)
assert missing == {second.key} and not extra and not changed
assert excluded == {"duplicate": 1, "non-canonical": 1, "outside checkpoint": 1}
print("Initial comparison: 1 missing, 0 extra, 0 changed")
print("Excluded: 1 duplicate, 1 non-canonical, 1 outside checkpoint")

wrong_units, _ = normalize([replace(second, units=250)], approved_blocks)
delta = compare(source, target | wrong_units)
assert delta == (set(), set(), {second.key})
print("Incorrect units: 1 changed transfer detected")

try:
    normalize(replacement_feed + [replace(first, units=41)], approved_blocks)
except ValueError as error:
    assert "Conflicting record:" in str(error), error
else:
    raise AssertionError("Conflicting amounts under the same event key were accepted")

target, _ = normalize(replacement_feed + [second], approved_blocks)
assert compare(source, target) == (set(), set(), set())
totals = Counter()
for row in target.values():
    totals[row.network] += row.units
assert len(target) == 3 and totals == {"demo-a": 65, "demo-b": 10}
print("After replay: 3 matching transfers, demo-a 65 units, demo-b 10 units")
```

The script prints the following output.

```text
Initial comparison: 1 missing, 0 extra, 0 changed
Excluded: 1 duplicate, 1 non-canonical, 1 outside checkpoint
Incorrect units: 1 changed transfer detected
After replay: 3 matching transfers, demo-a 65 units, demo-b 10 units
```

The fixture tests feed reconciliation. To assess a real migration, use application-specific checks for chain identity, confirmation policy, ordering, pagination, retries and a verified recovery checkpoint.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| Two providers return different transfer counts for the same window | Check network and block range, page exhaustion, cursor progress and confirmation or canonicality. Compare normalized event identifiers across the full result set. | [Troubleshooting reference](https://docs.aws.amazon.com/managed-blockchain/latest/ambq-dg/migrating-query-workloads.html) |
| RPC works at the tip and fails for an older block | Verify the method, requested historical state, network identity and provider coverage. Use an agreed historical fixture before declaring that an endpoint swap is ready. | [Troubleshooting reference](https://docs.aws.amazon.com/managed-blockchain/latest/ethereum-dev/migrating-node-rpc-workloads.html) |
| A Fabric test client cannot submit after migration | Check the destination identity, membership, TLS trust, channel configuration and endorsement policy. Establish whether the application read the expected state before testing a write. | [Troubleshooting reference](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html) |

## Videos and training

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2022 - When to use blockchain: Private and public use cases (BLC201)](https://www.youtube.com/watch?v=zf4ziaLYBnE) | AWS Events | 2022-12 | Compare public and permissioned blockchain use cases. Apply the current end-of-support guidance to any managed service shown. |
| [Deep Dive on Amazon Managed Blockchain](https://www.youtube.com/watch?v=5j5rhCXw8fE) | Amazon Web Services | 2019-01 | Identify managed network and infrastructure responsibilities in an earlier service overview. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Getting Started With Amazon Managed Blockchain Access Bitcoin \| Amazon Web Services](https://www.youtube.com/watch?v=TQHJPrLGLNE) | Amazon Web Services | 2024-06 | Trace a Bitcoin RPC request and identify the endpoint, supported method and application ownership before planning a migration. |
| [Exploring Ethereum node request types on Amazon Managed Blockchain (WebSocket vs HTTP)](https://www.youtube.com/watch?v=NumPDA0z_Jg) | Amazon Web Services | 2023-08 | Compare Ethereum HTTP requests and WebSocket subscriptions. Review transport and reconnect behavior in a replacement. |
| [Exploring Blockchain Events with Amazon Managed Blockchain Query \| Amazon Web Services](https://www.youtube.com/watch?v=Qu0eZQFK7UU) | Amazon Web Services | 2024-06 | Observe the indexed event model and connect the video's event identifiers to the fixture's duplicate test. |
| [Retrieve historical blockchain transaction data with Amazon Managed Blockchain Query](https://www.youtube.com/watch?v=Tl95ZNSDfhQ) | Amazon Web Services | 2023-10 | Identify the history window and pagination behavior when retrieving earlier transactions. |
| [Comprehensive blockchain transaction analysis with Amazon Managed Blockchain Query](https://www.youtube.com/watch?v=vqEotNXnas0) | Amazon Web Services | 2023-10 | Review transaction metadata and distinguish the data fields that require parity testing on a replacement provider. |
| [Introduction to Hyperledger Fabric on Amazon Managed Blockchain \| Amazon Web Services](https://www.youtube.com/watch?v=7tTXqV0z5FA) | Amazon Web Services | 2023-08 | Identify network, member and peer roles in Fabric. Check the official migration guidance for features in the older walkthrough. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2024 - Gain insights from Web3 data with AWS Public Blockchain datasets (BLC307)](https://www.youtube.com/watch?v=eBsD-Egct9E) | AWS Events | 2024-12 | Study a read-oriented analytics workflow and where indexed results differ from node RPC. |
| [How to Build an Application with Amazon Managed Blockchain - AWS Online Tech Talks](https://www.youtube.com/watch?v=1br20axMBxw) | AWS Developers | 2019-05 | Trace legacy Fabric application dependencies, including identity and membership, before comparing the destination design. |

These videos cover the historical service and its component workflows. Use the [official end-of-support notice](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html) and current Query or RPC migration guide for migration steps.

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| AMB Query API and migration adapters | Version the application contract, cursor adapter and cutover checkpoint. Use the source snapshot and expected results as regression fixtures. Test missing and conflicting records and document who can pause or roll back a cutover. | [AMB Query API and migration adapters](https://docs.aws.amazon.com/managed-blockchain/latest/AMBQ-APIReference/Welcome.html) |
| AWS CLI and SDK | Inspect the request and response for `list-networks`. Compare service state and identifiers with those expected in the worked example. | [CLI list-networks](https://docs.aws.amazon.com/cli/latest/reference/managedblockchain/list-networks.html) · [Boto3 managedblockchain](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/managedblockchain.html) |
| CI/CD or operational review | Use this expected result as the acceptance check. The first pass reports one missing transfer, one duplicate and two excluded rows. A deliberately wrong amount is detected. After replay, three transfers match, with totals of 65 and 10 fictional units on the two networks. | [AMB Query API and migration adapters](https://docs.aws.amazon.com/managed-blockchain/latest/AMBQ-APIReference/Welcome.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Identity, signing and data boundaries | Separate read-only query permissions from transaction signing and network administration. Keep signing material, Fabric enrollment material and provider credentials in approved secret systems. Limit migration copies to their approved audience and retention period. [Identity, signing and data boundaries](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html) |

## Study plan

| Step | Study or activity |
| --- | --- |
| 1 | Read [Choose an access, query or Fabric workflow](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html) and watch [AWS re:Invent 2022 - When to use blockchain: Private and public use cases (BLC201)](https://www.youtube.com/watch?v=zf4ziaLYBnE). Map node RPC, indexed results and Fabric member and peer responsibilities to three separate workloads. |
| 2 | Work through [Reconcile a fictional ledger migration](#reconcile-a-fictional-ledger-migration). Run the fixture and explain how the checkpoint, duplicate key and missing-record comparison work. Change the fictitious amount in a recorded transfer and predict the parity check. |
| 3 | Choose which evidence a team would verify before cutting over a read-only query workload and a Fabric application. Link the evidence to their separate migration paths. |

## Start-here bookmarks

- [AMB management documentation](https://docs.aws.amazon.com/managed-blockchain/latest/managementguide/) for the service or template boundaries.
- [Choose an access, query or Fabric workflow](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html) for the first architecture decisions.
- [Reconcile a fictional ledger migration](#reconcile-a-fictional-ledger-migration) for a worked comparison with expected evidence.
