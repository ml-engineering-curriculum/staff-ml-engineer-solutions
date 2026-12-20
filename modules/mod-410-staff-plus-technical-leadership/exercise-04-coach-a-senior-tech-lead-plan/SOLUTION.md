# Exercise 04 — Coach a Senior Tech Lead Plan (Solution)

Reference solution for
`lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-04-coach-a-senior-tech-lead-plan.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **coaching plan for
a Senior tech lead** whom a Staff+ ML engineer is mentoring
toward Staff. The plan is not a performance-improvement plan
(PIP), not a one-off career conversation, and not a template
for the Staff+ engineer's own management chain to run. It is
a **running, versioned document** the Staff+ coach owns and
rereads every two weeks with the coachee, that structures:

- The Senior tech lead's current scope and the Staff-scope
  stretch dimensions the coaching surfaces.
- The specific deliberate-practice assignments across a
  four-to-six quarter horizon (same cadence as the
  portfolio roadmap, mod-410 ex-01).
- Observable signals — not impressions — the coach uses to
  decide the coachee is operating at Staff.
- The responsible-AI judgement dimension explicitly, so the
  coachee is being developed against the same substrate
  the hiring loop (mod-410 ex-03) screens for externally.
- Named failure modes in the coaching relationship itself
  (coach-as-ghost-author, coach-as-approver, coach-as-shadow-
  manager) and how to avoid them.

The reference answer does three things:

- Fixes a **coaching plan document shape** — header, scope
  snapshot, stretch dimensions, assignment ladder,
  observable-signal rubric, failure-mode watchlist, review
  cadence, conformance ladder.
- Walks a **worked instantiation** on the `MidscaleSaaS`
  scaffold — a Senior tech lead on the ranking team being
  coached toward Staff over an `H+0 … H+18` month horizon.
- Supplies a **rubric and reviewer checklist** a Staff+ peer
  and a people manager can use to confirm the plan is a
  coaching plan (and not a PIP in coaching clothing).

> The plan's success criterion is boring. If, six months
> into the plan, the coach can point to three deliverables
> the coachee led that the coach materially did not author
> or review line-by-line, and a non-coach Staff+ peer can
> look at those deliverables and independently classify
> the coachee as operating at Staff on the mod-410 ex-03
> hiring loop's dimensions, the plan works. If the coach's
> fingerprints are on every artefact or the non-coach peer
> cannot classify the coachee's level from the artefacts,
> the plan is not developing a Staff engineer; it is
> amplifying the coach.

This solution is bound to the module and its companions:

- **mod-410 exercise-01 (roadmap)** — coaching assignments
  pull from the roadmap's workstreams; a coachee's stretch
  assignment is a committed workstream they own.
- **mod-410 exercise-02 (RFC portfolio)** — one of the
  coaching ladder's stretch assignments is for the coachee
  to author an exec-audience RFC and run it to decision.
- **mod-410 exercise-03 (hiring loop)** — the coaching plan's
  observable-signal rubric aligns with the hiring loop's
  dimensions so the coachee is being developed against the
  same substrate a hiring panel would score them on.
- **mod-401 Staff ML role scope** — supplies the Staff-
  scope framing the coaching plan targets.
- **mod-408 exercise-03 (incident-command drill)** —
  incident-command practice is a routine stretch assignment
  for a Senior → Staff coachee.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the plan)

- **Coaching plan.** The versioned document the Staff+ coach
  owns and rereads biweekly with the coachee that structures
  stretch practice toward a target level. Not a PIP. Not a
  career ladder document. Not a performance review.
- **Coach.** The Staff+ ML engineer who owns the plan and
  the biweekly reread. Is **not** the coachee's people
  manager (except in explicitly flagged dual-hat cases; see
  §2.2 non-goals). The coach is a Staff+ peer or senior who
  has agreed to the coaching relationship explicitly.
- **Coachee.** The Senior tech lead whose growth the plan
  scaffolds. Must have consented to the plan; must co-own
  the biweekly reread; may step out of the plan at any time
  without penalty.
- **Stretch dimension.** A dimension of Staff-scope work
  the coachee is weak on or has limited exposure to (e.g.
  cross-team sequencing, exec-audience communication,
  responsible-AI judgement, portfolio-reliability drill
  leadership). The plan surfaces three to five such
  dimensions explicitly.
- **Assignment.** A specific piece of work the coachee
  takes on, owned end-to-end, that exercises one or more
  stretch dimensions. Not a side-project; not a shadow
  assignment. The coachee authors, owns, and ships; the
  coach reviews after, not during.
- **Observable signal.** A behaviour or produced artefact
  the coach can point to externally that evidences growth
  on a stretch dimension. Mirrors the hiring loop's
  (mod-410 ex-03) rubric anchors so the plan develops
  against the same substrate the hiring loop screens.
- **Reread.** The biweekly meeting between coach and
  coachee at which the plan is reread, stretch dimensions
  are reviewed, assignments are updated, signals are
  logged. ≤ 45 minutes; structured.
- **Failure mode.** A pattern that corrupts the coaching
  relationship (§2.7). Named explicitly so the coach can
  watch for them.
- **NEGOTIATE.** A stretch dimension or an assignment the
  coach wants but has not socialised with the coachee's
  people manager / the assignment's consumer team.
  Legitimate in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- A coaching plan for one Senior tech lead targeting Staff,
  over an `H+0 … H+18` month horizon.
- Three to five stretch dimensions, each with an
  assignment ladder and observable signals.
- A biweekly reread cadence with a structured agenda.
- A failure-mode watchlist with monthly self-check.
- A review cadence with the coachee's people manager (not
  a replacement for the people manager's one-on-one, but
  a bounded alignment check).

**Non-goals.**

- Performance improvement plan (PIP). A PIP is a different
  artefact owned by the people manager with HR. A coaching
  plan is **not** a PIP, even if a coachee is struggling;
  if the coachee is below current-level expectations, the
  people manager runs a PIP, and the coaching plan is
  paused or discontinued.
- Career-ladder document. The career-ladder document is
  owned by engineering management and is not re-authored
  here.
- Promotion packet. Promotion packets consume the plan's
  observable-signal log as evidence but the packet is
  authored at promotion time and is not the plan.
- One-on-one substitute. The coachee's people manager
  retains the one-on-one cadence. The coaching plan does
  not replace management; it runs alongside.
- Permission to assign work. The coach does not have
  staffing authority; stretch assignments are negotiated
  with the coachee's people manager before they land in
  the plan.
- Dual-hat coach-as-manager. If the coach is also the
  coachee's people manager, the plan carries an explicit
  `dual_hat: true` header field and a published boundary
  policy (what conversations are coaching, what are
  managerial). In the default case, the roles are
  separate.

### 2.3 Plan document shape

The plan is a markdown document with a machine-readable YAML
header + six sections.

**Header (YAML front-matter).**

```yaml
coaching_plan_id: <ulid>
coachee_id: <ulid-opaque>                        # the coachee's org record
coachee_current_level: Senior
coachee_target_level: Staff
coach_id: <ulid>                                 # the coach's org record
coach_level: Staff | Senior_Staff | Principal
dual_hat: <bool>                                 # true if coach is also people manager
dual_hat_boundary_policy_id: <ulid | null>
portfolio: <string>                              # e.g. MidscaleSaaS
version: <semver>                                # bumped on quarterly republication
published_at: <iso-8601>
horizon:
  active_window: <iso-8601-range>                # the next 4-6 quarters
stretch_dimensions:                              # 3-5
  - name: <string>
    description: <≤ 2 sentences>
    hiring_loop_binding: <dimension name from mod-410 ex-03>
assignment_count:
  active: <int>
  completed: <int>
  on-hold: <int>
observable_signals_logged: <int>
failure_modes_flagged: [<string>, ...]           # see §2.7
people_manager:
  name: <string>                                 # the coachee's people manager
  last_alignment_check: <iso-date>
reread_cadence: biweekly
coachee_consent:
  granted_at: <iso-date>
  can_exit_without_penalty: true
conformance_level: L0 | L1 | L2
status: active | paused | completed | discontinued
```

**Sections.**

1. **Scope snapshot.** The coachee's current scope and the
   target scope at Staff on this portfolio (e.g. "owns the
   ranking workload's SLO review; targets owning cross-
   team sequencing decisions on the gateway consolidation
   and leading at least one portfolio-reliability drill").
   Names what the coachee is not responsible for today
   and will be at Staff.
2. **Stretch dimensions.** Three to five, each bound to a
   hiring-loop dimension (mod-410 ex-03). Per dimension:
   current state, target state, barriers to growth.
3. **Assignment ladder.** For each stretch dimension, a
   ladder of three to four assignments from "coachee
   authors with coach's regular review" to "coachee leads
   with coach's post-hoc review only" to "coachee owns
   end-to-end with no coach involvement visible to
   external readers". Named assignments reference
   workstreams from mod-410 ex-01.
4. **Observable-signal rubric.** Anchors — mirroring the
   hiring loop's (mod-410 ex-03) rubric anchors — for what
   growth on each stretch dimension looks like. Observable,
   not impressionistic.
5. **Failure-mode watchlist.** The six named failure modes
   (§2.7) with a monthly self-check prompt per mode.
6. **Cadence.** Biweekly reread agenda + monthly people-
   manager alignment check + quarterly republication.

A **conformance level** (§2.11) closes the document.

### 2.4 Stretch dimensions — the 3-to-5 cut

A coaching plan with more than five stretch dimensions is a
job description, not a plan. Three to five is the band. The
reference approach for selecting them:

1. Start from the mod-410 ex-03 role scoping doc's four
   dimensions for Staff ML Engineer: `ml-system-design`,
   `eng-execution`, `cross-team-leadership`, `responsible-
   ai-judgement`.
2. Score the coachee on each against the hiring-loop's
   anchors (§2.4.2 of mod-410 ex-03). A coachee with ≥ `2`
   on a dimension by the Staff rubric is operating at
   Staff on that dimension; a coachee at `1` has stretch
   room; a coachee at `0` has substantial stretch room.
3. Stretch dimensions are those on which the coachee is
   at `0` or `1` and the role scoping doc requires ≥ `2`
   at Staff.
4. If more than five dimensions qualify, select the three
   to five that (a) the coachee can move on in the horizon
   and (b) the portfolio's workstreams can support
   assignments for.

**Rule.** `responsible-ai-judgement` is a required stretch
dimension for any Senior coachee operating on a user-facing
inference surface, regardless of current score. The surface
area at Staff for RAI judgement is wide; even a `2`-scoring
Senior has stretch room at Staff.

**Rule.** Each stretch dimension binds to exactly one
hiring-loop dimension via `hiring_loop_binding` in the
header.

### 2.5 Assignment ladder

Each stretch dimension gets a ladder of three to four
assignments. The ladder is ordered — not parallel. The
coachee advances rung by rung as observable signals (§2.6)
support advancement.

**Ladder shape.**

```yaml
stretch_dimension: <string>
rungs:
  - rung_id: <ulid>
    order: 1
    name: <string>
    description: <≤ 3 sentences>
    assignment_type: author-with-review | lead-with-post-hoc-review | own-end-to-end
    workstream_binding: <ulid | null>            # mod-410 ex-01 workstream ID
    rfc_binding: <ulid | null>                   # mod-410 ex-02 RFC ID
    other_binding: <string | null>               # e.g. mod-408 ex-03 drill role
    expected_signals: [<signal_id>, ...]         # from §2.6 rubric
    completion_criterion: <string>               # how coach knows this rung is done
    status: proposed | in-flight | completed | skipped
  - rung_id: <ulid>
    order: 2
    ...
```

**Rule.** The first rung is `author-with-review`; the last
is `own-end-to-end`. A ladder that stays at `author-with-
review` across every rung is not a coaching ladder; it is a
review relationship.

**Rule.** No two stretch dimensions share the same rung
assignment. Each assignment exercises one primary dimension
(and may exercise a secondary).

**Rule.** The `completion_criterion` is binary and
observable (artefact shipped, decision made, drill run), not
subjective ("coachee feels more confident").

**Rule.** The `workstream_binding` resolves to a mod-410
ex-01 workstream the coachee owns or co-owns; the
assignment is not invented outside the roadmap.

### 2.6 Observable-signal rubric

The rubric is the bridge between the plan and the hiring
loop. Anchors mirror mod-410 ex-03 §2.4.2 rubric anchors.

Shape — per stretch dimension:

```yaml
stretch_dimension: <string>
hiring_loop_binding: <string>                    # mirror
sub_dimensions:
  - name: <string>
    anchors:
      "0": <string>                              # not operating at Senior yet
      "1": <string>                              # operating at Senior
      "2": <string>                              # operating at Staff on this sub-dim
      "3": <string>                              # exceeding Staff on this sub-dim
signals_logged:                                  # observed during assignments
  - signal_id: <ulid>
    sub_dimension: <string>
    rung_id: <ulid>
    date: <iso-date>
    anchor_matched: <"0" | "1" | "2" | "3">
    behaviour_or_artefact: <string>              # what the coach actually saw
    external_evidence: <bool>                    # could a non-coach peer find this?
```

**Rule.** `anchor_matched: "2"` or `"3"` can advance a rung;
the signal must be `external_evidence: true` — a non-coach
peer can read the artefact (merged PR, published RFC, drill
log, closed workstream) and independently classify at that
anchor.

**Rule.** Signals that are coach-internal ("I noticed in a
one-on-one that the coachee framed the problem better") are
logged as `external_evidence: false` and may inform the
coach's assessment but cannot advance a rung on their own.

**Rule.** Advancement from `author-with-review` to `lead-
with-post-hoc-review` requires ≥ 3 `external_evidence: true`
signals at `anchor_matched ≥ "2"` on the stretch dimension.
Advancement from `lead-with-post-hoc-review` to `own-end-
to-end` requires ≥ 3 additional such signals from the
previous rung.

### 2.7 Failure-mode watchlist

Six named failure modes in the coaching relationship. The
plan carries a monthly self-check prompt for each.

1. **Coach-as-ghost-author.** The coach rewrites the
   coachee's artefact; the final artefact reads like the
   coach wrote it. Observable signal: diff between the
   coachee's last draft and the published artefact is >
   50 %. Monthly self-check: "Which of this month's
   coachee artefacts carry my fingerprints? If any, what
   was the coachee's draft and did I return it to them
   with feedback, or did I edit it myself?"
2. **Coach-as-approver.** The coach becomes the coachee's
   final reviewer on every artefact; the coachee ships
   nothing without the coach's sign-off. Observable: no
   artefact ships under `own-end-to-end` rung. Monthly
   self-check: "Have I been a required reviewer on
   decisions this month that the coachee should have led
   without me?"
3. **Coach-as-shadow-manager.** The coach has
   conversations with the coachee that belong to the
   people manager — performance, compensation,
   assignments to other work. Blurs the coach / manager
   boundary. Observable: coachee is unsure which
   conversation goes to whom. Monthly self-check: "What
   topics did I discuss with the coachee this month that
   should have gone to their people manager?"
4. **Plan-as-PIP.** The plan accumulates "coachee needs
   to improve" rows that read like underperformance notes,
   not stretch goals. Observable: ratio of weakness-
   framing to stretch-framing rows > 1:3. Monthly self-
   check: "If a non-coach peer read this plan today,
   would they read it as a PIP?"
5. **Assignment-as-hazing.** The ladder assigns the
   coachee the undesirable work the coach does not want
   to do, framed as "stretch". Observable: assignments
   rated by coachee as low-growth / low-visibility in the
   biweekly reread. Monthly self-check: "Are the
   assignments on this plan ones a Staff+ peer would
   accept as stretch, or are they the work no one else
   wants?"
6. **One-way plan.** The plan is authored and never
   rewritten; the coachee has no edit rights; the
   biweekly reread does not update the plan. Observable:
   plan version has not changed in two quarters.
   Monthly self-check: "What has the coachee changed in
   the plan this quarter? If nothing, is the plan still
   the plan?"

**Rule.** Any flagged failure mode is logged in the header's
`failure_modes_flagged` list; the plan cannot be published
at `L2` with an unresolved flagged failure mode.

### 2.8 Worked instantiation — `MidscaleSaaS` ranking-team
Senior coaching

> Names, dates, and assignment IDs below are **scaffolded
> illustrative**, consistent with the `MidscaleSaaS`
> scaffold used across this module. Do not cite as real
> coaching facts.

**Header.**

```yaml
coaching_plan_id: 01JMCOACH-001
coachee_id: 01JMCOACH-C001-opaque
coachee_current_level: Senior
coachee_target_level: Staff
coach_id: 01JMCOACH-COACH-001
coach_level: Staff
dual_hat: false
dual_hat_boundary_policy_id: null
portfolio: MidscaleSaaS
version: 2.0.0
published_at: 2026-12-18
horizon:
  active_window: 2027-01-01..2028-06-30
stretch_dimensions:
  - { name: "cross-team sequencing", hiring_loop_binding: "cross-team-leadership", description: "Lead a sequencing decision across two or more teams via an exec-audience RFC and run it to decision." }
  - { name: "responsible-ai judgement", hiring_loop_binding: "responsible-ai-judgement", description: "Own a user-facing inference surface's responsible-AI posture across MAP / MANAGE and a mod-409 ex-04 pre-launch gate pass." }
  - { name: "incident-command surface", hiring_loop_binding: "cross-team-leadership", description: "Serve as IC on a multi-team incident-command drill under the mod-408 ex-03 scenario bank." }
  - { name: "executive-audience communication", hiring_loop_binding: "cross-team-leadership", description: "Author and deliver a VP-audience RFC exec summary that passes the §2.5 exec-surface test in mod-410 ex-02." }
assignment_count: { active: 3, completed: 2, on-hold: 1 }
observable_signals_logged: 7
failure_modes_flagged: []
people_manager: { name: "<coachee-manager>", last_alignment_check: 2026-12-04 }
reread_cadence: biweekly
coachee_consent: { granted_at: 2026-09-10, can_exit_without_penalty: true }
conformance_level: L2
status: active
```

**§1 Scope snapshot.** The coachee currently owns the
ranking workload's SLO review and leads the ranking team's
weekly reliability check-in. At Staff on this portfolio,
the coachee would own portfolio-scope sequencing decisions
spanning ranking + gateway + retrieval, lead a portfolio-
reliability drill at least once per quarter, and carry
responsible-AI judgement for the ranking workload's user-
facing inference surface including a pre-launch gate pass
when ranking's next model generation ships.

**§2 Stretch dimensions (excerpt).**

- *Cross-team sequencing.* Current: participates in
  sequencing discussions led by the Staff+ coach; has not
  owned a decision across teams. Target: owns a sequencing
  RFC under mod-410 ex-02 and runs it to decision. Barriers:
  limited exposure to the exec-audience RFC template;
  limited exposure to the portfolio-review gate.
- *Responsible-AI judgement.* Current: completes safety
  evals when flagged; does not design the eval surface.
  Target: owns the ranking workload's RAI posture through
  a mod-409 ex-04 gate pass; can reason MAP / MEASURE /
  MANAGE substantively; cites OWASP ML [1] / MITRE ATLAS
  [2] when the scenario calls for it. Barriers: ranking
  has not had a pre-launch gate before; limited RAI
  reviewer exposure.
- *Incident-command surface.* Current: participates in
  incident response as a technical responder. Target: has
  served as IC on at least two mod-408 ex-03 drills
  spanning ranking + a sibling team. Barriers: has not
  led an incident; drill cadence is quarterly.
- *Executive-audience communication.* Current: authors
  engineer-to-engineer design docs. Target: has authored
  and delivered at least two VP-audience RFCs that
  passed the mod-410 ex-02 §2.5 exec-surface test.
  Barriers: limited prior exposure to VP-audience
  writing.

**§3 Assignment ladder (excerpt — `cross-team sequencing`).**

```yaml
stretch_dimension: cross-team sequencing
rungs:
  - { order: 1, name: "Author sequencing RFC for gateway + assistant workstreams", assignment_type: author-with-review, workstream_binding: 01JM1AWSTGT-001, rfc_binding: 01JMSEQ-002, completion_criterion: "RFC passes §2.5 exec-surface test with a non-drafting-room reviewer; coach reviews two drafts before in-review status.", status: completed }
  - { order: 2, name: "Run gateway-diversification bet RFC to decision", assignment_type: lead-with-post-hoc-review, workstream_binding: 01JM1AWSTGT-009, rfc_binding: 01JMBET-001, completion_criterion: "RFC reaches `decided` status with VP sign-off; coach reviews only the published version.", status: in-flight }
  - { order: 3, name: "Own portfolio-review gate sequencing agenda for one quarter", assignment_type: own-end-to-end, workstream_binding: null, rfc_binding: null, completion_criterion: "coachee runs the quarterly gate's sequencing-RFC review; coach is not present or is present only as a non-speaking observer.", status: proposed }
```

**§4 Observable-signal rubric (excerpt — `responsible-ai
judgement` → sub-dimension `RMF function reasoning`).**

```yaml
sub_dimension: RMF function reasoning
anchors:
  "0": "Does not frame RAI scenarios under NIST AI RMF [3] functions."
  "1": "Names MAP but does not use MEASURE / MANAGE / GOVERN in authored artefacts."
  "2": "In authored artefacts, frames the risk via MAP + MANAGE substantively; cites OWASP ML [1] or MITRE ATLAS [2] where applicable."
  "3": "In authored artefacts, uses all four functions coherently; names reversibility and kill criterion; influences downstream workstream posture (observable in roadmap updates)."
signals_logged:
  - { sub_dimension: "RMF function reasoning", rung_id: "R-rai-001", date: 2026-11-02, anchor_matched: "2", behaviour_or_artefact: "ranking model-card draft (`mc-ranking-v3`) frames MAP + MANAGE and cites OWASP ML05; published via mod-409 ex-03.", external_evidence: true }
  - { sub_dimension: "RMF function reasoning", rung_id: "R-rai-001", date: 2026-11-16, anchor_matched: "2", behaviour_or_artefact: "pre-launch gate dry-run (gate `gate-ranking-2027-Q1-dry`) exit note reasons on MEASURE via SLO burn-rate and MANAGE via risk-register entry.", external_evidence: true }
```

**§5 Failure-mode watchlist (excerpt — monthly self-check
log).**

```yaml
- month: 2026-11
  coach_self_check:
    coach_as_ghost_author: "Reviewed RFC 01JMSEQ-002 twice; returned with inline questions, not edits. Diff between coachee's last draft and published = 11 %. OK."
    coach_as_approver: "Not listed as a required reviewer on RFC 01JMBET-001. OK."
    coach_as_shadow_manager: "No compensation or performance discussions this month. OK."
    plan_as_pip: "Stretch-framing on every row; no weakness-framing rows. OK."
    assignment_as_hazing: "Rung-3 assignment reviewed in biweekly as high-growth by coachee. OK."
    one_way_plan: "Coachee added barrier note to responsible-ai dimension on 2026-11-09. OK."
```

**§6 Cadence (excerpt).** Biweekly reread on Thursdays
1500–1545; coachee drives the agenda through the first
15 min. Monthly people-manager alignment on the first
Friday; agenda: what rung the coachee is on per
dimension, what workstreams the coachee owns, any
staffing conflicts. Quarterly republication at the mod-410
ex-01 portfolio-review gate cadence.

### 2.9 Cadence and governance

- **Biweekly reread.** Coach + coachee, 45 min. Agenda:
  (1) coachee drives 15 min on how the last two weeks
  went against the active rungs; (2) coach asks questions
  about three observable-signal candidates and the coachee
  logs them if appropriate; (3) coach + coachee review
  the failure-mode watchlist checkboxes for the current
  month; (4) coach + coachee agree on the next two
  weeks' assignment focus.
- **Monthly people-manager alignment.** Coach + people
  manager, 30 min. **Not** a performance conversation.
  Agenda: current rung per dimension, workstream
  ownership, any staffing / scope conflicts. The coachee
  reviews the alignment notes after.
- **Quarterly republication.** Coach + coachee co-author
  the next version. Stretch dimensions may be rotated;
  rungs may be added; failure modes reviewed in depth.
  SemVer bumps.
- **Supersession.** Normal: at quarterly republication.
  Exceptional: on a `discontinue` trigger — coachee exits
  (coachee can exit without penalty at any time; that is a
  non-negotiable per §2.2); coach exits (coach-coachee
  mismatch); people manager escalates (coachee's level
  performance is below current-level expectations and a
  PIP is being initiated — the coaching plan pauses
  during a PIP).

### 2.10 Publication CI checks

A coaching plan is published only after passing these
automated and reviewer checks.

**Automated.**

- Header YAML parses and conforms to §2.3 schema.
- `coachee_consent.granted_at` is a non-null date before
  `published_at`.
- `stretch_dimensions` has 3–5 entries; each binds to a
  mod-410 ex-03 hiring-loop dimension.
- For a coachee on a user-facing inference surface,
  `responsible-ai-judgement` stretch dimension present.
- For each stretch dimension, §2.5 ladder has 3–4 rungs;
  first rung is `author-with-review`; last rung is `own-
  end-to-end`.
- Each rung's `completion_criterion` is non-empty and not
  a sentiment phrase ("feels confident").
- Each observable-signal rubric sub-dimension has anchors
  at every level `0 / 1 / 2 / 3`.
- `failure_modes_flagged` is consistent with the monthly
  self-check log — a flagged failure mode in the self-check
  must be listed in the header.
- `dual_hat: true` requires non-null
  `dual_hat_boundary_policy_id`.

**Reviewer (Staff+ peer + coachee + people manager).**

- The plan is not a PIP (Plan-as-PIP failure mode absent).
- The coachee has reviewed the plan and can state its
  stretch dimensions and rungs from memory.
- The people manager has signed the monthly alignment
  check and the alignment is current (≤ 45 days).
- `NEGOTIATE` clauses are resolved before publication.

### 2.11 Conformance levels

| Level | Header | Stretch dimensions | Ladder | Signals | Failure-mode watchlist | Cadence |
|---|---|---|---|---|---|---|
| **L0** | partial; consent implicit | 1–2 or > 5 | prose; no rung types | none | not named | monthly or less |
| **L1** | full §2.3 schema; consent recorded | 3–5 with hiring-loop bindings | 3–4 rungs per dimension with types | rubric with anchors at every level | 6 failure modes named with monthly self-check | biweekly reread + monthly alignment + quarterly republication |
| **L2** | `L1` plus SemVer'd supersession chain; dual-hat boundary policy if applicable | `L1` plus `responsible-ai-judgement` on user-facing-inference coachees | `L1` plus observable-signal gates on rung advancement | `L1` plus `external_evidence: true` required for advancement | `L1` plus flagged modes resolve before publication | `L1` plus quarterly republication at portfolio-review gate |

`L1` is baseline for a Staff+ coaching plan. `L2` is required
for a coachee operating on a user-facing inference surface
and for any dual-hat coach-manager relationship.

---

## Implementation

The deliverable is **the coaching plan document + the
worked instantiation + the publication CI checklist**.
Step-by-step execution for a learner:

1. Secure the coachee's explicit, written consent; record
   it in the §2.3 header.
2. Score the coachee against the mod-410 ex-03 hiring-loop
   dimensions; pick 3–5 stretch dimensions per §2.4.
3. Fill §2.5 ladders — 3–4 rungs per dimension; first
   rung `author-with-review`, last `own-end-to-end`.
4. Author §2.6 observable-signal rubrics mirroring mod-410
   ex-03 anchors; each sub-dimension has anchors at every
   level.
5. Author §2.7 failure-mode watchlist with monthly self-
   check prompts.
6. Publish §2.9 cadence — biweekly reread, monthly people-
   manager alignment, quarterly republication.
7. Wire §2.10 publication CI.
8. Run the plan for one quarter; log observable signals;
   log monthly self-checks.
9. Republish at the quarter boundary with SemVer bump; adjust
   stretch dimensions if coachee has moved to `2+` on a
   dimension and new stretch dimensions are indicated.
10. Promote to `L2` once observable-signal gates are
    enforced on rung advancement and failure-mode flags are
    clean.

---

## 3. Validation steps

A finished Senior-to-Staff coaching plan passes all of
these checks.

- [ ] §2.1 vocabulary pins Coaching plan, Coach, Coachee,
      Stretch dimension, Assignment, Observable signal,
      Reread, Failure mode.
- [ ] §2.2 scope and ≥ five non-goals named (PIP, career
      ladder, promotion packet, one-on-one substitute,
      staffing authority, dual-hat default).
- [ ] §2.3 header schema enumerates all required fields;
      coachee consent recorded; dual-hat boundary policy
      if applicable.
- [ ] §2.4 3–5 stretch dimensions with hiring-loop
      bindings; `responsible-ai-judgement` required on
      user-facing-inference coachees.
- [ ] §2.5 ladders have 3–4 rungs from `author-with-review`
      to `own-end-to-end`; `completion_criterion`
      observable per rung.
- [ ] §2.6 observable-signal rubric has anchors at every
      level; `external_evidence` gate on rung advancement.
- [ ] §2.7 failure-mode watchlist with monthly self-check
      per mode.
- [ ] §2.8 worked instantiation fills all sections against
      `MidscaleSaaS` Senior coaching case.
- [ ] §2.9 cadence defines biweekly reread + monthly
      alignment + quarterly republication; supersession
      policy; exit-without-penalty.
- [ ] §2.10 CI checks enumerate automated and reviewer
      subsets.
- [ ] §2.11 conformance levels `L0 / L1 / L2`; `L2`
      required for user-facing-inference coachees and
      dual-hat cases.

**Reviewer check — ask the coach three cold questions:**

- *"The coachee has been on `author-with-review` for every
  stretch dimension for three months. What is the
  diagnosis?"* (Tests §2.5 rule: a ladder that does not
  progress past `author-with-review` is a review
  relationship, not a coaching ladder. Diagnosis:
  observable signals are not being logged at
  `external_evidence: true`, or the coach is a required
  reviewer blocking advancement — check the §2.7 `coach-
  as-approver` self-check.)
- *"The coach rewrote the coachee's RFC before publication
  because the deadline was tight. The published artefact
  reads like the coach wrote it. Signal?"* (Tests §2.7
  `coach-as-ghost-author` failure mode: flag; diff > 50 %;
  signal is not external-evidence for the coachee;
  advancement is not supported. The plan must log this
  month's self-check accordingly.)
- *"The people manager initiates a PIP. What happens to
  the plan?"* (Tests §2.9 supersession: coaching plan
  pauses or is discontinued; the plan is not a PIP; the
  PIP is owned by the people manager with HR.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing plan is ≥ 2 on every
row and ≥ 22 total out of 33.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 5 non-goals | plus pointers to mod-410 ex-01 / 02 / 03 |
| **Vocabulary** | not pinned | pinned, no "stretch dimension" | pinned, includes coach, coachee, failure mode | plus distinction coaching vs managing vs PIP |
| **Header schema** | partial YAML | ≥ 10 fields | all §2.3 schema fields with consent + dual-hat policy | plus SemVer on quarterly republication |
| **Stretch dimensions** | absent or > 5 | 3–5 without hiring-loop bindings | 3–5 with bindings and barriers | plus `responsible-ai-judgement` required on user-facing-inference coachees |
| **Assignment ladder** | prose | rungs without types | 3–4 rungs with author / lead / own types | plus workstream and RFC bindings resolve |
| **Observable signals** | impressions | anchors at `3` only | anchors at every level | plus `external_evidence: true` gate on advancement |
| **Failure-mode watchlist** | absent | 1–2 modes named | 6 modes with monthly self-check | plus flagged modes resolve before `L2` publication |
| **Cadence** | ad-hoc | biweekly only | biweekly + monthly + quarterly | plus quarterly republication at portfolio-review gate |
| **Coachee autonomy** | not consented | consent implicit | consent recorded; exit-without-penalty | plus coachee drives 15 min of each biweekly reread |
| **Governance** | absent | NIST AI RMF [3] GOVERN mentioned | GOVERN cited for plan as accountability substrate | plus RAI dimension's anchors cite NIST [3] MAP / MANAGE and OWASP [1] / ATLAS [2] |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` | plus `L2` requirements for user-facing-inference and dual-hat |

Reviewer heuristics — reject on sight if:

- No recorded coachee consent.
- No exit-without-penalty clause.
- Plan is framed in weakness terms (reads as PIP).
- Fewer than 3 or more than 5 stretch dimensions.
- Ladder stays at `author-with-review` across every rung.
- Observable signals are impressions ("coachee seems more
  confident") rather than external-evidence artefacts.
- Failure-mode watchlist absent.
- Coach is also people manager and `dual_hat: true` is not
  declared, or declared with no boundary policy.
- `responsible-ai-judgement` stretch dimension absent on
  user-facing-inference coachee.
- Monthly people-manager alignment not recorded.

---

## 5. Common mistakes

- **Plan-as-PIP.** Weakness-framing dominates; the plan
  reads as "coachee needs to improve". Fix: §2.7
  `plan-as-pip` failure-mode check; §2.2 non-goal — a
  struggling coachee's growth is a PIP, which is owned by
  the people manager with HR.
- **Coach as ghost author.** Coach rewrites the coachee's
  artefacts; published artefacts have the coach's
  fingerprints. Coachee does not develop; coach's reach
  amplifies. Fix: §2.7 `coach-as-ghost-author`; §2.6
  `external_evidence: true` gate.
- **Coach as approver.** Coach is a required reviewer on
  every artefact; coachee ships nothing solo. Fix: §2.7
  `coach-as-approver`; §2.5 rung progression ends at
  `own-end-to-end`.
- **No coachee consent.** The coach "decided to coach" and
  started holding biweekly meetings without explicit
  consent. Fix: §2.3 header requires `coachee_consent`;
  §2.10 CI check.
- **Exit-with-penalty.** Coachee cannot leave the plan
  without reputational cost. Fix: §2.2 + §2.3 — exit-
  without-penalty is non-negotiable.
- **Dual-hat without boundary.** Coach is also people
  manager; no published boundary policy; coaching and
  performance conversations blur. Fix: §2.3 `dual_hat:
  true` + `dual_hat_boundary_policy_id`.
- **Impressions as signals.** "Coachee is thinking more
  clearly." Not observable; not auditable; not evidence
  for advancement. Fix: §2.6 anchors + `external_evidence`
  gate.
- **Signals coach-internal.** All signals are from the
  coach's one-on-one impressions; no external evidence.
  Fix: §2.6 rule — advancement requires `external_
  evidence: true` signals.
- **Ladder stays at review.** Every rung is `author-with-
  review`; coachee never operates solo. Fix: §2.5 rule
  — last rung is `own-end-to-end`.
- **Assignment as hazing.** Stretch assignments are the
  work no one else wants. Fix: §2.7 `assignment-as-
  hazing` self-check.
- **One-way plan.** Plan is authored and never updated;
  coachee has no edit rights. Fix: §2.7 `one-way-plan`
  self-check; §2.9 quarterly republication.
- **Plan outlives its utility.** Coachee reaches Staff on
  observable signals but the plan continues. Growth
  stalls under maintenance rather than new stretch. Fix:
  §2.9 — plan `status: completed` is a legitimate outcome;
  a new plan may be authored if coachee consents.
- **Responsible-AI judgement omitted.** User-facing-
  inference coachee; no RAI stretch dimension; coachee
  gets to Staff missing a dimension the hiring loop would
  have screened for. Fix: §2.4 rule.
- **Monthly alignment absent.** Coach never speaks to
  the coachee's people manager; staffing conflicts
  surface late. Fix: §2.9 monthly alignment.
- **No publication CI.** Plan drifts; stretch dimensions
  bloat; failure modes go unflagged. Fix: §2.10 CI.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Cited inside §2.6 observable-signal rubric
  anchors for `responsible-ai-judgement` as a signal the
  coachee uses OWASP ML categorisation in authored
  artefacts.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Cited inside §2.6
  rubric anchors for `responsible-ai-judgement` as a
  signal the coachee cites ATLAS where the scenario
  calls for it.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The GOVERN function supplies the
  accountability binding for the plan as a published
  artefact (named coach, named coachee, consent recorded,
  versioned, reviewed). The MAP / MEASURE / MANAGE
  functions are cited inside the §2.6 rubric for
  `responsible-ai-judgement` as the structure the coachee
  should use in authored artefacts.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: mod-401 Staff ML role scope — supplies the
  Staff-scope framing the coaching plan targets.
- Related: mod-410 exercise-01 (Multi-Quarter ML Program
  Roadmap) — stretch assignments bind to workstreams
  owned by the coachee.
- Related: mod-410 exercise-02 (Executive-Audience RFC
  Portfolio) — one of the stretch ladder's rungs is to
  author and run an exec-audience RFC to decision.
- Related: mod-410 exercise-03 (Staff+ Hiring Loop
  Calibration) — the §2.6 observable-signal rubric
  anchors mirror the hiring loop's rubric anchors so
  coaching develops against the same substrate the
  loop screens for.
- Related: mod-408 exercise-03 (Multi-Team Incident
  Command Drill) — the incident-command stretch
  dimension's assignments pull from the drill's scenario
  bank.
- Learning file:
  `lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-04-coach-a-senior-tech-lead-plan.md`
  (authoritative source for the exercise brief; this
  solution should be read alongside it).
