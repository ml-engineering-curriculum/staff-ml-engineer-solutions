# Exercise 04 — Multi-System RFC Authoring (Solution)

Reference solution for
`lessons/mod-402-multi-team-ml-architecture/exercises/exercise-04-multi-system-rfc-authoring.md`.

---

## 1. Solution overview

The exercise asks the learner to take **one** decision from
exercise-03 (typically the biggest-ticket merge or share) and author
the **cross-team RFC** that turns the decision into an implementation
plan the affected teams can commit to. The deliverable is a single
document — long enough to answer the questions the involved teams will
ask, short enough that senior engineers will read it end-to-end.

A multi-system RFC is not a design doc for one service. It has three
properties a single-team design doc does not:

- It binds **multiple teams** with different roadmaps, different
  on-call rotations, and different EMs. Approval is distributed.
- It proposes a **migration**, not a greenfield build. There is
  always a running system at every intermediate state.
- It has to **survive disagreement** in review — the RFC is itself
  the forum where the share-vs-merge judgment call lands in writing.

The reference answer therefore:

- Fixes an **RFC skeleton** tuned for the multi-team case (ten
  sections).
- Supplies a **worked RFC** against decision F-01 from exercise-03
  (share the catalog feature pipeline; keep training recipes
  separate).
- Supplies a **rubric** a reviewer can score in a 60-minute
  reading.

> The worked RFC uses the synthesised portfolio from exercises 01–03.
> The numbers, team names, and feature details are illustrative; do
> not cite them.

---

## 2. Worked answer

### 2.1 Skeleton of a multi-system RFC

Ten sections, in this order. Each section has a reason the single-
team version would not need it.

1. **Summary** — three sentences: what, why, when. The only section a
   skimmer reads.
2. **Context & current state** — pointer to the portfolio blueprint
   (exercise-01) and the specific finding (exercise-02). Describes
   what is running today, not what is wrong with it.
3. **Decision this RFC implements** — restates the decision from
   exercise-03 (merge / split / share) and the ladder step that fired.
   This is the anchor the rest of the doc executes against.
4. **Scope & non-scope** — explicit list of what this RFC does *not*
   touch. Non-scope is more important in multi-team RFCs than in
   single-team ones because readers will otherwise assume their
   favourite problem is being solved.
5. **Proposed design** — the target state, as a diff against the
   blueprint. Not an architecture lecture; a diff.
6. **Migration plan** — ordered, dated steps from current to target,
   with a named owner per step and the intermediate runnable states.
7. **Ownership, versioning, deprecation** — only for share / platform
   moves. Who owns the shared thing at every stage of the migration;
   how versions are cut; when the old thing is retired.
8. **Risks, trade-offs, rollback** — every intermediate state answers
   two questions: how it can break, and how to revert to the previous
   state without data loss or user-visible regression.
9. **Alternatives considered** — including the alternative the
   exercise-03 ladder *almost* chose; the RFC is the forum to defend
   the one that was picked.
10. **Approvers & open questions** — named approvers per team (EM +
    tech lead, minimum); the questions still open at the time of
    publishing. The open-questions list shrinks as review progresses
    and is empty at merge time.

What is *not* in the skeleton:

- A benchmarks section. Benchmarks belong in a prototype doc that
  feeds the design, not in the RFC itself.
- A "why we are doing this" rant. That goes in exercise-03; the RFC
  points at it.
- Long code listings. Interfaces, yes; implementations, no.

### 2.2 Worked RFC — share the catalog feature pipeline

Walking through decision **F-01** from the exercise-03 worked example:
share the catalog feature pipeline between A1 (home-feed rank) and A2
(search rank), keep the training recipes separate. This is deliberately
the *small* RFC in the portfolio; large RFCs are not the right first
authoring exercise.

---

> **RFC-402-01: Shared Catalog Feature View**
>
> *Status:* Draft · *Owners:* Staff ML IC (you) · team A IC `J`
> *Target completion:* next quarter end
> *Target reviewers:* team A EM, platform team IC, data team IC,
> Staff ML peer reviewer

**1. Summary**

Team A today maintains two near-identical catalog feature pipelines,
one powering home-feed ranking (A1) and one powering search ranking
(A2). This RFC proposes extracting the catalog feature logic into a
single versioned feature view owned by team A, consumed by both A1
and A2's training and online serving paths. Both existing pipelines
are retired within one quarter.

**2. Context & current state**

Portfolio blueprint column A1 and A2 each run their own training
recipe on catalog features derived from `catalog.items`. The two
feature pipelines compute ~70% of the same columns via ~70%-identical
SQL (see exercise-02 finding F-01). Both pipelines refresh weekly,
batch-written to each team's model-training staging table. Online,
both models read a locally-materialised feature cache populated from
the same table.

**3. Decision this RFC implements**

This RFC executes **decision F-01** from the exercise-03 decision doc:
**share** (feature pipeline) and **split** (training recipes). Ladder
step 3 fired: the common piece (catalog features) is stable; the
per-team differences (negative sampling, head architecture) are
principled and should remain split.

**4. Scope & non-scope**

In scope:

- One shared `catalog_feature_view` table, versioned, owned by team A.
- Rewriting A1's training job to consume the shared view.
- Rewriting A2's training job to consume the shared view.
- Retiring the two parallel feature pipeline jobs.
- Online feature-cache population switched to a single upstream
  source.

Not in scope:

- The training recipes themselves (separate: F-01 split half).
- Any cross-system feature store initiative with team B or team C.
- Backfill of historical features beyond 90 days.
- Metric-definition reconciliation (that is RFC-402-02, implementing
  F-02).

**5. Proposed design (diff against blueprint)**

Target state, expressed as a diff against the exercise-01 blueprint:

```diff
  Column A1 (home-feed rank):
-   Data & features: catalog features computed inline (team A, jobA1)
+   Data & features: catalog features read from catalog_feature_view v1 (team A)

  Column A2 (search rank):
-   Data & features: catalog features computed inline (team A, jobA2)
+   Data & features: catalog features read from catalog_feature_view v1 (team A)

+ New shared component:
+   catalog_feature_view
+     owner: team A, IC J
+     refresh: weekly (unchanged)
+     schema: semantic-versioned; breaking changes require 1 quarter notice
+     SLOs: freshness ≤ 8d p99 (one weekly refresh cycle + 24h recovery slack), availability aligned to A1/A2 training SLO
+     consumers: A1 training, A2 training; online cache population
```

Interface sketch:

```sql
-- catalog_feature_view v1 (team A owned, semantic-versioned)
SELECT
  item_id,
  category_path,                    -- string
  price_bucket,                     -- int, 10 bands
  text_embedding_v2,                -- vector(768), from catalog-emb pipeline
  popularity_rank_28d,              -- int
  is_active                         -- bool, current from catalog service
FROM catalog.items
WHERE is_active = TRUE
```

Deliberately omitted columns that *only one* of A1 or A2 used — those
remain in each team's post-view transform. The feature view carries
the shared core only.

**6. Migration plan**

Ordered steps; each step ends in a system that is runnable in
production.

| Step | What happens | Owner | Target week |
|---|---|---|---|
| 1 | Ship `catalog_feature_view v0` alongside both existing jobs. Backfill ≥ 90 days. | team A IC J | week 2 |
| 2 | Cut A2 training to read v0. A1 unchanged. Run A2 v0-powered next refresh in shadow (metrics logged, not shipped). | team A IC J | week 4 |
| 3 | If shadow metrics for A2 are within noise of baseline (NDCG@10 ∆ < 0.5 pp over 2 weekly runs), promote A2 to v0. If not, pause here and reopen F-01 as "share: failed → merge" per F-01 exit. | team A IC J | week 6 |
| 4 | Repeat shadow cut for A1. | team A IC J | week 8 |
| 5 | Both jobs read `catalog_feature_view v0`. Original two pipelines put on a deprecation calendar (retire in step 8). | team A IC J | week 9 |
| 6 | Cut `v0 → v1`, add the two columns A1 was computing inline but which are reusable. A2 continues on v0 until it needs them. | team A IC J | week 11 |
| 7 | Cut online feature-cache population for A1 and A2 over to read from `catalog_feature_view`. Run cache writes from both the shared view and the legacy staging tables in parallel for one refresh cycle, then disable the legacy cache-write paths. | team A IC J | week 12 |
| 8 | Delete original parallel pipeline code paths (training jobs + legacy cache writers). Blueprint updated. | team A IC J | week 13 |

**7. Ownership, versioning, deprecation**

- **Owner at every stage:** team A, IC `J`. If `J` is unavailable,
  team A EM names a secondary before the RFC is approved.
- **Versioning:** semantic. Breaking schema changes bump major
  (`v1 → v2`), get at least one quarter of notice, and run
  side-by-side for one refresh cycle.
- **Deprecation of old pipelines:** job files deleted in step 8; the
  final deletion PR must reference this RFC's merge commit.
- **Platform classification:** this feature view is **team-A owned**,
  not platform-team owned. It is not a general-purpose feature store.
  If a future RFC wants to promote it to platform ownership, that is
  a separate RFC.

**8. Risks, trade-offs, rollback**

| Risk | Likelihood | Mitigation |
|---|---|---|
| Shadow eval says parity; prod eval later disagrees. | moderate | Steps 3 and 4 are shadow-first, not direct cut. Ship-rollback is one revert commit. |
| `catalog_feature_view v0` ingests a stale `catalog.items` snapshot and poisons both downstream models at once. | low but high-blast-radius | Keep both v0 and the legacy pipelines running through step 5. The blast radius only grows after step 8. |
| Team A IC `J` leaves mid-migration. | low | Secondary owner named at approval (section 7). |
| Someone outside team A becomes a consumer before we are ready. | moderate | Table is marked `access: team A only` until step 8. Platform-adoption is a separate RFC. |
| Data-poisoning or supply-chain attack on `catalog.items` affects all downstream models simultaneously. | low | Not new to this RFC (both pipelines already read the same source), but the single-point-of-consumption makes the OWASP ML02 / MITRE ATLAS data-poisoning surface [2], [3] portfolio-visible. Flag for the next portfolio-level risk screen. |

Rollback at each step:

- Step 1 (ship v0): delete the view; no consumer yet.
- Steps 2–5 (cut consumers): revert the consumer PR; original job
  still exists and is still scheduled.
- Step 6 (v0 → v1): roll back to v0 for the affected consumer.
- Step 7 (cache cutover): re-enable the legacy cache-write paths; the
  legacy staging tables are still produced by the original pipelines
  through step 8, so cached features can be repopulated from the old
  source without data loss.
- Step 8 (retire old jobs): point of no return. Do not reach step 8
  without a green step 7.

**9. Alternatives considered**

- **Alternative A: merge A1 and A2 training entirely.** Rejected in
  exercise-03 at ladder step 2 — the training recipes are
  principled different.
- **Alternative B: no-op (defer).** Rejected — F-01 is S2; cost on
  trajectory keeps accruing as A2's recipe diverges.
- **Alternative C: lift to platform-owned feature store.** Rejected
  for this RFC. Possible future RFC; introducing platform-team
  ownership now would stall step 1 by one quarter. Keeping ownership
  inside team A is the fastest honest path to retiring the two
  parallel pipelines.

**10. Approvers & open questions**

- Approvers: team A EM, team A IC `J`, platform team IC, data team
  IC, Staff ML peer reviewer.
- Open questions:
  - `Q1`: Does `text_embedding_v2` need its own version bump? The
    catalog-emb pipeline upstream is itself versioned.
  - `Q2`: Does A2's negative-sampling path need any additional
    catalog columns that are not in the proposed v0 schema?
  - `Q3`: Is the 90-day backfill in step 1 enough, or does A1 need
    365-day history?

Each open question needs an answer before merge; the RFC merges with
`Q1–Q3` resolved, not deferred.

---

### 2.3 Decision rationale

- **Why the ten-section skeleton?** The sections are the minimum
  number such that each team reviewing the RFC can find the thing
  they care about without reading the rest. Platform teams read
  section 7; EMs read sections 4 and 6; the Staff reviewer reads
  sections 3 and 9.
- **Why "non-scope" so prominently?** Multi-team RFCs attract scope
  creep in review ("while we're at it, why not also fix F-02?"). A
  non-scope list up front costs nothing to write and saves two
  review rounds.
- **Why "every intermediate state runnable"?** The migration plan is
  the part of the RFC most likely to fail halfway. If step 5 cannot
  ship on its own, step 8 will eventually ship broken because the
  migration ran out of quarter.
- **Why shadow-first rather than direct cut?** A direct cut on a
  shared feature view puts both downstream models at risk
  simultaneously. Shadowing one at a time is strictly cheaper than
  recovering from a blast-radius-of-two incident.
- **Why keep platform-team ownership *out* of scope?** This RFC is
  already multi-team (team A + platform + data). Adding platform
  ownership of the view adds a fourth approver and a new versioning
  contract. Keeping the view team-A-owned is the share-move
  equivalent of taking the path the exercise-03 ladder picked: the
  cheapest honest form of the share.
- **Why name an alternatives-considered section with the one the
  ladder picked?** The RFC is the forum where the share-vs-merge
  decision lands in writing. A reader coming in cold needs to see
  the rejected alternatives to trust the kept one.

---

## Implementation

The reference artefact is a **document**, not code. The step-by-step
execution for a learner is:

1. Pick **one** decision from exercise-03 — typically the
   biggest-ticket merge or share — and anchor the RFC against that
   finding ID and the specific ladder step that fired.
2. Draft the ten sections in the order given in §2.1, using the
   worked RFC in §2.2 as a shape reference (not a copy-paste
   template — the numbers and team names are synthesised).
3. Keep section 4 (scope / non-scope) explicit; the non-scope list
   is what prevents review-time scope creep across teams.
4. Express section 5 (proposed design) as a **diff against the
   blueprint from exercise-01**, not as a greenfield architecture
   lecture.
5. In section 6 (migration plan), make every step end in a
   production-runnable state and name an owner per step; include the
   "point of no return" step explicitly.
6. For share / platform moves, fill section 7 (ownership, versioning,
   deprecation) completely — the three things that otherwise become
   the next audit's drift finding.
7. In section 8, write **rollback per step**, not one global
   rollback.
8. In section 10, list approvers by name + role and keep open
   questions concrete enough to be closed in review (merge with
   them resolved, not deferred).
9. Validate against §3 and score against §4.

The output artefact is a single RFC document (< 10 pages). No code
is produced by this exercise; the RFC may contain interface sketches
(schema, API) but not implementation listings.

---

## 3. Validation steps

A finished multi-system RFC should pass all of these checks:

- [ ] Summary is three sentences or less and names *what, why,
      when*.
- [ ] Section 3 references the exercise-03 decision by finding ID and
      ladder step.
- [ ] Section 4 has a non-trivial non-scope list (if it is empty, the
      RFC is under-specified).
- [ ] Section 5 is a diff against the blueprint, not an architecture
      lecture.
- [ ] Section 6 is step-ordered; each step has an owner and ends in a
      production-runnable state.
- [ ] Section 7 is present and complete for any share / platform
      move. (Absent for pure merges that do not create a new shared
      surface.)
- [ ] Section 8 lists rollback *per step*, not one global rollback.
- [ ] Section 9 lists at least two real alternatives, including the
      one exercise-03 almost picked.
- [ ] Section 10 names approvers by role and team, and the open
      questions are concrete enough to answer in review.
- [ ] RFC is < 10 pages. Longer RFCs do not get read.

Reviewer dry-run: hand the RFC to a reviewer who has not seen the
preceding exercises. If they cannot state in one sentence what will
change about the blueprint after the RFC lands, section 5 is not
doing its job.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing RFC is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Summary** | missing or multi-paragraph | present but vague | 3 sentences naming what/why/when | plus pre-reads cleanly to someone with only the blueprint |
| **Decision anchor** | not referenced | mentions exercise-03 | names finding ID and ladder step | plus states which alternatives the ladder rejected |
| **Scope / non-scope** | blurred | scope only | both, honestly | plus pre-empts the top two likely scope-creep requests |
| **Design-as-diff** | prose architecture doc | one diagram | diff against blueprint + interface sketch | plus explicitly lists the columns / endpoints *not* lifted |
| **Migration plan** | no plan | ordered steps, no owners | ordered steps + owners + each step is runnable | plus explicit go/no-go criteria between steps |
| **Ownership of shared surface** | missing | named team | named IC + versioning + deprecation | plus secondary owner named and "when to promote to platform" criteria |
| **Risks & rollback** | global rollback only | per-step for some steps | per-step rollback + risk register | plus explicit "point of no return" step called out |
| **Alternatives** | missing | one alternative | ≥ 2 with rationale | plus the exercise-03 near-miss defended |
| **Approvers / open questions** | missing | listed by name only | by role + concrete open questions | plus pre-aligned with at least one approver before publishing |
| **Readability** | > 20 pages or unreadable | < 15 pages, dense | ≤ 10 pages, well-sectioned | plus each section stands alone for its intended reader |

Reviewer heuristics:

- If the migration plan has no dates, it will not ship. Push back.
- If every risk has "low likelihood", the RFC is not being honest.
- If "alternatives considered" is a single rejected strawman, the
  real alternatives were not surfaced.
- If platform-team ownership is implicit anywhere, make it explicit —
  implicit platform ownership becomes the next audit's forked-
  platform finding.
- If open questions are deferred past the merge, reject. Open
  questions get answered **in** review; merge is proof the questions
  closed.

---

## 5. Common mistakes

- **Writing a design doc, not an RFC.** A design doc describes one
  thing in detail. An RFC proposes a change across a boundary and
  asks approvers to agree. The difference is section 10 (approvers),
  section 9 (alternatives), and the mindset that the document is a
  negotiation, not a declaration.
- **Treating migration as an afterthought.** Multi-team RFCs fail at
  migration more often than at target design. Section 6 is the hard
  part; budget half the authoring time for it.
- **Skipping the rollback-per-step.** A global "revert if things go
  wrong" is not a rollback plan. Each step needs a specific undo.
- **Over-scoping.** Trying to use one RFC to solve F-01, F-02, and
  F-03 at once produces a document too big to review and too coupled
  to land. One RFC per decision, almost always.
- **Hiding platform ownership.** "The feature view will be shared" —
  with whom, on what cadence, with what version policy, maintained by
  whom at 3am? Share moves that do not name an owner on paper become
  the next audit's drift finding.
- **Burying open questions.** Listing 15 open questions signals the
  RFC is not ready; hiding all of them signals the author has not
  looked hard enough. The honest number is usually 2–5.
- **Approvals-as-notification.** "I'll merge this Friday unless
  somebody objects" is not a consent-based approval across teams. Get
  explicit `approved` from each named approver.
- **No "point of no return".** Every migration has one. Call it out
  so reviewers know the step to be most careful about.
- **Writing in the RFC the arguments that belonged in exercise-03.**
  The RFC's section 3 points at the decision; it does not re-litigate
  it. If reviewers push back on the *decision*, the correct move is
  to update the exercise-03 doc, not to rewrite the RFC.

---

## 6. References

- [1] NIST AI Risk Management Framework (AI RMF 1.0) — RFCs that
  change which team owns an AI system should restate how GOVERN /
  MAP / MEASURE / MANAGE responsibilities transfer in the proposed
  target state. <https://www.nist.gov/itl/ai-risk-management-framework>.
- [2] OWASP Machine Learning Security Top 10 — referenced in the
  worked RFC's section 8 when a shared feature view creates a
  single ingress point for data-poisoning risk.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [3] MITRE ATLAS — same context: multi-system consolidation changes
  which team's RFC must reason about the ATLAS tactic surface.
  <https://atlas.mitre.org/>.
- Previous exercises:
  `modules/mod-402-multi-team-ml-architecture/exercise-01-portfolio-blueprint-first-pass/SOLUTION.md`,
  `modules/mod-402-multi-team-ml-architecture/exercise-02-identify-duplication-and-drift/SOLUTION.md`,
  `modules/mod-402-multi-team-ml-architecture/exercise-03-merge-split-share-decision-doc/SOLUTION.md`.
- Learning file:
  `lessons/mod-402-multi-team-ml-architecture/exercises/exercise-04-multi-system-rfc-authoring.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
