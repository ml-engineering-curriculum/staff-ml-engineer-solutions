# Exercise 02 — Data Mixture and Dedup Strategy (Solution)

Reference solution for
`lessons/mod-403-foundation-model-training-programs/exercises/exercise-02-data-mixture-and-dedup-strategy.md`.

---

## 1. Solution overview

The exercise asks the learner to produce the **data plan** for the
training run scoped in exercise-01: what sources feed the training
corpus, in what proportions, after what cleaning and deduplication,
and with what safety and provenance checks. The deliverable is a
single artefact that a reviewer can read in 30 minutes and that a
data-engineering team can execute from.

A data plan is not a corpus description. It is a decision document:

- Every source listed is a **decision** (keep, drop, cap), not a
  passive inventory.
- Dedup aggressiveness is a **dial** that trades effective token
  count against memorisation risk and quality — the plan picks a
  setting and defends it.
- The mixture is a **constrained optimisation**: hit the clean-token
  target from exercise-01, respect per-source caps (license, safety,
  dedup), and bias toward quality rather than quantity.

The reference answer therefore:

- Fixes a **data-plan schema** (five sections) so plans across
  learners are comparable.
- Shows a **worked plan** against the 7B-class scoping example from
  exercise-01 (target 7.1e11 clean tokens).
- Supplies a **rubric** and a short **validation protocol**.

> This solution is a framework. The worked example's source list,
> weights, and per-source counts are illustrative. Do not copy them.

---

## 2. Worked answer

### 2.1 Data-plan schema (five sections)

Every data plan has these five sections, in this order:

1. **Target tokens and constraints.** Pulls D from exercise-01
   (effective, post-dedup tokens). Names hard constraints: license
   class permitted, PII policy, age-restricted / safety-restricted
   exclusions, language mix if any.
2. **Source inventory.** One row per candidate source. Columns:
   source id, size (raw tokens, best estimate), license class, PII
   risk, duplication class (web / book / code / wiki / forum / other),
   quality signal (noisy / curated / high-trust), known overlap with
   other sources.
3. **Dedup and cleaning strategy.** Named pipelines: exact dedup,
   near-dedup (MinHash / SimHash + LSH), fuzzy / semantic dedup,
   quality filtering (perplexity, classifier, heuristic), toxicity /
   safety filtering, PII scrubbing, content-license filtering.
   Documents the **order** of operations and what each step is
   expected to remove.
4. **Mixture decision.** For each source, final effective token count,
   per-source cap (if any), and the weight the source contributes to
   the training batch sampler. Shown as a table whose rows sum to the
   D target.
5. **Risks and kill / adjust criteria.** What breaks the plan (data
   shortfall, license revocation, contamination with eval set, safety
   regression) and what signal justifies re-mixing mid-run.

### 2.2 Procedure

1. **Pull D from exercise-01.** The scoping memo named D (clean
   tokens). The plan's job is to get to D, not to argue about it.
2. **Enumerate every candidate source.** Every candidate that was
   ever discussed goes in the inventory, including the ones the plan
   ends up rejecting. Rejection with reason is a first-class
   artefact.
3. **Classify each source** on license, PII, duplication class,
   quality, overlap. The classification is what lets downstream
   decisions be made consistently.
4. **Pick the dedup pipeline.** Dedup order matters (exact →
   near-dedup within source → near-dedup across sources → semantic
   dedup if used). State which steps are scoped and what fraction of
   each source they are expected to remove, with a note on what the
   dedup hyperparameters actually are (shingle size, Jaccard
   threshold, number of hash bands, etc.).
5. **Compute post-cleaning token counts.** Raw tokens × expected
   retention after each cleaning / dedup step → effective tokens per
   source.
6. **Set per-source caps.** No single source dominates beyond the
   cap it earns on quality or license grounds. Caps make the
   mixture robust to one source being pulled.
7. **Solve the mixture.** Under per-source caps and the D target,
   pick weights that bias toward high-quality, well-deduped sources
   and toward diversity. The weights are the output.
8. **Write the risk / kill-criteria section.** Each risk has a
   measurable trigger, exactly as in exercise-01.

### 2.3 Worked example — data plan for the 7B-class run

**Target (from exercise-01).** D = 7.1e11 clean tokens. License
class: permissive + licensed; no scraped content whose license status
is unverifiable. PII policy: scrub emails, phone numbers, SSN-shaped
strings pre-dedup. Language mix: majority English, keep an explicit
multilingual tail.

**Source inventory (illustrative).**

| Source | Raw tokens (est.) | License class | PII risk | Dup class | Quality | Overlap |
|---|---|---|---|---|---|---|
| S1 web-crawl (filtered) | 3e12 | permissive, pre-filtered | moderate | web | noisy | overlaps S3, S5 |
| S2 books (licensed) | 2.5e11 | licensed | low | book | high-trust | — |
| S3 reference wiki | 6e10 | permissive | low | wiki | curated | subsumed by S1 partially |
| S4 code (permissive repos) | 2e11 | permissive (OSS) | low (strings leak secrets) | code | mixed | — |
| S5 forum / Q&A | 1.5e11 | mixed; keep only permissive subset | high | forum | mixed | overlaps S1 |
| S6 multilingual curated | 1.2e11 | licensed | low | web+book | curated | — |
| S7 synthetic (model-generated) | arbitrary | internal | low | synth | mixed | — |

Rejected candidates (kept in the inventory with reason):

- `Sx social scrape` — license class unverifiable; dropped
  wholesale.
- `Sy aggregated news` — license mixed and per-outlet review
  infeasible on schedule; dropped wholesale pending legal review.

**Dedup and cleaning pipeline (order matters).**

1. PII scrub (regex + classifier) per source. Expected to touch < 1 %
   of tokens; its *purpose* is not retention, it is leakage
   prevention.
2. Language-ID filter. Drop pages whose detected primary language is
   not in the permitted list, unless the page is in a source
   explicitly scoped as multilingual.
3. Heuristic quality filters per source (length, symbol ratio,
   boilerplate detector, repetition detector). Expected retention
   S1: ~50 %. Expected retention S5: ~60 %.
4. Exact-dedup within source (SHA-256 of normalised document). Low
   retention cost on curated sources (S2, S3, S6); larger on S1 and
   S5.
5. Near-dedup within source (MinHash shingles, Jaccard threshold
   ~0.8, LSH bands). Expected to remove the bulk of near-duplicates
   on web-scale sources.
6. Near-dedup across sources (same MinHash index, scoped to
   high-overlap pairs — S1×S3, S1×S5). Keeps the higher-trust source
   on collision.
7. Eval-set decontamination pass. Any document overlapping the
   benchmarks named in exercise-01 (R, K, G, and any public leaderboard
   used in the run report) is removed before training. Overlap is
   defined by an explicit, documented matcher (e.g. N-gram containment
   at a threshold the plan names).
8. (Optional) Safety classifier pass per source. Drop or down-weight
   documents flagged by a tuned classifier against the organisation's
   content policy.

Expected post-pipeline retention per source (worked estimate — a real
plan computes these from a small pilot, not from guesswork):

| Source | Raw | After clean + exact dedup | After near-dedup | Final effective |
|---|---|---|---|---|
| S1 | 3.0e12 | 1.5e12 | 7.0e11 | 7.0e11 |
| S2 | 2.5e11 | 2.4e11 | 2.3e11 | 2.3e11 |
| S3 | 6.0e10 | 5.8e10 | 5.4e10 | 5.4e10 |
| S4 | 2.0e11 | 1.8e11 | 1.4e11 | 1.4e11 |
| S5 | 1.5e11 | 9.0e10 | 7.0e10 | 7.0e10 |
| S6 | 1.2e11 | 1.1e11 | 1.0e11 | 1.0e11 |
| S7 | — | — | — | up to 5e10 (capped) |
| Sum | — | — | — | ~1.33e12 |

The clean pool (~1.33e12) is larger than the training target
(7.1e11) — this is a healthy margin, roughly 1.9×, which lets the
plan select the highest-quality subset and still have slack.

**Mixture decision.** Weights sum to 1.0 and set the sampling
probability per source during training. Effective tokens per source
are computed from `D_target · w_source`.

| Source | Weight | Effective tokens | Cap? | Notes |
|---|---|---|---|---|
| S1 web | 0.45 | 3.20e11 | 0.5 | Largest pool; capped to force diversity |
| S2 books | 0.18 | 1.28e11 | 0.25 | High quality; use near its cap |
| S3 wiki | 0.07 | 5.0e10 | 0.10 | Small but trusted |
| S4 code | 0.15 | 1.07e11 | 0.20 | Code capability is in the eval basket |
| S5 forum | 0.05 | 3.6e10 | 0.10 | Down-weight on noisiness |
| S6 multilingual | 0.07 | 5.0e10 | 0.10 | Preserves non-English tail |
| S7 synthetic | 0.03 | 2.1e10 | 0.05 | Kept small; see risks below |
| Σ | 1.00 | 7.11e11 | — | Matches D_target |

**Risks and kill / adjust criteria.**

| Risk | What it looks like | Kill / adjust |
|---|---|---|
| Shortfall after dedup | Pilot dedup shows final effective < 0.9 · D_target | Re-mix toward higher-weight sources with slack; or down-scope D (and C) per exercise-01 |
| Eval-set contamination | Decontamination pass finds > ε% overlap with named evals in S1 / S5 | Tighten the N-gram matcher and re-run; if still above threshold, drop affected shards |
| License revocation | A licensed source's status changes mid-run | Pre-registered fallback: zero that source's weight, re-mix across the rest at the pre-computed fallback weights |
| Safety regression | Toxicity / unsafe-output rate of mid-training checkpoint exceeds baseline | Down-weight S5 and S1 web-crawl; re-visit filter thresholds; see exercise-04 for post-training safety counter-measures |
| Synthetic-data collapse | Loss or eval plateaus despite weight on S7 | Cap S7 at the pre-registered ceiling (0.05); do not grow weight to compensate |
| Data poisoning (adversarial) | Suspicious burst of near-duplicate adversarial content detected post-hoc | Deepen near-dedup threshold; re-run decon; audit ingestion for adversarial source insertion (OWASP ML Top 10 **ML02** data-poisoning class [4]) |

### 2.4 Decision rationale

- **Why a per-source cap?** Caps make the mixture robust to one
  source being pulled (license, contamination, legal). Without caps,
  the plan is effectively a bet on the largest source's continued
  availability.
- **Why dedup aggressively across sources, not just within?**
  Near-duplicates across sources inflate effective D without
  improving the model and can push the run toward memorising content
  that appears in the eval suite. The near-dedup across sources is
  the step most frequently missed in first-pass plans.
- **Why do eval-set decontamination explicitly?** A model that beats
  a benchmark because it saw the test items during training does not
  generalise; the benchmark comparison from exercise-01 is
  meaningless without this step. State the matcher used (N-gram
  containment, embedding similarity, or both) and the threshold.
- **Why cap synthetic data small?** Weight on synthetic data is
  cheap to raise and hard to undo later. Treat S7 as a controlled
  ingredient, not a slack variable.
- **Why log cleaning retention per source?** Dedup is the step most
  likely to produce a nasty surprise at scale ("we thought we had 2T
  tokens, we have 700B"). Running a pilot at ~1 % of each source
  and logging retention per step is how the surprise gets found
  cheaply.
- **Why connect to OWASP ML Top 10 and MITRE ATLAS?** Data
  poisoning (OWASP **ML02** [4]) and poisoned-training data under
  **AML.T0020 "Poison Training Data"** in MITRE ATLAS [5] are
  directly relevant to any corpus that ingests the open web. Naming
  them in the plan forces the risk section to specify defences
  instead of hand-waving "we filter".
- **Why connect to NIST AI RMF?** The AI RMF's **MAP** function
  includes identifying data lineage, limitations, and risks, and
  **MEASURE** includes monitoring data quality over the lifecycle;
  this plan is the training-program artefact that satisfies both for
  the corpus [3].

### 2.5 What to report after the run

Each source: planned weight vs. realised weight, planned tokens vs.
realised tokens, and any mid-run re-mix (with timestamp and reason).
Decontamination false-positive / false-negative rate on a sampled
audit set. Pipeline retention per step. Save this alongside the run
report; it is the artefact the next scoping memo (and the next
run's audit) reads.

---

## Implementation

The reference artefact is a **data plan document**, not code. The
step-by-step execution for a learner is:

1. Pull D (clean-token target) and the eval basket from the
   exercise-01 scoping memo; state them in the plan's first
   paragraph.
2. Enumerate every candidate source into the inventory in §2.1,
   including rejected candidates with their reason for rejection;
   classify each on license, PII risk, duplication class, quality,
   and known overlaps.
3. Specify the dedup pipeline in order (§2.3): PII scrub →
   language-ID filter → heuristic quality filter → exact dedup
   within source → near-dedup within source → near-dedup across
   sources → eval-set decontamination → optional safety classifier.
   Name the hyperparameters where they are not standard defaults.
4. Run a small per-source pilot (~1 % of each source) through the
   pipeline to produce honest retention numbers per step; use those
   to compute effective tokens per source rather than guessing.
5. Solve the mixture (§2.3) under the per-source caps so the weights
   sum to 1.0 and the effective tokens hit D; pre-register a
   fallback mixture that activates if any licensed source is pulled.
6. Attach numeric kill / adjust criteria to every risk in §2.3 and
   name the post-run artefacts (§2.5) that will be reported after
   the training run completes.
7. Validate the finished plan against §3 and score it against §4
   before circulating.

The output artefact is a plan document (schema + tables +
pre-registered fallback). No code is produced by this exercise,
although the pipeline it specifies is executed by data-engineering
tooling downstream.

---

## 3. Validation steps

A finished data plan should pass all of these checks:

- [ ] D is pulled from exercise-01 and stated in the plan's first
      paragraph.
- [ ] Every candidate source appears in the inventory, including
      rejected ones (with reason).
- [ ] Each source has a license class, PII risk, duplication class,
      and quality signal.
- [ ] The dedup pipeline names its steps **in order** and names the
      hyperparameters where they are not standard defaults.
- [ ] A pilot has been run (or is scheduled) on a small sample per
      source; retention estimates are not left as handwaves.
- [ ] Post-pipeline token counts per source are tabulated, and the
      total is ≥ D with a named safety margin.
- [ ] A **cap** is set per source.
- [ ] Eval-set decontamination is explicit, with matcher and
      threshold named.
- [ ] A **license-revocation fallback mixture** is pre-registered.
- [ ] Each risk has a named, measurable kill / adjust criterion.
- [ ] The plan names which post-run artefacts will be produced for
      audit (see §2.5).

Reviewer check: ask the plan author three cold questions — "if S2 is
pulled tomorrow, what runs?"; "how do we know S1 is not contaminated
with eval R?"; "what's the retention number on step 5 of the
pipeline, and where is it measured?". Answers should fall out of the
plan.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing plan is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Target consistency** | D not stated; does not match exercise-01 | D stated but inconsistent | D stated, matches exercise-01, with named safety margin | plus the safety margin is sized by expected pipeline retention variance |
| **Source inventory** | sparse list, no classification | sources listed with partial classification | every source classified on license / PII / dup / quality / overlap; rejected sources recorded | plus pilot-based retention estimates per source |
| **Dedup pipeline** | "we dedup" | steps listed, order ambiguous | ordered pipeline with named hyperparameters and expected retention | plus adversarial-input / poisoning defence step named (OWASP **ML02**, MITRE **AML.T0020**) [4], [5] |
| **Eval-set decontamination** | not mentioned | mentioned, no method | matcher + threshold named, applied before training | plus audit-sampling plan for false negatives |
| **Mixture** | weights unprincipled or missing | weights present but do not sum / do not hit D | weights set, sum to 1, hit D, respect caps | plus a pre-registered fallback mixture for license revocation |
| **Caps** | no caps | caps hinted | per-source caps named and justified | plus a sensitivity note on which cap matters most |
| **Risks & kill criteria** | risks listed without triggers | some triggers | every risk has a named, measurable trigger | plus named owner per decision |
| **Governance fit** | no mention of NIST / OWASP / ATLAS | mentions one | plan explicitly plugs into NIST **MAP**/**MEASURE** and names relevant OWASP/ATLAS classes [3], [4], [5] | plus flags where the run report will feed back into GOVERN |

Reviewer heuristics:

- If retention numbers across the pipeline are suspiciously round
  (90 %, 50 %, 50 %…), ask whether a pilot was actually run. Pilots
  produce ugly numbers.
- If no source is capped, the plan is implicitly saying "we trust
  one source enough that if it's revoked, the run dies". Make that
  explicit or add caps.
- If the plan does not name the eval-set decontamination matcher,
  reject — this is the single most common silent-failure mode.
- If there is weight on S7 (synthetic) > 0.1 without a named reason,
  push back.

---

## 5. Common mistakes

- **Treating the inventory as a shopping list.** Rejected sources
  belong in the inventory with the reason for rejection. Future
  reviewers need to know what was considered and discarded.
- **Hand-waving dedup.** "We use MinHash" is not enough. Shingle
  size, Jaccard threshold, LSH bands, and the order of operations
  all materially change retention and quality. Name them.
- **Skipping cross-source near-dedup.** Dedup within each source
  misses the big one — the same crawled page living in two sources.
- **Skipping eval-set decontamination.** Every benchmark number in
  the run report becomes unfalsifiable. This is the step most
  likely to silently make the run report wrong.
- **Hard-coding the training mixture without a fallback.** The
  single most common mid-run surprise is a license change on a
  source. Pre-register the fallback.
- **Dedup math from memory, not from a pilot.** Retention estimates
  pulled from a paper's numbers rarely match your corpus's numbers.
  Run the pilot.
- **Growing synthetic weight to patch loss.** Synthetic data is a
  valuable ingredient and a terrible slack variable.
- **Writing the plan without naming OWASP / ATLAS / NIST hooks.**
  The plan is the data-side governance artefact; make its risk
  section plug into the standards the organisation already runs
  against [3], [4], [5].

---

## 6. References

- [1] Exercise-01 scoping memo
  (`modules/mod-403-foundation-model-training-programs/exercise-01-compute-optimal-scoping-with-chinchilla/SOLUTION.md`)
  — supplies D and the eval basket this plan has to feed.
- [2] Exercise-03 ablation plan (same module) — consumes the pilot
  retention numbers from this plan as inputs for scaling-law
  validation.
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — **MAP** and
  **MEASURE** functions cover data-lineage, data-quality, and
  data-risk accountability for AI systems.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- [4] OWASP Machine Learning Security Top 10 — in particular the
  data-poisoning class the plan's dedup and ingestion defences are
  sized against.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [5] MITRE ATLAS — adversarial-ML tactic / technique catalogue;
  training-time data risks (such as poisoned training data) are the
  ATLAS entries this plan's risk section maps to.
  <https://atlas.mitre.org/>.
- Learning file:
  `lessons/mod-403-foundation-model-training-programs/exercises/exercise-02-data-mixture-and-dedup-strategy.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
