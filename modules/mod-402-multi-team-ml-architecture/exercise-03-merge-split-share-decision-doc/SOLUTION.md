# Exercise 03 — Merge, Split, Share — Decision Doc (Solution)

Reference solution for
`lessons/mod-402-multi-team-ml-architecture/exercises/exercise-03-merge-split-share-decision-doc.md`.

---

## 1. Solution overview

The exercise asks the learner to take the findings from exercise-02
and produce a **decision doc**: for each finding, which of the three
moves is correct — **merge** (consolidate into one system owned by one
team), **split** (recognise that what looks like one problem is
actually two with different owners), or **share** (lift the shared
piece into a platform / library / service that all teams consume). The
doc proposes, for each S1 and S2 finding, a specific move, a named
owner, and a recoverable exit if the move fails.

The reference answer is deliberately *not* a template to copy-paste.
Choosing merge vs. split vs. share is the central judgment call of
multi-team ML architecture; a learner who turns in a filled-in
template without rationale has done the exercise wrong. What this
solution offers is the **decision framework** the rationale should
rest on, a **worked example** running the framework over the findings
from exercise-02, and a **rubric** a reviewer can use.

The reference answer therefore:

- Fixes the **three moves** (merge / split / share) and when each is
  right.
- Gives a **decision ladder** — the questions to ask, in order.
- Walks through each exercise-02 finding end-to-end.
- Supplies a **rubric** and common-mistakes list.

---

## 2. Worked answer

### 2.1 The three moves

| Move | What it means | When it is right |
|---|---|---|
| **Merge** | Consolidate N parallel implementations into one, under one team. The other teams become consumers of a single system, not of a shared abstraction. | The thing is genuinely one thing; one team can plausibly own it; cross-team coupling is already low. Cheapest long-term; largest short-term re-org cost. |
| **Split** | Recognise that two implementations are actually two different things that only *look* alike. Document the seam; stop trying to converge them. | Interfaces look similar but SLOs, data, or correctness bars differ in ways that would make a merged system satisfy neither consumer. Also: convergent evolution where neither team is paying for the duplication. |
| **Share** | Extract the common piece into a platform / library / service with clear versioning; each team keeps its own system on top. | The common piece is stable, the per-team pieces are not; or multiple teams need the same capability but on different schedules. Introduces new platform surface — the ongoing cost nobody plans for. |

**Share is the most common wrong answer.** It is the diplomatic
choice; it feels like it respects everyone's autonomy; and it is
routinely the move that produces the forked-platform findings in the
*next* audit cycle, because "shared" components with no owner, no
versioning, and no deprecation policy decay into N variants within a
year.

### 2.2 The decision ladder

For each finding, run through these questions in order. Stop at the
first `yes`.

1. **Is the work actually convergent evolution?** (i.e. this was
   flagged in exercise-02 as a non-finding or marginal.) → **Split**:
   write down the seam, close the finding, move on.
2. **Is the thing truly one thing with one consumer archetype?** —
   same SLOs, same correctness bar, same cadence of change, same
   regulatory surface. → **Merge** under the team closest to the
   business owner. Spell out the retirement plan for the losing
   implementation.
3. **Is the common piece stable and the per-team differences
   principled?** — i.e. the thing varies in ways that are real
   (different SLOs, different data), and the shared substrate varies
   in ways that are not. → **Share**, with an explicit platform owner,
   versioning policy, and deprecation policy up front.
4. **Would merging require re-orging teams?** → If yes and the
   business is not re-orging anyway, prefer **share**. Merge against
   an unwilling owning team never lands.
5. **Can the current state limp along for one more quarter without a
   user-visible failure?** → If yes, mark the finding `defer` and
   move on. Not every S2 is this quarter's work.
6. If you reach here, you have an S1 that resists all three moves.
   Write it up as an **escalation**: a finding that needs the next
   level of leadership to adjudicate (e.g. because two VPs each own
   half of the duplication and merge requires one of them to give up
   control). Do not force a move the doc cannot deliver.

### 2.3 Finding-by-finding decisions (worked example — illustrative)

Running the ladder against the findings from the exercise-02 worked
example. All names and costs below are synthesised; do not cite.

#### F-01 — Duplicated two-tower retrieval & catalog features (A1, A2)

**Decision: Share** (feature pipeline), **Split** (training recipe).

- Ladder: not convergent (same team, same source, same output). Not
  one thing (home-feed and search have different negative-sampling
  needs). Common piece (feature table from `catalog`) is stable;
  per-system training recipes are not.
- **Share** move: lift the catalog feature pipeline into a
  team-A-owned feature view with a versioned contract. Both A1 and A2
  consume it. Define today who owns the pipeline (named IC), what the
  release cadence is, and what the deprecation policy is for v0 (the
  current parallel code paths).
- **Split** move: leave the two training recipes alone. Document the
  fact that they are intentionally different, with the negative-
  sampling choice as the main axis of difference. Add a note in the
  team-A README.
- Owner: team A, IC `J` (same person owns both callers today, which
  is why this is the low-risk move).
- Cost: ~2 engineer-weeks to lift the feature view; near-zero
  ongoing.
- Exit: if the feature view does not reach parity on either downstream
  model by the end of next quarter, roll back to parallel pipelines
  and reopen F-01 as "share: failed → merge".

#### F-02 — Divergent definitions of "fraud precision"

**Decision: Merge** (metric definition), then **Share** (serve from one
place).

- Ladder: not convergent — the metric has one business meaning. The
  thing is truly one thing (there is one "fraud precision"; the
  business reads one number); divergence is accidental, not
  principled. Merge.
- Merge move: jointly reconcile the definition (team B + finance +
  data). One owner publishes the canonical definition in a shared
  metrics repo; both the triage dashboard and the finance dashboard
  consume from it.
- This is **S1**: a divergent business metric is actively misleading
  leadership right now.
- Owner: team B IC, with finance analyst as named reviewer.
- Cost: low in engineering; non-trivial in meetings.
- Exit: if the finance team refuses to adopt the reconciled
  definition, escalate — this is not an engineering decision anymore.

#### F-03 — Forked serving runtime on team B

**Decision: Share** (upstream the fork), optionally **Merge** (collapse
the fork branch).

- Ladder: not convergent. Not one thing — the fork is intentionally
  different (per-request budget enforcer). But the *runtime* is
  genuinely shared across the whole org; team B's divergence is a
  patch the platform never took.
- Share move: platform team takes the budget-enforcer patch upstream
  with a flag; team B switches to the flagged head of the platform
  runtime; the fork branch is deleted.
- If platform cannot take the patch within one quarter, degrade to a
  temporary **merge** where team B owns the fork *explicitly* with
  versioning and a scheduled quarterly reconciliation — not the
  default of nobody owning the fork.
- Owner: platform IC drives, team B IC consulted.
- Exit: if the patch cannot be upstreamed and the fork cannot be
  versioned, escalate — the runtime is a single point of failure.

#### F-04 — Team C has no production monitoring (C1, C2)

**Decision: Share** (consume platform monitoring).

- Ladder: not convergent. Not one thing — C1 and C2 are different
  models. But monitoring is the canonical case of "do not build your
  own"; the capability already exists elsewhere in the portfolio.
- Share move: team C wires C1 and C2 into the portfolio's standard
  monitoring stack (whatever team A and B already use). Name a C2 IC
  before the wiring starts; a model with no owner and no monitoring
  is a candidate for retirement, not consolidation.
- This is **S1**: no monitoring is a known portfolio risk, and maps
  directly to a gap in the NIST AI RMF **MEASURE** function [1].
- Owner: team C EM owns naming an IC; platform IC owns the wiring.
- Exit: if there is no willing IC for C2 after one month, propose
  C2 retirement to the portfolio owner.

#### F-05 — Device-fingerprint feature built twice (B1, B2)

**Decision: Defer** (eventually: **share**).

- Ladder: same engineer owns both copies today, so cost is
  near-zero. The thing is truly one feature, so when it does become
  a problem it will want to be shared. But acting now is cheaper than
  not acting only if someone is about to leave the team.
- Defer move: add a note in the team-B README that the two pipelines
  must co-change; set a tripwire ("when this IC leaves, F-05 becomes
  this-quarter work").
- Severity: **S3** → stays S3 unless the tripwire fires.
- Owner: team B IC.

#### N-01 — XGBoost in B1 and B2 (not a finding in exercise-02)

**Decision: Split** (recognise convergent evolution).

- Ladder step 1 fires. Document explicitly: "these two models look
  alike because the problem is the same. We are not consolidating.
  Future audits should recognise this and not reopen."

### 2.4 The one-page summary (required deliverable)

The decision doc ends with a one-page summary — this is the artefact
leadership actually reads. Illustrative shape:

| ID | Finding (short) | Move | Owner | This quarter / Next / Defer | Exit |
|---|---|---|---|---|---|
| F-02 | Divergent fraud-precision definitions | Merge → Share | team B IC + finance reviewer | **This quarter** (S1) | escalate if finance refuses |
| F-04 | No monitoring on C1/C2 | Share | team C EM + platform IC | **This quarter** (S1) | retire C2 if no IC after 1 month |
| F-03 | Forked serving runtime (B) | Share (upstream) | platform IC drives | Next quarter | time-boxed merge fork if upstreaming fails |
| F-01 | Parallel retrieval pipelines (A1/A2) | Share features + Split recipes | team A IC `J` | Next quarter | roll back to parallel, reopen |
| F-05 | Duplicate device-fp feature (B) | Defer (tripwire: IC departure) | team B IC | Defer | — |

### 2.5 Decision rationale

- **Why three moves and not five?** Any finer taxonomy is a palette
  for indecision. Three is enough to force a clear answer; "share"
  absorbs most nuance anyway.
- **Why bias against "share" by default?** A share move adds a new
  owner, a versioning contract, and a deprecation policy. If those
  three things are not named in the doc, the "share" move is almost
  certain to become the next audit's **drift** finding.
- **Why require a named exit per decision?** Multi-team architecture
  moves routinely fail halfway. A decision doc without an exit
  produces a stranded half-migration two quarters later — and an
  incident when the half-migrated thing breaks and nobody owns it.
- **Why the ladder, not a scoring matrix?** Scoring matrices give
  every finding a 2.4-out-of-5 that could go either way. The ladder
  forces a yes/no per question and stops at the first yes.
- **Why map this exercise to NIST AI RMF?** The AI RMF emphasises
  that governance (GOVERN) and measurement (MEASURE) are *portfolio*
  properties, not per-system ones [1]. Merge / split / share is the
  concrete mechanism by which a portfolio implements those functions
  consistently.

---

## Implementation

The reference artefact is a **document**, not code. The step-by-step
execution for a learner is:

1. For every S1 and S2 finding from exercise-02, run the decision
   ladder in §2.2 from question 1 downward; stop at the first `yes`.
2. Record the **move** (merge / split / share / defer / escalate),
   the named **IC owner**, a **time bucket** (this quarter / next /
   defer), and a concrete **exit** per the shape shown in the
   finding-by-finding worked example in §2.3.
3. For every `share` decision, additionally name versioning policy
   and deprecation policy — this is the hygiene check §2.5 calls out
   as the usual failure mode.
4. For every `merge` decision, name the retirement plan for the
   losing implementation.
5. For every `split` decision, document the seam so the next audit
   does not re-open the finding.
6. For every `defer` decision, name a tripwire that re-opens it
   automatically.
7. Produce the one-page summary table required by §2.4 so leadership
   has something sortable to read.
8. Validate against §3 and score against §4.

The output artefact is a decision doc whose centrepiece is the
one-page summary table. No code is produced by this exercise.

---

## 3. Validation steps

A finished decision doc should pass all of these checks:

- [ ] Every S1 and S2 finding from exercise-02 has a decision.
- [ ] Every decision names: move, owner (**named IC**, not team), a
      time bucket, and an exit.
- [ ] `share` decisions each name an owner, a versioning policy, and
      a deprecation policy for the current state. If any of the three
      is missing, the decision is incomplete.
- [ ] `merge` decisions each name the retirement plan for the losing
      implementation.
- [ ] `split` decisions each document the seam that makes the two
      things actually two.
- [ ] `defer` decisions each name a **tripwire** that re-opens the
      finding automatically.
- [ ] One-page summary table is present and sortable by severity.
- [ ] At least one `escalation` or explicit statement that none were
      needed. (An absent escalation section is suspicious: real
      portfolios have at least one undecidable finding.)

Reviewer dry-run: ask the learner to simulate the move on F-01 (or
the equivalent in their portfolio). If they cannot describe the first
code change in one sentence, the decision is not yet actionable.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing decision doc is ≥ 2 on every
row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Move discipline** | one move used for everything | mostly correct, some share-by-default | three moves used appropriately | plus `defer` / `escalate` used when neither action nor decision is right |
| **Rationale** | not given | one line per decision | ladder visible, decision follows | plus explicit mention of the question in the ladder that fired |
| **Ownership** | team-owned | named IC for some | named IC for every decision | plus rationale for *why* that IC and not another |
| **Exits** | missing | present but vague | every non-defer decision has a concrete exit | plus the exit is cheaper than the original decision to execute |
| **Share-move hygiene** | share-moves lack versioning/deprecation | partial | every share-move names owner + versioning + deprecation | plus names the risk it might become next-audit drift |
| **Escalations** | buried as decisions | mentioned | explicit escalation section, with the question for leadership | plus pre-reads the escalation with the relevant EMs before sending |
| **Summary table** | missing | present, hard to read | one page, sortable, decision-ready | plus annotated with portfolio-level dependency notes |

Reviewer heuristics:

- If >70% of decisions are `share`, the learner is diplomatic, not
  decisive. Push back on at least two.
- If 0% of decisions are `share`, the learner is building empires.
  Push back on at least one.
- If every decision is "this quarter", the quarter has already failed.
  Force at least one `defer` with a tripwire.
- If no `escalation` and no explicit statement that none were needed,
  ask: which two VPs would have to agree for the biggest move to
  land? If the answer is "I'm not sure", that is an escalation.

---

## 5. Common mistakes

- **Treating "share" as a default.** Picking share avoids disagreement
  in the room; it also adds platform surface that nobody plans to
  own. If the decision is `share`, the doc must earn it with a named
  owner, a versioning policy, and a deprecation policy.
- **Merging across unwilling owners.** A merge decision that requires
  two VPs to agree before any code moves is not a decision; it is an
  escalation dressed as a decision. Call it what it is.
- **Splitting without documenting the seam.** The point of a split is
  that the next audit cycle does not re-open the finding. If the seam
  is not written down, it will.
- **No exit.** A decision doc without exits is a plan that can only
  succeed; real portfolios have moves that fail. Design the
  reversible path before committing.
- **Deferring without a tripwire.** Deferred findings that are not
  automatically re-opened on a signal (IC departure, next audit,
  next re-org) are findings that will become incidents.
- **Owner by team.** "Owned by team B" is owned by nobody. Name the
  IC.
- **Doing exercise-04 inside exercise-03.** The RFC in exercise-04 is
  the implementation plan for the biggest-ticket decision here. The
  decision doc is the *decision*; the RFC is the *how*. Mixing them
  produces a 20-page decision doc that nobody reads.
- **Over-scoping.** Trying to decide every S1, S2, and S3 at once
  produces a decision doc too big to review. Pick the S1s and the
  top-few S2s; defer the rest with tripwires.

---

## 6. References

- [1] NIST AI Risk Management Framework (AI RMF 1.0) — the GOVERN /
  MAP / MEASURE / MANAGE framing used in the F-04 rationale.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- OWASP Machine Learning Security Top 10 — security-relevant when a
  merge / split / share decision changes who owns an
  adversarially-exposed model.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — same caveat; consolidation moves change which team
  carries the ATLAS-coverage obligation.
  <https://atlas.mitre.org/>.
- Previous exercises:
  `modules/mod-402-multi-team-ml-architecture/exercise-01-portfolio-blueprint-first-pass/SOLUTION.md`,
  `modules/mod-402-multi-team-ml-architecture/exercise-02-identify-duplication-and-drift/SOLUTION.md`.
- Next exercise:
  `modules/mod-402-multi-team-ml-architecture/exercise-04-multi-system-rfc-authoring/SOLUTION.md`
  — the RFC turns one of the decisions here into a cross-team
  implementation plan.
- Learning file:
  `lessons/mod-402-multi-team-ml-architecture/exercises/exercise-03-merge-split-share-decision-doc.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
