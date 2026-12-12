# Exercise 03 — Failure Mode Budget and Mitigation Plan (Solution)

Reference solution for
`lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-03-failure-mode-budget-and-mitigation-plan.md`.

---

## 1. Solution overview

The exercise asks the learner to **budget for failures** on a
multi-week, large-scale training run and write down the mitigations
in advance. At scale, failure stops being a rare event: a 500-GPU
reservation running for weeks will see device, link, storage, power,
and software failures as **expected** operating conditions, not
exceptions. The failure-mode memo is the training-program artefact
that makes this explicit so the schedule, the checkpoint cadence
(exercise-04), and the hand-off contract (exercise-05) are all
consistent with the failure rate.

The reference answer therefore:

- Fixes a **taxonomy** of failure modes that the run will see and
  the signals that detect them.
- Fixes a **budget** — an a-priori per-week allowance of wasted
  wall-clock and a kill criterion if the budget is blown.
- Walks a **mitigation plan** mapped to the taxonomy — one named
  mitigation per failure mode, with a trigger and a named owner.
- Shows a **worked example** on the synthesised 70B / 512-GPU run
  continued from exercise-01 and exercise-02.
- Supplies a **rubric** and a short **validation protocol**.

> This solution is a framework. Do **not** copy the worked example's
> budget numbers into a real memo — the exercise is to estimate the
> failure budget against *your* cluster's actual MTBF history. The
> numbers in §2.3 are illustrative.

---

## 2. Worked answer

### 2.1 Vocabulary (fix this before any arithmetic)

- **Failure mode.** A named way the run can stop making forward
  progress. Modes group by failure layer (device, link, storage,
  power, software, adversarial) and by detection latency (instant,
  minutes, silent).
- **MTBF_device.** Mean time between failures for a single device,
  typically published or measured in device-hours.
- **Cluster failure rate.** `λ_cluster ≈ N_devices / MTBF_device`
  (per unit time). For a 500-device reservation and a device MTBF
  on the order of 10^5 device-hours, this is of order 0.5 %/day
  — *per cluster, not per device*. The point of writing the number
  down is that it is not small.
- **Downtime budget.** An a-priori per-week allowance, expressed
  as a fraction of wall-clock, that the run can lose to failures
  and still ship on schedule.
- **MTTR.** Mean time to recovery from a failure: detect → stop →
  swap → re-init → resume from checkpoint. MTTR is what closes the
  gap between "we failed" and "we are training again" and is the
  binding number for the budget.
- **SDC.** Silent data corruption — the failure mode that produces
  wrong outputs with no error and is only detected by cross-replica
  comparison or by an eval regression; these failures dominate the
  "modelling went wrong and we do not know why" category and
  cluster vendors are increasingly transparent about their rates
  [1].
- **Kill criterion.** A pre-committed condition that stops the run
  and triggers a program-level review. A run with no kill criterion
  is almost never stopped — the sunk-cost argument always wins at
  hour 300 (see mod-403 exercise-01's rationale).

### 2.2 Taxonomy — nine failure modes to budget against

Every large training run sees these; the memo has to name each,
estimate a frequency, and attach a mitigation.

1. **Hard device failure** (GPU dies, XID critical, PCIe fatal).
   Detection: node drops out of the job, framework raises.
   Mitigation class: elastic restart from the latest checkpoint,
   onto a pre-warmed spare (exercise-04).
2. **NIC / link failure** (IB / RoCE port flap, cable pull, switch
   port drop). Detection: collective timeout, loss of ranks.
   Mitigation class: fabric health-check gate before launch;
   job-level retry; link redundancy if the fabric supports it.
3. **Host failure** (OOM-killer, kernel panic, filesystem mount
   loss). Detection: node loses contact with coordinator.
   Mitigation class: elastic restart; blacklist the host until
   root-caused.
4. **Storage failure** (checkpoint write stall, read-back failure,
   quota exhaustion). Detection: checkpoint write exceeds a
   timeout, or verify step fails. Mitigation class: dual-write
   checkpoints to a secondary tier; verify-after-write; alert on
   write latency drift (exercise-04).
5. **Silent data corruption (SDC).** Detection: cross-replica
   gradient-norm or loss comparison diverges; later, downstream
   eval regression. Mitigation class: periodic cross-replica
   consistency checks; TMD-style hardware tests integrated into the
   run; graceful node eviction when SDC is suspected [1], [2].
6. **Loss spike / divergence.** Detection: loss > k · σ of the
   moving window, or gradient-norm blow-up. Mitigation class:
   skip-batch and continue; rollback N checkpoints and resume with
   a smaller learning rate; exit if persistent (links to recipe
   risk from mod-403 exercise-03).
7. **Software regression** (framework upgrade, driver mismatch,
   kernel compile change). Detection: step-time regression, MFU
   regression, numerical drift. Mitigation class: pin framework
   / driver / CUDA versions at launch; staged roll-forward only on
   pause windows; compare against a reference micro-benchmark
   before and after.
8. **Scheduler preemption / reservation loss.** Detection: job
   evicted, nodes reclaimed. Mitigation class: priority /
   gang-scheduling policy; reservation guard-rails (exercise-04);
   named escalation path.
9. **Adversarial / supply-chain integrity failure.** Detection:
   container-image or model-weight hash mismatch; unauthorised
   change to a training image, a tokenizer, or a data shard.
   Mitigation class: image signing, attestation, read-only data
   shards, audit trail. MITRE ATLAS covers several ML-specific
   tactics that apply here: tampering with training data
   (**AML.T0020** data poisoning), supply-chain compromise of
   training artefacts (**AML.T0010** ML supply-chain compromise)
   [3]. OWASP ML Top 10's **ML06** (ML supply-chain vulnerabilities)
   is the governance anchor for the mitigation [4].

### 2.3 Failure budget — worked example

**Setup.** 70B / 512-GPU run from exercises 01–02, planned wall-
clock 21 days (3 weeks).

**Illustrative device MTBF.** Assume device MTBF ≈ 10^5
device-hours (illustrative; replace with the cluster's own history).
Expected hard-device-failure arrival rate:

```
λ_cluster = 512 / 1e5 ≈ 5.12e-3 failures/hour ≈ 0.12 failures/day
```

Over 21 days: ≈ 2.6 expected hard-device failures. A conservative
plan budgets for 2× this: 5 failures.

**Illustrative MTTR per hard-device failure.** 45 minutes (detect
10 min, stop + swap 20 min, resume from checkpoint 15 min). Five
failures ≈ 3.75 wasted hours of wall-clock.

**Add fabric, host, storage, preemption, loss-spike budgets.**
Illustrative weekly budget under the taxonomy in §2.2:

| Failure class | Expected events / week | Budgeted wasted hours / week |
|---|---|---|
| Hard device | ~1 | 0.75 |
| NIC / link | ~0.5 | 0.5 |
| Host | ~0.2 | 0.25 |
| Storage | ~0.2 | 0.5 |
| SDC | ~0.1 (detected) + unknown tail | 1 (detection pass cost) |
| Loss spike | ~0.3 | 1 |
| Software regression | 0 within a pinned week | 0 (if pinning holds) |
| Preemption | 0 (reserved) | 0 |
| Adversarial / integrity | 0 expected; non-zero tail | 0 (guarded by exercise-05) |
| **Weekly budget total** | — | **~4 hours / week** |

Over 3 weeks: ~12 hours of expected wasted wall-clock. At 24 h/day,
that is ~2.4 % of calendar, which has to fit inside the schedule
slack from mod-403 exercise-05's one-pager. If the schedule has
less slack than the budget, the budget forces a schedule change
*before* the run launches.

**Kill criterion.** If wasted wall-clock in any seven-day rolling
window exceeds **1.5×** the weekly budget (here, 6 hours/week), the
run pauses for a program-level review. This is not "we will stop
training"; it is "we will stop and review", which is the only
decision the on-call responder needs to make in the middle of a
bad night.

### 2.4 Mitigation plan — one named mitigation per mode

| # | Failure mode | Primary mitigation | Trigger | Owner |
|---|---|---|---|---|
| 1 | Hard device | Elastic restart from latest checkpoint onto pre-warmed spare | Node drop / XID critical | on-call + cluster ops |
| 2 | NIC / link | Fabric health gate pre-launch; link-flap auto-retry | Collective timeout | cluster ops |
| 3 | Host | Blacklist host, elastic restart | Coordinator loses rank | on-call |
| 4 | Storage | Dual-tier checkpoint (NVMe + object store); verify-after-write; latency alert | Write stall > T, verify fail | storage lead (see ex-04) |
| 5 | SDC | Periodic cross-replica loss / grad-norm compare; vendor TMD sweeps between runs; graceful eviction on mismatch [1], [2] | Divergence > δ across replicas | training lead |
| 6 | Loss spike | Skip-batch; rollback-N-checkpoints with LR halving; kill if 3 consecutive rollbacks fail | Loss > k · σ of window | training lead |
| 7 | Software regression | Pin framework / driver / CUDA; pre- and post-change micro-benchmark | MFU step-change (see ex-02) | training lead + platform |
| 8 | Preemption | Reservation + gang scheduling; named escalation path | Job eviction | program manager |
| 9 | Adversarial / integrity | Image signing, attestation, read-only data shards, audit trail; MITRE ATLAS AML.T0010 / AML.T0020 [3]; OWASP ML Top 10 ML06 [4] | Hash mismatch / audit alert | security + training lead |

Mitigations are **named owners × triggers**. A mitigation without
an owner is a wish; a mitigation without a trigger is a prayer.

### 2.5 Decision rationale

- **Why budget failures explicitly?** Because the modal
  training-program failure at scale is the one that was "not
  expected to happen": a budget that includes it converts it from
  an outage into an operational event [1], [2].
- **Why split by detection latency?** Fast failures (device, link)
  take wall-clock; silent failures (SDC) take model quality. The
  two have different mitigations and different owners.
- **Why include adversarial modes?** Supply-chain compromise and
  data-poisoning are rare but catastrophic; a training run with
  no attestation is a training run that cannot prove the weights
  it produced correspond to the data it was told to consume.
  MITRE ATLAS **AML.T0010** / **AML.T0020** and OWASP ML Top 10
  **ML06** are the standards governance organisations recognise
  [3], [4].
- **Why name kill criteria for the budget itself?** A failure
  budget without a kill criterion rots. "If weekly wasted time
  exceeds 1.5× budget, pause for program review" is a specific,
  reviewable action.
- **Why connect to NIST AI RMF?** The AI RMF's **MANAGE** function
  covers prioritising, responding to, recovering from, and
  communicating about AI risks after they materialise — exactly
  the altitude of the failure-mode memo [5]. Including the memo
  as the training-systems **MANAGE** artefact makes the run's
  resilience posture legible to governance reviewers.

---

## Implementation

The reference artefact is a **two-page failure-mode memo**, not
code. The step-by-step execution for a learner is:

1. Write the vocabulary in §2.1 at the top so reviewers do not
   have to recover MTBF / MTTR / downtime-budget definitions.
2. Fill the taxonomy table (§2.2) with the cluster's actual
   mean-time-between-failures history, not the illustrative
   numbers in §2.3.
3. Compute the failure budget per week and over the planned
   calendar (§2.3). If the budget exceeds schedule slack from
   mod-403 exercise-05, trigger a schedule or recipe review
   *before* the run launches.
4. Fill the mitigation table (§2.4) with **named owners** and
   **named triggers**; a mitigation without both is incomplete.
5. Name the kill criterion for the budget itself (§2.3).
6. Validate against §3 and score against §4; cross-reference
   exercise-04 for checkpoint cadence and exercise-05 for the
   hand-off integrity attestations.

The output artefact is a two-page memo. No code is produced by
this exercise.

---

## 3. Validation steps

A finished failure-mode memo should pass all of these checks:

- [ ] Device MTBF, cluster failure rate, and MTTR assumptions are
      numeric, with the source named.
- [ ] Each of the nine taxonomy entries is present with a
      frequency estimate and a mitigation.
- [ ] Each mitigation has a named trigger and a named owner.
- [ ] The weekly downtime budget is a single number and fits inside
      schedule slack from mod-403 exercise-05.
- [ ] A kill criterion for the budget itself is named.
- [ ] Adversarial / supply-chain failure is present and references
      MITRE ATLAS [3] and OWASP ML Top 10 **ML06** [4].
- [ ] Storage failure mitigation links to the checkpoint strategy
      (exercise-04).
- [ ] Software-regression mitigation names the version-pinning
      policy.
- [ ] The memo returns to exercise-01 if persistent failures
      invalidate the parallelism recipe.

Reviewer check: ask three cold questions — "what is the expected
number of hard-device failures over the planned wall-clock?";
"who is paged for an SDC detection?"; "what does the on-call
responder do when the weekly budget is 1.4× exceeded?". Answers
should fall out of the memo.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing memo is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **MTBF arithmetic** | missing | handwave | cluster failure rate and MTTR numeric, with source | plus sensitivity to ±2× MTBF assumptions |
| **Taxonomy coverage** | incomplete | ≤ 5 of 9 modes | all 9 modes named with frequency estimates | plus detection-latency category explicit |
| **Mitigation specificity** | prose | mitigations listed | named triggers + named owners | plus a rehearsal / drill cadence |
| **Budget vs. schedule** | not computed | number present | budget fits schedule slack from ex-05 (mod-403) | plus explicit re-plan rule if MTBF history worsens |
| **Kill criterion** | absent | qualitative | numeric trigger for the budget; action named | plus named reviewer for the pause decision |
| **Silent failures** | ignored | SDC named | SDC detection + eviction plan, with vendor TMD / cross-replica check [1], [2] | plus mid-run downstream-eval tripwire |
| **Supply-chain / adversarial** | ignored | mentioned | MITRE ATLAS **AML.T0010 / T0020** [3] and OWASP ML Top 10 **ML06** [4] cited, with image-signing / attestation / audit | plus a drill / tabletop reference |
| **Governance** | absent | one-off doc | memo is the training-systems **MANAGE** artefact per NIST AI RMF [5] | plus owner + review cadence named |

Reviewer heuristics:

- If the budget exceeds schedule slack, reject — the program is
  over-committed before it launches.
- If any mitigation lacks an owner, reject.
- If SDC is absent, reject; it is the modal "we do not know why
  the final model is worse" failure.
- If supply-chain is absent, reject; the governance surface is not
  negotiable.

---

## 5. Common mistakes

- **Treating failures as exceptions.** At 500–5000 devices, a
  hard-device failure per day is an operating condition, not a
  surprise. The budget quantifies it.
- **MTBF from vendor sheets instead of cluster history.** Vendor
  numbers are measured under different conditions; the cluster's
  own six-month history is better. If no history exists, say so.
- **MTTR of zero.** MTTR includes detect, stop, swap, re-init,
  and resume. The resume-from-checkpoint cost alone is
  non-trivial (exercise-04). Measure it.
- **Ignoring SDC.** SDC does not page the on-call responder; it
  shows up as a worse final model. The memo has to have a
  cross-replica detection plan or the whole run can be silently
  wrong [1], [2].
- **No supply-chain story.** Image signing, attestation, read-only
  shards, and audit trails are the governance baseline (MITRE
  ATLAS **AML.T0010 / T0020**, OWASP ML Top 10 **ML06**) [3], [4].
- **Owner "the team".** A mitigation with a diffuse owner is not
  owned.
- **Budget without a kill criterion.** The budget rots; the run
  burns through it unobserved.
- **Not re-running the budget mid-run.** If week-1 has 3× the
  expected failures, the budget has to be re-computed and the
  schedule reviewed; the memo lives on the first page of the run's
  weekly report, not in the launch doc.

---

## 6. References

- [1] Meta OPT-175B logbook — a widely-cited account of real-world
  failure rates (hardware, loss-spike, restart) during a
  175-billion-parameter training run; included because it is the
  canonical public record that this scale fails often enough to
  budget for.
  arXiv:2205.01068. <https://arxiv.org/abs/2205.01068>.
- [2] Google "Silent Data Corruptions at Scale" / Meta "Detecting
  SDCs in the Wild" — practitioner evidence that SDC is a
  measurable failure mode at datacenter scale, motivating the
  cross-replica and TMD mitigations in §2.2.
  arXiv:2102.11245 (Google). <https://arxiv.org/abs/2102.11245>.
  arXiv:2203.08989 (Meta). <https://arxiv.org/abs/2203.08989>.
- [3] MITRE ATLAS — tactics, techniques, and procedures for
  adversarial ML, including **AML.T0010** (ML supply-chain
  compromise) and **AML.T0020** (data poisoning) that this memo's
  supply-chain mitigation targets.
  <https://atlas.mitre.org/>.
- [4] OWASP Machine Learning Security Top 10 — the exec-altitude
  anchor for ML supply-chain risk; **ML06 (ML Supply Chain
  Vulnerabilities)** is the explicit tie for the attestation and
  image-signing requirement.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [5] NIST AI Risk Management Framework (AI RMF 1.0) — the
  **MANAGE** function covers prioritising, responding to,
  recovering from, and communicating about AI risks; the
  failure-mode memo is the training-systems MANAGE artefact.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- Related: exercise-01 (parallelism recipe) — a persistent failure
  pattern invalidates the recipe.
- Related: exercise-02 (MFU) — MFU regressions are often the first
  signal of a degrading fabric (failure modes 2 and 7).
- Related: exercise-04 (checkpoint strategy) and exercise-05
  (hand-off contract) — the failure budget constrains checkpoint
  cadence and is the evidence trail for the hand-off attestation.
- Learning file:
  `lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-03-failure-mode-budget-and-mitigation-plan.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
