# Exercise 01 — Portfolio Demand Forecast (Solution)

Reference solution for
`lessons/mod-407-capacity-cost-and-tco/exercises/exercise-01-portfolio-demand-forecast.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio-level GPU/
accelerator demand forecast** — one document (and one accompanying
machine-readable artefact) that aggregates every ML team's workload
plans into a single capacity-demand surface the capacity, finance,
and platform teams can plan against. The forecast is **not** a
single number; it is a **surface over `(accelerator_class × region
× month × workload_kind × confidence_band)`** with a named author,
named consumers, and an explicit revision cadence.

The reference answer does three things:

- Fixes a **demand decomposition model** that splits every team's
  forecast into four workload kinds (training, inference,
  evaluation, research/exploration), each with its own unit of
  work and its own uncertainty profile, so an aggregator can roll
  rows up without silently equating a batch-inference GPU-hour with
  a long-running training GPU-hour.
- Walks a **worked instantiation** for a synthesised mid-scale SaaS
  ML org (`MidscaleSaaS` — the same scaffolded org the mod-405 and
  mod-406 reference solutions use) with three product teams, two
  shared services, and one research team. The numbers in the worked
  example are **scaffolded illustrative values**, not benchmarked
  case-study facts; do not copy them into a real forecast.
- Supplies a **rubric and validation protocol** a staff peer can
  score in 30 minutes, with explicit named red flags that force
  rejection (naked point forecast, no uncertainty bands, no
  revision cadence).

> The forecast's success criterion is boring. If the capacity team
> (exercise-02) can take this document, pick a capacity-vehicle
> portfolio without guessing which numbers are P50 versus
> aspirational, and the finance team (exercise-04) can price the
> portfolio under a stated assumption without one-on-one meetings
> with every team lead, the forecast works.

This solution is bound to the paired exercises in this module:

- Exercise-02 consumes Section 5's JSON header (the demand surface
  over accelerator-class × region × month × confidence-band) as
  input to the capacity-portfolio selection.
- Exercise-03's utilisation review reads the forecast's P50/P90
  bands retrospectively to grade whether the forecast was
  calibrated and to trigger the migration/rightsizing workflow.
- Exercise-04's CFO-readable TCO model multiplies the demand
  surface by the capacity-portfolio price surface (from
  exercise-02) to produce the quarterly TCO roll-up.

---

## 2. Worked answer — the demand forecast document

### 2.1 Vocabulary (pin at the top of the forecast)

- **Demand.** Compute (and the memory / interconnect / storage it
  implies) that a team expects to consume over a forecast horizon,
  stated as a **work-rate** (e.g. GPU-hours per month) and
  attributed to one **accelerator class**.
- **Accelerator class.** A named SKU or SKU-family at the
  granularity the capacity team buys at — not the vendor's
  marketing name. Example scaffold classes used in §2.7:
  `training-class-A` (large-memory training accelerator),
  `training-class-B` (standard training accelerator),
  `inference-class-A` (high-throughput inference accelerator),
  `inference-class-B` (cost-optimised inference accelerator),
  `cpu-class-A` (CPU-only batch host). The classes are symbolic;
  the capacity team maps class → SKU in exercise-02.
- **Workload kind.** One of `training`, `inference-online`,
  `inference-batch`, `evaluation`, `research`. Each kind has its
  own demand driver, its own unit of work, and its own
  uncertainty profile. §2.3 enumerates them.
- **Confidence band.** `P10`, `P50`, `P90` of the team's forecast
  distribution for the demand on a given row. `P50` is the
  "expected" case; `P90` is the "we plan for this and are not
  surprised" case; `P10` is the floor that still justifies the
  reservation. Exercise-02 uses `P50` for base load, `P90` for
  peak-headroom, `P10` for the reservation-vs-on-demand split.
- **Horizon.** The time axis of the forecast. Standard horizons:
  near (`H+0 … H+3 months`, monthly granularity), mid
  (`H+4 … H+12 months`, quarterly granularity), far (`H+13 … H+24
  months`, half-yearly granularity, labelled "directional only").
- **Driver.** The quantity the team actually plans against —
  users, tickets, API-request rate, training-runs-per-quarter,
  tokens-generated-per-day. Demand is derived from driver via a
  named conversion factor; the forecast captures both.
- **NEGOTIATE.** A number the team authored but has not yet
  agreed with its platform or capacity counter-party. Legitimate
  in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- GPU and accelerator demand for every ML workload the ML org
  owns or is the primary consumer of, over a 24-month horizon
  broken into near / mid / far bands.
- CPU demand that materially co-moves with the ML workload
  (e.g. inference autoscaler CPU, feature-pipeline CPU, eval-
  harness CPU) where the CPU cost is non-trivial fraction of the
  total — rule of thumb: include the CPU row if CPU cost is
  expected to exceed 10 % of GPU cost on that workload.
- Memory, interconnect, and storage that are **implied** by the
  accelerator class — captured in the capacity team's SKU mapping
  (exercise-02), not re-forecast per team.

**Non-goals.**

- Pricing. The forecast is denominated in **work-rates** (GPU-
  hours per month) and **physical units**, not dollars. Pricing is
  exercise-02 (capacity portfolio) and exercise-04 (TCO model);
  mixing pricing into the forecast silently couples driver
  uncertainty with pricing uncertainty and hides both.
- Capacity-vehicle choice (on-demand / reserved / committed-use /
  spot). The forecast enumerates work; exercise-02 chooses how
  the work is bought.
- Non-ML workloads in the broader platform — included only
  insofar as they are a dependency the ML org blocks on (e.g. a
  feature-pipeline CPU row), per the "material co-move" rule in
  the in-scope bullet.
- Firm multi-year commits. The far-horizon band (H+13 … H+24) is
  labelled "directional only"; the finance team does not price it
  for commit decisions, per NIST AI RMF MANAGE guidance [3] on
  reviewing resource allocations as uncertainty resolves.

### 2.3 Workload kinds, drivers, and uncertainty profiles

Each team's rows are classified under one of five workload kinds.
Each kind has a named **driver**, a named **unit-of-work**, and a
named **uncertainty profile** so the aggregator (§2.5) can roll
rows up without equating a 10-day training run with 10 days of
inference traffic.

| Kind | Driver | Unit of work | Typical uncertainty profile | Bounded by |
|---|---|---|---|---|
| `training` | planned training runs per quarter × GPU-hours per run | GPU-hours | Bimodal (go / no-go); `P50` captures the team's base plan, `P90` captures one additional retrain or an ablation sweep | Model-scale decisions, data-refresh cadence, mod-403 training-program calendar |
| `inference-online` | request-rate × tokens-or-items-per-request × GPU-seconds per token-or-item × safety-headroom | GPU-hours | Seasonal (daily + weekly + monthly); use the driver's seasonality, not a flat margin | Product traffic forecast, SLO latency budget, mod-408 incident headroom |
| `inference-batch` | jobs-per-cycle × GPU-hours per job | GPU-hours | Spike-prone (backfills, reprocess events); `P90` must include at least one historical-max spike | Batch-job calendar, data-refresh calendar, re-score-on-model-change events |
| `evaluation` | model-versions-per-quarter × eval-suite GPU-hours per version | GPU-hours | Low-variance within a release cadence; `P90` ≈ `P50 × 1.3` as a default; reconcile against exercise-01 of mod-406 standard's refresh cadence [4] | Mod-406 eval-report release cadence, per-model refresh |
| `research` | researchers × research-weeks × GPU-hours per researcher-week | GPU-hours | Long-tailed; `P90` can be 3–5 × `P50`; cap with a named ceiling (budget-bounded, not demand-bounded) | Research team headcount, named "research capital" ceiling |

**Rule.** Every forecast row names its kind. A row without a kind
is `L0` (not aggregatable; see §2.11 conformance levels).

**Rule.** Every forecast row names its driver. "Training rose 30 %
quarter-over-quarter because we plan one more experiment" is a
driver claim and is reviewable; "training rose 30 %" is not.

### 2.4 Per-team forecast template

Every team produces a row set with this shape; the aggregator
(§2.5) concatenates them. The template is deliberately narrow so
that two teams' forecasts are mechanically combinable without
re-derivation.

Each **row** in a team's forecast:

```yaml
team_id: <string>                 # owning team
workload_id: <string>             # named workload (model + surface)
workload_kind: training | inference-online | inference-batch | evaluation | research
accelerator_class: training-class-A | training-class-B | inference-class-A | inference-class-B | cpu-class-A
region: <string>                  # capacity region (us-east-1, eu-west-1, ...)
horizon_bucket: H+0 … H+3 monthly | H+4 … H+12 quarterly | H+13 … H+24 halfyearly
period: <YYYY-MM or YYYY-Qn or YYYY-H1/H2>
driver:
  name: <string>                  # e.g. "paid-ticket-rate", "training-runs-per-quarter"
  p50: <number>                   # the team's expected driver value in this period
  p90: <number>                   # the team's plan-for-this driver value
  p10: <number>                   # the team's floor driver value
  justification: <≤ 2 sentences>  # why this driver value, with a pointer
conversion:
  unit: <GPU-hours per driver-unit>
  value: <number>                 # how many GPU-hours per unit of driver
  justification: <≤ 2 sentences>  # benchmark run, historical observed rate, vendor datasheet
demand:
  p50_gpu_hours: <derived>        # driver.p50 * conversion.value
  p90_gpu_hours: <derived>        # driver.p90 * conversion.value
  p10_gpu_hours: <derived>        # driver.p10 * conversion.value
assumptions:
  - <string>                      # explicit assumption the row depends on
dependencies:
  - <string>                      # e.g. "mod-403 foundation-model refresh in Q2"
author: <string>
reviewer: <string>                # from platform or peer team
last_reviewed: <iso-8601>
```

**Rule.** `demand.*` fields are **derived**, not authored. The
author authors the driver and the conversion; the aggregator
computes demand. This prevents the pathology where a team
authored a number, forgot the driver, and nobody can later
explain why the number was that high.

**Rule.** Every row has a `reviewer` field that is **not** on the
author's team. The reviewer's job is to confirm the driver and
the conversion are plausible — not to re-forecast the number.

### 2.5 Aggregation rules

The aggregator (platform or capacity team's shared tooling)
concatenates all teams' rows and produces a **demand surface**
over `(accelerator_class × region × month × confidence_band)`.

**Three composition rules.**

1. **Sum `P50` across teams for a given cell.** The median of a
   sum is not the sum of medians in general — but in a capacity-
   planning context where teams' demand is driven by largely
   independent product traffic and training calendars, summing
   `P50` is the conventional and conservative-enough convention.
   State the convention in the forecast's header so a reader
   does not have to recover it.
2. **Sum `P10` as a hard floor; sum `P90` as a soft ceiling.**
   The capacity team will use `sum(P10)` to size the
   committed-use / reserved portion and `sum(P90)` to size the
   on-demand / burst headroom. Do not report `sqrt(sum(variance))`
   or a correlated-tail-aware aggregate without explicit
   methodology; the aggregator keeps the arithmetic
   interpretable.
3. **Flag correlated demand.** Rows whose drivers are the same
   underlying signal (e.g. two product teams both keyed on
   "paid-ticket-rate") must be flagged; the aggregator cannot
   assume independence across teams that share a driver. A
   correlation-flagged cell reports a separate `correlated_p90`
   that is `max(team_p90_in_cell)` rather than `sum`, and a note
   explaining the decomposition.

**Portfolio-level outputs.** For each
`(accelerator_class, region, period)`:

- `base_load = sum(P50 across teams)`
- `floor = sum(P10 across teams)`
- `peak_headroom = sum(P90 across teams)` (with correlation-flag
  note where applicable)
- `concentration = max(team P50) / base_load` — a 0–1 number
  telling the capacity team how much of the demand is one team.
  Concentration > 0.6 is flagged in §2.8 (reporting) as a
  single-team-of-failure risk — the forecast's accuracy on that
  cell is only as good as that team's forecast.

**Reconciliation with observed utilisation.** Every rolling four-
week window, the aggregator joins the forecast surface with the
observed-utilisation surface (exercise-03 produces the
observation). The reconciliation output is a **calibration
report** — per `(accelerator_class, region)`, what fraction of
the observed load fell between `P10` and `P90`? If < 80 %, the
forecast is mis-calibrated; the author team is flagged for a
revision (§2.9 revision cadence).

### 2.6 Uncertainty handling — how teams populate `P10/P50/P90`

Teams that do not have a modelled distribution (the common case)
produce `P10/P50/P90` by a **structured elicitation**, not by
free-hand. The forecast standard requires one of three
elicitation methods per row:

1. **Driver-fit elicitation.** Fit the driver on its own
   historical series (last four quarters), take the point
   forecast as `P50`, the 90th percentile of the historical
   residual distribution added to the point forecast as `P90`,
   the 10th percentile as `P10`. Document the fit method
   (seasonal naïve, ETS, Prophet-equivalent, etc.) in the
   `driver.justification` field.
2. **Reference-class elicitation.** Pick a reference class (e.g.
   "a new product feature with similar traffic drivers at
   `MidscaleSaaS`"), use its observed demand as the driver
   proxy. State the reference class and the handicap applied for
   differences. Reference-class elicitation is the default when
   historical data does not exist for the workload.
3. **Panel elicitation.** Three named engineers on the owning
   team independently write their `P10/P50/P90` for the driver;
   the median of the three is reported, the range (max – min) is
   logged as an "elicitation spread" field. A spread > 50 % of
   the reported `P50` is flagged in §2.8 as "wide" and the row
   is downgraded to `L0` (non-portfolio-aggregatable).

**Rule.** The method is named per row. "We estimate 5000 GPU-
hours a month" without a method is `L0`.

### 2.7 Worked instantiation — `MidscaleSaaS` demand forecast

> The organisation profile, team names, and numeric values below
> are **scaffolded illustrative values** for pedagogical use. They
> are **not** benchmarked case-study facts; do not cite them in a
> real demand forecast.

**Scaffold org (`MidscaleSaaS`).** Three product ML teams
(`fraud`, `search`, `support-triage`), two shared services
(`platform-features`, `platform-eval`), one research team
(`research`). Target regions: `us-east-1`, `eu-west-1`.

Horizon: near (next three months at monthly granularity), mid
(next twelve months at quarterly granularity). The far-horizon
band is marked directional-only and is not aggregated for
capacity-portfolio input.

**Row 1 — `fraud / fraud-scorer` (inference-online, us-east-1,
near).**

- Driver: `paid-ticket-rate` per minute.
  - `P50 = 1,200/min`, `P90 = 1,800/min`, `P10 = 900/min`.
  - Elicitation: driver-fit (seasonal naïve on last four
    quarters' ticket volume; residual 90th pct ≈ 50 % over
    median).
- Conversion: `0.0004 GPU-hours per request` on
  `inference-class-B`. Justification: last 30 days of production
  latency-per-request × active-replicas, normalised.
- Monthly demand (GPU-hours, scaffold):
  - `P50 ≈ 1,200 × 60 × 24 × 30 × 0.0004 ≈ 20,736`
  - `P90 ≈ 31,104`
  - `P10 ≈ 15,552`
- Correlation flag: shares `paid-ticket-rate` with
  `support-triage`. §2.5 rule applied at aggregation time.

**Row 2 — `fraud / fraud-trainer` (training, us-east-1, next
quarter).**

- Driver: training-runs-per-quarter.
  - `P50 = 4`, `P90 = 6`, `P10 = 3`.
  - Elicitation: panel (three named engineers; median 4, spread
    3–6; spread ≈ 75 % of P50; flagged as "wide" — the row is
    `L0` for portfolio aggregation and is reported under an
    exception, with a resolution-by date before the next
    quarter's forecast refresh).
- Conversion: `480 GPU-hours per run` on `training-class-A`.
- Demand (GPU-hours per quarter, scaffold):
  - `P50 ≈ 1,920`, `P90 ≈ 2,880`, `P10 ≈ 1,440`.

**Row 3 — `search / ranker-inference` (inference-online, us-
east-1 + eu-west-1, near).**

- Driver: query-rate per minute (per region).
  - `us-east-1`: `P50 = 20,000/min`, `P90 = 32,000/min`, `P10 =
    15,000/min`.
  - `eu-west-1`: `P50 = 6,000/min`, `P90 = 9,500/min`, `P10 =
    4,500/min`.
  - Elicitation: driver-fit on 90 days of search traffic with
    seasonal (daily + weekly) decomposition.
- Conversion: `0.00008 GPU-hours per query` on
  `inference-class-A`.
- Monthly demand (rounded, scaffold):
  - `us-east-1`: `P50 ≈ 69,120`, `P90 ≈ 110,592`, `P10 ≈
    51,840`.
  - `eu-west-1`: `P50 ≈ 20,736`, `P90 ≈ 32,832`, `P10 ≈
    15,552`.

**Row 4 — `support-triage / assistant-inference` (inference-
online, us-east-1, near).**

- Driver: paid-ticket-rate per minute.
  - `P50 = 400/min` (ratio of tickets requiring assistant).
- Conversion: `0.005 GPU-hours per ticket` on
  `inference-class-A`.
- Monthly demand (scaffold): `P50 ≈ 86,400` GPU-hours.
- Correlation flag with Row 1.

**Row 5 — `platform-features / feature-pipeline` (inference-
batch, us-east-1, near).**

- Driver: feature-refresh-cycles-per-day.
  - `P50 = 48`, `P90 = 72`, `P10 = 36`.
- Conversion: `3 GPU-hours per cycle` on `cpu-class-A` + 0.4 GPU-
  hours per cycle on `inference-class-B` for a lightweight
  embedding step. Two separate rows under the same workload_id
  — the forecast format permits "a workload uses two accelerator
  classes".

**Row 6 — `platform-eval / eval-harness` (evaluation, us-east-1,
near).**

- Driver: model-versions-under-eval per month.
  - `P50 = 10`, `P90 = 14`, `P10 = 7`.
- Conversion: `200 GPU-hours per model-version` on
  `training-class-B` (eval is on heavier hardware than inference
  because the eval suite includes back-to-back runs).
- Monthly demand: `P50 ≈ 2,000`, `P90 ≈ 2,800`, `P10 ≈ 1,400`.

**Row 7 — `research / exploration-pool` (research, us-east-1,
next quarter).**

- Driver: researcher-weeks × GPU-hours per researcher-week.
  - `P50 = 8 researchers × 13 weeks × 150 GPU-hours = 15,600`
  - `P90 = 8 × 13 × 300 = 31,200`
  - Ceiling capped at the research team's named "research
    capital" allocation (not shown here; the ceiling binds `P90`
    down to the allocation).

**Aggregated demand surface (near horizon, us-east-1,
`inference-class-A`, next month).**

- `base_load (P50) ≈ 69,120 + 86,400 = 155,520` GPU-hours.
- `peak_headroom (P90) ≈ 110,592 + ???` — flagged correlated
  because `support-triage` and `fraud` share `paid-ticket-rate`
  (through Row 1's `inference-class-B` and the `fraud` row is
  on a different class, but `search` and `support-triage` share
  concentration dynamics). The correlated `P90` for the shared-
  driver group reports `max(team_P90) = 110,592` on
  `inference-class-A` with a note. The forecast header records
  the correlation.
- `concentration ≈ 86,400 / 155,520 ≈ 0.556` (support-triage is
  the largest contributor at 55.6 %). Under the 0.6 threshold,
  but close — flagged for monitoring, not blocking.

### 2.8 Section 5 equivalent — the forecast report schema

The forecast carries a machine-readable JSON header plus the
rendered Markdown body. The JSON header is the comparability
substrate (same role as the eval-report JSON header in mod-406's
standard [4]). Downstream consumers read it, not the Markdown.

```json
{
  "forecast_id": "<ulid>",
  "forecast_version": "<semver>",
  "author": "<string>",
  "published_at": "<iso-8601>",
  "next_revision": "<iso-8601>",
  "conformance_level": "L1",
  "horizon": {
    "near": "<YYYY-MM .. YYYY-MM>",
    "mid":  "<YYYY-Qn .. YYYY-Qn>",
    "far":  "<YYYY-H1 .. YYYY-Hn>"
  },
  "aggregation_rules": {
    "p50_combination": "sum",
    "p10_combination": "sum",
    "p90_combination": "sum_or_max_on_correlation",
    "correlation_flags": [
      { "driver": "paid-ticket-rate", "teams": ["fraud", "support-triage"] }
    ]
  },
  "rows": [
    {
      "team_id": "fraud",
      "workload_id": "fraud-scorer",
      "workload_kind": "inference-online",
      "accelerator_class": "inference-class-B",
      "region": "us-east-1",
      "period": "2026-01",
      "driver": { "name": "paid-ticket-rate", "p50": 1200, "p90": 1800, "p10": 900, "justification": "<pointer>" },
      "conversion": { "unit": "GPU-hours/request", "value": 0.0004, "justification": "<pointer>" },
      "demand": { "p50_gpu_hours": 20736, "p90_gpu_hours": 31104, "p10_gpu_hours": 15552 },
      "assumptions": ["<string>"],
      "dependencies": ["<string>"],
      "elicitation_method": "driver_fit_seasonal_naive",
      "reviewer": "<human>"
    }
  ],
  "portfolio_cells": [
    {
      "accelerator_class": "inference-class-A",
      "region": "us-east-1",
      "period": "2026-01",
      "base_load_p50": 155520,
      "floor_p10": 67392,
      "peak_headroom_p90": 143424,
      "concentration": 0.556,
      "correlation_note": "support-triage and fraud share paid-ticket-rate driver"
    }
  ],
  "calibration_pointer": "<url to latest calibration report from exercise-03>"
}
```

The rendered Markdown body is the human argument: team-by-team
walk-through of the drivers, named dependencies on upstream
calendars (training programmes, product launches, foundation-
model upgrades), and the summary chart of the portfolio surface.

### 2.9 Revision cadence and governance

- **Quarterly full refresh.** Every team re-authors their rows at
  the start of each quarter; the aggregator republishes the
  portfolio surface. Required.
- **Monthly near-horizon refresh.** The `near` horizon
  (`H+0 … H+3`) is re-numbered monthly; teams whose demand has
  not changed re-attest (`"no change since <date>"`) rather than
  re-authoring.
- **Triggered refresh.** Any of the following triggers a row
  refresh within five business days of the event: a product-
  launch decision affecting demand > 20 % of the row's `P50`; a
  new training programme accepted into mod-403's calendar; an
  SKU or vendor change that invalidates the conversion factor;
  a mod-408 incident whose post-incident review requires a
  capacity-headroom change.
- **Calibration review.** The rolling-four-week calibration
  output (§2.5) is reviewed in a quarterly capacity-planning
  meeting with the capacity team (exercise-02 author), the
  finance team (exercise-04 consumer), the platform team, and
  one Staff ML engineer per contributing team. Teams whose
  calibration < 80 % are required to add an elicitation-method
  diagnostic on the next refresh.
- **Governance.** The aggregator maintains the forecast's SemVer;
  every `L1`-conformant row is signed by author and reviewer.
  Exceptions (e.g. the "wide" row 2 in §2.7) are registered in
  an exceptions log with a mandatory expiry date.

### 2.10 Risk framing — NIST AI RMF alignment

The forecast is a resource-planning artefact; it is also an input
to the org's risk management posture under the NIST AI RMF [3].
Two concrete bindings:

- **MAP function.** The dataset / workload inventory (every
  forecast row names a workload) is part of the NIST AI RMF
  MAP-1 ("context is established and understood") evidence base
  — a Staff reviewer can trace every production ML workload from
  the forecast's row set.
- **MANAGE function.** The revision cadence in §2.9 is the
  operational cadence NIST AI RMF MANAGE-1 (resource allocation
  reviewed as conditions change) requires; the calibration
  review in §2.5 is the MEASURE → MANAGE feedback loop.

The forecast does **not** itself treat security threats (OWASP
ML [1] / MITRE ATLAS [2]). Where a workload exists to measure or
defend against a named threat (adversarial-eval harnesses,
injection-resistance eval suites per mod-406's standard [4]
Section 7), that workload appears as an `evaluation`-kind row
like any other and its driver is the mod-406 standard's eval
cadence.

### 2.11 Conformance levels

Mirrors the three-tier `L0 / L1 / L2` shape from mod-406's
standard [4] so the forecast's conformance aligns with the eval
standard's.

| Level | Rows | Elicitation | Review | Aggregation | Calibration |
|---|---|---|---|---|---|
| **L0** | authored, kind may be missing | free-hand | author only | not portfolio-aggregated | n/a |
| **L1** | authored, kind + driver + conversion named, elicitation method named | one of the three methods in §2.6 | cross-team reviewer signed | portfolio-aggregated per §2.5 rules | rolling 4-week calibration computed |
| **L2** | `L1` plus the driver fit / reference class / panel is documented in an append-only log | named method with its diagnostic (residual distribution, reference-class handicap, panel spread) | cross-team reviewer + capacity team reviewer | portfolio-aggregated + correlation-flagged + concentration computed | last four quarters' calibration ≥ 80 % and documented |

`L1` is the standard for production forecasting. `L0` is honest
for brand-new workloads or exception-register rows. `L2` is for
workloads that drive > 20 % of their accelerator-class cell
(the concentration rule).

---

## Implementation

The reference artefact is a **portfolio-level demand forecast
document + a machine-readable JSON header (§2.8) + an exceptions
register**, not code. The step-by-step execution for a learner
is:

1. Pin the §2.1 vocabulary and §2.2 scope / non-goals at the top
   of the forecast document before any numbers are elicited, so
   every team authors against the same definitions.
2. Enumerate workloads per team against the §2.3 workload-kind
   taxonomy; assign each workload to exactly one of `training`,
   `inference-online`, `inference-batch`, `evaluation`, or
   `research`, and record its driver, conversion, and
   uncertainty profile.
3. Collect per-team rows using the §2.4 template; refuse any row
   where `demand.*` is authored rather than derived from
   `driver × conversion`, or where `elicitation_method` is not
   one of the three §2.6 methods (driver-fit / reference-class /
   panel).
4. Pair each row with a cross-team `reviewer` (different team
   from the author) before aggregation; unreviewed rows go to
   the exceptions register, not the portfolio surface.
5. Aggregate per-cell per §2.5 — sum P50s, sum P10s, apply
   correlation-aware P90 combination (`sum` for independent
   drivers, `max` or explicit correlation adjustment for flagged
   drivers), and compute the concentration metric per cell.
6. Flag cells with `concentration > 0.6` in the Markdown body
   and promote their dominant rows to `L2` conformance per
   §2.11.
7. Produce the §2.8 JSON header; verify it joins by
   `(accelerator_class, region, period)` to the exercise-02
   portfolio-selection input and carries the §2.11 conformance
   level per row.
8. Author the §2.9 revision cadence (quarterly full refresh +
   monthly near-horizon + event-triggered + rolling 4-week
   calibration) and name the calibration pointer back to
   exercise-03 (or `"pending — first publication"` for the
   inaugural forecast).
9. Circulate to finance (exercise-04) and capacity (exercise-02)
   reviewers; resolve wide-spread rows into the exceptions
   register with mandatory expiry dates before publication.
10. Schedule the first exercise-03 calibration review for the
    rolling four-week window after publication; the forecast is
    not considered steady-state until one full calibration cycle
    has closed.

---

## 3. Validation steps

A finished portfolio demand forecast passes all of these checks
before publication:

- [ ] §2.2 scope and ≥ three non-goals named (pricing, capacity-
      vehicle choice, firm multi-year commits).
- [ ] §2.1 vocabulary pins accelerator-class, workload-kind,
      confidence-band, horizon, driver.
- [ ] Every row names its `workload_kind`, `accelerator_class`,
      `region`, `period`, `driver`, `conversion`, and
      `elicitation_method`.
- [ ] `demand.*` fields are **derived**, not authored (the author
      wrote driver + conversion; the aggregator computed demand).
- [ ] Every row has a `reviewer` field, and the reviewer is on a
      different team from the author.
- [ ] Elicitation method is one of the three in §2.6 (driver-fit
      / reference-class / panel), not free-hand.
- [ ] Aggregation rule header names the `P50` / `P10` / `P90`
      combination conventions.
- [ ] Correlated drivers across teams are flagged and the
      correlation note is in the portfolio cells.
- [ ] Concentration is computed per cell; cells with
      concentration > 0.6 are flagged in the Markdown body.
- [ ] Calibration pointer to the rolling-four-week reconciliation
      from exercise-03 is present (or marked `"pending — first
      publication"` for the inaugural forecast).
- [ ] Revision cadence (quarterly + monthly near-horizon +
      triggered events + calibration review) is named in the
      body.
- [ ] Exceptions register exists and has mandatory expiry dates;
      any `"wide"` elicitation-spread row is in the register.
- [ ] Far-horizon band is labelled directional-only and is **not**
      aggregated for capacity-portfolio input.

**Reviewer check — ask the author three cold questions:**

- *"If `support-triage`'s ticket rate doubles next quarter, which
  rows need to be re-authored and which only need re-aggregation?"*
  (Tests that correlated-driver handling is understood: both
  `support-triage` and `fraud` rows need re-authoring because
  they share `paid-ticket-rate`.)
- *"What is the P90 total `inference-class-A` demand in us-east-1
  next month, and can I reason about whether it is correlated or
  independent of other classes' demand?"* (Tests that the JSON
  `portfolio_cells` block is populated and the correlation note
  is readable.)
- *"The eval team added a new evaluation suite that doubles
  `conversion.value` on the eval rows — what breaks in the
  forecast and in the downstream exercise-02 capacity portfolio?"*
  (Tests that the author can trace a conversion-factor change
  to the triggered-refresh clause and the downstream impact.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing forecast is ≥ 2 on every row
and ≥ 18 total out of 27.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 3 non-goals | plus pointer to exercises 02 / 03 / 04 and mod-406 eval cadence for the hand-offs |
| **Vocabulary** | not pinned | pinned, no horizon bands | pinned, workload kinds + accelerator classes + confidence bands + horizon bands | plus named conformance levels |
| **Row template** | partial | ≥ 7 of 10 fields | all 10 fields + derived-demand rule | plus per-row reviewer from another team |
| **Workload-kind coverage** | one kind | two kinds | four or five kinds named with distinct drivers | plus named uncertainty profile per kind |
| **Elicitation** | free-hand | one method | one of three named methods per row | plus diagnostic per method (residuals / handicap / spread) |
| **Aggregation rules** | sums only | sums + one band | sum P50 / sum P10 / sum P90 + correlation handling | plus concentration metric per cell |
| **Report schema** | prose only | partial JSON | full JSON header + portfolio_cells block | plus rendered Markdown argument alongside JSON |
| **Revision cadence** | absent | quarterly only | quarterly + monthly near + triggered events + calibration review | plus governance roles named (aggregator, cross-team reviewer, capacity/finance consumers) |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined with named requirements per level | plus concentration-driven upgrade to `L2` for heavy cells |

Reviewer heuristics — reject on sight if:

- The forecast is a single aggregate number, not a surface.
- `demand.*` is authored instead of derived.
- No elicitation method is named on any row.
- No reviewer named on any row, or reviewers are all on-team.
- No correlation handling across teams that share a driver.
- No revision cadence or no triggered-refresh clause.
- Pricing is embedded in the forecast (demands denominated in
  dollars, not GPU-hours).
- Far-horizon band aggregated into near-horizon totals.

---

## 5. Common mistakes

- **Pricing embedded in the forecast.** The forecast prices
  demand in dollars by multiplying GPU-hours by a current rate.
  Capacity-vehicle choice (exercise-02) and TCO (exercise-04)
  then have to reverse-engineer the implicit rate to re-price.
  Fix: forecast is denominated in GPU-hours and accelerator
  class; pricing is downstream.
- **Point forecast only.** `P50` is reported; `P10/P90` omitted;
  the capacity team sizes to `P50` and is caught out by the
  first peak. Fix: three bands mandatory; elicitation method
  named per row.
- **Free-hand elicitation.** "We think we'll need around 5000
  GPU-hours a month" without a driver, conversion, or method.
  Fix: one of the three elicitation methods in §2.6, with the
  method's diagnostic documented.
- **Workload kinds collapsed.** All rows aggregated as a single
  "GPU demand" number. Training-run demand and inference-online
  demand are not interchangeable; aggregating them as if they
  are hides the cell structure the capacity team needs. Fix:
  workload-kind per row.
- **Single accelerator class.** All demand reported on one
  class because the author "doesn't know yet" which class the
  workload will land on. Fix: author picks a plausible class
  and marks a `NEGOTIATE` for the alternate; capacity team
  resolves in exercise-02.
- **Concentration not computed.** The forecast shows total
  demand per cell but not what fraction comes from any single
  team. The cell with 80 % concentration on one team is treated
  the same as a diversified cell. Fix: `concentration` field in
  every portfolio cell; threshold alert at > 0.6.
- **Correlation across teams silently dropped.** Two product
  teams keyed on `paid-ticket-rate` are summed independently.
  A single tail event (holiday spike, incident) hits both; the
  combined `P90` under-estimates the actual peak by assuming
  independence. Fix: §2.5 correlation flag + `max(team_P90)` on
  the correlated group.
- **No revision cadence.** The forecast is a one-shot document;
  it ages silently; the capacity team is planning against a
  six-month-old picture. Fix: quarterly full refresh + monthly
  near-horizon refresh + triggered events.
- **No calibration loop.** The forecast is never scored against
  realised demand; teams' optimism (or pessimism) is never
  exposed. Fix: rolling-four-week calibration via exercise-03;
  teams with < 80 % calibration are flagged for a diagnostic
  before the next refresh.
- **Far-horizon band aggregated into finance commits.** The
  H+13 … H+24 directional-only band is multiplied by a price
  and turned into a multi-year reserved-capacity ask. Fix:
  label the far band directional-only; exercise-02 does not
  consume it for commit decisions.
- **Reviewer same-team-as-author.** A row's reviewer is the
  author's manager or a peer on the same team. The failure mode
  is systemic optimism: the team's internal gut is just the
  team's internal gut, re-signed. Fix: reviewer on a different
  team.
- **Elicitation-spread downgrade ignored.** A panel elicitation
  returns 3, 4, 6 — spread > P50; the row is aggregated as if
  it were `L1`-grade. Fix: the "wide" rule in §2.6 downgrades
  the row to `L0` and files an exception with a resolution date.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official project.
  Not materially binding on a demand forecast, but referenced in
  §2.10 as the threat vocabulary a mod-406-compliant eval
  workload would be measuring; such workloads appear in this
  forecast as `evaluation`-kind rows.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Referenced in §2.10 under the
  same binding as [1]. <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — official
  standard. The MAP function supplies the context-and-inventory
  binding in §2.10: every production ML workload is traceable
  from the forecast's row set. The MANAGE function supplies the
  revision-cadence binding in §2.9 and §2.10: resource
  allocation is reviewed as conditions change; the §2.5
  calibration loop is the MEASURE → MANAGE feedback. The
  far-horizon directional-only boundary in §2.2 aligns with the
  MANAGE principle of reviewing allocations as uncertainty
  resolves rather than pre-committing against unresolved
  uncertainty. <https://www.nist.gov/itl/ai-risk-management-framework>
- [4] mod-406 exercise-01 — Org-Scope Offline Eval Harness
  Standard. The eval-row cadence and the `L0 / L1 / L2`
  conformance shape are inherited from the mod-406 standard;
  the forecast's §2.11 mirrors that shape.
  `modules/mod-406-cross-team-eval-and-experimentation/exercise-01-org-scope-eval-harness-standard/SOLUTION.md`
- Related: exercise-02 (capacity portfolio selection) — this
  forecast's §2.5 portfolio cells are the input to exercise-02's
  capacity-vehicle choice.
- Related: exercise-03 (utilisation review and migration doc) —
  this forecast's §2.5 calibration output is produced by
  exercise-03's rolling-four-week reconciliation; exercise-03
  also owns the migration decision when a cell is miscalibrated.
- Related: exercise-04 (CFO-readable TCO model) — this
  forecast's demand surface, multiplied by the exercise-02
  capacity-portfolio price surface, is the input to
  exercise-04's quarterly TCO roll-up.
- Related: mod-403 (foundation-model training programs) — the
  `training`-kind row dependencies in §2.3 are driven by the
  mod-403 training calendar.
- Related: mod-408 (portfolio reliability and incident command)
  — `inference-online`-kind rows' safety-headroom term in §2.3
  is sized against mod-408's incident-headroom expectations.
- Learning file:
  `lessons/mod-407-capacity-cost-and-tco/exercises/exercise-01-portfolio-demand-forecast.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
