# Exercise 03 — Utilisation Review and Migration Doc (Solution)

Reference solution for
`lessons/mod-407-capacity-cost-and-tco/exercises/exercise-03-utilisation-review-and-migration-doc.md`.

---

## 1. Solution overview

The exercise asks the learner to author two paired artefacts for
a running ML portfolio:

1. A **utilisation review** that joins the exercise-01 demand
   forecast with observed utilisation, scores each cell's
   calibration and vehicle fit, and surfaces the cells whose
   current capacity portfolio (exercise-02) is wrong.
2. A **migration document** that proposes concrete migration
   actions for the surfaced cells — rightsizing, workload
   migration between SKUs or regions, vehicle re-mix,
   decommission — with named owners, named revisit triggers,
   and a rollback plan per migration.

Together they close the MEASURE → MANAGE loop that exercises 01
and 02 open: the demand forecast and capacity portfolio are
model-of-the-world; the utilisation review is the observation;
the migration document is the corrective action.

The reference answer does three things:

- Fixes a **review structure**: a utilisation data contract, a
  per-cell score (calibration × vehicle-fit × efficiency ×
  reliability), a decision matrix mapping scores to migration
  verdicts, and a migration-document template with named
  owners, rollback, and revisit triggers.
- Walks a **worked instantiation** against the `MidscaleSaaS`
  portfolio from exercises 01 §2.7 and 02 §2.7, scoring each
  cell and proposing migrations for the ones that fail. Numbers
  are **scaffolded illustrative values**.
- Supplies a **rubric and reviewer-question list** a Staff peer
  can score in 30 minutes.

> The review's success criterion is operational. If a Staff
> reviewer can read the review and the migration doc together
> and say "do these three migrations, keep watching these two
> cells, stop watching the rest" without a one-on-one with the
> author, the pair works.

This solution is bound to the paired exercises in this module:

- Exercise-01's P10/P50/P90 bands and portfolio cells are the
  **forecast half** of the calibration join.
- Exercise-02's per-cell vehicle mix (floor / base / burst /
  research) is the **portfolio half** of the vehicle-fit score
  and the migration starting state.
- Exercise-04's TCO model prices the migration deltas — the
  migration document names the TCO delta per migration as a
  decision input, in the exercise-04 pricing framework.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the review)

- **Utilisation.** Observed consumption of a capacity vehicle in
  a cell, over a stated window. Expressed in the same unit as
  the forecast (GPU-hours) and attributed to the same
  `(accelerator_class, region, period)` cell.
- **Calibration.** The fraction of observation windows in which
  observed utilisation fell between the exercise-01 cell's
  `P10` and `P90` bands. The forecast is well-calibrated at
  `cell_calibration ≥ 80 %` over the trailing four weeks (the
  threshold is inherited from exercise-01 §2.5).
- **Vehicle fit.** How closely the cell's actual utilisation
  matches the vehicle-mix allocation. Three sub-scores:
  - **Floor fit.** `observed / RC_commit` on the floor layer.
    Over-provisioned if < 0.6; adequate if 0.6–1.0; under-
    provisioned if > 1.0 (RC is exceeded; the spill is going
    to more expensive vehicles).
  - **Base fit.** Whether OD spend is tracking the base-layer
    `sum(P50) – sum(P10)` size.
  - **Burst fit.** Whether peak excursions actually land in the
    `P50 → P90` burst band or exceed it; whether SP admissible
    cells are actually using SP.
- **Efficiency.** Allocated-vs-useful: within a workload's
  GPU-hours, what fraction is model-FLOP time vs idle /
  kernel-launch / data-starvation / setup / tear-down. Measured
  from telemetry on a sampled basis per workload kind.
- **Reliability signal.** Preemption rate on SP, queue time on
  OD, provisioning-failure rate per vehicle. Pulled from the
  platform team's operational telemetry.
- **Migration verdict.** One of: `hold` (no change), `right-
  size-RC` (adjust floor layer), `re-mix` (shift the vehicle
  split within the cell), `migrate-SKU` (same workload, new
  accelerator class), `migrate-region` (same class, new
  region), `decommission` (workload retired, drop its demand),
  `escalate` (the mis-calibration is driven by a forecast or
  product-plan problem exercise-03 cannot fix — hand back to
  exercise-01 or product).
- **NEGOTIATE.** A migration that touches another team's
  surface (product traffic, mod-403 training programme,
  mod-408 reliability posture) and has not yet been socialised
  with that team. Legitimate in a draft; blocks publication of
  the migration doc.

### 2.2 Scope and non-goals

**In scope.**

- A rolling-four-week utilisation review against the live
  portfolio, cell by cell.
- The scoring that classifies cells into migration verdicts.
- The migration document proposing concrete actions for every
  non-`hold` cell, with owners, rollback, and TCO delta.
- The feedback into exercise-01's calibration pointer and into
  exercise-02's revisit-trigger list.

**Non-goals.**

- Changing the forecast's methodology. The review scores
  calibration; exercise-01's revision cadence is where the
  methodology changes.
- Changing vehicle-class categories. The review scores cells
  against the four vehicles defined in exercise-02 §2.1; it
  does not invent new vehicles.
- Pricing. TCO deltas are expressed in the pricing framework
  defined in exercise-04; this document does not re-price
  capacity from scratch.
- Operational automation. Autoscaler changes, savings-plan API
  automation, spot-reclaim handling — the migration doc **names**
  these where applicable, but the platform team implements.

### 2.3 Data contract — utilisation telemetry

The review joins against a utilisation feed with this shape.
The platform team is the producer; the ML org is the consumer.

Per row (one per `(cell, workload_id, window)`):

```yaml
cell:
  accelerator_class: <string>
  region: <string>
  period: <YYYY-MM>
workload_id: <string>
window: <YYYY-MM-DD/YYYY-MM-DD>   # rolling 7-day windows; last 4 windows = review month
observed_gpu_hours: <number>
vehicle_breakdown:                 # sum equals observed_gpu_hours
  RC: <number>
  OD: <number>
  SP: <number>
  OC: <number>
efficiency_signals:
  sampled_model_flop_fraction: <number>   # 0–1 (sampled; carries CI if practical)
  idle_fraction: <number>
  data_stall_fraction: <number>
reliability_signals:
  sp_preemption_count: <number>
  od_queue_time_p50_seconds: <number>
  provisioning_failure_count: <number>
telemetry_version: <semver>
```

**Rule.** The review refuses rows whose
`sum(vehicle_breakdown) ≠ observed_gpu_hours` or whose
`telemetry_version` is behind the `MIN_VERSION` pinned in the
review header. Silent drift between what the platform says and
what the review consumes is how a past-quarter calibration
story becomes unfalsifiable.

**Rule.** Efficiency signals are **sampled** by default (full
telemetry is expensive). The sampling rate per workload kind is
named in the review header; a cell whose sampled efficiency
spans a wide confidence interval cannot support a
`re-mix` or `migrate-SKU` verdict on efficiency grounds alone.

### 2.4 Cell-level scoring

Per cell, the review computes four sub-scores and a verdict.

**Calibration (0–3).**

| Score | Condition |
|---|---|
| 0 | < 60 % of windows inside `[P10, P90]` over the review month |
| 1 | 60–79 % |
| 2 | 80–94 % |
| 3 | ≥ 95 % |

**Vehicle fit (0–3).**

| Score | Floor fit | Base fit | Burst fit |
|---|---|---|---|
| 0 | floor < 0.6 or > 1.2 | OD spend > 2 × base plan | peaks exceed `P90` cell |
| 1 | floor in 0.6–0.8 or 1.0–1.2 | OD in 1.5–2.0 × plan | peaks at `P90` |
| 2 | floor in 0.8–0.95 and ≤ 1.0 | OD in plan | peaks within `P50–P90` |
| 3 | floor in 0.9–0.95 and SP fully utilised where admissible | OD tracks `P50` closely | peaks tracked by `P50 + CI` |

**Efficiency (0–3).**

Sampled `model_flop_fraction` compared to the workload-kind's
expected band (not a global constant — a training workload on
large transformers has a different band from an inference
server). Bands are in the review header per workload kind and
are the responsibility of the platform-eval pairing to maintain.

| Score | Condition |
|---|---|
| 0 | below expected band with a > 10-percentage-point gap and CI excludes the band |
| 1 | below expected band but within CI |
| 2 | inside expected band |
| 3 | inside band plus observed improvement over the last quarter |

**Reliability signal (0–3).**

| Score | Condition |
|---|---|
| 0 | SP preemptions cause SLO-visible impact; OD queue time > SLO; provisioning failures block capacity |
| 1 | SP preemption rate above expected but no SLO impact |
| 2 | preemption / queue times within expected range |
| 3 | reliability signals green with headroom to absorb one incident-class event |

**Verdict mapping.**

The four sub-scores map to a verdict:

- **`hold`.** Calibration ≥ 2 and Vehicle fit ≥ 2 and
  Efficiency ≥ 2 and Reliability ≥ 2.
- **`right-size-RC`.** Vehicle fit 0–1 on floor fit (over-
  provisioned); calibration ≥ 2 (over-provisioning is real, not
  a forecast artefact); other sub-scores ≥ 2. Action: adjust
  floor layer down at next term-expiry window.
- **`re-mix`.** Vehicle fit 1 on base or burst; calibration ≥
  2; reliability ≥ 2. Action: shift share between OD / SP /
  RC-short at next revisit.
- **`migrate-SKU`.** Efficiency 0–1 and the sub-score's CI
  excludes the band; calibration ≥ 2; vehicle fit ≥ 1.
  Action: evaluate moving the workload to an accelerator class
  whose characteristics better match the workload's profile.
- **`migrate-region`.** Reliability 0–1 and the signal is
  region-specific (supply event, queue time regional); vehicle
  fit ≥ 1. Action: evaluate moving the workload to a region
  where the reliability signal is green.
- **`decommission`.** `observed_gpu_hours` ≤ 10 % of `P10` for
  four consecutive review months **and** the owning team
  confirms the workload is no longer required. The ten-percent
  rule prevents a seasonal trough from decommissioning a
  live workload.
- **`escalate`.** Calibration 0 and one of: (a) product / driver
  change not captured in the forecast; (b) new workload kind
  not represented in exercise-01 §2.3; (c) the cell has a
  concentration > 0.6 and the dominant team's forecast is the
  driver. Action: hand back to exercise-01 for a methodology
  or row-level refresh, not a vehicle change.

**Rule.** Verdicts are a **pair**: every non-`hold` verdict in
the review has a matching entry in the migration document
(§2.5). A verdict without a migration proposal is `L0`.

### 2.5 Migration-document template

For each non-`hold` cell, one migration record:

```yaml
cell:
  accelerator_class: <string>
  region: <string>
  period: <YYYY-MM>
verdict: <one of §2.4 verdict list>
observation:
  summary: <≤ 3 sentences>
  evidence_pointer: <url to the data table that produced the sub-scores>
proposal:
  action: <one of: rc_down, rc_up, remix_od_sp, migrate_sku_<from>_<to>, migrate_region_<from>_<to>, decommission, escalate_to_exercise_01>
  magnitude: <quantity_gpu_hours or percentage>
  dependencies:
    - <string>              # e.g. "mod-408 reliability review Q1"
  owner: <human>
  due: <iso-8601>
  tco_delta_pointer: <url to exercise-04 computation of the migration's cost delta>
rollback:
  trigger: <condition>      # e.g. "burst fit regresses to < 1 for two weeks"
  action: <condition>       # the reverse of `proposal.action`
  owner: <human>
revisit_triggers:
  - <string>                # e.g. "term expiry 2026-09-30", "mod-408 incident involving the SKU"
negotiates:
  - counterparty: <string>  # product, mod-403 programme, mod-408 reliability
    status: <open | closed>
    resolution: <string or url>
```

**Rules.**

1. **Every migration names an owner and a due date.** Without
   both, the record is a NEGOTIATE and blocks publication.
2. **Every migration names a rollback.** A migration without a
   rollback trigger is `L0`; "it looked right at the time" is
   not an acceptable retrospective.
3. **TCO delta pointer is required.** A pointer to the
   exercise-04 computation (even if it is a one-off
   calculation for the migration) grounds the decision in the
   portfolio's own pricing framework, not a side-channel
   number.
4. **Decommission requires owning-team confirmation.** A
   decommission verdict without a signed owning-team ack is
   blocked; the ten-percent-floor rule prevents mechanical
   decommissioning of seasonal workloads.

### 2.6 Worked instantiation — review against `MidscaleSaaS`
exercise-01 §2.7 / exercise-02 §2.7

> Values are **scaffolded illustrative values**. The
> utilisation feed, calibration windows, and sub-scores below
> are pedagogical; do not copy them into a real review.

Review month: 2026-01 (four rolling weekly windows).

**Cell 1 — `inference-class-A`, us-east-1, 2026-01
(search + support-triage inference).**

- Observed: `P50 forecast ≈ 155,520 GPU-hours`; observed
  `≈ 148,000`. All four windows inside `[P10, P90]`.
- Vehicle breakdown: RC 60,000 fully consumed; OD ≈ 88,000;
  SP n/a (intolerant); peaks within `P50–P90`.
- Efficiency: sampled `model_flop_fraction ≈ 0.52` on the
  search ranker (band 0.45–0.60), `≈ 0.58` on support-triage
  assistant (band 0.45–0.65). Both inside band.
- Reliability: OD queue time `P50 ≈ 12 s`, no SLO impact. No
  SP preemptions (SP n/a).
- Scores: Cal 3, Fit 3 on floor (60,000 / 60,000), Fit 2 on
  base, Fit 3 on burst, Eff 2, Rel 3.
- **Verdict: `hold`.** No migration proposed; monitor next
  period.

**Cell 2 — `inference-class-B`, us-east-1, 2026-01 (fraud).**

- Observed: `P50 ≈ 20,736`; observed `≈ 11,000`. Three of four
  windows **below** `P10 (15,552)`. Calibration 1/4 = 25 %.
- Vehicle breakdown: RC 14,000 consumed only 9,500; OD ≈ 1,500.
  RC floor over-provisioned (`9,500 / 14,000 ≈ 0.68`).
- Efficiency: sampled fraction in band.
- Reliability: green.
- Scores: Cal 0, Fit 1 on floor, Eff 2, Rel 3.
- **Verdict: `escalate` + `right-size-RC`.** Calibration failure
  is the primary signal — the fraud team's driver forecast is
  mis-calibrated; `escalate` to exercise-01 for a driver
  diagnostic. The 1y RC is also oversized; `right-size-RC` at
  the next term-expiry window (and until then, the RC
  over-commit is paid for — the TCO delta is quantified in
  exercise-04). Both migrations are filed.

**Cell 3 — `training-class-A`, us-east-1, 2026-Q1 (fraud-
trainer).**

- Observed (partial quarter): 2 training runs completed, 1 in
  flight; estimated `≈ 1,400 GPU-hours` of 1,920 `P50`.
  Calibration window is quarterly, so the sub-score is
  evaluated against partial progress; marked as "in-progress"
  (not scored) with a note.
- Vehicle breakdown: RC 1,200 fully consumed; SP 200 (two SP
  preemptions requiring restart); OD 0 (no fallback needed).
- Efficiency: sampled `model_flop_fraction ≈ 0.42` on training
  (band 0.45–0.65). **Below band** with narrow CI; data-stall
  fraction ≈ 0.11 (elevated). Efficiency score 1.
- Reliability: SP preemption count 2, no SLO impact (training
  job tolerated); green.
- Scores: Cal n/a (in-progress), Fit 2, Eff 1, Rel 3.
- **Verdict: `migrate-SKU` (pending).** Efficiency signal
  suggests a different training class may be a better fit; a
  short investigation is scoped with the fraud team to confirm
  the data-stall is the model's data loader (fixable) vs the
  class's HBM/interconnect ratio (migration case). Owner,
  due date, and a rollback trigger ("if a data-loader fix
  recovers `model_flop_fraction` to ≥ 0.50 within two weeks,
  cancel migration") are named in the migration record.

**Cell 4 — `training-class-B`, us-east-1, 2026-01 (eval
harness).**

- Observed: `P50 = 2,000`; observed `≈ 2,100`. Within band.
- Vehicle breakdown: RC 1,200 consumed; SP 900 (3 preemptions);
  OD 0.
- Efficiency: sampled fraction in band.
- Reliability: SP preemption count slightly elevated; no SLO
  impact.
- Scores: Cal 3, Fit 3, Eff 2, Rel 2.
- **Verdict: `hold` with a note.** Reliability is adequate but
  edging; add `sp_preemption_rate` to the watchlist.

**Cell 5 — `cpu-class-A`, us-east-1, 2026-01 (feature
pipeline).**

- Observed in band; RC floor consumed; SP burst used with low
  preemption.
- Verdict: `hold`.

**Cell 6 — `inference-class-A`, eu-west-1, 2026-01 (EU
search).**

- Observed: `P50 ≈ 20,736`; observed `≈ 22,500`. Within band;
  one window briefly above `P50` under a product campaign.
- Vehicle breakdown: RC 14,000 consumed; OD ≈ 8,500. OD queue
  time `P50 ≈ 8 s`; **one window reports `P90 queue time ≈ 45
  s` during the campaign peak**. SLO impact: marginal.
- Reliability score: 1 (campaign window shows OD queue time
  pressure).
- **Verdict: `re-mix`.** Shift 2,000 GPU-hours of the
  near-term base layer into a 1y RC at the next vendor review
  (reducing OD dependence on peak days); keep the floor as-is.
  Rollback: if the next two calibration windows show EU demand
  trending below band, cancel the RC shift.

**Cell 7 — `research`, us-east-1, 2026-Q1.**

- Observed: SP consumption at `≈ 70 %` of P50 ceiling, zero OD
  fallback used.
- Scores: Cal 3 (bands wide, observation inside), Fit 3, Eff
  n/a (research exempt per convention), Rel 3.
- **Verdict: `hold`.**

**Review summary (near-horizon, us-east-1 primary).**

| Cell | Cal | Fit (floor/base/burst) | Eff | Rel | Verdict |
|---|---|---|---|---|---|
| inf-A us-east-1 2026-01 | 3 | 3/2/3 | 2 | 3 | hold |
| inf-B us-east-1 2026-01 | 0 | 1/—/— | 2 | 3 | escalate + right-size-RC |
| trn-A us-east-1 2026-Q1 | n/a (ip) | 2/—/— | 1 | 3 | migrate-SKU (pending) |
| trn-B us-east-1 2026-01 | 3 | 3/3/3 | 2 | 2 | hold (watch) |
| cpu-A us-east-1 2026-01 | 2 | 2/2/2 | 2 | 2 | hold |
| inf-A eu-west-1 2026-01 | 2 | 2/2/1 | 2 | 1 | re-mix |
| research us-east-1 2026-Q1 | 3 | 3/—/— | n/a | 3 | hold |

### 2.7 Migration document — three records against the review

Three migrations surface from the review; each carries the
§2.5 template.

**Migration 1 — `escalate` and `right-size-RC`, inf-class-B
us-east-1 2026-01 (fraud).**

- Observation: Fraud's inference cell under-delivers by ~30 %
  vs the `P50` forecast for four consecutive weeks; three of
  four weekly windows fall below the cell's `P10`. The fraud
  team's `paid-ticket-rate` driver (exercise-01 Row 1) appears
  mis-calibrated for the January period.
- Proposal: (a) Escalate the calibration miss to the fraud
  forecast author team with a January driver diagnostic; they
  re-elicit under exercise-01 §2.6 at the February monthly
  near-horizon refresh. (b) `right-size-RC` at the RC's next
  term-expiry window; interim action = accept over-commit
  carrying cost (quantified in the exercise-04 pointer).
- Dependencies: fraud team's exercise-01 refresh.
- Owner: Staff ML engineer on `fraud`; due at the next monthly
  refresh.
- Rollback: if the February refresh shows observed demand
  trending back into the band, cancel the `right-size-RC`.
- Revisit triggers: forecast refresh at monthly cadence; RC
  term-expiry date.
- NEGOTIATE: none (cell is self-contained to the fraud team).

**Migration 2 — `migrate-SKU` (pending investigation), trn-class-A
us-east-1 2026-Q1 (fraud trainer).**

- Observation: sampled `model_flop_fraction ≈ 0.42` for
  training-class-A on the fraud-trainer workload; expected
  band 0.45–0.65. Elevated data-stall fraction suggests the
  bottleneck is on data-loading rather than compute; if so,
  this is a data-loader fix, not a migration case.
- Proposal: Two-week investigation co-owned by the fraud team
  (data-loader) and the platform team (SKU benchmarking). If
  the data-loader fix recovers efficiency, cancel migration;
  else, evaluate training-class-A vs an alternative training
  class on a scripted ablation.
- Dependencies: platform-features team for the data-loader fix
  trial; mod-403 team for benchmark on an alternative class.
- Owner: fraud training lead; due in 2026-02.
- Rollback: if alternative class fails benchmark, stay on
  class-A with the loader fix.
- Revisit triggers: investigation close-out; term-expiry on
  the current RC.
- NEGOTIATE: mod-403 slot for ablation benchmarking (open,
  resolution target 2026-01-25).

**Migration 3 — `re-mix`, inf-class-A eu-west-1 2026-01 (EU
search).**

- Observation: EU search traffic trending at the upper half of
  the `P50–P90` band; one campaign window produced OD queue-
  time pressure of `P90 ≈ 45s`. Vehicle fit on burst is 1 (on
  edge); SLO impact is marginal, trending adverse.
- Proposal: Shift `2,000` GPU-hours of the base layer into a
  1y RC in the EU region at the next vendor review window.
  Keep floor unchanged.
- Dependencies: finance review of the EU RC quote;
  availability of the EU SKU on the vendor's quota.
- Owner: capacity-team lead; due 2026-02-15.
- Rollback: if the next two calibration windows show EU
  demand trending to the lower half of `P50–P90`, cancel the
  RC shift.
- Revisit triggers: vendor quote window; mod-408 EU incident
  review.
- NEGOTIATE: product team on the campaign calendar (closed —
  campaign confirmed as recurring).

### 2.8 Feedback into exercises 01 and 02

The review's two concrete outputs that bind back to the other
exercises:

- **Calibration report for exercise-01.** A per-cell table of
  calibration sub-scores and a per-team roll-up (teams whose
  rows are the dominant driver in a miscalibrated cell). This
  is the artefact exercise-01 §2.9 "calibration review" meeting
  reads.
- **Revisit-trigger firings for exercise-02.** A per-cell list
  of revisit triggers that fired this review month (forecast
  delta, supply event, calibration failure, term expiry
  within 90 days). This is the artefact exercise-02 §2.6 reads
  to decide which cells of the portfolio re-author this
  cycle.

Both outputs have JSON headers that join by
`(accelerator_class, region, period)` to the upstream
artefacts.

### 2.9 Governance

- **Author.** Staff ML engineer or capacity-team lead; may
  rotate quarterly.
- **Reviewer.** One engineer per contributing team on the
  cells the review names (not the author's team); finance
  reviewer for migration records with non-zero TCO delta;
  platform reviewer for migrations touching SKU or region.
- **Cadence.** Monthly review; full review-and-migration cycle
  quarterly; mid-quarter mini-reviews triggered by exercise-02
  §2.6 events.
- **Exceptions register.** Any cell left `hold` despite a
  sub-score < 2 must be on the exceptions register with a
  mandatory expiry and a named owner.
- **Non-conformance consequence.** A migration record whose
  `due` date slips twice without a rollback trigger invoked is
  escalated to the capacity-governance meeting (§2.6 of the
  portfolio owner's doc).

### 2.10 Risk framing — NIST AI RMF alignment

The review is the MEASURE → MANAGE feedback loop of the NIST
AI RMF [3]. Specifically:

- **MEASURE.** The sub-scores quantify the realised vs
  planned allocation; calibration is a direct MEASURE output.
- **MANAGE.** The migration verdicts are the MANAGE-3 ("resources
  required to manage AI risks are allocated") corrective
  actions, revised as conditions change.
- The review does not itself address OWASP ML [1] / MITRE
  ATLAS [2] threats; where mod-406 compliance requires
  adversarial-eval or injection-resistance evaluations, those
  workloads show up in the review as `evaluation`-kind cells
  and are scored on the standard criteria. A reliability sub-
  score degradation on a security-bearing eval workload is
  escalated to the responsible-AI reviewer.

---

## Implementation

The reference artefact is a **utilisation-review document + a
migration document + two JSON feedback artefacts**, not code.
The step-by-step execution for a learner is:

1. Pull the exercise-01 forecast JSON and exercise-02 portfolio
   JSON for the review period.
2. Confirm the utilisation telemetry feed conforms to §2.3 data
   contract; refuse non-conformant rows and file a platform-
   team ticket if the `MIN_VERSION` is behind.
3. Compute the per-cell sub-scores per §2.4; use the workload-
   kind efficiency bands in the review header (do not use a
   global constant).
4. Classify each cell into a verdict; pair every non-`hold`
   verdict with a §2.5 migration record.
5. Author the §2.6 worked-instantiation-style narrative for the
   cells that are the headline stories (calibration failures,
   migration verdicts); keep `hold` cells in the summary table.
6. Produce the §2.8 feedback artefacts (calibration report for
   exercise-01, revisit-trigger firings for exercise-02).
7. Circulate for cross-team reviewer sign-off; resolve
   NEGOTIATEs on any migration record before publication.
8. Compute each migration's TCO delta via exercise-04 and
   insert the pointer into the record.
9. Schedule the next review (monthly) and the next full cycle
   (quarterly).

---

## 3. Validation steps

A finished utilisation-review + migration-doc pair passes all
of these checks before publication:

- [ ] §2.2 scope and ≥ three non-goals named.
- [ ] §2.1 vocabulary pins utilisation, calibration, vehicle
      fit, efficiency, reliability, verdict list.
- [ ] §2.3 data-contract conformance: vehicle breakdown sums,
      `MIN_VERSION` enforced.
- [ ] §2.4 sub-scores computed for every cell; verdict
      assigned per cell.
- [ ] Every non-`hold` verdict has a matching §2.5 migration
      record.
- [ ] Every migration record has: owner, due date, rollback
      trigger + action, TCO delta pointer, revisit triggers.
- [ ] Decommission verdicts carry owning-team acknowledgement;
      the ten-percent rule (four consecutive months below 10 %
      of `P10`) is applied.
- [ ] Workload-kind efficiency bands named in the review
      header; sub-scores reference the band, not a constant.
- [ ] Calibration report (§2.8) produced and referenced in the
      exercise-01 calibration pointer field.
- [ ] Revisit-trigger firings (§2.8) produced and referenced
      in the exercise-02 revisit-trigger list.
- [ ] Exceptions register has mandatory expiry dates.
- [ ] NEGOTIATE register empty for any migration record set to
      publish.

**Reviewer check — ask the author three cold questions:**

- *"Which cell has the worst calibration, and is the fix an
  exercise-01 refresh or an exercise-02 re-author?"* (Tests
  that the author distinguishes a forecast problem from a
  capacity problem.)
- *"The fraud `right-size-RC` is proposed; what happens to the
  carrying cost until term expiry, and where is it priced?"*
  (Tests that TCO delta pointers are populated and that the
  interim-cost story is coherent.)
- *"A new workload lands next month that doesn't fit any of
  the five workload kinds — which part of the review changes
  and which exercise does it force open?"* (Tests that the
  review understands the boundary with exercise-01.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing review-and-migration-doc
pair is ≥ 2 on every row and ≥ 18 total out of 27.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 3 non-goals | plus pointer to exercises 01 / 02 / 04 |
| **Vocabulary** | not pinned | utilisation only | utilisation + calibration + vehicle fit + verdict list | plus `NEGOTIATE` definition and workload-kind efficiency bands |
| **Data contract** | prose only | partial schema | full §2.3 contract + `MIN_VERSION` enforced | plus sampling-rate per workload kind documented |
| **Sub-scores** | ad hoc | one axis | four axes (cal / fit / eff / rel) with named bands | plus CI handling on sampled efficiency |
| **Verdict mapping** | binary (hold / change) | three verdicts | seven verdicts with explicit score conditions | plus `escalate` and `decommission` ten-percent rule |
| **Migration records** | prose only | partial template | §2.5 fields with owner + due + rollback + TCO delta | plus NEGOTIATE register per record |
| **Feedback artefacts** | absent | one output | calibration report + revisit-trigger firings | plus joinable JSON headers |
| **Worked instantiation** | absent | one cell | at least five cells across ≥ three workload kinds | plus explicit per-cell score reasoning |
| **Governance** | author only | author + reviewer | author + per-cell cross-team reviewer + finance/platform sign-off on migration deltas | plus monthly / quarterly cadence + exceptions register |

Reviewer heuristics — reject on sight if:

- A non-`hold` verdict lacks a matching migration record.
- A migration record lacks a rollback trigger.
- A decommission verdict lacks owning-team acknowledgement.
- Sub-scores reference a single global efficiency constant
  instead of workload-kind bands.
- `MIN_VERSION` on the telemetry feed is not enforced.
- Calibration failure in a cell with correlation flag > 0.6
  does not escalate to exercise-01.
- TCO delta pointers are missing on migrations with capacity
  impact.

---

## 5. Common mistakes

- **Mean utilisation reported instead of calibration.** "The
  cell is 95 % utilised" is not calibration; a cell can hit
  that mean with a wildly mis-shaped distribution and still be
  calibrated below 60 %. Fix: `fraction of windows inside
  [P10, P90]` is the metric.
- **Global efficiency constant.** A single "model_flop_fraction
  ≥ 0.50" rule applied across training, inference, and eval
  workloads. Training and inference have different achievable
  bands; comparing against a global constant creates false
  positives and negatives. Fix: workload-kind bands in the
  review header.
- **Migration without rollback.** The record says "do X"; no
  trigger or condition for undoing X. Three months later a
  reviewer cannot tell whether X worked. Fix: every migration
  has a rollback trigger and action.
- **Over-eager decommission.** A seasonal trough in February
  drops observed consumption below `P10` for four windows; a
  review concludes "decommission" without checking that the
  owning team sees this as seasonal. Fix: ten-percent rule
  requires four consecutive months (not weeks) **and** owning-
  team acknowledgement.
- **Escalate vs right-size confusion.** A calibration failure
  is converted to a `right-size-RC` without escalating the
  forecast. The RC gets fixed; the forecast stays wrong; the
  next quarter the same problem recurs with new numbers. Fix:
  calibration-driven over-/under-provisioning triggers
  `escalate` first (forecast methodology), with a conditional
  `right-size-RC` to recover the carrying cost in the interim.
- **TCO delta inlined.** The review re-prices capacity inline
  with new assumptions; the exercise-04 pricing framework is
  bypassed; two sources of truth emerge. Fix: TCO delta is a
  pointer to an exercise-04 computation, even if it is a
  one-off calculation for the migration.
- **Owners and due dates missing.** Migration records read like
  aspirations. Fix: both are required; without them the record
  is a NEGOTIATE and blocks publication.
- **No NEGOTIATE register.** Migrations that depend on another
  team's work (product team's campaign calendar, mod-403
  programme, mod-408 reliability review) are proposed without
  having been socialised. Fix: NEGOTIATE register per record;
  publication requires the entries that touch the critical
  path to be closed.
- **Telemetry drift ignored.** The utilisation feed's schema
  version falls behind; sub-scores are computed on stale
  signals. Fix: `MIN_VERSION` pin and refusal of non-
  conformant rows.
- **Hold without justification on a watch-worthy cell.** A
  cell lands `hold` on composite scoring but has a sub-score
  of 2 tipping toward 1 (e.g. reliability edging). Fix:
  "hold (watch) with added signal to the watchlist", not a
  silent hold.
- **No feedback artefacts.** The review is a stand-alone doc;
  exercise-01's calibration pointer is never updated;
  exercise-02's revisit-trigger list never fires. Fix: §2.8
  artefacts are required outputs and are published alongside.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Referenced in §2.10 as the threat vocabulary
  underlying any security-bearing eval workload that appears
  in the utilisation review as an `evaluation`-kind cell.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Same binding as [1].
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — official
  standard. The MEASURE function supplies the sub-score
  structure in §2.4 (calibration, vehicle fit, efficiency,
  reliability); the MANAGE function supplies the migration-
  verdict → corrective-action chain in §2.5–§2.7. The §2.8
  feedback artefacts are the MEASURE → MANAGE → MAP loop that
  pushes the realised signal back into the planning
  artefacts. <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: exercise-01 (portfolio demand forecast) — the
  calibration score in §2.4 reads against the exercise-01
  cell's `P10 / P50 / P90`; the §2.8 calibration report is
  the exercise-01 calibration pointer.
- Related: exercise-02 (capacity portfolio selection) — the
  vehicle-fit score reads against the exercise-02 cell's
  floor / base / burst allocation; the §2.8 revisit-trigger
  firings feed into the exercise-02 §2.6 trigger list.
- Related: exercise-04 (CFO-readable TCO model) — every
  migration record's TCO delta pointer resolves to an
  exercise-04 computation.
- Related: mod-403 (foundation-model training programs) — the
  §2.6 Migration 2 example's "ablation benchmark" cites the
  mod-403 programme calendar as the NEGOTIATE path.
- Related: mod-406 (cross-team eval and experimentation) — eval-
  workload cells carry the mod-406 standard's cadence and are
  scored on the same criteria.
- Related: mod-408 (portfolio reliability and incident command)
  — the reliability sub-score in §2.4 and the incident-
  related revisit triggers in §2.6 are the mod-408 handshake.
- Learning file:
  `lessons/mod-407-capacity-cost-and-tco/exercises/exercise-03-utilisation-review-and-migration-doc.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
