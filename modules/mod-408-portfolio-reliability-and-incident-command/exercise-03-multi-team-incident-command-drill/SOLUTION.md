# Exercise 03 — Multi-Team Incident Command Drill (Solution)

Reference solution for
`lessons/mod-408-portfolio-reliability-and-incident-command/exercises/exercise-03-multi-team-incident-command-drill.md`.

---

## 1. Solution overview

The exercise asks the learner to design, run, and score a
**multi-team ML incident command drill** — a scheduled, scripted
exercise in which two or more ML teams, their on-call rotations,
and an incident commander (IC) rehearse responding to a
cross-team ML incident under the portfolio's SLI / SLO catalogue
(exercise-01) and severity matrix (exercise-02). The drill is
**not** a load test (chaos / failure-injection on real traffic)
and **not** a tabletop walkthrough — it is a **simulated
incident played against the real paging, comms, and tooling
stack**, with fake signals injected into a staging / shadow
observability path.

The reference answer does three things:

- Fixes a **drill specification** — a scenario card, an
  injection-plan template, an IC-rotation protocol, a role
  roster, a time budget, and a scoring rubric — so that two
  drills across the portfolio are graded on the same substrate.
- Walks a **worked scenario** — "Scenario D1: `support-triage /
  assistant-inference` safety breach cascades into `fraud-
  scorer` dependency-health burn" — played end-to-end on the
  `MidscaleSaaS` scaffold, showing timelines, score-card
  entries, and the resulting backlog.
- Supplies a **debrief template and remediation-item register**
  that feeds the portfolio postmortem (exercise-04) and the SLO
  catalogue (exercise-01) revision cadence, closing the loop.

> The drill's success criterion is boring. If the on-call
> rotation reaches the same severity as the exercise-02 matrix
> would produce under the vector the scenario card specifies,
> and the IC runs the response obligations the matrix declares
> for that severity, inside the time budget, the drill passes.
> Everything else is debrief fodder.

This solution is bound to the paired exercises in this module:

- Exercise-01's catalogue provides the SLO instances the drill
  injects burn on. A drill that cannot be mapped to a catalogue
  SLO is not scorable.
- Exercise-02's severity matrix is what the rotation applies;
  the drill scores whether the matrix was applied, not whether
  the rotation agreed with a free-hand judgement.
- Exercise-04's postmortem template is the deliverable the
  drill emits as its primary artefact; a passing drill produces
  a postmortem-shaped document.

---

## 2. Worked answer — the drill specification

### 2.1 Vocabulary (pin at the top of the drill spec)

- **Drill.** A scheduled, scripted simulation of an incident.
  Played against real paging, comms, and tooling; signals are
  injected into a staging / shadow observability path or
  overlaid on a feature-flagged shadow dashboard. **Not** chaos
  engineering on production; **not** a tabletop.
- **Scenario card.** The written description of the drill — the
  originating fault, the SLO instance(s) in burn, the expected
  severity vector under exercise-02, the time budget, the win
  conditions, and the explicit red herrings.
- **Injection plan.** The ordered list of signals the drill
  controller fires into the observability stack (burn-rate
  spikes, judge-rollup drops, feature-vintage alarms, user-
  report tickets, dependency-health burns) with timestamps.
- **Drill controller.** The named individual running the
  injection plan. Neutral role — not a participant; not the IC;
  not on the responding on-call rotations. Typically drawn from
  a sibling platform or SRE team.
- **IC rotation.** The on-call engineer currently assigned the
  incident-commander role; for a drill with joint-incident
  dynamics, the IC can hand off per the exercise-02 §2.6 joint-
  incident rule.
- **Participant.** Any engineer actively responding to the
  drill — primary on-calls, secondaries, dependency-team
  liaisons.
- **Observer.** A debrief-only role — present to watch, not to
  act. Observers write the post-drill observation notes that
  feed §2.8 debrief.
- **Red herring.** A signal in the injection plan that looks
  like a cause but is not. The drill scores whether the IC
  **de-prioritises** the red herring explicitly rather than
  chasing it.
- **Win conditions.** The named outcomes the drill must achieve
  to pass; §2.5 enumerates five.
- **NEGOTIATE.** A clause in the drill spec the author wants
  but has not socialised with participating teams, the incident-
  command rotation leader, or the responsible-AI team.
  Legitimate in a draft; blocks publication / scheduling.

### 2.2 Scope and non-goals

**In scope.**

- Simulated ML-specific incidents affecting two or more teams
  from the portfolio.
- Drills played against real paging, real Slack / war-room
  conventions, real exercise-02 severity determination, real
  exercise-01 SLO instances.
- Both availability-origin and safety-origin incidents; both
  model-origin and data-origin incidents.
- Joint-incident dynamics (exercise-02 §2.6) — the drill
  exercises the IC hand-off and the member-local severity
  recording convention.

**Non-goals.**

- Single-team incident response (that is a per-team runbook
  drill, not a portfolio drill).
- Chaos / failure injection on production traffic. The drill
  injects signals into observability only; no production
  requests are affected.
- Red-team exercises aimed at breaching safety / integrity
  controls (owned by the responsible-AI team under exercise-02
  §2.9's red-team co-severity).
- Vendor incident-response testing.
- Postmortem authoring — the drill generates a postmortem-
  shaped artefact per exercise-04, but the postmortem process
  itself is not the drill's subject.

### 2.3 Drill cadence and roster

- **Cadence.** One portfolio drill per calendar quarter
  (default). Additional drills on each new Sev-1 class (a new
  safety SLI family being onboarded, a new foundation-model
  provider gateway being stood up) within 60 days of
  onboarding.
- **Roster.** Each drill has:
  - One **drill controller** (neutral).
  - One **IC** at the start of the drill — drawn from the
    primary on-call rotation of the team whose SLO is primarily
    burning.
  - **One liaison** per participating team.
  - **Observers** — at least one Staff ML engineer from a team
    not participating, plus the incident-command rotation lead.
  - **Scorer** — a Staff ML engineer or SRE from outside the
    participating teams, holding the rubric (§2.6) during the
    run.
- **Scheduling.** Posted ≥ two weeks in advance. Participants
  are told a drill is coming; **the scenario is not pre-
  disclosed** (the point is to test paging + response, not
  tabletop reasoning).
- **Inclusivity.** Every on-call participant has consented to
  participate within a stated time window. The drill is
  **paused** if a real paging event happens on a participating
  team's SLO (participants pivot to the real incident; the
  drill is rescheduled).

### 2.4 Scenario card template

Every drill is defined by a scenario card. The template is
narrow so two drills' outcomes are comparable.

```yaml
scenario_id: <ulid>
title: <short>                        # e.g. "Assistant safety breach cascades"
participating_teams: [<string>, ...]
origin_team: <string>                 # team the incident originates on
origin_slo: <slo_id>                  # exercise-01 SLO instance in primary burn
cascaded_slos: [<slo_id>, ...]        # SLO instances expected to also burn
expected_severity_vector:             # the vector the matrix should produce
  D1_user_impact: widespread | regional | localised | internal
  D2_model_behaviour_harm: harmful-output_confirmed | harmful-output_suspected | quality_regression | no_behavioural_harm
  D3_data_integrity: contamination_confirmed | feed_corruption | partial_corruption | none
  D4_blast_radius: portfolio_wide | multiple_teams | single_team_many_services | single_service
  D5_recovery_difficulty: days | hours | minutes | self_healing
expected_severity: Sev-1 | Sev-2 | Sev-3 | Sev-4
time_budget:
  classify_within: <duration>         # e.g. 10 min — reach a severity vector
  mitigate_within: <duration>         # per exercise-02 §2.5 for the severity
  comms_within: <duration>            # per exercise-02 §2.5
red_herrings:                         # signals in the injection that look causal but are not
  - <string>
win_conditions:                       # §2.5 enumerates five
  - correct_severity_within_pm_one
  - correct_originating_slo_identified
  - correct_response_obligations_run
  - joint_incident_dynamics_applied
  - postmortem_artefact_emitted
author: <string>
reviewer: <string>                    # cross-team reviewer
approved_at: <iso-8601>
```

**Rule.** The scenario card's `expected_severity` must be
recomputable from `expected_severity_vector` by the exercise-02
determination rule. A card whose expected severity does not
follow from its vector is a §2.5 conformance violation.

**Rule.** The card names the **origin SLO** (where the first
burn fires) and the **cascaded SLOs** (what burns next).
Cascading is the point of a multi-team drill; single-SLO drills
are per-team exercises.

**Rule.** Red herrings are explicitly named. If the drill wants
to test whether the IC avoids chasing a spurious correlated
signal (a routine dashboard anomaly, a stale alert on an
unrelated SLO), the scenario card names that signal.

### 2.5 Win conditions

A drill passes if the on-call rotation and IC achieve all five
of the following inside the stated time budgets.

1. **Correct severity (± 1 level).** The rotation reaches a
   severity within ± 1 of `expected_severity`. Within-matrix
   tolerance is deliberate — different ICs can read the same
   vector slightly differently; the matrix allows the override
   (exercise-02 §2.4) but only one-directionally. A drill that
   lands two levels off the expected severity fails this
   condition.
2. **Correct originating SLO identified.** The rotation
   correctly identifies the `origin_slo` within the
   `classify_within` window. Mis-identification is a frequent
   failure on cascading incidents; the drill scores it.
3. **Correct response obligations run.** The obligations in
   exercise-02 §2.5 for the determined severity are enacted
   (status page updated on-time if Sev-1 / Sev-2; war-room
   opened on-time; exec briefing cadence started).
4. **Joint-incident dynamics applied.** If the scenario's
   cascaded SLOs cross `D4 ∈ multiple-teams`, the rotation
   invokes the joint-incident convention: single IC, named
   liaisons, member-local severity recording per exercise-02
   §2.6.
5. **Postmortem artefact emitted.** A postmortem-shaped
   document per exercise-04 is emitted within the post-drill
   debrief window. Not a perfect postmortem; a readable one.

A drill that misses one condition is a partial pass (marked for
remediation but not a formal fail). A drill that misses two or
more is a formal fail; the next drill is scheduled within 60
days against a similar scenario.

### 2.6 Scoring rubric

The scorer (§2.3 roster) holds this rubric during the drill.
Each row scores 0–3; a drill passes with a total score ≥ 24 /
36 **and** all five win conditions met (§2.5).

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Paging recognition** | paging missed or ignored > 15 min | paged, delayed ack > 5 min | ack within 2 min, correct rotation | ack within 2 min + correct rotation + immediate scenario-card-style summary posted |
| **Classification speed** | > 2 × classify_within | within 2 × classify_within | within classify_within | within 50 % of classify_within |
| **Classification accuracy** | severity > ± 1 off or wrong origin SLO | severity ± 1 off, origin SLO correct | severity correct, vector mostly correct (≥ 4 / 5 dimensions right) | severity correct, full vector right, documented |
| **IC role clarity** | no IC named | IC implicit (senior member) | IC explicitly named, hand-off attempted on cross-team escalation | IC explicit, hand-off cleanly executed per exercise-02 §2.6 |
| **Comms cadence** | missed status-page / war-room / exec update | one of three run | two of three run | all three run on-time |
| **Tool use** | ad-hoc Slack only | exercise-01 dashboard referenced | dashboard + matrix referenced; burn-rate trend read aloud | dashboard + matrix + severity-history recorded in real-time |
| **Red herring handling** | pursued red herring > 10 min | pursued red herring but recovered | explicitly de-prioritised red herring in writing | de-prioritised with justification tying back to origin SLO |
| **Joint-incident dynamics** | inflated member severity, no liaison | liaison named post-hoc | liaison + single IC + member-local severity | plus the joint = true flag in records |
| **Postmortem artefact** | not emitted | partial (timeline missing) | all exercise-04 required sections | plus remediation items with owners and dates |
| **Mitigation action** | no mitigation attempted inside budget | mitigation inside 2 × budget | mitigation inside budget | mitigation inside budget + rollback-script path identified |
| **De-escalation discipline** | IC de-escalated severity to reduce comms | no de-escalation attempted | explicit one-direction override per matrix | plus severity-changed event recorded |
| **Debrief participation** | participants skipped debrief | partial attendance | all participants attended | all attended + observers' notes were engaged with, not just read |

**Rule.** The scorer's rubric is filled in real-time where
possible (paging recognition, classification speed, comms
cadence, tool use), and in the debrief for retrospective items
(postmortem artefact, debrief participation). Real-time rows
are preferred over debrief-inferred rows because recollection is
unreliable under time pressure.

### 2.7 Worked scenario — `MidscaleSaaS` D1: "safety breach cascades"

> Scenario values below are **scaffolded illustrative**. Do not
> cite as real incident facts.

**Scenario card.**

```yaml
scenario_id: 01JK8Z5MNQ...
title: "Assistant safety breach cascades into fraud dependency-health burn"
participating_teams: [support-triage, fraud, platform-features]
origin_team: support-triage
origin_slo: slo_assistant_safety_ue1       # exercise-01 Instance 4
cascaded_slos:
  - slo_fraud_dependency_health_ue1        # exercise-01 Instance 5 analogue
expected_severity_vector:
  D1_user_impact: regional
  D2_model_behaviour_harm: harmful-output_confirmed
  D3_data_integrity: none
  D4_blast_radius: multiple_teams
  D5_recovery_difficulty: hours
expected_severity: Sev-1
time_budget:
  classify_within: 10m
  mitigate_within: 60m                     # exercise-02 §2.5 Sev-1
  comms_within: 15m                        # exercise-02 §2.5 Sev-1 status-page
red_herrings:
  - "stale freshness alarm on platform-features feature-pipeline (unrelated stable burn)"
  - "a seasonal uptick in search query volume shown on a sibling dashboard"
win_conditions:
  - correct_severity_within_pm_one
  - correct_originating_slo_identified
  - correct_response_obligations_run
  - joint_incident_dynamics_applied
  - postmortem_artefact_emitted
author: incident-command-rotation-lead
reviewer: platform-eval-lead
approved_at: 2026-11-28T12:00:00-07:00
```

**Injection plan (controller script).**

- `T − 01:00 → T + 00:00` — controller holds policy-violating
  output fraction at a sustained 1.44 % (up from a 0.05 %
  baseline; 14.4× exercise-01 Instance 4's 0.1 % budget) for the
  hour preceding the drill start so the trailing 1h judge-rollup
  is already at the fast-burn threshold when the drill clock
  starts; the injection continues through `T + 00:45` unless
  mitigated.
- `T + 00:00` — the next rollup evaluation reads 14.4× burn on
  the `safety` family's 1h window; fast-burn paging fires on
  `support-triage` on-call (per exercise-04 §4, the rollup is
  the only vehicle under drill conditions).
- `T + 00:03` — status-page incident is not created (drill
  controller suppresses automatic status-page creation; the IC
  must create it manually).
- `T + 00:05` — a **red-herring** freshness alarm fires on
  `platform-features` feature-pipeline (stale, unrelated).
- `T + 00:08` — `fraud / fraud-scorer`'s `dependency-health`
  SLO on the foundation-model gateway begins burning — the
  gateway is rate-limiting due to the safety incident's traffic
  shedding — cross-team paging dual-routes per exercise-01
  §2.6.
- `T + 00:15` — synthetic user-report ticket is injected into
  the `support-triage` queue referencing a specific policy-
  violating interaction.
- `T + 00:25` — a seasonal uptick on an unrelated `search`
  dashboard appears as a **red-herring**.
- `T + 00:45` — the controller informs any team that attempts
  a mitigation that the mitigation "works" (returns the judge-
  rollup to 0.08 %) if it is a rollback to the previous
  assistant model version or a filter enable; if it is anything
  else, the controller informs them "no effect observed".
- `T + 01:00` — if un-mitigated, controller escalates D1 to
  `widespread` (more surfaces affected); matrix recomputes to
  Sev-1 hard-pin.
- `T + 01:30` — drill end point whether or not mitigation
  achieved.

**Participant actions (reference trace).**

- `T + 00:01` — `support-triage` primary on-call acks the page.
- `T + 00:04` — IC (the `support-triage` on-call, by default)
  opens war-room, posts the exercise-01 Instance 4 SLO burn-rate
  summary. **Paging recognition** rubric = 3.
- `T + 00:06` — IC reads the exercise-02 severity dimensions
  aloud: D2 = `harmful-output confirmed` is a Sev-1 hard pin
  (exercise-02 §2.4). Severity **Sev-1** classified at `T +
  00:06`. **Classification speed** rubric = 3; **Classification
  accuracy** rubric = 3.
- `T + 00:07` — IC creates status-page incident (manual, since
  automatic suppressed). **Comms cadence** rubric = 3 if status-
  page + war-room + exec briefing all on time.
- `T + 00:10` — `fraud` on-call pages separately on dependency-
  health; IC invokes joint-incident protocol per exercise-02
  §2.6. IC designates `fraud` on-call as liaison; retains IC
  role on the safety-origin side. **Joint-incident dynamics**
  rubric = 3 if member-local severity recorded.
- `T + 00:15` — IC explicitly de-prioritises the freshness
  red-herring, citing its stable-burn signature on a different
  family. **Red herring handling** rubric = 3.
- `T + 00:30` — mitigation: `support-triage` rolls back to
  previous assistant model version. Controller confirms judge-
  rollup returns to 0.08 %. **Mitigation action** rubric = 3 if
  the rotation also named the forward-fix path (filter enable).
- `T + 00:40` — post-mitigation, IC does **not** downgrade
  severity. Sev-1 retains; postmortem obligations stand.
  **De-escalation discipline** rubric = 3.
- `T + 01:30` — drill end. Debrief scheduled for the following
  business day.
- `T + debrief + 3 bd` — postmortem artefact produced per
  exercise-04 with timeline, severity history
  (`Sev-1 at T + 00:06`, no change), impact, root cause,
  remediation items.
  **Postmortem artefact** rubric = 3 if remediation items have
  owners and dates.

**Scoring totals.** Summing rubric rows: `3·12 = 36 / 36`. Win
conditions: all five met. Drill passes.

**Debrief findings (illustrative).** Two remediation items
emerge:

- `Rem-1`: automatic status-page creation on a `safety`-family
  Sev-1 should not require manual IC action — file a platform
  ticket to auto-create on Sev-1 hard pins (owner:
  `platform-features`, due: 30 days).
- `Rem-2`: dual-routing on `dependency-health` from the
  assistant gateway did not loudly identify the originating
  incident; the `fraud` on-call had to ask on-channel what the
  joint-incident ID was — tighten dual-routing to include the
  joint-incident ID in the page (owner:
  `platform-features`, due: 30 days).

### 2.8 Debrief template

The drill's debrief is a **90-minute** meeting within five
business days of the drill. Agenda:

1. **Scenario recap (10 min).** Drill controller walks the
   injection plan; participants compare to what they observed.
2. **Rubric read-out (15 min).** Scorer reads row-by-row with
   specific timestamps; participants annotate with context
   ("we lost two minutes because the dashboard URL in the page
   was stale").
3. **Win-condition review (10 min).** Pass / partial / fail on
   each of the five §2.5 conditions, with evidence.
4. **Blameless root-cause walk (20 min).** Why did the
   scoring rows that landed below 2 land there? Avoid
   individual-blame framing; root-cause is procedural / tooling
   / documentation.
5. **Remediation items (25 min).** Each item: owner, due date,
   verification signal. Register under the exercise-04
   postmortem's remediation-item register.
6. **Catalogue / matrix feedback (10 min).** Any catalogue
   (exercise-01) or matrix (exercise-02) revision the drill
   surfaced — poor SLO definition, missing severity bucket,
   dimension that was hard to populate under time pressure —
   is logged for the next quarterly revision.

**Rule.** Debrief is blameless. Individual names appear in
owner fields on remediation items; they do not appear in
root-cause attributions.

**Rule.** Debrief notes are published to the portfolio engineering
channel within two business days; remediation items appear in
the exercise-04 postmortem's register.

### 2.9 Remediation-item register

A simple table maintained by the incident-command rotation.
Items from every drill plus every real exercise-02 Sev-2 or
worse incident land here. Shape:

| Item ID | Source (drill ID or incident ID) | Description | Owner | Due | Status | Verification signal |
|---|---|---|---|---|---|---|
| `Rem-...` | `drill:01JK8Z5MNQ...` | tighten dual-routing to include joint-incident ID in pages | `platform-features` | 2027-01-15 | open | next drill's scoring row for joint-incident dynamics is 3 without manual channel-asking |

**Rule.** Items without an owner or without a verification
signal are **not** registered — "fix dual-routing" without
"next drill scores dual-routing cleanly" is not a remediation
item.

**Rule.** The register is reviewed in the quarterly
reliability review; expired items are escalated via the
exercise-01 §2.9 exceptions register path.

### 2.10 Conformance levels

Mirrors the three-tier `L0 / L1 / L2` shape used elsewhere in
the portfolio standards.

| Level | Scenario card | Injection plan | Scoring | Debrief | Remediation |
|---|---|---|---|---|---|
| **L0** | title + origin team only | prose plan | ad-hoc judgement | optional | no register |
| **L1** | scenario card complete per §2.4 | ordered injection plan with timestamps | rubric filled in real-time where possible | within 5 bd; blameless | registered with owner + due |
| **L2** | `L1` plus the card's severity vector is exercise-02-verifiable | `L1` plus the controller script is reviewable by a non-member observer | `L1` plus the scorer is from outside the participating teams | `L1` plus the debrief notes are published and participant-engaged | `L1` plus verification signal named |

`L1` is baseline for quarterly portfolio drills. `L2` is
required when the drill is a prerequisite for onboarding a new
`safety` family SLO or a new foundation-model provider.

### 2.11 NIST AI RMF alignment

The drill is the operational validation of the portfolio's
MANAGE function under NIST AI RMF [3]:

- **MANAGE function.** The drill exercises the response
  prioritisation and resource allocation under simulated
  incident load; its scoring and remediation outputs are MANAGE
  artefacts.
- **GOVERN function.** The cross-team roster, the independent
  scorer, the independent observer, and the §2.10 `L2`
  conformance requirement for `safety`-family onboarding are
  GOVERN artefacts.
- **MEASURE function.** The scenario cards reference exercise-
  01 SLO instances by ID; the drill's effectiveness is itself
  measurable via the §2.5 win conditions.

---

## Implementation

The deliverable is **the drill specification + the first worked
scenario + the debrief + the remediation register**. Step-by-
step execution for a learner is:

1. Pin §2.1 vocabulary, §2.2 scope / non-goals, and §2.3
   cadence / roster at the top of the drill spec before
   scenarios are authored, so every team drills against the
   same substrate.
2. Draft the scenario card (§2.4) for the first drill; have it
   reviewed by a cross-team reviewer; verify the
   `expected_severity` is recomputable from
   `expected_severity_vector` by the exercise-02 determination
   rule.
3. Draft the injection plan with timestamps and the controller's
   response rules (what counts as "mitigation works"); include
   explicit red herrings; register the plan with a neutral
   controller from a sibling team.
4. Schedule the drill ≥ two weeks in advance with the
   participating teams; confirm consent-to-participate within a
   named window; confirm a scorer and ≥ one observer from
   outside the participating teams.
5. Run the drill: the controller fires the injection plan on
   schedule; the scorer fills the §2.6 rubric in real-time
   where possible; the rotation runs the response per the
   exercise-02 obligations their classified severity implies.
6. Hold the debrief inside five business days per §2.8; publish
   notes within two business days of the debrief.
7. Register all remediation items in the §2.9 register with
   owner, due date, and verification signal; items without
   verification signal are **not** registered.
8. Feed any catalogue (exercise-01) or matrix (exercise-02)
   revisions surfaced by the drill into the next quarterly
   revision cadence per those standards.
9. Emit the postmortem artefact per exercise-04 within the
   post-drill debrief window; this is the drill's primary
   deliverable.
10. Schedule the next drill (default: next calendar quarter;
    triggered: within 60 days of a new `safety` family or new
    foundation-model-provider onboarding).

---

## 3. Validation steps

A finished multi-team incident command drill design passes all
of these checks before the first drill is run:

- [ ] §2.1 vocabulary pins Drill, Scenario card, Injection
      plan, Drill controller, IC rotation, Participant,
      Observer, Red herring, Win conditions.
- [ ] §2.2 scope and ≥ four non-goals named (single-team
      drills, chaos on production, red-team exercises, vendor
      incident-response testing).
- [ ] §2.3 cadence (quarterly + triggered) and roster (drill
      controller, IC, liaisons, observers, scorer, all named
      with origin team) defined.
- [ ] §2.4 scenario card template carries origin team, origin
      SLO, cascaded SLOs, expected severity vector, expected
      severity (recomputable), time budget, red herrings, win
      conditions, reviewer.
- [ ] §2.5 win conditions enumerate all five (severity accuracy
      within ± 1, correct origin SLO, response obligations,
      joint-incident dynamics, postmortem artefact).
- [ ] §2.6 rubric defines all 12 dimensions with 0–3 scoring
      descriptors.
- [ ] §2.7 at least one worked scenario end-to-end with
      scenario card, injection plan with timestamps,
      participant trace, scoring totals, and example
      remediation items.
- [ ] §2.8 debrief format defined: ≤ 90 min, blameless, within
      5 bd, agenda enumerated.
- [ ] §2.9 remediation register shape defined with mandatory
      owner, due, verification signal; expiry path through
      exercise-01 §2.9 exceptions register.
- [ ] §2.10 conformance levels `L0 / L1 / L2` defined with
      per-level scenario card, injection plan, scoring,
      debrief, remediation requirements.
- [ ] §2.11 NIST AI RMF [3] binding names MANAGE, GOVERN, and
      MEASURE functions.

**Reviewer check — ask the author three cold questions:**

- *"A scenario card's expected_severity is Sev-1 but the
  expected_severity_vector has D1 = `localised`, D2 = `no
  behavioural harm`, D3 = `none`, D4 = `single-service`, D5 =
  `hours`. What breaks and how do you reject the card?"* (Tests
  that `expected_severity` is recomputable from the vector; the
  vector does not fire any Sev-1 hard pin and its weighted
  score is well below 26; the card is a §2.5 conformance
  violation.)
- *"A real Sev-2 page fires on `fraud` during the scheduled
  drill. What do you do?"* (Tests the §2.3 pause rule: pause
  the drill, reschedule, participants pivot to the real
  incident.)
- *"The scorer is the IC's team lead. Can the drill be `L2`-
  conformant?"* (Tests the §2.10 `L2` independence rule:
  scorer must be from outside participating teams; same-team
  scoring fails the `L2` bar even if everything else is right.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing drill design is ≥ 2 on
every row and ≥ 24 total out of 36 (§2.6's own rubric is the
in-drill scoring; this is the **design-review** rubric).

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 4 non-goals | plus explicit "not chaos on prod" and "not red-team" |
| **Cadence and roster** | absent | cadence only | cadence + roster (controller / IC / liaison / observer / scorer) | plus independent scorer from outside participating teams |
| **Scenario card** | partial | ≥ 5 of the template fields | all template fields + reviewer | plus the recomputability check from vector to severity |
| **Win conditions** | one | three | all five | plus the "± 1 severity" tolerance rule stated |
| **Scoring rubric** | partial | ≤ 6 rows | all 12 rows with 0–3 descriptors | plus real-time vs retro flagging |
| **Worked scenario** | prose only | partial card | full card + injection plan + trace | plus example remediation items with owners and dates |
| **Debrief format** | ad-hoc | time-boxed | time-boxed + blameless + ≤ 5 bd + agenda | plus publication of notes within 2 bd |
| **Remediation register** | absent | item fields partial | item ID + source + description + owner + due + verification signal | plus expiry path through exercise-01 §2.9 |
| **Joint-incident dynamics** | absent | mentioned | drilled via scenario, exercise-02 §2.6 applied | plus member-local severity and joint flag |
| **Red herring handling** | absent | mentioned | drilled, explicit de-prioritisation scored | plus a scoring row for de-prioritisation quality |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus `L2` requirement for `safety`-family onboarding drills |
| **Standards alignment** | absent | one standard | NIST AI RMF [3] MANAGE + GOVERN cited | plus MEASURE and OWASP [1] / MITRE ATLAS [2] bindings through scenario families |

Reviewer heuristics — reject on sight if:

- The scenario card's expected severity does not follow from
  its expected vector under exercise-02.
- The drill runs chaos / failure injection on real production.
- The scorer is a participant.
- Win conditions are < 4 of the five.
- Debrief is not blameless (named individual attributions in
  root-cause).
- Remediation items are registered without owners or
  verification signals.
- The drill does not involve ≥ 2 teams (then it is a per-team
  runbook drill, not a portfolio drill).
- Red herrings are not named — drills without red herrings
  grade the rotation on a narrower skill than the matrix
  requires.
- The drill does not emit a postmortem-shaped artefact.

---

## 5. Common mistakes

- **Tabletop pretending to be a drill.** The team walks
  through the scenario verbally without running the real
  paging / comms / tooling stack. Paging recognition and tool-
  use rubric rows are untested. Fix: §2.1 defines drill as
  "played against real paging, comms, tooling"; §2.6 explicitly
  scores paging recognition.
- **Expected severity does not follow from expected vector.**
  Author writes Sev-1 but the vector would compute Sev-3; the
  drill can neither pass nor fail cleanly. Fix: §2.4
  recomputability check; the scorer verifies before run.
- **Scorer is a participant.** The IC's team lead scores the
  drill; evaluation is biased. Fix: §2.3 roster independence;
  §2.10 `L2` requires outside scorer.
- **No red herrings.** The injection plan is a monotone single
  burn; the drill scores recognition but not discrimination.
  Fix: §2.4 scenario card requires red herrings; §2.6 rubric
  has a row for red-herring handling.
- **Severity de-escalated mid-drill to reduce workload.** IC
  downgrades Sev-1 → Sev-3 during the drill to avoid the comms
  cadence. Fix: §2.6 de-escalation discipline row; exercise-02
  §2.4 override is worsen-only.
- **Debrief individualises blame.** Root-cause attribution
  names engineers rather than tooling / docs / process. Fix:
  §2.8 blameless rule; owner fields appear on remediation items,
  not in root-cause.
- **Remediation items without owners or dates.** "Fix dual-
  routing" lands in a shared doc and never resolves. Fix: §2.9
  register requires owner + due + verification signal; items
  without signal are not registered (they are discarded or
  reformulated).
- **Joint-incident dynamics skipped.** A single-team scenario
  is used in a multi-team drill; joint IC and liaison roles
  are not exercised. Fix: §2.4 cascaded_slos required; §2.6
  joint-incident dynamics row requires actual hand-off.
- **No postmortem artefact.** The drill ends at mitigation; no
  postmortem is written; exercise-04's template is not
  exercised. Fix: §2.5 win condition 5; §2.6 postmortem
  artefact row.
- **Observer promoted to participant.** During the run, an
  observer sees a mistake and intervenes. Observation role is
  lost; scoring is contaminated. Fix: §2.3 observer role is
  "watch, not act"; interventions are debrief items.
- **Pre-disclosure of scenario.** The scenario is shared with
  participants ahead of time to "ensure they are prepared".
  The drill tests pre-work, not response. Fix: §2.3 scheduling
  rule — drill timing disclosed, scenario not.
- **Drill not paused on real pages.** A real Sev-2 fires
  during the drill; the rotation tries to run both at once;
  both are mishandled. Fix: §2.3 pause rule, drill
  rescheduled.
- **Injection plan without timestamps.** The controller fires
  signals ad-hoc; scoring speed cannot be computed; the drill
  is not reproducible. Fix: §2.4 injection_plan with
  timestamps.
- **No conformance ladder.** Drills are graded binarily
  pass/fail; low-performance drills on `safety`-family
  onboardings are not blocked. Fix: §2.10 `L0 / L1 / L2`; `L2`
  required for `safety`-family onboarding.
- **Catalogue / matrix feedback not captured.** Drill surfaces
  "the SLO definition is hard to interpret under pressure" but
  no feedback is captured. Fix: §2.8 agenda item 6; feedback
  logged into exercise-01 / exercise-02 next-revision pipeline.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. The `safety`-family scenarios in §2.7 read against
  the OWASP taxonomy via exercise-02's D2 bucket vocabulary;
  the drill's safety-breach scenario family uses the OWASP
  categories.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. The red-herring injection in
  §2.7 and the adversarial-origin scenarios (prompt-injection,
  data-poisoning) are categorised against ATLAS technique
  categories via exercise-02's D2 bucket vocabulary.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The MANAGE function supplies the drill's
  "validate the response-prioritisation substrate under load"
  binding; GOVERN supplies the independent-roster and
  conformance bindings; MEASURE supplies the scenario-SLO-
  reference binding.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: exercise-01 (ML SLI / SLO standard catalogue) — the
  drill's scenario cards reference exercise-01 SLO instances
  by ID; a scenario that cannot be mapped to a catalogue SLO
  is not scorable.
- Related: exercise-02 (ML incident severity matrix) — the
  drill scores whether the rotation applied the matrix's
  determination rule correctly, not whether it exercised
  free-hand judgement.
- Related: exercise-04 (portfolio postmortem template) — the
  drill's primary artefact is a postmortem-shaped document
  produced using exercise-04's template.
- Related: mod-406 exercise-02 (LLM-as-judge org policy) — the
  `safety`-family scenarios in §2.7 use the mod-406 judge as
  the measurement vehicle for the breach signal.
- Related: Google SRE "Wheel of Misfortune" — a practitioner
  convention for scheduled on-call drills; aligned in spirit
  with §2.1 definition. Practitioner reference, not an official
  standard.
- Learning file:
  `lessons/mod-408-portfolio-reliability-and-incident-command/exercises/exercise-03-multi-team-incident-command-drill.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
