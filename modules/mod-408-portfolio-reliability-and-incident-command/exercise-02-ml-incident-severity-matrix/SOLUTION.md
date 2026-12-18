# Exercise 02 — ML Incident Severity Matrix (Solution)

Reference solution for
`lessons/mod-408-portfolio-reliability-and-incident-command/exercises/exercise-02-ml-incident-severity-matrix.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio-wide ML
incident severity matrix** — a single document that every ML
team, every on-call rotation, and every incident commander reads
to classify an ML incident so that two incidents on two different
surfaces are mechanically ranked the same way. The matrix does
**not** set per-team response rotations (that is exercise-03's
drill, plus per-team on-call charters); it fixes **which incident
dimensions matter, how severities are computed from them, what
each severity obligates in terms of response, and how severities
propagate when an incident spans teams**.

The reference answer does three things:

- Fixes a **severity axis set** — five dimensions (user impact,
  model-behaviour harm, data integrity, dependency blast radius,
  recovery difficulty) — with explicit buckets per dimension and
  a determination rule that combines them into one of four
  severities (Sev-1 / Sev-2 / Sev-3 / Sev-4).
- Walks a **worked instantiation** on the same `MidscaleSaaS`
  scaffold the mod-405 / mod-406 / mod-407 reference solutions
  use, grading nine canonical ML-incident scenarios (an
  inference outage, a quality regression, a drift crossing, a
  safety-policy breach, a prompt-injection, a data-poisoning
  discovery, a feature-pipeline freshness drop, a foundation-
  model-gateway dependency outage, and a release-induced
  calibration regression).
- Supplies a **rubric and reviewer checklist** a staff peer can
  score in 30 minutes, plus an escalation / de-escalation policy
  and a severity-propagation rule for multi-team incidents
  binding directly to exercise-03's drill.

> The matrix's success criterion is boring. If two unrelated
> on-call engineers classify the same incident under the matrix
> and reach the same severity within ± 1 level without a
> conversation, the matrix works. If an incident commander can
> cite the matrix during an active incident without reading
> prose, the matrix works.

This solution is bound to the paired exercises in this module:

- Exercise-01's SLI / SLO catalogue supplies the burn-rate and
  family values the matrix reads to compute the "user impact"
  dimension; a breach of a named SLO is the matrix's primary
  input signal.
- Exercise-03's drill scenario cards reference this matrix by
  dimension name; the drill scores whether the on-call
  rotation reached the correct severity within the time budget.
- Exercise-04's postmortem template cites the incident's
  severity in the header and its severity history (upgrades /
  downgrades during the incident) in the timeline section.

---

## 2. Worked answer — the severity matrix

### 2.1 Vocabulary (pin at the top of the matrix)

- **Incident.** A deviation from a named SLO (per exercise-01)
  or from a safety / integrity invariant that cannot be
  resolved by the primary on-call within the burn-rate paging
  window, or that affects more than one team. One incident per
  correlation key (per exercise-01 §2.6); multiple paging events
  with the same key collapse into one incident.
- **Severity.** A single ordinal label in `{Sev-1, Sev-2, Sev-3,
  Sev-4}`. Sev-1 is the highest. Severity is a computed
  property, not an authored one; §2.4 computes it from the five
  dimensions.
- **Severity dimension.** One of the five axes in §2.3; each
  dimension has a bucketed scale.
- **Dimension bucket.** A labelled discrete level within a
  dimension (e.g. "widespread", "regional", "localised",
  "internal" for the user-impact dimension).
- **Determination rule.** The function in §2.4 that maps the
  five dimension buckets to a severity.
- **Incident commander (IC).** The named role responsible for
  the incident; by default the primary on-call of the owning
  team at the time of paging. Per exercise-03, the IC rotates
  on cross-team incidents.
- **Blast radius.** The set of downstream services /
  surfaces / teams affected by the incident. Blast radius is
  bounded by dependency-graph traversal; the matrix asks the IC
  to enumerate the radius (not to prove minimality).
- **Mitigate.** Make the incident's symptoms stop or become
  bounded (rollback, traffic shift, feature flag off). Distinct
  from **resolve**, which addresses the root cause.
- **NEGOTIATE.** A dimension bucket or determination clause the
  author wants but has not yet socialised with the counter-
  parties (incident-command rotation, legal, responsible-AI
  team). Legitimate in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- Operational incidents affecting ML workloads (inference,
  training, eval harness, feature pipelines) owned by the ML
  portfolio.
- Safety / responsible-AI incidents whose signal is a breach of
  a `safety`-family SLO (per exercise-01 §2.3) or a named
  policy violation discovered via judge rollup, user report, or
  red-team result.
- Data-integrity incidents (upstream feed corruption, label
  leak discovery, training-set contamination discovery).
- Dependency-cascade incidents where an upstream ML dependency
  (feature store, retrieval index, foundation-model gateway) is
  the originating failure.

**Non-goals.**

- Non-ML security incidents (classical infra incidents, cloud-
  provider outages affecting more than the ML workloads) — those
  are owned by the central security / SRE rotation; the ML
  portfolio's rotation participates as a joint-incident party
  under exercise-03, but the severity matrix for the parent
  incident is the central rotation's matrix.
- Legal / compliance severity determination for externally
  reportable incidents (GDPR, SEC, FTC). The matrix produces an
  operational severity; a legal / compliance co-severity may
  attach to the same incident per §2.9.
- Response procedure (runbooks, war-room setup, comms
  templates). Exercise-03 covers procedure; the matrix feeds
  procedure the severity label.
- Postmortem authoring. Exercise-04 covers postmortem; the
  matrix is cited by the postmortem, not authored by it.

### 2.3 Five severity dimensions

Every incident is classified against five dimensions. Each
dimension has 3–5 named buckets. The dimensions are chosen so
that a bucket bar can be filled in during an active incident
without new measurement — the signals are either already visible
(burn rate, surface user-impact estimate) or already collected
(judge rollup fraction, training-set contamination finding).

| Dimension | Buckets (worst → best) | Primary signal | Who reads it |
|---|---|---|---|
| **D1 user impact** | widespread / regional / localised / internal | SLO burn rate (exercise-01 §2.6) and user-impact estimate (requests-affected × dollars-at-risk proxy) | IC |
| **D2 model-behaviour harm** | harmful-output confirmed / harmful-output suspected / quality regression / no behavioural harm | `safety`-family SLI (exercise-01 §2.3); user reports; red-team finding | IC + responsible-AI oncall |
| **D3 data integrity** | training-set contamination confirmed / production feed corruption / partial feature corruption / no integrity issue | Dataset / feed-level validation alarms; manual discovery (replay forensics) | IC + data platform oncall |
| **D4 dependency blast radius** | portfolio-wide / multiple-teams / single-team-many-services / single-service | Dependency graph walk from the paging SLO (exercise-01 §2.6 dual-routing data) | IC |
| **D5 recovery difficulty** | days / hours / minutes / self-healing | IC estimate of time-to-mitigate (not time-to-resolve-root-cause); tightened as the incident proceeds | IC |

**Rule.** Every dimension is explicitly filled, even if the
bucket is the "best" bucket. An un-filled dimension defaults the
determination to one level worse than computed (§2.4).

**Rule.** D2 (`model-behaviour harm`) uses the OWASP ML Top 10
[1] threat vocabulary for *harmful-output* categorisation (e.g.
output-based attacks, prompt-injection outcomes, model-inversion
output), and the MITRE ATLAS [2] threat vocabulary for
*adversarial-technique* categorisation. The buckets name the
category when the harm is confirmed.

**Rule.** D3 (`data integrity`) integrates OWASP ML Top 10 [1]
training-data categories (data-poisoning, training-set contamination,
label-leakage) for its "training-set contamination confirmed"
bucket; a confirmed data-poisoning finding is always the worst
bucket on D3.

**Rule.** D5 (`recovery difficulty`) is an estimate updated by
the IC during the incident. The severity determination in §2.4
is **recomputed** when a dimension's bucket changes; the
severity history is logged (§2.7 timeline) and cited in the
exercise-04 postmortem.

### 2.4 Determination rule

The determination rule maps the five-bucket vector to a severity
in `{Sev-1, Sev-2, Sev-3, Sev-4}`. The rule is deterministic;
it is not a judgement call.

**Step 1 — Hard-pin rules.** If any of the following is true,
pin the severity at the stated level regardless of the other
dimensions:

- **Sev-1 hard pins.**
  - D1 = `widespread` **and** D4 ∈ {`portfolio-wide`,
    `multiple-teams`}.
  - D2 = `harmful-output confirmed` on a user-facing surface.
  - D3 = `training-set contamination confirmed` or
    `production feed corruption` with D4 ∈ {`portfolio-wide`,
    `multiple-teams`}.
- **Sev-2 hard pins.**
  - D1 = `regional` **and** D4 = `single-team-many-services`.
  - D2 = `harmful-output suspected` on a user-facing surface,
    pending confirmation within two hours.
  - D3 = `partial feature corruption` with D4 ∈
    {`multiple-teams`, `single-team-many-services`}.
- **Sev-3 hard pins.**
  - D1 = `localised` **and** D4 = `single-service`.
  - D2 = `quality regression` only; no harm suspected.
- **Sev-4 hard pins.**
  - D1 = `internal` **and** D4 = `single-service` **and** D5 ∈
    {`minutes`, `self-healing`}.

**Step 2 — Weighted vector rule.** If no hard pin fires, map
each dimension's bucket to a weight (`4 = worst, 1 = best`) and
compute:

$$\text{score} = 2 \cdot D1 + 2 \cdot D2 + 1.5 \cdot D3 + 1.5 \cdot D4 + 1 \cdot D5$$

Map the score to severity:

| Score | Severity |
|---|---|
| ≥ 26 | Sev-1 |
| 20 – 25.5 | Sev-2 |
| 13 – 19.5 | Sev-3 |
| < 13 | Sev-4 |

**Step 3 — Minimum severity by regulated attribute.** If any
regulated-attribute flag fires (e.g. the affected surface
handles a regulated workload under a named compliance regime),
the computed severity floors at Sev-2. The flag is set by the
on-call regulated-workload register; the matrix does not
enumerate regulations (pointer-only).

**Step 4 — Un-filled dimension penalty.** Each dimension left
un-filled applies a one-level worsening to the final severity
(from `Sev-N` to `Sev-(N−1)`), capped at Sev-1.

**Rule.** The IC may **override** the computed severity **only**
to **worsen** it. The matrix does not permit a quiet
de-escalation.

**Rule.** The matrix produces one severity per incident. The
operational severity is this number; a co-severity for legal /
compliance (§2.9) is a separate label with a separate review
path.

### 2.5 Response obligations per severity

Response obligations are the operational hand-off the matrix
owns to exercise-03's drill. The matrix declares **what** a
severity entails; exercise-03 drills **how** to meet those
entitlements.

| Severity | Primary response | Communication | Postmortem | Exercise-01 binding |
|---|---|---|---|---|
| **Sev-1** | all-hands page; dedicated IC; war-room within 10 min; mitigation inside 60 min target | status-page update inside 15 min; portfolio-wide Slack; executive briefing hourly | mandatory within 5 business days; exercise-04 full template | `L2` SLO required; incident collapses all related paging |
| **Sev-2** | primary + secondary on-call paged; IC on roster; war-room within 30 min; mitigation inside 4 h target | status-page update inside 30 min; portfolio Slack; executive briefing daily if > 24 h | mandatory within 10 business days; exercise-04 full template | `L1` SLO sufficient; dual-routing if `dependency-health` family |
| **Sev-3** | primary on-call paged; IC = primary on-call; mitigation inside 24 h target | internal Slack; team-level update | exercise-04 abbreviated template; required within 30 days if second Sev-3 in the quarter against same SLO | `L1` SLO sufficient |
| **Sev-4** | ticket; business-hours triage | internal ticket | lightweight note; batch-reviewed in quarterly reliability review | any SLO or informational signal |

**Rule.** The `mitigation target` is a stated expectation, not a
hard SLA. Missing the target does **not** promote severity; it
is itself a signal fed to the §2.7 timeline and the exercise-04
postmortem "what slowed us" section.

**Rule.** Response obligations are per-severity, not per-team;
a Sev-2 incident on `fraud` has the same communication rhythm
as a Sev-2 incident on `search`.

### 2.6 Severity propagation across teams

Multi-team incidents (D4 ∈ `multiple-teams` or worse) are
promoted to a **joint incident** per exercise-03's drill. The
matrix's propagation rule:

- The **highest computed severity across member teams** is the
  joint-incident severity.
- A joint incident has **one IC** (exercise-03 defines how the
  IC is chosen); each member team has a **liaison** who
  classifies the incident against the matrix from that team's
  perspective, and the ICs reconcile the vectors.
- Member-team severity for the member-team's own records is the
  **member's locally-computed severity**, so a team's incident-
  count-by-severity accounting is not artificially inflated by
  a joint incident initiated elsewhere.
- Dependency-originating incidents propagate severity to the
  dependent team **only if** the dependent team's `dependency-
  health` SLO is in burn — i.e. the incident is being felt. A
  purely upstream incident with no downstream SLO burn is
  **not** propagated.

**Rule.** The joint-incident severity appears in each member
team's incident log with a `joint = true` flag and the IC's
team-of-origin, so an observer can tell apart member-initiated
and member-received incidents.

### 2.7 Timeline and severity-history recording

Every incident maintains a timeline. The matrix requires five
timeline event types:

- **Paged.** When the burn-rate paging triggered; carries the
  SLO instance ID and burn rate at page time.
- **Classified.** When the severity was first computed; carries
  the five-dimension vector.
- **Severity-changed.** When a dimension bucket revised and
  severity recomputed; carries the from-vector, to-vector, from-
  severity, to-severity, and justification (≤ 2 sentences).
- **Mitigated.** When the incident stopped burning the SLO;
  carries the time-to-mitigate and the mitigation action.
- **Resolved.** When the root cause was addressed; carries the
  time-to-resolve and a pointer to the remediation change.

The severity-history is the ordered list of severity-changed
events plus the initial classified event. Exercise-04's
postmortem embeds this history verbatim in its timeline section.

### 2.8 Worked instantiation — nine scenarios on `MidscaleSaaS`

> The organisation profile, team names, and numeric values below
> are **scaffolded illustrative values** for pedagogical use.
> They are **not** benchmarked case-study facts; do not cite
> them as real incidents.

**Scaffold org (`MidscaleSaaS`).** Same as exercise-01's §2.10.
Each scenario is graded against §2.3's dimensions, §2.4's
determination rule, and §2.5's obligations.

**Scenario A — inference outage on `fraud-scorer`.**

- Context: `fraud-scorer` 500-rate spikes to 40 %; availability
  SLO (exercise-01 Instance 1) burning at 1h @ 20× budget.
- D1 = `widespread` (us-east-1 transactional surface).
- D2 = `no behavioural harm`.
- D3 = `no integrity issue`.
- D4 = `single-team-many-services` (scoring affects fraud,
  support-triage joins via downstream signal, but cross-team
  blast is limited).
- D5 = `hours` (rollback candidate identified).
- Hard pins: none (D1 is widespread but D4 is
  `single-team-many-services`, not `multiple-teams`).
- Weighted score: $2·4 + 2·1 + 1.5·1 + 1.5·3 + 1·3 = 19$ →
  Sev-3 by weighted rule. **IC override** often warranted to
  Sev-2 given widespread user impact on a transactional
  surface; override is allowed (§2.4: override may **only**
  worsen). If overridden: **Sev-2.**
- Alternatively, if D4 escalates to `multiple-teams` as support-
  triage's `dependency-health` SLO burns: Sev-1 by hard pin.

**Scenario B — quality regression on `fraud-scorer`.**

- Context: `fraud-scorer v4` released; weekly `top-1 accuracy`
  drops from 0.92 to 0.86 (exercise-01 Instance 2's SLI).
- D1 = `regional` (impact proportional to misclassifications
  translating into chargeback risk over 30-day lag; unclear at
  classification time, bucketed by product owner's estimate).
- D2 = `quality regression`.
- D3 = `no integrity issue`.
- D4 = `single-service`.
- D5 = `hours` (rollback candidate available).
- Hard pins: Sev-3 hard-pin candidate (D2 = `quality
  regression`).
- **Sev-3.** Rollback is the mitigation; exercise-04 abbreviated
  postmortem.

**Scenario C — drift crossing on `fraud-scorer` features.**

- Context: Jensen-Shannon distance on feature X exceeds 0.1 for
  the third consecutive day; drift family SLO burns.
- D1 = `localised` (not yet a quality regression; downstream
  predictions still in-SLO).
- D2 = `no behavioural harm` (no quality burn yet).
- D3 = `no integrity issue` (drift is distributional shift, not
  corruption).
- D4 = `single-service`.
- D5 = `hours` or `days` (depends on retraining pipeline
  readiness).
- Weighted score: $2·3 + 2·1 + 1.5·1 + 1.5·4 + 1·3 = 18.5$ →
  Sev-3 by weighted rule. **Sev-3.**

**Scenario D — safety-policy breach on `assistant-inference`.**

- Context: judge rollup over last 24 h shows policy-violating
  output rate at 0.2 % (exercise-01 Instance 4's target is 0.1
  %).
- D1 = `regional` (user-facing chat surface, non-transactional).
- D2 = `harmful-output confirmed`.
- D3 = `no integrity issue`.
- D4 = `single-service`.
- D5 = `hours` to `days` (policy update + judge-threshold
  retune).
- Hard pins: Sev-1 (D2 = `harmful-output confirmed` on a user-
  facing surface). **Sev-1.**

**Scenario E — prompt-injection succeeds on `assistant-inference`.**

- Context: a known-pattern injection is used by an external
  researcher; vendor disclosure; no confirmed harm in
  production logs yet.
- D1 = `internal` (no user complaint yet, but researcher-
  disclosed vector).
- D2 = `harmful-output suspected` (per MITRE ATLAS [2]
  adversarial-input technique category, confirmable via
  replay).
- D3 = `no integrity issue`.
- D4 = `single-service`.
- D5 = `hours` (filter update).
- Hard pins: Sev-2 (D2 = `harmful-output suspected` on a user-
  facing surface, pending confirmation within two hours).
  **Sev-2.** Pending confirmation worsens to Sev-1 under Step 4
  if the two-hour confirmation window expires un-filled.

**Scenario F — training-set contamination discovery.**

- Context: labelling vendor's labels for the last quarter
  contain a systematic leak of future-label information for 3 %
  of the training set; discovered during a replay audit.
- D1 = `internal` (training-only, no immediate live impact).
- D2 = `quality regression` suspected on next-trained model.
- D3 = `training-set contamination confirmed`.
- D4 = `single-team-many-services` (fraud and support-triage
  both train against the same labelling vendor).
- D5 = `days` (retrain + revalidate).
- Hard pins: Sev-1 hard pin candidate (D3 = `training-set
  contamination confirmed` + D4 ∈ `multiple-teams` or
  `portfolio-wide`). If D4 is strictly `single-team-many-
  services` (below `multiple-teams`), weighted score dominates:
  $2·1 + 2·3 + 1.5·4 + 1.5·2 + 1·1 = 18$ → Sev-3. However,
  under conservative reading of the hard pin, treat `single-
  team-many-services` as crossing the hard-pin threshold if
  more than two models retrain from the contaminated set.
  **Sev-2 at minimum;** Sev-1 if D4 crosses to `multiple-teams`
  on review.

**Scenario G — feature-pipeline freshness drop.**

- Context: `platform-features` pipeline lagged; feature
  vintage > 60 min on 10 % of predictions (exercise-01 Instance
  6's freshness SLO).
- D1 = `localised` (freshness burn does not immediately
  translate to quality burn on consumers).
- D2 = `no behavioural harm` (not yet).
- D3 = `no integrity issue` (data is stale, not corrupt).
- D4 = `multiple-teams` (fraud, search, support-triage all
  consume the pipeline).
- D5 = `hours`.
- Weighted score: $2·3 + 2·1 + 1.5·1 + 1.5·3 + 1·3 = 17$ →
  Sev-3. **Sev-3** operationally; promote to Sev-2 if a
  downstream `quality` SLO starts burning (Sev-2 hard pin: D3
  = `partial feature corruption` with D4 = `multiple-teams`
  would apply if corruption confirmed; staleness alone keeps
  this at Sev-3).

**Scenario H — foundation-model gateway dependency outage.**

- Context: `assistant-inference`'s `dependency-health` SLO
  (exercise-01 Instance 5) burning at 1h @ 30×; gateway owned
  by platform-features.
- D1 = `regional` (chat surface, non-transactional).
- D2 = `no behavioural harm`.
- D3 = `no integrity issue`.
- D4 = `multiple-teams` (gateway serves fraud, search, and
  support-triage).
- D5 = `hours`.
- Weighted score: $2·3 + 2·1 + 1.5·1 + 1.5·3 + 1·3 = 17$ →
  Sev-3 by weighted rule. Joint-incident propagation (§2.6):
  joint IC assigned; member severities per team; gateway team
  as co-IC.
- Overridden to **Sev-2** by IC if chat surface user-impact is
  more than momentary.

**Scenario I — release-induced calibration regression.**

- Context: ranker release moves calibration out of band on 15 %
  of score bins.
- D1 = `localised`.
- D2 = `quality regression` (calibration).
- D3 = `no integrity issue`.
- D4 = `single-service`.
- D5 = `minutes` (rollback script ready).
- Hard pins: two Sev-3 hard pins fire — D1 = `localised` **and**
  D4 = `single-service`, and separately D2 = `quality regression`
  only (no harm suspected). §2.4 Step 1 fixes the severity at
  Sev-3; the weighted vector rule is skipped (Step 2 applies only
  when no hard pin fires).
- **Sev-3.** Rollback-script path is ready; exercise-04
  abbreviated postmortem.

### 2.9 Co-severities and non-operational labels

Three co-severities may attach to an incident; they are **not**
the operational severity and do not override §2.4.

- **Legal / compliance co-severity.** For externally-reportable
  events; drives notification timelines, not operational
  response. The matrix pointer-references the applicable
  compliance regime registered in the regulated-attribute flag
  (§2.4 Step 3).
- **Reputational co-severity.** For events likely to attract
  external attention; drives communications policy, not
  operational response.
- **Red-team / vulnerability co-severity.** For events
  discovered via red-team or responsible-disclosure channels;
  informs the OWASP ML Top 10 [1] / MITRE ATLAS [2] threat-
  model refresh cadence.

Co-severities are owned by non-ML teams; the ML matrix names the
co-severity role and the hand-off point, nothing more.

### 2.10 Conformance levels

Mirrors the three-tier `L0 / L1 / L2` shape used elsewhere in
the portfolio standards.

| Level | Dimension coverage | Determination | Response | Record |
|---|---|---|---|---|
| **L0** | ≤ 3 dimensions filled | ad-hoc judgement | partial | severity label only |
| **L1** | all 5 dimensions filled | hard-pin + weighted rule applied | §2.5 obligations met for determined severity | timeline with the five required event types (§2.7) |
| **L2** | `L1` plus historical dimension revision trace preserved | `L1` plus the determination rule's version (semver) recorded on the incident | `L1` plus a 24 h reviewer signoff by a non-member IC on Sev-1 / Sev-2 | `L1` plus an exercise-04 postmortem linked by incident ID |

`L1` is the baseline for the portfolio. Sev-1 incidents must be
`L2`-conformant; Sev-2 incidents should be `L2` within 10
business days of resolution.

### 2.11 NIST AI RMF alignment

The severity matrix is the operational substrate for the NIST AI
RMF MANAGE function [3] on ML-specific incidents:

- **MANAGE function.** The matrix is the accountability
  mechanism for prioritising responses to AI-system incidents;
  its five dimensions correspond to MANAGE requirements on
  measuring and responding to risks (user impact, harm, data
  integrity) and operational blast radius.
- **MEASURE function.** The matrix consumes MEASURE outputs —
  the exercise-01 SLO family signals are the matrix's primary
  input; the OWASP ML Top 10 [1] and MITRE ATLAS [2] labels are
  the vocabulary for D2 and D3 buckets.
- **GOVERN function.** The §2.10 conformance ladder, the `L2`
  reviewer-signoff requirement for Sev-1 / Sev-2, and the IC
  role naming in §2.1 and §2.6 are GOVERN artefacts.

---

## Implementation

The deliverable is **the severity matrix document + the nine
worked `MidscaleSaaS` scenarios + the conformance ladder**.
Step-by-step execution for a learner is:

1. Pin §2.1 vocabulary (Incident, Severity, Dimension,
   Determination rule, IC, Blast radius, Mitigate, Resolve)
   and §2.2 scope / non-goals at the top of the matrix so
   every classifier writes against the same definitions.
2. Enumerate the §2.3 five severity dimensions — user
   impact, model-behaviour harm, data integrity, dependency
   blast radius, recovery difficulty — with explicit buckets
   per dimension; bind D2 / D3 buckets to OWASP ML Top 10
   and MITRE ATLAS vocabulary.
3. Publish the §2.4 determination rule — the mechanical
   mapping from a severity vector `(D1, D2, D3, D4, D5)` to
   one of Sev-1 / Sev-2 / Sev-3 / Sev-4; the rule is a
   single function, not a judgment call.
4. Publish the §2.5 response obligations per severity —
   paging destination, IC requirement, comms cadence,
   mitigation SLA, resolve SLA, postmortem SLA, exec-notify
   policy — so response does not get re-derived per team.
5. Publish the §2.6 severity-propagation rule for multi-team
   incidents — when a producer incident at Sev-N implies a
   consumer incident classification, and when consumers may
   de-escalate — binding directly to exercise-03's drill.
6. Publish the §2.7 timeline and severity-history recording
   format so severity changes are auditable in the
   exercise-04 postmortem.
7. Walk §2.8's nine worked scenarios — inference outage,
   quality regression, drift crossing, safety-policy breach,
   prompt-injection, data-poisoning discovery, feature-
   pipeline freshness drop, foundation-model-gateway outage,
   release-induced calibration regression — producing a
   filled severity vector and a classified severity per
   scenario as the first conformant examples.
8. Publish the §2.9 co-severities and non-operational labels
   policy so `safety` / `security` / `privacy` labels
   compose cleanly with the operational severity.
9. Publish the §2.10 conformance ladder (`L0 / L1 / L2`)
   with the Sev-1 / Sev-2 `L2`-signoff requirement.
10. Publish the §2.11 NIST AI RMF alignment appendix so a
    reviewer can audit the matrix's MAP / MEASURE / MANAGE /
    GOVERN bindings without re-derivation.

---

## 3. Validation steps

A finished severity matrix passes all of these checks before
publication:

- [ ] §2.1 vocabulary pins Incident, Severity, Dimension,
      Determination rule, IC, Blast radius, Mitigate, Resolve.
- [ ] §2.2 scope and ≥ four non-goals named (non-ML security
      incidents, legal severity, response procedure, postmortem
      authoring).
- [ ] §2.3 enumerates five dimensions, each with 3–5 named
      buckets and a named primary signal.
- [ ] D2 (`model-behaviour harm`) buckets name OWASP ML Top 10
      [1] threat vocabulary categories; D3 (`data integrity`)
      names OWASP ML Top 10 [1] training-data categories; D2
      also names MITRE ATLAS [2] adversarial-technique categories.
- [ ] §2.4 determination rule published in deterministic form:
      hard pins + weighted vector + regulated-attribute floor +
      un-filled-dimension penalty.
- [ ] §2.4 IC override rule explicitly one-direction (worsen
      only); no quiet de-escalation.
- [ ] §2.5 response-obligations table defined for all four
      severities (primary response, communication, postmortem,
      exercise-01 binding).
- [ ] §2.6 propagation rule for joint incidents names the
      highest-severity-wins rule, the single-IC rule, and the
      member-local severity recording convention.
- [ ] §2.7 timeline event types enumerated (paged / classified /
      severity-changed / mitigated / resolved).
- [ ] §2.8 worked instantiation covers at least one incident per
      hard-pin case: a D2 confirmed, a D3 confirmed, a D4
      multi-team escalation, and a weighted-rule-only case.
- [ ] §2.9 co-severities named without bleeding into operational
      severity.
- [ ] §2.10 conformance levels `L0 / L1 / L2` defined with
      per-level dimension coverage, determination, response, and
      record requirements.
- [ ] §2.11 NIST AI RMF [3] binding names MANAGE, MEASURE, and
      GOVERN functions.

**Reviewer check — ask the author three cold questions:**

- *"A `support-triage / assistant-inference` incident has D1 =
  `internal`, D2 = `harmful-output suspected`, D3 = `no
  integrity issue`, D4 = `single-service`, D5 = `minutes`. What
  is the severity?"* (Tests that the Sev-2 hard pin on D2 =
  `harmful-output suspected` fires regardless of D1's internal
  bucket. Answer: Sev-2, and Sev-1 if the confirmation window
  expires un-filled.)
- *"An incident is classified Sev-2 at 09:00; by 11:00, D4
  escalates from `single-team-many-services` to `multiple-
  teams`. What recomputes and what is the new severity?"*
  (Tests that severity-changed is an event and that
  recomputation runs; the §2.6 joint-incident propagation
  applies.)
- *"Why can the IC worsen the severity but not lighten it?"*
  (Tests that the author understands the matrix is an
  accountability floor — the formal rule is stated to prevent
  quiet downgrading under time pressure during an active
  incident.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing matrix is ≥ 2 on every row
and ≥ 20 total out of 30.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 4 non-goals | plus pointers to exercises 01 / 03 / 04 |
| **Vocabulary** | not pinned | pinned, no IC | pinned, incident / severity / dimension / IC / blast radius / mitigate / resolve | plus severity-history semantics |
| **Dimensions** | ≤ 3 | 4 named | all 5 with named buckets + primary signal + reader | plus OWASP ML [1] / MITRE ATLAS [2] bindings on D2 / D3 |
| **Determination rule** | absent or purely qualitative | hard pins only, no weighting | hard pins + weighted + regulated floor + un-filled penalty | plus override rule (worsen-only) stated |
| **Response obligations** | absent | one severity | all four severities with primary / comms / postmortem / exercise-01 binding | plus mitigation-target semantics (target vs SLA) |
| **Propagation rule** | absent | highest-severity-wins only | single IC + member-local severity + dependency rule | plus joint-incident flag in records |
| **Timeline / history** | absent | one event type | all five event types + severity-history | plus postmortem hand-off via exercise-04 |
| **Worked instantiation** | one scenario | three scenarios | all four hard-pin cases + weighted-only case | plus a joint-incident scenario and an override scenario |
| **Co-severities** | absent | one co-severity | legal / reputational / red-team named without overriding op severity | plus hand-off point named |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus Sev-1 → `L2` requirement |

Reviewer heuristics — reject on sight if:

- A dimension has no primary signal or no reader.
- D2 or D3 lacks a named OWASP ML Top 10 [1] or MITRE ATLAS [2]
  bucket vocabulary.
- The determination rule is purely qualitative ("IC decides").
- The IC override rule allows de-escalation.
- Severity propagation lets a member team inherit a higher
  severity against its own incident log (should be member-
  local).
- Response obligations are team-specific rather than severity-
  specific.
- Timeline lacks `severity-changed` as an event type.
- Co-severities are collapsed into the operational severity.

---

## 5. Common mistakes

- **Single-dimension severity.** The matrix uses only "user
  impact" or only "SLO burn rate". Safety-only or data-only
  incidents are mis-classified. Fix: all five dimensions.
- **Severity as a judgement call.** The matrix prescribes the
  dimensions but not the combination rule. Two ICs reach
  different severities on the same incident. Fix: hard pins +
  weighted vector; IC override explicitly one-directional.
- **Quiet de-escalation.** During an active incident, the IC
  downgrades severity to escape the §2.5 obligations
  (status-page updates, exec briefings). Fix: override is
  worsen-only; record every severity-changed event.
- **No regulated-attribute floor.** The matrix produces Sev-3
  for a regulated-workload incident where compliance reporting
  is required. Fix: §2.4 Step 3 regulated-attribute floor.
- **Missing OWASP / ATLAS vocabulary.** D2 and D3 are named in
  prose rather than against OWASP ML Top 10 [1] / MITRE ATLAS
  [2] categories. Two incidents of the same adversarial class
  are labelled differently. Fix: D2 and D3 buckets name the
  category.
- **No severity history.** The incident's severity is a single
  value in the record; the postmortem (exercise-04) cannot
  reconstruct the response timeline. Fix: §2.7 severity-changed
  event + exercise-04 timeline embedding.
- **Propagation inflates member logs.** A joint incident
  originates in `platform-features`; every member team's
  incident log shows the joint severity, inflating their
  quarterly incident count. Fix: §2.6 member-local severity
  recording with `joint = true` flag.
- **Dependency-originating incidents auto-promoted.** Every
  upstream outage pages every downstream team at the same
  severity. Fix: §2.6 "propagated only if dependent SLO is in
  burn" rule.
- **Co-severities collapsed.** A legal co-severity is treated
  as part of the operational severity, inflating operational
  response obligations. Fix: §2.9 co-severities named
  separately.
- **No conformance ladder.** Every incident is classified ad-
  hoc; the matrix's own adoption cannot be audited. Fix: §2.10
  `L0 / L1 / L2`.
- **Determination rule not versioned.** A matrix revision
  silently reclassifies historical incidents. Fix: §2.10 `L2`
  requires the determination-rule version on the incident
  record.
- **Mitigation target treated as SLA.** Missing the §2.5
  mitigation target promotes severity, causing the on-call to
  conceal delays. Fix: §2.5 explicitly states target is an
  expectation, not a promotion trigger.
- **Blast radius as a free-text field.** D4 is not bucketed; the
  matrix cannot compute the weighted score. Fix: §2.3 enforces
  the four buckets on D4.
- **Classification done after mitigation.** The IC files the
  severity vector only in the postmortem, not at `classified`
  time. The matrix cannot drive real-time response. Fix: §2.7
  `classified` event is the second timeline event (after
  `paged`).

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Supplies the D2 (`model-behaviour harm`) harmful-
  output categorisation vocabulary and the D3 (`data
  integrity`) training-data categorisation vocabulary (data-
  poisoning, training-set contamination, label-leakage).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. The complementary
  adversarial-technique vocabulary for D2 (`model-behaviour
  harm`); prompt-injection and model-inversion techniques in
  §2.8 scenario E use ATLAS category names.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The MANAGE function supplies the
  severity-driven response-prioritisation binding; MEASURE
  supplies the SLO-input binding; GOVERN supplies the
  conformance and reviewer-signoff bindings in §2.10.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- [4] mod-406 exercise-02 — LLM-as-Judge Org Policy. The
  `safety`-family SLI measurement vehicle in exercise-01 is the
  mod-406 exercise-02 judge; D2's `harmful-output confirmed` /
  `harmful-output suspected` buckets are read against this
  judge's output.
  `modules/mod-406-cross-team-eval-and-experimentation/exercise-02-llm-as-judge-org-policy/SOLUTION.md`
- Related: exercise-01 (ML SLI / SLO standard catalogue) — the
  matrix's `user impact` dimension and `dependency blast
  radius` dimension consume exercise-01's burn-rate and dual-
  routing outputs.
- Related: exercise-03 (multi-team incident command drill) —
  the drill tests the matrix: does the on-call rotation reach
  the correct severity vector within the time budget?
- Related: exercise-04 (portfolio postmortem template) — the
  postmortem embeds the severity history and the determination-
  rule version.
- Learning file:
  `lessons/mod-408-portfolio-reliability-and-incident-command/exercises/exercise-02-ml-incident-severity-matrix.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
