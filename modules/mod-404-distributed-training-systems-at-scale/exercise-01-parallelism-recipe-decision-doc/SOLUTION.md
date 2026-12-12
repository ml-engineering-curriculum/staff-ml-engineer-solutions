# Exercise 01 — Parallelism Recipe Decision Doc (Solution)

Reference solution for
`lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-01-parallelism-recipe-decision-doc.md`.

---

## 1. Solution overview

The exercise asks the learner to pick a **parallelism recipe** for a
large training run and defend it in writing. "Parallelism recipe"
means the specific combination of data parallel (DP), tensor /
model parallel (TP), pipeline parallel (PP), sequence or context
parallel (SP / CP), expert parallel (EP for MoE), and sharded
optimizer / ZeRO-style memory partitioning (FSDP / ZeRO-3) that the
run will use, together with the degree assigned to each.

The point is not to re-derive the arithmetic of Megatron-style
tensor parallelism. The point is to pick a recipe whose **memory
math, communication math, and operational complexity** are all
consistent with the cluster the run will actually land on, and to
write the trade-offs down **before** anyone launches a 1000-node
job and watches it OOM at step 7.

The reference answer therefore:

- Fixes a **decision framework** (model + cluster shape → memory
  budget → parallelism degrees → communication check → operational
  cost) the learner uses to go from a one-line training ask to a
  one-page parallelism memo.
- Shows a **worked example** on a synthesised 70B-class dense
  decoder-only pre-training problem on a 512-GPU reservation.
- Supplies a **rubric** and a short **validation protocol** a staff
  peer can run on the memo in roughly 30 minutes.

> This solution is a framework. Do **not** copy the worked example's
> numbers into a real parallelism memo — the whole point of the
> exercise is to run the arithmetic on *your* model, *your* cluster,
> and *your* interconnect. The numbers in §2.3 are illustrative.

---

## 2. Worked answer

### 2.1 Vocabulary (fix this before any arithmetic)

Write these at the top of the memo so reviewers do not have to
recover them:

- **DP** — data parallel degree. Replicates the model; splits the
  global batch across replicas; collective is an all-reduce (or a
  reduce-scatter + all-gather for FSDP / ZeRO) on gradients /
  weights.
- **TP** — tensor parallel degree. Splits individual matmuls across
  devices (column- or row-parallel linear layers). Collective is an
  all-reduce (or all-gather + reduce-scatter) inside every
  transformer block; bandwidth-sensitive. In Megatron-LM, TP is
  canonically kept **within a single NVLink / NVSwitch node** so the
  per-block collectives stay on the fast fabric [1].
- **PP** — pipeline parallel degree. Splits the model by layers into
  stages; micro-batches flow through the pipeline. Introduces a
  **pipeline bubble** whose relative cost falls as the number of
  micro-batches grows; interleaved / 1F1B schedules reduce it [1].
- **SP / CP** — sequence or context parallel degree. Splits the
  sequence dimension so activation memory of long contexts fits.
  Communication pattern is additional reduce-scatters / all-gathers
  along the sequence axis.
- **EP** — expert parallel degree (MoE). Splits experts across
  devices; adds an all-to-all for token routing.
- **FSDP / ZeRO-3** — fully sharded data parallel (PyTorch) /
  ZeRO stage 3 (DeepSpeed). Shards parameters, gradients, and
  optimizer state across the DP group; reconstructs weights on
  demand with an all-gather, then frees them after the backward
  pass [2], [3].
- **Global batch size (GBS)** — the number of tokens the optimizer
  sees per step. `GBS = micro_batch × grad_accum × DP`.

Two derived quantities the memo must state:

- **Parallelism product.** `DP · TP · PP · EP · CP = total devices`.
  If this is not an integer divisor of the reservation, the recipe
  is wrong before the arithmetic starts.
- **Memory headroom.** Parameter + gradient + optimizer-state +
  activation memory on the worst-loaded rank must leave 10–20 %
  headroom for workspace, fragmentation, and kernel scratch; a
  recipe that fits exactly in VRAM on paper will OOM on first
  compile.

### 2.2 Decision framework (six steps)

Every parallelism memo answers these six questions, in order.
Skipping one is the usual way parallelism recipes go wrong.

1. **What model shape are we training?** Parameters N, hidden size
   `d`, number of layers `L`, number of attention heads `h`, head
   dim `d_h`, vocab `V`, sequence length `s`, precision of the
   weights and optimizer states. These drive every memory estimate
   downstream.
2. **What cluster shape are we training on?** Number of devices, VRAM
   per device, intra-node fabric (NVLink / NVSwitch) bandwidth,
   inter-node fabric (InfiniBand / RoCE) bandwidth, nodes per rack,
   topology (dragonfly / fat-tree / rail-optimized). The three
   bandwidths — intra-node, inter-node, and host↔device — are not
   interchangeable; the recipe has to pin which collective rides on
   which fabric.
3. **Does the model fit?** Compute the per-rank memory under a
   candidate `(DP, TP, PP, CP, EP, FSDP-on/off)` tuple at the
   intended micro-batch and sequence length. Include activation
   memory with and without activation checkpointing; name the
   checkpointing policy. If it does not fit with 10–20 % headroom,
   adjust (first) the parallelism degrees, (second) the micro-batch,
   (third) the sequence length — in that order.
4. **Does the communication fit?** For each collective, estimate the
   per-step bytes moved and the fabric it rides on. Pin TP collectives
   to intra-node fabric. Pin DP / FSDP collectives to inter-node
   fabric where they can overlap with compute. Pin PP point-to-point
   to inter-node fabric and estimate the bubble. If any collective
   saturates its fabric, the recipe is bandwidth-bound regardless of
   FLOPs.
5. **Does the global batch size make sense?** The optimizer's
   effective batch size (in tokens) has to be inside the stable
   range for the recipe at this N and D (reference mod-403
   exercise-01 for the scoping constraint). If DP or `grad_accum`
   is set to make the arithmetic work, flag it.
6. **What is the operational cost?** Degrees > 1 along PP and EP
   dominate operational surface area — checkpoint sharding, elastic
   recovery, imbalance, and mid-run reshape are all harder with PP
   and EP. If two recipes are within ~10 % on throughput, pick the
   simpler one.

### 2.3 Worked example — 70B-class on a 512-GPU reservation

**Business ask (synthesised).** Pre-train a 70B-class dense
decoder-only transformer on a reserved 512-H100-class reservation
with NVLink / NVSwitch within an 8-GPU node and InfiniBand between
nodes. Sequence length 8k, bf16 weights, fp32 optimizer state (Adam
moments). Context length will scale to 32k later in the run.

**Step 1 — model shape.** N ≈ 7e10, L ≈ 80, d ≈ 8192, h ≈ 64,
d_h = 128, V ≈ 1.3e5, s = 8192, precision bf16 weights / fp32 Adam.

**Step 2 — cluster shape.** 64 nodes × 8 GPUs = 512 devices. Intra-
node fabric via NVLink / NVSwitch (high bandwidth, all-to-all
inside the node). Inter-node fabric via InfiniBand. Nodes are
grouped on rails; the storage tier is a separate network.

**Step 3 — does it fit?** For a dense 70B at bf16 with fp32 Adam
moments: parameters ≈ 2 bytes × 7e10 ≈ 140 GB, gradients ≈ 140 GB,
optimizer state ≈ 8 × 7e10 ≈ 560 GB (fp32 m, v) — total ≈ 840 GB
of model state per replica, well past a single device's VRAM. The
recipe therefore has to shard model state. Candidate recipes
(illustrative):

| Recipe | DP | TP | PP | CP | FSDP | Rationale |
|---|---|---|---|---|---|---|
| A: pure FSDP | 512 | 1 | 1 | 1 | on | Simplest; one global all-gather / reduce-scatter per step across 512 devices on IB. Communication volume per step is a full copy of the sharded weights plus gradients. |
| B: FSDP + TP within node | 64 | 8 | 1 | 1 | on | TP = 8 inside the node on NVLink; FSDP across 64 nodes on IB. Keeps TP collectives off IB; FSDP volume halves relative to recipe A because each FSDP shard now holds 1/8 the params per rank. |
| C: 3D (DP × TP × PP) | 8 | 8 | 8 | 1 | off | TP = 8 within node; PP = 8 across 8 node-groups; DP = 8 across remaining nodes. No FSDP. Classic Megatron-LM 3D recipe [1]. |
| D: TP + PP + FSDP | 8 | 8 | 8 | 1 | on | Add FSDP on the DP axis of recipe C to shard optimizer state across DP = 8. |

**Step 4 — communication check.**

- Recipe A puts the full FSDP all-gather / reduce-scatter on IB.
  For a 70B model at bf16 this is tens of GB per step across the
  whole reservation; it will overlap with compute poorly and
  dominate step time.
- Recipe B keeps TP's all-reduces on NVLink and pushes a smaller
  FSDP volume across IB. Typically the best "simple" recipe for a
  70B at this cluster size and is the one Megatron-LM's own guidance
  recommends — TP within a node, DP (or FSDP) across nodes [1].
- Recipe C removes FSDP entirely, which means the full optimizer
  state has to fit under `(TP · PP)` sharding. At TP = 8, PP = 8
  the per-rank Adam state is ≈ 560 / 64 ≈ 8.75 GB — fine. The
  pipeline bubble is the new risk; it has to be tamed with enough
  micro-batches (interleaved 1F1B typically needs `micro_batches ≥
  4 · PP`).
- Recipe D is C + FSDP on DP = 8, further sharding optimizer state.
  Extra all-gather / reduce-scatter cost on DP but cheaper memory
  headroom; useful if sequence length will grow to 32k.

**Step 5 — global batch size.** If `micro_batch = 2`,
`grad_accum = 4`, the recipes give these global batches in tokens:

| Recipe | DP | GBS (sequences) | GBS (tokens at s=8192) |
|---|---|---|---|
| A | 512 | 4096 | ≈ 3.4e7 |
| B | 64 | 512 | ≈ 4.2e6 |
| C | 8 | 64 | ≈ 5.2e5 |
| D | 8 | 64 | ≈ 5.2e5 |

Recipe A's global batch is uncomfortably large and flattens the
optimizer's effective step size. Recipes C and D have small DP and
therefore need `grad_accum` cranked up to reach a target GBS; that
is fine but makes the pipeline bubble analysis depend on the
grad-accum micro-batch count.

**Step 6 — operational cost.** Recipes C and D introduce PP, which
means a layered checkpoint and a non-trivial elastic-reshape story
(exercise-04). Recipe B has only DP + TP, which is operationally
much simpler. Unless C / D are materially faster, prefer B.

**Decision (the one-paragraph output).**

> We will train the 70B dense decoder-only model on 512 H100-class
> devices using **FSDP (DP = 64) with TP = 8 within each node**
> (recipe B), bf16 weights, fp32 Adam, activation checkpointing on
> all attention and MLP blocks, `micro_batch = 2`, `grad_accum = 4`
> (GBS ≈ 4.2e6 tokens per step). TP collectives are pinned to
> NVLink / NVSwitch inside the 8-GPU node per Megatron-LM
> guidance [1]; FSDP's reduce-scatter + all-gather rides inter-node
> on InfiniBand and overlaps with compute per PyTorch FSDP guidance
> [2]. When sequence length scales to 32k, we add sequence /
> context parallelism CP = 2 inside the node (dropping effective
> TP to 4 for the attention-heavy path); the parallelism-product
> constraint remains satisfied (`DP · TP · CP = 512`). Operational
> cost: no PP, no EP, no mid-run reshape; sharded-state checkpoints
> as specified in exercise-04. Named kill criteria: MFU < 30 % of
> theoretical for two consecutive checkpoints (see exercise-02),
> activation OOM on context scaling (fallback to CP = 4).

### 2.4 Decision rationale

- **Why keep TP inside the node?** TP's all-reduce is in the inner
  loop of every transformer block and is latency-sensitive; NVLink
  / NVSwitch intra-node bandwidth is an order of magnitude or more
  larger than inter-node IB / RoCE on typical cluster designs.
  Pinning TP to intra-node fabric is the single highest-leverage
  rule in the memo and is called out directly in the Megatron-LM
  parallelism docs [1].
- **Why prefer FSDP + TP over 3D (TP + PP + DP)?** Pipeline parallel
  introduces the bubble, the micro-batch coupling, and a layered
  checkpoint — all operational surface area. When FSDP + TP fits
  memory and communication budget, the operational savings outweigh
  the extra FSDP collective volume [2], [3].
- **Why name the parallelism-product constraint explicitly?** Because
  `DP · TP · PP · CP · EP = total devices` is a hard constraint and
  fractional degrees are not possible; forgetting it is the modal
  "my recipe does not launch" bug.
- **Why plan for sequence scaling at the start?** Activation memory
  grows roughly linearly with sequence length at attention and
  linearly with sequence length on the MLP path; if the plan is to
  move from 8k → 32k mid-run, the recipe has to contain a CP step
  so the move does not require a global reshape.
- **Why tie the memo to NIST AI RMF?** The AI RMF's **MAP** function
  covers scoping technical constraints at design time; the
  parallelism memo is the training-systems artefact that satisfies
  MAP for the training run's infrastructure choices [4].

### 2.5 Arithmetic sheet (reviewers use this)

A reviewer should be able to verify the memo's arithmetic in under
five minutes.

```
# Parallelism product
DP · TP · PP · CP · EP  = total_devices        # hard constraint

# Per-rank model-state memory (bf16 weights, fp32 Adam m & v, gradients)
bytes_per_param  = 2 (bf16) + 2 (bf16 grad) + 4 (fp32 m) + 4 (fp32 v) = 12
model_state_per_rank_GB
  = N · 12 / (TP · PP · (FSDP ? DP : 1)) / 1e9

# Per-rank activation memory (very rough; checkpointing reduces the
# constant factor, not the L-scaling, because one boundary input is
# retained per checkpointed block)
# Full activations (no checkpointing):
#   ~ k_full · s · d · L · micro_batch · bytes_per_act / (TP · CP)
#   where k_full ≈ 10–20 captures the intermediate tensors per block
# With block-level activation checkpointing (one block per segment):
#   ~ s · d · L · micro_batch · bytes_per_act / (TP · CP)
#   constant factor drops by ~k_full×, but memory still scales with L

# Communication per step (per rank, order of magnitude)
# FSDP's all-gather reconstructs the TP/PP-local *unsharded parameters*
# across the DP group; only bf16 weights and gradients are communicated,
# not the fp32 Adam moments (those stay sharded). Per-rank FSDP volume
# is therefore ≈ the unsharded-params size at (TP, PP) — it does NOT
# shrink as 1 / DP.
TP_bytes_per_block         = ~ 2 · micro_batch · s · d · bytes  (all-reduce)
FSDP_params_per_TP_PP_rank = N · 2 (bf16 weights) / (TP · PP)
FSDP_bytes_per_step        = ~ 2 · FSDP_params_per_TP_PP_rank
                                 (all-gather weights + reduce-scatter grads;
                                  fp32 m / v are not gathered)
PP_bytes_per_step          = ~ 2 · s · d · bytes per boundary (send/recv)
```

If the sum of per-step communication bytes on any fabric exceeds
what that fabric can deliver in the time that compute takes, the
step is bandwidth-bound; the recipe is wrong until the fabric or
the degrees are changed.

### 2.6 Fallback and migration plan

Every parallelism memo names a **fallback** recipe to use if the
primary fails on first launch (OOM, deadlock, MFU floor miss).
The fallback is typically a factor-of-2 shift in the direction of
"more sharding, less throughput": add activation checkpointing
everywhere, double TP (if the node still has fabric headroom),
drop micro-batch to 1, or switch from FSDP to FSDP + offload.
Document the fallback inline so the on-call responder is not
inventing it at 3 a.m.

---

## Implementation

The reference artefact is a **one-page parallelism memo**, not
code. The step-by-step execution for a learner is:

1. Fix the vocabulary in §2.1; write symbols and units at the top
   of the memo.
2. Walk the six-step framework in §2.2 end-to-end — model shape,
   cluster shape, memory fit, communication fit, global batch
   sanity, operational cost.
3. Present at least two candidate recipes side-by-side (as in
   §2.3) so reviewers can see the trade-off, not just the chosen
   answer.
4. Reproduce the arithmetic sheet in §2.5 inline so any reviewer
   can verify memory and communication budgets in under five
   minutes.
5. Name a **fallback recipe** (§2.6) the on-call responder can
   switch to on first-launch failure.
6. Validate against §3 and score against §4 before circulating;
   cross-reference exercise-02 (MFU / bottleneck analysis) and
   exercise-04 (checkpoint strategy) for the downstream
   invariants.

The output artefact is a single page. No code is produced by this
exercise.

---

## 3. Validation steps

A finished parallelism memo should pass all of these checks:

- [ ] Model shape (N, L, d, h, d_h, V, s, precision) is stated
      numerically.
- [ ] Cluster shape (devices, VRAM, intra-node fabric, inter-node
      fabric) is stated numerically.
- [ ] Parallelism degrees (DP, TP, PP, CP, EP, FSDP on/off) are
      stated, and `DP · TP · PP · CP · EP = total_devices`.
- [ ] Per-rank model-state and activation memory are estimated,
      with 10–20 % headroom.
- [ ] TP collectives are pinned to intra-node fabric; FSDP / DP
      collectives are pinned to inter-node fabric.
- [ ] Global batch size in tokens is stated.
- [ ] A fallback recipe is named (§2.6).
- [ ] Downstream exercises (02, 04) are referenced for MFU and
      checkpoint cadence invariants.
- [ ] No recipe uses PP without naming the bubble-tame strategy
      (interleaved 1F1B, micro-batch count target) [1].

Reviewer check: ask the author three cold questions — "if we lost
one node mid-run, which degree reshapes?"; "which collective is on
NVLink and which is on IB?"; "what is the fallback recipe at hour
2?". Answers should fall out of the memo without hesitation.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing memo is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Framing** | degrees stated without justification | model + cluster shape present | both plus the parallelism-product constraint named | plus a named owner for each degree choice |
| **Memory fit** | no estimate | estimate present, no headroom | per-rank memory with 10–20 % headroom | plus activation-checkpointing policy spelled out |
| **Communication fit** | no estimate | one fabric considered | TP on intra-node, DP/FSDP on inter-node, PP (if any) on inter-node, with per-step byte estimates | plus overlap-with-compute argument [2] |
| **Recipe comparison** | one recipe only | two recipes named, no comparison | two or more recipes compared on memory + comm + GBS + ops | plus explicit "if we lose X, we fall back to Y" |
| **Global batch sanity** | GBS not stated | GBS stated, not justified | GBS in tokens, tied to the scoping memo (mod-403 ex-01) | plus a note on effective batch stability |
| **Operational cost** | ignored | acknowledged | PP / EP operational cost named; simpler recipe preferred when within ~10 % throughput | plus an elastic / checkpoint cross-reference (exercise-04) |
| **Fallback** | absent | named vaguely | a specific named fallback recipe for first-launch failures | plus a kill criterion that triggers the fallback |

Reviewer heuristics:

- If TP > 1 crosses the node boundary without a reason, reject.
- If PP > 1 appears without a bubble-tame plan, reject.
- If `DP · TP · PP · CP · EP ≠ total_devices`, reject; the recipe
  will not launch.
- If activation memory is ignored, reject; it dominates on long
  contexts.

---

## 5. Common mistakes

- **TP crossing the node boundary.** The per-block all-reduce is
  the inner loop and is bandwidth-sensitive; crossing from NVLink
  / NVSwitch onto IB / RoCE collapses MFU regardless of what the
  rest of the recipe says [1].
- **Picking FSDP blindly.** FSDP's all-gather / reduce-scatter is
  cheaper than a classic DP all-reduce only when overlapped with
  compute; if the model's compute-per-step is too small (small
  models, long communication), FSDP can be *worse* than plain DP
  with no sharding [2], [3].
- **Ignoring activation memory.** Parameter memory is easy to
  estimate; activation memory under long sequences is the one that
  OOMs. The memo has to name the activation-checkpointing policy
  and the per-rank activation estimate.
- **PP without a bubble plan.** PP without enough micro-batches
  spends a non-trivial fraction of wall-clock in the bubble;
  without interleaved / 1F1B, PP = 8 is often slower than PP = 1
  with FSDP [1].
- **Parallelism product that does not match the reservation.**
  `DP · TP · PP · CP · EP` has to equal the device count exactly;
  fractions do not exist.
- **Global batch size as an accident.** GBS is set to make the
  arithmetic close; it is not tied to the scoping memo's quality
  target. Fix GBS in tokens and back-solve `grad_accum`.
- **No fallback recipe.** First launches fail more often than the
  reservation plan expects; the on-call responder needs a named
  recipe they can switch to without re-deriving the memo.
- **Treating MFU as a separate exercise.** MFU and bottleneck
  analysis (exercise-02) is downstream of this recipe; the memo
  has to cite the MFU floor it will be measured against so the
  recipe is falsifiable.

---

## 6. References

- [1] NVIDIA Megatron-LM — canonical reference for tensor-parallel
  and pipeline-parallel training of transformers at scale, and for
  the "keep TP within the NVLink / NVSwitch node" guidance.
  <https://github.com/NVIDIA/Megatron-LM>.
- [2] PyTorch FSDP (Fully Sharded Data Parallel) documentation —
  reference for parameter / gradient / optimizer-state sharding and
  for the overlap-with-compute semantics of all-gather / reduce-
  scatter.
  <https://pytorch.org/docs/stable/fsdp.html>.
- [3] DeepSpeed ZeRO — reference for ZeRO stages 1/2/3 as the
  Microsoft-side formulation of the same sharding idea; included
  because many memos still cite ZeRO rather than FSDP.
  <https://www.deepspeed.ai/>.
- [4] NIST AI Risk Management Framework (AI RMF 1.0) — the **MAP**
  function covers scoping technical constraints at design time; the
  parallelism memo is the training-systems artefact that satisfies
  MAP for the infrastructure choices behind a training run.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- Related: mod-403 exercise-01 (Chinchilla scoping memo) — the
  (N, D, C) targets flow into the global-batch-size sanity check
  here.
- Related: exercise-02 (MFU and bottleneck analysis), exercise-04
  (cluster reserve and checkpoint strategy) in this module — the
  parallelism recipe is falsified by MFU floors in ex-02 and
  constrains the checkpoint strategy in ex-04.
- Learning file:
  `lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-01-parallelism-recipe-decision-doc.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
