# Exercise 01 — Portfolio Blueprint First Pass (Solution)

Reference solution for
`lessons/mod-402-multi-team-ml-architecture/exercises/exercise-01-portfolio-blueprint-first-pass.md`.

---

## 1. Solution overview

The exercise asks the learner to produce a **first-pass portfolio
blueprint** of the ML systems in the org they are becoming responsible
for at staff altitude — one page (or one wall) that shows every model in
production, who owns it, the data it depends on, the infrastructure it
runs on, and the product metric it moves. The point is not to produce an
architecture diagram good enough to publish; it is to force the learner
to see the portfolio as a *single object* with shared risk, shared
substrate, and shared decay — the view that nobody below staff altitude
is paid to hold.

The reference answer therefore:

- Fixes a **blueprint schema** (five layers + metadata) so first passes
  across learners / teams are comparable.
- Shows one **worked example** on a synthesised three-team portfolio.
- Supplies a **rubric** and a short **validation protocol** a reviewer
  can run in roughly thirty minutes.

> This solution is a framework. Do **not** copy the worked example's
> model names or metrics into a real artefact; run the blueprint on the
> portfolio you actually own.

---

## 2. Worked answer

### 2.1 Blueprint schema (five layers)

A first-pass blueprint has five horizontal layers. Each production ML
system occupies a column; each layer is a row. Every cell is either
filled (with one short noun phrase) or explicitly marked `—` so missing
information is visible.

| Layer | What goes in the cell | Why staff cares |
|---|---|---|
| **Product surface** | The product feature or workflow the model is behind (e.g. "home-feed ranking", "fraud triage queue") | This is the altitude at which the portfolio has a shared story for the CEO / product org. |
| **Model** | Model family, size, training recipe owner (e.g. "two-tower retrieval, trained weekly, team A owns") | Whether the model is a bespoke build or a shared recipe determines whether a consolidation move is cheap or expensive later. |
| **Serving substrate** | Runtime, hardware class, latency SLO target | Shared substrate is the single biggest consolidation lever; this is where it becomes visible. |
| **Data & features** | Primary training tables, feature source, freshness contract | Duplicated feature pipelines across columns surface here. |
| **Eval & monitoring** | Offline eval harness, online metric, drift / safety signals | Portfolios that look tidy on paper routinely have 2–3 columns with no production monitoring at all. |

Metadata captured once per column (above the layer rows):

- **Owner** (team + named engineer accountable today).
- **Launch date** (first production serving).
- **Business tier** (tier-1: revenue / safety / legal; tier-2: direct user
  experience; tier-3: internal or exploratory).
- **Known cross-dependencies** (which other columns it reads from or
  writes to).

### 2.2 Procedure

1. **Enumerate the columns.** Walk the org chart and any ML registry /
   serving dashboard the platform team owns. Every production model
   gets one column; dormant / shadow models get a column marked
   `status: shadow`. Keep going until you can name every model that
   scores live traffic, even the ones nobody talks about.
2. **Fill the five layers.** Shortest phrase that still identifies the
   thing. "Two-tower retrieval" is better than "retrieval model"; "BigQuery
   `events.clicks`" is better than "the clicks table".
3. **Fill the metadata row.** Owner is a *named* engineer, not a team.
   If the team owns it but no engineer does, record `owner: team, IC: —`
   — a missing IC is itself a finding.
4. **Mark the edges.** Draw an explicit edge wherever one column's
   `Data & features` row names an artefact produced by another column
   (e.g. embeddings produced by column B consumed by column D).
5. **Color the columns by tier.** Tier-1 systems get distinct visual
   weight (bold border / background shade); staff attention budget
   should obviously track tier.
6. **Circle the unknowns.** Any `—` cell, any `owner: team, IC: —`, any
   edge you drew from memory and have not confirmed with the owning team
   — circle it in red. This is where the next pass goes.
7. **Write the one-paragraph summary.** Three sentences: how many
   systems in the portfolio, how many tier-1, and the two or three
   biggest things the blueprint makes visible that nobody mentioned
   before.

### 2.3 Worked example (illustrative — synthesised, not real)

A fictional three-team portfolio at a mid-size commerce company. Three
teams, six production models. Columns run left-to-right by business
tier.

| | **A1 Home-feed Rank** | **A2 Search Rank** | **B1 Fraud Triage** | **B2 Payment Risk** | **C1 Review Summaries** | **C2 Image Tagger** |
|---|---|---|---|---|---|---|
| Owner | team A, eng **J** | team A, eng **J** | team B, eng **K** | team B, eng **L** | team C, eng **M** | team C, eng — |
| Tier | **tier-1** | **tier-1** | **tier-1** | **tier-1** | tier-2 | tier-3 |
| Launched | 2024-Q1 | 2024-Q3 | 2023-Q2 | 2024-Q2 | 2025-Q4 | 2024-Q4 |
| Product surface | home feed | search results | fraud reviewer queue | checkout block | PDP summary blurb | PDP alt-text |
| Model | two-tower retrieval + XGBoost rank | two-tower retrieval + XGBoost rank | GBDT ensemble | GBDT ensemble | 7B LLM, fine-tuned | small CNN tagger |
| Serving substrate | internal serving (GPU T4) | internal serving (GPU T4) | internal serving (CPU) | internal serving (CPU) | external LLM vendor API | internal serving (CPU) |
| Data & features | `events.clicks`, `catalog.items`, user emb. (from A2) | `events.search`, `catalog.items`, user emb. (own) | `events.payments`, device fp | `events.payments`, device fp, model A2 score | review text, catalog | item images |
| Eval & monitoring | offline NDCG, online CTR, drift on CTR | offline NDCG, online CTR, no drift monitor | offline AUC, online precision, drift on dispute rate | offline AUC, **—** online metric | **—** offline, **—** online | **—** offline, **—** online |

Metadata summary:

- 6 production models, 4 tier-1, 2 of 6 have no production monitoring at
  all, 1 of 6 has no named IC owner.
- Edges: A1 reads an embedding produced by A2 (confirmed); B2 reads a
  score produced by A2 (circled in red — not confirmed with team A).

One-paragraph summary a reader would get:

> The portfolio has six production models across three teams. Four are
> tier-1. Two tier-1 systems (A1 and A2) share a model recipe and
> serving substrate but **have duplicated two-tower retrieval code and
> catalog feature pipelines** across teams — the biggest consolidation
> lever in this blueprint. Team C's two systems have no production
> monitoring; this is the biggest outright risk. A possibly-undocumented
> cross-team edge (B2 reads an A2 score) needs a conversation this week.

### 2.4 Decision rationale

- **Why five layers and not more?** Fewer than five collapses model vs.
  substrate vs. data, which are the three axes consolidation moves
  between. More than five stops being tractable to fill in one sitting
  — and the first pass is worthless if it is not actually completed.
- **Why require a named IC in the metadata?** "Team owns it" is the
  modal failure mode of ML portfolios. Models survive re-orgs that move
  every member of the owning team elsewhere; the IC field forces the
  blueprint to record whether that happened. This also aligns with the
  NIST AI RMF **GOVERN** function's emphasis on accountability for AI
  systems [1].
- **Why colour by tier before anything else?** Staff attention is finite;
  the blueprint that does not visually separate tier-1 from tier-3
  ends up with the learner spending equal thought on both.
- **Why mark unknowns in red, not leave them blank?** Blank cells get
  read as "fine"; red circles get read as "needs a conversation this
  week", which is the actual action the first pass should prompt.
- **Why call out eval & monitoring as its own layer?** Portfolio-level
  risk surfacing starts here. Systems with no offline eval and no
  online monitor are candidates for the **MAP** / **MEASURE** functions
  of NIST AI RMF [1] and, where they handle adversarial input (fraud,
  abuse, prompt-injection surfaces), should be checked against OWASP
  ML Top 10 [2] and MITRE ATLAS [3] threat classes during the next
  pass.

### 2.5 Portfolio-level risk screen (optional, run during second pass)

Once the blueprint columns are filled, walk the portfolio against two
checklists. This is not required for the first pass but is the natural
next step and belongs in the same artefact folder:

- **OWASP ML Top 10** [2] — for each tier-1 column, which of the ten
  classes apply to this model's exposure? Data poisoning (ML02), model
  theft (ML05), transfer-learning attacks (ML08), etc. Record "N/A" or
  the specific threat per column.
- **MITRE ATLAS** [3] — for externally-reachable models (recommendation,
  search, fraud, LLM features), which ATLAS tactics are plausible
  against this column? Record the tactic IDs you can defend against
  today vs. the ones you cannot.
- **NIST AI RMF** [1] — for each tier-1 column, which of GOVERN / MAP /
  MEASURE / MANAGE has coverage and which does not? A column with no
  MEASURE (no production monitoring) is a portfolio risk, not just a
  team risk.

The portfolio blueprint is the **substrate** these three screens plug
into — they are not part of the first pass, but a blueprint that does
not support them will not survive the next three exercises.

---

## Implementation

The reference artefact is a **document**, not code. The step-by-step
execution for a learner is:

1. Apply the blueprint schema in §2.1 (five layers + metadata) to
   their own portfolio.
2. Run the seven-step procedure in §2.2 end-to-end — enumerate
   columns, fill layers, fill metadata, mark edges, colour by tier,
   circle unknowns, write the one-paragraph summary.
3. Compare the result against the illustrative worked example in §2.3
   for shape (not content — the names and metrics there are
   synthesised).
4. Optionally walk the portfolio-level risk screen in §2.5 on a
   second pass once the first pass has been reviewed.
5. Validate against §3 and score against §4.

The output artefact is a single page (or wall) screenshot-able into
one Slack message, plus the one-paragraph summary. No code is
produced by this exercise.

---

## 3. Validation steps

A finished first-pass blueprint should pass all of these checks:

- [ ] Every production-scoring model appears as a column, including
      shadow / dormant ones (explicitly marked).
- [ ] Every cell is filled or contains `—`; no implicit blanks.
- [ ] Every column has a **named IC**, or `IC: —` with a red circle.
- [ ] Every edge drawn between columns is either confirmed with the
      receiving team or explicitly circled as unconfirmed.
- [ ] Tier-1 systems are visually distinct.
- [ ] The one-paragraph summary names at least two things the blueprint
      made visible that were not visible from the org chart alone.
- [ ] The artefact is small enough to screenshot and send in one Slack
      message — a wall-sized blueprint has already failed.

Reviewer check: ask the learner three cold questions pointing at
specific cells (e.g. "who do I page if column B2 breaks at 3am?"). If
any answer is "I'd have to look that up", the blueprint is not usable
yet.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing blueprint is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Coverage** | missing known production models | most models, no shadow | all production + shadow models | plus explicitly notes the search path used to find them |
| **Schema discipline** | ad-hoc columns per model | layers inconsistent | all five layers + metadata filled consistently | plus `—` used honestly for unknowns |
| **Ownership** | team-only owners | mostly named ICs | named IC for every column | plus flags where the IC and the team disagree |
| **Tier calibration** | no tiers, or everything tier-1 | tiers present but unused visually | tier-1 visually distinct, consistent with product criticality | plus tier rationale in one line per system |
| **Edges** | not drawn | drawn from memory, not validated | drawn + validated or explicitly circled | plus each edge has a contract note (what's promised, by whom) |
| **Risk surface** | eval/monitoring row missing | row present but mostly empty | row filled; gaps circled as risk | plus annotated against NIST AI RMF or OWASP ML / ATLAS where relevant |
| **Summary** | no summary | descriptive only | names 2–3 non-obvious findings | plus proposes a concrete next-pass action |

Reviewer heuristics:

- If the blueprint has zero `—` cells, be suspicious: either the
  portfolio is unusually tidy, or the learner filled gaps from
  imagination. Push back and spot-check.
- If every column is tier-1, the tiers are meaningless. Ask the learner
  which column, if turned off tomorrow, the CEO would not notice for a
  week — that one is not tier-1.
- If the summary paragraph is a list of models, reject. The summary is
  for findings, not inventory.

---

## 5. Common mistakes

- **Drawing an architecture diagram instead of a portfolio blueprint.**
  Architecture diagrams show *how a system works*; portfolio blueprints
  show *which systems exist and how they relate*. The first pass is
  about the latter; a learner who comes back with six per-system
  architecture diagrams did a different exercise.
- **Collapsing serving substrate into model.** The whole point of the
  substrate layer is to make shared infrastructure visible. If columns
  A1 and A2 both list their serving stack as "GPU serving" with no
  further detail, the blueprint has hidden the exact thing a staff IC
  is paid to see.
- **Listing team ownership only.** A model owned by "team A" is owned
  by nobody at 3am. The IC field exists to force this question.
- **Omitting shadow models.** Dormant / shadow / evaluation-only models
  still consume infra, still have broken monitoring, and are
  routinely the source of the "wait, we're still serving that?"
  incident. They go in.
- **Over-polishing the first pass.** The first pass is deliberately
  rough; three days of diagramming before the first review is wasted.
  If it takes more than one working day, the schema is being
  over-interpreted.
- **Skipping the circled-unknowns step.** A blueprint without visible
  unknowns reads as complete, which means nobody schedules the
  follow-up conversations. The red circles are the point.
- **Force-fitting every column against OWASP / ATLAS / NIST.** The risk
  screen is a second-pass activity; running it on the first pass
  bloats the artefact and the learner never ships a v1.

---

## 6. References

- [1] NIST AI Risk Management Framework (AI RMF 1.0) — the GOVERN /
  MAP / MEASURE / MANAGE functions the portfolio-level risk screen
  plugs into. <https://www.nist.gov/itl/ai-risk-management-framework>.
- [2] OWASP Machine Learning Security Top 10 — threat classes to walk
  tier-1 columns against during the second pass.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [3] MITRE ATLAS — adversarial tactics / techniques against ML systems,
  useful for externally-reachable columns.
  <https://atlas.mitre.org/>.
- Learning file:
  `lessons/mod-402-multi-team-ml-architecture/exercises/exercise-01-portfolio-blueprint-first-pass.md`
  (authoritative source for the exercise brief; this solution should be
  read alongside it).
