# Exercise 04 — Cluster Reserve and Checkpoint Strategy (Solution)

Reference solution for
`lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-04-cluster-reserve-and-checkpoint-strategy.md`.

---

## 1. Solution overview

The exercise asks the learner to size the **cluster reservation**
(primary + spares + ablation capacity) and set the **checkpoint
strategy** (cadence, storage tiering, async vs. sync, retention,
integrity) for a multi-week large-model training run. The two
decisions are joined at the hip: the reservation determines whether
spares exist to swap into; the checkpoint strategy determines how
fast swaps return the run to progress. Together they set the MTTR
number the failure budget in exercise-03 has to assume.

The point is not to re-derive async-checkpointing math. The point
is to make the **reservation shape, checkpoint cadence, and
checkpoint verification** consistent with the failure budget
(exercise-03), the parallelism recipe (exercise-01), and the
hand-off contract (exercise-05) — so the training program can meet
its schedule under expected failures.

The reference answer therefore:

- Fixes a **reservation-sizing framework** — training reserve,
  spares, ablation lane, and headroom — with a rule for each.
- Fixes a **checkpoint-strategy framework** — cadence, storage
  tiers, async vs. sync, retention, verification.
- Walks a **worked example** on the synthesised 70B / 512-GPU run
  continued from exercises 01–03.
- Supplies a **rubric** and a short **validation protocol**.

> This solution is a framework. Do **not** copy the worked example's
> cadences and retention counts into a real plan — the exercise is
> to run the arithmetic on *your* cluster, *your* storage tier, and
> *your* failure history. The numbers in §2.3 are illustrative.

---

## 2. Worked answer

### 2.1 Vocabulary (fix this before any arithmetic)

- **Primary reserve.** The nodes doing forward progress (DP · TP ·
  PP · CP · EP from exercise-01). Sized by the parallelism recipe.
- **Spare pool.** Idle (or background-task) nodes pre-warmed so a
  failed node can be swapped in **without re-provisioning**. A
  spare is only useful if it is pre-provisioned with the same
  image, drivers, and image / data mounts as the primary.
- **Ablation lane.** A smaller reservation running in parallel for
  the ablation sequencing (see mod-403 exercise-03); separate from
  primary spares because its scheduling behaviour is different.
- **Headroom.** Extra capacity reserved for unplanned uses:
  reruns, late-arriving safety ablations, a cluster-wide
  reconfiguration window.
- **Checkpoint.** A persisted snapshot of {model weights, optimizer
  state, RNG state, schedule state, tokenizer and config hashes,
  data-loader iterator state}. A checkpoint that does not include
  all of these is not a resumption checkpoint; it is a weights-only
  export.
- **Sharded checkpoint.** A checkpoint saved in parallel across all
  DP / TP / PP / FSDP ranks as independent files. Scales write
  throughput with the parallelism and is the only workable format
  at 10s–100s of billions of parameters; PyTorch DCP (distributed
  checkpoint) and similar frameworks are the canonical reference
  implementations [1].
- **Async checkpointing.** The forward pass continues while the
  checkpoint is being written out. Requires a "copy to pinned
  host buffer, flush asynchronously to storage" protocol so that
  compute does not block on storage. Published results show this
  can bring the amortised checkpoint cost on large models close to
  zero relative to naive synchronous writes [2].
- **Cadence.** The step interval between checkpoints. Trades write
  cost against lost-work on failure.
- **Retention policy.** How many recent checkpoints and how many
  milestones to keep. Needed because at 100s of GB per checkpoint,
  the storage bill is non-trivial.
- **MTTR_recovery.** Detection + stop + swap + re-init + resume
  from checkpoint. The resume-from-checkpoint component is what
  this exercise controls.

### 2.2 Reservation-sizing framework (four rules)

1. **Primary = `DP · TP · PP · CP · EP`.** The parallelism product
   from exercise-01. Not optional.
2. **Spare pool ≥ 2 × expected failures per MTTR window.** From the
   failure-budget arithmetic in exercise-03. If the budget expects
   one hard device failure per day at MTTR ≈ 45 min, keep enough
   spares that two concurrent failures do not pause the run.
   Spares have to be **pre-warmed** (correct image, drivers, data
   and image mounts); a spare that requires re-provisioning is not
   a spare for MTTR purposes.
3. **Ablation lane is a separate reservation.** Ablation work
   (exercise-03 in mod-403) runs on different cadences and would
   otherwise compete with the primary for scheduling, driver, and
   storage resources. Do not multiplex.
4. **Headroom = 10 % of primary.** A buffer for unplanned reruns,
   late-arriving safety ablations, or a cluster-wide driver /
   kernel upgrade window. If a reservation has zero headroom, the
   first unexpected ask collides with the primary.

### 2.3 Checkpoint-strategy framework (five rules)

1. **Cadence from the failure budget.** Expected lost-work per
   failure ≤ `cadence_minutes`. Set cadence so the budgeted hard-
   failure rate times the half-interval (≈ expected work lost per
   failure = cadence / 2) is below the per-week downtime budget
   from exercise-03.
2. **Sharded + async by default.** Checkpoint writes at modern
   scale are only tolerable as parallel, sharded writes with a
   compute-overlapping async flush [1], [2]. A sync, monolithic
   write to a single POSIX file is not a plan.
3. **Two tiers.** Hot tier (node-local NVMe, or pod-local shared
   NVMe) for **resume**; cold tier (object store) for
   **archival**, versioned, and integrity-verified. Resume from
   hot; archive from hot to cold asynchronously. Many cloud ML
   services expose managed checkpointing primitives that sit on
   this exact model [3].
4. **Retention: last-K + milestones.** Keep the last K (e.g. 3)
   full checkpoints in the hot tier for fast rollback; keep a
   milestone every N steps (e.g. every 10 % of the run) in the
   cold tier for long-term rollback, forensics, and the hand-off
   in exercise-05. Garbage-collect everything else.
5. **Verify after write; attest on read.** Every checkpoint must
   (a) complete a successful read-back of a random shard before
   it counts as "written", and (b) record a hash the hand-off
   contract (exercise-05) attests against. A silently truncated
   checkpoint is worse than no checkpoint.

### 2.4 Worked example — 70B-class on a 512-GPU reservation

**Setup.** 70B dense decoder-only from exercises 01–03. Planned
wall-clock 21 days. Failure budget: ~4 hours wasted / week
(exercise-03).

**Reservation shape.**

| Lane | Nodes | GPUs | Rule | Rationale |
|---|---|---|---|---|
| Primary | 64 | 512 | §2.2 rule 1 | FSDP (DP = 64) × TP = 8 from exercise-01 |
| Spare pool | 4 | 32 | §2.2 rule 2 | Budgeted ≈ 1 device failure / day, MTTR ≈ 45 min → keep 2× concurrent failure headroom; 4 pre-warmed nodes allow swapping without hitting the fabric topology constraint (TP = 8 is node-local, so swaps are whole-node) |
| Ablation lane | 8 | 64 | §2.2 rule 3 | Separate reservation for mod-403 exercise-03 ablations |
| Headroom | 7 | 56 | §2.2 rule 4 | ~10 % of primary for unplanned reruns / upgrades |
| **Total reserved** | **83** | **664** | — | — |

**Checkpoint strategy.**

For the selected FSDP (DP = 64) × TP = 8 recipe from exercise-01,
model-state per rank ≈ `70e9 · 12 / (64 · 8) ≈ 1.64 GB`. Across all
512 ranks this is ~840 GB of sharded checkpoint per write (one copy
of the full bf16 weights + bf16 grads + fp32 Adam m / v, distributed
across the reservation).

- **Cadence.** 20 minutes between checkpoints. Expected lost work
  per hard-device failure ≈ cadence / 2 = 10 minutes. Expected
  hard-device failures / week ≈ 7 (from exercise-03's budget).
  Expected weekly wasted wall-clock from this component ≈
  70 minutes. The failure budget allows ~4 hours / week; cadence
  = 20 minutes leaves slack for the other failure classes.
- **Format.** Sharded (PyTorch DCP or framework equivalent) with
  async flush [1], [2]. Compute does not block on storage.
- **Hot tier.** Pod-local NVMe striped across the primary
  reservation's nodes. Write throughput scales with node count;
  an ~840 GB checkpoint at, e.g., 20 GB/s aggregate completes in
  well under a minute; the amortised blocking-fraction with async
  flush is near zero.
- **Cold tier.** Object store, versioned, immutable. Async pipeline
  copies every N-th hot checkpoint to cold.
- **Retention.** Hot: last 3 full checkpoints. Cold: a milestone
  every 10 % of wall-clock (≈ every 2 days). GC the rest.
- **Verification.** After each write, a different rank reads a
  random shard back and validates. Cold uploads record a SHA-256
  manifest; the hand-off in exercise-05 attests against this.

**Kill criterion.** If checkpoint write latency exceeds 2× the
baseline median for 3 consecutive writes, pause the run and
inspect the storage tier before it degrades further. If verify-
after-write fails on any checkpoint, pause and investigate before
the next cadence tick.

### 2.5 Decision rationale

- **Why spares before cadence?** Because the MTTR of a failure is
  the floor on how fast cadence can meaningfully be. Faster
  cadence than MTTR buys nothing; faster cadence than *write
  overlap* actively hurts throughput.
- **Why sharded + async is the only sane default?** A monolithic
  sync write of multi-TB state through a single rank blocks compute
  and serialises through a single storage client. Sharded DCP +
  async flush is the primitive every current large-model framework
  exposes [1], [2].
- **Why two tiers and not one?** Hot is for *recovery*: read-back
  has to be fast, and pod-local NVMe delivers. Cold is for
  *archival*: immutability and integrity matter more than latency,
  and object storage is designed for those. A single tier either
  under-performs hot or under-protects cold.
- **Why "verify after write"?** Silent truncation is a storage-
  side failure that looks like success to the writer. A read-back
  shard check is the cheapest way to detect it; the alternative
  is discovering it at MTTR 0.
- **Why keep milestones?** Short-term rollback uses "last 3".
  Long-term rollback (e.g. an eval regression traced to a bad
  shard three days ago) needs older checkpoints. The milestones
  also anchor the hand-off manifest in exercise-05.
- **Why name the ablation lane separately?** Multiplexing primary
  and ablation on the same reservation creates a scheduling fight
  that nobody wins; the ablation gets kicked, and the primary
  eats a slowdown. Separate lanes, separate budgets.
- **Why connect to NIST AI RMF?** The AI RMF's **MANAGE** function
  covers prioritising, responding to, and recovering from AI risks
  after they materialise [4]. The checkpoint strategy is the
  training-systems MANAGE artefact for recovery: it says
  explicitly how fast the run can come back after any failure in
  exercise-03's taxonomy.

### 2.6 Arithmetic sheet (reviewers use this)

```
primary                 = DP · TP · PP · CP · EP        # exercise-01
spares                  = 2 · (expected failures per MTTR window)
ablation_lane           = (separate reservation, sized by ex-03 of mod-403)
headroom                = 0.10 · primary
reservation_total       = primary + spares + ablation_lane + headroom

expected_lost_work_per_failure   ≈ cadence / 2
weekly_lost_wall_clock_minutes  ≈ (expected_lost_work_per_failure)
                                 · (expected failures / week)
cadence                 chosen so weekly_lost_wall_clock ≤ failure budget (ex-03)

checkpoint_bytes        = N · bytes_per_param_inc_opt_state
                        ≈ N · 12                       # bf16 weights/grads + fp32 Adam m,v
write_time              ≈ checkpoint_bytes / (aggregate hot-tier throughput)
```

If `write_time` is a non-trivial fraction of `cadence` and the
flush is **not** async, the checkpoint strategy is throughput-
bound and will drive down MFU (see exercise-02).

---

## Implementation

The reference artefact is a **two-page reservation + checkpoint
memo**, not code. The step-by-step execution for a learner is:

1. Write the vocabulary in §2.1 at the top of the memo so
   reviewers do not have to recover primary / spare / cadence /
   tier definitions.
2. Compute reservation lanes with §2.2: primary from exercise-01,
   spares from exercise-03's failure budget, ablation lane from
   mod-403 exercise-03, headroom 10 %.
3. Compute checkpoint cadence with §2.3 so expected lost work
   fits inside the failure budget from exercise-03.
4. Choose storage tiers and retention; make sure the hot-tier
   aggregate throughput handles a sharded async write of model
   state in a small fraction of cadence.
5. Name the verification policy (read-back, SHA-256 manifest) and
   the hand-off attestation link (exercise-05).
6. Name the kill criteria: write-latency drift, verify failure,
   spare-pool exhaustion.
7. Validate against §3 and score against §4; the memo is cross-
   referenced from exercise-03 (failure budget), exercise-05
   (hand-off contract), and mod-403 exercises 01 and 05 (scoping
   and one-pager).

The output artefact is a two-page memo. No code is produced by
this exercise.

---

## 3. Validation steps

A finished reservation + checkpoint memo should pass all of these
checks:

- [ ] Reservation lanes (primary, spare, ablation, headroom) are
      explicit, with device counts.
- [ ] Spare pool is sized from the failure budget in exercise-03,
      not from a round number.
- [ ] Checkpoint cadence is justified against the expected weekly
      wasted wall-clock from exercise-03.
- [ ] Checkpoint format is sharded + async [1], [2].
- [ ] Hot vs. cold tier is explicit, with throughput and retention
      policies.
- [ ] Verify-after-write and SHA-256 manifest policy are named.
- [ ] Kill criteria for write-latency drift and verify failure are
      named.
- [ ] The memo is cross-referenced from exercise-03 and
      exercise-05; the ablation lane is cross-referenced from
      mod-403 exercise-03.

Reviewer check: ask three cold questions — "if we lose two nodes
simultaneously, do we have hot spares for both?"; "how much
wall-clock do we lose on a worst-case failure under this
cadence?"; "what happens if a checkpoint write succeeds but the
verify fails?". Answers should fall out of the memo.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing memo is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Reservation lanes** | single number | primary + spares | primary + spares + ablation + headroom, each sized by its rule | plus a named owner per lane |
| **Spare sizing** | round number | tied to MTBF only | tied to failure budget (ex-03) with 2× concurrent-failure headroom | plus a "pre-warmed: what does that mean here?" paragraph |
| **Cadence** | round number | rationale present | tied to failure budget; expected lost-work computed | plus a sensitivity to ±2× failure rate |
| **Format** | monolithic sync | sharded sync | sharded + async with overlap evidence [1], [2] | plus a measured write-throughput number |
| **Tiering** | single tier | two tiers mentioned | hot vs. cold with roles (resume vs. archive) | plus a measured hot-to-cold copy pipeline cadence |
| **Retention** | "we keep everything" | last-K only | last-K + milestones | plus a GC policy |
| **Integrity** | absent | hashing mentioned | verify-after-write + SHA-256 manifest attested in ex-05 | plus a randomised shard-sampling verification protocol |
| **Governance** | absent | referenced | memo is the training-systems MANAGE artefact per NIST AI RMF [4] | plus a review cadence and named reviewer |

Reviewer heuristics:

- If spares require re-provisioning, they are not spares. Reject.
- If the checkpoint is monolithic, reject — at scale it blocks
  compute.
- If retention is unbounded, reject — storage costs balloon.
- If verify-after-write is missing, reject; silent corruption
  escapes detection until MTTR 0.

---

## 5. Common mistakes

- **Sparse spares.** One spare for a reservation that expects one
  failure per day leaves the run exposed to two concurrent
  failures (which happen); keep 2× headroom.
- **Spares in the wrong state.** A node that has to re-image
  before it can join is not a spare for MTTR purposes; pre-warm.
- **Cadence tuned by habit, not by the budget.** "Every hour" is
  tradition. The right cadence is set by the per-failure lost-work
  target from exercise-03.
- **Monolithic checkpoints.** A single POSIX file written by rank
  0 blocks compute and saturates a single storage client. Always
  sharded [1].
- **Synchronous flushes.** Even sharded, if the flush blocks
  compute, MFU takes a hit (exercise-02). Async with pinned-host
  staging [2].
- **One storage tier.** Hot fits resume; cold fits archive.
  Collapsing them makes resume slow or archive expensive, and
  usually both.
- **No verify-after-write.** The storage path has its own failure
  modes (exercise-03 failure class 4). Verification is cheap.
- **No manifest.** The hand-off contract (exercise-05) attests
  against a checkpoint manifest; writing checkpoints without
  recording the manifest breaks the downstream trust chain.
- **Multiplexing ablation and primary.** The scheduling fight
  slows both; keep separate lanes.
- **Zero headroom.** The first unplanned driver upgrade or late
  safety ablation collides with the primary.

---

## 6. References

- [1] PyTorch Distributed Checkpoint (DCP) — the sharded,
  parallelism-aware checkpoint primitive this strategy is built
  around; canonical reference implementation of sharded save/load
  for FSDP + TP + PP recipes.
  <https://pytorch.org/docs/stable/distributed.checkpoint.html>.
- [2] CheckFreq / asynchronous checkpointing literature — the
  practitioner reference that shows amortised checkpoint cost on
  very-large models can be brought close to zero when the flush
  is overlapped with compute; the technique justifies the "async
  by default" rule here.
  arXiv:2102.03305. <https://arxiv.org/abs/2102.03305>.
- [3] Managed checkpointing primitives in major cloud ML services
  (SageMaker, Vertex, Azure ML) — practitioner reference that
  hot-vs-cold tiering is the standard enterprise pattern, exposed
  as a product feature rather than a custom build; treat as a
  pattern reference, not a feature spec.
- [4] NIST AI Risk Management Framework (AI RMF 1.0) — the
  **MANAGE** function covers prioritising, responding to, and
  recovering from AI risks after they materialise; the checkpoint
  strategy is the training-systems MANAGE artefact for recovery.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- Related: exercise-01 (parallelism recipe) — sets the primary
  reservation and the sharded-checkpoint shape.
- Related: exercise-02 (MFU) — the checkpoint strategy must not
  drive MFU below the floor.
- Related: exercise-03 (failure budget) — the failure budget sets
  the cadence and spare-pool sizing.
- Related: exercise-05 (hand-off contract) — attestations and
  manifests flow through to the downstream contract.
- Related: mod-403 exercise-03 (ablation sequencing) — the
  ablation lane is sized against that plan.
- Learning file:
  `lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-04-cluster-reserve-and-checkpoint-strategy.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
