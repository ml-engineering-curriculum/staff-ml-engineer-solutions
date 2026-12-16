# Exercise 02 — Capacity Portfolio Selection (Solution)

Reference solution for
`lessons/mod-407-capacity-cost-and-tco/exercises/exercise-02-capacity-portfolio-selection.md`.

---

## 1. Solution overview

The exercise asks the learner to take the **portfolio demand
forecast** from exercise-01 and author a **capacity-portfolio
selection** — a two-to-four-page decision document that commits
each `(accelerator_class × region × period)` cell of the forecast
to a **mix of capacity vehicles** (on-demand, reserved /
committed-use, spot / preemptible, and — where applicable —
colocated / owned hardware). The document commits numbers (what
fraction goes to which vehicle), names the counter-parties
(which vendor, which SKU, which contract term), and names the
revisit triggers (the events that force the mix to be re-
authored before the next quarterly refresh).

The reference answer does three things:

- Fixes a **decision framework**: four vehicle types with named
  properties, a layered-portfolio construction rule (floor →
  base → burst → research), a cell-level scoring table, and a
  single-page summary surface the finance team (exercise-04)
  reads.
- Walks a **worked instantiation** against the `MidscaleSaaS`
  forecast from exercise-01 §2.7, committing each cell to a
  mix. The numbers are **scaffolded illustrative values**, not
  benchmarked case-study facts; vendor names referenced are
  used only as **generic categories** (hyperscaler, GPU-cloud
  specialist, colocation provider) — never as a buy
  recommendation.
- Supplies a **rubric and revisit-trigger list** a Staff peer
  can score in 30 minutes, with explicit named red flags that
  force rejection.

> The portfolio-selection success criterion is boring. If the
> finance team (exercise-04) can read the single-page summary
> and price the portfolio under a stated set of pricing
> assumptions, and the capacity-ops team can execute each
> vehicle's commit without re-interpreting the forecast or the
> SLA, the selection works.

This solution is bound to the paired exercises in this module:

- Exercise-01's demand surface is the **input**. The portfolio
  is a function over the same `(accelerator_class × region ×
  period)` cells.
- Exercise-03's utilisation review reads this portfolio's
  committed-vehicle floor against observed utilisation; if the
  floor is consistently under-consumed, exercise-03's migration
  doc proposes a downsize or a workload-migration at the next
  revisit trigger.
- Exercise-04's TCO model prices this portfolio — the pricing
  assumption file is a named artefact produced here and
  consumed there.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the document)

- **Capacity vehicle.** A named commercial arrangement by which
  accelerator capacity is procured. Four vehicles considered:
  - **On-demand (OD).** Pay-per-use; no commitment; highest unit
    price; instant provisioning (modulo supply); vendor retains
    all supply risk.
  - **Reserved / committed-use (RC).** A multi-month or multi-
    year commitment in exchange for a discounted unit price;
    commitment is to a quantity (and often to an SKU or SKU
    family) over a term. Un-used commitment is paid for
    regardless.
  - **Spot / preemptible (SP).** Deeply discounted capacity that
    can be reclaimed by the vendor with short notice (seconds
    to minutes). Only usable by workloads that can tolerate
    interruption or can checkpoint cheaply.
  - **Owned / colocated (OC).** Hardware the org capitalises and
    operates (or has operated on its behalf in a colocation
    facility). Highest upfront capital commitment, lowest
    marginal unit cost at steady state, longest change-horizon,
    carries supply-chain and operational risk.
- **Vehicle properties.** Per vehicle, the document lists:
  `unit_price_factor` (symbolic multiplier relative to OD; e.g.
  `RC = 0.6 × OD` is a scaffolded placeholder — real pricing is
  vendor-specific and periodic), `commitment_term`,
  `interruption_tolerance`, `provisioning_lead_time`,
  `change_horizon`, `supply_risk_owner`.
- **Layer.** A named slice of the demand surface. Four layers:
  - **Floor.** Demand that is almost certain to be consumed
    (`sum(P10)` per cell from exercise-01). Candidate for the
    deepest commits.
  - **Base.** Steady expected demand above the floor (`sum(P50)
    – sum(P10)`). Candidate for shorter-term commits or lower-
    term RC.
  - **Burst.** Peak-headroom demand above base (`sum(P90) –
    sum(P50)`). Candidate for OD or SP depending on interruption
    tolerance.
  - **Research.** Workload-kind `research` rows; capped by the
    "research capital" ceiling named in exercise-01; typically
    SP first with an OD fallback.
- **Interruption tolerance.** Per workload-kind (not per
  vehicle). Named per cell in the portfolio: `tolerant`,
  `tolerant-with-checkpointing`, `partial`, `intolerant`.
  Governs whether SP is admissible for that cell.
- **Revisit trigger.** A named event that forces the portfolio
  to be re-authored before the next quarterly refresh.
  Non-exhaustive list in §2.6.
- **NEGOTIATE.** A line item the author wants but has not yet
  socialised with the finance, legal, or vendor counter-party.
  Legitimate in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- Allocation of the exercise-01 demand surface to a mix of the
  four vehicles for a 12-month planning horizon (near + mid of
  the exercise-01 horizon bands).
- Per-cell commitment terms and the counter-party category for
  each RC and OC line.
- The named interruption-tolerance per cell that determines SP
  admissibility.
- The revisit-trigger list that governs re-authoring.

**Non-goals.**

- Vendor-SKU selection. The portfolio names vehicle categories
  and generic vendor types (hyperscaler-A, GPU-cloud specialist-
  B, colocation facility-C). The capacity-ops team maps the
  generic category to a specific SKU in the procurement step
  that follows. Avoid naming specific SKU prices inline; the
  pricing artefact is a separate file (`pricing-assumptions.yaml`)
  so it can be refreshed without re-authoring the portfolio.
- Pricing. The portfolio names **share** and **vehicle**; the
  TCO model (exercise-04) prices it under the current pricing
  assumption file.
- Far-horizon (H+13 … H+24) commits. The exercise-01 far band
  is directional-only; a commit against it is a NEGOTIATE until
  the band is promoted to mid at the next quarterly refresh.
- Operational tooling. Autoscaler policy, spot-reclaim handling
  code, savings-plan API glue — these are platform-team
  deliverables outside the portfolio-selection document.

### 2.3 Vehicle properties table

| Property | OD | RC | SP | OC |
|---|---|---|---|---|
| Unit-price factor (relative to OD) | 1.0 | 0.5–0.7 × OD (symbolic) | 0.2–0.4 × OD (symbolic; interruption-costed) | 0.3–0.5 × OD amortised (symbolic; depreciation + opex) |
| Commitment term | none | 1 / 3 years typical | none (per-second) | 3+ year amortisation |
| Interruption tolerance required | none | none | tolerant or tolerant-with-checkpointing | none |
| Provisioning lead time | seconds | hours (first commit) + weeks (contract) | seconds, with reclaim risk | months (hardware acquisition + install) |
| Change horizon | seconds | tied to term | seconds | years |
| Supply-risk owner | vendor | vendor within term | vendor, partial | ML org / colocation operator |

Rows marked "symbolic" are placeholders — the real factors
depend on vendor, SKU, region, commit depth, and time; they
live in the separate `pricing-assumptions.yaml` artefact rather
than inline here, so a refresh of pricing does not require re-
authoring the portfolio. Any specific unit-price factor claim
in a real portfolio document must cite the vendor's current
published rate or a current negotiated-rate memo — not this
table. Current unit-price factors vary by vendor, region,
commit depth, and SKU and change on a cadence shorter than this
document's revision cycle; cite the current
`pricing-assumptions.yaml` in the published portfolio rather
than inline numbers.

### 2.4 Layered-portfolio construction rule

The portfolio is constructed **by layer**, per cell:

1. **Floor layer.** `demand = sum(P10)` from exercise-01 per
   `(accelerator_class, region, period)`. Candidate vehicle: the
   deepest-commit admissible. Default: **RC** at the longest
   term the finance team permits (common 1y or 3y). **OC**
   admissible when the floor layer is both (a) large enough to
   amortise upfront capital (threshold varies — document the
   threshold in the portfolio header) and (b) stable over the
   OC change-horizon (3+ years).
2. **Base layer.** `demand = sum(P50) − sum(P10)`. Candidate
   vehicle: **shorter RC** (e.g. 1y savings-plan-style) plus
   **OD** headroom. The base is where RC depth is most
   negotiable; the finance team's RC budget is usually the
   binding constraint, not the demand model.
3. **Burst layer.** `demand = sum(P90) − sum(P50)`. Candidate
   vehicle: **OD** for intolerant cells; **SP** for tolerant /
   tolerant-with-checkpointing cells; **OD fallback to SP** for
   partial cells (i.e. attempt SP, fall back to OD on reclaim).
4. **Research layer.** `demand ≤ research-capital ceiling`.
   Candidate vehicle: **SP-first with OD fallback**, bounded by
   the ceiling. Research workloads are expected to tolerate
   interruption by construction; cases that cannot (mod-403
   long-horizon training runs that participate in the research
   layer) revert to RC or OD.

**Three construction rules.**

1. **Never commit beyond the floor.** `sum(RC + OC) ≤ sum(P10)`
   per cell unless the finance team explicitly accepts a
   deeper-commit risk position with a named rationale in the
   NEGOTIATE register. Committing to `P50` means paying for
   roughly 50 % of the cells' committed quantity whenever a
   cell under-delivers; committing to `P10` means paying for
   almost none.
2. **Never source a cell more than two vehicles deep.** A single
   cell with three or four vehicles is untraceable at the
   quarterly review. If a cell seems to need three vehicles,
   decompose it (by region, by workload within the cell) until
   each sub-cell has at most two.
3. **Interruption tolerance per cell, not per vehicle.** SP
   admissibility is a property of the workload-kind in the
   cell (set in exercise-01), not a property the portfolio
   author can override. `inference-online` cells with
   intolerant SLOs do not use SP regardless of discount.

### 2.5 Cell-level scoring table

For each cell, the portfolio author scores the candidate
allocation on five axes. The scoring is a reasonableness check
on the construction rule, not a replacement for it.

| Axis | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Fit to floor (RC + OC ≤ sum(P10)) | over-committed | at floor | within 90–100 % of floor | within 80–95 % with named justification |
| Burst responsiveness | OD-only; cost ignored | OD + unused SP capability | OD for intolerant cells, SP for tolerant | plus OD fallback for partial cells |
| Supply diversification | single vendor | two vendors, same category | two categories (e.g. hyperscaler + GPU-cloud specialist) | plus colocation or multi-region split for strategic cells |
| Interruption-tolerance accuracy | SP on intolerant cells | SP on partial with no fallback | SP matches the cell's named tolerance | plus checkpointing SLA cited for tolerant-with-checkpointing cells |
| Governance | author only | author + reviewer | author + reviewer + finance sign-off | plus revisit-trigger per cell |

A passing cell is ≥ 2 on every axis. A portfolio is passing when
every cell is passing or is on the exceptions register with an
expiry.

### 2.6 Revisit triggers

The portfolio is re-authored on the quarterly cadence from
exercise-01 §2.9. In addition, these named events force a
targeted re-author of the affected cells within the stated
window:

- **Vendor pricing change.** Any published change to a used SKU's
  on-demand or committed-use rate ≥ 10 % → re-author the
  affected cells within 10 business days.
- **Supply event.** A documented supply shortage or quota reduction
  in a used SKU / region → re-author the affected cells within
  5 business days and NEGOTIATE a diversification plan.
- **Forecast delta > 20 %.** Any exercise-01 refresh where a
  cell's `P50` changes by more than 20 % → re-author the cell.
- **Calibration failure.** An exercise-03 calibration output
  where the cell's observed demand fell outside the P10–P90
  band → re-author the cell and file an elicitation diagnostic
  for the author team.
- **SLO or mod-408 directive.** A reliability incident whose
  post-incident review names a capacity-headroom change → re-
  author the burst layer of the affected cells.
- **New workload type.** A workload whose characteristics do not
  fit the five workload kinds in exercise-01 §2.3 → NEGOTIATE a
  new kind and re-author the portfolio header.
- **Term expiry.** Any RC or OC approaching expiry within 90
  days → re-author the floor layer of the affected cells to
  decide renew / resize / replace.

### 2.7 Worked instantiation — portfolio against `MidscaleSaaS`
exercise-01 §2.7

> Values are **scaffolded illustrative values** from exercise-01
> §2.7. They are **not** benchmarked case-study facts; do not
> copy them into a real portfolio document. Vendor categories
> below (hyperscaler-A, GPU-cloud specialist-B, colocation
> facility-C) are **generic category labels**, not
> recommendations for any actual vendor.

**Cell 1 — `inference-class-A`, us-east-1, 2026-01.**

- From exercise-01: `floor_P10 ≈ 67,392` GPU-hours, `base_P50 ≈
  155,520`, `peak_P90 ≈ 143,424` (correlation-flagged),
  `concentration ≈ 0.556`.
- Interruption tolerance: `intolerant` (search + support-triage
  online inference).
- Construction:
  - Floor layer: 60,000 GPU-hours on RC-1y with hyperscaler-A
    (≈ 90 % of `P10`, below floor per Rule 1; the 10 % slack
    accounts for intra-month variance).
  - Base layer: ~88,000 GPU-hours on OD with hyperscaler-A for
    the near-term, with a `NEGOTIATE` to shift a portion to a
    2y RC on hyperscaler-A if the exercise-03 calibration for
    Q4 2025 returns ≥ 80 %.
  - Burst layer: OD with hyperscaler-A; SP not admissible
    (intolerant cell).
  - Research layer: n/a.
- Supply diversification: single vendor currently. Diversification
  NEGOTIATE filed to establish a secondary region
  (`us-east-2`) RC with the same vendor plus an exploratory
  quote from GPU-cloud specialist-B.
- Score: Fit 2, Burst 2, Supply 1, Interruption 3, Governance 2.
  Pass (minimum 2 on every axis blocked by Supply=1; NEGOTIATE
  carries the diversification commitment).

**Cell 2 — `inference-class-B`, us-east-1, 2026-01
(`fraud-scorer`).**

- From exercise-01 Row 1: `P10 ≈ 15,552`, `P50 ≈ 20,736`, `P90 ≈
  31,104`.
- Interruption tolerance: `intolerant` (fraud online inference
  with SLO).
- Construction: floor 14,000 GPU-hours RC-1y (hyperscaler-A);
  base-layer 6,700 OD; burst-layer OD. SP not admissible.
- Score: all axes ≥ 2.

**Cell 3 — `training-class-A`, us-east-1, 2026 Q1
(`fraud-trainer`).**

- From exercise-01 Row 2: `P10 ≈ 1,440`, `P50 ≈ 1,920`, `P90 ≈
  2,880` GPU-hours per quarter. Row is on the exceptions
  register (wide elicitation spread).
- Interruption tolerance: `tolerant-with-checkpointing` (training
  job with native checkpoint support).
- Construction: floor 1,200 GPU-hours RC-1y (hyperscaler-A);
  base-layer and burst-layer SP (hyperscaler-A) with OD
  fallback; checkpointing SLA named in the row NEGOTIATE.
- Score: all axes ≥ 2 pending exceptions-register resolution.

**Cell 4 — `training-class-B`, us-east-1, 2026-01 (eval
harness).**

- From exercise-01 Row 6: `P10 ≈ 1,400`, `P50 ≈ 2,000`, `P90 ≈
  2,800` GPU-hours per month.
- Interruption tolerance: `partial` (eval is restartable but
  deadline-sensitive to the model-release calendar).
- Construction: floor 1,200 GPU-hours RC-1y (hyperscaler-A);
  base layer SP with OD fallback (hyperscaler-A); burst layer
  SP with OD fallback.
- Score: all axes ≥ 2.

**Cell 5 — `cpu-class-A`, us-east-1, 2026-01 (feature
pipeline).**

- From exercise-01 Row 5: `P10 ≈ 108`, `P50 ≈ 144`, `P90 ≈ 216`
  per day → scaled per month.
- Interruption tolerance: `tolerant-with-checkpointing` (jobs
  are restartable daily cycles).
- Construction: floor on RC-1y; base layer OD; burst layer SP
  with OD fallback.
- Score: all axes ≥ 2.

**Cell 6 — `inference-class-A`, eu-west-1, 2026-01 (search
ranker in EU).**

- From exercise-01 Row 3 EU slice: `P10 ≈ 15,552`, `P50 ≈
  20,736`, `P90 ≈ 32,832` GPU-hours.
- Interruption tolerance: `intolerant`.
- Construction: floor on RC-1y (hyperscaler-A EU region); base +
  burst OD. Supply NEGOTIATE filed to explore multi-region
  spill-to-us-east-1 for burst if an EU supply event occurs
  (data-residency constraints named separately).
- Score: Fit 2, Burst 2, Supply 2 (EU-specific, with the
  NEGOTIATE), Interruption 3, Governance 2. Pass.

**Cell 7 — `research` layer, us-east-1, 2026 Q1.**

- From exercise-01 Row 7: `P50 ≈ 15,600`, `P90 ≈ 31,200` (capped
  at the research capital ceiling).
- Interruption tolerance: `tolerant` (research by construction).
- Construction: SP-first (hyperscaler-A + an exploratory quote
  from GPU-cloud specialist-B for diversification), OD
  fallback to the ceiling only.
- Score: all axes ≥ 2.

**Portfolio summary (near-horizon, us-east-1 primary).**

| Cell | Floor (RC+OC) | Base | Burst | Research | Vendor mix |
|---|---|---|---|---|---|
| inference-class-A us-east-1 2026-01 | 60,000 RC-1y | 88,000 OD | OD | — | hyperscaler-A (NEGOTIATE: secondary) |
| inference-class-B us-east-1 2026-01 | 14,000 RC-1y | 6,700 OD | OD | — | hyperscaler-A |
| training-class-A us-east-1 2026-Q1 | 1,200 RC-1y | SP + OD fallback | SP + OD fallback | — | hyperscaler-A |
| training-class-B us-east-1 2026-01 | 1,200 RC-1y | SP + OD fallback | SP + OD fallback | — | hyperscaler-A |
| cpu-class-A us-east-1 2026-01 | floor RC-1y | OD | SP + OD fallback | — | hyperscaler-A |
| inference-class-A eu-west-1 2026-01 | ~14,000 RC-1y | OD | OD | — | hyperscaler-A (NEGOTIATE: spill) |
| research us-east-1 2026-Q1 | — | SP | SP | ceiling-bounded SP+OD | hyperscaler-A + GPU-cloud specialist-B (NEGOTIATE) |

Quantities are symbolic; the summary surface in the real
portfolio is the authoritative one the finance team reads.

### 2.8 Single-page summary surface (schema)

The portfolio's JSON header mirrors exercise-01's shape so the
TCO model (exercise-04) can join them by `(accelerator_class,
region, period)`.

```json
{
  "portfolio_id": "<ulid>",
  "portfolio_version": "<semver>",
  "forecast_pointer": "<url to exercise-01 forecast JSON>",
  "pricing_assumptions_pointer": "<url to pricing-assumptions.yaml>",
  "author": "<string>",
  "published_at": "<iso-8601>",
  "next_revision": "<iso-8601>",
  "cells": [
    {
      "accelerator_class": "inference-class-A",
      "region": "us-east-1",
      "period": "2026-01",
      "layers": {
        "floor":   { "quantity_gpu_hours": 60000, "vehicle": "RC-1y", "vendor_category": "hyperscaler-A" },
        "base":    { "quantity_gpu_hours": 88000, "vehicle": "OD", "vendor_category": "hyperscaler-A" },
        "burst":   { "quantity_gpu_hours": 55000, "vehicle": "OD", "vendor_category": "hyperscaler-A" }
      },
      "interruption_tolerance": "intolerant",
      "concentration_from_forecast": 0.556,
      "supply_diversification_note": "single vendor; diversification NEGOTIATE filed",
      "revisit_triggers": ["term_expiry", "forecast_delta_20pct", "calibration_failure"],
      "score": { "fit": 2, "burst": 2, "supply": 1, "interruption": 3, "governance": 2 }
    }
  ],
  "exceptions_register": [
    { "cell": "training-class-A/us-east-1/2026-Q1", "reason": "wide elicitation spread in forecast", "expiry": "<iso-8601>" }
  ],
  "negotiates": [
    { "topic": "secondary-vendor for inference-class-A us-east-1", "owner": "<human>", "due": "<iso-8601>" }
  ]
}
```

### 2.9 Governance

- **Author.** Named Staff ML engineer or capacity-team lead.
- **Reviewer.** Finance team (TCO consumer) and platform team
  (capacity operator). Reviewer sign-off is a precondition for
  the portfolio moving out of draft.
- **Exceptions register.** Any cell whose score is below 2 on an
  axis, or whose construction deviates from §2.4 Rule 1 (never
  commit beyond the floor), is on the exceptions register with
  a mandatory expiry.
- **NEGOTIATE register.** Line items awaiting vendor, finance,
  or legal resolution; publication requires zero NEGOTIATEs in
  the floor layer of any cell.
- **Revision cadence.** Quarterly full refresh plus the §2.6
  triggered events.
- **Non-conformance consequence.** A cell operated outside its
  declared allocation for two consecutive months is flagged in
  exercise-03's utilisation review and triggers a §2.6
  revisit.

### 2.10 Risk framing — NIST AI RMF alignment

The portfolio is a resource-allocation artefact. Its binding to
the NIST AI RMF [3] is in the MANAGE function: allocations are
re-authored as conditions change (the §2.6 revisit-trigger
list); risk-informed vehicle choice (supply diversification,
interruption-tolerance accuracy) is a MANAGE-3 ("resources
required to manage AI risks are allocated") concern. The
portfolio does not itself measure or defend against OWASP ML
[1] / MITRE ATLAS [2] threats; the security-driven workloads
that do (adversarial-eval harnesses, injection-resistance eval
suites) are already represented in the forecast's row set as
`evaluation`-kind rows and are sourced by this portfolio
accordingly.

---

## Implementation

The reference artefact is a **two-to-four-page portfolio
selection document + JSON summary + pricing-assumptions file**,
not code. The step-by-step execution for a learner is:

1. Pull the exercise-01 demand surface and confirm each cell has
   `floor_P10 / base_P50 / peak_P90`, `concentration`, and any
   correlation flag.
2. For each cell, record the workload-kind mix (from the
   exercise-01 row-set under the cell) and derive the cell's
   interruption-tolerance by the strictest-workload rule.
3. Build the four-layer construction per §2.4, honouring Rule 1
   (never commit beyond floor), Rule 2 (at most two vehicles
   per cell), Rule 3 (tolerance per cell, not per vehicle).
4. Score each cell per §2.5. Fix cells < 2 on any axis by either
   changing the construction or filing an exception /
   NEGOTIATE.
5. Produce the JSON summary per §2.8; verify it joins by
   `(accelerator_class, region, period)` to the exercise-01
   forecast JSON and will join to the exercise-04 TCO model.
6. Separate the pricing assumptions into
   `pricing-assumptions.yaml` (not inlined) so a price refresh
   does not require re-authoring the portfolio.
7. Author the §2.6 revisit-trigger section with per-cell
   triggers in the JSON.
8. Circulate for finance + platform review; resolve NEGOTIATEs
   in the floor layer before publication.
9. Schedule the first exercise-03 calibration review for the
   rolling four-week window after publication.

---

## 3. Validation steps

A finished capacity-portfolio selection passes all of these
checks before publication:

- [ ] §2.2 scope and ≥ three non-goals named (SKU selection,
      pricing, far-horizon commits, operational tooling).
- [ ] §2.1 vocabulary pins the four vehicles, four layers, four
      tolerance levels, and the revisit-trigger definition.
- [ ] §2.3 vehicle-properties table present; unit-price factors
      labelled symbolic; concrete rates deferred to the
      `pricing-assumptions.yaml` artefact.
- [ ] Every cell scored per §2.5.
- [ ] Construction Rule 1 verified: `RC + OC ≤ P10` per cell
      (or an exception on file with an expiry).
- [ ] Construction Rule 2 verified: no cell sourced more than
      two vehicles deep.
- [ ] Construction Rule 3 verified: SP only on tolerant /
      tolerant-with-checkpointing cells (or partial with OD
      fallback).
- [ ] §2.6 revisit-trigger list present; per-cell triggers in
      the JSON.
- [ ] §2.8 JSON summary present; joins by `(accelerator_class,
      region, period)` to the exercise-01 forecast and to the
      exercise-04 TCO model.
- [ ] Pricing kept in a separate artefact
      (`pricing-assumptions.yaml`); not inlined in the portfolio
      document.
- [ ] Vendor references are **generic categories**, not
      specific SKU/price claims.
- [ ] Exceptions register has mandatory expiry dates.
- [ ] NEGOTIATE register has zero entries in the floor layer
      of any cell.

**Reviewer check — ask the author three cold questions:**

- *"If hyperscaler-A raises the OD price on `inference-class-A`
  by 15 %, which cells are affected and when does the portfolio
  have to be re-authored?"* (Tests §2.6 revisit-trigger
  comprehension.)
- *"The `support-triage` team doubles its forecast next quarter
  — show me how the floor layer adjusts and whether any RC is
  stranded."* (Tests Rule 1 application and term-expiry
  handling.)
- *"What breaks in the TCO model (exercise-04) if the pricing-
  assumptions file refreshes but the portfolio does not?"*
  (Tests that pricing is correctly externalised.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing portfolio is ≥ 2 on every
row and ≥ 18 total out of 27.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 3 non-goals | plus pointer to exercises 01 / 03 / 04 for hand-offs |
| **Vocabulary** | not pinned | pinned, vehicles only | four vehicles + four layers + four tolerance levels + revisit triggers | plus `NEGOTIATE` definition |
| **Vehicle properties** | prose only | table with 2–3 axes | full table with symbolic-pricing label and external `pricing-assumptions.yaml` | plus supply-risk-owner and change-horizon per vehicle |
| **Layer construction** | ad hoc | `P50` + OD | four-layer construction with Rule 1 enforced | plus Rules 2 and 3 enforced per cell |
| **Cell scoring** | absent | one axis | five-axis scoring per cell | plus explicit exception / NEGOTIATE for < 2 cells |
| **Revisit triggers** | absent | one trigger | five+ triggers with windows named | plus per-cell triggers in JSON |
| **Summary surface** | prose only | partial table | JSON header joinable to exercise-01 and exercise-04 | plus rendered Markdown summary alongside JSON |
| **Supply diversification** | single vendor unnoted | single vendor noted | two vendors or NEGOTIATE on diversification | plus multi-region or multi-category on strategic cells |
| **Governance** | author only | author + reviewer | author + reviewer + finance/platform sign-off + exceptions register | plus quarterly review cadence and non-conformance consequence |

Reviewer heuristics — reject on sight if:

- A cell is committed beyond its `P10` floor without an
  exception on file.
- A cell is sourced more than two vehicles deep.
- SP is used on an `intolerant` cell.
- Pricing is inlined in the portfolio document instead of in a
  separate pricing-assumptions file.
- The portfolio names specific vendor SKUs and unit prices as
  if they were current (they age faster than the document's
  revision cycle; cite the pricing-assumptions artefact).
- No revisit-trigger list.
- Exceptions register has no expiry dates.

---

## 5. Common mistakes

- **Committing beyond the floor.** The portfolio commits RC to
  `P50` (or worse, `P90`) to maximise the discount; demand
  undershoots; unused commitment is paid for. Fix: Rule 1 —
  `RC + OC ≤ sum(P10)` per cell; the base-layer discount is
  taken via shorter-term RC, not deeper commit depth.
- **SP on an intolerant cell.** The portfolio puts an inference-
  online cell on SP for the discount; traffic spike meets a
  reclaim; SLO is breached. Fix: Rule 3 — interruption-
  tolerance is a property of the workload, not a lever the
  portfolio can pull.
- **Single vendor everywhere.** Every cell sourced from
  hyperscaler-A; a supply event in one region or SKU knocks
  out the entire portfolio. Fix: supply-diversification score
  axis; at minimum a NEGOTIATE for a secondary category on
  strategic cells.
- **Pricing inlined.** Unit prices in the document; a price
  refresh requires re-authoring the portfolio. Fix: externalise
  to `pricing-assumptions.yaml` so pricing and allocation
  refresh independently.
- **Three-or-more vehicles per cell.** "A bit of RC, a bit of
  OD, a bit of SP, a bit of OC" per cell; nobody can trace what
  under-consumed; the quarterly review is 40 pages of mix
  arithmetic. Fix: Rule 2 — two vehicles per cell; decompose
  cells if a third seems needed.
- **No revisit triggers.** The portfolio is a one-shot document;
  a vendor price change or supply event is not addressed until
  next quarter. Fix: §2.6 list with per-cell triggers.
- **Research layer not capped.** Research SP demand bleeds into
  production budget; a researcher accidentally runs a 10,000-
  GPU-hour job on OD fallback. Fix: ceiling from exercise-01
  Row 7 enforced here; SP-first with OD fallback bounded.
- **Vendor-SKU claims aging.** The document names
  "hyperscaler-A SKU X at $N/hour"; six weeks later the rate
  moved and the document is wrong. Fix: name vendor categories
  only; put rates in the pricing-assumptions artefact.
- **No interruption-tolerance named per cell.** The portfolio
  author guesses SP admissibility from vehicle discount rather
  than workload-kind. Fix: pull tolerance from exercise-01's
  row-set; if the row-set does not carry it, close the loop
  with the exercise-01 author before publishing.
- **Term-expiry surprise.** An RC approaches expiry and nobody
  decided whether to renew; the cell flips to OD by default at
  OD prices. Fix: term-expiry is a §2.6 trigger with a 90-day
  window.
- **Calibration failure ignored.** A cell's P50 overshoots the
  observed demand by 50 % for two quarters; the RC floor is
  silently too deep. Fix: exercise-03's calibration output
  triggers a §2.6 re-author; the forecast author team gets an
  elicitation diagnostic.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Referenced in §2.10 as the threat vocabulary a
  mod-406-compliant eval workload would be measuring; such
  workloads appear in the exercise-01 forecast as
  `evaluation`-kind rows and are sourced in this portfolio
  accordingly. <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Same binding as [1].
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — official
  standard. The MANAGE function supplies the risk-informed
  allocation binding in §2.10: resources required to manage AI
  risks are allocated (MANAGE-3); allocations are re-authored
  as conditions change via the §2.6 revisit-trigger list; the
  MEASURE → MANAGE feedback loop runs through exercise-03's
  calibration output. <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: exercise-01 (portfolio demand forecast) — this
  portfolio is a function over the exercise-01 demand surface;
  the JSON schema in §2.8 joins by `(accelerator_class, region,
  period)`.
- Related: exercise-03 (utilisation review and migration doc) —
  the §2.6 calibration-failure trigger reads exercise-03's
  rolling-four-week reconciliation; exercise-03 also owns the
  migration decision for a cell whose vehicle mix is
  systematically wrong.
- Related: exercise-04 (CFO-readable TCO model) — this
  portfolio's JSON summary plus the `pricing-assumptions.yaml`
  are the two inputs the TCO model consumes.
- Related: mod-405 (ML platform strategy) — the vendor-category
  decomposition and the "contribute-back vs adopt-managed vs
  adopt-OSS" vocabulary in mod-405 inform supply-diversification
  decisions here.
- Related: mod-408 (portfolio reliability and incident command)
  — the mod-408 incident-headroom expectations shape the burst-
  layer sizing in §2.4.
- Learning file:
  `lessons/mod-407-capacity-cost-and-tco/exercises/exercise-02-capacity-portfolio-selection.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
