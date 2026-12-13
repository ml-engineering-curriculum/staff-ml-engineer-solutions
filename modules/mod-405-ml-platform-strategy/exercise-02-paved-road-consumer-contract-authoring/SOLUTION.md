# Exercise 02 — Paved-Road Consumer Contract Authoring (Solution)

Reference solution for
`lessons/mod-405-ml-platform-strategy/exercises/exercise-02-paved-road-consumer-contract-authoring.md`.

---

## 1. Solution overview

The exercise asks the learner to turn the exercise-01 verdict into
a **bilateral, signed, time-bounded consumer contract** between the
ML org and the peer platform team (or equivalent counter-party for
adopt-managed), using the chapter 4 eight-section template. The
deliverable is a three-to-five-page contract that both the ML-org
Staff engineer *and* the peer platform team's staff-plus IC would
sign without renegotiating a comma.

The reference answer:

- Fixes the **contract skeleton** (eight sections + a verdict-
  pointer wrapper + a failure-mode-audit appendix).
- Walks a **worked contract** against exercise-01's verdict —
  `adopt-OSS = Feast` at `MidscaleSaaS`. The specific numbers
  (adoption ramp, on-call SLO, deprecation window) are the kind a
  learner's draft should carry, not facts to cite.
- Supplies a **rubric and validation protocol** a staff peer can
  score in 30 minutes, with named red flags that force rejection.

The contract chapter named two failure modes — **over-specification**
(contract so prescriptive nobody enforces it) and **under-specification**
(contract so vague it is unactionable). The appendix's failure-mode
audit is where the learner is forced to count commitments per side
and confirm they sit in the 6–10 enforceable band.

> The contract's success criterion is social, not literary. Imagine
> the peer platform team's staff-plus IC reading the final page: if
> they push back on a clause, the clause is wrong or under-specified.
> That is the authoring test, not word count.

This solution is bound to the paired exercises:

- Reads against exercise-01 Section 7 (contract implications).
- Feeds exercise-03's gap RFC — the gap RFC lives inside this
  standing contract; the adoption commitment in the gap RFC reads
  against Section 4 of this contract.
- Vocabulary in Section 5 (producer commitments) is the same
  vocabulary exercise-04's Section 6 (ownership contract) borrows.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the contract)

- **Consumer** — the ML org (its four teams, named in Section 1).
- **Producer / peer platform team** — the team operating Feast as
  a shared service on top of the platform substrate (Kubernetes,
  BigQuery, Redis).
- **Paved road** — the supported, opinionated path the platform
  team commits to maintaining. Off-paved-road usage is explicitly
  the ML org's responsibility.
- **Bilateral** — both sides commit; both sides sign. A unilateral
  SLA (producer-only commitment, no consumer commitments) is not
  a consumer contract in chapter 4's sense.
- **Time-bounded** — effective date + review date + renegotiation
  triggers. Contracts that drift past a review date without a
  renegotiation are chapter 4's third failure mode.
- **`NEGOTIATE`** — a marker on a clause the ML org would advocate
  for but does not know the counter-party would accept. Legitimate
  in a learning exercise; Section 9's appendix lists them.

### 2.2 Contract skeleton (chapter 4)

Nine sections (Section 0 is the exercise wrapper; chapter 4's
template is Sections 1–8 plus the appendix). Each section has a
reason the single-team SLA would not need it.

0. **Verdict pointer.** The exercise-01 one-paragraph restatement.
   Anchors the contract to the decision that generated it; without
   it, the contract drifts from the verdict over time.
1. **Component and scope.** Names the component, the specific
   implementation, and the portfolio boundary — which ML-org teams
   are *in* scope, which are explicitly *out*.
2. **Contract term.** Effective date, review date (typically six
   months out), renewal / renegotiation triggers. Time-bounded.
3. **Responsibility matrix.** Three-column table (ML-org / platform-
   team / shared). Every row assigned. Chapter 4 warned that
   `shared` is where drift lives; use it deliberately, not by
   default.
4. **Consumer commitments.** Four categories: adoption volume,
   feedback and review time, consumption discipline, migration
   commitment. 1–3 commitments per category.
5. **Producer commitments.** Four categories: API stability
   window, on-call SLO, migration support, roadmap transparency /
   gap-RFC responsiveness. 1–3 commitments per category.
6. **Escalation and dispute resolution.** The staircase (ML-org
   Staff → platform-team Staff → both EMs → both directors) with
   named humans or roles and specific triggers.
7. **Success metrics and review triggers.** Two lists: 3–5
   success metrics (contract-is-working indicators); 3–5
   out-of-cycle review triggers (force-early-renegotiation
   conditions).
8. **Signatures.** Named signers both sides, plus counter-signers
   if required.
9. **Appendix — failure-mode audit.** Commitment counts per side,
   `NEGOTIATE` list, confirmation that both counts sit in the
   6–10 enforceable band.

### 2.3 Worked contract — `MidscaleSaaS` ML org × Platform team, Feast

> The worked contract below is a scaffold for the learner,
> written against the synthesised example from exercise-01. Names,
> numbers, and ramps are illustrative — do **not** copy them
> into a real contract without validating with the actual
> counter-party.

---

> **Paved-Road Consumer Contract — Feast Feature Store**
>
> *Counter-parties:* ML Org (consumer) · Platform Team (producer)
> *Effective date:* `<YYYY-MM-DD>` · *Review date:* six months later

**Section 0 — Verdict pointer.**

This contract implements exercise-01's verdict: `adopt-OSS = Feast`
on the peer platform team's Kubernetes substrate, with BigQuery as
the offline store and Redis as the online store [1]. The
exercise-01 revisit trigger (Feast on-call load > 8 pages/quarter,
Feast upstream breaking changes, BigQuery feature-materialisation
cost overrun > 25 %, ML-org team count past 8) is restated in
Section 7 as this contract's out-of-cycle review triggers. The
exercise-01 contract-implication bullets (SLO ownership split,
migration path for existing per-team feature SQL, adoption-team
ramp, named exit-cost owner) flow into Sections 4–5 and Section 7.

**Section 1 — Component and scope.**

*Component.* Feast feature store deployed on the Platform Team's
Kubernetes namespace `platform-feast`, with BigQuery dataset
`features_offline` as the offline store and a Platform Team-managed
Redis cluster as the online store [1].

*In scope.* All four ML-org teams (fraud, home-feed ranking, search
ranking, support-triage classification) for the four-team adoption
ramp named in Section 4. Feature views written in the shared
`feast-repo` monorepo under the ML-org path `feast/ml-org/<team>/`.

*Out of scope.* Analytics-only features consumed by BI dashboards
(those remain in the analytics org's BigQuery; no Feast dependency).
Research-only features in notebooks that are not promoted to
training or serving. Features owned by teams outside the ML-org
boundary.

**Section 2 — Contract term.**

- **Effective date.** `<YYYY-MM-DD>`.
- **Review date.** Effective date + 6 months. Chapter 4's default.
- **Renewal triggers.** Contract auto-renews for a further 6 months
  on the review date unless either counter-party calls a
  renegotiation with 4 weeks' notice. Renegotiation is triggered
  by any Section 7 out-of-cycle review trigger firing.
- **Scope amendments.** In-scope team changes (add / remove) are
  amendments requiring both counter-parties' signatures;
  the amendment cadence is not more frequent than once per
  quarter.

**Section 3 — Responsibility matrix.**

| Row | ML Org | Platform Team | Shared |
|---|:-:|:-:|:-:|
| Feast control-plane availability SLO (API uptime) |   | X |   |
| Feast online-store (Redis) read-latency SLO |   | X |   |
| Feast offline-store (BigQuery) backfill correctness |   | X |   |
| Feature definition authoring (`FeatureView`, `Entity`) | X |   |   |
| Feature freshness SLO (upstream of Feast) | X |   |   |
| Feature data PII / compliance classification | X |   |   |
| Feature-view code review (within ML-org path) | X |   |   |
| Feast version upgrade cadence (minor / patch) |   | X |   |
| Feast version upgrade cadence (major) |   |   | X |
| Kubernetes namespace capacity + scaling |   | X |   |
| On-call paging for Feast service outages |   | X |   |
| On-call paging for feature-correctness bugs (data quality) | X |   |   |
| Budget for BigQuery materialisation cost | X |   |   |
| Budget for Redis cluster + K8s substrate |   | X |   |
| Retrieval-API client-library updates in ML-org code | X |   |   |
| Retrieval-API client-library upgrade compatibility |   | X |   |
| Feast feature-registry governance (naming, tags) |   |   | X |
| Gap-RFC authoring (new Feast features / integrations) | X |   |   |
| Gap-RFC prioritisation + roadmap |   | X |   |

Three cells are explicitly `shared`: major-version upgrade cadence,
feature-registry governance, and nothing else. Chapter 4 warned that
`shared` is where drift lives; each shared cell carries a one-line
decision rule inline (not reproduced here for brevity): major
upgrades scheduled by Platform Team with ML-org Staff engineer sign-
off; feature-registry governance by a joint standing weekly 30-min
meeting, decisions recorded in `feast-repo/GOVERNANCE.md`.

**Section 4 — Consumer commitments.**

*4a — Adoption volume.*

- ML Org commits to **four-team adoption** within the 6-month
  contract term. Ramp: fraud team in month 1–2 (regulatory
  deadline-driven); home-feed + search catalog features in month
  3–4; support-triage in month 5–6. Named owners: team tech leads
  per team; accountable role: ML-org Staff engineer (contract
  signer).
- ML Org commits that **≥ 70 %** of all newly authored features
  across the four teams (from the effective date) land as Feast
  feature views, not as per-team SQL. Measured monthly against
  git history on the `feast-repo` and the per-team repos.

*4b — Feedback and review time.*

- ML Org commits to **≤ 15 business-day** response to Platform
  Team's RFCs and breaking-change deprecation notices (chapter 4's
  consumer-consultation discipline; `NEGOTIATE` on the specific
  number, as this depends on roadmap capacity).
- ML Org commits to **monthly consumer-review meeting attendance**
  — one ML-org Staff engineer plus one tech lead per adopting team.

*4c — Consumption discipline.*

- ML Org commits to **one supported feature-retrieval client per
  team** — the Platform Team's `feast-python` client (named
  version pinned in the team's `pyproject.toml`). Off-paved-road
  clients (alternate retrieval libraries, direct Redis reads) are
  explicitly out-of-contract and the ML Org absorbs their failure
  modes.
- ML Org commits to **no direct writes** to Redis or BigQuery
  feature tables; all writes go through Feast materialisation.
  Platform Team is explicitly not on the hook for correctness or
  on-call for out-of-contract write paths.

*4d — Migration commitment.*

- ML Org commits to **retiring per-team feature SQL** for the four
  in-scope teams within 2 quarters (6 months). Named: the fraud
  team's `fraud_features` DAG, the home-feed team's
  `catalog_hf_feats` DAG, the search team's `catalog_srch_feats`
  DAG, and the support team's `triage_feats` DAG. Each team's
  retirement is a tracked migration ticket with a named owner.

Count: **8 consumer commitments** (within the 6–10 enforceable
band per chapter 4).

**Section 5 — Producer commitments.**

*5a — API stability window.*

- Platform Team commits to **semver**-style versioning for the
  `feast-python` client (major / minor / patch) [1], with
  backward-compat for the current + one prior minor version.
- Platform Team commits to a **6-month deprecation window** for
  breaking changes to the client API or to Feast feature-view
  schemas, with written announcement at `t=0`, migration tooling
  (codemod / linter) available by `t+1 month`, deprecation
  enforcement at `t+6 months`.

*5b — On-call SLO.*

- Platform Team commits to **15-minute page-to-first-response**
  for SEV-1 Feast control-plane or online-store outages during
  business hours; **30-minute** for after-hours. SEV-2 next
  business day. `NEGOTIATE` on the exact numbers — the Platform
  Team's current rotation defaults are the starting negotiation
  position.
- Platform Team commits to a **monthly incident review** for
  Feast-tagged incidents, with the ML-org Staff engineer invited.

*5c — Migration support.*

- Platform Team commits to **a migration codemod** for each of the
  four in-scope teams' per-team feature SQL → Feast feature views,
  shipped by month 2 of the contract.
- Platform Team commits to **≥ 4 hours per week** of staff-level
  migration-support time for the 6-month contract term, allocated
  across the four teams as the adoption ramp demands.

*5d — Roadmap transparency / gap-RFC responsiveness.*

- Platform Team commits to a **4-week written disposition** on
  ML-org gap RFCs (accepted for quarter X / rejected with specific
  reason / held pending information X). This is the SLA
  exercise-03 reads against.
- Platform Team commits to **quarterly published Feast roadmap**
  with a named maintainer, cross-posted to the ML-org channel.

Count: **8 producer commitments** (within the 6–10 enforceable
band per chapter 4). Two commitments marked `NEGOTIATE` (5b
first-response SLO, 4b response-time SLA); appendix records them.

**Section 6 — Escalation and dispute resolution.**

Staircase, with specific triggers:

| Step | Who (ML-org side) | Who (Platform-team side) | Trigger |
|---|---|---|---|
| 1 | ML-org Staff engineer `<name/role>` | Platform-team Staff engineer `<name/role>` | Clause interpretation disagreement; first failure of a Section 5 producer commitment |
| 2 | ML-org EM `<name>` | Platform-team EM `<name>` | Repeat failure (same commitment, 2 months); or unresolved Step-1 within 2 weeks |
| 3 | ML-org Director `<role>` | Platform-team Director `<role>` | SEV-1 impact on ML-org delivery; or unresolved Step-2 within 4 weeks |
| 4 | Executive sponsor | Executive sponsor | Contract-breaking ask; or unresolved Step-3 within 4 weeks |

Step 1 is default; higher steps are explicitly out-of-course and
carry a written post-mortem of why escalation was needed. Chapter 4
named the staircase as the contract's teeth; a contract with no
named Step-1 humans has no teeth.

**Section 7 — Success metrics and review triggers.**

*Success metrics (3–5 measurable indicators that the contract is
working after 6 months):*

- **Adoption percentage.** ≥ 70 % of newly authored features land
  as Feast feature views (Section 4a). Measured monthly.
- **Gap-RFC turnaround.** Platform Team's 4-week disposition SLA
  (Section 5d) met on ≥ 90 % of ML-org gap RFCs filed in the term.
- **Migration-in-window rate.** 4/4 per-team feature-SQL retirement
  tickets closed by month 6 (Section 4d).
- **SEV-1 count.** Fewer than 2 ML-org-visible Feast SEV-1
  outages during the contract term (platform health check; the
  trigger that would force a mid-cycle review).
- **Consumer-review meeting attendance.** ≥ 80 % attendance by
  named tech leads across the four teams (health signal for
  Section 4b).

*Out-of-cycle review triggers (3–5 conditions that force
renegotiation before the review date):*

- **SEV-1 Feast outage** of > 4 hours (regardless of count).
- **Gap-RFC backlog** doubles between any two consecutive monthly
  reviews (Platform Team roadmap under strain).
- **Adoption stall:** the fraud team is not in production by month
  2 or the second adopting team is not ramped by month 4.
- **BigQuery feature-materialisation cost overrun** > 25 % for two
  consecutive months (exercise-01 revisit trigger #2).
- **Platform-team roadmap change** that affects Feast's upstream
  substrate (Redis migration, BigQuery dataset re-sharding).

**Section 8 — Signatures.**

- *ML Org, Staff engineer:* `<name>`
- *ML Org, EM counter-sign:* `<name>` (required because the contract
  binds more than one team's engineering commitments per Section 4a)
- *Platform Team, Staff engineer:* `<Platform-team staff engineer,
  TBD>`
- *Platform Team, EM counter-sign:* `<Platform-team EM, TBD>`
- *Date:* `<YYYY-MM-DD>`

If either organisation's governance requires a director counter-sign
on contracts that bind multi-team commitments, add that line here.

**Appendix — Failure-mode audit.**

- **Commitment counts.** 8 consumer (Section 4) / 8 producer
  (Section 5). Both within chapter 4's 6–10 enforceable band.
- **`NEGOTIATE` list.**
  - *Section 4b, consumer-side response-time SLA:* 15 business days
    is the ML-org advocacy position; final number pending platform-
    team counter-proposal.
  - *Section 5b, on-call first-response SLO numbers:* the specific
    15 / 30 min numbers are the ML-org advocacy position; the
    Platform Team's current rotation defaults are the starting
    negotiation position.
- **Under-specification check.** All commitments carry a number,
  a named counter-party, or a named accountable role. No
  commitment uses *reasonable*, *timely*, *as appropriate*, or
  *high quality* without a numeric backstop.
- **Over-specification check.** No clause carries implementation
  detail (code snippets, schema definitions, per-team migration
  timelines). Pricing lives in mod-407's TCO artefact. Per-team
  migration timelines live in each team's migration ticket.
- **Scope-smell check.** The contract does not describe how Feast
  is implemented, only what the ML Org and Platform Team each
  commit to. The *silently-becoming-the-platform-team* failure
  mode from chapter 1 is explicitly avoided — the Platform Team
  owns Feast; the ML Org consumes it.

---

### 2.4 Decision rationale (why the contract is shaped this way)

- **Section 0 anchors the contract to the exercise-01 verdict.**
  Chapter 4's first discipline: a contract disconnected from the
  verdict that generated it drifts. The verdict pointer forces
  future reviewers to open exercise-01 before amending the
  contract.
- **Section 3's matrix precedes Sections 4–5.** The matrix is the
  pre-contract exercise that chapter 4 named — every disagreement
  about who owns what surfaces here, not later in the term. Shared
  cells carry decision rules inline so `shared` does not become
  `nobody`.
- **Sections 4 and 5 are symmetric in count and rigour.** The
  chapter-4 under-specification failure mode is caught by the
  numeric backstop on every commitment; the over-specification
  failure mode is caught by the 6–10 enforceable band. 8 + 8 is
  the sweet spot for this component at this org scale.
- **`NEGOTIATE` is the honesty marker.** The learner does not have
  the actual Platform Team Staff engineer in the room; 15-min
  first-response SLO and 15-day RFC-response SLA are both numbers
  the Platform Team may counter. Marking them explicitly keeps the
  contract honest; the appendix records them.
- **Six months is the default review date.** Chapter 4: platform-
  team roadmaps and ML-org portfolios both drift on two-quarter
  cycles; a 12-month review silently stops being enforced by
  month 9. The contract's teeth live in the review date.
- **Escalation names humans.** Chapter 4 named signatures and
  escalation as non-ceremonial; without named humans at Step 1,
  the staircase collapses to "whoever is around" when the clause
  is breached. The exercise forces the author to find and name
  the counter-party, which is itself the pre-contract social move.
- **Section 7's out-of-cycle triggers mirror exercise-01's revisit
  triggers.** Consistency across the module's four artefacts is
  the deliverable at project scope (project-401); drift across
  the artefacts is caught at the review meeting.

### 2.5 Sanity-check narrative (chapter 4 failure modes)

Chapter 4 named two failure modes — over-specification and under-
specification — plus two systemic ones (no-review-date drift and
silently-becoming-the-platform-team). The contract above is
designed to survive each:

- **Over-specification.** The commitment count is 8 + 8, in-band.
  No clause carries code. The sections that would attract
  implementation detail (Section 3 matrix, Section 5 producer
  commitments) read against named behaviours and SLOs, not
  schemas.
- **Under-specification.** Every commitment has a number, a named
  team or role, or a named accountable party. A grep for
  *reasonable*, *timely*, *as appropriate*, *high quality* over
  Sections 4–5 returns zero hits.
- **No-review-date drift.** Section 2 names the effective date and
  the review date numerically; auto-renewal triggers a 4-week
  pre-renewal notice window so both counter-parties can raise
  renegotiation items.
- **Silently-becoming-the-platform-team.** Section 3's matrix
  assigns every Feast operational responsibility to the Platform
  Team. The ML Org's responsibilities are consumer-side (authoring,
  classification, consuming) plus data-quality on-call. The
  chapter-1 scope-drift signal — the ML Org on-calling for a
  substrate component — is explicitly out of contract.

---

## Implementation

The reference artefact is a **paved-road consumer contract**, not
code. The step-by-step execution for a learner is:

1. Pin the vocabulary from §2.1 at the top of the contract so
   both counter-parties agree on `consumer`, `producer`,
   `substrate`, `paved road`, `off-road`, and `break-glass`
   before reading the matrix.
2. Instantiate the chapter 4 skeleton from §2.2 — Section 0
   Verdict Pointer, Section 1 Scope, Section 2 Lifecycle,
   Section 3 Responsibility Matrix, Section 4 SLOs and Error
   Budgets, Section 5 Change Control, Section 6 Break-Glass,
   Section 7 Sign-off — in the same order; empty sections are a
   rejection signal.
3. Author Section 0 as a **quote-forward** of exercise-01's
   Section 7 contract-implication bullets; if exercise-01 was
   not authored, state the pretended verdict verbatim and name
   its four components (verdict, runner-up, revisit trigger,
   contract implications).
4. Fill the responsibility matrix (§2.3) by assigning every row
   to exactly one of ML-Org / Platform-Team / Shared; `Shared`
   is only legitimate where a named escalation owner is given.
5. Numerically state SLOs and error budgets in Section 4; vague
   phrasing ("best effort") is a chapter 4 failure mode and the
   contract will be rejected by §3.
6. Walk §2.4's decision rationale for each non-obvious shape
   choice (why Section 2's review cadence, why Section 3's matrix
   row split, why Section 4's SLO level) — reviewers read §2.4
   when they disagree with a cell.
7. Sanity-check against §2.5's named chapter 4 failure modes
   before signing; these are the shapes that look fine on first
   read and fail under incident pressure.
8. Validate against §3 and score against §4 before circulating;
   the contract binds exercise-03's gap RFC (SLO gaps) and
   exercise-04's contribute-back RFC (ownership-contract shape).

The output artefact is a six-to-twelve-page contract with the
responsibility matrix and SLO tables inline. No code is produced
by this exercise.

---

## 3. Validation steps

A finished contract should pass all of these checks before
circulating:

- [ ] Section 0 restates the exercise-01 verdict and the contract-
      implication bullets.
- [ ] Section 1 names the component, implementation, and in/out
      scope (named teams, named exclusions).
- [ ] Section 2 carries an effective date, a 6-month review date,
      and renewal triggers.
- [ ] Section 3's matrix has every row assigned to ML-org, platform-
      team, or shared/negotiated — no empty cells. Every `shared`
      cell has a one-line decision rule inline.
- [ ] Consumer commitments cover **all four** chapter 4 categories
      with 1–3 commitments per category.
- [ ] Producer commitments cover **all four** chapter 4 categories
      with 1–3 commitments per category.
- [ ] Every commitment carries a number, a named counter-party, or
      a named accountable role. `NEGOTIATE` clauses are listed in
      the appendix.
- [ ] Section 6's escalation staircase names specific humans (or
      roles) at each step and specific triggers.
- [ ] Section 7 lists 3–5 success metrics and 3–5 out-of-cycle
      review triggers, each measurable.
- [ ] Section 8 has signature lines for both sides plus required
      counter-signers.
- [ ] Appendix confirms per-side commitment counts in the 6–10
      band, lists `NEGOTIATE` clauses, confirms no implementation
      detail / pricing / per-team migration steps appear in the
      contract.

Reviewer check — ask the author three cold questions:

- *"If the Platform Team breached the gap-RFC 4-week SLA, which
  step on the staircase fires?"* (Tests Section 6's trigger
  linkage to Section 5d.)
- *"If the ML Org missed the ≥ 70 % Feast-adoption commitment,
  what happens?"* (Tests whether consumer commitments have teeth
  or are aspirational.)
- *"Which clause would the Platform Team's Staff engineer push
  back on first?"* (Tests whether the author has rehearsed the
  counter-party's perspective.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing contract is ≥ 2 on every row
and ≥ 16 total out of 24.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Verdict pointer** | absent | stated without exercise-01 bullets | one-paragraph restatement with contract-implication bullets | plus explicit cross-reference to exercise-01's revisit trigger |
| **Scope** | absent | in-scope only | in-scope + out-of-scope named | plus a named boundary rationale |
| **Contract term** | absent or open-ended | effective date only | effective + review date + renewal triggers | plus a named renegotiation protocol |
| **Responsibility matrix** | missing | partial, cells empty | every cell assigned | plus every `shared` cell carries a decision rule |
| **Consumer commitments (4 categories)** | < 4 categories | 4 categories, some vague | 4 categories, each with 1–3 numeric commitments | plus named accountable role per commitment |
| **Producer commitments (4 categories)** | < 4 categories | 4 categories, some vague | 4 categories, each with 1–3 numeric commitments; `NEGOTIATE` clauses flagged | plus named deprecation window / SLO numbers for every commitment |
| **Escalation staircase** | absent | 1 step named | 3+ steps named with humans/roles + triggers | plus named step-trigger linkage to specific Section-4/5 commitments |
| **Success metrics + review triggers** | absent | one list, vague | 3–5 success metrics + 3–5 review triggers, all measurable | plus explicit linkage to exercise-01 revisit triggers |

Reviewer heuristics — reject on sight if:

- Section 3 matrix has any empty cell (chapter 4 failure mode:
  undefined responsibilities drift).
- Any commitment uses *reasonable*, *timely*, or *high quality*
  without a numeric backstop (chapter 4 under-specification).
- Commitment count exceeds 10 on either side (chapter 4 over-
  specification).
- Review date missing or > 12 months out (chapter 4 time-bound
  failure).
- Section 6 escalation has no named humans / roles at Step 1
  (contract has no teeth).
- Contract carries code snippets, schemas, pricing, or per-team
  migration steps (implementation-detail smell).

---

## 5. Common mistakes

- **Vague consumer commitments.** "ML Org will reasonably adopt"
  is the modal failure. Fix: name the team ramp, the adoption
  percentage, and the measurement cadence (Section 4a of the
  worked example).
- **Producer commitments with no numbers.** "Timely response to
  RFCs" fails; "4-week written disposition on gap RFCs" passes.
  If the specific number is unknown, `NEGOTIATE` is legitimate;
  invented numbers are not.
- **Empty `shared` cells in Section 3.** `shared` becomes `nobody`
  within a quarter. Fix: every `shared` cell carries a one-line
  decision rule (e.g., "jointly scheduled monthly; decision by
  consensus, tie-broken by Platform Team Staff engineer").
- **Over-specification.** Twelve-plus commitments on one side.
  Chapter 4's 6–10 band is empirical; beyond 10, nobody enforces
  the tail. Fix: prune aspirational commitments; keep the ones
  with named accountable parties.
- **Under-specification.** Every commitment reads as *reasonable*
  or *as appropriate*. Fix: put a number on every clause; if the
  number is unknown, mark `NEGOTIATE` and note in the appendix.
- **Escalation without named humans.** "Escalate to engineering
  leadership" is not a staircase. Fix: name the counter-party at
  each step; if unknown, use the role (`ML-org Director`) and
  note in the appendix that the role resolves at signature time.
- **12-month review date "to reduce overhead".** Platform-team
  roadmaps drift two-quarter cycles; 12-month reviews quietly
  stop being enforced. Fix: six months, chapter-4 default.
- **Implementation detail in the contract.** Code snippets,
  schema definitions, pricing numbers, per-team migration steps.
  Fix: delete; point to the sibling document (platform team's
  design doc, mod-407 TCO artefact, per-team migration tickets).
- **No cross-reference to exercise-01.** The contract drifts from
  the verdict that generated it within a quarter. Fix: Section 0
  restates the verdict; Section 7's review triggers mirror
  exercise-01's revisit triggers.
- **Signatures missing counter-signers.** If the contract binds
  more than one team, the ML-org EM's counter-sign is typically
  required. The exercise of asking "who counter-signs?" surfaces
  whether the contract has the authority to bind its commitments.

---

## 6. References

- [1] Feast (Feature Store for ML) — official project docs.
  Reference for the paved-road component the worked contract
  governs. Feast's documented client (`feast-python`), semver
  release discipline, and Kubernetes / BigQuery integrations are
  the substrate the Platform Team's commitments in Section 5
  read against. <https://docs.feast.dev/>.
- [2] *Software Engineering at Google* — chapter on deprecation.
  Named in the exercise's recommended reading; the producer
  deprecation-window commitment in Section 5a borrows its
  discipline. <https://abseil.io/resources/swe-book>.
- [3] Team Topologies — the book that names the consumer /
  producer / platform-team interaction modes this contract
  codifies. Section 1's "paved road" language and Section 3's
  responsibility matrix are the artefacts that make the X-as-a-
  Service interaction mode concrete. <https://teamtopologies.com/book>.
- [4] NIST AI Risk Management Framework (AI RMF 1.0) — the
  **GOVERN** function covers organisational roles, responsibilities,
  and accountability for AI systems; the responsibility matrix
  in Section 3 is the platform-strategy artefact that satisfies
  GOVERN for the shared Feast substrate.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- Related: exercise-01 (build-vs-adopt decision rubric) — the
  verdict pointer in Section 0 and the review triggers in
  Section 7 both read against exercise-01's revisit trigger.
- Related: exercise-03 (multi-team gap RFC) — the gap RFC lives
  inside this standing contract; the RFC's adoption-commitment
  section reads against Section 4a (adoption volume); the gap-
  RFC turnaround metric in Section 7 reads against Section 5d.
- Related: exercise-04 (contribute-back RFC) — the ownership-
  contract sub-clauses in Section 6 of that RFC use the same
  vocabulary as Section 5 (producer commitments) here.
  Harmonising the vocabulary across the two documents is the
  consistency check at project scope.
- Learning file:
  `lessons/mod-405-ml-platform-strategy/exercises/exercise-02-paved-road-consumer-contract-authoring.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
