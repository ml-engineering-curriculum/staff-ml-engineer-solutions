# Exercise 04 — Contribute-Back RFC with Ownership Contract (Solution)

Reference solution for
`lessons/mod-405-ml-platform-strategy/exercises/exercise-04-contribute-back-rfc-with-ownership-contract.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **contribute-back RFC**
offering an ML-org-built component (or a feature the ML org built
and now wants the platform team to own long-term) to the peer
platform team, using chapter 5's ten-section template. The load-
bearing section is **Section 6 — the ownership contract** (code
ownership, on-call, API-stability commitment, migration support,
feature-request routing). The deliverable is six-to-ten pages.

The RFC's success criterion is **not** that the platform team
accepts it. The criterion is: *the platform team's staff-plus IC
could counter-sign the ownership contract without renegotiating
the substantive clauses*, or reject the RFC cleanly with a
specific reason tied to one of the ten sections. Chapter 5's most
common failure mode is **RFC-as-hand-off**: offering the code but
not the operational contract.

The reference answer:

- Fixes the **ten-section skeleton** plus the Section 0 verdict
  walk-through (contribute-back vs. fork vs. adopt-OSS-and-sunset).
- Walks a **worked RFC** against a plausible contribute-back
  candidate in the module's `MidscaleSaaS` + Feast thread: an
  ML-org-built **feature-registry governance UI and lineage
  tracker** (synthesised; call it `FeatCat`) that supplements the
  Feast paved road. Two ML-org teams adopted it; now the ML Org
  is offering it to the Platform Team for long-term ownership.
- Supplies a **rubric and validation protocol** a staff peer can
  score in 45 minutes, with named red flags from chapter 5's four
  common failure modes.

> The pedagogical sequencing of this solution matches the
> exercise's named pivot. Exercise-01's worked verdict was
> `adopt-OSS = Feast`, not `build`. Chapter 5's pivot path says:
> when the module's thread does not produce a `build`-verdict
> component, pick a plausibly contribute-back-shaped component
> from either (a) a public write-up (LinkedIn Feathr, Netflix
> Metaflow, Uber Michelangelo sub-components) or (b) a
> complementary artefact the ML Org built *inside* the
> adopt-OSS journey. This solution picks path (b) because it
> keeps the module's thread coherent; §2.4 notes how path (a)
> would use the identical template.

> Section 6 is where the RFC lives or dies. Section 6 with "TBD"
> or "to be worked out" clauses is a rejected RFC. Every sub-
> clause (6a–6e) carries a specific, numeric, or dated commitment
> or an explicit `NEGOTIATE` marker.

This solution is bound to the paired exercises:

- Reads against exercise-01's verdict (specifically, acknowledges
  the pivot that the verdict was `adopt-OSS`).
- Section 6 (ownership contract) uses the same producer-commitment
  vocabulary as exercise-02's Section 5. Harmonising the
  vocabulary across the two artefacts is the consistency check at
  project scope.
- Section 8's sunset alternative covers the case where the
  Platform Team declines; the "fork-and-freeze" option is the
  escalation terminus for exercise-03's Plan B as well.

---

## 2. Worked answer

### 2.1 Vocabulary (chapter 5)

- **Contribute-back** — the ML Org offers code (and the ownership
  contract around it) to the Platform Team; the Platform Team
  accepts long-term ownership post-transition.
- **Fork** — the ML Org keeps the code, operates it, and treats it
  as a long-term ML-Org-owned asset. Correct verdict when the
  component is intrinsically ML-Org-product-coupled, or when the
  Platform Team has declined a related gap RFC and will decline
  this one as well.
- **Adopt-OSS-and-sunset** — a new OSS alternative has made the
  ML-Org component obsolete; the ML Org migrates off its own
  component to the OSS alternative and sunsets the internal build.
  Correct verdict when a credible OSS replacement exists.
- **Ownership contract** — Section 6's load-bearing five sub-
  clauses (code ownership / on-call / API stability / migration
  support / feature-request routing). Vocabulary mirrors the
  producer commitments in exercise-02 Section 5.
- **Transition period** — the two-to-three quarters after
  acceptance during which responsibility shifts from the ML Org
  to the Platform Team. Named: repo transfer date, on-call
  transition date, staff-time budgets, exit criteria.
- **Sunset alternative** — the ML Org's Plan B if the Platform
  Team declines. Three named options: keep-and-maintain, fork-and-
  freeze, shut-down-and-adopt-alternative.

### 2.2 Ten-section skeleton plus Section 0 wrapper (chapter 5)

0. **Verdict argument.** Walk the three-verdict decision test
   (contribute-back / fork / adopt-OSS-and-sunset); one paragraph
   each, with why contribute-back is preferred.
1. **Summary.** One paragraph: component, current adopters, hand-
   off quarter, ML-org sponsor. Written last.
2. **Motivation.** Why contribute back rather than keep ML-org-
   owned. One-to-two paragraphs.
3. **Component description and current state.** What it does, who
   currently uses it, SLO, docs state, technical debt (honest).
4. **Adoption case beyond the ML org.** Named non-ML-org
   consumers, interview evidence, counter-signed pilots.
5. **Proposed API and technical shape.** Current API, post-hand-
   off API, migration story for existing adopters.
6. **Ownership contract.** Five sub-clauses — load-bearing.
7. **Transition plan.** Dated handover.
8. **Sunset alternative.** Three options, one chosen path.
9. **Risks.** 3–5 named risks.
10. **Signatures and review triggers.** Named signers, requested
    timeline, escalation.
11. **Appendix — failure-mode audit.**

### 2.3 Worked RFC — `FeatCat`: feature-registry governance + lineage tracker

> The RFC below is a scaffold written against the module's
> synthesised `MidscaleSaaS` + Feast thread. `FeatCat` is a
> synthesised internal component — a web UI and backend over the
> Feast registry adding PII classification, cross-team
> ownership views, and feature-level lineage tracking — not a
> real product. Names, dates, and SLO numbers are illustrative;
> do **not** copy them without validating with the actual
> counter-parties.

---

> **RFC-405-02: Contribute-Back — `FeatCat` to Platform Team Ownership**
>
> *Status:* Draft · *Author:* ML-org Staff engineer `<name>`
> *Component:* `FeatCat` (feature-registry governance + lineage tracker)
> *Current adopters (ML Org):* fraud team, home-feed team
> *Proposed hand-off quarter:* Q+2 · *Requested disposition by:* `<effective date + 6 weeks>`

**Section 0 — Verdict argument (three-test walk-through).**

*Contribute-back.* `FeatCat` sits on the Feast paved road (a
Platform-Team-operated substrate); its code is substrate-coupled
(reads the Feast registry; writes to the Platform Team's shared
IAM substrate), not model-coupled. Multiple non-ML-org consumers
(analytics org, data-governance team) have expressed interest
based on exercise-02 Section 3 responsibility-matrix conversations.
The ML Org's continued ownership carries chapter 1's silently-
becoming-the-platform-team scope-drift signal. Preferred.

*Fork.* Would be correct if `FeatCat` were intrinsically ML-Org-
product-coupled (e.g., encoding ML-Org-specific model-training
semantics into its data model). It is not — the registry
governance and lineage concepts are generic. Rejected on
coupling grounds. Would also be correct if the Platform Team had
declined a related gap RFC and would predictably decline this
one; the Platform Team has accepted exercise-03's gap RFC (or is
in good-faith review on it), so there is no evidence to predict
this decline.

*Adopt-OSS-and-sunset.* Would be correct if a credible OSS
feature-registry governance tool existed that the ML Org could
migrate to. The `FeatCat`-adjacent OSS landscape is immature
(data-catalog projects like Amundsen or DataHub [3] partially
cover feature lineage but do not natively model Feast feature
views; integrating either would be the same or greater
engineering lift than offering `FeatCat` to the Platform Team).
`<!-- verify-before-submit: validate that neither DataHub nor
Amundsen has published first-party Feast integrations as of the
RFC authoring date; if they have, re-run this decision test. -->`
Rejected under the information currently available, but the
revisit trigger in Section 10 fires on this condition.

Preferred verdict: **contribute-back**.

**Section 1 — Summary.**

`FeatCat`, the ML Org's internal feature-registry governance UI
and lineage tracker, has stabilised on two ML-Org adopters (fraud
team and home-feed team) and is a candidate for Platform Team
long-term ownership. This RFC proposes transferring `FeatCat`'s
code, on-call, and feature-request routing to the Platform Team
over a two-quarter transition starting at hand-off date
`<YYYY-MM-DD>` (Q+2 week 1) and completing at
`<YYYY-MM-DD + 6 months>`. The ownership contract in Section 6
mirrors the producer-commitment vocabulary from exercise-02's
Section 5 to keep the paved-road artefacts coherent. Sponsor:
ML-org Staff engineer `<name>`, counter-signed by ML-org EM
`<name>`.

**Section 2 — Motivation.**

Three reasons to contribute `FeatCat` back rather than keep it
ML-Org-owned:

- **Multiple non-ML-Org consumers.** The analytics org expressed
  interest in using `FeatCat`'s lineage view to answer
  cross-dataset provenance questions (see Section 4 for the
  interview summary). The data-governance team is evaluating
  `FeatCat`'s PII-classification view as an input to the org's
  governance findings reporting. Neither consumer is under the
  exercise-02 contract; a contribute-back expands the paved road
  to them through the Platform Team's standing relationships.
- **Scope-drift signal.** Chapter 1 named the modal path to
  *silently becoming the platform team* as the ML Org building
  substrate-coupled components and keeping them ML-Org-owned
  across multiple quarters. `FeatCat` has already crossed the 6-
  month threshold with two internal adopters; the next step is
  either transfer or admit the ML Org is operating a platform
  component.
- **Sustainability.** The Platform Team already runs the Feast
  substrate (exercise-02 Section 3). `FeatCat`'s dependencies
  (Feast registry, shared IAM, platform Kubernetes) are already
  on the Platform Team's operational-surface. Long-term care
  belongs where the dependencies live.

Exercise-02's Section 1 scope boundary explicitly carved
`FeatCat` out of the Feast contract as "a separate ML-Org-owned
side-build". This RFC closes that carve-out.

**Section 3 — Component description and current state.**

*What it does.* `FeatCat` is a web UI plus a small backend
service providing three views over the Feast registry:

- **Registry browser.** Feature-view catalogue with tags (PII
  classification, criticality, owner), filterable across the
  shared feature registry.
- **Lineage view.** For each feature view, the upstream data
  sources (BigQuery tables, Kafka topics via the exercise-03
  push-source path) and downstream model consumers (training
  jobs, serving endpoints) recorded via Feast metadata plus an
  internal lineage-metadata ingest.
- **PII classification workflow.** A review queue where the
  data-governance team sign-off happens before new PII-labelled
  features ship to the online store.

*Current adopters (ML Org).* Fraud team (lineage view for
regulatory reviews); home-feed team (registry browser for cross-
team feature discovery). Two more ML-Org teams (search ranking,
support-triage) are in evaluation but not committed.

*Current SLOs.* The ML Org operates `FeatCat` on a best-effort
basis. Target UI availability 99 % business hours; no formal
on-call. Four incidents in the last two quarters, median MTTR
2 hours. `NEGOTIATE` on the post-hand-off SLO numbers (Section 6c).

*Documentation state.* A `README.md`, a `CONTRIBUTING.md`, and
three doc pages covering the three views. Operational runbook is
partial — index, three runbooks for the known incident classes,
no runbook yet for a Feast registry outage cascade.

*Technical debt — honest disclosure (chapter 5 named
undisclosed debt as a critical failure mode).*

- **D1 — PostgreSQL schema drift.** `FeatCat`'s metadata store
  has two migrations pending that have been managed informally
  (migrate-then-rollback has not been rehearsed). Blocks the
  on-call-transition exit criterion until migrated.
- **D2 — No end-to-end test coverage on the PII classification
  workflow.** Unit tests cover ~70 % of the backend;
  integration tests cover the registry browser only.
- **D3 — Lineage-metadata ingest runs as a cron job that will
  not scale past ~2 × current feature-view count.** Rewrite is
  scoped at ~2 engineer-weeks and is called out as a dependency
  of hand-off week 1 in Section 7.
- **D4 — Three open security-adjacent issues** flagged in the
  last internal review: unauthenticated `/health` endpoint
  returns registry-size metadata (ML05-style information
  exposure per [4]); no rate-limit on the PII classification
  queue; two npm transitive deps have CVE advisories. All three
  are in-flight; Section 7 names them as transition-exit
  prerequisites.

The chapter 5 trust move: disclose the debt in the RFC, not on
day 60 of the transition. The Platform Team's acceptance reads
more favourably on an honest RFC than on a clean-looking RFC
that surfaces problems in month 2.

**Section 4 — Adoption case beyond the ML org.**

*Candidate non-ML-Org consumers.*

- **Analytics org.** Interview with the analytics team's staff
  engineer `<name>` on `<YYYY-MM-DD>` surfaced that the lineage
  view would meaningfully reduce the time to answer cross-dataset
  provenance questions (currently done by SQL-grep against
  warehouse metadata). Not a counter-signed pilot commitment at
  the time of this RFC; the analytics org's EM scheduled a
  review in the next planning cycle.
  `<!-- verify-before-submit: counter-sign status pending
  analytics-org EM review; update before final submission. -->`
- **Data-governance team.** Interview with the data-governance
  staff engineer `<name>` surfaced that `FeatCat`'s PII
  classification workflow is "90 % of what we would build for
  governance findings ingestion", with the remaining 10 % being
  org-wide (not ML-Org-specific) classification taxonomy. Pilot
  commitment: would adopt the workflow in Q+3 if `FeatCat`
  stabilises under Platform Team ownership.
- **Other ML-Org teams (search, support-triage).** In evaluation
  under the current ML-Org operator; migration cost is zero
  under either ownership.

The interviews are the chapter 5 named discriminator between
contribute-back and transfer-to-platform-ownership (which the
Platform Team evaluates differently). Two consumer conversations
plus a conditional pilot is on the thin side of credible — the
RFC acknowledges this and flags it as a Section 9 risk.

**Section 5 — Proposed API and technical shape.**

*Current API (pre-hand-off).*

```python
# ml-org/featcat/client.py (used by fraud and home-feed internal tools)
from featcat import FeatCatClient

client = FeatCatClient(endpoint="<featcat-endpoint>")
fv = client.get_feature_view("fraud_realtime_txn_features")
assert fv.pii_classification == "non-pii"
lineage = client.get_lineage(fv.name)
assert "fraud.transactions.v1" in lineage.upstream_sources
```

```http
# Current REST surface (abbreviated)
GET  /feature_views
GET  /feature_views/{name}
GET  /feature_views/{name}/lineage
GET  /pii_classifications
POST /pii_classifications/{feature_view}
GET  /health
```

*Proposed post-hand-off API.*

The API shape above is stable post-hand-off with two Platform-
Team-requested changes:

- **Authentication.** `/health` becomes the paved-road platform-
  team unauthenticated liveness endpoint (no registry metadata);
  a new `/status` requires platform-team service-account
  auth (closes D4 issue #1).
- **Pagination.** `GET /feature_views` adds `?limit`, `?cursor`
  per the Platform Team's HTTP pagination convention.

```http
# Post-hand-off REST surface (abbreviated; additions marked +)
GET  /feature_views?limit=<int>&cursor=<str>      # + pagination
GET  /feature_views/{name}
GET  /feature_views/{name}/lineage
GET  /pii_classifications
POST /pii_classifications/{feature_view}
GET  /health                                       # + no registry metadata
GET  /status                                       # + requires platform auth
```

*Migration story for existing ML-Org adopters.*

- Current fraud + home-feed internal tool code: uses the
  `FeatCatClient` Python wrapper. The wrapper is unchanged post-
  hand-off except for the two Platform-Team-requested additions
  (pagination parameters, status endpoint). Fraud + home-feed
  migration = pinning to the Platform Team's published client
  version; no code change required.
- Migration deadline: within 30 days of Platform Team GA.
  Migration tooling: an updated `pyproject.toml` snippet and a
  one-page doc in the Platform Team's paved-road docs. Owner on
  ML-Org side: original `FeatCat` author, named below.

**Section 6 — Ownership contract (load-bearing).**

Five sub-clauses. Vocabulary mirrors exercise-02's Section 5
producer commitments.

*6a — Code ownership.*

- Post-hand-off repo: `platform-team/featcat` (moved from
  `ml-org/featcat`). GitHub transfer scheduled for repo-transfer
  date `<YYYY-MM-DD>` (Q+2 week 2).
- `CODEOWNERS`: Platform Team as primary owner on all paths;
  original ML-Org author `<name>` as reviewer on substantive
  changes during the transition period only (sunset: 6 months
  post-hand-off per Section 7 exit criteria).
- Review approval requirements: one Platform Team approval
  required for merge; two for changes to the PII classification
  workflow data model (data-governance-sensitive). Mirrors the
  Platform Team's existing paved-road review discipline.

*6b — On-call.*

- Platform Team's on-call rotation covers `FeatCat` starting
  **on-call-transition date** `<YYYY-MM-DD>` (Q+2 month 2;
  gives Platform Team 4 weeks of code-ownership first to absorb
  the runbooks and D1–D4 remediations).
- Transition period: 2 quarters (6 months) during which
  original ML-Org author `<name>` remains in a secondary
  escalation role for SEV-1 only. No pages during business hours
  from month 2 forward; secondary escalation sunset at month 6.
- Rotation-handover date: `<YYYY-MM-DD>`.
- SLO: UI availability 99.5 % (business hours), 99.0 % (24/7),
  mirroring the Platform Team's other paved-road UI services.
  `NEGOTIATE` pending the Platform Team's actual service tiers.

*6c — API-stability commitment.*

- Semver versioning (major/minor/patch) [1] on the `FeatCat`
  Python client and the REST surface, same discipline as
  exercise-02's Section 5a for Feast.
- Deprecation window: **6 months** for breaking changes to the
  client API or REST surface. Written announcement at t=0,
  migration tooling (codemod / linter) available by t+1 month,
  deprecation enforcement at t+6 months. Mirrors exercise-02
  Section 5a word-for-word to keep the paved-road vocabulary
  coherent.
- Backward-compat window: current + one prior minor version.

*6d — Migration support for existing homegrown users.*

- Existing ML-Org adopters (fraud + home-feed): Platform Team
  commits the published client migration note (§5 above), one-
  pager docs, and **~4 hours** total migration-support time
  across both adopters (low because the client API is unchanged
  except for pagination).
- Migration deadline: 30 days post-GA (Section 5 above).
  Adopter-side owner: fraud team tech lead `<name>`, home-feed
  team tech lead `<name>`.
- Platform Team is explicitly **not** on the hook for migrations
  of adopters who did not adopt `FeatCat` before the hand-off
  date.

*6e — Feature-request routing.*

- Post-acceptance, feature requests from any consumer (ML Org,
  analytics org, data-governance, others) become **gap RFCs**
  against the Platform Team's roadmap under the chapter 5
  nine-section template. Routing mirrors exercise-02's Section
  5d SLA (Platform Team commits to 4-week written disposition).
- Original ML-Org authors are **not** the default implementers
  of post-hand-off feature requests. The founding-authors-
  as-permanent-support failure mode chapter 5 named is caught
  here.
- The ML-Org Staff engineer retains advisory status via an
  optional seat at the Platform Team's `FeatCat`-tagged monthly
  roadmap review for 12 months post-hand-off; no obligation.

**Section 7 — Transition plan.**

| Week | Milestone | Owner | Exit criterion |
|---|---|---|---|
| 1 | Repo transfer prep: D3 (lineage-ingest rewrite) completed; D4 security issues remediated | ML-Org author + Platform Team security reviewer | D3 PR merged; D4 three issues closed |
| 2 | Repo transfer executed. CODEOWNERS updated. Platform Team CI integrated. | Platform Team Staff engineer | Platform Team CI green on main; CODEOWNERS live |
| 3–4 | D1 PostgreSQL schema migration rehearsed and executed in staging; then in production | Platform Team DBE + ML-Org author secondary | Migration runbook signed; prod migration logged |
| 5–8 | Platform Team ramps on operational surface: runbooks review, incident rehearsals, Feast-cascade runbook authored | Platform Team Staff engineer | Three incident rehearsals completed; cascade runbook merged |
| 9 | On-call transition: primary paging shifts to Platform Team | Platform Team on-call lead | First incident during Platform Team primary on-call logged; MTTR within SLO |
| 10–24 | Steady-state under Platform Team ownership; ML-Org author in secondary escalation (SEV-1 only) | Platform Team | Three consecutive months with zero ML-Org-side pages |
| 25 | Transition complete; ML-Org secondary escalation sunset | ML-Org Staff engineer sign-off | Exit review meeting; `FeatCat` fully Platform-Team-owned |

*Staff-time budgets during the transition.*

- ML-Org side: original author `<name>` commits **~8 hours per
  week** for weeks 1–8, **~2 hours per week** for weeks 9–24
  (secondary escalation only), **0** from week 25.
- Platform Team side: Platform Team Staff engineer `<name>`
  commits **~8 hours per week** for weeks 1–8 for ramp-on,
  tapering to steady-state operational effort from week 9.
  `NEGOTIATE` on the specific number pending Platform Team
  planning.

*Exit criteria for calling the transition complete.*

- Three consecutive months with zero ML-Org-side pages.
- One full deprecation cycle executed under Platform Team
  ownership (even if no breaking change was actually shipped —
  the protocol was rehearsed).
- No `NEGOTIATE` clauses remain open in Section 6.

**Section 8 — Sunset alternative.**

Three options, with the ML-Org's chosen fallback path if the
Platform Team declines:

- **Keep-and-maintain.** Status quo. ML Org continues to operate
  `FeatCat` for the current two adopters. Rejected as a long-
  term state (chapter 1 scope-drift signal) but is the de facto
  outcome if no other option is pursued.
- **Fork-and-freeze.** ML Org stops investing in `FeatCat`;
  current adopters continue using it at a frozen version;
  migration to an OSS data-catalog alternative (DataHub,
  Amundsen) begins when either matures first-party Feast
  integration. This is the ML-Org's **chosen fallback** if the
  Platform Team declines. Timeline: freeze on Q+2 week 4;
  migration planning Q+3; migration execution Q+4.
- **Shut-down-and-adopt-alternative.** ML Org deprecates
  `FeatCat`'s PII classification workflow immediately, forcing
  adopter migration to a different internal governance tool.
  Rejected — not feasible on the fraud regulatory timeline; the
  governance workflow has no in-org alternative today.

Naming the sunset alternative makes this RFC **bilateral** —
the Platform Team's decision-making is markedly different when
they know the ML Org has a Plan B. Without Section 8, the RFC
reads as an ultimatum, which the Platform Team rejects on
procedural grounds.

**Section 9 — Risks.**

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| R1 | *Operational risk.* `FeatCat`'s PostgreSQL metadata store adds an on-call surface to the Platform Team's rotation (new DB, new failure modes). | Medium | D1 migration cleared before on-call transition (Section 7 week 1 exit criterion). Platform Team DBE involved from week 3. |
| R2 | *Scope creep.* Post-acceptance, feature requests from non-ML-Org consumers (analytics, data-governance) exceed Platform Team roadmap capacity. | Medium–High | Section 6e routes all new requests through gap RFCs; the chapter 5 nine-section template is the discipline. Section 10's review trigger watches Platform Team's `FeatCat`-tagged gap-RFC backlog. |
| R3 | *Maintenance backlog.* D1–D4 technical-debt remediation runs over its scheduled window and blocks on-call transition. | Medium | Section 7 week 1 is a hard gate; on-call transition does not happen until D1 + D4 are closed. ML-Org author in week-1 critical path. |
| R4 | *Knowledge-transfer risk.* Original ML-Org author `<name>` leaves the ML Org before transition completes. | Medium–High | Section 7 names the ML-Org author in a critical path role; retention plan is in-flight at the ML-Org EM level. Contingency: a second ML-Org engineer (named in the appendix) rehearses the Section 6a reviewer role from week 3 forward. |
| R5 | *Consumer-migration risk.* Fraud or home-feed teams miss the 30-day post-GA migration window. | Low | Section 5 migration is a one-line `pyproject.toml` change plus pagination parameter addition; migration cost is minimal. |

**Section 10 — Signatures and review triggers.**

- *ML Org, Staff engineer:* `<name>`
- *ML Org, EM counter-sign:* `<name>` (required because the RFC
  binds operational commitments across two teams)
- *Platform Team, Staff engineer:* `<Platform Team staff
  engineer, TBD>`
- *Platform Team, EM counter-sign:* `<Platform Team EM, TBD>`
- *Date:* `<YYYY-MM-DD>`

*Requested Platform Team review timeline.* 6 weeks from
submission date `<YYYY-MM-DD>` to disposition (chapter 5's
default for contribute-back is 4–6 weeks; the technical-debt
disclosure in Section 3 and the two non-ML-Org consumer
interviews in Section 4 justify the upper bound).

*Escalation path if the review overruns.* Follows exercise-02
Section 6 staircase. Step 1 trigger is week 7 with no written
disposition. Step 2 trigger is week 10 with no resolution.

*Review trigger (post-acceptance).* The ownership contract in
Section 6 is itself reviewed at the exercise-02 contract review
(6 months after contract effective date, chapter 4 default); the
contribute-back is a standing item at that review.

**Appendix — Failure-mode audit.**

Chapter 5 named four common failure modes for contribute-back
RFCs. Audit against each:

- **Ownership contract too thin.** Section 6 has all five sub-
  clauses with specific numeric or dated commitments. Two
  clauses marked `NEGOTIATE` (Section 6b SLO numbers;
  Section 7 Platform-Team staff-time budget specific hours).
  Chapter 5's "ownership contract with TBD clauses" failure
  does not apply.
- **Adoption case too narrow.** Section 4 names two non-ML-Org
  candidate consumers with interview evidence (one scheduled-
  for-review, one conditional pilot). Thin but real; flagged
  as Section 9 R2 (scope creep) and acknowledged in Section 4.
  Chapter 5's "transfer-to-platform-ownership proposal in
  disguise" failure is on the edge; the second ML-Org adopter
  (home-feed, beyond the fraud regulatory driver) is what
  keeps the RFC a contribute-back rather than a single-team
  hand-off.
- **Undisclosed debt.** Section 3 D1–D4 names four specific
  debt items with remediation status and the Section 7 week-1
  exit-criterion gate. Chapter 5's "undisclosed debt" failure
  mode does not apply.
- **No sunset alternative.** Section 8 names all three options
  with the ML-Org's chosen fallback (fork-and-freeze);
  explicit dated timeline for the fallback. Chapter 5's
  "RFC-as-ultimatum" failure does not apply.

`NEGOTIATE` list: Section 6b SLO numbers; Section 7 Platform-
Team staff-time budget. Both flagged in-place for the review
meeting, not hidden.

Knowledge-transfer contingency reviewer (R4 mitigation):
`<second ML-Org engineer name>`.

Ownership-contract vocabulary consistency check against
exercise-02 Section 5: semver discipline, 6-month deprecation
window, 4-week RFC disposition SLA — all three match
exercise-02 word-for-word. Pass.

---

### 2.4 Decision rationale (why the RFC is shaped this way)

- **Section 0's decision walk-through comes first.** Chapter 5
  was emphatic: if the RFC starts with the ownership contract,
  reviewers will ask whether the verdict was ever considered.
  Walking contribute-back vs. fork vs. adopt-OSS-and-sunset at
  the top makes the RFC's argument visible before the operational
  commitments do.
- **Section 3 discloses technical debt honestly.** The
  undisclosed-debt failure mode destroys trust between staff-plus
  ICs over a horizon longer than the specific incident. Four
  named debt items (D1–D4) with remediation status is the trust
  move the chapter named.
- **Section 4 is on the thin side and says so.** Two interviews
  plus a conditional pilot is credible but not overwhelming. The
  RFC acknowledges this in Section 4 itself and in Section 9 R2;
  honesty about the evidence base reads better than over-claiming
  consumer interest.
- **Section 6's five sub-clauses mirror exercise-02 Section 5's
  producer commitments.** Chapter 5 was explicit: the ownership
  contract uses the producer-commitment vocabulary from the
  consumer contract. Semver, 6-month deprecation window, 4-week
  RFC disposition SLA are shared word-for-word; harmonising the
  vocabulary across the two artefacts is the project-scope
  consistency check.
- **Section 6e routes future requests through gap RFCs.** The
  founding-authors-as-permanent-support failure mode is caught
  here; the ML-Org Staff engineer's advisory status is time-
  bounded (12 months) and optional.
- **Section 7's week-1 gate on D3 + D4.** Technical debt is
  cleared before operational responsibility shifts, not
  afterward. The gate is what makes the exit criteria
  credible to the Platform Team's on-call.
- **Section 8 names fork-and-freeze as the fallback.** This is
  the escalation terminus for exercise-03's gap-RFC Plan B as
  well (time-boxed fork becomes long-term fork if the Platform
  Team's refusal stands). Chapter 5 was emphatic: without a
  named sunset alternative, the RFC is an ultimatum; with one,
  the Platform Team's willingness to engage is higher.
- **`NEGOTIATE` is the honesty marker.** Two clauses in Section
  6b and Section 7 are flagged — the learner does not have the
  Platform Team's on-call SLO numbers or staff planning budget
  to hand. Chapter 5 permitted this explicitly for the
  exercise; a contract pretending to know is a fantasy contract.

### 2.5 Public-write-up pivot path (alternative worked example)

For learners whose exercise-01 verdict produced no in-house
component to contribute back and who prefer the public-write-up
pivot (chapter 5's named alternative), the template above
applies verbatim. The canonical public references:

- **LinkedIn Feathr.** The engineering blog post on open-sourcing
  Feathr [5] is the canonical write-up at feature-store scope.
  A learner authoring a Feathr contribute-back RFC would treat
  the pre-open-source LinkedIn ML-Org as the consumer side and
  the LinkedIn data-infra org as the Platform-Team side. Section
  3's current state, Section 4's adoption case, and Section 6's
  ownership contract are all discoverable in the blog's framing;
  the RFC author's job is to make them explicit in the ten-
  section shape.
- **Netflix Metaflow.** The open-sourcing blog post for Metaflow
  [6] is the canonical write-up at training-platform scope.
  Same framing as Feathr: Netflix ML-Org as consumer, Netflix
  data-infra as the Platform-Team counter-party.

In either pivot, the RFC author stipulates the setup at the top
("as-if ML-Org Staff engineer at `<company>` at the moment the
contribute-back conversation started") and does not invent
facts beyond what the public write-up supports. Mark anything
not in the public write-up as `<!-- verify-before-submit: ... -->`
rather than filling in.

---

## Implementation

The reference artefact is a **contribute-back RFC with an
ownership contract** filed from the ML Org to the Platform Team,
not code. The step-by-step execution for a learner is:

1. Pin the chapter 5 vocabulary from §2.1 at the top of the RFC
   so reviewers agree on `contribute-back`, `fork`, `adopt-OSS-
   and-sunset`, `ownership contract`, `counter-sign`, and
   `hand-off window` before reading Section 0.
2. Instantiate the chapter 5 ten-section skeleton plus the
   Section 0 wrapper from §2.2 — Section 0 Verdict Test,
   Section 1 Summary, Section 2 Context, Section 3 Adopters
   and Use Cases, Section 4 Current State and Technical Debt,
   Section 5 Proposed Ownership Shape, Section 6 Transition
   Plan (including 6c deprecation discipline), Section 7
   Ownership Contract, Section 8 Risks and Mitigations,
   Section 9 Alternatives, Section 10 Revisit Triggers — in
   order; empty sections are a chapter 5 rejection signal.
3. Walk §2.3's worked `FeatCat` RFC as the shape to copy;
   learners whose exercise-01 verdict was `build` substitute
   their own artefact but keep the section shape invariant.
   Learners whose exercise-01 verdict was `adopt-OSS` (the
   worked example's case) follow §2.5's public-write-up pivot
   path instead of inventing an internal artefact.
4. Section 0 must walk the chapter 5 three-verdict test with
   one paragraph each on contribute-back, fork, and adopt-OSS-
   and-sunset, naming why contribute-back is preferred. Chapter
   5's named discriminator — consumer interviews plus a
   conditional pilot — is what separates a credible contribute-
   back RFC from a wish.
5. Section 5's ownership-shape and Section 7's ownership
   contract are the chapter 5 named counter-party-protecting
   artefacts; both must be concrete (named sponsor, named
   on-call, named hand-off quarter, named counter-sign).
6. Section 6c reproduces the `Software Engineering at Google`
   deprecation-window discipline (6-month minimum) that
   exercise-02's contract named for Feast itself; the same
   discipline applies to `FeatCat`'s ML-Org-side consumers
   during hand-off.
7. Walk §2.4's decision rationale for each non-obvious shape
   choice (why the section shape, why the ownership contract
   carries the fields it does, why the hand-off window is the
   length it is) — reviewers read §2.4 when they disagree.
8. If the learner's exercise-01 verdict was not `build`, use
   §2.5's public-write-up pivot path — stipulate the setup
   as an as-if ML-Org Staff engineer at the named company
   (LinkedIn for Feathr, Netflix for Metaflow) and mark any
   fact beyond the public write-up with `<!--
   verify-before-submit: ... -->` or `NEGOTIATE` rather than
   inventing.
9. Validate against §3 and score against §4 before filing; the
   RFC binds the exercise-01 verdict (which is the forcing
   function for whether this exercise reads as an internal
   RFC or a public write-up) and reads against the gap-RFC
   escalation path authored in exercise-03 (fork persistence
   is the chapter 5 escalation trigger into this RFC).

The output artefact is a six-to-twelve-page RFC with the
ownership contract and transition-plan tables inline. No
production code is produced by this exercise.

---

## 3. Validation steps

A finished contribute-back RFC should pass all of these checks:

- [ ] Section 0 walks chapter 5's three-verdict decision test
      with one paragraph each on contribute-back, fork, and
      adopt-OSS-and-sunset, naming why contribute-back is
      preferred.
- [ ] All ten chapter-5 sections present. Section 1 summary is
      one paragraph with four named elements (component,
      adopters, hand-off quarter, sponsor).
- [ ] Section 3 names specific ML-Org adopting teams, use
      cases, current SLO, documentation state, and at least one
      technical-debt item (or an explicit no-material-debt
      claim with justification).
- [ ] Section 4 names at least one non-ML-Org candidate
      consumer with interview evidence (or an appendix note
      flagging interviews as simulated).
- [ ] Section 5 includes at least one code-fence showing
      current API and one showing proposed post-hand-off API.
- [ ] Section 6 has all five named sub-clauses (6a code,
      6b on-call, 6c API stability, 6d migration support,
      6e feature-request routing), each with specific numeric
      or dated commitments or an explicit `NEGOTIATE` marker
      and appendix note.
- [ ] Section 7 names repo transfer date, on-call transition
      date, staff-time budgets both sides, and exit criteria.
- [ ] Section 8 names all three options (keep-and-maintain,
      fork-and-freeze, shut-down-and-adopt-alternative) with
      the ML-Org's chosen fallback.
- [ ] Section 9 has 3–5 named risks including at least one
      operational risk and one knowledge-transfer or
      maintenance-backlog risk.
- [ ] Section 10 names both-side signers, requested platform-
      team review timeline, and an escalation path.
- [ ] Appendix confirms none of chapter 5's four failure modes
      (ownership contract too thin, adoption case too narrow,
      undisclosed debt, no sunset alternative) apply.
- [ ] Ownership-contract vocabulary in Section 6 is consistent
      with exercise-02's Section 5 producer commitments
      (semver, deprecation window, RFC disposition SLA).

Reviewer check — ask the author three cold questions:

- *"If the Platform Team countered on Section 6b's SLO, what's
  the ML-Org fallback number?"* (Tests `NEGOTIATE` discipline.)
- *"If the original ML-Org author left mid-transition, who
  carries Section 6a and Section 7 week 3–4?"* (Tests Section
  9 R4 mitigation.)
- *"What happens on week 25 if the exit criteria are not met?"*
  (Tests whether Section 7's exit criteria are actually
  verifiable and whether the RFC has a continuation protocol.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing RFC is ≥ 2 on every row and
≥ 20 total out of 27.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Verdict argument (Section 0)** | absent | contribute-back only | all three verdicts walked, one paragraph each | plus a named condition that would flip the verdict |
| **Summary (Section 1)** | missing | multi-paragraph | one paragraph: component, adopters, hand-off quarter, sponsor | plus the ownership-contract SLO and sunset-alternative compressed into the summary |
| **Current state (Section 3)** | missing debt | some detail | SLO, docs state, ≥ 1 named debt item | plus 3–4 named debt items with remediation status |
| **Adoption case (Section 4)** | ML-Org only | one non-ML-Org consumer, no evidence | ≥ 1 named non-ML-Org consumer with interview evidence or explicit simulation flag | plus a counter-signed pilot commitment |
| **API + migration (Section 5)** | prose only | one code-fence | current + proposed API in code-fences; migration story | plus a named migration deadline and owner |
| **Ownership contract (Section 6)** | < 5 sub-clauses | 5 sub-clauses, some vague | all 5 with specific numeric/dated commitments; `NEGOTIATE` flagged | plus vocabulary harmonised with exercise-02 Section 5 |
| **Transition plan (Section 7)** | prose only | dated milestones, no owners | repo + on-call dates, staff-time budgets both sides, exit criteria | plus a hard-gate (week-1 debt-remediation gate) |
| **Sunset alternative (Section 8)** | absent | one option | all three options with ML-Org's chosen fallback | plus a dated fallback timeline and exit triggers |
| **Risks (Section 9)** | 1–2 named | 3–5 named, generic | 3–5 named including operational and knowledge-transfer, with mitigations | plus explicit linkage to Section 7 gates for mitigations |

Reviewer heuristics — reject on sight if:

- Section 0 skips to Section 1 without the three-verdict walk-
  through (chapter 5 named this as a critical failure).
- Section 6 has any TBD or "to be worked out" clause without a
  `NEGOTIATE` marker and an appendix note.
- Section 4 names zero non-ML-Org consumers (RFC is transfer-to-
  platform-ownership in disguise; wrong template).
- Section 3 has no technical-debt disclosure (undisclosed-debt
  failure).
- Section 8 missing or reads as ultimatum (RFC is not
  bilateral).
- Section 6 vocabulary diverges from exercise-02 Section 5
  without justification (paved-road inconsistency).

---

## 5. Common mistakes

- **Section 6 with TBD clauses.** The modal failure mode for
  contribute-back RFCs. Fix: specific numbers or dated
  commitments everywhere. Where the number is unknown, mark
  `NEGOTIATE` and list in the appendix.
- **Adoption case too narrow.** Section 4 names only ML-Org
  consumers. Fix: either widen with real interviews or relabel
  the RFC as *transfer-to-platform-ownership* (which the
  Platform Team evaluates under different criteria). Do not
  smuggle a single-team hand-off through the contribute-back
  template.
- **Undisclosed technical debt.** The RFC reads as a clean
  hand-off; month 2 of the transition surfaces three known
  issues the ML Org had been managing informally. Fix: list
  known debt in Section 3 with remediation status. Trust move.
- **Section 6 vocabulary diverging from Section 5 of the
  consumer contract.** Different deprecation-window number;
  different semver discipline; different RFC-disposition SLA.
  Fix: harmonise. Project-scope coherence requires both
  artefacts to speak the same paved-road vocabulary.
- **Section 8 missing or weak.** The RFC reads as ultimatum.
  Fix: three options with the ML-Org's chosen fallback and a
  dated timeline for the fallback. Chapter 5: naming the
  sunset alternative is what makes the RFC bilateral.
- **Founding-authors-as-permanent-support.** Section 6e
  routes feature requests through gap RFCs, but Section 7 or
  Section 10 implicitly keeps the original author on the hook
  for post-hand-off support. Fix: name the ML-Org author's
  advisory status as *time-bounded* and *optional* (12 months,
  opt-in); explicitly state that post-hand-off feature
  implementation is Platform Team scope, not founding authors.
- **Repo transfer before debt remediation.** Section 7 schedules
  repo transfer week 1 with D1–D4 still open; on-call transition
  then inherits debt. Fix: week-1 gate on D3 + D4 remediation
  before any operational transfer begins.
- **No exit criteria for the transition.** Section 7 names
  dates but not what "complete" looks like. Fix: three
  consecutive months zero ML-Org-side pages; one full
  deprecation cycle rehearsed; zero open `NEGOTIATE` clauses.
- **Section 0 skipping the fork alternative.** Author writes a
  one-paragraph fork rejection without naming the conditions
  under which fork would be correct. Fix: name the two chapter-5
  conditions (intrinsically ML-Org-product-coupled; platform
  team has declined a related gap RFC) and argue each.
- **Inventing facts about a real company in the pivot path.**
  Learner uses LinkedIn Feathr or Netflix Metaflow as the
  pivot example but invents internal team names, SLO numbers,
  or incident histories not in the public write-up. Fix:
  stick to what the public write-up supports; mark anything
  beyond with `<!-- verify-before-submit: ... -->` or
  `NEGOTIATE`.

---

## 6. References

- [1] Feast (Feature Store for ML) — official project docs. The
  substrate the worked RFC's `FeatCat` sits atop; Section 3's
  lineage view reads Feast's registry metadata, and Section 6c
  mirrors the semver discipline exercise-02 named for Feast
  itself. <https://docs.feast.dev/>.
- [2] *Software Engineering at Google* — chapter on deprecation.
  Reference for Section 6c's 6-month deprecation-window
  discipline (same reference exercise-02 used for the same
  commitment). <https://abseil.io/resources/swe-book>.
- [3] DataHub (open-source metadata platform) — mentioned in
  Section 0's adopt-OSS-and-sunset verdict discussion as the
  closest OSS data-catalog alternative; the
  `<!-- verify-before-submit: ... -->` marker in Section 0
  flags that first-party Feast integration status should be
  validated before finalising the RFC.
  <https://datahubproject.io/>. Amundsen is the alternative
  OSS data-catalog project in the same category.
  <https://www.amundsen.io/>.
- [4] OWASP Machine Learning Security Top 10 — risk framing for
  Section 3 D4's `/health` endpoint information-exposure issue
  (ML05-style metadata leakage). Cited for the security-adjacent
  technical-debt item.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [5] LinkedIn Engineering — *Open sourcing Feathr – LinkedIn's
  feature store for productive machine learning*. Canonical
  public write-up used in §2.5's pivot path; cited for the
  contribute-back pattern at feature-store scope.
  <https://engineering.linkedin.com/blog/2022/open-sourcing-feathr---linkedin-s-feature-store-for-productive-m>.
- [6] Netflix Tech Blog — *Open-sourcing Metaflow, a
  human-friendly lib for data science*. Canonical public write-up
  used in §2.5's pivot path; cited for the contribute-back
  pattern at training-platform scope.
  <https://netflixtechblog.com/open-sourcing-metaflow-a-human-friendly-lib-for-data-science-fa72e04a5d9>.
- [7] NIST AI Risk Management Framework (AI RMF 1.0) — the
  **GOVERN** function covers organisational roles and
  accountability for AI systems. The ownership contract in
  Section 6 is the platform-strategy artefact that satisfies
  GOVERN for a component moving from ML-Org to Platform-Team
  stewardship. <https://www.nist.gov/itl/ai-risk-management-framework>.
- [8] MITRE ATLAS — the adversarial-ML tactics / techniques
  framework. Referenced here as the vocabulary for Section 9's
  security-adjacent risks when the contributed-back component
  has an attack-surface implication (not load-bearing for the
  `FeatCat` worked example but applicable for contribute-back
  RFCs that transfer security-sensitive substrate).
  <https://atlas.mitre.org/>.
- Related: exercise-01 (build-vs-adopt decision rubric) — the
  acknowledged pivot path; the RFC's §0 Section 0 verdict
  argument is consistent with the exercise-01 verdict's
  revisit-trigger reasoning.
- Related: exercise-02 (consumer contract) — Section 6's
  ownership-contract vocabulary mirrors exercise-02's Section 5
  producer-commitment vocabulary word-for-word (semver, 6-month
  deprecation window, 4-week RFC disposition SLA).
- Related: exercise-03 (multi-team gap RFC) — the fork-and-
  freeze fallback in Section 8 is the escalation terminus for
  exercise-03's Plan B if the time-boxed fork window there
  becomes permanent.
- Learning file:
  `lessons/mod-405-ml-platform-strategy/exercises/exercise-04-contribute-back-rfc-with-ownership-contract.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
