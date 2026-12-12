# Exercise 02 — MFU and Bottleneck Analysis (Solution)

Reference solution for
`lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-02-mfu-and-bottleneck-analysis.md`.

---

## 1. Solution overview

The exercise asks the learner to **measure and interpret model-FLOPs
utilisation (MFU) on a running training job**, identify the dominant
bottleneck, and write up the decision ("fix / live with it / change
the recipe") in a staff-reviewable memo. MFU is the standard
cluster-level efficiency number for large-model training and was
named as such in the PaLM technical report; HFU (hardware FLOPs
utilisation) is its sibling that charges the model for activation-
recomputation FLOPs [1].

The point is not to produce one more round of micro-optimisations.
The point is to make the training run's **compute efficiency,
communication efficiency, and I/O efficiency** legible to a staff
peer and to the sponsor — so decisions about whether to spend
engineering time on a kernel vs. whether to accept the current MFU
and proceed are made on numbers, not vibes.

The reference answer therefore:

- Fixes **definitions** for MFU and HFU and the six bottleneck
  categories the learner has to classify a run against.
- Walks a **measurement protocol** that produces an MFU number and
  a roofline / timeline that a staff peer can reproduce.
- Shows a **worked example** on a synthesised 70B-class run
  continuing from the parallelism recipe in exercise-01.
- Supplies a **rubric** and a short **validation protocol**.

> This solution is a framework. Do **not** copy the worked example's
> MFU numbers or bottleneck shares into a real memo — the whole
> point of the exercise is to measure *your* run and classify *your*
> bottleneck. The numbers in §2.3 are illustrative.

---

## 2. Worked answer

### 2.1 Vocabulary (fix this before any measurement)

- **Model FLOPs per step.** For a dense decoder-only transformer,
  the standard order-of-magnitude approximation is
  `F_model_step ≈ 6 · N · tokens_per_step` training FLOPs (one
  forward + one backward pass per token, no recompute). This is
  the number MFU charges against the device's peak throughput.
- **Hardware FLOPs per step.** The actual FLOPs the device issued,
  including activation recomputation during the backward pass.
  Recompute inflates hardware FLOPs by roughly the fraction of
  layers checkpointed; the ratio HFU / MFU is typically ≈ 1.33
  when every transformer block is checkpointed once per step.
- **Peak device throughput.** The per-device dense peak at the
  operating precision (e.g. bf16 / fp16 matmul peak), published by
  the vendor. Use the **dense tensor-core bf16 (or fp16) peak**
  that matches the matmul precision the kernel actually ran; using
  fp32 peak or sparsity-assisted peak produces a nonsense MFU.
- **MFU** = `F_model_step / (peak_device_throughput · wall_clock_step · devices)`.
  Dimensionless; "fraction of theoretical peak reached by the
  recipe". This is the single headline number the memo has to
  report [1].
- **HFU** = `F_hardware_step / (peak_device_throughput · wall_clock_step · devices)`.
  Always ≥ MFU. Reporting MFU without HFU hides the recompute cost.
- **Step time.** Wall-clock between two optimizer steps, median of
  a warm window (e.g. 200 steps, excluding the first ~50 to let
  caches, compilations, and nightly file-cache effects warm up).

### 2.2 The six bottleneck categories

Every training step is bottlenecked on one (or sometimes two) of
the following. The memo has to classify.

1. **Device compute (matmul-bound).** The device is at or near its
   advertised bf16 / fp16 matmul throughput. MFU is high (for the
   recipe class) and the roofline operating point sits on the
   compute line. Further wins come from kernel-level moves
   (FlashAttention-class attention kernels, better block tiling,
   fused ops) [2].
2. **Device memory bandwidth (HBM-bound).** The device issues
   enough ops but is waiting on HBM. Operating point sits on the
   roofline's bandwidth line; typical for attention without a
   fused kernel, for small batch sizes, or for operations with
   low arithmetic intensity [2].
3. **Intra-node interconnect (NVLink / NVSwitch).** TP collectives
   or expert all-to-alls saturate intra-node bandwidth. Symptom:
   step time grows roughly linearly with TP degree instead of
   staying flat [3].
4. **Inter-node interconnect (InfiniBand / RoCE).** FSDP / ZeRO
   all-gather / reduce-scatter, PP point-to-point, or data-parallel
   all-reduce saturates inter-node fabric. Symptom: step time
   grows with DP degree on a weak-scaling study, or FSDP's
   communication does not overlap with compute [4], [5].
5. **Pipeline bubble.** PP > 1 with too few micro-batches. Symptom:
   the per-stage compute time is normal, but a large fraction of
   wall-clock is spent in pipeline fill / drain [3].
6. **Host / I/O / data loader.** The GPU is idle waiting on CPU
   preprocessing, shuffled reads from storage, tokenization, or
   host-to-device transfers. Symptom: the timeline shows gaps
   between kernels that are not overlapped by compute; nvidia-smi
   shows GPU utilisation below 100 %; CPU is at 100 %.

Bottleneck classification is the whole point of the exercise: the
MFU number alone does not tell you what to fix.

### 2.3 Measurement protocol (reproducible)

A staff peer should be able to reproduce the MFU number and the
bottleneck classification in roughly an hour.

1. **Pin the operating point.** Note model shape, parallelism
   recipe (from exercise-01), micro-batch, grad-accum, sequence
   length, precision, and activation-checkpointing policy. Different
   operating points produce different MFU — the number without a
   configuration is useless.
2. **Warm the run.** Run at least 50 steps past the first optimizer
   step before taking a measurement window. First steps include
   kernel autotuning, allocator growth, and nightly file-cache
   fills; they are not representative.
3. **Measure step time.** Take the median of a window of 100–200
   consecutive warm steps. Report median and p95, not mean —
   medians are robust to stragglers; p95 captures tail behaviour.
4. **Compute MFU and HFU.** Use the formulas in §2.1 with the
   vendor dense-tensor-core peak at the operating precision.
   Report both; a gap of MFU ≈ 0.75 · HFU is typical for a recipe
   with block-level activation checkpointing.
5. **Produce a timeline.** Capture a 1–3-step profile with a
   per-kernel timeline (PyTorch profiler / Kineto, nsys / Nsight
   Systems, or the equivalent framework tool). The timeline is the
   evidence for the bottleneck classification; the MFU number is
   the headline.
6. **Compute communication-to-compute overlap.** For each
   collective (TP all-reduce, FSDP all-gather / reduce-scatter,
   PP send/recv, DP all-reduce), measure what fraction of its
   wall-clock time overlapped with a compute kernel. A collective
   that overlaps 0 % of the time is a direct step-time addition;
   one that overlaps ≥ 80 % is usually fine.
7. **Classify the bottleneck.** Walk §2.2 top-down and attach the
   timeline evidence for the chosen category.

### 2.4 Worked example — 70B-class on a 512-GPU reservation

**Setup.** Model and recipe from exercise-01: 70B dense decoder-
only, FSDP (DP = 64) + TP = 8 within node, bf16 weights, fp32 Adam,
activation checkpointing on all blocks, micro-batch = 2,
grad-accum = 4, sequence 8k. 512 H100-class devices.

**Step time.** Median 8.8 s/step over a 200-step warm window;
p95 9.5 s/step.

**Model FLOPs per step.** Tokens per step: `2 · 4 · 64 · 8192 ≈
4.2e6`. `F_model_step ≈ 6 · 7e10 · 4.2e6 ≈ 1.76e18` FLOPs.

**Peak throughput.** Vendor H100-class bf16 dense-tensor-core peak:
`P_device ≈ 9.9e14` FLOPs/s per device (illustrative). Cluster peak:
`512 · 9.9e14 ≈ 5.07e17` FLOPs/s. Theoretical FLOPs available in an
8.8 s step: `5.07e17 · 8.8 ≈ 4.46e18`.

**Sanity check.** `F_model_step ≈ 1.76e18 < 4.46e18 = P_cluster · step_time`,
so the arithmetic is internally consistent. If this check fails — as
it would if we reported a 2.8 s step at this FLOPs-per-step budget
and this peak — then the peak number, the FLOPs-per-step formula, or
the step time is wrong; fix the arithmetic before reporting MFU.

**MFU.** `MFU = F_model_step / (P_cluster · step_time) =
1.76e18 / 4.46e18 ≈ 0.39`. With block-level activation checkpointing,
`HFU ≈ 1.33 · MFU ≈ 0.52`. This sits inside the 0.35–0.50 operating
band typical for well-tuned large-model recipes on modern
interconnect [1], [3].

**Timeline evidence.** The profile shows:

| Phase | Share of step time | Notes |
|---|---|---|
| Matmul (QKV / output / MLP) | ~55 % | Flash-attention-class kernel on attention; standard tiled GEMM on MLP [2] |
| TP all-reduce (NVLink) | ~8 % | Overlaps ~60 % with compute |
| FSDP all-gather (IB) | ~15 % | Overlaps ~40 % with compute — the primary optimisation target |
| FSDP reduce-scatter (IB) | ~8 % | Overlaps ~50 % with compute |
| Activation recompute | ~10 % | Expected cost of block-level checkpointing (HFU / MFU ≈ 1.33) |
| Data loader / H2D | ~2 % | Fine; prefetcher keeps GPU warm |
| Other (optimizer, loss, bookkeeping) | ~2 % | — |

**Classification.** The dominant *non-compute* cost is the FSDP
all-gather on inter-node fabric, overlapping only ~40 % with
compute. Category 4 (inter-node interconnect). MFU is well below
what the compute line of the roofline permits; a fix is available.

**Decision (the one-paragraph output).**

> Current operating point: 70B FSDP + TP = 8 on 512 GPUs, bf16,
> micro-batch = 2, grad-accum = 4, sequence 8k. Measured MFU ≈ 0.39
> (median over 200 warm steps), HFU ≈ 0.52 (block
> checkpointing, HFU / MFU ≈ 1.33), step time 8.8 s median / 9.5 s p95. Dominant
> bottleneck: inter-node FSDP all-gather overlapping ~40 % with
> compute (category 4). Planned mitigations, in cost order:
> (a) enable PyTorch FSDP's `forward_prefetch` / `backward_prefetch`
> hints [4] and re-measure; (b) raise `micro_batch` from 2 to 4 so
> compute time per block grows and gives the all-gather more to
> overlap with (memory headroom check: still within the 10–20 %
> headroom budget from exercise-01); (c) if (a) and (b) move MFU
> less than 5 percentage points, re-open exercise-01 and consider
> dropping FSDP for ZeRO-2 + gradient checkpointing (less param
> shard, less all-gather volume) [5]. Kill criterion: if two
> consecutive checkpoints report MFU below the floor named in
> exercise-01, pause and convene the parallelism-recipe review.

### 2.5 Decision rationale

- **Why name the exact peak used?** Vendor peak numbers come in
  "dense bf16", "sparse bf16", "fp32", and "fp16-with-sparsity"
  flavours. Using the wrong one changes MFU by a factor of 2–4
  and is the modal cause of "our MFU is 15 %" surprise stories.
- **Why insist on HFU alongside MFU?** MFU hides recompute; a run
  that reports MFU = 0.45 and a run that reports HFU = 0.45 are
  not comparable. Both numbers in the memo.
- **Why classify before optimising?** Every bottleneck category has
  a different fix; a kernel optimisation applied to an inter-node-
  bound run moves nothing. The timeline is the evidence that the
  proposed fix will actually move MFU.
- **Why cite fused-attention and FSDP guidance explicitly?** Named
  references make the fix defensible to a staff peer. "We will
  swap attention to a block-wise fused kernel" is reviewable [2];
  "we will try to make attention faster" is not.
- **Why connect to NIST AI RMF?** The AI RMF's **MEASURE** function
  covers measurement at operation time; MFU is the training-systems
  MEASURE-level artefact for infrastructure efficiency [6]. The
  memo is the evidence that the training program is measuring, not
  just claiming.

### 2.6 Roofline framing (short, optional)

The roofline model places every kernel on a plot of arithmetic
intensity (FLOPs per byte of HBM read / written) vs. achievable
throughput. The run's operating point lives on the lower of the
two bounds: the horizontal line of device peak throughput, or the
sloped line of (HBM bandwidth) × (arithmetic intensity) [2]. The
memo does not have to produce a figure, but it has to say which
bound the step is pressing against: if the dominant kernel is on
the compute line, the fix is kernel-level; if it is on the
bandwidth line, the fix is fusion / tiling / precision changes.

---

## Implementation

The reference artefact is a **one-page MFU + bottleneck memo**,
not code. The step-by-step execution for a learner is:

1. Fix the definitions in §2.1 and write them at the top of the
   memo so reviewers do not have to recover peak-throughput
   assumptions.
2. Pin the operating point (model shape, parallelism recipe,
   micro-batch, grad-accum, sequence, precision, activation-
   checkpointing policy) by reference to exercise-01.
3. Warm the run, measure step-time median and p95 over 100–200
   warm steps, compute MFU and HFU, and sanity-check the arithmetic
   (`F_model_step < P_cluster · step_time`).
4. Capture a 1–3-step profile; build the per-phase share-of-step-
   time table in §2.4.
5. Classify the bottleneck against §2.2 and attach the timeline
   evidence.
6. Propose fixes in cost order (lowest engineering cost first) with
   predicted and measured MFU deltas; name a kill criterion that
   returns to exercise-01 for a recipe change.
7. Validate against §3 and score against §4 before circulating.

---

## 3. Validation steps

A finished MFU + bottleneck memo should pass all of these checks:

- [ ] Peak device throughput cited with precision and sparsity mode.
- [ ] MFU and HFU both reported, with the HFU / MFU ratio consistent
      with the checkpoint policy.
- [ ] Step time is a median of a warm window ≥ 100 steps, with p95.
- [ ] Operating point (parallelism recipe, micro-batch, grad-accum,
      sequence, precision) cross-references exercise-01.
- [ ] A per-phase share-of-step-time table is present (or
      equivalent timeline figure).
- [ ] Bottleneck is classified against one of the six categories
      in §2.2, with evidence.
- [ ] Each proposed fix has a predicted direction and magnitude for
      MFU; later: a measured delta after the fix lands.
- [ ] A kill criterion is named; it returns to exercise-01 if the
      recipe itself is wrong.

Reviewer check: ask three cold questions — "which peak number did
you use, and is it the right one for bf16 dense tensor cores?";
"what fraction of inter-node collective time overlaps with
compute?"; "if your top fix lands with no MFU delta, what do you
do next?". Answers should fall out of the memo.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing memo is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Definition hygiene** | MFU reported without definition | MFU defined, peak undefined | MFU + HFU with the exact peak cited | plus the arithmetic sheet reproduced inline |
| **Measurement discipline** | single-step time | mean over a warm window | median + p95 over ≥ 100 warm steps | plus a cold-start exclusion rule named |
| **Operating point** | implicit | parallelism degrees listed | full operating-point snapshot, cross-referenced to ex-01 | plus a "this measurement invalidates if X changes" clause |
| **Bottleneck classification** | not classified | named category, no evidence | named category with timeline evidence | plus a secondary category and its share of step time |
| **Fix proposal** | vague | fixes listed | fixes in cost order, each with predicted MFU delta | plus a kill criterion returning to ex-01 |
| **Roofline framing** | absent | mentioned | run's operating point placed on compute line vs. bandwidth line [2] | plus a prediction about which bound a specific fix will move |
| **Governance** | absent | MFU as a one-time number | MFU as an operational metric with cadence and owner | plus a trigger that escalates to the parallelism-recipe owner |

Reviewer heuristics:

- If the peak is unnamed, reject — the MFU number is unfalsifiable.
- If HFU is omitted, assume the author meant it and ask.
- If the bottleneck category has no timeline evidence, reject — the
  memo is speculation.
- If "fixes" are kernel-level while the bottleneck is inter-node,
  reject — the memo is debugging the wrong layer.

---

## 5. Common mistakes

- **Using fp32 or sparse peak throughput.** Peak numbers are
  precision-and-sparsity specific; using the wrong one changes MFU
  by factors of 2–8. State the exact peak.
- **Reporting MFU without HFU.** A high MFU with aggressive
  recompute is less efficient than it looks; HFU is the honest
  companion.
- **Measuring step one.** First steps include compilation,
  autotuning, and allocator growth. Always warm.
- **Mean instead of median.** Means are pulled by occasional
  straggler steps. Median + p95 is the right reporting.
- **Classifying from intuition.** "It must be communication" is
  not evidence. The timeline is evidence.
- **Optimising the wrong layer.** Writing a fused attention kernel
  for a run that is bottlenecked on FSDP all-gather moves nothing.
  The bottleneck classification determines the layer of the fix.
- **Reporting MFU with no operating point.** An MFU number without
  the parallelism recipe, micro-batch, grad-accum, sequence length,
  and precision cannot be compared or reproduced.
- **No governance cadence.** MFU measured once at run-start and
  never again. MFU drifts as the data mixture changes, as sequence
  length scales, and as the fabric degrades under failures (see
  exercise-03).

---

## 6. References

- [1] PaLM technical report — the canonical reference for MFU
  (model FLOPs utilisation) as a reporting metric for large-model
  training, and for the MFU vs. HFU distinction.
  arXiv:2204.02311. <https://arxiv.org/abs/2204.02311>.
- [2] FlashAttention — fused, IO-aware attention kernels and the
  attention-side roofline argument the memo uses to justify
  kernel-level fixes when HBM bandwidth is the bound.
  <https://github.com/Dao-AILab/flash-attention>.
- [3] NVIDIA Megatron-LM — reference for the parallelism recipe
  context and the pipeline-bubble / TP-intra-node arguments the
  bottleneck classification depends on.
  <https://github.com/NVIDIA/Megatron-LM>.
- [4] PyTorch FSDP documentation — reference for FSDP's all-gather
  / reduce-scatter communication semantics and for the prefetch
  hints used to improve overlap with compute.
  <https://pytorch.org/docs/stable/fsdp.html>.
- [5] DeepSpeed ZeRO — reference for ZeRO stages 1/2/3 as an
  alternative sharding regime when FSDP's communication volume is
  the binding constraint.
  <https://www.deepspeed.ai/>.
- [6] NIST AI Risk Management Framework (AI RMF 1.0) — the
  **MEASURE** function covers measurement at operation time; this
  memo is the training-systems MEASURE-level artefact for
  infrastructure efficiency.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- Related: exercise-01 (parallelism recipe) — the memo here
  measures the recipe chosen there.
- Related: exercise-03 (failure mode budget) — MFU regressions
  under fabric or storage degradation are a failure mode with its
  own budget.
- Learning file:
  `lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-02-mfu-and-bottleneck-analysis.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
