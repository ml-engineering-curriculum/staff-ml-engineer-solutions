# Exercise 02 — Identify Duplication and Drift (Solution)

Reference solution for
`lessons/mod-402-multi-team-ml-architecture/exercises/exercise-02-identify-duplication-and-drift.md`.

---

## 1. Solution overview

The exercise asks the learner to take the portfolio blueprint from
exercise-01 and produce a **duplication-and-drift report**: a short
written artefact that calls out, column-by-column, where teams are
re-building the same thing in parallel (duplication) and where
previously-shared components have diverged into N nearly-identical
forks (drift). The output is a prioritised list that the merge /
split / share decision doc in exercise-03 can act on.

The point is not to prove duplication exists; most ML portfolios have
plenty. The point is to be **honest about which duplication costs
something** — not every duplicated two-tower retrieval code path is a
problem, and not every converged-looking stack is actually
interchangeable. A learner who comes back with "all six teams should
use the same feature store" has usually found a slogan, not a finding.

The reference answer therefore:

- Fixes a **finding schema** so a reviewer can scan the report quickly.
- Supplies two **detection procedures** (one for duplication, one for
  drift).
- Walks through a **worked example** against the synthesised
  blueprint from exercise-01.
- Supplies a **rubric**.

---

## 2. Worked answer

### 2.1 What counts as duplication vs. drift

| Term | Definition | Canonical smell |
|---|---|---|
| **Duplication** | N teams independently built the same capability with no shared code path and no shared contract. | Two feature pipelines, same source table, same join keys, different column names. |
| **Drift** | A capability that *was* shared is now maintained as N variants, each diverging. | A training harness forked a year ago; both copies still "work" but no longer accept the same config. |
| **Convergent evolution** | Independently-built systems look the same because the problem is the same. Looks like duplication but isn't necessarily a problem. | Everyone uses XGBoost for a tabular classifier because XGBoost is the right choice. Consolidating under one wrapper buys little. |
| **Forked platform** | Special case of drift: a team forked a platform-owned component to add a feature and the platform never took the change back. | Serving framework patched in-tree by team B six months ago; platform is at head, team B is at head minus patch. |

The report must distinguish these four. Calling convergent evolution
"duplication" and recommending consolidation is the modal failure.

### 2.2 Finding schema

Every finding in the report is one row with these fields:

| Field | Purpose |
|---|---|
| **ID** | `F-01`, `F-02`, … so the exercise-03 decision doc can reference findings by ID. |
| **Kind** | duplication / drift / forked-platform / convergent-evolution. |
| **Location** | which blueprint columns are involved (`A1, A2, B2`). |
| **Layer** | which blueprint layer this lives on (model / serving substrate / data & features / eval & monitoring). |
| **What is the same** | one sentence. The thing that is or was shared. |
| **What is different** | one sentence. The seam that makes consolidation non-trivial, or `—` if nothing material differs. |
| **Cost today** | measurable or at least name-able cost right now (engineer-weeks per quarter, duplicated on-call load, divergent behaviour at a user-visible seam). |
| **Cost on trajectory** | what gets worse if nothing changes, over the next 2–4 quarters. |
| **Evidence** | pointer to code / dashboard / interview that supports the finding. If none, mark `evidence: none` and move it to the backlog. |
| **Severity** | `S1 / S2 / S3` — S1 if a user-facing divergence or an on-call hazard, S2 if an engineer-cost drag, S3 if a cleanliness issue. |

### 2.3 Detection procedures

#### 2.3.1 Duplication (parallel builds)

Walk the blueprint column-by-column:

1. **Data & features layer.** For each pair of columns whose cells name
   a *shared source* (same database table, same event stream), check
   whether the pipelines that transform that source are shared or
   parallel. If parallel, open a finding.
2. **Model layer.** For each pair of columns with the same model family
   (two "two-tower retrieval"s, two "GBDT ensemble"s), ask whether
   training code is shared. If parallel, note it — but check §2.1
   before declaring duplication (XGBoost on tabular data is routinely
   convergent evolution, not duplication).
3. **Eval & monitoring layer.** For each pair of columns that measure
   the same underlying concept (e.g. "CTR", "user satisfaction",
   "safety reject rate"), check whether the metric is computed from
   the same windowed definition in the same place. If not, this is
   high-cost duplication: the business thinks it has one metric and
   actually has N.
4. **Serving substrate layer.** Shared substrate is the usual case; a
   finding here looks like the opposite — divergent substrate for
   models that could share one.

Red flag that this step was skipped: a finding whose "evidence" field
is "I remember team A built their own". Not evidence. Must show the
code path or a dashboard.

#### 2.3.2 Drift (divergent forks of a once-shared thing)

For each shared component the platform team claims to own (feature
store, training harness, eval framework, serving runtime):

1. **List the known callers.** From the blueprint, which columns
   import / depend on / inherit from this component?
2. **For each caller, record the version.** Commit hash, container
   tag, config version — whatever identifies "which variant is this
   team running".
3. **Compute the spread.** If all callers are within one minor version
   of HEAD, no drift finding. If the spread is more than ~2 quarters of
   releases, or if any caller is on a long-lived fork, open a drift
   finding (or a forked-platform finding if there is an actual fork
   branch).
4. **For each divergent caller, ask the owning team: what patch did
   you not upstream, and why?** The answer is the finding's "what is
   different" field. If the answer is "I don't remember", that is also
   a finding — and a severity bump.

### 2.4 Worked example (illustrative — synthesised, not real)

Continuing the three-team / six-column synthesised blueprint from
exercise-01. All dollar figures and engineer-week counts below are
illustrative and must not be cited as evidence.

**F-01 — Duplicated two-tower retrieval & catalog features.**

| | |
|---|---|
| Kind | duplication |
| Location | A1 (home-feed rank), A2 (search rank) |
| Layer | model + data & features |
| What is the same | Both train a two-tower retrieval on near-identical catalog features, trained weekly. |
| What is different | Different negative sampling strategy; A2's recipe is three months newer. |
| Cost today | ~1–2 engineer-weeks per quarter in parallel maintenance across A1 and A2. |
| Cost on trajectory | A1's recipe will diverge further as A2 keeps iterating. The business will quietly accept a worse home feed than it has evidence for. |
| Evidence | `teamA/retrieval/train_home.py`, `teamA/retrieval/train_search.py` — ~70% overlap by `diff`. |
| Severity | **S2** |

**F-02 — Divergent definitions of "fraud precision".**

| | |
|---|---|
| Kind | duplication (of a metric definition) |
| Location | B1 (fraud triage) and the finance dashboard the CFO reads |
| Layer | eval & monitoring |
| What is the same | Both claim to report "fraud precision at the triage queue". |
| What is different | B1 computes on a rolling 7-day window from `events.payments`; finance dashboard computes on a calendar month from a finance-owned `finance.disputes` table joined differently. |
| Cost today | The two numbers disagree by a few percentage points in most months and nobody has reconciled them. |
| Cost on trajectory | The next incident post-mortem will cite the wrong one. |
| Evidence | Both SQL definitions pulled; join semantics differ. |
| Severity | **S1** |

**F-03 — Forked serving runtime on team B.**

| | |
|---|---|
| Kind | forked-platform |
| Location | B1, B2 |
| Layer | serving substrate |
| What is the same | Both run on internal serving runtime. |
| What is different | Team B carries a local patch that adds a per-request budget enforcer; platform team never merged it. |
| Cost today | On-call for team B now includes the runtime, not just the model. |
| Cost on trajectory | Platform runtime will ship a conflicting change (budget enforcer landing upstream, probably incompatibly) within ~2 quarters. |
| Evidence | `teamB/serving-runtime` branch `b-budget-enforcer`, last merged from head 2024-Q4. |
| Severity | **S2** |

**F-04 — Team C has no production monitoring on two tier-{2,3} models.**

| | |
|---|---|
| Kind | drift (of monitoring coverage, measured against portfolio norm) |
| Location | C1, C2 |
| Layer | eval & monitoring |
| What is the same | The rest of the portfolio has at least one production signal; C1/C2 have none. |
| What is different | Owners never wired up the standard portfolio monitoring. C2 has no IC owner at all. |
| Cost today | No visibility. Model could be broken; the portfolio would not know. |
| Cost on trajectory | First outage is the one that teaches the organisation. Maps directly to NIST AI RMF **MEASURE** function gap [1]. |
| Evidence | Monitoring dashboard — C1/C2 absent. |
| Severity | **S1** |

**F-05 — Both teams built identical device-fingerprint features.**

| | |
|---|---|
| Kind | duplication |
| Location | B1, B2 |
| Layer | data & features |
| What is the same | Both compute a device-fingerprint feature from `events.payments`. |
| What is different | Same engineer wrote both pipelines. Logic is identical except for one column rename. |
| Cost today | Negligible — same person, same code. |
| Cost on trajectory | When that engineer leaves, this becomes an S2. |
| Evidence | Both pipelines in team B's repo. |
| Severity | **S3** |

**N-01 — Not a finding: XGBoost in B1 and B2.**

Called out explicitly so the reader knows it was considered:

> B1 and B2 both use GBDT ensembles. This is **convergent evolution**
> (both are tabular binary classifiers; GBDT is the straightforward
> choice). There is no code reuse and no contract to share. Not opening
> a finding; consolidation here would save roughly nothing and cost a
> reorg.

### 2.5 Decision rationale

- **Why the four-way distinction?** A duplication-finding report that
  cannot distinguish duplication from convergent evolution will over-
  recommend consolidation; a report that cannot distinguish drift
  from forked-platform will mis-route the conversation to the wrong
  team. The decision doc in exercise-03 branches on this field.
- **Why require evidence?** The modal failure of "staff spots
  duplication" is that the spot was from memory, two years out of
  date, and the team already consolidated. Evidence pointers prevent
  recommending work that is already done.
- **Why cost-today and cost-on-trajectory, not one "impact" score?**
  Low-today / high-trajectory findings (F-05) and high-today /
  low-trajectory findings behave differently in exercise-03. Lumping
  them loses the information the decision needs.
- **Why severity on a 3-point scale, not a 5-point?** Enough to sort
  the backlog, not so many points that every finding becomes an S3.
- **Why call out non-findings explicitly (N-01)?** The report's
  credibility hinges on the reader seeing you *rejected* candidates,
  not just that you *found* candidates. Otherwise the reader assumes
  you did not look at the obvious ones.

---

## Implementation

The reference artefact is a **document**, not code. The step-by-step
execution for a learner is:

1. Classify every candidate against the four-way distinction in §2.1
   (duplication / drift / convergent evolution / forked platform).
2. For each kept candidate, fill out the finding schema in §2.2 —
   including an **evidence** pointer (code path, dashboard, or
   interview); candidates without evidence move to the backlog.
3. Run the duplication detection procedure in §2.3.1 column-by-column
   across the blueprint from exercise-01.
4. Run the drift detection procedure in §2.3.2 for each
   platform-owned component.
5. Record at least one explicit **non-finding** so the reader can
   see candidates that were rejected.
6. Compare the result against the illustrative worked example in §2.4
   for shape (not content — the findings there are synthesised).
7. Validate against §3 and score against §4.

The output artefact is a prioritised findings list (≤ one page +
table). No code is produced by this exercise.

---

## 3. Validation steps

A finished duplication-and-drift report should pass all of these
checks:

- [ ] Every finding has a non-empty **evidence** field (code path,
      dashboard, or interview transcript).
- [ ] Every finding has a **kind** from the fixed set.
- [ ] At least one **non-finding** is called out (shows that candidates
      were rejected, not just accepted).
- [ ] Severity is assigned, and the S1s are explicitly argued (not just
      asserted).
- [ ] Findings reference blueprint columns from exercise-01 by name,
      not by vague descriptions ("the fraud models").
- [ ] Each finding's "cost today" is at least name-able — a finding
      whose cost is "it feels bad" is not yet a finding, it is a hunch.
- [ ] Report is small — ≤ one page plus a table of findings. If it is
      longer, severities are probably over-inflated.

Reviewer dry-run: ask the learner "which finding goes first in the
decision doc?" If they cannot answer without re-reading the whole
report, the severities are not doing their job.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing report is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Kind discipline** | everything labelled "duplication" | mostly correct, confuses drift and forked-platform | the four-way distinction used correctly | plus explicit non-findings for convergent-evolution candidates |
| **Evidence** | hand-wave / from memory | some evidence, some not | every finding has a concrete pointer | plus the pointer survives a spot check |
| **Cost framing** | single "impact" score | cost today only | cost today + trajectory, both plausible | plus cost expressed in terms a non-ML EM would recognise |
| **Severity calibration** | unused or all one value | mostly sensible | S1 / S2 / S3 roughly correlates with portfolio risk | plus S1 findings explicitly argued |
| **Coverage** | one layer only | two layers | at least three of the five blueprint layers | plus deliberate justification for layers *not* covered |
| **Prose** | headline words only ("tech debt") | descriptive | each finding readable cold by a reviewer with the blueprint in hand | plus unambiguous reference back to blueprint column IDs |
| **Non-findings** | missing | one | ≥ 2 explicit non-findings | plus explains why each would have been tempting to call a finding |

Reviewer heuristics:

- If no non-findings, push back. In a real portfolio, at least a
  couple of candidates will be convergent evolution.
- If every finding is on the model layer, the learner looked where the
  glory is. Data / features / eval are usually where the real
  duplication cost lives.
- If every severity is S1, calibrate down. S1 should be rare.
- If the report's "cost today" is universally in engineer-weeks and
  never in on-call load / user-visible divergence / compliance
  surface, the learner is seeing one dimension of cost.
- A report that proposes solutions is doing exercise-03 early.
  Push the solutions out; keep the report to **findings** only.

---

## 5. Common mistakes

- **Treating every parallel build as duplication.** Convergent
  evolution is real. Flag it, say why it is not a finding, and move
  on.
- **Evidence by vibes.** "I'm pretty sure team A built their own
  feature pipeline." Not a finding until there is a code path or a
  dashboard pointer.
- **Missing the metric-definition class of duplication.** Two teams
  reporting the same metric name on different definitions is usually
  the highest-leverage finding in the whole report; it is also the one
  learners most often skip because it does not look like "code".
- **Confusing drift with forked-platform.** Drift is "we both took the
  same thing and let it rot differently". Forked-platform is "I
  actively changed it and never upstreamed". The consolidation move
  for each is different.
- **Not distinguishing cost-today from cost-on-trajectory.** F-05 in
  the worked example has near-zero cost today and only matters when
  the sole owner leaves. A report that scores it the same as F-02
  (live dashboard disagreement) mis-prioritises both.
- **Recommending the fix in the report.** The report is for
  **findings**. The decision doc is for recommendations. Separating
  them forces the reader to agree there is a problem before being
  asked to agree on the solution.
- **Portfolio pattern-matching without evidence.** "Three teams, three
  feature stores, consolidate." Maybe — but check first whether any
  two of them actually serve interchangeable features. Routinely they
  do not.

---

## 6. References

- [1] NIST AI Risk Management Framework (AI RMF 1.0) — provides the
  MEASURE function gap vocabulary used in F-04.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- OWASP Machine Learning Security Top 10 — relevant when a duplication
  finding is on a security-adjacent model (fraud, abuse), because
  divergent implementations also mean divergent attack surfaces.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- MITRE ATLAS — same caveat; divergent implementations mean divergent
  coverage of adversarial tactics.
  <https://atlas.mitre.org/>.
- Previous exercise:
  `modules/mod-402-multi-team-ml-architecture/exercise-01-portfolio-blueprint-first-pass/SOLUTION.md`
  — the blueprint this report reads from.
- Learning file:
  `lessons/mod-402-multi-team-ml-architecture/exercises/exercise-02-identify-duplication-and-drift.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
