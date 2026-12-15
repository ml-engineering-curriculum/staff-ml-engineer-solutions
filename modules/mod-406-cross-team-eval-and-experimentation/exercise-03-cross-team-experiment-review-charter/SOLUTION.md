# Exercise 03 — Cross-Team Experiment Review Charter (Solution)

Reference solution for
`lessons/mod-406-cross-team-eval-and-experimentation/exercises/exercise-03-cross-team-experiment-review-charter.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **charter for a cross-
team experiment review board** — the standing body that reviews
online A/B (and multi-arm / holdout / switchback) experiments
before they run and after they land. The charter is the
governance artefact that gives the review board its scope, its
intake rules, its decision rights, its appeal path, and its
retrospective obligations. Without it, cross-team experiments
either go through nothing (teams ship on gut and later litigate
regressions) or through *everything* (every change pulled through
a bureaucratic queue and the review becomes theatre).

The reference answer does three things:

- Fixes a **charter skeleton** (ten sections + a decision log +
  a quarterly health report) that names *what* experiments get
  reviewed, *who* reviews them, *when* in the lifecycle, and
  *what* the review produces.
- Walks a **worked instantiation** for a synthesised mid-scale
  SaaS ML org (`MidscaleSaaS`, same scaffold as exercises 01–02
  and mod-405), including the first-year scope, the seat
  composition, the triage rubric, and three worked example
  reviews drawn from the three task families in exercise-01.
- Supplies a **rubric and conformance checklist** a staff peer
  can score in 30 minutes, with named red flags that force
  rejection.

> The charter's success criterion is throughput. A review board
> that is correct but slow is a review board that teams route
> around. The charter trades rigour for scope (not for depth) —
> small, low-risk experiments get a lightweight path; large, cross-
> team, user-affecting experiments get the full review; safety-
> critical ones get a super-review. Named tiers; stable SLAs.

This solution is bound to the paired exercises in this module:

- Reads against exercise-01 Section 8 (go/no-go gate) — the
  charter is the body that interprets a `needs-review` verdict
  and the admission gate for experiments requiring online
  rollout.
- Reads against exercise-02 Section 9 (reporting) — the pre-
  launch checklist requires the eval report JSON `judge` block
  when LLM-as-judge was used, with the audits populated.
- Reads against exercise-04 (experimentation-platform consumer
  contract) — the charter's intake tooling and metric
  availability are producer commitments in that contract.
- Cross-references mod-408 (incident command) — experiments
  whose launch causes a reliability incident feed back into the
  charter's post-launch retrospective obligations.
- Cross-references mod-409 (responsible AI at portfolio scope)
  — safety-tier experiments pull the responsible-AI team's chair
  into the review.

---

## 2. Worked answer — the charter document

### 2.1 Vocabulary (pin at the top of the charter)

- **Experiment.** A pre-registered change to a model, prompt,
  retrieval pipeline, ranker, or system heuristic that routes
  some fraction of real user traffic to the change and some to
  a holdout, with a pre-declared success criterion. A
  configuration tweak that routes 100 % and compares before/
  after is *not* an experiment under this charter; it's a
  rollout.
- **OEC (overall evaluation criterion).** The single, pre-
  registered, numeric criterion the experiment is judged on. A
  weighted combination of metrics is allowed; the weights are
  pre-registered.
- **Guardrail metric.** A pre-registered metric whose regression
  blocks promotion even when the OEC improves. Mandatory; see
  §2.6.
- **Tier.** One of `T0` / `T1` / `T2` / `T3`, assigned at
  intake (§2.4) and binding the review path and SLA.
- **Pre-launch review.** The intake review that decides whether
  an experiment is cleared to run as designed.
- **Post-launch review.** The decision review that reads the
  experiment's results and decides promote / iterate / rollback.
- **Retrospective.** The named-cause review after an experiment
  whose outcome was substantially different from pre-
  registration, or whose rollout had an incident. Separate from
  post-launch review.
- **NEGOTIATE.** As in exercises 01–02; a clause the author
  wants but has not socialised with counter-parties
  (experimentation platform team, product leadership,
  responsible AI, legal, SRE). Legitimate in a draft; blocks
  publication.

### 2.2 Charter skeleton (ten sections)

0. **Scope and non-goals.** What this charter reviews (cross-
   team online experiments touching ML-powered surfaces) and
   what it does not (production incidents — mod-408; feature
   flags without a measurement — product governance;
   statistical-methodology deep-dive — the eval-harness
   standard, exercise-01).
1. **Vocabulary.** §2.1, restated.
2. **Review board composition.** Seats, nominators, term lengths,
   quorum, chair.
3. **Tiering rubric.** The `T0`/`T1`/`T2`/`T3` decision table
   and the attributes it reads at intake.
4. **Pre-launch intake.** What an experiment design doc must
   carry per tier; SLA to first review; pass/fail/needs-rework
   decisions.
5. **OEC and guardrail requirements.** Per tier.
6. **Online-experiment execution requirements.** Statistical
   discipline, duration floor, early-stopping policy, novelty-
   and seasonality-controls, heterogeneous-treatment-effect
   expectations.
7. **Post-launch review.** When required, what it reads, what
   it decides, the decision log.
8. **Retrospective triggers.** When a retrospective is required;
   what it produces; the incident-command handshake (mod-408).
9. **Appeals and escalation.** How a team disputes a review
   decision; the staircase; dead-man's-switch rule.
10. **Governance.** Charter owner, amendment, quarterly health
    report, non-conformance consequences, dissent register.

### 2.3 Section 2 — Review board composition

**Seats (named roles, not named humans).** The board sits with
nine seats; six are required at quorum.

| Seat | Nominated by | Term | Quorum role |
|---|---|---|---|
| Chair (Staff+ ML engineer, non-product-aligned) | ML-org director | 6 months, renewable once | required |
| Deputy chair (Staff ML engineer from a different team than the chair) | ML-org director | 6 months, renewable once | required |
| Experimentation-platform tech lead | platform director | standing | required |
| Responsible-AI team representative | RAI director | standing | required |
| Data-science representative (statistical methodology) | DS director | standing | required |
| Product representative (rotating, two product orgs represented) | product directors | 3 months rotating | required for `T2`/`T3` |
| SRE / reliability representative | SRE director | standing | required for `T2`/`T3` |
| Rotating team seat (2 seats, rotating across adopting teams) | by lottery quarterly | 3 months | non-voting advisory at `T1`; voting at `T2`/`T3` |
| Legal / privacy (standing invite) | legal director | ad hoc | required for `T3` |

**Chair's role.** The chair is accountable for the board's
throughput and the decision log quality. The chair does **not**
have the deciding vote on the technical merits; the chair has the
agenda vote (what the board reviews this week) and the escalation
vote (when to kick a tie to §2.11 appeals).

**Quorum.** Six of nine for `T1` reviews. `T2` adds product +
SRE as required (eight seats). `T3` adds legal + the full
rotating team seats as voting (nine seats). Below quorum, the
review does not happen; experiments wait, or are downgraded to
an asynchronous written review at the chair's discretion.

**Conflicts of interest.** A board member whose team is the
experiment owner recuses from the voting round for that
experiment. The recused member may present, answer questions,
and sit for the discussion.

### 2.4 Section 3 — Tiering rubric

Every experiment is tiered at intake. The rubric reads three
attributes and produces a tier. Tiers are mutually exclusive.

**Attributes.**

| Attribute | Levels |
|---|---|
| **A1. Blast radius** | A1a: < 5 % of a product's traffic, single team's surface. A1b: 5–50 % of a product's traffic or crosses a second team's surface. A1c: > 50 % of a product's traffic or crosses ≥ 3 teams' surfaces or affects a regulated surface. |
| **A2. User-visible risk** | A2a: no user-visible behavioural change outside the ML surface (e.g. latency-neutral candidate re-ranking). A2b: user-visible behavioural change (ranking, generation content, recommendations). A2c: safety-critical, regulatory, or trust-and-safety surface (fraud, content moderation, medical/legal/hiring, child safety). |
| **A3. Statistical sophistication** | A3a: standard A/B on stationary traffic. A3b: switchback, interleaving, multi-arm, or heavy-interference (marketplace, two-sided). A3c: structural change to the experimentation platform itself (new randomisation unit, new stat method, new metric). |

**Tiering decision table.**

| Blast radius | User-visible risk | Statistical sophistication | Tier |
|---|---|---|---|
| A1a | A2a | A3a | `T0` lightweight |
| A1a | A2b | A3a | `T1` standard |
| A1b | A2a/A2b | A3a | `T1` standard |
| A1a/A1b | A2a/A2b | A3b | `T2` elevated |
| A1c | any | any | `T2` elevated at minimum |
| any | A2c | any | `T3` safety-critical |
| any | any | A3c | `T3` platform-structural |

**Tier semantics.**

- **`T0` lightweight.** Self-serve. Asynchronous written review
  by the chair (or chair's delegate). 1 business-day SLA. Pass /
  needs-rework, no full-board meeting.
- **`T1` standard.** Full-board pre-launch; 1-week SLA from
  intake to first review. Post-launch review mandatory. The
  common path.
- **`T2` elevated.** Full-board pre-launch; mandatory statistical
  methodology sign-off; 2-week SLA. Post-launch review + a
  mandatory interim-check at 1/3 of planned duration.
- **`T3` safety-critical / platform-structural.** Full-board
  with legal + responsible-AI + SRE + product; 2-week SLA; pre-
  launch adversarial review; post-launch review + mandatory
  retrospective regardless of outcome.

Mis-tiering (self-reported `T1` on an experiment that should
have been `T3`) is a dissent-register entry and the next
quarterly health report action item.

### 2.5 Section 4 — Pre-launch intake

Every experiment is intake-registered. The intake template is
the single source of truth for the review and for the post-
launch decision. Required fields per tier:

| Field | `T0` | `T1` | `T2` | `T3` |
|---|:-:|:-:|:-:|:-:|
| Owner (team + named human) | ✓ | ✓ | ✓ | ✓ |
| Business hypothesis (one paragraph) | ✓ | ✓ | ✓ | ✓ |
| Surface and treatment arms | ✓ | ✓ | ✓ | ✓ |
| Randomisation unit (user, session, device, etc.) | ✓ | ✓ | ✓ | ✓ |
| Allocation (traffic %, ramp plan) | ✓ | ✓ | ✓ | ✓ |
| Duration floor + duration cap | ✓ | ✓ | ✓ | ✓ |
| OEC (pre-registered) |   | ✓ | ✓ | ✓ |
| Guardrail metrics (≥ 2, pre-registered) |   | ✓ | ✓ | ✓ |
| Power analysis (MDE, α, β) |   | ✓ | ✓ | ✓ |
| Offline eval report pointer (exercise-01 `L1` or above) |   | ✓ | ✓ | ✓ |
| LLM-as-judge audits (if applicable — exercise-02 fields) |   | ✓ | ✓ | ✓ |
| Known interference / interaction with other running experiments |   | ✓ | ✓ | ✓ |
| Heterogeneous-treatment-effect plan (planned slices) |   |   | ✓ | ✓ |
| Novelty-effect mitigation plan |   | ✓ | ✓ | ✓ |
| Seasonality / calendar hazards |   |   | ✓ | ✓ |
| Rollback plan (pre-agreed triggers + rollback SLA) |   | ✓ | ✓ | ✓ |
| Fairness / subgroup impact assessment |   |   | ✓ | ✓ |
| Legal / privacy sign-off |   |   |   | ✓ |
| Adversarial review (pre-launch red team) |   |   |   | ✓ |

**SLAs.**

- `T0`: 1 business day from intake to disposition.
- `T1`: 1 week from intake to first full-board review.
- `T2`: 2 weeks from intake to first full-board review.
- `T3`: 2 weeks from intake; additionally, legal sign-off and
  adversarial review must precede the full-board meeting.

**Dispositions.** `cleared-to-run` / `needs-rework` /
`downgraded-tier` / `upgraded-tier` / `rejected`. Each
disposition writes a one-paragraph reason in the decision log.
`rejected` is reserved for designs the board cannot approve
under any amendment (rare); `needs-rework` is the usual
blocker.

**NEGOTIATE on the SLAs.** The specific day counts are the
chair's starting proposal; teams may push back and the quarterly
health report tracks SLA attainment vs. complaint volume.

### 2.6 Section 5 — OEC and guardrail requirements

**OEC.**

- Pre-registered in the intake template at the specific metric
  level. A weighted combination is allowed; the weights are
  numeric and recorded.
- Must be measurable from the experimentation platform's existing
  metric catalogue (exercise-04 producer commitment) or be
  introduced as a new metric with a metric card (exercise-01
  §2.5) before the experiment launches.
- The OEC is the single scalar the promote / iterate / rollback
  decision is tied to at post-launch review.

**Guardrail metrics.**

Mandatory minimum set per tier:

| Guardrail family | `T0` | `T1` | `T2` | `T3` |
|---|:-:|:-:|:-:|:-:|
| Reliability (error rate, p99 latency) | ✓ | ✓ | ✓ | ✓ |
| User-engagement health (session success, long-term retention proxy) |   | ✓ | ✓ | ✓ |
| Abuse / policy violation rate |   | ✓ | ✓ | ✓ |
| Fairness subgroup parity (per protected class where applicable) |   |   | ✓ | ✓ |
| Safety / content-policy specific (topic-specific hallucination, PII leakage, etc.) |   |   |   | ✓ |
| Trust-and-safety signal panel (user reports, review-queue volume) |   |   |   | ✓ |

**Guardrail regression rule.** A guardrail regressing with
statistical significance at the pre-registered threshold blocks
promotion even if the OEC improves. A guardrail regressing non-
significantly but directionally is not a hard block; it is a
discussion item in post-launch review and may trigger an interim
check (`T2`) or an immediate retrospective (`T3`).

**Ratio / difference reporting.** Both the lift (relative) and
the difference (absolute) in every pre-registered metric are
reported. Relative-only reporting is the single most common
cosmetic-improvement failure the board sees.

### 2.7 Section 6 — Online-experiment execution requirements

Named discipline items the review board will not relax:

- **Pre-registration.** The intake template is frozen at
  clearance; changes mid-experiment require a formal amendment
  review (24-hour SLA for `T0`/`T1`, 48 hours for `T2`/`T3`).
- **Duration floor.** `T1`+ experiments have a minimum duration
  of **at least one business-cycle unit** (typically one full
  week for consumer products, longer for low-volume surfaces).
  This is the novelty-effect and day-of-week-seasonality
  minimum. Named exceptions require §2.11 governance sign-off.
- **Early stopping.** Peeking is forbidden unless the pre-
  registered design uses a named sequential procedure (group
  sequential, mSPRT, always-valid confidence intervals, etc.)
  with explicitly-controlled α. Otherwise the experiment runs
  to the pre-registered duration.
- **Novelty-effect reporting.** `T1`+ reports the OEC over
  week 1 vs week 2+ separately; a week-1 win that fades by
  week 2 is noted in the decision log.
- **Interference / interaction controls.** For marketplace or
  two-sided surfaces, switchback or cluster randomisation is
  required at `T2`; interleaving / inter-experiment interaction
  is reported.
- **Heterogeneous-treatment-effect (HTE) reporting.** `T2`+
  reports the OEC and guardrails on ≥ 3 pre-registered slices;
  silent HTE discovery post-hoc is a decision-log item but not
  a promotion criterion.
- **Sample-ratio-mismatch (SRM) check.** Every experiment with
  randomisation runs an SRM check; an SRM failure is an
  automatic hold (rollback or re-ramp) and a retrospective
  trigger.
- **Metric correlation drift check.** For long-running
  experiments (> 4 weeks), a metric-correlation drift check
  (does the relation between OEC and guardrails remain as
  expected?) is reported.

### 2.8 Section 7 — Post-launch review

**Trigger.** Every `T1`+ experiment gets a post-launch review.
The post-launch review is calendared at intake; the report is
circulated 48 hours before the review meeting.

**Report shape.** The post-launch report is a one-page JSON +
accompanying Markdown narrative. JSON header:

```json
{
  "experiment_id": "<ulid>",
  "tier": "T1 | T2 | T3",
  "duration_days": 14,
  "allocation_pct": 20,
  "oec": {
    "name": "<metric_id>",
    "value": 0.012,
    "ci_lower": 0.004,
    "ci_upper": 0.020,
    "ci_method": "bootstrap_n=1000_two_sided_95",
    "significance": { "method": "cuped+bootstrap", "p_value": 0.01 }
  },
  "guardrails": [
    { "name": "<id>", "delta": -0.003, "ci_lower": -0.009, "ci_upper": 0.003, "verdict": "no-regress" },
    { "name": "<id>", "delta":  0.002, "ci_lower": -0.001, "ci_upper": 0.005, "verdict": "no-regress" }
  ],
  "slices": [
    { "name": "<slice>", "oec_delta": 0.015, "ci_lower": 0.005, "ci_upper": 0.025 }
  ],
  "srm_p_value": 0.42,
  "duration_rule_passed": true,
  "novelty_effect_report": {
    "oec_week1": 0.018,
    "oec_week2plus": 0.010,
    "diverged": false
  },
  "decision_recommendation": "promote | iterate | rollback",
  "signatures": [{"role":"owner","name":"<human>","date":"<iso-8601>"}]
}
```

**Board decision.** `promote` / `iterate` / `rollback` /
`escalate-to-T3`. The decision is recorded in the decision log
with the vote, the dissenting statements (if any), and the
chair's one-paragraph decision memo.

**Decision log.** The decision log is a public (internal)
append-only register. Every disposition and every post-launch
decision writes one entry. The log is the evidentiary trail the
quarterly health report (§2.11) summarises.

### 2.9 Section 8 — Retrospective triggers

A retrospective is distinct from a post-launch review. It is
required when:

- The experiment caused a reliability incident at SEV-2 or above
  per mod-408's SEV scale. (The retrospective is folded into the
  mod-408 post-incident review; this charter is a reader of
  that review and acts on its action items.)
- The OEC's pre-registered confidence interval excluded the
  observed result (i.e. the power analysis was substantially
  wrong). Named mis-calibration cause.
- A guardrail regressed significantly despite the pre-launch
  review clearing it. Named escape cause.
- SRM failed mid-experiment. Named instrumentation / integrity
  cause.
- A `T3` experiment regardless of outcome. Standing requirement.
- The post-launch decision was overturned by the appeals
  staircase (§2.11). Named governance-divergence cause.

**Retrospective shape.** One-page facts; one-page analysis;
action items with owners. The responsible-AI team owns the
publication cadence; retrospectives older than 90 days with
open action items are escalated in the quarterly health report.

### 2.10 Section 9 — Appeals and escalation

An experiment owner who disputes a review decision follows the
staircase:

| Step | Who | Trigger |
|---|---|---|
| 1 | Board chair | Owner files an appeal with new evidence or a specific interpretive dispute. Chair decides: re-open at next meeting, uphold, or kick to Step 2. |
| 2 | ML-org director + experimentation-platform director | Chair-level disagreement, or appeal involves a resourcing question. |
| 3 | VP of engineering (or equivalent) | Director-level deadlock, or appeal involves a policy question affecting multiple orgs. |
| 4 | Executive sponsor | Rare; reserved for contract-breaking or legally-relevant decisions. |

**Dead-man's-switch rule.** Any appeal unresolved at Step 1
for > 10 business days auto-escalates to Step 2; at Step 2
for > 15 business days, to Step 3. The purpose is to protect
small-team experiments from being parked indefinitely in
review.

### 2.11 Section 10 — Governance

- **Charter owner.** The charter is owned jointly by the chair
  and the experimentation-platform tech lead. Role-level
  ownership; humans rotate.
- **Amendment process.** SemVer the charter. Amendments are
  RFC'd and reviewed at a quarterly amendment window (unless
  an incident forces an emergency amendment).
- **Quarterly health report.** A one-page report published by
  the chair every quarter: experiments reviewed per tier, SLA
  attainment per tier, post-launch decisions summarised,
  retrospectives open vs closed, dissent-register highlights,
  amendment proposals for next quarter. Health report is the
  charter's teeth.
- **Non-conformance consequences.** Launching a `T1`+ experiment
  without pre-launch clearance is a dissent-register entry and
  the launching team's next experiment is auto-promoted one
  tier. Repeat offences escalate to the ML-org director.
- **Dissent register.** Any board member may dissent from a
  cleared disposition or a post-launch decision; dissents are
  recorded in the decision log and surface in the quarterly
  health report.

### 2.12 Worked instantiation — three tier-worked reviews at `MidscaleSaaS`

> The organisation profile, experiment names, and numbers below
> are a scaffolded example consistent with exercises 01–02 and
> mod-405. They are **not** case-study facts.

**Example R1 — `T1` standard: search ranker re-ranking feature.**

- Owner: search team. Business hypothesis: a candidate-set re-
  ranker using query-intent embeddings improves nDCG@10 at the
  cost of a modest latency bump.
- Blast radius A1b (crosses the search surface; interacts with
  the home-feed catalog ranker via shared feature-view in
  Feast). User-visible risk A2b. Statistical sophistication
  A3a.
- Tier: `T1`. Full-board pre-launch; 1-week SLA.
- Pre-launch checklist: intake template complete, power
  analysis MDE 0.8 % nDCG with α 0.05 β 0.2 duration floor 14
  days, OEC = nDCG@10, guardrails = latency p99 (≤ +15 ms),
  policy-violation rate (≤ parity), fairness per-query-type
  slice. Offline eval report exercise-01 Model B (ranker,
  `L1`); no LLM-as-judge; no legal sign-off needed.
- Disposition: `cleared-to-run` with one amendment — add
  per-query-type slice reporting at post-launch (the review
  surfaced that catalog-queries and informational queries have
  different latency sensitivities).
- Post-launch: OEC +0.6 % nDCG (CI 0.3–0.9, p=0.01); latency p99
  +11 ms; policy-violation parity; per-query-type slice shows
  +1.1 % nDCG on informational and -0.1 % on catalog (not
  significant). Decision: `promote`.

**Example R2 — `T2` elevated: home-feed switchback with
market-side interference.**

- Owner: home-feed team + marketplace creators guild
  representative. Business hypothesis: a new candidate-
  generation model increases dwell time but may cannibalise
  creator-side supply if it concentrates viewers on the top
  5 % of creators.
- Blast radius A1c (> 50 % traffic). User-visible risk A2b.
  Statistical sophistication A3b (switchback with interference).
- Tier: `T2`. Full-board pre-launch with methodology sign-off;
  2-week SLA; interim-check at 1/3 of duration.
- Pre-launch checklist: intake complete, switchback randomisation
  at 4-hour cadence (cluster-level), OEC = net dwell time per
  session, guardrails = creator-side gini-concentration index
  (pre-registered ceiling), policy-violation rate, p99 latency.
  HTE plan: ≥ 3 slices including new-user vs returning-user
  vs top-10 %-creator-follower cohorts. Novelty-effect
  mitigation: week-1 excluded from headline analysis.
- Disposition: `cleared-to-run`, `needs-rework` on the first
  pass because the guardrail for creator-side concentration
  did not have a pre-registered ceiling; team returned with a
  numeric ceiling and sampling plan.
- Interim-check at 1/3 duration: OEC trending +0.4 %, no
  significant guardrail regression, SRM check p=0.21.
- Post-launch: OEC +0.5 % (CI 0.1–0.9, p=0.03); concentration
  index rose but within ceiling; new-user slice showed +1.2 %
  dwell vs returning -0.1 % (not significant). Decision:
  `promote`.

**Example R3 — `T3` safety-critical: support-triage assistant
hallucination-guardrail revision.**

- Owner: support-triage team + responsible-AI co-owner.
  Business hypothesis: a revised system-prompt-plus-retrieval-
  policy reduces hallucination rate on billing-adjacent
  queries without reducing task completion.
- Blast radius A1b. User-visible risk A2c (trust-and-safety
  surface; billing-adjacent misinformation is a Section-7-of-
  exercise-01 security concern). Statistical sophistication
  A3a.
- Tier: `T3`. Full-board with legal, responsible-AI, product,
  SRE; 2-week SLA; adversarial pre-launch review.
- Pre-launch checklist: intake complete, online OEC =
  task-completion rate measured on the 5 % treatment vs 95 %
  control arms of randomised live support traffic (pre-
  registered duration floor, SRM check), guardrails =
  live-traffic hallucination rate flagged by the runtime
  grounding-check, policy-violation rate, and PII-leakage canary
  count — all computed as treatment-vs-control contrasts on the
  randomised arms with pre-registered ceilings. Readiness gates
  (not the online OEC/guardrails themselves): offline eval
  exercise-01 Model C `L1` with exercise-02 judge card v1.0.0,
  non-regression on the fixed factuality holdout, and an
  adversarial pre-launch red team (50 injection prompts;
  injection-resistance 0.94, above §2.8 threshold).
- Disposition: `cleared-to-run` at 5 % traffic with a 48-hour
  manual hold before ramp above 5 %, legal sign-off on the
  data-retention path for the scripted-scenario logs.
- Post-launch: online OEC +2.1 % task completion on the 5 %
  treatment vs control (CI 1.0–3.2, p=0.01); live-traffic
  hallucination-flag rate -3.4 % treatment vs control (CI -4.8
  to -2.0); policy-violation parity on-arm; PII-leakage 0 vs 0.
  Offline deltas (readiness-check context only, not the
  promotion basis): factuality-holdout hallucination -3.1 %,
  scripted-scenario completion +1.8 %. Decision: `promote`. Retrospective mandatory per §2.9 (`T3`
  standing requirement): produced one action item (tighten the
  factuality holdout to cover the newly-named billing policy
  revision class).

---

## Implementation

The reference artefact is a **ten-section cross-team experiment
review charter**, not code. The step-by-step execution for a
learner is:

1. Pin the vocabulary (§2.1) at the top of the charter —
   `experiment`, `OEC`, `guardrail metric`, `tier`, `pre-launch`,
   `post-launch`, `retrospective` — so reviewers agree on terms
   before the first intake.
2. Write Section 0 with scope and named non-goals (production
   incidents go to mod-408; feature flags without a measurement
   go to product governance; statistical-methodology deep-dives
   go back to the exercise-01 standard).
3. Fill Section 2 (§2.3) — the board's nine seats with their
   nominators, term lengths, quorum roles, and the chair's
   agenda / escalation vote.
4. Fill Section 3 (§2.4) — the `T0` / `T1` / `T2` / `T3`
   tiering rubric with the attributes read at intake (blast
   radius, model class, risk surface).
5. Fill Section 4 (§2.5) — the pre-launch intake template per
   tier, the SLA to first review, and the pass / fail / needs-
   rework decision shapes.
6. Fill Section 5 (§2.6) — the OEC and guardrail requirements
   per tier, including the primary / secondary / guardrail
   hand-off from the exercise-01 standard.
7. Fill Section 6 (§2.7) — online-experiment execution
   requirements: pre-registered duration floor, early-stopping
   policy, novelty and seasonality controls, heterogeneous-
   treatment-effect expectations.
8. Fill Section 7 (§2.8) — when a post-launch review is
   required, what it reads (the eval report, the online
   results), what it decides (promote / iterate / rollback), and
   the decision log shape.
9. Fill Section 8 (§2.9) — retrospective triggers (outcome
   substantially differs from pre-registration; rollout incident;
   guardrail breach), the retrospective template, and the
   mod-408 incident-command handshake.
10. Fill Section 9 (§2.10) — the appeals staircase with the
    dead-man's-switch auto-escalation so small-team experiments
    cannot be parked indefinitely.
11. Fill Section 10 (§2.11) — joint ownership (chair plus
    experimentation-platform tech lead), SemVer amendment, the
    quarterly health report, non-conformance consequences, and
    the dissent register.
12. Append the §2.12 worked instantiation of three tier-worked
    reviews (`T1` ranker tweak, `T2` generative-assistant launch,
    `T3` regulated-surface classifier) so the charter visibly
    exercises the tiers.
13. Validate against §3 and score against §4 before circulating;
    cross-reference exercise-01 Section 8 (go/no-go gate),
    exercise-02 Section 9 (reporting block), and exercise-04
    (platform producer commitments).

The output artefact is a Markdown charter document (eight to
twelve pages) with the tier rubric, seat table, and decision-log
template inline. No runtime code is produced by this exercise;
the intake tooling and randomisation substrate the charter
consumes are the platform team's deliverable (exercise-04).

---

## 3. Validation steps

A finished cross-team experiment review charter passes all of
these checks before publication:

- [ ] Scope and non-goals section names what is in and ≥ 3 what
      is out (notably: incidents, feature flags without a
      measurement, statistical-methodology deep-dive).
- [ ] Vocabulary section defines experiment, OEC, guardrail
      metric, tier, pre-launch review, post-launch review,
      retrospective.
- [ ] Review board composition names 7+ seats, their nominators,
      their term lengths, and the quorum rule.
- [ ] Tiering rubric uses three attributes (blast radius, user-
      visible risk, statistical sophistication) and produces
      exactly four tiers.
- [ ] Pre-launch intake template has the ≥ 15 fields enumerated
      in §2.5 with per-tier applicability.
- [ ] SLAs per tier are numeric and stated.
- [ ] OEC and guardrail section names the guardrail families
      per tier and the significance-regression rule.
- [ ] Execution section names pre-registration, duration floor,
      early-stopping policy, novelty-effect reporting, SRM
      check.
- [ ] Post-launch review section defines the JSON report shape
      and the four possible decisions.
- [ ] Retrospective triggers section enumerates ≥ 5 named
      triggers and names the mod-408 handshake.
- [ ] Appeals section has a staircase and a dead-man's-switch.
- [ ] Governance section names owner, amendment, quarterly
      health report, non-conformance consequence, dissent
      register.
- [ ] Every `NEGOTIATE` is listed in a NEGOTIATE register with
      a named owner and resolution date.
- [ ] At least three worked example reviews (one per tier from
      `T1`/`T2`/`T3`) live in an appendix.

**Reviewer check — ask the author three cold questions:**

- *"A team wants to ship a 10 %-traffic experiment on the home
  feed ranker in the next three days. Walk me through the
  shortest honest path that doesn't violate the charter."*
  (Answer: self-tier `T1`, file intake today, book into next
  board slot within 1 week, acknowledge the duration floor
  means the earliest launch is still a week from today unless
  the chair clears asynchronously under the `T0` provision —
  which this experiment is not eligible for. Tests whether the
  charter's throughput promise is honest.)
- *"A guardrail regresses non-significantly in a `T2`
  experiment. The OEC improves significantly. What happens?"*
  (Answer: `iterate` is the default decision; the board
  discusses whether the directional guardrail motion warrants
  an interim-check. Tests Section 5's non-significant-guardrail
  rule.)
- *"A team runs a `T1` experiment without filing intake. What
  does the charter do?"* (Answer: dissent-register entry; next
  experiment auto-promoted one tier; repeat offences to ML-org
  director. Tests Section 10's non-conformance teeth.)

If any question requires the author to re-derive from first
principles, the charter is under-specified somewhere.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing charter is ≥ 2 on every row
and ≥ 18 total out of 27.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 3 non-goals | plus pointer to mod-408 and exercise-01/02/04 for hand-offs |
| **Board composition** | roles only | roles + nominators | roles + nominators + term + quorum | plus conflict-of-interest and chair-role specifics |
| **Tiering rubric** | one tier | two tiers | four tiers from three attributes | plus mis-tiering remediation path |
| **Pre-launch intake** | partial | per-tier fields partial | full per-tier field matrix | plus per-tier SLA with quarterly attainment tracking |
| **OEC and guardrails** | OEC only | OEC + guardrail list | OEC + guardrail families per tier + regression rule | plus relative/absolute reporting rule |
| **Execution requirements** | duration only | duration + pre-registration | pre-registration + duration + early-stopping + SRM + novelty | plus HTE and interference / switchback for `T2` |
| **Post-launch review** | prose | JSON block | JSON block + decisions + decision log | plus dissent recording |
| **Retrospective triggers** | absent | ≤ 2 triggers | ≥ 5 triggers with mod-408 handshake | plus named cause taxonomy |
| **Governance** | roles only | roles + amendment | roles + amendment + quarterly health + non-conformance | plus dead-man's-switch in appeals |

Reviewer heuristics — reject on sight if:

- The tiering rubric produces fewer than four tiers (there is
  no `T0` lightweight path → review becomes theatre for small
  changes; there is no `T3` safety-critical path → trust-and-
  safety changes get waved through with the standard rigour).
- "Guardrail metrics are recommended" rather than required.
- Early-stopping policy is "use judgement".
- Duration floor is absent.
- Post-launch JSON block is absent (decisions logged in prose
  only).
- Non-conformance has no consequence.
- Appeal path has no SLA (appeals get parked indefinitely).
- Retrospective trigger list omits SRM failure (the single
  most-common escape).

---

## 5. Common mistakes

- **One-tier charter.** Every experiment gets the same review.
  Big-team experiments get enough rigour, small-team
  experiments route around the charter. Fix: four tiers with
  distinct SLAs and distinct intake templates.
- **No OEC pre-registration.** The owner reports the metric
  that went up. Fix: §2.6's pre-registration is a hard
  requirement; amendments are formal.
- **No guardrails.** The OEC dominates the decision; downstream
  regressions ship. Fix: ≥ 2 pre-registered guardrails at
  `T1`+; guardrail families per tier.
- **"Early stopping if the result is clear."** Peeking at
  random walk; false positives balloon. Fix: §2.7 forbids
  peeking unless the design uses a named sequential procedure.
- **No duration floor.** Novelty effects dominate the week-1
  result. Fix: ≥ one business-cycle unit as the floor;
  reported week-1 vs week-2+.
- **No SRM check.** Randomisation bugs ship because no one
  looked. Fix: every experiment runs SRM; SRM failure is a
  hold trigger.
- **"Interference is a `T2` problem."** Marketplace
  interactions are often interference problems disguised as
  user-engagement experiments. Fix: §2.7's interference rule
  reads on A1c (large blast radius), not only on A3b.
- **Post-launch review optional.** The board approves at intake
  and never looks again. Fix: calendared at intake; required
  at `T1`+.
- **Retrospective triggers absent.** Big misses become
  folklore; action items never ship. Fix: §2.9's trigger list +
  mod-408 handshake + 90-day action-item SLA.
- **Appeal path with no SLA.** Experiment owners whose designs
  are blocked wait indefinitely. Fix: §2.10's dead-man's-switch
  auto-escalates stuck appeals.
- **Dissent register absent.** The board's decisions look
  unanimous when they weren't. Fix: §2.11's register surfaces
  dissent in the quarterly health report.
- **Charter without a chair.** Nobody owns throughput. Fix:
  §2.3's chair role; §2.11's amendment ownership.
- **Numeric SLAs cited without data.** The specific day counts
  are a starting proposal, tracked by the quarterly health
  report. If an author cites "12 days to review `T2`" as if
  benchmarked, they are inventing. Mark as `NEGOTIATE` and
  track.

---

## 6. References

- [1] NIST AI Risk Management Framework (AI RMF 1.0) — official
  standard. The MAP function's requirement that an AI system's
  context, intended use, and risks be documented informs §2.5's
  intake template; the MEASURE function's requirement that
  measurements be pre-planned and auditable informs §2.6
  (pre-registration) and §2.7 (execution discipline); the
  MANAGE function informs §2.9 (retrospective) and §2.11
  (quarterly health report). <https://www.nist.gov/itl/ai-risk-management-framework>
- [2] OWASP Machine Learning Security Top 10 — official project.
  The guardrail families in §2.6 (policy-violation rate, PII
  leakage, safety panel) map to OWASP's output-integrity and
  data-exposure threats. The `T3` adversarial pre-launch review
  defends against ML06 (output-integrity) in production.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [3] MITRE ATLAS — official project. The adversarial pre-
  launch review for `T3` experiments uses ATLAS TTPs as the
  threat vocabulary (Evade ML Model, Poison Training Data,
  LLM Prompt Injection) — specifically, the red-team scripts in
  §2.12 Example R3's pre-launch adversarial review draw from
  ATLAS. <https://atlas.mitre.org/>
- Related: exercise-01 (org-scope eval harness standard) —
  §2.5's intake requires an exercise-01 `L1` offline eval
  report pointer; §2.11's go/no-go gate is the pre-launch
  admission.
- Related: exercise-02 (LLM-as-judge org policy) — §2.5's
  intake pulls the exercise-02 judge audits; the charter's
  pre-launch review reads them.
- Related: exercise-04 (experimentation-platform consumer
  contract) — the platform team's intake tooling, metric
  catalogue, SRM check, and switchback randomisation are
  Section 5 producer commitments.
- Related: mod-408 (portfolio reliability and incident command)
  — §2.9 reads mod-408's SEV scale for the retrospective-trigger
  rule.
- Related: mod-409 (responsible AI at portfolio scope) — the
  responsible-AI seat on the review board (§2.3) and the `T3`
  safety-critical tier (§2.4) pull mod-409's portfolio-scope
  requirements into the review.
- Learning file:
  `lessons/mod-406-cross-team-eval-and-experimentation/exercises/exercise-03-cross-team-experiment-review-charter.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
