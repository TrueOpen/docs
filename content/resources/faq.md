---
title: FAQ
description: Frequently asked questions about TrueOpen.
---

# Frequently asked questions

## Does every answer require three GPU replays?

The [whitepaper](../whitepaper.md) describes sampling after output and evidence commitments. Its three-Checker panel and 5% audit probability are examples. The proposed methods are Logprob verification, Cryptographic verification, asynchronous sampled recomputation and hardware TEE attestation. Check the [V1 rules](../protocol/v1/README.md) for the separate V1 execution path.

## Can I read a result before its audit?

In the design, a Gateway streams the result before audit. The provider can receive payment on delivery while collateral remains locked through the period audit. A provider that disconnects after delivery still has to meet any proof deadline.

## Does Gateway isolation prove which model ran?

No. In the design, the Gateway's trusted execution environment protects relay and temporary credential custody. GPU execution needs separate evidence. Ordinary GPU Nodes and selected Checkers can require plaintext. Private payments address funding links, not identifying information in a prompt.

## Is TrueOpen a general-purpose EVM chain?

No. TrueOpen V1 is a purpose-built Cosmos SDK application chain for AI inference tasks.

## Is AI inference performed on-chain?

No. Inference and verification compute run on Cortex Nodes. The chain coordinates selection, deadlines, commitments, accountability, funds, settlement, and finality.

## Are Worker and Verifier different node types?

No. They are responsibilities assigned to Cortex Nodes for a particular task. A node may take different responsibilities on different tasks, but cannot be both Worker and Verifier for the same task.

## Does a Builder decide whether a result is valid?

No. Builders coordinate proposals and data delivery. Protocol state and accepted on-chain actions determine selection, verdict processing, and settlement.

## Are V1 payments and Task contents private?

V1 uses public business-asset accounting and account-bound Sessions. Task inputs, outputs, and evidence travel in plaintext over authenticated TLS, so assigned Builders can read the data they store. The [whitepaper](../whitepaper.md) also discusses private payments and content encryption as broader design goals; those features are outside [V1](../protocol/v1/README.md).

## Where are API endpoints and network parameters?

They will be added to the developer and reference sections after the corresponding public network and interfaces are released. Internal defaults are not treated as public configuration.
