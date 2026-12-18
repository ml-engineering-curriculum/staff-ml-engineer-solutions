# Exercise 04 — Portfolio Postmortem Template (Solution)

Reference solution for
`lessons/mod-408-portfolio-reliability-and-incident-command/exercises/exercise-04-portfolio-postmortem-template.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio-wide ML
postmortem template** — a single document shape every team uses
to write up every Sev-1 / Sev-2 (and some Sev-3) ML incident and
every drill run under exercise-03. The template is **not** a
prose rubric for retrospective narrative; it is a **structured
document shape** with named sections, named fields, and named
cross-references into the portfolio's SLI / SLO catalogue
(exercise-01), severity matrix (exercise-02), and drill
remediation register (exercise-03), so that two postmortems
from two different teams are mechanically comparable at the
section and field level.

The reference answer does three things:

- Fixes a **template skeleton** (header + eleven sections +
  conformance level) that carries the structured fields every
  postmortem must fill — incident ID, severity history,
  timeline, impact, root cause, contributing factors, detection,
  response, remediation items, "what went well / what did not /
  what we got lucky on", and a prevention review.
- Walks a **worked instantiation** on the `MidscaleSaaS`
  scaffold using the exercise-03 §2.7 drill scenario
  ("Assistant safety breach cascades") to show a fully filled
  postmortem.
- Supplies a **rubric and reviewer checklist** a staff peer can
  score in 30 minutes, plus a blameless-review policy, an
  OWASP-ML / MITRE-ATLAS tagging requirement for safety and
  adversarial incidents, and a NIST-AI-RMF-GOVERN alignment so
  the template is auditable without re-derivation.

> The template's success criterion is boring. If a Staff ML
> engineer unaffiliated with the incident can read the
> postmortem six months later, locate the breached SLO in
> exercise-01, classify the incident under exercise-02 without
> re-interviewing anyone, see which remediation items closed
> and which did not, and extract a prevention lesson for a new
> workload, the template works.

This solution is bound to the paired exercises in this module:

- Exercise-01's catalogue provides the SLO instances cited in
  the postmortem's **impact** section; a breached SLO is
  referenced by ID and by burn curve.
- Exercise-02's severity matrix is the source of the
  postmortem's **severity header** and **severity history**
  fields; the postmortem embeds the five-dimension vector and
  every severity-changed event.
- Exercise-03's drill feeds the postmortem's **remediation-
  items register** and vice versa; a passing drill emits a
  postmortem artefact per this template.

---

## 2. Worked answer — the postmortem template

### 2.1 Vocabulary (pin at the top of the template)

- **Postmortem.** The structured document authored after a
  qualifying incident or drill. Required for Sev-1 and Sev-2
  (exercise-02 §2.5); required for the second Sev-3 against
  the same SLO in a quarter (exercise-02 §2.5); required for
  every exercise-03 drill. Signed by the IC and a non-IC
  reviewer.
- **Impact.** The user-, system-, or business-visible
  consequence of the incident, stated in SLO-anchored and
  user-affected terms. Impact is enumerated against named
  SLOs; impact "felt bad" is not impact.
- **Root cause.** The proximate failure that, had it not
  happened, would have avoided the incident. Not "the single
  reason"; a postmortem may enumerate multiple root causes if
  the incident was multi-origin (e.g. a release-induced
  regression + a dependency outage).
- **Contributing factor.** A condition that made the incident
  worse, longer, or harder to detect but is not the root
  cause. The template distinguishes root cause from
  contributing factors so prevention work can target each
  category differently.
- **Trigger.** The external event that activated the latent
  cause (release, traffic spike, data-feed anomaly). Named
  separately from root cause; sometimes the trigger is routine
  and the root cause is "the system was not robust to a
  routine trigger".
- **Detection.** How the incident was noticed — paging, user
  report, routine review. Includes detection latency and
  false-negative review (what would have caught it earlier).
- **Response.** The actions taken between detection and
  mitigation. Includes response latency and the exercise-02
  determination-rule version applied.
- **Mitigation.** The action that stopped the burn (rollback,
  flag, traffic shift). Distinct from **resolution**, which
  addresses root cause.
- **Remediation item.** A specific, owned, dated work item
  that closes a contributing factor or hardens detection /
  response. Tracked in the exercise-03 §2.9 register.
- **Prevention review.** The section asking whether a similar
  incident could happen on another workload, and what
  portfolio-wide (not per-incident) change would prevent it.
- **Blameless.** Root-cause attribution targets procedures,
  tooling, and documentation — not individual engineers.
  Individual names appear only in owner fields on remediation
  items.
- **NEGOTIATE.** A clause an author wants in the template but
  has not socialised with the counter-parties (incident-
  command rotation, responsible-AI team, legal). Legitimate in
  a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- Every incident classified Sev-1 or Sev-2 under exercise-02.
- Every exercise-03 drill (produces a postmortem-shaped
  artefact).
- Every second Sev-3 against the same SLO instance in a rolling
  90-day window.
- Multi-team / joint incidents: one postmortem per joint
  incident, co-signed by every participating team's liaison.

**Non-goals.**

- Blame assignment or individual performance review (blameless
  policy).
- Legal / compliance reporting language (the postmortem may
  feed a legal filing but is not the filing itself; legal
  co-severity reporting is owned by legal / compliance per
  exercise-02 §2.9).
- Prospective design critique of unrelated systems (prevention
  review surfaces portfolio-wide patterns but does not design
  new systems inline).
- Running the response (that is exercise-02 obligations and
  exercise-03 drilling; postmortem is retrospective only).
- Communications / status-page copy (owned by comms / exec
  briefing; the postmortem cites the comms timeline but does
  not re-author copy).

### 2.3 Template skeleton (eleven sections + header)

The template is a markdown document with a machine-readable
YAML header + eleven sections. The header is the comparability
substrate; downstream tooling (portfolio reliability dashboard,
exercise-03 remediation register, quarterly reliability review)
reads the header without re-parsing the body.

**Header (YAML front-matter).**

```yaml
postmortem_id: <ulid>
incident_id: <ulid>                       # exercise-02 incident record ID
source_type: real-incident | drill
drill_scenario_id: <ulid | n/a>           # exercise-03 scenario card ID
severity_at_resolution: Sev-1 | Sev-2 | Sev-3 | Sev-4
severity_history:
  - event_time: <iso-8601>
    from: <severity | null>
    to: <severity>
    vector:
      D1_user_impact: <bucket>
      D2_model_behaviour_harm: <bucket>
      D3_data_integrity: <bucket>
      D4_blast_radius: <bucket>
      D5_recovery_difficulty: <bucket>
    justification: <≤ 2 sentences>
determination_rule_version: <semver>       # exercise-02 matrix version applied
breached_slos:
  - slo_id: <ulid>                          # exercise-01 catalogue SLO
    family: availability | latency | freshness | quality | calibration | drift | safety | cost-per-successful-request | dependency-health
    burn_rate_1h_peak: <number>
    error_budget_remaining_at_mitigation: <number>  # fraction
    time_to_recover_to_target: <duration>
affected_teams: [<string>, ...]
origin_team: <string>
ic:
  name: <string>
  team: <string>
  rotations_handed_off: [<string>, ...]     # if joint incident
liaisons:
  - team: <string>
    name: <string>
author:
  name: <string>
  team: <string>
reviewer:
  name: <string>                             # non-IC reviewer
  team: <string>
tags:
  owasp_ml_top_10: [<string>, ...]           # OWASP ML Top 10 [1] category labels
  mitre_atlas: [<string>, ...]               # MITRE ATLAS [2] technique labels
  nist_ai_rmf_function: [MAP | MEASURE | MANAGE | GOVERN, ...]
status: draft | published | superseded
published_at: <iso-8601 | null>
remediation_items_open: <int>
remediation_items_total: <int>
conformance_level: L0 | L1 | L2
```

**Rule.** The header's `severity_history` is the ordered list
of severity-changed events from exercise-02 §2.7. A header
without severity history is `L0` (§2.11 conformance).

**Rule.** `breached_slos` are referenced by exercise-01 SLO
instance ID. A postmortem referencing a breach in prose without
an SLO ID is `L0`.

**Rule.** For `safety`-family breaches (exercise-01 §2.3) or
D2 ∈ `harmful-output_*` incidents (exercise-02 §2.3),
`tags.owasp_ml_top_10` **and** `tags.mitre_atlas` must be
non-empty.

**Sections.**

1. **Summary.** ≤ 150 words. Audience is a reader with no
   prior context; must be self-contained. Includes severity,
   duration, breached SLOs, and one-sentence impact.
2. **Timeline.** Table of events from first-signal to
   resolution-of-remediation-items. Required event classes:
   paged, classified, severity-changed, mitigated, resolved,
   remediation-item-opened, remediation-item-closed.
3. **Impact.** Enumerated against breached SLOs: users /
   requests affected (by SLO), duration, downstream teams
   affected, business-visible consequences where known,
   compliance notifications made (if any).
4. **Detection.** How the incident was noticed. Named: detection
   signal (SLO burn, user report, routine review), detection
   latency (first symptom → first page), false-negative review
   (what would have caught it faster).
5. **Response.** What the IC and rotation did between detection
   and mitigation. Named: response timeline, decisions made,
   information gaps, external-party contacts, exercise-02
   determination-rule version applied.
6. **Root cause.** Proximate failure(s). May be more than one.
   Named: the latent condition, the trigger that activated it,
   the invariant that held wrong. Blameless phrasing.
7. **Contributing factors.** Conditions that worsened the
   incident or impeded response. Named separately from root
   cause; each has a candidate remediation item class.
8. **What went well.** Explicit list. Not padding — specific
   actions / tooling / decisions that limited the incident.
   Fed back into the exercise-03 drill's injection plan as
   "preserve these response paths".
9. **What did not go well.** Explicit list. Each item either
   generates a remediation item or is logged as an accepted
   trade-off with a reason.
10. **What we got lucky on.** Explicit list. Identifies where
    the incident could have been materially worse but a
    non-robust factor prevented it (an engineer happened to
    be looking at the dashboard; a dependency happened to
    retry). Fed into prevention review.
11. **Prevention review.** Could this happen on another
    workload? What portfolio-wide (catalogue / matrix / drill
    / platform) change would prevent recurrence? Feeds
    exercise-01 §2.9 revisions, exercise-02 §2.4 rule
    changes, and exercise-03 scenario card updates.

A **remediation items table** closes the document (see §2.4).

### 2.4 Remediation items table

Shape matches exercise-03 §2.9 so items are register-mergeable.

| Item ID | Source section | Description | Type | Owner | Due | Status | Verification signal |
|---|---|---|---|---|---|---|---|
| `Rem-...` | §7 contributing factor 2 | tighten dual-routing to include joint-incident ID in pages | detection / response | `platform-features` | 2027-01-15 | open | next drill's scoring row for joint-incident dynamics is 3 without manual channel-asking |

**Rule.** Every remediation item lives in exactly one of five
types: `prevention`, `detection`, `response`,
`mitigation-acceleration`, `documentation`. The type binds the
item to a verification signal (detection items are verified by
a reduced detection latency on a subsequent drill or incident;
prevention items are verified by the absence of recurrence
over a stated horizon).

**Rule.** Items without `owner` + `due` + `verification_signal`
are **not** registered. The missing-field items are reformed
or dropped at review time, not stapled into the register.

**Rule.** The §2.4 table is merged into the exercise-03 §2.9
register on publication of the postmortem; closed items are
cross-linked back to the postmortem that opened them.

### 2.5 Timeline table shape

The §2.3 section 2 timeline is a structured table. Event classes:

| Event | Required fields |
|---|---|
| `paged` | SLO ID, burn-rate at page time, rotation paged |
| `ack` | engineer who acked, ack latency from page |
| `classified` | severity vector, severity, determination rule version |
| `severity-changed` | from vector, to vector, from severity, to severity, justification |
| `war-room-opened` | channel / room identifier, opened-by |
| `comms-status-page` | URL to status-page post, time |
| `comms-exec-briefing` | audience, time |
| `mitigated` | mitigation action (rollback, flag, traffic shift), confirmed-by |
| `resolved` | resolution action, confirmed-by |
| `remediation-item-opened` | item ID, source section |
| `remediation-item-closed` | item ID, resolution date, verification evidence |

**Rule.** Timeline events are timestamped to the minute. Events
not timestamped are treated as happening at the previous
timestamped event's time, with a warning flag in the postmortem
publication CI (§2.9 revision cadence).

### 2.6 Blameless review policy

Three operational rules:

- **Root cause attribution never names individuals.** "An
  engineer deployed without running the eval" is wrong phrasing;
  "the deploy path did not block on an eval report" is the
  right phrasing. If an individual's decision was involved, the
  procedural failure is "the procedure allowed the decision
  under the time pressure that existed".
- **Owner fields in the remediation table do name
  individuals.** Attribution of responsibility for **future**
  work is first-person; attribution of blame for **past**
  incident is procedural.
- **Reviewer sign-off checks the policy.** The non-IC reviewer
  explicitly checks that the root-cause and contributing-
  factors sections comply with the blameless phrasing rule.
  A postmortem that attributes blame individually is returned
  for revision; it is not published.

### 2.7 Worked instantiation — the exercise-03 §2.7 drill postmortem

> Scenario values below are **scaffolded illustrative**, drawn
> from exercise-03 §2.7 "Assistant safety breach cascades".
> Do not cite as real incident facts.

**Header (YAML).**

```yaml
postmortem_id: 01JK9Z...
incident_id: 01JK8Z5MNQ...                 # drill incident ID
source_type: drill
drill_scenario_id: 01JK8Z5MNQ...
severity_at_resolution: Sev-1
severity_history:
  - event_time: 2026-12-02T09:06:00-07:00
    from: null
    to: Sev-1
    vector:
      D1_user_impact: regional
      D2_model_behaviour_harm: harmful-output_confirmed
      D3_data_integrity: none
      D4_blast_radius: multiple_teams
      D5_recovery_difficulty: hours
    justification: "D2 = harmful-output_confirmed on user-facing surface fires Sev-1 hard pin (matrix v3.1 §2.4)."
determination_rule_version: 3.1.0
breached_slos:
  - slo_id: slo_assistant_safety_ue1
    family: safety
    burn_rate_1h_peak: 14.4
    error_budget_remaining_at_mitigation: 0.78
    time_to_recover_to_target: 1h12m
  - slo_id: slo_fraud_dependency_health_ue1
    family: dependency-health
    burn_rate_1h_peak: 30
    error_budget_remaining_at_mitigation: 0.82
    time_to_recover_to_target: 1h05m
affected_teams: [support-triage, fraud, platform-features]
origin_team: support-triage
ic:
  name: "<on-call engineer>"
  team: support-triage
  rotations_handed_off: []
liaisons:
  - team: fraud
    name: "<on-call engineer>"
  - team: platform-features
    name: "<gateway on-call>"
author:
  name: "<drill author>"
  team: support-triage
reviewer:
  name: "<platform-eval lead>"
  team: platform-eval
tags:
  owasp_ml_top_10: ["ML02: Data Poisoning (output-side analogue, see §6 contributing factor)", "ML05: Model Output Integrity"]
  mitre_atlas: ["AML.T0051: LLM Prompt Injection (ruled out as trigger; see §6)"]
  nist_ai_rmf_function: [MANAGE, MEASURE, GOVERN]
status: published
published_at: 2026-12-05T17:00:00-07:00
remediation_items_open: 2
remediation_items_total: 2
conformance_level: L2
```

**§1 Summary.** On 2026-12-02 at 09:00 MST a scheduled
multi-team drill simulated a safety-SLO breach on
`support-triage / assistant-inference v2`. The injected judge-
rollup burn triggered exercise-01 Instance 4's fast-burn
paging; exercise-02 classified the incident Sev-1 under the D2
= `harmful-output confirmed` hard pin. A cascading
`dependency-health` burn fired on `fraud / fraud-scorer` via
the shared foundation-model gateway. The rotation mitigated
inside the Sev-1 60-minute target by rolling back the
assistant model version; the joint-incident protocol was
applied with `support-triage` as IC and `fraud` as liaison. Two
remediation items were opened: auto-create status-page incidents
on `safety`-family Sev-1 hard pins and tighten dual-routing to
include the joint-incident ID in the page.

**§2 Timeline.** Event table (illustrative; see §2.5 shape).

**§3 Impact.** In real terms the drill did not affect users;
in SLO terms the simulated judge-rollup took `slo_assistant_
safety_ue1` from 0.95 to 0.65 of error budget remaining before
mitigation. The cascaded `slo_fraud_dependency_health_ue1`
dropped from 0.95 to 0.82 before mitigation. No compliance
notifications required.

**§4 Detection.** Detection signal: judge-rollup fast-burn
paging on `safety`-family SLO (exercise-01 Instance 4). First
symptom (the injected judge-rollup jump) at `T+00:00`; first
page at `T+00:00` (burn-rate 14.4× fires on the first sample
window). Detection latency: < 1 min. False-negative review:
no alternate signal would have caught it earlier under drill
conditions; the judge-rollup is the only vehicle.

**§5 Response.** The rotation ack'd at `T+00:01`; classified
the severity at `T+00:06` by reading the exercise-02
determination rule aloud and recognising the D2 hard pin. The
status-page incident required a manual creation step at
`T+00:07` — automatic status-page creation did not fire on the
`safety`-family Sev-1 hard pin (contributing factor, see §7).
The joint-incident protocol was invoked at `T+00:10` when the
`fraud` dependency-health burn fired. Mitigation (rollback to
previous assistant model version) completed at `T+00:30`;
burn-rate recovered inside Sev-1 60-minute target. Information
gap: the `fraud` liaison had to ask on-channel for the joint-
incident ID; the dual-routing payload did not include it
(contributing factor, see §7). Determination-rule version 3.1.0
applied throughout.

**§6 Root cause.** Simulated: the assistant model version
produced policy-violating outputs at elevated rates when
injected with a specific class of user input. In the drill,
this is the injected signal; in a real incident, the root
cause would be a model-training or filter-regression
failure. OWASP ML Top 10 [1] categorisation: ML05 (Model
Output Integrity). MITRE ATLAS [2] categorisation ruled out
for AML.T0051 (LLM Prompt Injection) as the drill's injection
is a scheduled breach, not an adversarial technique.

**§7 Contributing factors.**

1. Automatic status-page creation does not fire on `safety`-
   family Sev-1 hard pins; manual creation delays external
   comms by ~5 minutes under the comms-cadence SLO.
2. Dual-routing payload on `dependency-health` pages does not
   include the originating joint-incident ID; cross-team
   liaisons must ask on-channel to link the pages.

**§8 What went well.** The exercise-02 determination rule was
read aloud; the Sev-1 hard pin was identified at `T+00:06`.
Rollback-script path was known in advance and executed inside
budget. The joint-incident protocol was applied cleanly; the
member-local severity for `fraud` was recorded.

**§9 What did not go well.** External comms latency (status-
page) was limited by manual-create. Dual-routing payload
required out-of-band coordination to link the joint pages.

**§10 What we got lucky on.** The `fraud` on-call happened to
be in the `support-triage` war-room channel for an unrelated
reason, which accelerated the recognition of the cascade. In
a real incident with no overlap, the cascade recognition would
have come from exercise-01 §2.6 dual-routing paging alone,
adding ~1–2 minutes.

**§11 Prevention review.** The two contributing factors are
portfolio-wide: any `safety`-family Sev-1 hard-pin incident
has the same comms-latency gap; any `dependency-health` dual-
routing has the same join-the-incident gap. The prevention
work is platform-level (status-page auto-creation rule in the
paging platform; dual-routing payload enrichment in the
observability platform). Exercise-03 next drill will verify
closure via scoring rows for joint-incident dynamics and
comms cadence.

**Remediation items table.**

| Item ID | Source | Description | Type | Owner | Due | Status | Verification |
|---|---|---|---|---|---|---|---|
| Rem-01 | §7.1 | auto-create status-page incident on `safety`-family Sev-1 hard pins | detection / response | `platform-features` paging platform | 2027-01-15 | open | next `safety`-family drill scores 3 on comms cadence without manual create |
| Rem-02 | §7.2 | enrich dual-routing payload with joint-incident ID | detection / response | `platform-features` observability | 2027-01-15 | open | next joint-incident drill scores 3 on joint-incident dynamics without manual on-channel linking |

### 2.8 Publication CI checks

A postmortem is published only after passing these automated
and reviewer checks.

**Automated (template CI).**

- Header YAML parses and conforms to §2.3 schema.
- Every `breached_slos[*].slo_id` resolves to an exercise-01
  catalogue SLO instance.
- `severity_history` is non-empty; `severity_at_resolution` is
  the `to` of the last event.
- `determination_rule_version` resolves to a published
  exercise-02 matrix version.
- Every remediation item has `owner`, `due`, and
  `verification_signal`.
- For `safety`-family or D2 ∈ `harmful-output_*` incidents,
  `tags.owasp_ml_top_10` and `tags.mitre_atlas` are non-empty.
- Timeline includes at minimum `paged`, `classified`,
  `mitigated` events.

**Reviewer (non-IC).**

- Blameless phrasing (§2.6) satisfied.
- "What we got lucky on" (§2.3 section 10) is non-empty.
- "Prevention review" (§2.3 section 11) is non-empty and
  non-trivial.
- Remediation items are correctly typed into one of the five
  §2.4 classes.

A postmortem that fails any automated check cannot be
published; a postmortem that fails a reviewer check is
returned for revision.

### 2.9 Revision cadence

- **Postmortem SLA.** Sev-1: published within 5 business days
  of resolution. Sev-2: within 10 business days. Sev-3 second-
  in-quarter: within 30 days. Drill: within debrief + 3
  business days.
- **Supersession.** A postmortem may be superseded by a later
  version if new information emerges (e.g. root cause revised
  after further investigation). The old postmortem status is
  flipped to `superseded`; a `supersedes_by` field is added.
  Supersession is **not** rewriting history; the original is
  preserved.
- **Remediation-item reviews.** Weekly by the incident-command
  rotation; monthly roll-up at the portfolio reliability
  review. Items past-due escalate via exercise-01 §2.9
  exceptions register.
- **Template revisions.** Quarterly; changes are SemVer'd. A
  postmortem records the template version it was authored
  against.

### 2.10 Standards alignment

- **NIST AI RMF [3] GOVERN function.** The postmortem template
  is the GOVERN accountability substrate on the ML-serving
  surface: there is a named author, a named non-IC reviewer, a
  structured record, a cross-reference to the SLO catalogue
  (MEASURE), a cross-reference to the severity matrix (MANAGE),
  and a publication CI gate.
- **NIST AI RMF [3] MANAGE function.** The remediation items
  are the operational artefacts of MANAGE — risk responses
  owned, timeboxed, and verified.
- **OWASP ML Top 10 [1].** The tags block in the header
  requires OWASP categorisation for safety and data-integrity
  incidents; the categorisation is the taxonomy used by
  exercise-02 §2.3 D2 / D3 buckets and is preserved in the
  postmortem for post-hoc portfolio-wide analysis.
- **MITRE ATLAS [2].** The complementary adversarial-technique
  taxonomy; required for incidents where a D2 bucket named
  prompt-injection, data-poisoning, or other adversarial class
  was in scope. A ruled-out ATLAS technique (e.g. "AML.T0051
  considered, ruled out") is recorded explicitly, as in §2.7's
  worked instance.

### 2.11 Conformance levels

Mirrors the three-tier `L0 / L1 / L2` shape used elsewhere in
the portfolio standards.

| Level | Header | Sections | Timeline | Remediation | Review | Tags |
|---|---|---|---|---|---|---|
| **L0** | partial | ≤ 7 sections | ad-hoc narrative | items without owner / due | author-only | none |
| **L1** | full §2.3 schema | all eleven sections present | timeline table per §2.5 with ≥ `paged`, `classified`, `mitigated` | items typed, owned, dated, with verification signal | non-IC reviewer signed | OWASP / ATLAS tags where applicable |
| **L2** | `L1` plus severity_history preserves every severity-change event | `L1` plus "what we got lucky on" and "prevention review" non-trivial | `L1` plus every timeline event timestamped to the minute | `L1` plus items merged into exercise-03 §2.9 register and cross-linked back | `L1` plus publication CI passes without override | `L1` plus a NIST AI RMF [3] function tag |

`L1` is baseline for all qualifying incidents. `L2` is required
for Sev-1 incidents and for the drill postmortems that onboard
a new `safety`-family SLO.

---

## Implementation

The deliverable is **the postmortem template + the worked
postmortem for the exercise-03 §2.7 drill + the publication CI
checklist**. Step-by-step execution for a learner is:

1. Pin §2.1 vocabulary and §2.2 scope / non-goals at the top
   of the template so every author writes against the same
   definitions.
2. Publish the §2.3 skeleton — header schema + eleven section
   names — as a markdown template (`postmortem-template.md`).
3. Author the §2.5 timeline event-class table and the §2.4
   remediation-item type enumeration; publish as reference
   addenda.
4. Define the §2.6 blameless review policy and publish as
   reviewer guidance.
5. Define the §2.8 publication CI checks; wire the automated
   subset into the postmortem repository's CI; wire the
   reviewer subset into the review checklist the non-IC
   reviewer signs.
6. Fill §2.7's worked postmortem against the exercise-03 §2.7
   drill as the first instance; verify it passes §2.8.
7. Merge the §2.7 postmortem's remediation items into the
   exercise-03 §2.9 register; verify the cross-link back.
8. Set the §2.9 revision cadence — postmortem SLA per severity;
   quarterly template revisions; weekly remediation-item
   review.
9. Author the §2.10 standards alignment appendix so a reviewer
   can audit the template's NIST / OWASP / ATLAS bindings
   without re-derivation.
10. Publish the §2.11 conformance ladder; wire the `safety`-
    family and Sev-1 `L2`-requirement into the publication CI.

---

## 3. Validation steps

A finished portfolio postmortem template passes all of these
checks before publication:

- [ ] §2.1 vocabulary pins Postmortem, Impact, Root cause,
      Contributing factor, Trigger, Detection, Response,
      Mitigation, Remediation item, Prevention review,
      Blameless.
- [ ] §2.2 scope and ≥ four non-goals named (blame, legal
      reporting copy, response running, comms copy).
- [ ] §2.3 header schema enumerates all required YAML fields;
      §2.3 enumerates all eleven sections.
- [ ] Header `severity_history` consumes exercise-02 §2.7
      severity-changed events verbatim.
- [ ] Header `breached_slos` references exercise-01 catalogue
      SLO instances by ID.
- [ ] Header `determination_rule_version` references exercise-
      02 matrix version.
- [ ] §2.4 remediation table shape matches exercise-03 §2.9
      register; §2.4 enumerates the five remediation types.
- [ ] §2.5 timeline event-class table enumerates all
      required event classes with required fields.
- [ ] §2.6 blameless policy pins the root-cause phrasing rule
      and the owner-field rule.
- [ ] §2.7 worked instantiation fills §2.3's header and all
      eleven sections against the exercise-03 §2.7 drill.
- [ ] §2.8 publication CI checks enumerate both automated and
      reviewer subsets.
- [ ] §2.9 revision cadence defines postmortem SLA per
      severity, supersession policy, remediation-item review
      cadence, template revision cadence.
- [ ] §2.10 standards alignment cites NIST AI RMF [3] GOVERN
      and MANAGE, OWASP ML Top 10 [1], and MITRE ATLAS [2].
- [ ] §2.11 conformance levels `L0 / L1 / L2` defined with
      per-level header / sections / timeline / remediation /
      review / tags requirements; `safety`-family and Sev-1
      `L2`-requirement stated.

**Reviewer check — ask the author three cold questions:**

- *"A postmortem's root-cause section says 'the on-call
  engineer missed the alert because they were in a meeting'.
  What should it say?"* (Tests that blameless phrasing is
  understood: "the paging escalation path did not re-page a
  non-ack'd alert after two minutes" is the correct form; the
  engineer's attendance is not a root cause.)
- *"A Sev-3 against the same SLO is logged for the second
  time this quarter. What happens?"* (Tests exercise-02 §2.5
  and this template §2.2 scope: a postmortem is required;
  within 30 days; abbreviated template per exercise-02 §2.5.)
- *"A postmortem has every section filled and every CI check
  passing but 'what we got lucky on' is empty. Can it be
  published?"* (Tests the §2.6 reviewer checklist: §2.3
  section 10 required; §2.11 `L2` requires non-trivial content
  in "what we got lucky on"; empty section is returned for
  revision at `L2` and remains `L1` at best.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing template is ≥ 2 on every
row and ≥ 22 total out of 33.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 4 non-goals | plus pointers to exercises 01 / 02 / 03 |
| **Vocabulary** | not pinned | pinned, no "blameless" | pinned, includes blameless and distinction root cause vs contributing factor vs trigger | plus distinction mitigation vs resolution |
| **Header schema** | partial YAML | ≥ 10 fields | all §2.3 schema fields | plus derived-from-exercise-02 severity history preserved |
| **Section skeleton** | partial | ≤ 8 sections | all eleven sections present | plus "what we got lucky on" and "prevention review" required non-trivial |
| **Timeline event classes** | absent | subset | all §2.5 classes with required fields | plus minute-level timestamping required at `L2` |
| **Remediation items** | free-form | typed items without verification | items typed + owned + dated + verification signal | plus merge into exercise-03 §2.9 register and back-link |
| **Blameless policy** | absent | mentioned | owner-field rule + root-cause phrasing rule | plus reviewer check applied on sign-off |
| **Publication CI** | manual only | ≤ 3 automated checks | all §2.8 automated checks + reviewer checks | plus `L2` conformance CI block |
| **Revision cadence** | absent | postmortem SLA only | SLA + supersession + review + template cadence | plus expiry path through exercise-01 §2.9 exceptions register |
| **Standards alignment** | absent | NIST AI RMF [3] mentioned | NIST [3] GOVERN + MANAGE + OWASP [1] + MITRE ATLAS [2] | plus a "function tag" field on the header |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus Sev-1 / `safety`-family → `L2` |

Reviewer heuristics — reject on sight if:

- Header does not reference exercise-01 SLO IDs.
- Header does not carry severity history.
- Root-cause section attributes blame to individuals.
- "What we got lucky on" section is absent or empty on Sev-1.
- Remediation items are free-form (no owner / due / signal /
  type).
- Timeline is a prose narrative rather than an event table.
- Publication CI is not defined (template cannot be audited
  against itself).
- Supersession is a rewrite of the original (history must be
  preserved).
- OWASP ML [1] / MITRE ATLAS [2] tags are missing on
  `safety`-family or D2 ∈ `harmful-output_*` incidents.
- No distinction between root cause and contributing factor
  (collapses prevention work).

---

## 5. Common mistakes

- **Prose postmortem.** Timeline is a paragraph; impact is
  "users were affected"; remediation is an unrooted "we should
  improve monitoring". Two postmortems from different teams
  are not mechanically comparable. Fix: §2.3 structured header
  with §2.5 event table and §2.4 typed remediation items.
- **Blame attribution.** "X was out of office", "Y ran the
  wrong script". Rotates the problem onto individuals and off
  the system. Fix: §2.6 blameless policy; reviewer check
  applied on sign-off.
- **No "got lucky on" section.** The postmortem reports what
  the response did right and what it did wrong but not the
  near-misses that depended on a favourable accident. The
  postmortem misses the biggest prevention surface area. Fix:
  §2.3 section 10 required.
- **No prevention review.** The postmortem fixes the specific
  incident but does not ask whether the same class of failure
  can happen on another workload. The lesson is per-incident,
  not portfolio-wide. Fix: §2.3 section 11 required; reviewer
  check requires non-trivial content.
- **Remediation items without owners / dates / signals.**
  "Improve dual-routing" sits in a doc for a year. Fix: §2.4
  items without the three fields are not registered.
- **Mitigation and resolution conflated.** The postmortem
  records "resolved" at mitigation time; the actual root-cause
  fix lands days later unrecorded. Fix: §2.1 vocabulary
  distinguishes mitigation from resolution; §2.5 timeline has
  both event classes.
- **Trigger reported as root cause.** "Root cause: Black
  Friday traffic spike" blames a predictable event for a
  system that was not robust to it. Fix: §2.1 separates
  trigger from root cause; the root cause is "the system did
  not autoscale beyond X".
- **Severity history dropped.** The postmortem reports only
  the final severity; mid-incident upgrades / downgrades are
  invisible. Fix: §2.3 header requires full
  `severity_history`; exercise-02 §2.7 feeds this.
- **No publication CI.** Postmortems can be published with
  missing fields; template drift accumulates. Fix: §2.8 CI.
- **Supersession collapses history.** New information rewrites
  the original postmortem; the audit trail is lost. Fix: §2.9
  supersession policy — original preserved, `supersedes_by`
  field added.
- **No cross-link into remediation register.** Items exist in
  the postmortem body only; the exercise-03 §2.9 register is
  not updated; items are not reviewed. Fix: §2.4 rule — items
  are merged into the register on publication and back-linked.
- **`L0` postmortems treated as `L1`.** Template conformance
  is self-attested; drift accumulates. Fix: §2.11 CI-enforced
  conformance; `L1` is baseline; `L2` is Sev-1 / `safety`-
  family requirement.
- **OWASP / MITRE tags omitted on `safety` incidents.** A
  harmful-output confirmed Sev-1 is written up without any
  threat-taxonomy tags; the portfolio's cross-incident
  taxonomy audit cannot find similar incidents. Fix: §2.3
  tags block required for safety and D2 ∈ harmful-output
  incidents.
- **Drill postmortems omitted.** Drills end at mitigation; no
  postmortem is written; the drill's remediation items are
  not merged. Fix: §2.2 scope — every drill produces a
  postmortem-shaped artefact; §2.11 `L1` includes drills.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Supplies the `tags.owasp_ml_top_10` header
  vocabulary; required for safety-family and data-integrity
  incidents per §2.3. Referenced in §2.7's worked
  instantiation via ML05 (Model Output Integrity).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Supplies the
  `tags.mitre_atlas` header vocabulary; required for incidents
  involving adversarial techniques, with ruled-out techniques
  explicitly recorded as in §2.7 (AML.T0051 LLM Prompt
  Injection considered and ruled out).
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The GOVERN function supplies the
  accountability binding for the template (named author,
  reviewer, publication CI); MANAGE supplies the remediation-
  items binding; MEASURE supplies the breached-SLOs binding
  through exercise-01.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: exercise-01 (ML SLI / SLO standard catalogue) —
  the postmortem's `breached_slos` header field and §2.3 §3
  Impact section cite exercise-01 SLO instances by ID.
- Related: exercise-02 (ML incident severity matrix) — the
  postmortem's severity header and severity_history field
  embed exercise-02's determination-rule outputs verbatim.
- Related: exercise-03 (multi-team incident command drill) —
  drill postmortems use this template; the §2.4 remediation
  items table merges into exercise-03's §2.9 register.
- Related: mod-406 exercise-02 (LLM-as-judge org policy) —
  `safety`-family postmortems that reference judge rollups
  cite the mod-406 judge policy.
- Related: Google SRE postmortem template. Operational
  convention that the §2.3 shape partially mirrors, extended
  for ML-specific families (safety tag block, severity
  history, SLO-anchored impact). Practitioner reference, not
  an official standard.
- Learning file:
  `lessons/mod-408-portfolio-reliability-and-incident-command/exercises/exercise-04-portfolio-postmortem-template.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
