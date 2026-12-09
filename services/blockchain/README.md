# Blockchain

[All categories](../../README.md#categories) · [Learning roadmap](../../ROADMAP.md)

## Services

Use the two guides to compare managed blockchain access and self-managed infrastructure, then work through an account-free migration or architecture review.

| S. No. | Service name | Description |
| ---: | --- | --- |
| 1 | [Amazon Managed Blockchain](amazon-managed-blockchain.md) | Provides managed access to supported blockchain networks and their data. **Availability** [support ends September 29, 2027](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html). |
| 2 | [AWS Blockchain Templates](aws-blockchain-templates.md) | Documents historical CloudFormation examples for Ethereum and Hyperledger Fabric. |

## Suggested learning order

1. Start with [Amazon Managed Blockchain](amazon-managed-blockchain.md). Compare AMB Access, AMB Query, and permissioned Hyperledger Fabric, then run the [local reconciliation simulation](amazon-managed-blockchain.md#reconcile-a-fictional-ledger-migration).
2. Study the [AWS Blockchain Templates](aws-blockchain-templates.md) designs. Trace which resources the historical stacks owned and verify why three logical Fabric organizations sharing one host still share one infrastructure failure domain.
