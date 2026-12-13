# Exercise 01 — Build-vs-Adopt Decision Rubric (Solution)

Reference solution for
`lessons/mod-405-ml-platform-strategy/exercises/exercise-01-build-vs-adopt-decision-rubric.md`.

---

## 1. Solution overview

The exercise asks the learner to pick **one** ML-platform component
(feature store, model registry, eval platform, training platform,
inference gateway), score it against the chapter 3 seven-criterion
weighted rubric, and author a two-to-four-page build-vs-adopt
decision doc that commits to **one** of four verdicts: `build`,
`adopt-managed`, `adopt-OSS`, or `defer`.

The reference answer does three things:

- Fixes a **decision framework** (component + org context → verdict
  shortlist → seven-criterion scoring → verdict + runner-up + revisit
  trigger → forward pointer to the consumer contract).
- Walks a **worked example** against a synthesised mid-scale SaaS
  org scoring the feature store. The verdict is `adopt-OSS` (Feast
  on the peer platform team's Kubernetes substrate). The numbers and
  team names are illustrative scaffolding — do **not** copy them
  into a real decision doc.
- Supplies a **rubric and validation protocol** a staff peer can
  score in 30 minutes, with named red flags that force rejection.

> The point of the exercise is the argument, not the number. The
> seven-criterion score is the check on the author's gut. Report a
> verdict only when gut and score agree; if they disagree, chapter 3
> required arguing it out in the doc rather than deferring to the
> number.

The component chosen for the worked example is the **feature
store**, because it is the component whose consumer contract
(exercise-02) and gap RFC (exercise-03) are most stable across
chapter-3 starter examples. Learners who pick the inference gateway
or model registry follow the same framework; §2.3's scoring table
shape is invariant to the component.

This solution is bound to the paired exercises in this module:

- Exercise-02 consumes Section 7's contract-implication bullets.
- Exercise-03's gap RFC reads against the verdict in Section 4
  (adopt-OSS = Feast ⇒ gap RFC is filed against the peer platform
  team's Feast integration, not against a managed vendor).
- Exercise-04's contribute-back RFC pivots to a public write-up
  because this worked verdict is `adopt-OSS`, not `build`.

---

## 2. Worked answer

### 2.1 Vocabulary and the four verdicts

Pin the four verdicts' definitions at the top of the doc so reviewers
do not have to recover them from context:

- **`build`** — the ML org (or a nested ML-platform sub-team) writes
  and operates the component in-house. Highest control, highest
  carrying cost, highest scope-drift risk (chapter 1's "silently
  becoming the platform team").
- **`adopt-managed`** — a vendor (Tecton, Databricks Feature Store,
  SageMaker Feature Store, etc.) runs the component. The ML org
  pays a licence and consumes an SLA. Lowest carrying cost, highest
  pricing-and-lock-in exposure.
- **`adopt-OSS`** — a credible open-source implementation (Feast,
  MLflow, KServe, Ray, etc.) runs on the peer platform team's
  substrate (Kubernetes, data warehouse, orchestration), with the
  ML org as the primary consumer and the platform team as the
  substrate operator. Middle-cost, middle-control, highest
  peer-coordination cost (which is what exercises 02–04 pay down).
- **`defer`** — the ML org does not adopt a dedicated component this
  cycle. Teams continue with their current ad hoc implementations
  (notebooks, per-team SQL, in-code feature pipelines). This is the
  verdict chapter 3 named as *always on the shortlist*; forgetting
  it is the fourth common failure mode.

Two derived quantities every decision doc must carry:

- **`build_score`.** Sum of (score × weight) across the seven
  criteria, with 1 = strongly favours adopt/defer, 5 = strongly
  favours build. Reported as a fraction of the ceiling
  (`5 × Σ weights`).
- **Score gap to runner-up.** Difference between winning verdict
  and runner-up, in the same units as `build_score`. Under 10 % →
  decision is close, revisit trigger matters; over 30 % → decision
  is decisive, runner-up is a fallback.

### 2.2 Decision framework (five steps)

Every build-vs-adopt doc answers these five questions, in order.
Skipping one is the typical way the doc becomes a wish list.

1. **What is the component and the org context?** One paragraph:
   component, team count, engineer count, current implementation
   state (nothing, a notebook-scale thing, a brittle in-house build,
   a free-tier of an OSS), one or two recent pain moments. Chapter 3
   named *scoring for a hypothetical org* as the first failure mode
   — catch it here.
2. **What are the four verdicts under consideration?** Name the
   specific option under each verdict (Tecton, not "a managed
   feature store"; Feast, not "an OSS feature store"; bespoke build
   with named adopting teams; defer = continue with per-team feature
   SQL). If a verdict is not a real option for this component in
   this org, say so.
3. **Walk the seven criteria.** For each criterion 1–7: name the
   criterion, the score for build-vs-adopt, the weight you assign,
   the reasoning sentence the director will push back on. Chapter
   3's per-component weights are the starting point; deviations are
   justified inline.
4. **Compute and interpret the score.** Sum the weighted column;
   compute the ceiling; state the `build_score` as a fraction.
   Compare winner, runner-up, and the two rejected verdicts; if gut
   and score disagree, argue it out (chapter 3: don't report a
   verdict your gut and the score both reject).
5. **State the revisit trigger and the contract implications.** A
   specific, observable, dated condition that would overturn the
   verdict. Two-to-four bullets pointing forward to the consumer
   contract (exercise-02's Section 7 input).

### 2.3 The seven criteria (chapter 3)

Keep the criterion definitions at the top of the scoring table so
reviewers can audit each row against the same definition the author
used:

1. **Team-size / readiness.** Does the org have the engineering
   capacity to carry the component long-term? Small teams score 1
   for build; large teams with dedicated platform capacity score 5.
2. **Strategic differentiation.** Is the component a competitive
   moat or a commodity utility? Utility components (Fowler's
   dichotomy) score 1 for build; strategic components score 5.
3. **TCO (total cost of ownership) over a 3-year horizon.**
   Engineering build cost (with a 1.5–2× overrun multiplier),
   year-2/3 operations cost (3–5× the build-year engineering cost
   in staff-time), licence or vendor cost for adopt-managed,
   opportunity cost. The TCO row is the four-row sub-table chapter
   3 named explicitly.
4. **Vendor lock-in and exit cost.** How many engineer-months would
   migrating away from each option cost, and how material is that
   cost given the org's regulatory and strategic posture? Low exit
   cost scores 1 for build (adopt is reversible); high exit cost
   scores 5 for build (adopt is a trap).
5. **Time-to-value.** How many weeks until the first adopting team
   is in production? Short time-to-value scores 1 for build (adopt
   wins); long time-to-value scores 5 for build only if the build
   can be sequenced to deliver incrementally.
6. **Operational carrying cost.** On-call load, upgrade cadence,
   security-patch surface, data-migration events over 3 years. High
   carrying cost scores 1 for build (adopt-managed removes the
   load); low carrying cost scores 5 for build.
7. **Integration cost with the surrounding org substrate.** Does
   the component have to integrate with the data warehouse, the
   IAM substrate, the model-registry, the inference gateway? Deep
   integration with bespoke substrate scores 5 for build; thin,
   stable integration scores 1 for build.

Reviewers who want to re-weight should start from the chapter 3
suggested per-component weights (feature store weighting differs
from inference gateway weighting; chapter 3 lists both). Deviations
are legitimate but must be justified in the row's reasoning column.

### 2.4 Worked example — feature store at a synthesised mid-scale SaaS org

> The organisation profile and scoring below are a scaffolded
> example for the worked solution. They are **not** case-study
> facts — names, team counts, and pain points are illustrative.
> Do not cite this example in a real decision doc.

**Org context (synthesised).** `MidscaleSaaS`, a ~400-engineer
consumer SaaS with four ML teams (home-feed ranking, search
ranking, fraud, support-triage classification). Current state:
each team maintains its own feature SQL in Airflow, materialised to
a per-team BigQuery table. Pain: fraud team's real-time scoring
needs sub-second feature freshness; home-feed and search both
compute near-identical catalog features in parallel (confirmed by
mod-402 exercise-02 pattern); the platform team runs Kubernetes +
BigQuery + Airflow as the shared substrate but has no dedicated
feature-store support.

**Four verdicts under consideration.**

- `build` — bespoke feature-store service on top of BigQuery +
  Redis, owned by a new two-engineer team inside the ML org.
- `adopt-managed` — Tecton, with BigQuery as the offline store and
  Tecton's managed online store.
- `adopt-OSS` — Feast, deployed on the peer platform team's
  Kubernetes with Redis for the online path, BigQuery for the
  offline path [1].
- `defer` — continue with per-team feature SQL; revisit next
  planning cycle.

**Scoring table.**

| # | Criterion | Build score (1–5) | Weight | Weighted | Reasoning (one–three sentences) |
|---|---|---:|---:|---:|---|
| 1 | Team-size / readiness | 2 | 3 | 6 | The ML org has 18 engineers across four product-aligned teams; no dedicated platform-engineer bench. A `build` verdict needs two engineers full-time for 6–9 months to reach parity with Feast's baseline [1]. We do not have that capacity without pulling from fraud, which is on a regulatory deadline. |
| 2 | Strategic differentiation | 1 | 3 | 3 | Catalog features and model-ready feature serving are commodity infrastructure — "utility" on Fowler's dichotomy [4]. The moats live in model architecture and labels, not feature-store internals; a build spends capacity on the wrong axis. |
| 3 | TCO (3-year horizon) | 2 | 4 | 8 | Build 3-year TCO (two engineers × 3 years × burdened cost × 1.75 overrun multiplier for build-year, plus 3× operations multiplier in years 2–3) exceeds the adopt-OSS 3-year TCO (one platform engineer's share of substrate + two integration-quarter ML engineers) by a wide margin on the four-row sub-table. Tecton's managed cost is comparable to build in year 1 but better in years 2–3; it loses on criterion 4. |
| 4 | Vendor lock-in / exit cost | 3 | 3 | 9 | Adopt-managed (Tecton) has material exit cost: migrating feature definitions off Tecton's DSL is a multi-quarter engineering programme. Adopt-OSS (Feast) exit cost is a BigQuery-plus-Redis migration — material but not existential. Build has no vendor lock-in. The 3 reflects the lock-in penalty against adopt-managed; adopt-OSS is the middle path. |
| 5 | Time-to-value | 2 | 2 | 4 | Adopt-OSS gets the fraud team into production in ~8 weeks (Feast quick-start plus integration with the platform team's Kubernetes); build gets to production in ~26–36 weeks for parity feature set. The fraud regulatory deadline (named in exercise-03) does not survive a build timeline. |
| 6 | Operational carrying cost | 2 | 3 | 6 | Adopt-managed removes the on-call load entirely (Tecton SLA); adopt-OSS adds Feast to the platform team's existing Kubernetes on-call rotation (one component among many); build creates a new on-call rotation inside the ML org, which chapter 1 named as the scope-drift signal. |
| 7 | Integration cost with substrate | 3 | 2 | 6 | The ML org's substrate is BigQuery + Airflow + Kubernetes + an internal IAM; Feast has first-party BigQuery and Kubernetes integrations [1]. Tecton requires a reverse-direction integration (Tecton's warehouse connector reading BigQuery). Build matches substrate exactly but is paying for the match in criterion 3. |
| — | **Totals** |   | **20** | **42** | `build_score` = **42 / 100** (ceiling = 5 × 20 = 100). |

The build_score of 42/100 says `build` is clearly not the verdict;
the rest of the scoring compares the three adopt / defer options.

**Per-verdict summary.** The seven-criterion scoring compared
`build` against the adopt/defer field; a separate shortlist
scoring compares the three adopt/defer verdicts head-to-head
using the same criteria from the *consumer* perspective (how well
does each option serve the ML org's four teams over three years):

| Criterion | adopt-managed (Tecton) | adopt-OSS (Feast) | defer (status quo) |
|---|---|---|---|
| 1 Team readiness | Best (vendor runs it) | Good (platform-team runs it) | Best (no change) |
| 2 Differentiation fit | Fine (commodity) | Fine (commodity) | Fine (commodity) |
| 3 3-year TCO | Highest licence; lowest ops | Middle (shared substrate cost + 1 platform-engineer slot) | Lowest named cost but hides the recurring per-team SQL duplication cost from mod-402 ex-02 |
| 4 Lock-in / exit cost | Highest (DSL + managed state) | Middle (Feast schema is OSS, substrate is portable) | Lowest (no commitment) |
| 5 Time-to-value | ~6 weeks (vendor onboarding) | ~8 weeks | 0 weeks but does not unblock fraud freshness SLA |
| 6 Operational cost | Lowest ML-org-side | Middle (shared substrate on-call) | Lowest explicit; highest hidden (per-team context switching) |
| 7 Integration cost | Highest (reverse-direction connector) | Lowest (first-party BigQuery / K8s) | Lowest (nothing to integrate) |

**Verdict.** **`adopt-OSS` = Feast** on the peer platform team's
Kubernetes substrate, with BigQuery as the offline store and Redis
as the online store [1]. The verdict is primarily driven by
criterion 4 (adopt-managed's exit cost is disqualifying for
MidscaleSaaS's compliance posture) and criterion 7 (Feast's
first-party BigQuery and Kubernetes integrations make the peer
platform team's adoption cheap). Criterion 5 (time-to-value) is
load-bearing for the fraud team's regulatory deadline.

**Runner-up.** `adopt-managed` (Tecton) is the runner-up. The score
gap to the runner-up is small on criteria 3, 5, and 6 — Tecton
wins operational cost outright — and large on criterion 4
(vendor lock-in). The revisit trigger below names the condition
under which the runner-up would win.

**Rejected verdicts.** `build` is rejected on criteria 1, 2, 3
(team capacity, differentiation, TCO) — a build spends scarce ML
engineering capacity on a utility component and misses the fraud
regulatory deadline. `defer` is rejected because it leaves the
mod-402 ex-02 feature-SQL duplication in place and does not
unblock the fraud team's freshness SLA; the hidden cost of defer
is paid in per-team engineer context-switching across quarters.

### 2.5 Revisit trigger (specific, observable, dated)

The verdict is revisited if any of the following fires, measured
monthly at the platform-strategy review:

- Feast's on-call load on the peer platform team exceeds 8 pages
  per quarter attributed to Feast specifically. Trigger escalates
  to `adopt-managed` (Tecton) to buy back the on-call load.
- BigQuery pricing for feature materialisation exceeds the budget
  named in the exercise-02 contract by more than 25 % for two
  consecutive quarters. Trigger forces a cost-architecture review
  (mod-407) and possibly a re-score of adopt-managed.
- Feast upstream releases a breaking change the platform team
  cannot absorb within the exercise-02 contract's deprecation
  window. Trigger escalates to a re-score (fork vs. migrate vs.
  move to adopt-managed).
- The ML-org team count grows past 8 and feature definitions
  exceed ~500. Trigger is the governance / scale cliff at which
  OSS Feast's enterprise features (cataloguing, lineage, fine-grained
  access control) become the load-bearing dimension; if Feast has
  not shipped them, revisit adopt-managed.

Chapter 3's rule: a revisit trigger without a specific, observable,
dated condition produces a fossil. The four above are observable
from existing platform telemetry and budget reports.

### 2.6 Consumer-contract implications (forward pointer to exercise-02)

These bullets are the input to exercise-02 Section 0 (Verdict
Pointer) and Section 5 (Producer Commitments):

- **SLO ownership.** Peer platform team owns the Feast control-
  plane availability SLO and the online-store read-latency SLO;
  ML org owns the feature definitions and the freshness SLO per
  feature (freshness is a producer commitment of the upstream
  data pipeline, not of Feast).
- **Migration path for existing per-team feature SQL.** ML org
  commits to migrating all existing per-team feature SQL into
  Feast feature views within two quarters; platform team commits
  to providing a migration codemod and office hours. This is the
  adoption-volume consumer commitment in exercise-02 Section 4.
- **Adoption commitment.** ML org commits specific adopting teams
  (fraud first, then home-feed + search catalog features in Q+1,
  then support-triage in Q+2). Exercise-02's Section 4 (consumer
  commitments) will name these.
- **Exit cost.** The exit path from Feast is named in the
  exercise-02 contract — specifically, whose budget covers a
  future migration if the verdict is overturned by the revisit
  trigger. Chapter 3 named un-costed exit paths as the hidden
  failure of adopt verdicts; name the cost owner now.

### 2.7 Reflection (chapter 3 section 8)

Chapter 3 asked for an honest surprise from the scoring. Two
candidate surprises from the worked example, either of which a
learner might write:

- **Criterion 4 (lock-in) was the one that tipped the verdict.**
  Entering the exercise, criterion 3 (TCO) looked like the pivotal
  axis. After scoring, the TCO gap between adopt-managed and
  adopt-OSS was closer than expected, and criterion 4 did the real
  work. This reframes the subsequent consumer contract — the
  exit-cost clause is the one that earns its keep.
- **Criterion 7 (integration cost) was the hardest row to score
  honestly.** The first instinct was to score it as a tie because
  all three adopt options "integrate with BigQuery." The honest
  score required naming the direction of the integration: Feast
  pulls BigQuery, Tecton requires BigQuery pushes its reverse-
  direction connector, and build integrates by hand. Direction
  changed the score.

The reflection paragraph is 2–3 sentences in the actual deliverable;
the above is prose to help a learner recognise the shape.

---

## Implementation

The reference artefact is a **two-to-four-page build-vs-adopt
decision doc**, not code. The step-by-step execution for a learner
is:

1. Fix the vocabulary and the four verdicts in §2.1; pin them at
   the top of the decision doc so reviewers do not re-litigate
   definitions.
2. Walk the five-step decision framework in §2.2 end-to-end —
   component + org context → verdict shortlist → seven-criterion
   score → verdict + runner-up + revisit trigger → forward
   pointer to the consumer contract.
3. Reproduce the chapter 3 seven-criterion rubric from §2.3 as
   a scoring table (criterion / weight / score / reasoning
   column) so a peer can audit each row in under five minutes.
4. Instantiate the worked example in §2.4 against the learner's
   chosen component and org context; the §2.4 feature-store walk
   is the shape to copy, not the answer to copy.
5. State the revisit trigger in §2.5 as a **specific, observable,
   dated** condition (not "revisit in a year") so the doc expires
   on a named event rather than quietly becoming a fossil.
6. Name the two-to-four consumer-contract implications in §2.6 —
   these are the handshake that exercise-02's contract consumes
   as its Section 0 Verdict Pointer.
7. Close with the chapter 3 §8 reflection (§2.7) — 2–3 sentences
   on where the author's gut and the numeric score disagreed, and
   how the doc resolved it.
8. Validate against §3 and score against §4 before circulating;
   cross-reference exercise-02 (consumer contract), exercise-03
   (gap RFC), and exercise-04 (contribute-back RFC) for the
   downstream invariants this doc binds.

The output artefact is a two-to-four-page decision doc with the
scoring table inline. No code is produced by this exercise.

---

## 3. Validation steps

A finished decision doc should pass all of these checks before
circulating:

- [ ] Exactly **one** of the five components is scored; §2.4's
      worked example picks feature store, but the choice is the
      learner's.
- [ ] Org context names team count, engineer count, current
      implementation state, and one-to-two recent pain moments.
- [ ] All four verdicts are named with a **specific** option
      under each; no verdict is skipped as "obviously not."
- [ ] All seven criteria are scored with a numeric score (1–5), a
      weight, and a one-to-three-sentence reasoning column.
- [ ] Weights are stated per criterion; deviations from chapter
      3's suggested per-component weights are justified in the
      reasoning column.
- [ ] The scoring table sums to a `build_score`; the ceiling is
      computed; the verdict is reported as a fraction of ceiling.
- [ ] The verdict names the specific option (Tecton, Feast,
      bespoke build with named teams, defer with named revisit
      trigger).
- [ ] The runner-up is named and the score gap is stated.
- [ ] Both rejected verdicts get one-to-two sentences each.
- [ ] The revisit trigger is specific, observable, and dated —
      not "revisit in a year."
- [ ] Two-to-four consumer-contract implications point forward to
      exercise-02 Section 7.
- [ ] A reflection paragraph names at least one honest surprise
      from the scoring.

Reviewer check — ask the author three cold questions:

- *"If the fraud team's regulatory deadline slipped by six months,
  would the verdict change?"* (Tests criterion 5 weighting.)
- *"Which one row's score, if flipped, flips the verdict?"*
  (Tests the author's understanding of where the scoring is
  load-bearing.)
- *"What would change in the consumer contract (exercise-02) if
  the verdict were adopt-managed instead?"* (Tests the forward
  coherence into Section 7.)

If any question requires the author to re-derive from first
principles, the doc is under-specified somewhere.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing doc is ≥ 2 on every row and
≥ 15 total out of 21.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Org context** | absent or hypothetical | named org, missing details | team count, engineer count, current state, one pain moment | plus named mod-402 painful-cell cross-reference |
| **Verdicts under consideration** | one named | two named | all four named with specific options | plus explicit "not a real option" for any verdict that is not |
| **Seven-criterion scoring** | fewer than seven scored | all seven, no reasoning | all seven with score, weight, and one-to-three-sentence reasoning | plus explicit deviation justifications where weights differ from chapter 3 suggestions |
| **Verdict + math** | verdict stated without math | `build_score` computed, no ceiling | `build_score` as a fraction of ceiling, winner stated | plus score gap to runner-up stated numerically |
| **Rejected verdicts** | skipped | one addressed | both addressed, one-to-two sentences each | plus a named "would-have-won-if" condition for each |
| **Revisit trigger** | absent | vague ("revisit in a year") | specific, observable, dated | plus a named owner who watches the trigger |
| **Contract implications** | absent | one bullet | two-to-four bullets pointing forward to exercise-02 | plus a named cost-owner for the exit path |

Reviewer heuristics — reject on sight if:

- The org is hypothetical and the stipulation is not at the top of
  the doc (chapter 3 failure mode #1).
- A verdict is skipped as "obviously not" (chapter 3 failure mode
  #2).
- The score is reported as the answer (chapter 3 failure mode #3 —
  the score is the check on gut, not the decision).
- The TCO row is "TBD" (chapter 3's named sloppy-draft signal).
- The revisit trigger is time-based without a condition ("revisit
  next year").

---

## 5. Common mistakes

- **Scoring for a hypothetical org.** The team-size and readiness
  score ends up at 3 "because we're hiring"; the reality is 1. Fix:
  score the org you have today; put the hiring in the revisit
  trigger if it would change the score.
- **Silent re-weighting.** The author shifts criterion 4's weight
  from 2 to 4 to get the verdict they want, without justifying the
  shift in the reasoning column. Fix: every weight deviation
  carries a one-sentence justification; reviewers will flag any
  weight that is undocumented.
- **TCO row as "TBD".** TCO is the four-row sub-table (engineering
  / operations / licence / opportunity cost) with the build 1.5–2×
  overrun multiplier and the year-2/3 3–5× operations multiplier.
  A blank TCO row is the single most common sloppy-draft signal.
- **Build verdict without named adopters.** Chapter 3 named "a
  build with one adopting team" as a transfer-to-platform proposal
  in disguise. Fix: build verdicts list named adopting teams with
  use cases and volumes, same as adopt verdicts list specific
  managed / OSS options.
- **Defer skipped as "obviously not".** Defer is always on the
  shortlist (chapter 3 failure mode #4). Fix: defer's one-to-two
  sentences are mandatory; if defer is genuinely infeasible, that
  is the sentence.
- **Reporting the number as the verdict.** `build_score = 42/100,
  therefore adopt.` No. The score is the check on gut; if gut and
  score disagree, the doc argues it out. If both say adopt, the
  decision doc is one page shorter but the argument is still
  explicit.
- **No revisit trigger, or a time-based trigger.** "Revisit in a
  year" produces a fossil. Fix: specific, observable, dated
  condition (Tecton pricing > $X/yr; Feast OSS stagnation; team
  count past N).
- **Consumer-contract implications missing.** Exercise-02 cannot
  author Section 0 (Verdict Pointer) if this doc's Section 7 is
  missing. Fix: two-to-four bullets at minimum.
- **Pricing numbers invented.** Chapter 3 was explicit — if the
  TCO row includes a vendor price, cite the vendor's public pricing
  or an actual quote, not a round-number guess. Mark unverified
  numbers `NEGOTIATE` or `<!-- verify-before-submit: ... -->`
  rather than inventing.

---

## 6. References

- [1] Feast (Feature Store for ML) — official project docs.
  Reference for feature store concepts (feature views, entities,
  offline/online stores, BigQuery/Redis/Kubernetes integrations)
  cited in §2.4's `adopt-OSS` option. <https://docs.feast.dev/>.
- [2] MLflow Model Registry — official project docs. Named in
  chapter 3's model-registry worked example and is the canonical
  `adopt-OSS` option for the model-registry component.
  <https://mlflow.org/docs/latest/model-registry.html>.
- [3] KServe — official project docs. Named in chapter 3's
  inference-gateway worked example and is the canonical
  `adopt-OSS` option for the inference-gateway component.
  <https://kserve.github.io/website/>.
- [4] Martin Fowler — *Utility vs. Strategic Dichotomy*. Primary
  reference for criterion 2 (strategic differentiation). The
  dichotomy's framing of utility vs. strategic capabilities is
  the vocabulary chapter 3 borrows for the criterion.
  <https://martinfowler.com/bliki/UtilityVsStrategicDichotomy.html>.
- [5] NIST AI Risk Management Framework (AI RMF 1.0) — the **MAP**
  function covers mapping technical and organisational context to
  AI-system decisions; the build-vs-adopt decision doc is the
  platform-strategy artefact that satisfies MAP for the ML
  substrate underneath a portfolio of models.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- [6] Team Topologies — book. Reference for the consumer / producer
  / platform-team interaction modes that §2.6 uses when naming the
  peer platform team as the Feast operator.
  <https://teamtopologies.com/book>.
- Related: mod-402 exercise-02 (identify duplication and drift) —
  §2.4's pain-point naming of the home-feed + search feature-SQL
  duplication is the kind of cross-reference chapter 3 named as the
  input to criterion 3 (TCO, specifically the hidden cost of
  defer).
- Related: exercise-02 (consumer contract) — §2.6 is the forward
  pointer; exercise-03 (gap RFC) — reads against this verdict for
  the component on the paved road; exercise-04 (contribute-back
  RFC) — pivots to a public write-up because this worked verdict
  is `adopt-OSS`, not `build`.
- Learning file:
  `lessons/mod-405-ml-platform-strategy/exercises/exercise-01-build-vs-adopt-decision-rubric.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
