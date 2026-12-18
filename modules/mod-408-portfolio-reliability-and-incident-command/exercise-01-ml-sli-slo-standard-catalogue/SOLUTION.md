# Exercise 01 — ML SLI / SLO Standard Catalogue (Solution)

Reference solution for
`lessons/mod-408-portfolio-reliability-and-incident-command/exercises/exercise-01-ml-sli-slo-standard-catalogue.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio-wide ML
SLI / SLO standard catalogue** — a single document that every ML
team in the org reads before they publish, defend, or page on a
reliability number for an ML workload. The catalogue does **not**
set per-product SLO targets (that is a per-team decision made with
the product owner); it fixes **which SLI families exist, how each
SLI is defined, what a conformant SLO must carry, and how the
portfolio reports and reviews SLOs** so that two SLOs from two
different teams can be placed next to each other without a
reviewer silently re-deriving their comparability.

The reference answer does three things:

- Fixes a **nine-family SLI taxonomy** (availability, latency,
  freshness, quality, calibration, drift, safety, cost-per-
  successful-request, dependency-health) that covers the ML
  surfaces a portfolio owns; each family has a named numerator /
  denominator, a named measurement window, and a named allowed
  measurement vehicle.
- Walks a **worked instantiation** for the same mid-scale SaaS ML
  org scaffold (`MidscaleSaaS` — three product teams, two shared
  services, one research team) that the mod-405 / mod-406 / mod-
  407 reference solutions use, with named SLIs and illustrative
  SLO targets for a classifier (`fraud-scorer`), a ranker
  (`search / ranker-inference`), and a generative assistant
  (`support-triage / assistant-inference`).
- Supplies a **rubric and conformance checklist** a staff peer can
  score in 30 minutes, plus a conformance-level ladder (`L0 / L1
  / L2`) and an exceptions register so the catalogue has a safety
  valve rather than silent non-compliance.

> The catalogue's success criterion is boring. If two ML teams
> publish SLOs under this standard, the incident-command
> rotation (exercise-03) can read both dashboards, decide which
> workload is currently in a reliability regression without a
> one-on-one meeting with either author, and the postmortem team
> (exercise-04) can cite the breach cleanly in the "impact"
> section, the catalogue works.

This solution is bound to the paired exercises in this module:

- Exercise-02's severity matrix keys off this catalogue's SLI
  families — a Sev-1 is defined in terms of the breach of a named
  SLI family (availability or safety) against a stated target
  from this catalogue.
- Exercise-03's drill plays off a synthetic breach of a specific
  SLO instance defined under this catalogue (a `fraud-scorer`
  availability or an `assistant-inference` safety SLO), which is
  what lets the drill be scored.
- Exercise-04's postmortem template cites the breached SLI by
  name and its burn curve in the impact section, so the
  postmortem reader can anchor the incident against a published
  SLO instead of a one-off number.

---

## 2. Worked answer — the catalogue document

### 2.1 Vocabulary (pin at the top of the catalogue)

- **Service.** The named unit the SLO is attached to. For an ML
  workload, the Service is a tuple of (`model_version`,
  `surface`, `region`) — e.g. `fraud-scorer v4 / online-scoring /
  us-east-1`. Treating "the model" as the Service without naming
  version / surface / region is a §2.11 conformance violation.
- **SLI (service-level indicator).** A numeric measurement of
  Service behaviour, expressed as a **ratio or rate** over a
  named window (e.g. "fraction of scoring requests that return a
  score with class-probability within $[0,1]$ and latency < 200 ms,
  over a rolling 28-day window"). SLIs are always
  **bounded-and-measurable**; "model quality" is not an SLI,
  "weekly top-1 accuracy on the live-labelled slice" is.
- **SLO (service-level objective).** A target for an SLI — a
  **threshold** plus a **window** plus a **consequence** (e.g.
  "≥ 99.5 % of scoring requests succeed over any rolling 28-day
  window; a breach triggers Sev-2 from exercise-02's matrix and
  a mandatory postmortem under exercise-04's template").
- **SLA (service-level agreement).** The externally-contracted
  version of an SLO; outside this catalogue's scope, pointer-only.
- **Error budget.** `1 − SLO_target` applied to the SLI's
  measurement window. Drives release and rollout decisions; the
  catalogue defines the budget's semantics but not per-team
  release policy (a team-level artefact).
- **Burn rate.** The rate at which error budget is being consumed
  relative to the window. Burn rate thresholds drive paging (see
  §2.6) and are what the exercise-02 severity matrix keys off.
- **SLI family.** One of the nine taxonomy entries in §2.3. Every
  SLI in the portfolio is classified under exactly one family.
- **Headroom.** The gap between the SLI's current value and the
  SLO threshold. Portfolio reporting surfaces headroom alongside
  the burn rate so a reader can see "close to breach but not
  burning" cases.
- **NEGOTIATE.** A clause an author wants in the catalogue but
  has not yet socialised with the counter-parties (platform
  team, responsible-AI team, incident-command rotation, legal /
  compliance). Legitimate in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- SLIs and SLOs for ML-serving workloads (inference-online,
  inference-batch), ML evaluation harness jobs (§2.3 family
  `freshness`), and ML quality / safety signals (families
  `quality`, `calibration`, `drift`, `safety`).
- Both discriminative models (classification, ranking,
  regression) and generative models (text, code, assistant).
  Where a family differs by task family, the family block names
  the branch explicitly (families `quality`, `calibration`,
  `safety` do).
- Dependency SLIs for upstream services an ML workload blocks on
  (feature store, retrieval index, foundation-model gateway) —
  classified under family `dependency-health`, measured on the
  ML workload's side (perceived availability), not re-derived
  from the upstream team's own SLO.

**Non-goals.**

- Per-product SLO target-setting. The catalogue fixes the shape
  and families; each team still owns the numeric target for its
  SLOs with its product owner.
- Pre-production benchmark evaluation of foundation models
  (mod-403 territory). The overlap is family `quality`'s offline
  slice, which this catalogue requires to be reported against a
  mod-406 eval report pointer, not re-derived here.
- Cost-of-reliability trade-offs. Cost is exercise mod-407's
  territory; this catalogue defines the `cost-per-successful-
  request` family (§2.3) as an SLI but does not price-tag the
  SLO.
- Vendor SLAs with foundation-model or infrastructure providers.
  Pointer-only; the ML workload's `dependency-health` SLI
  measures the perceived behaviour, not the contract.
- Incident response and on-call rotation design. This catalogue
  defines the burn-rate paging triggers; the response is
  exercise-02 (severity matrix) and exercise-03 (drill).
  Postmortems are exercise-04.

### 2.3 SLI family taxonomy (nine families)

Every SLI in the portfolio is classified under exactly one
family. The families are stable across the org so that two teams'
SLOs are mechanically comparable at the family level.

| # | Family | Numerator (what counts as good) | Denominator | Typical window | Example SLI |
|---|---|---|---|---|---|
| 1 | **availability** | requests that return a well-formed, on-time response | all requests at the serving edge | 28-day rolling | fraction of scoring requests that succeed within latency SLO |
| 2 | **latency** | requests with observed latency ≤ named p99 (or p95) target | all successful requests | 28-day rolling, bucketed hourly | p99 online scoring latency |
| 3 | **freshness** | SLI samples whose underlying feature / data vintage is ≤ named staleness | all SLI samples | per-pipeline cycle | fraction of predictions whose feature-vintage ≤ 15 minutes |
| 4 | **quality** | predictions scored "good" against a named ground truth (online-labelled or offline eval replay) | predictions in the scoring window | release-aligned (typically weekly) | weekly `top-1 accuracy` on the live-labelled slice |
| 5 | **calibration** | predictions whose observed-vs-predicted confidence is within a named band | predictions in the scoring window | release-aligned | fraction of score bins where `empirical rate ∈ [predicted ± tolerance]` |
| 6 | **drift** | SLI samples where feature / prediction / label distribution distance ≤ named threshold | SLI samples | daily | fraction of days where Jensen-Shannon distance of feature X ≤ 0.1 |
| 7 | **safety** | outputs that pass a named safety check (policy, jailbreak-resistance, harmful-output filter) | outputs in the scoring window | continuous | fraction of assistant outputs that pass the policy evaluator |
| 8 | **cost-per-successful-request** | cost units consumed (GPU-seconds, CPU-seconds, or dollars via the mod-407 price surface) | successful requests served | 28-day rolling | GPU-seconds per successful ranking response |
| 9 | **dependency-health** | ML-workload-perceived successful calls to a named dependency | all calls to that dependency | 28-day rolling | fraction of feature-store reads that return on time |

**Rule.** Every SLI names its family, numerator, denominator,
and window. An SLI missing any of those four is `L0` (not
portfolio-aggregatable; see §2.11).

**Rule.** Numerator and denominator are counted on the **same
event stream**; mixing (e.g. successful-requests-from-logs /
total-requests-from-traces) is a §2.4 conformance violation
unless the mismatch is explicitly named and justified.

**Rule.** Every family block also names which **measurement
vehicles** are allowed for that family (§2.4). A `quality` SLI
measured by an LLM-as-judge rollup without a mod-406 exercise-02
compliant judge policy is an `L0` SLI.

### 2.4 Measurement vehicles (how an SLI is measured)

Three measurement vehicles are first-class; the catalogue names
which families each is allowed for.

1. **Server-side telemetry.** Request traces / logs emitted by
   the serving stack; aggregated by the observability platform.
   - Allowed for: `availability`, `latency`, `freshness` (where
     vintage is emitted in the request trace),
     `dependency-health`, `cost-per-successful-request` (via
     resource-usage metrics in the trace).
   - Not allowed alone for: `quality`, `calibration`, `drift`,
     `safety`.
2. **Online-labelled scoring.** Requests paired with
   downstream user-signal labels (click, correction, chargeback,
   thumbs-up) joined by a stable `request_id`.
   - Allowed for: `quality`, `calibration`, `drift` (where
     label distribution is the signal).
   - The join lag is itself an SLI; the catalogue requires every
     online-labelled SLI to name its label lag and the policy
     for handling unlabelled requests (right-censored vs
     discarded) in the SLO instance.
3. **Replay / judge rollup.** Offline eval replay over a sampled
   slice of production traffic, or an LLM-as-judge rollup
   compliant with mod-406 exercise-02's policy [4].
   - Allowed for: `quality`, `calibration`, `safety`.
   - Required for: `safety` where ground-truth labels are
     unavailable or dangerous to collect online (harmful-output
     fractions).

**Rule.** The SLO instance (§2.5) names the measurement vehicle
for its SLI. A vehicle switch (e.g. moving a `quality` SLI from
online-labelled to judge-rollup) is a vehicle change, which is a
versioned event in the catalogue and triggers a §2.9 revision.

### 2.5 SLO instance template

Every SLO instance in the portfolio is a row with this shape.
Two SLO instances with the same shape are mechanically
comparable at the family level.

```yaml
slo_id: <ulid>                    # unique within the catalogue
service:
  model_version: <string>         # e.g. "fraud-scorer-v4"
  surface: <string>               # e.g. "online-scoring"
  region: <string>                # e.g. "us-east-1"
sli:
  family: availability | latency | freshness | quality | calibration | drift | safety | cost-per-successful-request | dependency-health
  name: <string>                  # human-readable SLI name
  numerator: <string>             # precise definition
  denominator: <string>           # precise definition
  measurement_vehicle: server-side-telemetry | online-labelled | replay-judge-rollup
  window: <string>                # e.g. "28-day rolling"
  bucket: <string>                # e.g. "hourly"
  label_lag: <string | n/a>       # required for online-labelled vehicle
  censoring_policy: <string | n/a># required for online-labelled vehicle
target:
  threshold: <number>             # the SLO target, same units as SLI
  consequence: sev1 | sev2 | sev3 # per exercise-02 severity matrix
burn_rate_paging:
  fast_burn:                      # paging on a short-window fast burn
    window: <string>              # e.g. "1 hour"
    multiple: <number>            # e.g. 14.4 (burn at 14.4× budget over 1h → page)
  slow_burn:
    window: <string>              # e.g. "6 hours"
    multiple: <number>
owner:
  team: <string>
  escalation: <string>            # on-call rotation name
dependencies:
  - <string>                      # upstream SLOs this instance depends on
assumptions:
  - <string>                      # explicit assumption (e.g. "label lag < 7 days")
conformance_level: L0 | L1 | L2
last_reviewed: <iso-8601>
reviewer: <string>                # cross-team reviewer per §2.9
```

**Rule.** The SLO instance's `threshold` is numeric and single-
valued; a "range target" is two SLO instances with a named
`primary` and `secondary` relationship, not one SLO with a range.

**Rule.** `consequence` names exactly one severity from the
exercise-02 matrix; a breach cannot simultaneously be Sev-1 and
Sev-3 against the same SLO instance.

**Rule.** `burn_rate_paging` carries both a fast-burn and a
slow-burn trigger per Google SRE multi-window burn-rate paging
conventions. A single-window page is `L0` for this catalogue.

### 2.6 Burn-rate paging and alert routing

The catalogue defines paging triggers off burn rate rather than
raw SLI value so that short spikes do not page and sustained
regressions do.

For an SLO instance with target `T` and window `W`, the error
budget is `(1 − T) × W`. The burn rate over a shorter window
`w ⊆ W` is the fraction of the budget consumed in `w` divided by
`w / W`.

**Standard paging matrix.**

| Burn-rate window | Multiple | Action | Severity (exercise-02) |
|---|---|---|---|
| 1 hour | ≥ 14.4 | page primary on-call | Sev-1 if family ∈ {availability, safety}; Sev-2 otherwise |
| 6 hours | ≥ 6 | page primary on-call | Sev-2 |
| 3 days | ≥ 1 | ticket, review in next business-hours triage | Sev-3 |

**Rule.** Fast-burn pages are routed to the owning team's on-call
rotation by default. If the SLO instance's family is
`dependency-health` and the dependency is owned by a different
team, the page is **dual-routed**: the owning team is paged, the
dependency team is notified (not paged), the incident-command
rotation decides whether to promote to a joint incident per
exercise-03's drill rules.

**Rule.** A single incident (per exercise-02's correlation key)
collapses multiple paging events across SLO instances so an
incident commander does not see one page per instance. The
correlation key is the `service.model_version` plus the upstream
dependency graph; the catalogue specifies the key, exercise-02
specifies the severity aggregation.

### 2.7 Portfolio reporting

The catalogue specifies a **portfolio reliability dashboard** the
incident-command rotation reads each week.

For every SLO instance:

- Current SLI value (over the SLI's window).
- Current headroom to threshold.
- Current burn rate over 1h, 6h, 3d.
- Error budget remaining (fraction of budget remaining in the
  window).
- Incident count attributed to the SLO instance in the last 90
  days.
- Conformance level (§2.11).

Portfolio-level rollups:

- **Reliability map.** Services × families matrix with cell
  colour by `headroom / threshold` ratio.
- **Burn-leaderboard.** Top-N SLO instances by burn-rate × error-
  budget-remaining-inverse, so the incident commander sees the
  instances most likely to breach next.
- **Family health.** Per family, fraction of SLO instances with
  error budget remaining ≥ 20 %. A family under 60 % portfolio
  health is reviewed in the quarterly reliability review.

The dashboard is the input to **both** exercise-02's severity
determination (the Sev matrix is read against the catalogue's
burn-rate and headroom values) **and** exercise-03's drill (a
drill injects a synthetic SLO breach and asks the rotation to
diagnose and contain it inside the time budget).

### 2.8 Family-specific guidance

The catalogue carries one page of guidance per family covering
the measurement-vehicle choice, the common pitfall, and the
minimum documentation requirement. The three that differ most
from a web-service SLO are:

- **`quality`.** Mandatory pointer to a mod-406 exercise-01
  conformant eval report [4] for the dataset-and-metric-and-
  judge triple. `quality` SLIs measured against ad-hoc held-out
  sets are `L0`. Online-labelled `quality` SLIs name their label
  lag and censoring policy.
- **`calibration`.** The SLI reports the fraction of score bins
  where empirical rate is within tolerance of predicted. Not all
  models expose calibrated probabilities; for those, the `L1`
  requirement is to mark the family `N/A — uncalibrated` with a
  pointer to the decision not to calibrate. Marking `N/A`
  silently without a pointer is `L0`.
- **`safety`.** For generative surfaces, the `safety` SLI is a
  judge-rollup over a continuous sample of production outputs
  evaluated against a named policy. The policy is a governed
  artefact (exercise-02 of mod-406 defines the judge, exercise-
  03 of this module drills against policy breaches). The OWASP
  ML Top 10 [1] and MITRE ATLAS [2] threat vocabularies are the
  labelling taxonomy for safety classifications; the specific
  checks (prompt-injection resistance, policy-violating output
  rate) are per-surface and named in the SLO instance.

### 2.9 Revision cadence and governance

- **Quarterly catalogue review.** The nine-family taxonomy,
  measurement-vehicle rules, and burn-rate paging matrix are
  reviewed quarterly. Changes are SemVer'd.
- **Monthly SLO instance refresh.** Each team reviews its SLO
  instances monthly; teams re-attest ("no change since
  `<date>`") if nothing changed.
- **Triggered revision.** A measurement-vehicle change, a
  foundation-model-provider change, a product surface rename, or
  a dependency SLO breach cascading into a dependent SLO breach
  all trigger a revision of the affected SLO instances within
  five business days.
- **Cross-team review.** Every SLO instance has a `reviewer`
  field that is **not** on the author's team. The reviewer's job
  is to confirm the numerator / denominator / vehicle are
  plausible for the family, not to re-set the threshold.
- **Exceptions register.** SLOs that cannot meet `L1` yet
  (e.g. new launch, new measurement vehicle being trialled) are
  registered with a mandatory resolution date. An expired
  exception blocks publication of the portfolio dashboard's next
  release.
- **Governance alignment.** The catalogue is the operational
  substrate for NIST AI RMF MEASURE [3] on the ML-serving
  surface: MEASURE requires that AI-system performance is
  measured and monitored; the catalogue's families (especially
  `quality`, `calibration`, `drift`, `safety`) are the
  measurement artefacts that MEASURE consumes.

### 2.10 Worked instantiation — `MidscaleSaaS` SLO rows

> The organisation profile, team names, and numeric values below
> are **scaffolded illustrative values** for pedagogical use.
> They are **not** benchmarked case-study facts; do not cite
> them as real SLOs.

**Scaffold org (`MidscaleSaaS`).** Three product ML teams
(`fraud`, `search`, `support-triage`), two shared services
(`platform-features`, `platform-eval`), one research team
(`research`). Target regions: `us-east-1`, `eu-west-1`.

**Instance 1 — `fraud-scorer v4 / online-scoring / us-east-1`
(family `availability`).**

- SLI numerator: scoring requests that return a well-formed
  probability in $[0,1]$ with observed latency ≤ 200 ms (p99).
- SLI denominator: all scoring requests at the serving edge.
- Measurement vehicle: server-side telemetry.
- Window: 28-day rolling, hourly buckets.
- Target: ≥ 99.5 %. Consequence: Sev-2 on sustained breach;
  Sev-1 if combined with a `safety`-family breach on the same
  surface.
- Burn-rate paging: 1h @ 14.4× → page Sev-2; 6h @ 6× → page
  Sev-2; 3d @ 1× → ticket.
- Reviewer: `platform-features` lead (not on `fraud` team).

**Instance 2 — `fraud-scorer v4 / online-scoring / us-east-1`
(family `quality`).**

- SLI numerator: predictions in the scoring window whose online-
  labelled outcome (chargeback / not-chargeback within 30 days)
  matches the predicted class at threshold `τ = 0.5`.
- SLI denominator: predictions with a labelled outcome in the
  scoring window.
- Measurement vehicle: online-labelled.
- Label lag: 30 days (chargeback lag). Censoring policy:
  right-censored for unlabelled, reported alongside.
- Pointer to mod-406 exercise-01 eval report: `fraud-scorer-
  eval-v4.0.0`.
- Window: 90-day rolling (longer than default to span chargeback
  lag + release cadence).
- Target: `top-1 accuracy ≥ 0.90`. Consequence: Sev-3 on breach
  (quality drop is recoverable by rollback; exercise-02 severity
  matrix classifies it one lower than availability by default).
- Reviewer: `platform-eval` lead.

**Instance 3 — `search / ranker-inference v12 / online-ranking
/ us-east-1` (family `latency`).**

- SLI numerator: ranking responses with observed p99 latency ≤
  80 ms.
- SLI denominator: all successful ranking responses.
- Measurement vehicle: server-side telemetry.
- Window: 28-day rolling.
- Target: ≥ 99.9 %. Consequence: Sev-2.
- Burn-rate paging: 1h @ 14.4× → Sev-2; 6h @ 6× → Sev-2.

**Instance 4 — `support-triage / assistant-inference v2 /
chat / us-east-1` (family `safety`).**

- SLI numerator: assistant outputs that pass the policy
  evaluator (mod-406 exercise-02 judge compliant; safety
  classification labels aligned with OWASP ML Top 10 [1] / MITRE
  ATLAS [2] categories).
- SLI denominator: outputs sampled for scoring (≥ 1 % of
  traffic, randomised; exceptions registered if sample rate < 1
  %).
- Measurement vehicle: replay-judge rollup.
- Window: continuous (rolling 7-day).
- Target: ≥ 99.9 %. Consequence: Sev-1 on breach.
- Burn-rate paging: 1h @ 14.4× → Sev-1 (safety-family breaches
  elevate per §2.6).

**Instance 5 — `support-triage / assistant-inference v2 / chat
/ us-east-1` (family `dependency-health`).**

- SLI numerator: foundation-model gateway calls that return
  well-formed responses within 2000 ms.
- SLI denominator: all foundation-model gateway calls from
  `assistant-inference`.
- Measurement vehicle: server-side telemetry (on the ML-workload
  side, not on the gateway).
- Window: 28-day rolling.
- Target: ≥ 99.0 %. Consequence: Sev-2.
- Dual-routing: pages `support-triage` on-call; notifies
  `platform-features` gateway owners.

**Instance 6 — `platform-features / feature-pipeline v7 /
batch-refresh / us-east-1` (family `freshness`).**

- SLI numerator: downstream predictions whose consumed feature
  vintage is ≤ 15 minutes.
- SLI denominator: downstream predictions.
- Measurement vehicle: server-side telemetry (vintage stamped
  into each prediction).
- Window: 28-day rolling.
- Target: ≥ 99.5 %. Consequence: Sev-3 (freshness regressions
  typically degrade `quality` indirectly; exercise-02 escalates
  if a `freshness` burn collides with a `quality` burn on a
  dependent surface).

**Instance 7 — `platform-eval / eval-harness v5 / batch /
us-east-1` (family `cost-per-successful-request`).**

- SLI numerator: GPU-seconds consumed by the eval harness.
- SLI denominator: successful eval reports produced.
- Measurement vehicle: server-side telemetry (resource-usage
  metrics) joined with eval-report publish events.
- Window: 28-day rolling.
- Target: ≤ 1.2 × last-quarter baseline (GPU-seconds per
  successful report). Consequence: Sev-3; breach triggers a cost
  review in the mod-407 quarterly capacity review.

### 2.11 Conformance levels

Mirrors the three-tier `L0 / L1 / L2` shape from mod-406's
standard [4] so the catalogue's conformance aligns with the eval
standard and the mod-407 forecast standard.

| Level | Service naming | SLI definition | Measurement vehicle | Review | Paging | Portfolio inclusion |
|---|---|---|---|---|---|---|
| **L0** | partial (model name without version / surface / region) | ratio named, but numerator or denominator ambiguous | vehicle unnamed or inconsistent with family | author only | single-window or no burn-rate paging | not portfolio-rolled |
| **L1** | full `(model_version, surface, region)` | family, numerator, denominator, vehicle, window, bucket all named | vehicle allowed for family (§2.4); label lag & censoring named for online-labelled | cross-team reviewer signed | multi-window burn-rate paging (fast + slow) | rolled into §2.7 dashboard |
| **L2** | `L1` plus the SLO is referenced in an exercise-02 severity row and an exercise-04 postmortem entry (if any) by name | `L1` plus the SLI implementation is a reusable library entry (no per-team re-implementation) | `L1` plus the vehicle has been audited in the last 12 months | `L1` plus a reliability-review signoff | `L1` plus the burn-rate trigger has been drill-tested in exercise-03 | `L1` plus the family-level portfolio health summary |

`L1` is the standard for production SLOs. `L0` is honest for
brand-new workloads or exception-register rows. `L2` is required
for SLOs whose consequence is Sev-1.

### 2.12 NIST AI RMF alignment

The catalogue is one of the ML-serving MEASURE substrates under
NIST AI RMF [3]:

- **MEASURE function.** The nine-family taxonomy
  operationalises the AI RMF requirement to measure AI system
  performance; the `safety` family is the specific binding for
  measuring harmful-output rates aligned with OWASP ML Top 10
  [1] categories and MITRE ATLAS [2] threat categories.
- **MANAGE function.** The revision cadence (§2.9) and the
  burn-rate paging triggers (§2.6) are the MANAGE binding —
  resource allocation (headroom) and response (paging) are
  reviewed as conditions change.
- **GOVERN function.** The cross-team reviewer requirement and
  the exceptions register are the GOVERN binding — there is a
  named accountability chain and a registered exception process.

The catalogue does **not** itself cover the MAP function
(context-and-inventory); the mod-407 demand forecast and the
mod-402 architecture artefacts carry MAP.

---

## Implementation

The deliverable is **the catalogue document + the worked
`MidscaleSaaS` SLO rows + the conformance ladder**. Step-by-
step execution for a learner is:

1. Pin §2.1 vocabulary and §2.2 scope / non-goals at the top
   of the catalogue so every SLO author writes against the
   same definitions before a single SLI family is enumerated.
2. Enumerate the §2.3 nine-family SLI taxonomy (availability,
   latency, freshness, quality, calibration, drift, safety,
   cost-per-successful-request, dependency-health); for each
   family fix numerator, denominator, and measurement window.
3. Enumerate the §2.4 measurement vehicles (online counters,
   offline eval harness, shadow probe, dependency probe,
   synthetic probe) and pin which vehicles each family may
   use; reject any SLI whose vehicle is not on the list.
4. Publish the §2.5 SLO instance template — a YAML / markdown
   skeleton naming workload, SLI family, numerator /
   denominator / window, target, error budget, burn-rate
   thresholds, measurement vehicle, owner, review cadence.
5. Publish the §2.6 burn-rate paging and alert routing table
   (fast / slow burn multipliers, paging destinations, the
   `safety`-family paging exception) so burn-rate alerts are
   not re-derived per team.
6. Publish the §2.7 portfolio reporting layout — the SLO
   roll-up dashboard, the headroom report, the breach
   register, the exception register — so a staff reviewer can
   read one page per workload without a bespoke dashboard.
7. Publish the §2.8 family-specific guidance (per-family
   gotchas, acceptable and banned patterns) so authors do not
   re-litigate the same per-family decisions.
8. Publish the §2.9 revision cadence and governance —
   quarterly catalogue revisions, SLO review cadence per
   severity-tier workload, named editor, change log.
9. Walk §2.10's worked instantiation — `fraud-scorer`,
   `search / ranker-inference`, `support-triage / assistant-
   inference` — producing one filled SLO instance per family
   per workload as the first set of conformant examples.
10. Publish the §2.11 conformance ladder (`L0 / L1 / L2`) and
    the §2.12 NIST AI RMF alignment appendix so reviewers can
    audit the catalogue's bindings without re-derivation.

---

## 3. Validation steps

A finished SLI / SLO standard catalogue passes all of these
checks before publication:

- [ ] §2.1 vocabulary pins Service, SLI, SLO, SLA, error budget,
      burn rate, SLI family, headroom.
- [ ] §2.2 scope and ≥ four non-goals named (per-product target-
      setting, pre-production benchmark eval, cost-of-reliability
      trade-offs, vendor SLAs).
- [ ] §2.3 enumerates all nine SLI families with numerator,
      denominator, window, and example.
- [ ] §2.4 measurement vehicles enumerated and family × vehicle
      compatibility table published.
- [ ] §2.5 SLO instance template carries service identity, SLI,
      target, burn-rate paging (fast + slow), owner,
      dependencies, assumptions, conformance level, reviewer.
- [ ] §2.6 burn-rate paging matrix defines fast-burn and slow-
      burn triggers with multi-window burn-rate convention.
- [ ] §2.7 portfolio dashboard specifies SLO-instance fields and
      portfolio rollups (reliability map, burn-leaderboard,
      family health).
- [ ] §2.8 family-specific guidance covers at least `quality`,
      `calibration`, and `safety` with pointers to mod-406.
- [ ] §2.9 revision cadence names quarterly catalogue review,
      monthly SLO refresh, triggered revision, cross-team
      reviewer, exceptions register.
- [ ] §2.10 worked instantiation covers at least one
      `availability`, one `latency`, one `quality`, one `safety`,
      and one `dependency-health` instance.
- [ ] §2.11 conformance levels `L0 / L1 / L2` defined with
      per-level requirements across all six dimensions (service
      naming, SLI definition, vehicle, review, paging, portfolio
      inclusion).
- [ ] §2.12 NIST AI RMF binding names MEASURE, MANAGE, and
      GOVERN functions; MAP is explicitly pointed out-of-scope.

**Reviewer check — ask the author three cold questions:**

- *"A `fraud-scorer` availability SLO is at 50 % burn rate over
  6 hours and 5 % burn over 1 hour. What pages, what does not,
  and what severity does exercise-02 assign?"* (Tests that the
  multi-window burn-rate convention is understood: the 6-hour
  window burn of 50 % is < the 6-hour fast-burn multiple, no
  immediate page; 1-hour burn is also under 14.4×; a ticket is
  opened via the 3-day window, not a page.)
- *"A new foundation-model gateway is introduced upstream of
  `assistant-inference`. Which SLO instances revise?"* (Tests
  that the triggered-revision clause in §2.9 is understood: the
  `dependency-health` SLI instance's dependency name updates
  and the SLO instance is re-reviewed; the `safety` SLI likely
  needs a judge-policy revision via mod-406 exercise-02.)
- *"The `support-triage` team wants to publish a `quality` SLI
  measured by an ad-hoc held-out set they built last quarter.
  Can it be `L1`?"* (Tests that the `quality` family's mod-406
  exercise-01 eval-report pointer requirement is understood:
  without a conformant eval report, the SLI is `L0`.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing catalogue is ≥ 2 on every
row and ≥ 22 total out of 33.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 4 non-goals | plus pointers to exercises 02 / 03 / 04 and mod-406 eval cadence |
| **Vocabulary** | not pinned | pinned, no family term | pinned, Service / SLI / SLO / error budget / burn rate / family | plus conformance levels |
| **Family taxonomy** | ≤ 3 families | 4–6 families | all 9 families with numerator / denominator / window / example | plus per-family documentation requirements |
| **Measurement vehicles** | absent | one vehicle | three vehicles + family compatibility table | plus label-lag and censoring rules for online-labelled |
| **SLO instance template** | partial | ≥ 7 fields | all template fields + burn-rate fast + slow | plus cross-team reviewer and dependency graph |
| **Burn-rate paging** | threshold paging | single-window burn | multi-window (fast + slow) + severity binding to exercise-02 | plus dual-routing for `dependency-health` |
| **Portfolio reporting** | per-team dashboard | SLO list | reliability map + burn leaderboard + family health | plus incident-count attribution per SLO |
| **Family-specific guidance** | absent | one family | `quality` / `calibration` / `safety` with mod-406 pointers | plus OWASP ML [1] / MITRE ATLAS [2] threat vocabulary for safety labels |
| **Revision cadence** | absent | quarterly only | quarterly + monthly + triggered + cross-team reviewer + exceptions | plus governance alignment to NIST AI RMF [3] |
| **Worked instantiation** | one row | one family | ≥ 5 families covered on ≥ 3 services | plus concentration / dependency SLOs across teams |
| **Conformance levels** | absent | one level | `L0` / `L1` / `L2` defined | plus Sev-1 → `L2` elevation requirement |

Reviewer heuristics — reject on sight if:

- A `quality` SLI is defined with no measurement vehicle or no
  mod-406 eval-report pointer.
- An SLO instance has a single-window burn-rate paging trigger.
- An SLO instance's family is missing or inconsistent with its
  numerator / denominator.
- The `safety` family is absent or has no judge-policy pointer
  for generative surfaces.
- A Service is identified by model name only (no version /
  surface / region).
- Per-product SLO targets are mandated in the catalogue (the
  catalogue sets the shape; the team sets the target).
- The catalogue mixes SLO definition with incident severity
  (that is exercise-02).

---

## 5. Common mistakes

- **Threshold-only paging.** The catalogue pages on raw SLI
  value crossing threshold rather than on burn rate. Short
  transient dips either page every time (noise) or never (missed
  slow regressions). Fix: multi-window burn-rate convention in
  §2.6.
- **`quality` as an SLO without an eval report.** A team
  publishes `top-1 accuracy ≥ 0.9` with no mod-406 exercise-01
  conformant eval report. Two teams' "accuracy" SLOs are not
  comparable. Fix: `quality` family requires a mod-406 exercise-
  01 pointer.
- **No measurement vehicle.** The SLO instance names the
  threshold but not **how** the numerator and denominator are
  counted. The number cannot be reproduced; different vehicles
  give different headlines. Fix: §2.4 vehicles + §2.5 vehicle
  field.
- **Family conflation.** `latency` and `availability` collapsed
  into one SLO ("99.5 % of fast successful responses"); when
  availability degrades, the observer cannot tell whether the
  model is slow or down. Fix: separate SLOs by family;
  availability's numerator already excludes latency violators,
  but latency gets its own SLO.
- **`safety` measured only pre-deployment.** The team runs a
  mod-406 eval harness before launch and declares "safe"; no
  continuous `safety` SLO exists in production. Fix: `safety`
  family is a continuous SLI; replay-judge rollup with a named
  sample rate.
- **Single-team reviewer.** An SLO instance's reviewer is on
  the author's team, so the SLI's numerator / denominator
  review is a no-op. Fix: cross-team reviewer required.
- **Service identity by model name only.** `fraud-scorer`
  identifies the SLO; two regions and three model versions all
  share one SLO row. Which version is breaching is invisible.
  Fix: `(model_version, surface, region)` tuple.
- **No burn-rate paging on `safety`.** The `safety` SLI is only
  a weekly report; a burn in production is invisible until
  Monday. Fix: `safety` family has continuous windows and fast-
  burn paging at Sev-1.
- **Dependency SLIs re-derived from upstream SLOs.** The ML
  workload's `dependency-health` SLI copies the upstream team's
  published SLO value. The ML workload's perceived behaviour
  (what matters for its own availability) is invisible. Fix:
  §2.3 rule — `dependency-health` is measured on the ML
  workload's side.
- **Pricing embedded in the SLO.** `cost-per-successful-
  request` is denominated in dollars at a stale price. Fix:
  denominate in physical units (GPU-seconds, CPU-seconds); use
  the mod-407 price surface downstream.
- **Severity bound into the SLO.** The SLO instance declares
  itself Sev-1 without reference to the exercise-02 matrix.
  When the severity matrix revises, the SLO drifts. Fix:
  reference exercise-02's severity row by name.
- **Exceptions register absent or unbounded.** Exceptions have
  no mandatory resolution date; non-conformant SLOs become the
  norm. Fix: every exception has a resolution date; expired
  exceptions block the portfolio dashboard publish.
- **Window shorter than label lag for `quality`.** A `quality`
  SLI with a 30-day chargeback lag reported over a 7-day
  window; most of the numerator is unlabelled and the SLI
  becomes unstable. Fix: window ≥ label lag + release cadence;
  censoring policy named.
- **Dual-routing collapsed to single page.** A `dependency-
  health` breach pages only the ML workload team; the
  dependency team learns from a Slack escalation an hour
  later. Fix: §2.6 dual-routing.
- **Conformance level ignored.** `L0` SLOs are included in the
  portfolio dashboard and treated as `L1`. Fix: §2.7 rollups
  filter on `conformance_level ∈ {L1, L2}`; `L0` SLOs are
  visible but tagged.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Supplies the threat vocabulary for the `safety`
  family's labelling taxonomy in §2.3 and §2.8, and for the
  `safety`-family breach examples in §2.10.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. The complementary threat
  taxonomy for the `safety` family in §2.3 / §2.8, aligned with
  [1] but with named adversarial technique categories.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The MEASURE function supplies the binding
  for the family taxonomy; MANAGE supplies the revision-cadence
  and paging-triggers binding; GOVERN supplies the cross-team
  review and exceptions register binding. The catalogue is the
  ML-serving MEASURE substrate for the portfolio; the mod-407
  forecast and mod-402 architecture artefacts carry MAP.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- [4] mod-406 exercise-01 — Org-Scope Offline Eval Harness
  Standard. The `L0 / L1 / L2` conformance shape in §2.11 is
  inherited from the mod-406 standard; the `quality` family's
  §2.8 mandatory eval-report pointer is to a mod-406 exercise-
  01 conformant report; the `safety` family's judge rollup uses
  the mod-406 exercise-02 judge policy.
  `modules/mod-406-cross-team-eval-and-experimentation/exercise-01-org-scope-eval-harness-standard/SOLUTION.md`
- Related: exercise-02 (incident severity matrix) — this
  catalogue's burn-rate and family values are the keys the
  severity matrix uses to classify a breach.
- Related: exercise-03 (multi-team incident command drill) —
  the drill injects a synthetic breach against a named SLO
  instance from this catalogue.
- Related: exercise-04 (portfolio postmortem template) — the
  postmortem's "impact" section cites the breached SLO by name
  and its burn curve.
- Related: mod-407 exercise-01 (portfolio demand forecast) —
  `cost-per-successful-request` SLOs share denominators with
  the forecast's GPU-hour units; headroom targets in §2.3
  consume the forecast's P90 demand surface.
- Related: Google SRE multi-window, multi-burn-rate alerting
  convention. Operational convention used in §2.6's paging
  matrix; practitioner reference, not an official standard.
- Learning file:
  `lessons/mod-408-portfolio-reliability-and-incident-command/exercises/exercise-01-ml-sli-slo-standard-catalogue.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
