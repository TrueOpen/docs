---
title: Whitepaper
description: An open, verifiable AI inference network.
---

# TrueOpen: An Open, Verifiable AI Inference Network

[English PDF](assets/TrueOpen_Whitepaper.pdf) · [中文 PDF](assets/trueopen-whitepaper-zh.pdf) · [中文阅读版](whitepaper-zh.md)

> **Design scope.** This paper describes a proposed network. The [V1 protocol](protocol/v1/README.md) governs V1 behavior, including account-bound Sessions, public accounting, plaintext task data over authenticated TLS and full-output verification. The audit probabilities and panel sizes below are illustrative. Check deployment support separately.

Abstract. We present TrueOpen, a permissionless, open, and verifiable AI inference network that enables independent and idle GPU capacity worldwide to serve open-source models directly at low cost, with verifiable execution and privacy protection. Any open-source model maintainer may register models under open rules and earn recurring model maintenance fees, while GPU nodes worldwide can join freely and exit after completing any in-flight order, lowering overall inference costs by aggregating idle compute. Inference outputs stream directly to users in real time through a Gateway operating inside a trusted execution environment, without waiting for on-chain confirmation or background verification, achieving response latency comparable to traditional centralized services. To ensure remote compute strictly follows the registered model configuration within affordable overhead, the network adopts pluggable verification mechanisms spanning Logprob Majority-Consensus Verification, Sampled Layerwise Proofs, asynchronous sampled recomputation, and hardware trusted execution environment attestation. GPU Nodes, Gateways, and Validators stake collateral on-chain, and each node's per-period order capacity is bounded by its staked collateral. Nodes receive instant payout upon delivery while an unpredictable public randomness source audits a fraction of orders within each settlement period; any single confirmed cheating order triggers a period default and claws back an amount tied to the entire settlement period from the node's stake, rendering cheating unprofitable in expectation. For privacy, the network combines randomized dispatch across independent GPU Nodes, TEE-isolated traffic forwarding and post-settlement credential purging at the Gateway (isolation strictly serves relay and custody rather than replacing inference verification), and zero-knowledge private payments to break links among on-chain funds, user identities, and request contents. The protocol contains no centralized dispatch privilege, retaining only a community-governed emergency circuit breaker; all rules and modules evolve openly through on-chain governance.

## 1. Introduction

Rapid advances in open-source large language models, multimodal generative models, and Joint Embedding Predictive Architectures (JEPA) have placed high-quality AI weights outside the sole control of closed labs. In practice, however, developers and end users invoking these open models still rely heavily on commercial inference endpoints run by a small number of centralized operators. This model introduces four structural frictions. First, although model weights are public, authority over which models are hosted, at what precision they run, and when they are throttled or delisted remains centralized, while vast pools of distributed and idle GPU capacity worldwide lack a permissionless, trustworthy monetization channel. Second, when calling a remote endpoint, users observe only the claimed model name and returned output; they cannot confirm whether the agreed weights, quantization precision, and configuration actually executed, nor detect silent peak-hour downgrades or model substitution, whereas full recomputation or full cryptographic proving of every inference far exceeds the cost of inference itself [1][2][3]. Third, model downloads remain disconnected from commercial inference volume, leaving open-source maintainers without transparent, recurring revenue from downstream usage. Fourth, prompts and business data traverse operator servers in plaintext and may be retained indefinitely, while fiat accounts or transparent on-chain transfers permanently link payer identity to specific inference calls.

TrueOpen provides a permissionless open compute infrastructure independent of commercial intermediaries for the open-source AI ecosystem. It aggregates global idle GPU capacity to reduce service cost, verifies remote inference against registered configurations at affordable overhead, and settles payments transparently on-chain.

## 2. Open Network Architecture and Roles

TrueOpen separates inference execution, traffic ingress, and on-chain consensus into distinct roles with clear responsibilities. To ensure honest fulfillment and fund accountability upon default, GPU Nodes, Gateways, and Validators must all stake collateral on-chain.

GPU Node. A permissionless independent compute provider that stakes on-chain collateral and freely chooses which registered open-source models to load and serve. Under normal operation, online idle GPU Nodes execute inference tasks for payment; when randomly sampled by the protocol to serve as a Checker, online idle nodes independently verify other nodes' outputs (via homogeneous compute replay or cryptographic proof verification). To absorb fragmented and idle global capacity, GPU Nodes support flexible entry and exit: a node may go offline anytime after completing any in-flight order and submitting its result, without long-term continuous uptime obligations, provided it does not abandon an order mid-execution. Its staked collateral unlocks after the current settlement period's audit concludes. Even after going offline, the node retains proof obligations for orders completed in the current period: if a completed order is sampled under a mechanism requiring prover participation (such as generating an SLP proof), the node must respond within the proof window; failure to respond is treated as a failed verification under protocol rules.

Gateway. A staked, permissionless ingress and coordination layer responsible for receiving user requests, performing weighted random dispatch, streaming outputs to users in real time, and temporarily holding encrypted audit credentials during the settlement period. Unlike flexible GPU Nodes, Gateways provide network-wide ingress availability and ephemeral credential custody and must maintain stable, continuous uptime. Gateways operate inside a trusted execution environment to prevent operators from inspecting plaintext or credentials; the current design uses hardware TEEs while remaining upgradeable as technology evolves.

Crucially, the Gateway's TEE strictly isolates relay and custody and does not replace verification of the inference computation itself.

Validator. A staked blockchain consensus node that maintains block consensus and an unpredictable public randomness source, escrows task funds, executes settlement and stake slashing based on verification verdicts, and enacts on-chain governance proposals. Like Gateways, Validators ensure consensus safety and state finality and must maintain stable long-term uptime; they do not run model inference, keeping the consensus layer lightweight and resilient.

Model Maintainer. Registers open-source models and their execution and verification configurations (Model and Profile) on-chain under open rules, sets a transparent model maintenance fee, and earns direct revenue from valid downstream calls.

[![Figure 1](assets/whitepaper-en-fig-1.png)](assets/whitepaper-en-fig-1.png)

Figure 1: TrueOpen open AI inference network architecture. Real-time inference delivery is decoupled from asynchronous audit accountability; GPU Nodes enter and exit flexibly while Gateways and Validators maintain stable uptime.

## 3. Weighted Random Dispatch and Real-Time Streaming Delivery

Dispatch in an open GPU network must incentivize reliable, high-quality compute supply while deterring collusion and privacy aggregation, all while maintaining response latency comparable to centralized clusters.

For task scheduling, TrueOpen uses weighted random dispatch driven by stake size, historical performance score, and a public randomness source, dispatching strictly to online and currently idle qualified GPU Nodes.

The protocol computes each idle node's dispatch weight from its on-chain stake and historical performance score (covering response latency, completion rate, and uptime stability), then combines these weights with unpredictable public randomness to select an execution node from the eligible idle pool for the target model.

Higher stake and stronger historical performance yield higher selection probability, rewarding sustained service quality, while unpredictable randomness prevents cherry-picking profitable orders, curtails self-dealing collusion between callers and specific nodes, and prevents compute monopolization. Because both dispatch weight and Checker selection are anchored to staked capital rather than node identity count, splitting identical capital across many Sybil accounts does not increase aggregate dispatch probability, and the overall probability that nodes under the same controller are drawn as Checkers remains bounded by their total stake share, raising the underlying cost of Sybil attacks.

On the delivery path, output streaming is fully decoupled from background verification: token streams or media files generated by the GPU Node flow through the Gateway directly to the user in real time, without waiting for on-chain consensus confirmation or asynchronous audits, keeping end-to-end responsiveness comparable to centralized inference services.

[![Figure 2](assets/whitepaper-en-fig-2.png)](assets/whitepaper-en-fig-2.png)

Figure 2: Lifecycle of a single inference task from weighted random dispatch, real-time streaming delivery, and hash-locked instant payout to settlement-period auditing and credential purging.

## 4. Pluggable Asynchronous Inference Verification

Inference verification lies at the core of TrueOpen. Because full recomputation or full zero-knowledge proving is prohibitively expensive in production, the network combines three mechanisms: settlement-period random auditing with stake clawback, market-driven selection of verification boundaries at model registration, and pluggable verification modules tailored to different model architectures.

### 4.1 Instant Payout, Periodic Auditing, and Full-Period Stake Clawback

To preserve capital efficiency for open compute providers, TrueOpen pays GPU Nodes immediately upon inference delivery without lengthy settlement delays. Simultaneously, every node locks collateral on-chain, and the protocol conducts unified random audits across fixed-length settlement periods. Because payouts are disbursed immediately and recoverable funds are bounded by staked collateral, the protocol caps each node's per-period order quota as a function of its stake so collateral always suffices to cover full-period clawbacks.

Upon delivering an output, the GPU Node must first commit the cryptographic hashes of the output and verification evidence on-chain. Only afterward does the protocol draw an unpredictable public random sample at rate P ∈ (0, 1) to trigger verification: compute-replay mechanisms sample independent online idle GPU Nodes as Checkers (excluding the executing node itself); SLP similarly samples independent Checkers to verify the node's ZK proof without model weights; and hardware TEE attestation directly verifies the node's hardware remote attestation report. This commit-then-sample ordering ensures a node cannot predict during execution whether a task will be audited, nor alter delivered outputs or evidence once selected.

If any single audited order within a settlement period is confirmed to be fraudulent, the protocol declares a period default for that node, deducting from its staked collateral an amount commensurate with its entire period's cumulative revenue plus an additional slash, and permanently removing severe offenders from the network.

Being sampled does not automatically imply that fraud is detected. Let q denote the probability that a sampled fraudulent order is detected in a single audit; the effective per-order detection rate is:

P_eff = P · q

Here q depends on the verification mechanism: LMCV checks the entire output sequence, so q approaches 1; SLP proves s randomly sampled chunks out of M non-anchor chunks, giving q = s / M if an adversary forges only a single chunk; asynchronous sampled recomputation similarly depends on step-sampling coverage. Letting G be the extra gain from a single fraudulent order and D be the total full-period clawback and slash deducted from stake upon detection, cheating is unprofitable in expectation whenever:

E[Π_cheat] = (1 − P_eff) · G − P_eff · D < 0 ⇔ D/G > (1 − P_eff)/P_eff

If a node attempts to cheat on k orders within a period under independent unpredictable sampling, the cumulative probability of being caught at least once is:

P_caught(k) = 1 − (1 − P_eff)^k

To illustrate this game with indicative parameters (actual values are governed on-chain rather than hardcoded):

suppose a GPU Node processes 10,000 orders in a settlement period under sampling rate P = 5%. First consider q ≈ 1 (e.g., LMCV), where Peff ≈ 5%: cheating on just k = 3 orders yields a catch probability of 1 − (1 − 0.05)^3 ≈ 14.3%; at the break-even ratio (1 − Peff)/Peff = 19, any penalty D exceeding 19× the single-order gain G makes cheating negative in expectation. Scaling fraud to k = 50 of 10,000 orders raises the catch probability to 1 − (1 − 0.05)^50 ≈ 92.3%, virtually guaranteeing full-period stake clawback.

Now consider q < 1 (e.g., SLP with single-chunk forgery): sampling 5 of 45 non-anchor chunks yields q ≈ 11.1% and Peff ≈ 0.56%, requiring a penalty multiple of roughly 179×; sampling 3 of 161 non-anchor chunks yields q ≈ 1.9% and Peff ≈ 0.09%, requiring roughly 1,070×. Under full-period clawback, the deducted amount scales with all 10,000 orders in the period plus an additional slash, while single-order cheating gain G cannot exceed a single order's fee, keeping the clawback above these thresholds. Sample count s, audit rate P, and penalty multiples must be calibrated jointly to each mechanism's q.

Meanwhile, letting Cinfer be the compute cost of one inference, α the relative compute cost factor of a single verification pass, n the number of Checkers per sampled order, and Ccommit the fixed per-order commitment and on-chain cost (including output/evidence hash commitments and boundary sealing in SLP), the network-wide amortized verification cost per order is:

C_verify = P · n · α · C_infer + C_commit

By tuning audit rate P, low-cost verification factor α, and lightweight commitments, the network establishes strong economic deterrence within affordable total overhead.

### 4.2 Commit–Reveal Blind Verification, Majority Consensus, and Market-Driven Calibration

In multi-Checker mechanisms, after task hashes are locked on-chain, the protocol uses public randomness to select several independent online idle GPU Nodes as Checkers (e.g., three, excluding the executing node).

Before committing, Checkers cannot view the executing node's comparison values; each must independently compute and submit a salted hash commitment Commit = H(result_hash ‖ salt), revealing only after the commit deadline to prevent copying and collusion. On-chain logic then compares revealed values against the frozen rules registered for the model, reaching a verdict once a majority agrees (e.g., at least two of three Checkers).

Checker rewards are strictly decoupled from whether the verdict is pass or cheat and are paid only to timely honest Checkers in the consensus majority, removing incentives for false accusations or rubber-stamping. For verdicts triggering full-period clawback, the penalized node may request an expanded Checker panel review within an appeal window; SLP profiles may further escalate to a full-chunk proof over the same sealed boundary commitments.

The network does not rely on manual review to patch poorly calibrated thresholds. The same open-source model may be registered under multiple Model IDs or Profile versions, each freezing weight digests, numerical precision, verification method, metrics, and tolerance bounds at registration. If a Profile's tolerance is too tight and penalizes benign hardware floating-point drift [4], rational GPU Nodes decline to serve that Model ID and migrate to accurately calibrated registrations, allowing open-market selection to converge naturally.

### 4.3 Four Pluggable Verification Mechanisms and Measured Overhead

TrueOpen decouples verification from dispatch and settlement so each model binds to its best-fit verifier and upgrades cleanly over time. Below we detail the principles, workflows, and published empirical overheads of the four core mechanisms (specific audit rates, Checker counts, thresholds, and chunk granularities are governance-adjustable parameters).

[![Figure 3](assets/whitepaper-en-fig-3.png)](assets/whitepaper-en-fig-3.png)

Figure 3: Four pluggable inference verification mechanisms and on-chain adjudication paths. LMCV and sampled recomputation use blind GPU Checkers; SLP uses weight-free Checkers to verify ZK proofs; hardware TEEs verify chip roots of trust directly.

#### 4.3.1 Logprob Majority-Consensus Verification (LMCV)

LMCV targets general floating-point and quantized LLMs (both Dense and MoE). Autoregressive generation decodes tokens sequentially and is memory-bandwidth-bound, whereas once the output sequence is fixed, verifying the entire sequence requires only a single parallel teacher-forced prefill at far lower cost. After the GPU Node commits output token IDs and feature digests on-chain, the protocol randomly selects independent online idle GPU Checkers (e.g., three). Without seeing the executing node's comparison values, each Checker runs one parallel prefill over "input + output token IDs", extracting chosen-token log-probability deltas, rank deltas, and top-k overlap (plus shallow-layer expert routing fingerprints for MoE models), while applying top-k bounds to catch substitution attacks that draft with a small model and rescore with a large model. Checkers submit via Commit–Reveal, forming an objective verdict by majority consensus (e.g., 2-of-3).

TrueOpen has published two verification-overhead benchmarks [5][6][7][8][9], both measuring batch = 1 single-request latency rather than total production serving cost. In the first grid benchmark on Qwen3-8B (BF16, vLLM, single RTX 4090) and Qwen3-32B (H100 NVL), for outputs of 1,024–8,192 tokens, a single LMCV pass takes 0.85%–8.42% of generation time, approaching ~1% for shorter inputs (generation-to-verification ratio ~80×–117×); overhead rises as outputs shorten and inputs lengthen (e.g., at 4,096 input and 64 output tokens, one pass takes roughly half of generation time). In a separate Qwen2.5-7B benchmark (FP16, vLLM, single RTX PRO 6000 Blackwell, fixed 1,000 output tokens, 50–8,000 input tokens), three independent passes combined consume 1.9%–14.8% of one generation. Across RTX PRO 6000, H100, RTX 4090, and L4 model-identity tests (Qwen3-32B, Qwen3-8B, and Qwen3.6-35B-A3B), same-model BF16 replays stay within a tight band while FP8, AWQ, and smaller substitutes separate cleanly; on this test suite, MoE routing fingerprints (threshold 0.060) achieved a 1.000 true-positive rate and 0.000 false-pass rate.

#### 4.3.2 Sampled Layerwise Proofs (SLP)

SLP targets fixed-point quantized LLMs and forward-pass models expressible as standard operator graphs.

Because generating a full zero-knowledge proof for every layer of a large neural network is prohibitively costly, SLP partitions the computation graph by layer into contiguous chunks and compresses cost via a "seal all boundary commitments first, then randomly sample local chunks to prove" paradigm. At registration, the fixed-point graph and chunk boundaries are fixed from a shared operator library. During inference, the GPU Node records activation traces, builds polynomial commitments over every chunk's input/output boundaries chained by hashes, and seals the entire trace on-chain. Only after sealing does the protocol draw an unbiasable public random beacon to sample the start/end anchor chunks plus random inner chunks. Strict seal-then-sample ordering combined with cryptographic binding defends against sampling manipulation, non-composable approximations, and hollow-weight attacks [10][11][12][13][14][15]; for forgeries confined to unsampled chunks, single-audit detection equals sampling coverage s / M, backstopped by repeated audits, full-chunk proof escalation, and stake slashing (Section 4.1). The executing node generates ZK proofs only for sampled chunks and can batch multiple concurrent requests into one proof to amortize cost; randomly selected independent Checkers then verify boundary hash-chain continuity and arithmetic proofs (on either CPU or GPU) via Commit–Reveal majority consensus. Unlike compute replay, SLP Checkers need neither model weights nor model re-execution and can escalate to a full-chunk proof over the same commitments when needed.

In TrueOpen's published SLP proof-of-concept experiments [16], on TinyLlama-1.1B (47 chunks, host CPU), proving 7/47 chunks (5 inner + 2 anchors) reduced sealing-and-proving time to 22% of a full proof (276.8 s vs.

1,256.1 s), proof size to 6.8% (1.77 MiB vs. 25.98 MiB), and verification time to 9.6% (1.7 s vs. 17.7 s). In a separate batching experiment (slot length 16, 2 sampled chunks), packing 12 concurrent requests into one proof took 181.9 s for the proving phase (excluding 107.2 s of batched inference)—roughly 1/6.5 the cost of separate proofs estimated against the ~99 s single-proof baseline under that configuration (batched inference currently differs token-by-token from single inference outside slot 0, a known limitation). On a 256-thread CPU server running Llama-2-70B (163 chunks, short context), sealing 163 boundaries and proving 5 chunks took 1,259 s with a 4.34 MiB proof, while weight-free CPU verification took 46.3 s.

#### 4.3.3 Asynchronous Sampled Recomputation

Asynchronous sampled recomputation targets diffusion and generative multimodal models (image, audio, video). Although multimodal architectures are difficult to express in uniform ZK circuits, their trajectories are reproducibly bounded under fixed seeds and homogeneous configurations. The GPU Node runs generation under the Profile's specified configuration and seed, delivers the output, and commits output digests and key intermediate-state commitments on-chain. Upon random sampling, selected online idle GPU Checkers replay only sampled denoising steps or key segments, compare reconstructed features against the node's commitments and final output, and reach an objective Commit–Reveal majority verdict (e.g., 2-of-3) within the Profile's tolerance bounds. Verification cost scales linearly with the sampled step fraction without re-running the full generation pipeline.

#### 4.3.4 Hardware TEE Attestation

Hardware TEE attestation is architecture-agnostic and naturally supports LLMs, multimodal generative models, and emerging architectures such as JEPA. It leverages hardware memory encryption and enclave isolation to cryptographically sign that hashed model weights and open, auditable inference code ran intact inside an isolated enclave without host tampering. Upon task completion, the hardware security module signs an attestation report binding code measurement, model weight digest, and task input/output hashes; the protocol verifies the hardware root-of-trust signature chain and hash bindings directly without dispatching GPU Checkers.

In published confidential GPU benchmarks (NVIDIA H100 NVL with AMD SEV-SNP) [17], enabling Confidential Computing (CC) incurs under 7% average throughput overhead for LLM inference (under 5% for most typical queries), approaching near-zero overhead for larger models (e.g., 70B) and longer sequences as compute density masks bus encryption cost. In a closed-loop concurrency benchmark on Intel TDX confidential instances (single NVIDIA H100 running Mistral-7B and Qwen3-30B-A3B) [18], CC throughput lagged non-CC by 11.5%–20.2%. TEE attestation introduces negligible verifier-side compute overhead while providing hardware-level plaintext isolation; its security boundary rests on the silicon root of trust and firmware supply chain.

## 5. Gateway Isolation, ZK Private Payments, and Post-Settlement Purging

TrueOpen separates data confidentiality, payment privacy, and inference verification so that each operates independently without weakening the others.

[![Figure 4](assets/whitepaper-en-fig-4.png)](assets/whitepaper-en-fig-4.png)

Figure 4: Comparison between traditional centralized inference privacy and TrueOpen's separated privacy model. Dual isolation barriers sever payment-identity linkability and context aggregation.

### 5.1 TEE-Isolated Gateway

Gateways operate inside trusted execution environments; clients may verify a Gateway's remote attestation before connecting to confirm it runs open, auditable protocol code. Request plaintexts, streaming responses, and ephemeral session keys are handled strictly inside the enclave so Gateway operators cannot read or alter them.

The current implementation uses hardware TEEs while remaining open to future trusted-execution upgrades.

### 5.2 Ephemeral Credential Custody and Post-Settlement Purging

Long-term retention of application data belongs solely to users and applications. Only during the brief settlement and audit period does the Gateway temporarily hold encrypted verification credentials inside its TEE, preventing cheating nodes from evading audits by going offline and wiping local state; for sampled orders, required audit inputs are delivered to the selected Checkers. The Gateway bears an explicit protocol duty to safeguard these ephemeral credentials throughout the settlement period; losing or withholding them before audit completion triggers on-chain slashing of the Gateway's stake. Once the period closes and settlement finalizes, the Gateway automatically purges all ephemeral credentials, leaving only compact cryptographic digests and settlement records on-chain. This "ephemeral custody, purge upon settlement" design avoids long-term storage burdens, ensures no user data remains in the network after settlement, and preserves settlement finality.

### 5.3 Zero-Knowledge Private Payments

To sever public links between on-chain funding identities and specific inference calls, the payment layer integrates a zero-knowledge shielded pool. Users deposit funds into the shared shielded pool and hold private notes, committing hidden amount v, owner public key pk, and randomness r into commitment cm in a global Merkle tree. When submitting a task, the user derives a unique nullifier nf from secret key sk and locally generates proof πpay:

cm = 𝐻 ( 𝑣, 𝑝𝑘, 𝑟 ) , nf = 𝐻 ( 𝑠𝑘, cm )

𝜋pay = ZKProve ( MerklePath ( cm, root ) , nf, 𝑣 ≥ 𝑐max ) The on-chain contract verifies only three facts: the commitment belongs to a valid Merkle root root, the note value v covers the maximum escrow cmax, and nullifier nf has never been spent. Neither the payer's address nor cross-task linkability is exposed. Upon settlement, unspent funds automatically return to the shielded pool as a fresh private note without requiring the user to stay online.

### 5.4 Privacy Boundaries

On standard non-TEE compute nodes, the executing GPU Node and any sampled Checkers must read necessary plaintext inputs and outputs during computation. Two mechanisms sharply reduce the exposure value of isolated plaintext: large-scale randomized dispatch paired with zero-knowledge private payments routes each request to unrelated nodes with hidden funding origins, leaving isolated plaintext fragments unattributable to any real user or business identity; and standard protocol GPU software deletes local user content caches immediately after settlement.

Even so, software rules cannot physically stop a modified malicious node from retaining isolated plaintext it has already read; workloads requiring physical zero-plaintext exposure should route explicitly to hardware-TEE GPU Nodes. Moreover, TEE isolation depends on underlying silicon roots of trust and firmware security, while packet sizes, call frequencies, timestamps, and public shielded-pool deposit/withdrawal amounts and timing may still leak metadata-level correlation clues.

## 6. On-Chain Escrow, Fee Split, and Full-Role Accountability

Before initiating an inference request, the user locks an estimated escrow cescrow on-chain (compatible with both transparent accounts and ZK private payment credentials). Upon task completion, settlement strictly reflects actual work performed, with unspent or timed-out balances refunded automatically. Each task's escrow splits transparently into six accounting buckets:

c_escrow = c_gpu + c_gateway + c_author + c_gas + c_treasury + c_refund

Here cgpu compensates compute execution—paid immediately to the executing GPU Node for actual work delivered and covering Checker verification rewards; cgateway compensates the Gateway for ingress, weighted random dispatch, and ephemeral custody; cauthor pays the registered open-source model maintainer's maintenance fee; cgas pays Validators for block consensus, randomness, and state settlement; ctreasury routes to the on-chain protocol treasury for long-term maintenance and community-governed grants; and crefund automatically returns unspent or undelivered funds to the user.

Accountability strictly separates recoverable technical faults from objective malicious behavior and enforces explicit stake penalties across all four core roles. For GPU Nodes, exiting after completing in-flight orders is compliant; recoverable faults such as transient network jitter, OOM errors, or an aborted single task trigger performance-score reduction and temporary dispatch pause rather than principal slashing. For Gateways and Validators with continuous uptime duties, sustained downtime or missed signatures trigger liveness deductions and weight reduction under consensus and routing rules. Confirmed objective misconduct triggers direct stake slashing up to permanent removal: GPU Nodes that forge outputs, substitute weaker models, or tamper with evidence suffer full-period stake clawback and slashing; Checkers that blindly report without computing, collude away from majority consensus, or leak blind commitments forfeit rewards and lose stake; Gateways that perform unauthorized targeted dispatch, withhold or prematurely destroy ephemeral credentials, alter relayed data, or forge attestations suffer stake slashing and lose routing eligibility; and Validators that double-sign, censor, or violate state consistency suffer consensus-layer slashing and removal from block production.

## 7. On-Chain Autonomy Without Centralized Privileges

To keep the network open and neutral as it evolves, TrueOpen draws on decentralized consensus paradigms [19] [20] to establish on-chain autonomy with no centralized dispatch privilege at the protocol layer. No centralized party can unilaterally approve model listings, ban compliant nodes, or alter fee rates: any open-source model may register under open rules and compete in the open market, while entry and exit for GPU Nodes, Gateways, and Validators are governed strictly by protocol rules and on-chain stake. All core evolutions—including audit rate P, settlement period length, staking and slashing ratios, fee splits, onboarding or upgrading pluggable verification modules, and treasury disbursements—are decided by transparent on-chain proposals and community votes. Every passed proposal must clear a mandatory public timelock before activation, giving nodes and users an explicit review and exit window. The protocol retains only a strictly scoped, community-supervised emergency circuit breaker limited to temporarily pausing high-risk channels during severe vulnerabilities; it cannot appropriate escrowed funds or bypass governance to alter core rules.

## 8. Conclusion

We have proposed a permissionless, open, and verifiable AI inference network independent of centralized operators. By aggregating independent and idle GPU capacity worldwide and enabling any open-source model to register under open rules for recurring maintenance revenue, TrueOpen offers an open compute alternative to proprietary inference endpoints. Using stake size, historical performance scores, and public randomness, the network dispatches inference and verification tasks to online idle GPU nodes (with flexible enter/exit for compute nodes and stable uptime for Gateways and Validators) and decouples real-time streaming delivery from asynchronous background auditing. This achieves responsiveness comparable to centralized services while combining pluggable verification mechanisms, unpredictable periodic audits, and full-role on-chain stake slashing to make cheating unprofitable in expectation at affordable verification cost. Through TEE-isolated Gateways with post-settlement credential purging, randomized dispatch, and zero-knowledge private payments, the network delivers clearly bounded privacy within an open collaborative architecture. All rules, verification modules, fee splits, and treasury disbursements evolve openly through on-chain governance.

Disclaimer. This document is a technical specification; numerical parameters herein are illustrative, and production values are determined by on-chain governance. Nothing in this document constitutes investment advice or a guarantee of returns. Network participants are solely responsible for complying with applicable data, payment, and content laws in their respective jurisdictions.

## References

[1] Sun, H., Li, J., & Zhang, H. (2024). zkLLM: Zero knowledge proofs for large language models. ACM CCS 2024. arXiv:2404.16109

[2] Wang, Z. (2026). NanoZK: Privacy-preserving verifiable inference for large language models via layerwise zero-knowledge proofs. arXiv:2603.18046

[3] Sanjaya, P. K., Giannoula, C., Oktavian, V., Saeedi, M., Sines, G., Saileshwar, G., & Vijaykumar, N. (2026). zkComposer: Decomposing proof construction to scale zkML. arXiv:2607.08095

[4] Yao, J., Su, H., Liao, T., Cheng, Z., Zhang, H., Wang, X., & Viswanath, P. (2026). TAO: Tolerance-aware optimistic verification for floating-point neural networks. EuroSys 2026, pp. 1515–1532, doi:10.1145/3767295.3803612

[5] TrueOpen. Logprob Majority-Consensus Verification (LMCV): A Low-Cost Execution-Verification Protocol for Open Inference Networks. September 2026. Paper: https://github.com/TrueOpen/lmcv-experiments/blob/main/paper/LMCV.md

[6] TrueOpen. Qwen3-8B BF16 Single-Sample Verifier Design (with raw run logs and data tables). September 2026. Report: https://github.com/TrueOpen/lmcv-experiments/blob/main/experiments/logprobs/reports/LLM-QWen3_8b_bf16_single_sample_verifier_params.md

[7] TrueOpen. Qwen3.6-35B-A3B 6000ws Worker-Verifier Logprob Comparison Experiment Report (with raw run logs and data tables). September 2026. Report: https://github.com/TrueOpen/lmcv-experiments/blob/main/experiments/logprobs/reports/qwen3_6_35b_a3b_6000ws_verifier_testing_report.md

[8] TrueOpen. Worker vs. Verifier Latency Benchmark Report (with raw run logs and data tables). September 2026. Report: https://github.com/TrueOpen/lmcv-experiments/blob/main/experiments/worker-verifier-latency/reports/worker_verifier_latency_benchmark_report.md

[9] TrueOpen. MoE Routed Experts Verifier Design (with raw run logs and data tables). September 2026. Report: https://github.com/TrueOpen/lmcv-experiments/blob/main/experiments/moe-routed-experts/report/moe_model_routed_experts_verifier.md

[10] Baser, O., Sadeghi, E., Wang, E., Alves, D. R., Kazemian, S., Kang, H., Chinchali, S. P., & Vishwanath, S. (2026). TensorCommitments: A lightweight verifiable inference for language models. arXiv:2602.12630

[11] Zamir, O. (2026). A note on non-composability of layerwise approximate verification for neural inference. arXiv:2602.15756

[12] Gong, C., Liu, B., & Li, M. (2026). Hollow-LLM attack: Computationally trivial weights in zero-knowledge verification of LLM inference. IEEE Symposium on Security and Privacy 2026. doi:10.1109/SP63933.2026.00258

[13] Guo, Y., Qu, W., Wu, L., Zhai, S., Wang, L. Z., Xu, M., Liu, Y., Yuan, B., Song, D., & Zhang, J. (2026). IMMACULATE: A practical LLM auditing framework via verifiable computation. arXiv:2602.22700

[14] Shafi Goldwasser, Yael Tauman Kalai, and Guy N. Rothblum. Delegating Computation: Interactive Proofs for Muggles. ACM STOC, 2008.

[15] Rūsiņš Freivalds. Fast Probabilistic Algorithms. MFCS 1979, Lecture Notes in Computer Science, vol. 74, pp. 57–69, 1979.

[16] TrueOpen. SLP Verifiable Inference: Proof-of-Concept Experiment Report (with raw run logs and data tables). September 2026. Report: https://github.com/TrueOpen/slp-experiments/blob/main/REPORT.md ; data repository: https://github.com/TrueOpen/slp-experiments ; paper: arXiv:2609.27367

[17] Zhu, J., Yin, H., Deng, P., Almeida, A., & Zhou, S. (2024). Confidential Computing on NVIDIA Hopper GPUs: A Performance Benchmark Study. arXiv:2409.03992

[18] Wang, W., Waqas, A. H., & Smith, B. (2026). Benchmarking Confidential GPU Inference on NVIDIA H100 under Intel TDX. arXiv:2607.19353

[19] Satoshi Nakamoto. Bitcoin: A Peer-to-Peer Electronic Cash System. 2008.

[20] Cosmos SDK. Cosmos SDK Architecture. Cosmos SDK v0.53 documentation.
