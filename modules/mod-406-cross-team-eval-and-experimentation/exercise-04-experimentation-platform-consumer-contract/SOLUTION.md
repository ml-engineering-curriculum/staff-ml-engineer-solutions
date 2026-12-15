# Exercise 04 — Experimentation-Platform Consumer Contract (Solution)

Reference solution for
`lessons/mod-406-cross-team-eval-and-experimentation/exercises/exercise-04-experimentation-platform-consumer-contract.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **bilateral, signed,
time-bounded consumer contract** between the ML org (consumer) and
the experimentation-platform team (producer), using the chapter-4
eight-section template introduced in mod-405 and applied here to
the experimentation-platform component. The deliverable is a
three-to-five-page contract that an ML-org Staff engineer and the
platform team's staff-plus IC would sign without renegotiating a
comma.

The reference answer does three things:

- Fixes the **contract skeleton** (eight sections + a verdict-
  pointer wrapper + a failure-mode-audit appendix), with every
  commitment tied to artefacts the exercise-01 standard,
  exercise-02 policy, or exercise-03 charter already named.
- Walks a **worked contract** against the synthesised
  `MidscaleSaaS` scaffold used throughout the module.
  The specific numbers (eval reports per quarter, LLM-as-judge
  endpoint SLA, SRM-check SLO, allocation-slot waitlist floor)
  are the kind a learner's draft should carry, not facts to
  cite.
- Supplies a **rubric and validation protocol** a staff peer
  can score in 30 minutes, with named red flags that force
  rejection.

> The contract's success criterion is social, not literary.
> Imagine the experimentation-platform team's staff-plus IC
> reading the final page: if they push back on a clause, the
> clause is wrong or under-specified. Imagine the ML-org Staff
> engineer reading the final page: if they cannot point at the
> clause that unlocks the next quarter's roadmap, the contract
> is missing work.

This solution is bound to the paired exercises in this module:

- **Exercise-01 (eval-harness standard).** Section 5 producer
  commitments include the dataset registry, metric registry,
  replay tooling, retrieval-of-record storage, and report
  rendering. Section 4 consumer commitments include conformance
  self-attestation and the exceptions-register maintenance.
- **Exercise-02 (LLM-as-judge policy).** Section 5 producer
  commitments include the judge-inference endpoint, version
  pinning, and the drift-monitoring regression. Section 4
  consumer commitments include the judge-card maintenance and
  re-audit cadence.
- **Exercise-03 (experiment review charter).** Section 5
  producer commitments include the intake template, the
  randomisation substrate, SRM check, switchback randomisation
  for `T2`, metric catalogue, and the post-launch report
  rendering. Section 4 consumer commitments include intake
  discipline, pre-registration, and charter-conformance.

---

## 2. Worked answer — the contract document

### 2.1 Vocabulary (pin at the top of the contract)

- **Consumer.** The ML org (its four teams, named in Section 1).
- **Producer / experimentation-platform team.** The team
  operating the experimentation platform — intake tooling,
  randomisation substrate, metric catalogue, stats engine,
  reporting — as a shared service for the ML org and other
  consumers (growth, product, ops).
- **Paved road.** The supported, opinionated path the platform
  team commits to maintaining. Off-paved-road usage (bespoke
  randomisation, roll-your-own stats) is explicitly the ML org's
  responsibility.
- **Bilateral.** Both sides commit; both sides sign. A
  unilateral SLA is not a consumer contract.
- **Time-bounded.** Effective date + review date + renegotiation
  triggers. Contracts that drift past a review date without a
  renegotiation are chapter 4's third failure mode.
- **Allocation slot.** The platform-level concurrency unit for
  running experiments — a counted resource under contention
  from multiple ML-org teams and from non-ML-org consumers.
- **NEGOTIATE.** As in the other mod-406 solutions; marker on
  a clause the ML org advocates for but has not confirmed
  with the platform team. Legitimate in a draft; listed in the
  appendix.

### 2.2 Contract skeleton

Nine sections (Section 0 is the exercise wrapper; the chapter-4
template is Sections 1–8 plus the appendix).

0. **Verdict pointer.** One paragraph: the platform-strategy
   verdict this contract implements (e.g. `adopt-managed` for a
   named vendor, `adopt-OSS` for a named project, or `build` for
   an in-house platform). This contract assumes `adopt-OSS` for
   the worked example — the platform is in-house infrastructure
   built on top of named OSS primitives — but the shape of the
   contract is invariant to the verdict.
1. **Component and scope.** The platform, its surfaces, which
   ML-org teams are in and out.
2. **Contract term.** Effective date, review date, renewal /
   renegotiation triggers.
3. **Responsibility matrix.** Three-column table (ML-org /
   platform-team / shared).
4. **Consumer commitments.** Four categories: intake and pre-
   registration discipline, consumption discipline, feedback /
   review-time, migration / adoption.
5. **Producer commitments.** Five categories: platform
   availability + SLA, intake and randomisation substrate,
   metric and stats services, eval / judge / reporting services,
   roadmap and gap-RFC responsiveness.
6. **Escalation and dispute resolution.** The staircase (ML-org
   Staff → platform-team Staff → both EMs → both directors) with
   named humans or roles and specific triggers.
7. **Success metrics and review triggers.** Two lists: 3–5
   success metrics (contract-is-working indicators); 3–5
   out-of-cycle review triggers (force-early-renegotiation
   conditions).
8. **Signatures.** Named signers both sides, plus counter-
   signers if required.
9. **Appendix — failure-mode audit.** Commitment counts per
   side, `NEGOTIATE` list, confirmation that both counts sit in
   the 6–10 enforceable band.

### 2.3 Worked contract — `MidscaleSaaS` ML org × Experimentation-Platform team

> The worked contract below is a scaffold for the learner,
> written against the synthesised example from exercises 01–03.
> Names, numbers, and ramps are illustrative — do **not** copy
> them into a real contract without validating with the actual
> counter-party.

---

> **Paved-Road Consumer Contract — Experimentation Platform**
>
> *Counter-parties:* ML Org (consumer) · Experimentation-Platform
> Team (producer)
> *Effective date:* `<YYYY-MM-DD>` · *Review date:* six months later

**Section 0 — Verdict pointer.**

This contract implements the ML-org / platform-team standing
decision to `adopt-OSS` for the experimentation substrate: the
platform is operated in-house on top of named OSS primitives
(the randomisation and stats engines reference known OSS
projects; the metric catalogue is in-house; the reporting is
in-house). The equivalent of exercise-01 (mod-405)'s
build-vs-adopt scoring is assumed completed prior to this
contract; the verdict is tied to the exercise-03 (mod-406)
charter's substrate assumptions. The revisit trigger for the
verdict lives in the platform-strategy decision doc and is
restated as this contract's §7 out-of-cycle triggers.

**Section 1 — Component and scope.**

*Component.* The ML-org-facing experimentation platform,
comprising:

- The intake and pre-registration tooling (exercise-03 charter's
  `T0`/`T1`/`T2`/`T3` templates).
- The randomisation substrate (user, session, cluster, and
  switchback randomisation units).
- The metric catalogue (exercise-01 metric cards; shared with
  the eval-harness standard).
- The stats engine (variance reduction, CUPED, bootstrap,
  sequential methods).
- The eval-harness runner (produces exercise-01-conformant
  reports, renders JSON + Markdown).
- The LLM-as-judge inference endpoint (exercise-02 producer
  side).
- The dataset and metric registries (shared with the eval-
  harness standard).
- The reporting surface (dashboards, post-launch report
  renderer, drift-monitoring regressions).

*In scope.* All four ML-org teams named in the exercise-01
worked instantiations (fraud, home-feed ranking, search ranking,
support-triage classification) for both offline eval (exercise-01
`L1` reports) and online experimentation (exercise-03 `T0`–`T3`
reviews).

*Out of scope.* Analytics-only A/B testing (non-ML product
experiments) that the platform also serves — a separate consumer
contract covers those. Research-only notebooks that do not
produce `L1` reports. Feature flags without a measurement.

**Section 2 — Contract term.**

- **Effective date.** `<YYYY-MM-DD>`.
- **Review date.** Effective date + 6 months.
- **Renewal.** Auto-renew for a further 6 months unless either
  counter-party calls a renegotiation with 4 weeks' notice.
- **Scope amendments.** In-scope team additions or substantial
  surface additions (e.g. a new model surface not covered by the
  exercise-01 metric cards) are amendments requiring both
  counter-parties' signatures.

**Section 3 — Responsibility matrix.**

| Row | ML Org | Platform Team | Shared |
|---|:-:|:-:|:-:|
| Experiment design and hypothesis authoring | X |   |   |
| Intake template completeness (exercise-03 §2.5 fields) | X |   |   |
| Pre-registration integrity (freezing design before launch) |   |   | X (platform locks, ML-org authors) |
| Randomisation unit selection (per experiment) | X |   |   |
| Randomisation substrate correctness (no cross-arm leakage) |   | X |   |
| SRM instrumentation and alert |   | X |   |
| OEC and guardrail metric authoring | X |   |   |
| Metric catalogue availability and correctness |   | X |   |
| Metric card authoring (new metrics) | X |   |   |
| Metric card review and promotion into catalogue |   |   | X |
| Dataset authoring + dataset card | X |   |   |
| Dataset registry availability and versioning |   | X |   |
| Offline eval harness runtime |   | X |   |
| Eval report JSON schema + rendering |   | X |   |
| Judge model inference endpoint |   | X |   |
| Judge card authoring + bias/human-correlation/injection audits | X |   |   |
| Judge-model version pinning enforcement |   | X |   |
| LLM-as-judge monthly drift regression |   |   | X (platform runs, ML org co-reviews) |
| Allocation-slot capacity + waitlist |   | X |   |
| Post-launch report rendering |   | X |   |
| Post-launch decision (promote / iterate / rollback) | X |   |   |
| Charter-conformance and tiering | X |   |   |
| Review-board intake tooling |   | X |   |
| Experimentation-platform roadmap |   | X |   |
| Gap-RFC authoring (new platform capabilities) | X |   |   |
| Gap-RFC prioritisation |   | X |   |
| Retrospective authorship (ML-org-caused outcomes) | X |   |   |
| Retrospective authorship (platform-caused outcomes) |   | X |   |

Three cells are explicitly `shared`: pre-registration integrity
(platform enforces the lock, ML-org authors the design);
metric-card promotion (ML-org authors, platform promotes into
the catalogue with the responsible-AI team's co-sign on
regulated-surface metrics); monthly LLM-as-judge drift
regression (platform runs, ML-org co-reviews on the judge-card
owner's cadence).

**Section 4 — Consumer commitments.**

*4a — Intake and pre-registration discipline.*

- ML Org commits to **filing intake** per exercise-03 §2.5 for
  every `T1`+ experiment, with the full per-tier field set
  populated at submission.
- ML Org commits to **not amending frozen designs** without
  the platform-enforced amendment review (24-hour SLA for
  `T0`/`T1`; 48 hours for `T2`/`T3`).
- ML Org commits to **not peeking** at results prior to the
  pre-registered duration unless the design uses a named
  sequential procedure (exercise-03 §2.7).

*4b — Consumption discipline.*

- ML Org commits to **one supported stats engine path** per
  experiment — the platform's provided stats engine endpoints.
  Off-paved-road statistical analysis (custom bootstrap in a
  notebook, roll-your-own CUPED) is explicitly out-of-contract
  and the ML Org absorbs the correctness risk.
- ML Org commits to **not writing to the metric catalogue
  directly** — all new metrics land as metric cards and go
  through the shared promotion path.
- ML Org commits to **not holding allocation slots** past a
  pre-registered duration without filing an extension amendment.

*4c — Feedback and review time.*

- ML Org commits to **≤ 15 business-day** response to
  Platform Team's RFCs and breaking-change deprecation notices
  (`NEGOTIATE` on the specific number).
- ML Org commits to **monthly consumer-review meeting
  attendance** — one ML-org Staff engineer plus one tech lead
  per in-scope team.

*4d — Migration and adoption.*

- ML Org commits to a **four-team adoption ramp** within the
  6-month term: fraud team's offline eval reports ramped to
  `L1` within month 2, home-feed + search within month 4,
  support-triage within month 6. Each team's ramp is a tracked
  migration ticket with a named owner.
- ML Org commits to **retiring ad-hoc A/B tooling** (home-grown
  SQL-dashboard A/B reports, ad-hoc Jupyter stat tests) within
  2 quarters; named: the four per-team report repos
  enumerated in the migration ticket register.

Count: **9 consumer commitments** (within the 6–10 enforceable
band per mod-405 chapter 4).

**Section 5 — Producer commitments.**

*5a — Platform availability + SLA.*

- Platform Team commits to **99.5 %** monthly availability on
  the intake, randomisation, and reporting surfaces during
  business hours; **99.0 %** off-hours. `NEGOTIATE` on the
  specific numbers.
- Platform Team commits to a **4-hour** page-to-first-response
  for SEV-1 platform outages during business hours; **8 hours**
  off-hours. SEV-2 next business day.
- Platform Team commits to a **standing allocation-slot
  capacity** of at least 12 concurrent `T1`+ ML-org experiments,
  with a transparent waitlist and fair-share queueing across
  the four ML-org teams. Waitlist SLA: median queue time
  ≤ 3 business days for `T1`; ≤ 5 business days for `T2`;
  immediate for `T3` (safety-critical pre-empts).

*5b — Intake and randomisation substrate.*

- Platform Team commits to the **exercise-03 charter's intake
  tooling** — `T0`/`T1`/`T2`/`T3` templates, automated tier-
  assignment helper, pre-registration lock, amendment workflow,
  decision-log export.
- Platform Team commits to **four randomisation units** in the
  substrate (user, session, cluster for marketplace, switchback
  for time-varying treatment) with named correctness tests
  (no cross-arm leakage, stable hashing under traffic growth).
- Platform Team commits to **automated SRM check** on every
  live experiment with a p-value alert at p < 0.001 and a
  recommended-action playbook; integration with the
  exercise-03 charter's hold / rollback / retrospective
  triggers.

*5c — Metric and stats services.*

- Platform Team commits to **a canonical metric catalogue**
  with the exercise-01 §2.5 metric-card schema; catalogue
  includes implementation pointer, CI method, significance
  test, slice requirements, and known failure modes per entry.
- Platform Team commits to **a stats engine** with variance
  reduction (CUPED and winsorisation at a minimum), bootstrap
  significance with a named seed, and at least one named
  sequential procedure for always-valid early-stopping.
- Platform Team commits to **dashboard parity** — every metric
  in the catalogue is viewable in the platform's dashboard with
  its CI, its significance verdict, and its slice drill-down.

*5d — Eval / judge / reporting services.*

- Platform Team commits to **the eval-harness runner** emitting
  exercise-01-conformant JSON + Markdown reports, including the
  full JSON header shape in exercise-01 §2.7, the retrieval-of-
  record storage, and the replay SLO (30 days at `L1`;
  180 days at `L2`).
- Platform Team commits to **the dataset and metric registries**
  as highly-available services; both support SemVer,
  immutable-once-published versions, and the dataset-card /
  metric-card schemas.
- Platform Team commits to **the LLM-as-judge inference
  endpoint** per exercise-02 — explicit version pinning
  enforced, `temperature=0` default, auto-rejection of expired
  judges (past `re_audit_date`), per-judge-card isolation.
- Platform Team commits to the **monthly LLM-as-judge drift
  regression** on a platform-held held-out calibration slice
  (exercise-02 §2.7), with a published report to the eval-
  governance working group.
- Platform Team commits to the **post-launch report renderer**
  emitting the exercise-03 §2.8 JSON header shape.

*5e — Roadmap and gap-RFC responsiveness.*

- Platform Team commits to a **4-week written disposition** on
  ML-org gap RFCs (accepted for quarter X / rejected with
  specific reason / held pending information X).
- Platform Team commits to a **quarterly published roadmap**
  cross-posted to the ML-org channel, with a named maintainer.
- Platform Team commits to **a 6-month deprecation window** for
  breaking changes to any §5a–5d surface, with migration
  tooling by `t+1 month` and enforcement at `t+6 months`.

Count: **10 producer commitments** (at the top of the 6–10
enforceable band). Three commitments marked `NEGOTIATE`
(5a availability numbers, 5a SEV response times, 4c
response-time SLA); appendix records them.

**Section 6 — Escalation and dispute resolution.**

Staircase, with specific triggers:

| Step | Who (ML-org side) | Who (Platform-team side) | Trigger |
|---|---|---|---|
| 1 | ML-org Staff engineer `<name/role>` | Platform-team Staff engineer `<name/role>` | Clause interpretation disagreement; first failure of a Section 5 producer commitment; first dispute of a Section 4 consumer-commitment claim |
| 2 | ML-org EM `<name>` | Platform-team EM `<name>` | Repeat failure (same commitment, 2 months); or unresolved Step-1 within 2 weeks |
| 3 | ML-org Director `<role>` | Platform-team Director `<role>` | SEV-1 impact on ML-org delivery; allocation-slot starvation of a `T3` experiment; or unresolved Step-2 within 4 weeks |
| 4 | Executive sponsor | Executive sponsor | Contract-breaking ask; or unresolved Step-3 within 4 weeks |

Step 1 is default; higher steps are explicitly out-of-course
and carry a written post-mortem of why escalation was needed.

**Section 7 — Success metrics and review triggers.**

*Success metrics (3–5 indicators the contract is working at
6 months):*

- **`L1` report attainment.** ≥ 90 % of in-scope production
  models have a current `L1` eval report per exercise-01 §2.11.
- **Charter conformance.** ≥ 95 % of `T1`+ experiments file
  intake prior to launch; 0 `T3` experiments launched without
  pre-launch clearance.
- **Allocation-slot waitlist attainment.** Median queue time
  meets the §5a numbers in ≥ 80 % of weeks.
- **Gap-RFC turnaround.** Platform Team's 4-week disposition
  SLA (§5e) met on ≥ 90 % of ML-org gap RFCs filed in the
  term.
- **Judge-audit freshness.** 0 `L1` reports shipped with an
  expired judge-card per exercise-02 §2.6.

*Out-of-cycle review triggers (3–5 conditions that force
renegotiation before the review date):*

- **SEV-1 platform outage** > 4 hours, or SEV-2 > 8 hours.
- **Allocation-slot starvation** of any `T3` experiment —
  immediate re-ramp of the capacity commitment.
- **SRM-check alerting silence** on a known-bad experiment —
  platform correctness incident.
- **LLM-as-judge drift** detected by the §5d monthly regression
  with a statistically significant shift uncaught by the
  on-call path.
- **Gap-RFC backlog** doubles between any two consecutive
  monthly reviews.

**Section 8 — Signatures.**

- *ML Org, Staff engineer:* `<name>`
- *ML Org, EM counter-sign:* `<name>` (required because the
  contract binds multi-team adoption commitments in Section 4d)
- *Platform Team, Staff engineer:* `<Platform-team staff
  engineer, TBD>`
- *Platform Team, EM counter-sign:* `<Platform-team EM, TBD>`
- *Date:* `<YYYY-MM-DD>`

If either organisation requires a director counter-sign on
contracts that bind multi-team commitments, add that line here.
A legal counter-sign is not standing but is required if a
Section 7 success metric or an out-of-cycle trigger would
plausibly surface a regulatory-liability question.

**Appendix — Failure-mode audit.**

- **Commitment counts.** 9 consumer (Section 4) / 10 producer
  (Section 5). Both within the 6–10 enforceable band.
- **`NEGOTIATE` list.**
  - *Section 4c, consumer-side response-time SLA:* 15 business
    days is the ML-org advocacy position; final number pending
    platform-team counter-proposal.
  - *Section 5a, availability numbers:* the 99.5 % / 99.0 %
    numbers are the ML-org advocacy position; the platform-
    team's current measurement window and SLA definitions are
    the starting negotiation.
  - *Section 5a, SEV response times:* the 4 h / 8 h numbers are
    the ML-org advocacy position; the platform-team's current
    rotation defaults are the starting negotiation.
- **Under-specification check.** All commitments carry a number,
  a named counter-party, or a named accountable role. No
  commitment uses *reasonable*, *timely*, *as appropriate*, or
  *high quality* without a numeric backstop.
- **Over-specification check.** No clause carries implementation
  detail (code snippets, schema definitions in full, per-team
  dashboard mock-ups). Implementation specifics live in the
  platform team's roadmap and in the exercises-01-through-03
  artefacts this contract points at.
- **Scope-smell check.** The contract does not describe how the
  experimentation platform is implemented, only what the ML Org
  and Platform Team each commit to. The mod-405 "silently
  becoming the platform team" failure mode is avoided — the
  Platform Team owns the substrate; the ML Org consumes it.
- **Cross-reference check.** Every producer commitment in §5
  points at an artefact (exercise-01 §2.X, exercise-02 §2.Y,
  exercise-03 §2.Z) that already fixes the shape of the thing
  being promised.

---

### 2.4 Decision rationale (why the contract is shaped this way)

- **Section 0 anchors the contract to the standing platform-
  strategy decision.** Even without a mod-405-ex-01 rubric in
  front of the authors, the experimentation platform has a
  verdict (build / adopt-managed / adopt-OSS) somewhere; the
  contract names it so future reviewers open the right decision
  doc before amending.
- **Section 3's matrix precedes Sections 4–5.** The matrix is
  the pre-contract exercise that mod-405 chapter 4 named —
  every disagreement about who owns what surfaces here, not
  later in the term. The three `shared` cells carry an inline
  decision rule so `shared` does not become `nobody`.
- **Sections 4 and 5 are symmetric in count and rigour.** 9 + 10
  is within the 6–10 enforceable band per commitment side;
  symmetry is the signal that the contract is bilateral, not a
  wish list.
- **Section 5 is longer than mod-405-ex-02's Feast producer
  commitments** (5 categories vs 4) because the experimentation
  platform is a *multi-surface* component (intake + randomisation +
  metrics + stats + eval + judge + reporting) whereas Feast
  was a single-surface component. The category count reflects
  that complexity honestly rather than lumping it under a single
  "API stability window" row.
- **Section 7's success metrics are observable from the
  platform's own telemetry.** `L1` report attainment, charter
  conformance, allocation-slot queue times, gap-RFC turnaround,
  judge-audit freshness — all retrievable without a new
  dashboard. The contract is designed to be auditable, not
  re-instrumentable.
- **Section 7's review triggers cover the three paired
  exercises' failure modes.** SEV-1 platform outage (exercise-03
  charter's `T3` safety assumption); allocation-slot starvation
  (charter's `T3` pre-emption); SRM silence (charter's §2.7
  SRM rule); judge drift (exercise-02 §2.7 drift rule);
  gap-RFC backlog (mod-405 chapter-4 roadmap-transparency
  rule). The triggers are not generic reliability triggers —
  they are the specific conditions that would overturn the
  contract's premise.

---

## Implementation

The reference artefact is a **bilateral, signed, time-bounded
eight-section consumer contract**, not code. The step-by-step
execution for a learner is:

1. Pin the vocabulary (§2.1) at the top of the contract —
   `consumer`, `producer`, `paved road`, `bilateral`, `time-
   bounded`, `verdict pointer` — so both counter-parties agree on
   terms before reading the responsibility matrix.
2. Instantiate the chapter-4 skeleton from §2.2 — Section 0
   Verdict Pointer, Section 1 Scope, Section 2 Lifecycle,
   Section 3 Responsibility Matrix, Section 4 SLOs / Error
   Budgets, Section 5 Change Control, Section 6 Break-Glass,
   Section 7 Sign-off — in the same order; empty sections are a
   rejection signal.
3. Author Section 0 as a quote-forward of the ML org's
   platform-strategy verdict (adopt-managed, build, or adopt-OSS)
   so readers see the contract's premise before reading the
   clauses.
4. Fill Section 1 with the component surface (intake, random-
   isation substrate, metric catalogue, judge-inference endpoint,
   report rendering) and the in / out scope per the exercises
   01 / 02 / 03 hand-offs.
5. Fill Section 2 with effective date, review date, and
   explicit renegotiation triggers tied to the contract's
   premise (eval cadence shift, policy change, charter tier
   rebalance).
6. Fill Section 3 — the responsibility matrix — assigning every
   row to ML-Org / Platform / Shared with a named escalation
   owner on every `Shared` row.
7. Fill Section 4 with numeric SLOs and error budgets per
   producer commitment (judge-inference latency and availability,
   SRM-check SLO, allocation-slot waitlist floor, eval replay
   SLO).
8. Fill Section 5 with producer change-control commitments
   (version pinning for judge-inference, deprecation notice
   windows, canary and rollback for metric-catalogue changes) and
   consumer intake discipline.
9. Fill Section 6 with break-glass clauses: who can override, in
   what conditions, with what logging, and how the exception
   feeds back into the eval-harness-standard exceptions register
   (exercise-01 §2.11).
10. Fill Section 7 with the signature block — role plus named
    human plus date — and the renewal rhythm.
11. Walk §2.4's decision rationale for each non-obvious shape
    choice (why these SLOs, why these responsibility rows, why
    these break-glass conditions) — reviewers read §2.4 when they
    disagree with a cell.
12. Validate against §3 and score against §4 before signing;
    cross-reference exercises 01 / 02 / 03 for the dataset-
    registry, judge-inference, and intake-template handshakes.

The output artefact is a Markdown contract document (three to
five pages) with the responsibility matrix, SLO table, and
signature block inline. No runtime code is produced by this
exercise; the platform surfaces the contract binds are operated
by the experimentation-platform team as a shared service.

---

## 3. Validation steps

A finished experimentation-platform consumer contract passes
all of these checks before signature:

- [ ] Section 0 names the platform-strategy verdict the contract
      implements (build / adopt-managed / adopt-OSS) in one
      paragraph.
- [ ] Section 1 names the component with all its surfaces
      (intake, randomisation, metrics, stats, eval, judge,
      reporting, registries), the in-scope teams, and ≥ 3
      explicit out-of-scope items.
- [ ] Section 2 names effective date, review date,
      renegotiation triggers, and amendment process.
- [ ] Section 3 responsibility matrix has at least 20 rows and
      every row is assigned to ML-org, Platform-team, or
      shared; shared cells carry an inline decision rule.
- [ ] Section 4 has 6–10 consumer commitments across the four
      named categories (intake discipline, consumption
      discipline, feedback, migration).
- [ ] Section 5 has 6–10 producer commitments across the five
      named categories (availability, intake / randomisation,
      metric / stats, eval / judge / reporting, roadmap).
- [ ] Every producer commitment points at an exercise-01 /
      exercise-02 / exercise-03 artefact (shape that fixes
      what is being promised).
- [ ] Section 6 has a named-role staircase with specific
      triggers.
- [ ] Section 7 has 3–5 success metrics observable from the
      platform's own telemetry and 3–5 out-of-cycle review
      triggers.
- [ ] Section 8 names signers; counter-sign is required when
      Section 4 binds multi-team commitments.
- [ ] Appendix counts commitments per side; both counts sit in
      the 6–10 enforceable band.
- [ ] Appendix lists every `NEGOTIATE` with a named owner and
      resolution date.
- [ ] Appendix passes the under-specification / over-specification
      / scope-smell / cross-reference checks.

**Reviewer check — ask the author three cold questions:**

- *"A regulated-surface `T3` experiment waits in the queue
  while a growth-org `T1` experiment is running. What does the
  contract say?"* (Answer: §5a's allocation-slot waitlist
  commits to immediate scheduling for `T3`; the platform
  team's capacity commitment includes pre-emption of lower-
  tier experiments under `T3` arrival. Tests Section 5's
  depth.)
- *"The platform team pushed a change to the stats engine that
  breaks a specific CUPED invocation ML-org uses. How is this
  handled under the contract?"* (Answer: Section 5e's 6-month
  deprecation window, migration tooling by `t+1 month`,
  enforcement at `t+6 months`. Emergency breakage — not
  pre-announced — triggers Section 7's out-of-cycle review.
  Tests chapter-4-style API-stability reasoning.)
- *"Why is the LLM-as-judge monthly drift regression a shared
  row in the responsibility matrix?"* (Answer: platform runs
  the regression as part of §5d; ML org's judge-card owner
  co-reviews as part of §2.7 of exercise-02. Tests the
  matrix's handling of shared responsibility.)

If any question requires the author to re-derive from first
principles, the contract is under-specified somewhere.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing contract is ≥ 2 on every
row and ≥ 18 total out of 27.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Verdict pointer (§0) + scope (§1)** | absent | one or the other | both + ≥ 3 out-of-scope | plus named in-scope team ramp from §4d |
| **Term (§2)** | absent | dates only | dates + renewal + amendment | plus named out-of-cycle renegotiation link to §7 |
| **Responsibility matrix (§3)** | prose | ≤ 10 rows | ≥ 20 rows, every row assigned | plus inline decision rules on `shared` cells |
| **Consumer commitments (§4)** | < 4 | 4–5 or clustered in one category | 6–10 across the four named categories | plus a named accountable role per commitment |
| **Producer commitments (§5)** | < 4 | 4–5 or clustered in one category | 6–10 across the five named categories | plus exercise-01/02/03 artefact pointer per commitment |
| **Escalation (§6)** | roles only | staircase named | staircase + specific triggers | plus dead-man's-switch auto-escalation |
| **Success metrics + triggers (§7)** | prose | one list | both lists populated | plus every metric observable from platform telemetry |
| **Signatures (§8)** | roles only | roles + counter-sign | names + counter-sign reasons | plus director or legal counter-sign where regulated-surface metrics are in Section 4 |
| **Failure-mode audit (appendix)** | absent | counts only | counts + `NEGOTIATE` list + under/over-spec checks | plus scope-smell check and cross-reference check |

Reviewer heuristics — reject on sight if:

- The commitment counts are below 6 or above 10 on either side
  (under- or over-specification).
- Any producer commitment points at nothing (no exercise-01/02/03
  cross-reference — the commitment is a promise without a
  shape).
- Any `NEGOTIATE` is not listed in the appendix (the clauses
  are leaking as decisions).
- The escalation staircase has no specific triggers (steps are
  theatre).
- The success metrics are not observable from the platform's
  own telemetry (the contract is unenforceable).
- The responsibility matrix is fewer than 15 rows (the surface
  is bigger than that).
- The "shared" cells have no inline decision rule (shared ==
  nobody).
- Pricing, vendor names, or implementation details live in the
  contract (that is roadmap and procurement work, not contract
  work).

---

## 5. Common mistakes

- **Unilateral SLA, not a bilateral contract.** The contract
  contains only platform-team commitments; the ML-org is
  implicit consumer. Fix: Section 4 is non-optional; symmetry
  of rigour is a signal of a healthy contract.
- **Producer commitments that promise nothing concrete.**
  "Platform team commits to a high-quality metric catalogue."
  Fix: every commitment has a number, a named counter-party,
  or a named accountable role; metric catalogue has a schema
  pointer (exercise-01 §2.5).
- **Consumer commitments as wish list.** "ML org commits to
  file intake accurately." Fix: the commitment is the mechanism
  — "ML org commits to filing the exercise-03 §2.5 field set
  per tier"; the behaviour is the mechanism's compliance.
- **Allocation slots undefined.** The platform runs out of slots
  mid-quarter and the ML-org's regulated-surface experiment
  waits; the contract has no clause. Fix: §5a's allocation-slot
  commitment with a waitlist SLA and `T3` pre-emption.
- **No deprecation window on API changes.** The platform ships a
  breaking stats-engine change on a Monday; ML-org's running
  experiments break. Fix: §5e's 6-month deprecation window.
- **No SRM commitment.** The contract names the exercise-03
  charter's SRM rule as a consumer concern; the platform is not
  committed to instrumenting SRM. Fix: §5b's automated SRM
  check with alerting.
- **LLM-as-judge drift ownership silent.** The exercise-02
  policy requires a monthly drift regression; the contract
  doesn't name whose job it is. Fix: §5d's monthly regression
  as a producer commitment, with the responsibility-matrix
  shared row noting the co-review.
- **Success metrics not observable.** "The contract is working
  if teams are happy." Fix: §7's metrics are retrievable from
  platform telemetry (`L1` report attainment, SLA attainment,
  gap-RFC turnaround).
- **Out-of-cycle triggers generic.** "If something bad happens,
  we renegotiate." Fix: §7's triggers name specific conditions
  that would overturn the contract's premise.
- **Responsibility matrix too short.** 8 rows for a platform
  that has 8 surfaces. Fix: enumerate at the surface and sub-
  surface level; ≥ 20 rows is appropriate for a multi-surface
  platform.
- **"Shared" everywhere.** Half the rows are shared because the
  authors could not decide. Fix: `shared` is deliberate; each
  shared cell carries an inline decision rule and surfaces in
  the quarterly health report.
- **Vendor names in the contract.** "ML org commits to using
  Statsig for randomisation." Fix: the contract names the
  platform-team-operated substrate, not the vendor; vendor
  choice is a procurement artefact, not a contract clause.
- **Numbers invented.** The 99.5 % availability number and the
  4-hour SEV response number are the ML-org's advocacy position;
  they are **not** benchmarked. `NEGOTIATE` is the honest marker.
  A contract that cites unqualified numbers without naming them
  as advocacy or as benchmarked is misleading. Mark unverified
  numbers `NEGOTIATE` or `<!-- verify-before-submit: ... -->`
  rather than inventing.

---

## 6. References

- [1] NIST AI Risk Management Framework (AI RMF 1.0) — official
  standard. The MANAGE function's expectation that AI-system
  performance be measured and acted upon motivates the
  contract's bilateral commitment structure — producer provides
  measurement infrastructure, consumer uses it; neither side
  can satisfy MANAGE unilaterally.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- [2] OWASP Machine Learning Security Top 10 — official project.
  The contract's security-adjacent commitments
  (SRM instrumentation, drift monitoring, judge-model version
  pinning) are the producer-side controls that let ML-org teams
  satisfy OWASP ML06 (output-integrity) and ML03/ML04 (model-
  inversion / membership inference) in their own `L1` reports.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [3] MITRE ATLAS — official project. §5d's judge-model
  version-pinning producer commitment is the enforcement surface
  for exercise-02's defence against the ATLAS LLM Prompt
  Injection TTP; the platform is the trusted-boundary enforcer.
  <https://atlas.mitre.org/>
- Related: exercise-01 (org-scope eval harness standard) —
  §5c and §5d of this contract bind the platform to providing
  the metric catalogue, dataset registry, replay SLO, and
  report renderer the standard requires.
- Related: exercise-02 (LLM-as-judge org policy) — §5d of this
  contract binds the platform to the judge-inference endpoint,
  version pinning, and monthly drift regression the policy
  requires.
- Related: exercise-03 (cross-team experiment review charter) —
  §5a/§5b of this contract bind the platform to the intake
  tooling, randomisation substrate, SRM check, and post-launch
  report rendering the charter requires.
- Related: mod-405 ex-02 (paved-road consumer contract
  authoring) — supplies the chapter-4 eight-section template
  this solution instantiates; the shape (Section 3 matrix,
  Section 4/5 commitment categories, Section 6 staircase) is
  inherited from there.
- Related: mod-407 (capacity, cost, TCO) — §5a's allocation-
  slot commitment interacts with capacity planning; the
  cost of adding or removing slots is a mod-407 artefact that
  this contract does not re-derive.
- Related: mod-408 (portfolio reliability and incident command)
  — the SEV-1/SEV-2 definitions in §5a inherit from mod-408; a
  §7 out-of-cycle trigger of SEV-1 > 4 hours reads mod-408's
  incident scale.
- Learning file:
  `lessons/mod-406-cross-team-eval-and-experimentation/exercises/exercise-04-experimentation-platform-consumer-contract.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
