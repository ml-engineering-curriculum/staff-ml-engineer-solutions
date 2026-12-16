# Exercise 04 — CFO-Readable TCO Model (Solution)

Reference solution for
`lessons/mod-407-capacity-cost-and-tco/exercises/exercise-04-cfo-readable-tco-model.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **CFO-readable total-
cost-of-ownership (TCO) model** for the ML portfolio: a single
document plus a single computational artefact that joins the
exercise-01 demand forecast, the exercise-02 capacity portfolio,
and the exercise-02 pricing-assumptions file into a quarterly
cost roll-up any finance reader can follow without re-deriving.

The reference answer does three things:

- Fixes a **cost model structure**: a cost-category decomposition
  (direct compute, storage, egress, licensing, platform / FTE
  allocation, risk reserve), an explicit assumption register,
  a per-cell line item format, a sensitivity-analysis section
  with named levers, and a single executive-summary page.
- Walks a **worked instantiation** against the `MidscaleSaaS`
  forecast + portfolio from exercises 01–03, producing a
  quarterly TCO roll-up. All pricing values are **symbolic**
  (`P_od_classA`, `R_rc1y` as a fraction of `P_od`, etc.) —
  the model is structured so the finance team can substitute
  current numbers from `pricing-assumptions.yaml` without the
  model changing.
- Supplies a **rubric and reviewer-question list** a Staff peer
  (or a finance reader) can use in 30 minutes.

> The model's success criterion is boring. If the CFO (or their
> FP&A analyst) can read the executive summary and ask one
> question — "what is the sensitivity of this number to a 20 %
> OD price increase?" — and the sensitivity section already
> answers it, the model works. If the answer requires re-
> running the model or a side-channel calculation, the model is
> missing a lever.

This solution is bound to the paired exercises in this module:

- Exercise-01 produces the **demand surface** the model
  multiplies by prices.
- Exercise-02 produces the **vehicle mix per cell** and the
  **pricing-assumptions file** the model prices against.
- Exercise-03 produces **migration records with TCO deltas**;
  the model's recent-changes section pulls these as named line
  items and reconciles them into the next-quarter forecast.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the model)

- **Direct cost.** Cost that scales with workload: compute
  (OD/RC/SP/OC) per cell, storage for the workload's inputs /
  checkpoints / outputs, egress for cross-region or external
  data movement, and any workload-specific vendor licensing
  (e.g. LLM API spend measured in tokens).
- **Indirect cost.** Cost that the workload consumes but does
  not independently drive: platform-team FTE time, shared
  tooling, shared observability, shared security control
  infrastructure. Allocated — not re-forecast — by a stated
  allocation key (§2.4).
- **Carrying cost.** The cost of unused RC or OC capacity (i.e.
  committed-but-unconsumed GPU-hours). Separated from direct
  cost so it is not lost in the roll-up — carrying cost is a
  **calibration signal** and a direct consequence of the
  exercise-01 → exercise-02 handshake quality.
- **Risk reserve.** A per-category reserve line the model
  carries to cover (a) burst demand spill beyond `P90`, (b)
  vendor pricing moves within the quarter, (c) a named
  reliability-incident reserve per mod-408 posture. Not a
  "contingency slush"; each component is itemised.
- **Cost of risk mitigation.** Capacity dedicated to running
  reliability or safety-bearing workloads (adversarial-eval,
  injection-resistance, canary serving). Not treated as
  overhead; treated as an explicit line item so finance can
  see the portfolio's spend on risk posture per NIST AI RMF
  [3] MANAGE-3 ("resources required to manage AI risks are
  allocated").
- **Assumption register.** A named list of the pricing,
  allocation-key, elasticity, and operational assumptions the
  model depends on. Each assumption has an owner, a
  last-reviewed date, and a review cadence.
- **NEGOTIATE.** A line item whose assumption is contested or
  not yet socialised. Legitimate in a draft; blocks
  publication.

### 2.2 Scope and non-goals

**In scope.**

- A quarterly (`Qn`) TCO roll-up for the ML portfolio over the
  near-and-mid horizon of the exercise-01 forecast (`H+0 …
  H+12`), with cell-level line items and a category-level
  roll-up.
- The sensitivity analysis over the named levers in §2.6.
- An executive summary page the CFO reads.
- Reconciliation to the last quarter's TCO: what changed, why,
  and which of the changes map to exercise-03 migrations.

**Non-goals.**

- Business-case ROI. The TCO model is one input to a per-
  product ROI case; it is not the ROI case. A workload's
  return (revenue, retention, satisfaction) is per-product and
  is owned by product finance.
- Firm multi-year commits. The far-horizon band (`H+13 …
  H+24`) is directional-only per exercise-01 §2.2; the model
  does not roll it into the committed quarterly number.
- Renegotiating vendor contracts. The model consumes current
  pricing assumptions and reports sensitivity to them; it does
  not propose contract terms (that is a capacity-ops and
  finance process).
- Cost allocation to product P&L. Allocation of ML spend to
  products for internal chargeback is downstream; the model
  produces ML-org-level TCO and names the allocation key so
  chargeback can be derived without the model changing.
- Pre-training foundation-model cost at base-model-vendor
  side. The model carries LLM API spend (for consumed models)
  and in-house training compute (mod-403 training programme);
  it does not carry the pre-training cost of adopted
  foundation models (that is outside the ML org's direct cost
  and is only priced indirectly through the vendor's API
  rates).

### 2.3 Cost category structure (the six categories)

The TCO model decomposes every dollar into exactly one of six
categories. A "direct compute" line never crosses into
"indirect" silently; a "risk reserve" draw is never booked as
"direct compute" post-hoc.

1. **Direct compute.** Priced by the per-cell product
   `quantity_gpu_hours × unit_price(vehicle, class)` for each
   layer (floor, base, burst, research). Sums per cell to the
   cell's direct compute line.
2. **Storage.** Workload-attributed storage: training data,
   checkpoints, inference feature cache, model weights, eval
   artefacts. Priced per-GB-per-month by storage class with the
   storage class named per workload (object storage vs block
   vs archive). Egress (cross-region, cross-cloud,
   externally-bound) is a separate sub-line.
3. **Licensing / external API.** Vendor-metered inference
   (LLM APIs charging per-token, hosted embedding APIs, etc.),
   per-user licensing for adopted platform components (any
   mod-405 `adopt-managed` verdict), and third-party dataset
   licenses that recur.
4. **Platform / FTE allocation.** Allocated share of the
   platform team's run cost (tooling, on-call, developer
   infra) that supports the ML workloads. Allocation key
   stated (§2.4).
5. **Risk reserve.** Three named sub-reserves:
   (a) burst-spill reserve (GPU-hours the burst layer may
   need beyond `P90` under a defined stress scenario),
   (b) pricing-move reserve (an explicit hedge against OD
   rate changes within the quarter), (c) incident reserve
   (capacity held for mod-408-defined incident-response
   scenarios).
6. **Cost of risk mitigation.** Capacity dedicated to running
   security-bearing / reliability-bearing workloads
   (adversarial-eval, injection-resistance, canary serving,
   fairness-slice re-eval). Priced the same way as direct
   compute but accounted here so the portfolio's spend on
   risk posture is visible as a line item.

### 2.4 Allocation keys

Allocation keys are the rules that turn a portfolio-level
indirect cost into per-cell or per-workload shares. The model
names three:

- **FTE allocation key.** Platform-team FTE cost is allocated
  across ML workloads by `cell_fte_share = cell_gpu_hours_P50 /
  total_portfolio_gpu_hours_P50`. Rationale: platform engineers
  spend their time roughly in proportion to the compute they
  support; the key is simple and auditable. Alternative keys
  (per-team incident count, per-team deployment count) are
  more accurate but harder to audit and are not the default.
- **Observability key.** Shared observability (metrics,
  logging, tracing) is allocated by data-volume generated per
  cell. Where data-volume is not metered directly, the FTE
  allocation key is used with a stated adjustment.
- **Security control key.** Shared security control
  infrastructure is allocated evenly across workloads with the
  same risk classification (e.g. "all user-facing models share
  the control cost evenly"); a user-facing workload does not
  pay more because it generates more compute.

**Rule.** Every allocation key is named, authored by an owner,
and has a review cadence. An allocation key not in the
assumption register is `L0`.

### 2.5 Per-cell line-item format

```yaml
cell:
  accelerator_class: <string>
  region: <string>
  period: <YYYY-Qn>
category: direct_compute | storage | licensing | fte_allocation | risk_reserve | cost_of_risk_mitigation
sub_category: <string>       # within category (e.g. "burst-spill" within risk_reserve)
quantity:
  unit: <string>             # GPU-hours, GB-month, 1M-tokens, FTE-share, etc.
  value: <number>
price_assumption:
  key: <string>              # key into pricing-assumptions.yaml
  value_symbolic: <string>   # e.g. "P_od_inferenceA" or "R_rc1y_inferenceA = 0.60 * P_od_inferenceA"
  value_resolved: <number>   # resolved for the published model version
  valid_as_of: <iso-8601>
cost:
  usd: <quantity.value * price_assumption.value_resolved>
confidence:
  band: <P50 | P90 | P10>    # which forecast band this costs
notes:
  - <string>
```

**Rule.** `cost.usd` is **derived**; never authored. The author
authors `quantity` and names `price_assumption`; the computation
derives `cost.usd` and the assumption register tracks `valid_as_of`.

**Rule.** Every line item references a key in
`pricing-assumptions.yaml`. A line item with an inlined price
value and no key is `L0`.

### 2.6 Sensitivity analysis — named levers

The sensitivity section runs the model against named deltas on
the pricing-assumptions and the forecast bands. The levers are
named, not open-ended; a finance reader asking a question
outside the named levers knows the answer requires a run, not
a lookup.

**Pricing levers.**

- **OD rate shock.** +10 %, +20 %, +30 % on `P_od` for each
  accelerator class, independently. Reports quarterly TCO
  delta per class and per cell.
- **RC rate shock.** +10 % on the RC discount factor
  (`R_rc1y → R_rc1y + 0.05`), applied only at the next term
  negotiation. Reports deferred TCO impact.
- **SP rate shock.** +50 % on `P_sp` (large but plausible for
  SP) — because the SP discount is the most volatile of the
  four vehicles.
- **Licensing shock.** +20 % on token / API rates for the
  single largest external-API line item in the portfolio.

**Demand levers.**

- **P90 scenario.** Roll up the forecast at `P90` instead of
  `P50`. This is not a "worst case"; it is the "we plan for
  this" case. Reports a roll-up TCO.
- **P10 scenario.** Roll up at `P10`. Reports the committed-
  cost floor (how much the portfolio costs if demand
  undershoots).
- **Correlated tail.** Apply `+1.5 × P90_increment` to the
  largest correlation-flagged group identified in exercise-01
  §2.5 (the correlated-tail risk).

**Operational levers.**

- **RC over-commit event.** Simulate RC consumption at 70 %
  for one quarter across all cells. Reports the carrying cost
  (category 1 under-utilised + category 5 as a reallocation
  decision).
- **Vendor supply event.** Simulate a 20 % capacity cap on
  the primary vendor for one quarter; spill to OD at a secondary
  vendor at a stated `P_od_secondary / P_od_primary` ratio.
- **Migration enactment.** Apply the exercise-03 migration
  records' TCO deltas to the baseline. Reports the "post-
  migration" TCO.

**Rule.** Each lever reports: baseline TCO, post-lever TCO,
delta ($), delta (%), and the one or two cells that drive the
delta. The reader should not have to run a calculator.

### 2.7 Executive summary page — one page, six numbers

The summary page carries exactly these numbers plus a single
reconciliation paragraph:

1. **Quarterly TCO (P50 roll-up).** The headline.
2. **Carrying cost share.** `carrying_cost / direct_compute` —
   how much of the compute spend was paid for and not
   consumed last quarter (retrospective).
3. **Committed-cost floor (P10).** How much the portfolio
   would cost if demand undershoots to the floor band.
4. **Burst-headroom cost (P90 minus P50).** How much the next
   quarter's spend rises under the plan-for-this scenario.
5. **Cost of risk mitigation (as a share).** `risk_mitigation
   / total_tco` — what fraction of the portfolio is spent on
   security-bearing, reliability-bearing, and compliance-
   bearing workloads.
6. **Top three drivers of QoQ change.** The three line items
   whose change from the prior quarter contributed most to the
   QoQ TCO delta, with a one-sentence explanation each.

Reconciliation paragraph: "TCO changed by `$X` quarter-over-
quarter. The top three drivers were: (1) the search-ranker
inference demand rising with product traffic (+$A); (2) the
fraud training programme adding one retrain this quarter
(+$B); (3) the exercise-03 migration M3 (EU re-mix) reducing
EU on-demand share (−$C)."

### 2.8 Worked instantiation — `MidscaleSaaS` quarterly TCO

> Values are **scaffolded illustrative values**. All prices are
> symbolic placeholders; the real model is driven by
> `pricing-assumptions.yaml`, and current unit prices are
> vendor-specific and periodic. Do not copy these into a real
> TCO.

Horizon: 2026-Q1. Portfolio: exercises 01 §2.7 + 02 §2.7.

**Symbolic prices (pricing-assumptions.yaml keys).**

```yaml
# pricing-assumptions.yaml (excerpt). Values are placeholders.
P_od_inferenceA:    { value: null, unit: "USD/GPU-hour", source: "<vendor-category>", valid_as_of: null }
P_od_inferenceB:    { value: null, ... }
P_od_trainingA:     { value: null, ... }
P_od_trainingB:     { value: null, ... }
P_od_cpuA:          { value: null, ... }
R_rc1y:             { value: 0.60, unit: "fraction_of_P_od" }   # symbolic
R_sp:               { value: 0.30, unit: "fraction_of_P_od" }   # symbolic
P_storage_object:   { value: null, unit: "USD/GB-month", ... }
P_egress_cross_region: { value: null, ... }
P_api_llm_judge:    { value: null, unit: "USD/1M-tokens", ... }
```

**Direct compute (Q1, us-east-1 primary + eu-west-1).**

Compute roll-up per cell is the product of the exercise-01 P50
quarterly demand and the exercise-02 vehicle mix, priced per
vehicle. Scaffold values from exercise-01 §2.7 rolled to the
quarter.

Cell `inference-class-A us-east-1` monthly `P50 ≈ 155,520`;
quarterly `P50 ≈ 466,560` GPU-hours. Vehicle mix (exercise-02
§2.7): `floor = 60,000/mo = 180,000/qtr @ R_rc1y × P_od_inferenceA`;
`base + burst ≈ 286,560/qtr @ P_od_inferenceA`. Direct compute
cost =

```
C_inferenceA_use = 180,000 × R_rc1y × P_od_inferenceA
                 + 286,560 × P_od_inferenceA
                 = (180,000 × 0.60 + 286,560) × P_od_inferenceA
                 = 394,560 × P_od_inferenceA
```

Repeat for each cell; sum per class; sum to quarterly direct-
compute total.

**Storage.** Enumerate per workload:

- Fraud training checkpoints: `≈ 2 TB × P_storage_object ×
  3 months`.
- Search ranker features: `≈ 500 GB × P_storage_object × 3`.
- Support-triage assistant session store: `≈ 1 TB object + 100
  GB cache`.
- Eval harness artefact store: `≈ 1 TB × P_storage_object ×
  3`.
- Cross-region egress for the EU/US search split: scaffold `X
  GB/month × 3 × P_egress_cross_region`.

**Licensing / external API.** LLM-as-judge usage in the eval
harness (mod-406 Section 6 use of LLM-as-judge): scaffold `N
tokens/month × 3 × P_api_llm_judge`. Other external APIs
listed per workload.

**Platform / FTE allocation.** Allocation key per §2.4
(`cell_gpu_hours_P50 / total_portfolio_gpu_hours_P50`); if
platform team Q1 run cost is `F` dollars, each cell's share is
proportional. Not mechanically computed here in symbols; the
executive-summary reports the total and the top three cells'
shares.

**Risk reserve.** Three sub-lines:

- Burst-spill reserve: `0.2 × (P90 − P50)_quarterly × weighted
  average OD rate across classes` (placeholder weight, 20 %
  reserve on the headroom band).
- Pricing-move reserve: `0.03 × direct_compute_total` (3 % of
  direct compute as a hedge against mid-quarter rate moves).
- Incident reserve: scaffold `X GPU-hours × P_od_inferenceA`
  per mod-408 posture.

**Cost of risk mitigation.** Adversarial-eval + injection-
resistance + fairness re-eval + canary-serving workloads.
Enumerate per mod-406 compliance: injection-resistance holdout
on support-triage (`support_triage_injection_eval_gpu_hours ×
P_od_trainingB`), fairness-slice re-eval on fraud scorer, etc.

**Quarterly TCO roll-up (symbolic).**

```
TCO_Q1 = Σ direct_compute                       # (1)
       + Σ storage + Σ egress                   # (2)
       + Σ licensing_api                        # (3)
       + Σ fte_allocation                       # (4)
       + Σ risk_reserve_sub_lines               # (5)
       + Σ cost_of_risk_mitigation              # (6)
```

The model evaluates `TCO_Q1` once `pricing-assumptions.yaml`
is populated with current rates; the finance team maintains
the file (not the ML org).

**Sensitivity table.** Per §2.6 levers, the one-page sensitivity
output:

| Lever | Baseline (P50) | Post-lever | Δ $ | Δ % | Top-driver cells |
|---|---|---|---|---|---|
| OD rate shock +20 % all classes | T | T · (1 + 0.20 × share_of_OD_in_T) | … | … | inf-A us-east-1, inf-A eu-west-1 |
| OD rate shock +20 % inference-class-A only | T | T + 0.20 × OD_inferenceA_only | … | … | inf-A us-east-1, inf-A eu-west-1 |
| P90 scenario | T | T · (P90 / P50) weighted per cell | … | … | inf-A us-east-1 (concentration 0.556) |
| RC over-commit at 70 % one quarter | T | T + (0.30 × RC_cost) as carrying | … | … | inf-B us-east-1 (per exercise-03 migration 1) |
| Vendor supply event, 20 % spill | T | T + spill_gpu_hours × (P_od_secondary − P_od_primary) | … | … | per correlation-flag group |
| Migration enactment (exercise-03 M1–M3) | T | T + ΔM1 + ΔM2 + ΔM3 | … | … | inf-B us-east-1, trn-A us-east-1, inf-A eu-west-1 |

**Reconciliation to prior quarter.** The model carries a
reconciliation JSON that joins last-quarter's TCO to this-
quarter's. Three categories of change are allowed and must sum
to the TCO delta:

- Demand change (per cell `ΔQ × price`).
- Price-assumption change (per cell `Q × ΔP`).
- Vehicle-mix change (per cell `Q × (ΔMix_contribution)` =
  exercise-03 migration effect).

A delta that cannot be attributed to one of the three is an
`unknown` line — publication requires `unknown = 0` or a named
exception.

### 2.9 Executive summary (template — ≤ 1 page)

> `MidscaleSaaS` ML Portfolio — Q1 2026 TCO Summary
>
> **Quarterly TCO (P50).** `$T`.
> **Carrying cost share (prior quarter retrospective).**
> `C / direct_compute = c%`.
> **Committed-cost floor (P10).** `$T_floor`.
> **Burst-headroom cost (P90 − P50).** `$Δ_burst`.
> **Cost of risk mitigation share.** `R / T = r%`.
>
> **Top three drivers of QoQ change.**
> 1. Search-ranker inference demand rising with product
>    traffic: +`$a` (search team re-forecast, exercise-01 §2.7
>    row 3; details in cell `inference-class-A us-east-1`).
> 2. Fraud training programme adding one planned retrain this
>    quarter: +`$b` (mod-403 calendar entry; exercise-01 row
>    2).
> 3. Exercise-03 migration M3 (EU search re-mix, 1y RC on
>    base-layer): −`$c` (effective at next vendor review
>    window).
>
> **Sensitivity headline.** A 20 % OD rate shock across all
> accelerator classes moves TCO by `+$x (~y%)`; the dominant
> driver cells are the two `inference-class-A` cells.
>
> **Assumption register last reviewed.** `<date>`.
> **NEGOTIATEs outstanding.** `n`.

The summary is one page because the CFO reads one page. Everything
beneath it is for the FP&A analyst.

### 2.10 Assumption register

Every assumption the model depends on is named here, with
owner, last-reviewed date, and review cadence.

```yaml
assumptions:
  - name: P_od_inferenceA
    description: On-demand unit price for inference-class-A
    owner: capacity-ops
    last_reviewed: <iso-8601>
    cadence: quarterly
    source: pricing-assumptions.yaml key
    stability: volatile    # volatile | stable | contractual
  - name: R_rc1y
    description: 1-year RC discount factor
    owner: capacity-ops
    last_reviewed: <iso-8601>
    cadence: quarterly
    source: pricing-assumptions.yaml key
    stability: contractual
  - name: FTE allocation key = cell P50 share
    description: Allocation of platform team FTE to cells by P50 compute share
    owner: platform-team-lead
    last_reviewed: <iso-8601>
    cadence: yearly
    source: §2.4
    stability: stable
  - name: Burst-spill reserve fraction = 0.2 × (P90 − P50)
    description: Reserve against burst spill beyond P90
    owner: capacity-ops
    last_reviewed: <iso-8601>
    cadence: quarterly
    source: §2.5
    stability: stable
  - name: Pricing-move reserve fraction = 3 % of direct_compute
    description: Hedge against OD rate moves within the quarter
    owner: finance
    last_reviewed: <iso-8601>
    cadence: quarterly
    source: §2.5
    stability: stable
  - name: Incident reserve = X GPU-hours per mod-408 posture
    description: Capacity reserve for mod-408-defined incident scenarios
    owner: reliability-lead
    last_reviewed: <iso-8601>
    cadence: half-yearly
    source: mod-408 incident posture doc
    stability: stable
```

**Rule.** An assumption without an owner and a `last_reviewed`
date more recent than its cadence is in violation; the model
publication is blocked on refreshing the assumption.

### 2.11 Risk framing — NIST AI RMF alignment

The TCO model is the financial lens on the portfolio's resource
allocation. Its binding to the NIST AI RMF [3]:

- **MANAGE-3.** Resources required to manage AI risks are
  allocated. The `cost of risk mitigation` category (§2.3) is
  the direct line-item expression — the organisation can read
  off what fraction of the portfolio is spent on risk
  mitigation, not just how much the primary workloads cost.
- **MEASURE → MANAGE.** The exercise-03 migration TCO deltas
  feed into the reconciliation (§2.8) and the sensitivity
  (§2.6 operational levers), which is the measured-to-managed
  feedback the framework calls for.

The model does not itself measure OWASP ML [1] / MITRE ATLAS
[2] threats; where workloads exist to measure them (per mod-406
Section 7 mapping), they appear here as `cost of risk
mitigation` line items with their own quantity and price
assumptions.

### 2.12 Conformance levels

Mirrors the three-tier `L0 / L1 / L2` shape used in the paired
exercises for consistency.

| Level | Line items | Assumptions | Sensitivity | Reconciliation | Executive summary |
|---|---|---|---|---|---|
| **L0** | authored, derived-cost may be missing | listed, not owned | one lever | none | missing or multi-page |
| **L1** | derived-cost per §2.5; every line references a pricing-assumptions key | §2.10 register with owner + last-reviewed + cadence | pricing + demand + operational levers covered | decomposed into demand / price / mix | one page with six numbers + reconciliation paragraph |
| **L2** | `L1` plus CI on `P90` scenarios via per-cell correlation handling | register reviewed within cadence for every entry | plus correlated-tail scenario from exercise-01 §2.5 | zero `unknown` category | plus a signed reviewer page from finance |

---

## Implementation

The reference artefact is a **two-to-four-page TCO document + a
computational artefact (spreadsheet, Jupyter notebook, or small
Python module) + the `pricing-assumptions.yaml` consumed by
the computation**, not an application. The step-by-step
execution for a learner is:

1. Pull `exercise-01` forecast JSON, `exercise-02` portfolio
   JSON, and `exercise-02`'s `pricing-assumptions.yaml`.
2. Set up the computational artefact as a pure function
   `TCO(demand_surface, portfolio_mix, pricing_assumptions,
   allocations, reserves) → TCO_breakdown`. Keep the function
   referentially transparent — same inputs, same output — so
   sensitivity analysis is a loop over inputs, not a re-author.
3. Populate `pricing-assumptions.yaml` with current symbols;
   values may be `null` while prices are pending — the model
   still validates structure.
4. Compute direct-compute per cell per §2.5 line-item format,
   deriving `cost.usd` from `quantity × price_assumption.value_resolved`.
5. Enumerate storage, egress, licensing per workload; keep
   each line item's `quantity.unit` named so a reviewer can
   audit.
6. Compute FTE allocation per §2.4; publish the allocation key
   in the assumption register.
7. Compute risk-reserve sub-lines per §2.5; itemise each.
8. Compute cost-of-risk-mitigation workload lines per mod-406
   Section 7 mapping and per mod-408 posture.
9. Run the §2.6 sensitivity levers; produce the sensitivity
   table.
10. Produce the §2.9 executive summary (one page).
11. Reconcile against prior quarter per §2.8; ensure `unknown = 0`.
12. Review the assumption register's cadence; refresh any
    stale entries before publication.
13. Circulate to finance for sign-off on the summary; publish.

**Reference computational artefact.** A pure-Python sketch of
the TCO function (for a learner who wants an executable
reference) looks like:

```python
# tco.py — reference TCO computation; input artefacts live in yaml.
from __future__ import annotations
from dataclasses import dataclass
from typing import Literal

@dataclass
class CellMix:
    # From exercise-02 §2.8 portfolio JSON.
    accelerator_class: str
    region: str
    period: str
    floor_gpu_hours: float
    base_gpu_hours: float
    burst_gpu_hours: float
    research_gpu_hours: float = 0.0
    floor_vehicle: Literal["RC-1y", "RC-3y", "OC"] = "RC-1y"
    base_vehicle: Literal["OD", "SP", "SP-with-OD"] = "OD"
    burst_vehicle: Literal["OD", "SP", "SP-with-OD"] = "OD"

@dataclass
class Prices:
    # Resolved from pricing-assumptions.yaml.
    od_per_class: dict[str, float]           # USD/GPU-hour
    rc_fraction: dict[str, float]            # {"RC-1y": 0.6, "RC-3y": 0.45}
    sp_fraction: float                       # fraction of OD
    storage_per_gb_month: float
    egress_per_gb: float
    api_llm_judge_per_m_tokens: float

def compute_direct_compute(cells: list[CellMix], prices: Prices) -> float:
    total = 0.0
    for c in cells:
        p_od = prices.od_per_class[c.accelerator_class]
        total += c.floor_gpu_hours * prices.rc_fraction[c.floor_vehicle] * p_od
        base_price = prices.sp_fraction * p_od if c.base_vehicle.startswith("SP") else p_od
        total += c.base_gpu_hours * base_price
        burst_price = prices.sp_fraction * p_od if c.burst_vehicle.startswith("SP") else p_od
        total += c.burst_gpu_hours * burst_price
    return total

def compute_sensitivity(baseline_fn, prices: Prices, lever: str) -> float:
    perturbed = perturb(prices, lever)
    return baseline_fn(perturbed) - baseline_fn(prices)
```

The sketch is deliberately narrow: no vendor-specific numbers,
no org-specific layer labels beyond the exercise-02 vocabulary,
no inlined values. The real computational artefact can be a
spreadsheet of equivalent shape — the exercise is about the
model, not the language of the artefact.

---

## 3. Validation steps

A finished TCO model passes all of these checks before
publication:

- [ ] §2.2 scope and ≥ three non-goals named (business-case
      ROI, firm multi-year commits, contract renegotiation,
      product-P&L chargeback).
- [ ] §2.1 vocabulary pins direct / indirect / carrying / risk
      reserve / cost of risk mitigation / assumption register.
- [ ] §2.3 six cost categories enumerated; every line item
      categorised unambiguously.
- [ ] §2.4 allocation keys named with owner and cadence.
- [ ] §2.5 line-item schema used; `cost.usd` is derived, not
      authored; every line references a key in
      `pricing-assumptions.yaml`.
- [ ] §2.6 sensitivity levers include pricing + demand +
      operational levers; the migration-enactment lever reads
      exercise-03 records.
- [ ] §2.7 executive summary is one page with six numbers +
      reconciliation paragraph.
- [ ] §2.8 reconciliation decomposes QoQ delta into demand /
      price / mix; `unknown = 0`.
- [ ] §2.10 assumption register populated; every entry has
      owner, last-reviewed, cadence; no entries outside
      cadence.
- [ ] `pricing-assumptions.yaml` is a separate artefact; not
      inlined.
- [ ] `cost of risk mitigation` line items align to mod-406
      Section 7 workloads and mod-408 reliability posture.
- [ ] Far-horizon (H+13 … H+24) demand is not rolled into the
      committed quarterly number.

**Reviewer check — ask the author three cold questions:**

- *"Walk me from `$T_Q1` down to a single workload's compute
  line — show me exactly which cell and which price assumption
  produced which dollars."* (Tests that the line-item schema is
  auditable.)
- *"The CFO asks: what is the TCO impact of a 20 % OD rate
  increase and which cells drive it?"* (Tests that the
  sensitivity table has the pricing lever and the top-drivers
  cells named.)
- *"The exercise-03 migration M1 (fraud right-size-RC) reduces
  carrying cost next quarter. Which line of the reconciliation
  carries that change?"* (Tests that reconciliation decomposes
  into demand / price / mix and the migration-enactment lever
  is wired correctly.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing TCO model is ≥ 2 on every
row and ≥ 18 total out of 27.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 3 non-goals | plus pointer to exercises 01 / 02 / 03 and mod-408 posture |
| **Vocabulary and categories** | not pinned | one or two categories | six categories defined with clear boundaries | plus named `cost of risk mitigation` tied to mod-406 Section 7 |
| **Line-item schema** | prose only | partial schema | §2.5 derived-cost schema with pricing-assumptions keys | plus confidence band per line item |
| **Allocation keys** | absent | FTE allocation only | FTE + observability + security control keys | plus owner and cadence per key |
| **Sensitivity** | one lever | two levers | pricing + demand + operational levers covered | plus correlated-tail scenario from exercise-01 §2.5 |
| **Reconciliation** | absent | prior-quarter delta only | decomposed into demand / price / mix | plus `unknown = 0` enforced |
| **Executive summary** | multi-page | one page, no reconciliation | one page, six numbers, reconciliation paragraph | plus sensitivity headline |
| **Assumption register** | ad hoc list | list with owner | register with owner + cadence + last-reviewed | plus cadence-based block on publication |
| **Pricing externalisation** | inlined | partial externalisation | `pricing-assumptions.yaml` consumed throughout | plus model is pure-function on prices |

Reviewer heuristics — reject on sight if:

- A line item has an inlined price with no `pricing-assumptions`
  key.
- Direct compute, storage, licensing, FTE allocation, risk
  reserve, and cost of risk mitigation are not separated into
  six categories.
- The sensitivity section omits an operational lever
  (RC-overcommit, supply event, or migration enactment).
- The executive summary is more than one page or does not have
  all six numbers.
- The reconciliation has an `unknown` category greater than
  zero.
- The assumption register has entries outside cadence at
  publication.
- `cost of risk mitigation` is folded into direct compute.

---

## 5. Common mistakes

- **Pricing inlined.** The model has prices in cells; a vendor
  rate refresh requires re-authoring the model. Fix: all
  prices externalised to `pricing-assumptions.yaml`; the model
  is a pure function of the file.
- **Carrying cost invisible.** Unused RC commitment is silently
  booked as direct compute "that we paid for"; the calibration
  signal in the TCO is lost. Fix: carrying cost is a named
  sub-line in direct compute (or a separate category at `L2`),
  and the executive summary reports `carrying_cost / direct_compute`.
- **Risk mitigation folded into direct compute.** Adversarial
  eval compute is booked indistinguishably from primary
  inference; the portfolio's spend on risk posture is invisible
  to finance and governance. Fix: `cost of risk mitigation` is
  its own category with named workloads.
- **Contingency slush instead of itemised reserves.** A single
  "contingency = 10 % of TCO" line. Fix: three named sub-
  reserves (burst-spill, pricing-move, incident) each with
  their own basis.
- **Sensitivity on one lever only.** The model reports OD rate
  sensitivity; nothing on demand P90, nothing on vendor supply.
  Fix: §2.6 three categories of lever.
- **Executive summary longer than one page.** The summary
  grows to three pages and nobody reads it. Fix: hard-limit to
  one page; six numbers; reconciliation paragraph.
- **Reconciliation with an unexplained delta.** Prior-quarter
  TCO was `$X`; this-quarter is `$Y`; the decomposition sums
  to `$Y − $k`, leaving `$k` unexplained. Fix: decompose into
  demand / price / mix; chase `unknown = 0` or file an
  exception.
- **Allocation key not stated.** Platform FTE cost is allocated
  with no named key. Fix: §2.4 names three keys with owners
  and cadence.
- **Assumption register stale.** The register lists OD rates
  last reviewed nine months ago. Fix: cadence enforced;
  publication blocked on refresh.
- **Far-horizon demand rolled into commits.** The CFO plans Q4
  2027 against the far-horizon directional band as if it were
  firm. Fix: scope excludes far-horizon from committed
  quarterly numbers; the exercise-01 directional-only label is
  propagated.
- **Pre-training pass-through claimed.** The model claims to
  include the cost of training an adopted foundation model.
  Fix: adopted foundation models' pre-training cost sits with
  the vendor; what the ML org pays is the API rate, booked
  under licensing / external API.
- **Mod-406 compliance invisible in TCO.** The LLM-as-judge
  eval harness (mod-406 Section 6) is not a named line item;
  nobody can see what compliance costs. Fix: licensing / API
  line for the judge model, cost-of-risk-mitigation line for
  the eval capacity.
- **CFO question requires re-run.** The CFO asks "what if OD
  goes up 20 %?" and the FP&A analyst goes away for a day.
  Fix: §2.6 pricing levers are pre-computed; the sensitivity
  table has the answer.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Referenced in §2.3 category 6 and §2.11; the TCO
  model's `cost of risk mitigation` captures the resources the
  portfolio spends on workloads defending against OWASP ML
  Top-10 categories.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Same binding as [1]; ATLAS
  TTPs underlie the specific eval workloads in the category.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — official
  standard. MANAGE-3 ("resources required to manage AI risks
  are allocated") supplies the direct binding for §2.3
  category 6 (cost of risk mitigation) and the executive
  summary's "cost of risk mitigation share" (§2.7). The
  MEASURE → MANAGE loop supplies the reconciliation (§2.8)
  and the migration-enactment lever in sensitivity (§2.6).
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: exercise-01 (portfolio demand forecast) — the
  demand surface this model multiplies by prices.
- Related: exercise-02 (capacity portfolio selection) — the
  vehicle mix per cell and the `pricing-assumptions.yaml`
  file this model consumes.
- Related: exercise-03 (utilisation review and migration doc)
  — this model is where exercise-03's per-migration TCO delta
  pointer resolves; the reconciliation (§2.8) and the
  sensitivity migration-enactment lever (§2.6) read
  exercise-03 records.
- Related: mod-405 (ML platform strategy) — adopt-managed
  verdicts in mod-405 drive licensing line items here.
- Related: mod-406 (cross-team eval and experimentation) — the
  mod-406 standard's eval cadence drives the eval-workload
  demand that shows up here as `cost of risk mitigation` and
  as `licensing / external API` lines.
- Related: mod-408 (portfolio reliability and incident command)
  — the incident reserve sub-line (§2.3 category 5) is sized
  from mod-408's posture.
- Learning file:
  `lessons/mod-407-capacity-cost-and-tco/exercises/exercise-04-cfo-readable-tco-model.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
