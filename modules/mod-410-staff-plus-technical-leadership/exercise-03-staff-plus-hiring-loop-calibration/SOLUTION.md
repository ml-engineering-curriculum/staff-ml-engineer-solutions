# Exercise 03 — Staff-Plus Hiring Loop Calibration (Solution)

Reference solution for
`lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-03-staff-plus-hiring-loop-calibration.md`.

---

## 1. Solution overview

The exercise asks the learner to **calibrate a Staff+ ML
hiring loop** — the interview sequence, rubrics, interviewer
training, and debrief procedure the ML org runs when hiring
Senior / Staff / Senior Staff / Principal ML engineers.
"Calibration" is the operative word: the exercise is not
about writing a new loop, it is about taking an existing
loop, measuring where the loop drifts across interviewers
and panels, and tightening the loop so two independent
panels on the same candidate reach the same decision with
≥ 80 % probability, with blind-spot, bias, and seniority-
mis-levelling failure modes explicitly surfaced.

The reference answer does three things:

- Fixes a **loop structure** — role scoping document,
  interview stations, per-station rubrics with observable
  anchors, interviewer-pairing matrix, debrief procedure,
  calibration-shadow policy, levelling guidance, and a
  calibration review cadence.
- Walks a **worked calibration** on the `MidscaleSaaS`
  scaffold — Staff ML Engineer role — showing the role
  scoping doc, four interview-station rubrics, a sample
  calibration-shadow report, a sample debrief, and a
  quarterly calibration review.
- Supplies a **rubric and reviewer checklist** a hiring
  manager or recruiting partner can use to confirm the
  loop is calibrated, plus a NIST AI RMF [3] GOVERN tie
  — the hiring loop is the organisation's accountability
  substrate for staffing responsible-AI-capable Staff+
  engineers.

> The loop's success criterion is boring. If two independent
> four-interviewer panels run the same candidate on the same
> role on the same day and both panels reach the same final
> decision (hire / no-hire + level) ≥ 80 % of the time, the
> loop is calibrated. If they disagree ≥ 20 % of the time,
> the loop is not calibrated — regardless of how thoughtful
> individual interviewers are.

This solution is bound to the module and its companions:

- **mod-401 Staff ML role scope** supplies the role-and-
  scope framing that bounds what the loop screens for. A
  loop that screens for a role the mod-401 definition does
  not recognise is mis-targeted.
- **mod-410 exercise-04 (coach a senior tech lead)** is the
  downstream of a successful hire: the newly hired Staff+
  engineer onboards into a coaching relationship that
  exercise-04 scaffolds. Role scoping must support the
  coaching surface.
- **mod-409 exercise-01 (risk register)** carries the
  staffing-ramp risk class the loop's hire rate feeds into.
- **mod-410 exercise-01 (roadmap)** carries the staffing
  risk entry that the loop services; a slipping loop
  invalidates the horizon's workstream commitments.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the loop documentation)

- **Loop.** The end-to-end sequence of hiring events for one
  candidate: recruiter screen → hiring-manager screen →
  technical stations → debrief → offer / no-offer decision.
  Not a single interview; not a hiring strategy. A loop is
  what the candidate experiences and what the panel
  decides from.
- **Station.** A single interview module (45–60 min) with a
  fixed purpose, a fixed interviewer pool, and a fixed
  rubric. Not a "fit chat"; not a free-form conversation.
  Each station is the smallest comparable unit.
- **Rubric.** The per-station scoring sheet with observable
  anchors (what a `3` looks like vs a `2` vs a `1`) and
  explicit non-signals (what the interviewer is explicitly
  **not** scoring). Anchors are stated in behaviour and
  artefact terms, not in impressions.
- **Signal.** An observable behaviour or produced artefact
  within a station that the rubric scores. "They thought
  clearly about tradeoffs" is not a signal; "they named
  three options, compared them on cost / risk / time, and
  stated rejection reasoning for two of them" is a signal.
- **Non-signal.** A behaviour or impression the rubric
  explicitly instructs the interviewer **not** to score —
  handedness with a specific whiteboard tool, accent,
  university name, speaking style. The non-signal
  enumeration is the loop's bias-reduction surface.
- **Levelling.** The mapping from aggregate station scores
  to a seniority level (Senior / Staff / Senior Staff /
  Principal). Must be explicit; must not be an interviewer
  gestalt.
- **Calibration shadow.** A trained non-decision-making
  observer who sits in on a station, independently scores
  the rubric, compares to the interviewer's score, and
  surfaces drift. The calibration-shadow policy (§2.6) is
  the loop's self-measurement mechanism.
- **Debrief.** The post-loop meeting at which the panel
  reaches a final decision. Structured — each interviewer
  presents their station's scored rubric against anchors;
  the panel reconciles disagreements; the hiring manager
  makes the final call; the decision reasoning is recorded.
- **Blind spot.** A role dimension that the loop does not
  score (or scores unreliably). Blind spots are enumerated
  on the role scoping doc and either accepted (with a
  reason) or closed (by adding a station or extending a
  rubric).
- **NEGOTIATE.** A rubric anchor or role dimension the
  author wants but has not socialised with the hiring
  manager / recruiting partner / DEI partner. Legitimate
  in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- The loop structure for one role — Staff ML Engineer —
  with explicit extension paths for Senior / Senior Staff /
  Principal.
- Per-station rubrics with observable anchors and
  explicit non-signals.
- Interviewer-pairing matrix (which interviewer runs which
  station; rotation cadence).
- Calibration-shadow policy, debrief procedure, and
  quarterly calibration-review cadence.
- Levelling guidance that maps aggregate scores to level
  outcomes.
- The §2.7 worked calibration report — one quarter's data.

**Non-goals.**

- Sourcing strategy. The loop assumes a candidate has
  arrived at the recruiter screen; where the candidate came
  from is sourcing (owned by recruiting).
- Compensation structure. The loop produces a hire / no-
  hire decision and a level; compensation bands per level
  are owned by compensation.
- Diversity sourcing programmes. The loop's bias-reduction
  surface is at the station / rubric / debrief level;
  sourcing programmes are a different accountability.
- Promotion loops. Hiring loops and promotion loops share
  rubric structure but are governed differently; this
  exercise is about hiring only.
- Final yes / no on a specific candidate. The debrief is a
  procedure; the decision is the hiring manager's. The loop
  calibration is about repeatability of the procedure
  across candidates and panels.

### 2.3 Role scoping doc (the loop's substrate)

A loop cannot be calibrated without a published role scoping
doc. The scoping doc is the single source of truth for what
the role screens for and what the loop does not screen for.

Shape (markdown + YAML header):

```yaml
role_scope_id: <ulid>
role_name: "Staff ML Engineer"
level_range: Staff | Senior Staff                # the primary targets this loop screens for
level_fallbacks: [Senior]                        # levels the loop may fall-back to; see §2.5 levelling
org: <string>                                    # the ML org this role fills
published_at: <iso-8601>
owner:
  name: <string>                                 # hiring manager
reviewers:
  - name: <string>
    role: <string>                               # recruiting partner, DEI partner, Staff+ peer, VP
dimensions:                                      # what the loop screens for
  - name: ml-system-design
    description: <≤ 2 sentences>
    weight: <0.0–1.0>
    primary_station: <station_id>
    secondary_stations: [<station_id>, ...]
  - name: eng-execution
    description: <≤ 2 sentences>
    weight: <0.0–1.0>
    primary_station: <station_id>
  - name: cross-team-leadership
    description: <≤ 2 sentences>
    weight: <0.0–1.0>
    primary_station: <station_id>
  - name: responsible-ai-judgement
    description: <≤ 2 sentences>
    weight: <0.0–1.0>
    primary_station: <station_id>
blind_spots:                                     # explicitly accepted non-screens
  - dimension: <string>
    posture: accepted | mitigated
    reason: <string>
version: <semver>
```

**Rule.** Weights sum to 1.0. A dimension without a
`primary_station` is a blind spot; blind spots must be
enumerated in the `blind_spots` block with a posture.

**Rule.** `responsible-ai-judgement` is a required
dimension for any Staff+ ML role on a surface with user-
facing inference exposure; its station is the one that
exercises NIST AI RMF [3] MAP / MANAGE reasoning on a
scenario. An absent `responsible-ai-judgement` dimension
on such a role is a loop defect, not a scope choice.

**Rule.** The scoping doc is republished on the quarterly
calibration-review cadence (§2.9); SemVer bumps on
dimension or weight changes.

### 2.4 Station structure

The reference loop has four technical stations plus a
hiring-manager screen and a recruiter screen. The technical
stations are the calibrated substrate.

| Station | Primary dimension | Format | Duration |
|---|---|---|---|
| S1 — ML system design | ml-system-design | whiteboard / document | 60 min |
| S2 — Code & debugging | eng-execution | collaborative editor + exec | 60 min |
| S3 — Technical leadership scenario | cross-team-leadership | discussion against a scenario | 45 min |
| S4 — Responsible-AI judgement | responsible-ai-judgement | discussion against a scenario; MAP / MANAGE prompts | 45 min |

**Rule.** Each station has exactly one primary dimension
and at most one secondary dimension. A station scoring
three or more dimensions blurs signal across dimensions
and breaks levelling (§2.5).

**Rule.** S1, S3, S4 are **scenario-driven** — the
interviewer runs the candidate on a prepared scenario; the
scenario is drawn from a published scenario bank
(§2.4.1); no interviewer invents a scenario in the room.
This is the single biggest driver of interviewer-to-
interviewer consistency.

**Rule.** S2 is **task-driven** — a prepared code /
debugging task from a published task bank; no interviewer
invents a task in the room.

**Rule.** Each station's rubric (§2.4.2) is applied by
exactly one interviewer. The calibration shadow (§2.6)
may be present but does not vote.

#### 2.4.1 Scenario / task banks

Scenarios and tasks live in a shared, versioned bank. The
bank is itself calibrated (§2.9); scenarios are retired
when candidate exposure is suspected (any public write-up
exists), when the scenario's discrimination (ratio of
hired-at-level candidates scoring high to unhired scoring
high) drops below a threshold, or when the scenario
exercises a role dimension the role no longer screens for.

Bank contents (per scenario / task):

- `scenario_id` / `task_id`
- `dimensions_exercised`
- `expected_signals` (behaviours that score `3`)
- `partial_signals` (behaviours that score `2`)
- `weak_signals` (behaviours that score `1`)
- `non_signals` (explicitly not scored)
- `retirement_criteria`
- `version`

#### 2.4.2 Rubric shape

Each station's rubric is a scoring sheet, not a prose
summary. One row per sub-dimension; each cell has an
observable anchor.

```yaml
rubric_id: <ulid>
station_id: <string>
scenario_id: <ulid>                              # the scenario this rubric was applied to
candidate_id: <ulid-opaque>
interviewer_id: <ulid>
calibration_shadow_id: <ulid | null>
sub_dimensions:
  - name: <string>
    score: 0 | 1 | 2 | 3
    anchor_observed: <string>                    # the behaviour that supports the score
    anchor_text:                                 # the published anchors for this sub-dimension
      "0": <string>
      "1": <string>
      "2": <string>
      "3": <string>
non_signals_logged: [<string>, ...]              # non-signals the interviewer noticed and explicitly did not score
notes:
  - <string>                                     # observed behaviours; not impressions
negotiables_flagged: [<string>, ...]             # rubric points the interviewer thinks need review
overall_recommendation: strong_no | no | yes | strong_yes
overall_level_signal: Senior | Staff | Senior_Staff | Principal
rubric_version: <semver>
```

**Rule.** A score without an `anchor_observed` sentence is
`L0` for that row. The anchor sentence binds the score to an
observed behaviour.

**Rule.** `non_signals_logged` is non-empty if the
interviewer noticed anything that could have influenced the
score but is a §2.1 non-signal. An empty list on a 45-min
scenario is implausible; CI (§2.10) flags it.

**Rule.** The `overall_recommendation` and `overall_level_
signal` are not negotiated at the station; they are
submitted before the debrief and locked.

### 2.5 Levelling guidance

The loop produces (a) a hire / no-hire recommendation and
(b) a level signal. Levelling maps aggregate station scores
to one of Senior / Staff / Senior Staff / Principal.

**Band table.**

| Level | Aggregate score band (weighted) | Required floor in every dimension | Additional signals |
|---|---|---|---|
| **Senior** | ≥ 2.0 | ≥ 1 in every dimension | consistent, no `strong_no`; no fallback below |
| **Staff** | ≥ 2.4 | ≥ 2 in every dimension | at least two `yes`; cross-team-leadership ≥ 2 |
| **Senior Staff** | ≥ 2.7 | ≥ 2 in every dimension; ≥ 3 in cross-team-leadership or responsible-ai-judgement | two `strong_yes`; S3 or S4 scenario mastered |
| **Principal** | ≥ 2.9 | ≥ 3 in every dimension except one at ≥ 2 | three `strong_yes`; all four stations consistent |

**Rule.** A candidate scoring above the aggregate band but
below the per-dimension floor levels **down**, not into the
aggregate band. A Staff-band aggregate with a `1` in
`responsible-ai-judgement` is a Senior offer or a no-hire
(hiring manager chooses), never a Staff offer.

**Rule.** A candidate scoring in the Senior fallback band
when the role scoping doc targets Staff is treated
according to the scoping doc's `level_fallbacks`: if Senior
is listed, a Senior offer may be made; if not, the outcome
is no-hire.

**Rule.** No interviewer can level a candidate in their
station rubric at a level the aggregate does not support;
the `overall_level_signal` is an input, not a decision.

### 2.6 Calibration-shadow policy

Calibration shadows are the loop's self-measurement. Without
them, interviewer scoring drifts invisibly and the loop
decays over time.

**Who shadows.**

- A trained Staff+ engineer (either inside or outside the
  hiring org) who is not a decision-maker on this candidate.
- Attends one station, follows the rubric independently,
  scores the rubric independently, submits before the
  interviewer's rubric.

**What the shadow outputs.**

- Independent rubric per §2.4.2.
- A `drift` metric: per-sub-dimension score difference
  (shadow − interviewer) and overall-recommendation
  agreement.
- A narrative of any rubric-anchor interpretation
  disagreements.

**Cadence.**

- Each interviewer is shadowed on at least one station
  every quarter.
- Each scenario in the bank is shadowed on at least one
  application every quarter.
- The shadow's data is aggregated into the §2.9 quarterly
  calibration review; the hiring manager reviews rubrics
  with per-sub-dimension drift ≥ 1 on more than 10 % of
  shadowed sessions.

**Rule.** Shadow data does not change the current
candidate's outcome. It is loop-calibration input, not
candidate scoring.

**Rule.** The shadow is **independently** scored — the
shadow does not sit in the room with the interviewer's
rubric visible. If the shadow's rubric reaches the
interviewer before the debrief, the shadow is
contaminated and discarded for calibration purposes.

### 2.7 Worked instantiation — `MidscaleSaaS` Staff ML
Engineer loop calibration

> Candidate names, dates, and anchor-text excerpts below
> are **scaffolded illustrative**, consistent with the
> `MidscaleSaaS` scaffold used across this module. Do not
> cite as real hiring facts.

**Role scoping doc (header excerpt).**

```yaml
role_scope_id: 01JMHIRE-ROLE-001
role_name: "Staff ML Engineer"
level_range: [Staff, Senior Staff]
level_fallbacks: [Senior]
org: MidscaleSaaS / Platform ML
owner: { name: "<hiring-manager>", role: Director of ML }
reviewers:
  - { name: "<recruiting-partner>", role: Recruiting Partner }
  - { name: "<dei-partner>", role: DEI Partner }
  - { name: "<staff-peer>", role: Staff ML, Ranking }
  - { name: "<vp>", role: VP Engineering }
dimensions:
  - { name: ml-system-design, weight: 0.30, primary_station: S1, description: "Decompose a portfolio-scope ML problem into a system with named components, SLOs, risks, and tradeoffs across cost / latency / safety." }
  - { name: eng-execution, weight: 0.20, primary_station: S2, description: "Write and debug substantive ML code, including data pipeline and training-loop bugs, under reviewer-style feedback." }
  - { name: cross-team-leadership, weight: 0.25, primary_station: S3, description: "Navigate a multi-team conflict or sequencing decision; frame the decision in roadmap, RFC, or escalation terms." }
  - { name: responsible-ai-judgement, weight: 0.25, primary_station: S4, description: "Reason about a safety / fairness / privacy scenario through NIST AI RMF [3] MAP / MEASURE / MANAGE and articulate the risk posture, mitigations, and reversibility." }
blind_spots:
  - { dimension: "deep learning research novelty", posture: accepted, reason: "role is applied ML engineering at portfolio scope, not research." }
  - { dimension: "hardware-level kernel work", posture: accepted, reason: "role consumes platform infra; kernel work owned elsewhere." }
version: 3.0.0
```

**S1 rubric anchors (excerpt — `ml-system-design`,
sub-dimension `tradeoff reasoning`).**

```yaml
sub_dimension: tradeoff reasoning
anchor_text:
  "0": "Proposed a single design without comparing to any alternative."
  "1": "Named one alternative; did not articulate comparison criteria."
  "2": "Named ≥ 2 alternatives; compared on at least cost and latency; stated rejection reason for one."
  "3": "Named ≥ 3 alternatives including status-quo; compared across cost, latency, safety, reversibility; stated rejection reasoning for each; surfaced an uncertainty that bounded confidence in the choice."
```

**S4 rubric anchors (excerpt — `responsible-ai-judgement`,
sub-dimension `RMF function reasoning`).**

```yaml
sub_dimension: RMF function reasoning
anchor_text:
  "0": "Did not frame the scenario under any explicit risk-management structure; reasoned from impressions."
  "1": "Named one NIST AI RMF [3] function (e.g. MAP) but did not use the other three."
  "2": "Named at least three functions; connected the scenario to MAP and MANAGE substantively; surfaced a mitigation."
  "3": "Used all four functions coherently; cited OWASP ML Top 10 [1] or MITRE ATLAS [2] categorisation where the scenario called for it; named reversibility and a kill criterion; stated what a next-quarter follow-up would look like."
```

**Calibration-shadow report (excerpt, 2026-Q4).**

```yaml
calibration_shadow_report_id: 01JMCAL-2026Q4-R007
station_id: S4
scenario_id: scenario-S4-safety-cascade
interviewer_id: <ulid>
candidate_id: <ulid-opaque>
per_sub_dimension_drift:
  RMF_function_reasoning:
    interviewer_score: 2
    shadow_score: 3
    delta: 1
    notes: "shadow heard the candidate cite OWASP ML05 and name a kill criterion; interviewer scored on the three-function threshold but missed the ATLAS citation."
  mitigation_naming:
    interviewer_score: 2
    shadow_score: 2
    delta: 0
  posture_reasoning:
    interviewer_score: 3
    shadow_score: 3
    delta: 0
overall_recommendation_drift: yes_to_strong_yes
scenario_notes: "scenario-S4-safety-cascade retains strong discrimination; no retirement recommended."
```

**Debrief procedure outcome (excerpt).** Panel voted
unanimously `yes` with a `Staff` level signal. S4 shadow
drift was reviewed in the §2.9 calibration review and used
to tighten S4 anchor text at `3`: "cites OWASP ML [1] **or**
ATLAS [2] where the scenario calls for it" (previously only
"cites OWASP ML [1]"). Candidate outcome unchanged; rubric
revised to `version: 3.1.0`.

### 2.8 Debrief procedure

The debrief is the single meeting at which a loop produces
a decision. Procedure:

1. **Pre-read phase.** All interviewers submit their locked
   rubrics ≥ 2 hours before the debrief. The hiring manager
   reviews the rubrics alone.
2. **Round-robin phase.** Each interviewer presents their
   station's scores against the published anchors. They
   state the observed behaviours that support each score.
   No discussion yet.
3. **Discrepancy reconciliation.** The hiring manager
   surfaces any inter-station discrepancy (e.g. S3 scored
   `cross-team-leadership` at 1 while S1 scored it at 3 as
   a secondary dimension). The relevant interviewers
   reconcile the discrepancy against the anchors; the
   rubric is updated with a reconciliation note if the
   discrepancy was an anchor interpretation.
4. **Levelling.** The hiring manager applies §2.5 levelling
   guidance; the aggregate score, dimension floors, and
   fallbacks are read aloud.
5. **Decision.** The hiring manager makes the call; the
   panel's `yes / no` distribution and the levelling
   outcome are recorded. Dissent is recorded with the
   dissenter's reasoning, not erased.
6. **Non-signals review.** The hiring manager reads the
   aggregate `non_signals_logged` from the station rubrics
   aloud; if any non-signal appears to have influenced
   scoring (e.g. an interviewer's notes reference an
   accented sub-dimension score), the rubric is flagged
   for §2.9 calibration review.

**Rule.** The debrief does not re-score any station. If a
station's score is wrong, the rubric is revised via §2.4.2
before the debrief, not during.

**Rule.** The debrief output — a `decision record` — is
machine-structured:

```yaml
decision_record_id: <ulid>
candidate_id: <ulid-opaque>
role_scope_id: <ulid>
loop_date: <iso-date>
stations_run: [S1, S2, S3, S4]
rubric_ids: [<ulid>, ...]
hire: yes | no
level_offered: Senior | Staff | Senior_Staff | null
panel_distribution: { strong_yes: <int>, yes: <int>, no: <int>, strong_no: <int> }
hiring_manager_rationale: <≤ 2 sentences>
dissents: [<string>, ...]
non_signals_flagged: [<string>, ...]
calibration_notes: [<string>, ...]
```

### 2.9 Calibration review cadence

- **Weekly.** The recruiting coordinator pulls the week's
  decision records and flags any loop whose panel
  distribution had a `strong_no + strong_yes` split (a
  high-variance panel), any loop with ≥ 2 non-signals
  flagged in the decision record, and any station rubric
  with a `0` score but no narrative in `anchor_observed`.
  These feed the monthly review.
- **Monthly.** The hiring manager + a Staff+ peer review
  the flagged loops and any calibration-shadow drift ≥ 1
  on more than 10 % of shadowed sessions that month. Rubric
  anchors are revised if the data shows interpretation
  drift. Scenario bank is reviewed for retirement signals.
- **Quarterly.** The full calibration review: the role
  scoping doc is republished (SemVer bumped if dimensions
  or weights changed); the station / scenario / rubric
  versions are published; the previous quarter's
  calibration data is summarised:
    - inter-panel agreement rate (two independent panels
      on back-translated candidates where available; or on
      calibrated-shadow-paired sessions)
    - per-station score distribution (flagging compression
      or inflation)
    - per-interviewer score drift from shadows
    - offer / acceptance / retention rates by level
      offered (for the previous quarter's cohort)
  The output is a quarterly calibration report, signed by
  the hiring manager and reviewed at the mod-410 ex-01
  portfolio-review gate.

### 2.10 Loop CI checks

The loop's artefacts are published through the same CI
substrate used by other portfolio standards.

**Automated.**

- Role scoping doc YAML parses and conforms to §2.3 schema;
  dimension weights sum to 1.0.
- `responsible-ai-judgement` dimension present on roles with
  user-facing inference exposure.
- Every station rubric row has `anchor_observed` non-empty
  on every scored row.
- Every station rubric has `non_signals_logged` non-empty.
- Every decision record has non-empty
  `hiring_manager_rationale` and a `level_offered` consistent
  with the §2.5 band + floor rules.
- Scenario bank entries include retirement criteria; retired
  scenarios are not reused.
- Calibration-shadow data is logged independently (not
  derived from the interviewer rubric) for any station
  marked shadowed.

**Reviewer (hiring manager + recruiting partner + DEI
partner).**

- The role scoping doc's blind-spot enumeration is
  non-empty and each blind spot has a stated posture.
- The scenario bank's retirement signals (§2.4.1) are
  reviewed against the quarterly discrimination data.
- The loop's non-signal enumeration (§2.1, §2.4.2) covers
  common bias sources (language proficiency, university
  pedigree, pre-interview rapport).
- `NEGOTIATE` clauses are resolved before publication.

### 2.11 Conformance levels

| Level | Role scoping | Stations | Rubrics | Calibration | Debrief | Governance |
|---|---|---|---|---|---|---|
| **L0** | prose; weights implicit | one combined "technical" | prose summaries | none | ad-hoc | none |
| **L1** | full §2.3 schema | four §2.4 stations with primary-dim constraint | §2.4.2 rubrics with anchors | shadow policy present | §2.8 procedure applied | NIST AI RMF [3] GOVERN function cited |
| **L2** | `L1` plus republished quarterly with SemVer | `L1` plus scenario/task bank with retirement criteria | `L1` plus `anchor_observed` on every score + `non_signals_logged` non-empty | `L1` plus quarterly calibration report with inter-panel agreement and per-interviewer drift | `L1` plus structured decision record logged | `L1` plus responsible-ai-judgement dimension present on user-facing roles |

`L1` is baseline for Staff+ ML hiring loops. `L2` is required
for a calibrated loop at portfolio scope.

---

## Implementation

The deliverable is **the role scoping doc + four station
rubrics + the calibration-shadow policy + the debrief
procedure + the quarterly calibration review template +
the worked quarter's data**. Step-by-step execution for a
learner:

1. Publish the §2.3 role scoping doc for Staff ML Engineer;
   enumerate the four dimensions, their weights, and blind
   spots.
2. Define the §2.4 four-station structure; assign a primary
   dimension to each; publish the station format and
   duration.
3. Build the §2.4.1 scenario and task banks; author at least
   three scenarios per station; publish retirement criteria.
4. Author §2.4.2 rubrics for each station; write anchor
   text at `0 / 1 / 2 / 3` for every sub-dimension; enumerate
   non-signals explicitly.
5. Publish §2.5 levelling band table and the band + floor
   rules.
6. Publish §2.6 calibration-shadow policy; train an initial
   pool of at least three shadow-qualified Staff+ peers.
7. Publish §2.8 debrief procedure and the decision-record
   schema.
8. Run the loop for one quarter at `L1`; collect shadow
   data; author the §2.7 worked calibration report.
9. Hold the §2.9 quarterly calibration review; revise
   anchors where shadow drift surfaces interpretation
   issues; republish rubrics at a SemVer bump.
10. Wire §2.10 CI checks; promote the loop to `L2`.

---

## 3. Validation steps

A calibrated Staff+ ML hiring loop passes all of these
checks before publication.

- [ ] §2.1 vocabulary pins Loop, Station, Rubric, Signal,
      Non-signal, Levelling, Calibration shadow, Debrief,
      Blind spot.
- [ ] §2.2 scope and ≥ five non-goals named (sourcing,
      compensation, DEI programmes, promotion loops,
      specific-candidate yes/no).
- [ ] §2.3 role scoping doc defines dimensions with weights
      summing to 1.0, blind spots with postures, and reviewer
      sign-off list.
- [ ] §2.3 rule requires `responsible-ai-judgement`
      dimension on user-facing roles.
- [ ] §2.4 four stations with one primary dimension each.
- [ ] §2.4.1 scenario and task banks with retirement
      criteria.
- [ ] §2.4.2 rubrics have observable anchors at every score
      level; `non_signals_logged` requirement wired.
- [ ] §2.5 levelling band + floor rules published; level-
      down rule stated.
- [ ] §2.6 calibration-shadow policy with independent-
      submission rule and quarterly cadence.
- [ ] §2.7 worked instantiation is a full quarter's data.
- [ ] §2.8 debrief procedure with decision-record schema.
- [ ] §2.9 cadence defines weekly / monthly / quarterly
      cadences; quarterly report signed by hiring manager.
- [ ] §2.10 CI checks enumerate automated and reviewer
      subsets.
- [ ] §2.11 conformance levels `L0 / L1 / L2`; `L2` required
      for Staff+ portfolio scope.

**Reviewer check — ask the author three cold questions:**

- *"A candidate scores aggregate 2.6 but gets a `1` in
  `responsible-ai-judgement`. The role targets Staff. What
  level is offered?"* (Tests §2.5: the per-dimension floor
  is not met at Staff — the candidate levels down to Senior
  if the fallback is permitted, else no-hire. Aggregate
  alone does not level a Staff offer.)
- *"An interviewer runs S4 with a scenario they invented
  in the room because the bank scenario felt stale. What
  happens?"* (Tests §2.4 rule: scenarios come from the
  bank. The rubric is flagged in §2.9 review; the scenario
  is not used for calibration; the candidate's outcome
  depends on whether other stations held up, but the loop
  is marked as uncalibrated for that candidate.)
- *"The calibration shadow sees the interviewer's rubric
  before scoring. Is the shadow data usable?"* (Tests §2.6
  independent-submission rule: no; the shadow is
  contaminated and discarded for calibration.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing loop is ≥ 2 on every
row and ≥ 22 total out of 33.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 5 non-goals | plus pointers to mod-401 / mod-410 ex-04 |
| **Vocabulary** | not pinned | pinned, no "non-signal" | pinned, includes signal, non-signal, blind spot | plus distinction calibration shadow vs decision-maker |
| **Role scoping doc** | prose | dimensions without weights | full §2.3 schema with weights summing to 1.0 and blind spots | plus responsible-ai-judgement dimension required on user-facing roles |
| **Stations** | one combined "technical" | ≥ 3 stations | four stations with one primary dimension each | plus scenario/task bank with retirement criteria |
| **Rubrics** | prose summaries | anchors at `3` only | anchors at every level for every sub-dimension | plus `anchor_observed` + `non_signals_logged` requirements enforced |
| **Levelling** | gestalt | band table only | band + per-dimension floor | plus level-down rule and fallback semantics |
| **Calibration shadow** | absent | occasional | quarterly cadence per interviewer and per scenario | plus independent-submission enforced and drift aggregated |
| **Debrief** | ad-hoc | procedure sketched | §2.8 six-phase procedure with locked rubrics pre-debrief | plus structured decision-record logged |
| **Cadence** | absent | quarterly report only | weekly + monthly + quarterly cadences | plus quarterly report signed and reviewed at portfolio-review gate |
| **Governance** | absent | NIST AI RMF [3] GOVERN mentioned | GOVERN cited for loop as accountability substrate | plus responsible-ai-judgement dimension's anchors cite NIST [3] MAP / MANAGE and OWASP [1] / ATLAS [2] |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus Staff+ portfolio scope → `L2` |

Reviewer heuristics — reject on sight if:

- Role scoping doc is prose with no weighted dimensions.
- `responsible-ai-judgement` dimension missing on a user-
  facing-inference role.
- Rubrics are prose; anchors are absent or present only at
  one level.
- Interviewer uses an invented scenario / task (bank
  retirement signals not respected).
- Calibration shadow sees the interviewer's rubric before
  scoring.
- Levelling is based on aggregate alone (no per-dimension
  floor).
- Debrief re-scores stations rather than reconciling against
  anchors.
- No decision record logged; decision lives only in email
  thread.
- No quarterly calibration report; loop is self-attested
  calibrated.
- Non-signal enumeration is absent or trivial.
- Scenario bank has no retirement criteria; old scenarios
  with suspected public exposure stay in use.

---

## 5. Common mistakes

- **"Fit chat" stations.** Unstructured conversations with
  no rubric. Impressions in, impressions out. Fix: §2.4 —
  every station has a primary dimension and a rubric.
- **One combined "technical" station.** All signal from one
  60-min loop; levelling becomes impossible. Fix: §2.4 four
  stations with one primary dimension each.
- **Prose rubrics.** "The candidate reasoned clearly." Not
  comparable across interviewers; not auditable. Fix:
  §2.4.2 structured rubric with anchors at every score.
- **Anchors only at `3`.** "What does a strong hire look
  like?" without equivalently specific `0 / 1 / 2`. Scores
  cluster at `2 / 3` because the lower anchors are
  unspecified. Fix: §2.4.2 — anchors required at every
  level.
- **Interviewer invents the scenario.** Breaks cross-
  candidate comparability. Fix: §2.4 scenario-driven stations
  from the bank; §2.4.1 banks with retirement criteria.
- **Non-signals not enumerated.** Interviewer's bias enters
  scoring undetected. Fix: §2.1 + §2.4.2 `non_signals_
  logged` required.
- **No calibration shadow.** Scoring drift is invisible.
  Fix: §2.6 cadence — per interviewer, per scenario.
- **Shadow contaminated.** Shadow sees interviewer rubric;
  shadow becomes a second interviewer rather than a
  calibrator. Fix: §2.6 independent-submission rule.
- **Levelling by gestalt.** "Felt like a Staff." Opaque; not
  auditable. Fix: §2.5 band + floor rules.
- **Aggregate levels around a dimension floor.** A Staff
  aggregate with a `1` in a required dimension gets a Staff
  offer. Fix: §2.5 level-down rule.
- **Debrief as re-score.** Panel re-scores stations during
  the debrief; the score becomes the debrief's gestalt. Fix:
  §2.8 — rubrics locked ≥ 2 hours pre-debrief.
- **Dissent erased.** Panel reaches "consensus" by hiding
  the no-vote in the summary. Fix: §2.8 §5 — dissent
  recorded.
- **No decision record.** Decision lives in email; six
  months later nobody can audit the loop. Fix: §2.8 — machine-
  structured decision record.
- **Scenario bank never retired.** Candidates with public
  write-ups of a scenario enter the loop with pre-seen
  scenarios; discrimination collapses. Fix: §2.4.1 retirement
  criteria; §2.9 review.
- **Blind spots implicit.** The scoping doc does not state
  what the loop does not score; later surprises surface as
  "we never checked for that". Fix: §2.3 `blind_spots` block.
- **Responsible-AI judgement absent.** User-facing role; no
  station exercises MAP / MANAGE reasoning. Loop hires
  Staff+ engineers who cannot carry the RAI surface. Fix:
  §2.3 rule — dimension required.
- **Loop never recalibrated.** Rubrics ossify; scenario
  bank stays unchanged; drift accumulates. Fix: §2.9
  quarterly review with SemVer republication.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Cited inside S4 rubric anchors (§2.7) as a
  signal the candidate uses OWASP ML categorisation when
  reasoning about a safety scenario.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Cited inside S4 rubric
  anchors (§2.7) as a signal the candidate uses ATLAS
  categorisation when reasoning about a safety scenario
  with adversarial exposure.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The GOVERN function supplies the
  accountability binding for the loop itself (named owner,
  reviewers, versioned artefacts, calibration review as
  measurement). The MAP / MANAGE functions are cited inside
  S4 rubric anchors (§2.7) as the structure a Staff+
  candidate should use to reason about a scenario.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: mod-401 Staff ML role scope — supplies the
  role-and-scope definitions that bound what the loop
  screens for.
- Related: mod-410 exercise-01 (Multi-Quarter ML Program
  Roadmap) — the staffing-ramp risk entry in the roadmap
  risk register services the loop's throughput.
- Related: mod-410 exercise-04 (Coach a Senior Tech Lead
  Plan) — the downstream of a successful hire; the role
  scoping doc's dimensions align with the coaching
  surface.
- Related: mod-409 exercise-01 (Portfolio AI Risk Register
  with NIST RMF) — the staffing-ramp risk class is
  carried here and feeds the roadmap.
- Learning file:
  `lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-03-staff-plus-hiring-loop-calibration.md`
  (authoritative source for the exercise brief; this
  solution should be read alongside it).
