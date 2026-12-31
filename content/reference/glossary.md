---
title: Glossary
description: Core TrueOpen terms and their meanings.
---

# Glossary

## Builder

A network participant that runs Nexus to coordinate task proposals and task data delivery. A Builder is neither the inference executor nor the final protocol judge.

## Checker

In the [whitepaper](../whitepaper.md), an independent participant selected to check an audited order. A Checker cannot check its own execution. A consensus Validator maintains chain state and has a different role.

## Gateway

In the [whitepaper](../whitepaper.md), the ingress role that coordinates weighted random dispatch, relays output and holds encrypted credentials through the settlement period. See the [V1 protocol](../protocol/v1/README.md) for the distinct V1 roles.

## Cortex Node

A compute participant that can declare inference and verification capabilities for supported model profiles. For a particular task, it may be selected as a Worker or Verifier.

## Cryptographic verification

The public name for the research approach called **Sampled Layerwise Proofs (SLP)** in its paper (中文：**密码学验证**). It commits computation materials before selected chunks are checked with cryptographic proofs. The name does not imply that every computation step is proved or that the method is enabled in V1. See the [whitepaper](../whitepaper.md) for the broader design and the [V1 protocol](../protocol/v1/README.md) for applicable rules.

## Finality

The point after all applicable verification rounds and the challenge window have closed and the task has been settled. A finalized task cannot be challenged again.

## Logprob verification

The public name for the research approach called **Logprob Majority-Consensus Verification (LMCV)** in its paper (中文：**logprob 验证**). Independent verifiers recompute probability-related measurements along the recorded input and output token path. See the [whitepaper](../whitepaper.md) for the method and limitations; current network behavior is governed by the [V1 protocol](../protocol/v1/README.md).

Use the public names in explanatory content. Keep published paper titles, citations, filenames, repository paths and protocol identifiers unchanged. A naming change does not change protocol behavior or deployment status.

## Model

A registered AI model or model family that can have one or more executable profiles.

## Nexus

The off-chain service operated by a Builder. It coordinates proposals, transports control messages, stores task data, relays outputs, and submits transactions.

## Profile

An executable specification for a Model, including the runtime, resource, capability, and verification boundaries needed to process tasks consistently.

## Session

An ordered stream of requests owned by a User. It provides sequencing and replay protection; it is not a wallet and does not hold funds.

## Task

One inference request across submission, execution, verification, possible challenge rounds, settlement, and finality.

## Task Builders

The Builders assigned to a Task. They remain associated with that Task across its lifecycle and coordinate the required proposal and data-delivery duties.

## Validator

A participant responsible for consensus and governance. Validator status does not automatically grant inference or verification responsibilities.

## Verifier

A task-specific responsibility performed by a selected Cortex Node to independently check an inference result. It is not a permanent node type.

## Worker

A task-specific responsibility performed by a selected Cortex Node to execute inference and produce the result and required commitments. Some transitional material uses the alias Executor.
