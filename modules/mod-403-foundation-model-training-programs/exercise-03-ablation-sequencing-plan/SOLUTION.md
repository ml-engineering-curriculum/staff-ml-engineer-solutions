# Exercise 03 — Ablation Sequencing Plan (Solution)

Reference solution for
`lessons/mod-403-foundation-model-training-programs/exercises/exercise-03-ablation-sequencing-plan.md`.

---

## 1. Solution overview

The exercise asks the learner to write the **ablation sequencing
plan** that de-risks the full training run scoped in exercise-01
*before* the full-scale run launches. Compute spent on small, fast,
carefully chosen ablations is the cheapest compute in the program:
every decision made at 100 M parameters on a few billion tokens is a
decision not made (or unmade) at 7 B parameters on 700 B tokens.

The plan has three jobs:

- Pick the **small set of decisions** that materially change the
  full run's outcome (architecture, optimizer, schedule, mixture,
  recipe details) and leave everything else alone.
- Sequence ablations so each run **answers one question** and feeds
  the next decision.
- Produce a **scaling-law** picture that justifies extrapolating
  from ablation scale to full scale.

The reference answer therefore:

- Fixes an **ablation-plan schema** (five sections) so plans are
  comparable.
- Walks a **worked plan** against the 7B-class example from
  exercise-01.
- Supplies a **rubric** and a short **validation protocol**.

> This solution is a framework. The worked example's scales, token
> counts, and knob lists are illustrative. Do not copy the numbers.

---

## 2. Worked answer

### 2.1 Ablation-plan schema (five sections)

Every ablation sequencing plan has these five sections, in order:

1. **Decisions to be made.** A short list of knobs the full run
   cannot be launched without setting — architecture family, depth
   vs. width, attention variant, position encoding, activation,
   tokenizer, learning rate, batch size, schedule, mixture weights
   (consumer of exercise-02), curriculum / staging, loss formulation.
   One line per knob; the knobs that are *already* decided (by
   business, deployment, or prior work) are listed with their fixed
   value, not re-studied.
2. **Ablation scales.** Named proxy scales — e.g. tier-A at 100 M
   params / 2 B tokens, tier-B at 500 M / 10 B, tier-C at 1 B / 20 B.
   Each tier has a budget (FLOPs) and a wall-clock target so the
   plan is costed.
3. **Scaling-law validation.** Which quantities will be fit at each
   tier (loss vs. compute, loss vs. D at fixed N, loss vs. N at
   fixed D/N), and the acceptable fit error before the plan
   authorises extrapolation to full scale.
4. **Ablation sequence.** Ordered list of ablations: each with a
   hypothesis, design matrix (treatments), scale, metric, decision
   rule, and dependency (what prior ablation's result it consumes).
5. **Risks and gates.** What justifies going to full scale, what
   justifies additional ablations, what justifies killing the
   program. Named owners per gate.

### 2.2 Procedure

1. **Enumerate decisions.** Start from the scoping memo and the data
   plan. Any knob that is not pinned by business, deployment, or
   prior work is a candidate ablation. Reject candidates that would
   not change the full-run result by at least some threshold (e.g.
   expected loss delta ≥ δ at full scale, under current best-guess).
2. **Pick ablation scales.** Scales should be small enough that
   each run finishes in a day or two, large enough that the knob
   actually moves the loss. Three tiers is usual (A, B, C).
3. **Design the sequence.** Order by *decision dependency*. Tokenizer
   is decided before mixture; architecture is decided before
   optimizer; LR schedule is decided after optimizer and before
   batch size.
4. **Design each ablation.** One treatment variable. Named control.
   Measurable primary metric. Named decision rule. Explicit scale.
   Explicit dependency on prior results. Confidence procedure (seeds,
   intervals, etc.).
5. **Fit a scaling law** at least once mid-plan. Re-fit the law with
   the final chosen recipe. The scaling law is the evidence that
   justifies extrapolation to full run scale.
6. **Define gates.** "Can we go to full scale?" has a written
   answer, not a vibe.
7. **Cost it.** Total FLOP and wall-clock budget of the ablation
   program, as a fraction of the full-run budget. Programs spending
   < 5 % on ablations tend to crash at full scale; programs
   spending > 30 % tend to miss the launch window. Named target
   fraction.

### 2.3 Worked example — ablation plan for the 7B-class run

**Decisions to be made.**

| # | Knob | Status | Who decides |
|---|---|---|---|
| D1 | Architecture family (dense decoder vs. MoE) | **Decided**: dense decoder (deployment constraint) | business |
| D2 | Depth vs. width at 7B | **Ablate** | this plan |
| D3 | Attention variant (MHA / MQA / GQA) | **Ablate** | this plan |
| D4 | Position encoding (RoPE / ALiBi / learned) | **Ablate** | this plan |
| D5 | Activation (SwiGLU / GELU) | **Ablate** (short) | this plan |
| D6 | Tokenizer (vocab size and corpus coverage) | **Ablate** | this plan |
| D7 | Optimizer / β / weight decay | **Ablate** (short) | this plan |
| D8 | LR schedule (shape, peak, warmup, decay) | **Ablate** | this plan |
| D9 | Batch size and sequence length | **Ablate** | this plan |
| D10 | Mixture weights (fine-tune from exercise-02) | **Ablate at tier-B** | this plan |
| D11 | Stability & numerics (precision, z-loss, μP) | **Decided**: recipe X (prior work) | prior work |

**Ablation scales.**

| Tier | N | D | FLOPs (≈ 6 ND) | Wall-clock |
|---|---|---|---|---|
| A | 100 M | 2 B | 1.2e18 | hours |
| B | 500 M | 10 B | 3e19 | ~1 day |
| C | 1 B | 20 B | 1.2e20 | ~2 days |
| Full | 7 B | 7.1e11 | 3e22 | weeks |

**Scaling-law validation.** At tiers A and B, fit loss vs. compute
for the finalist recipe across N ∈ {100 M, 300 M, 500 M}
(keeping D/N ≈ 20 in the compute-optimal arm, and D/N ≈ 100 in the
deployment-matched arm — matching exercise-01's D/N decision). The
tier-C point (1 B / 20 B) is **held out** of the fit *and* of
finalist-recipe selection, so its residual at tier C is an
out-of-sample test rather than an in-sample one. Fit error should be
within ε nats on the in-sample grid before authorising the tier-C
run. At tier C, verify the held-out loss at 1 B / 20 B lies within
the predicted band before full-scale extrapolation is authorised.

**Ablation sequence** (abridged; each row's `Depends on` consumes the
prior row's decision).

| # | Hypothesis | Treatment | Scale | Metric | Decision rule | Depends on |
|---|---|---|---|---|---|---|
| 1 | Tokenizer with vocab V and high-coverage merges beats baseline on rare-text modelling quality without hurting common-text modelling quality | Vocab ∈ {baseline, V_mid, V_high} | A | **Bits-per-byte** on held-out text *and* bits-per-byte on a rare-token probe corpus — both tokenizer-invariant, so candidates with different vocabularies are directly comparable (per-token loss and perplexity are not) | Pick vocab that minimises overall bits-per-byte and keeps probe-corpus bits-per-byte within τ of best | — |
| 2 | Width-over-depth at 7B is competitive with depth-over-width under our schedule | Depth × width grid at fixed N | A | Final loss; eval-probe score | Pick the point with best loss under budget | 1 |
| 3 | GQA beats MQA at 7B on our sequence-length distribution | Attention variant ∈ {MHA, MQA, GQA with group g} | A→B | Loss + inference-latency simulator | Pick variant that minimises loss and respects the deployment latency ceiling | 2 |
| 4 | RoPE with chosen base beats learned pos. embedding on our context length | Pos. enc. ∈ {RoPE (base b1, b2), ALiBi, learned} | A | Loss, and loss as context grows past training length | Pick variant with the lowest loss at the training context and non-degrading extrapolation | 1 |
| 5 | SwiGLU beats GELU | Activation ∈ {SwiGLU, GELU} | A | Loss | Pick lower loss within budget | 1 |
| 6 | Optimizer βs and weight decay are at (or near) the prior-work defaults for our N / D regime | Grid on (β₁, β₂, wd) | A | Loss and loss-stability window | Pick the stable region's centre | 1, 2 |
| 7 | LR schedule (shape, peak, warmup, decay fraction) chosen for 7B at D/N≈100 | Shape ∈ {cosine, linear-decay, inverse-sqrt}, peak ∈ {η₁, η₂, η₃} | A→B | Loss and late-training loss slope | Pick the schedule that minimises loss and keeps late-training slope within margin | 6 |
| 8 | Global batch size × sequence length chosen to sit in the critical-batch-size regime for 7B | Batch ∈ {b₁, b₂, b₃}, seq ∈ {s₁, s₂} | B | Loss vs. tokens-seen; gradient-noise scale | Pick batch that keeps gradient-noise scale within the range the schedule was tuned for | 6, 7 |
| 9 | Mixture weights from exercise-02 survive a scaled test | Weights per exercise-02 vs. two perturbations (+/− S1 weight) | B | Loss + eval basket (R, K, G) | Keep exercise-02 weights if within τ of best; otherwise re-mix and update exercise-02 | ex-02 |
| 10 | Full recipe at 1 B lies on the predicted scaling-law band | Finalist recipe only | C | Loss | On-band within ε; else investigate before full-scale launch | all |

**Confidence procedure.** Each ablation runs with ≥ 2 seeds at the
primary metric's final checkpoint when seed noise is expected to be
large (short Tier-A runs); Tier-B and Tier-C use 1 seed with a wider
primary metric (basket, not single).

**Gates.**

| Gate | Trigger | Who signs |
|---|---|---|
| Tier-B green-light | **Tier-A phases** of ablations 1–7 decided — ablations 1, 2, 4, 5, 6 fully decided at tier A, and ablations 3 and 7 down-selected at tier A to a shortlist (≤ 2 arms) for tier-B confirmation; all tier-A decision rules satisfied | staff ML + training lead |
| Tier-C green-light | Tier-B phases of ablations 3, 7, 8, 9 decided; scaling-law fit within ε at tiers A and B on the in-sample grid (tier-C point still held out) | staff ML + training lead + compute owner |
| Full-run green-light | Tier-C confirms recipe lies on predicted band; eval basket at 1 B is at or above the extrapolated prediction; kill criteria from exercise-01 are wired up | staff ML + training lead + sponsor |
| Abort to redesign | Tier-B shows a decision rule cannot be satisfied within tier budget | staff ML calls it; reports to sponsor |

**Budget check.** Sum of ablation FLOPs ≈ (tens × 1.2e18) +
(a few × 3e19) + 1 × 1.2e20 ≈ a few × 10²⁰ FLOPs, i.e. roughly
0.5 – 1.5 % of the 3e22 full-run budget — a *lower* fraction than is
healthy. A real plan either adds coverage (more seeds, more tier-B
replications on finalist) or explicitly documents that remaining
risk is being accepted. Pre-register the choice.

### 2.4 Decision rationale

- **Why limit each ablation to one treatment variable?** Joint
  ablations confound; a two-variable ablation that moves loss by δ
  has no clean decision rule. Pick one knob, name a control, decide.
- **Why fit a scaling law at all?** Because "it worked at 100 M, it
  will work at 7 B" is an empirical claim, and the scaling-law fit
  is the cheapest evidence for that claim. If the finalist recipe
  does not lie on the fitted band at tier C, the full run is not
  authorised yet.
- **Why order tokenizer → architecture → optimizer → schedule?**
  Decisions that change loss comparability (tokenizer, architecture)
  come before decisions tuned against loss. Running the LR search
  before the tokenizer is decided produces results that have to be
  thrown out.
- **Why bake exercise-02's mixture into the ablation plan rather
  than hold it constant?** Mixture weights interact with recipe
  choices (schedule, optimizer, loss formulation). The tier-B pass
  (ablation 9) is the cheapest place to verify the exercise-02
  weights are still correct under the recipe chosen here, and to
  update exercise-02 if not.
- **Why fix the stability / numerics recipe (D11) rather than
  ablate it?** Numerics is a long-tail risk-driven choice; teams
  without a stable prior-work recipe should treat D11 as an *upstream*
  investment, not something to tune mid-program.
- **Why name gates with owners?** The ablation program is the stage
  where "the run can go" or "the run cannot go" is a real decision.
  A gate without an owner is not a gate.
- **Why connect to NIST AI RMF?** The AI RMF's **MEASURE** function
  covers testing, performance evaluation, and tracking of AI
  systems; the ablation program is the pre-launch measurement
  artefact that satisfies MEASURE for the full run [1].

---

## Implementation

The reference artefact is an **ablation program plan document**, not
code. The step-by-step execution for a learner is:

1. Pull inputs from exercise-01 (scoping memo: (N, D), eval basket)
   and exercise-02 (data plan: mixture weights, pilot retention) so
   the ablation plan consumes rather than re-derives them.
2. Enumerate every launch-blocking knob in §2.3 as either **decided**
   (with source) or **ablate** (with owner); a knob that is neither
   is a gap and must be closed before the plan is published.
3. Pick the tiered ablation scales in §2.3 (A / B / C) so each tier
   is small enough to finish in a day or two, large enough that the
   knob moves the primary metric, and cheap enough that the
   aggregate ablation program lands in the 5–30 % of full-run compute
   band named in §2.2.
4. Sequence the ablations by **decision dependency**, not by
   convenience — tokenizer first (loss comparability), then
   architecture, then optimizer, then schedule, then batch size,
   then mixture re-validation at tier-B.
5. For each ablation row in the sequence, state a one-sentence
   hypothesis, a single treatment variable, a named primary metric,
   a numeric decision rule with margin τ, and the prior ablation it
   depends on.
6. Fit the scaling law across at least two tiers with a named fit
   error ε; reserve one tier-C run on the finalist recipe
   specifically to verify the recipe lies on the predicted band.
7. Name every gate (tier-B / tier-C / full-run / abort-to-redesign)
   with its trigger and owner; wire the feedback paths back into
   exercise-01 and exercise-02 so a surprising ablation result
   invalidates the upstream artefacts explicitly rather than
   silently.
8. Validate the finished plan against §3 and score it against §4;
   pre-register whether unused ablation budget is being accepted as
   risk or absorbed into additional seeds / replications.

The output artefact is a plan document (decision list, scale tiers,
ablation sequence, scaling-law fit protocol, gate table). No
training code is produced by this exercise; the ablation runs it
specifies are launched by the training stack downstream.

---

## 3. Validation steps

A finished ablation plan should pass all of these checks:

- [ ] Every knob required to launch the full run is either decided
      (with source) or appears in the ablation sequence.
- [ ] Each ablation has a single treatment variable.
- [ ] Each ablation has a named primary metric and a decision rule.
- [ ] Ablations are **ordered** by dependency, not by convenience.
- [ ] The scaling-law procedure is named, with the N / D / C grid
      and the acceptable fit error.
- [ ] Gates are named, with owners.
- [ ] The ablation program's total FLOP budget is stated as a
      fraction of the full-run budget.
- [ ] Tier-C reserves at least one run on the finalist recipe
      specifically to validate on-band behaviour.
- [ ] The plan feeds back into exercise-02 (mixture weights may
      update) and into exercise-01 (if ablations change D/N, the
      scoping memo updates).

Reviewer check: ask three cold questions — "which ablation decides
the attention variant?", "what fit error on the scaling law blocks
the full-run gate?", "which prior ablation does ablation 7 depend
on?". Answers should fall out of the plan.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing plan is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Coverage** | missing knobs required to launch | most knobs present | every launch-blocking knob is either decided or ablated | plus explicitly lists knobs considered and rejected |
| **One-knob discipline** | multi-variable ablations with no control | single-variable in most | every ablation has one treatment and a named control | plus a sensitivity note where the control choice itself matters |
| **Sequencing** | arbitrary order | partial dependency ordering | ordered by dependency; each ablation's prerequisite is named | plus "what if this ablation's result flips" is noted for each |
| **Scaling-law grounding** | no scaling-law fit | fit at one tier | fit across ≥ 2 tiers, with a named ε blocking extrapolation | plus local re-fit scheduled mid-full-run |
| **Metrics & decision rules** | vibe-based | metric named, rule implicit | metric named, rule explicit, with margin τ | plus multi-seed where seed noise is material |
| **Gates** | none | gates present, no owners | gates with triggers and owners | plus a documented abort-to-redesign path |
| **Budget discipline** | ablation cost unstated | stated, outside a reasonable band | stated, within 5 – 30 % of full-run compute | plus explicit note on remaining risk at the chosen fraction |
| **Feedback loops** | plan is one-way | mentions downstream exercises | explicitly updates ex-01 and ex-02 when ablations invalidate their inputs | plus names which ex-04 / ex-05 artefacts consume these results |

Reviewer heuristics:

- If total ablation FLOPs are < 1 % of full-run FLOPs, ask what
  risk is being accepted and demand a written answer.
- If no ablation mentions seeds, ask how seed noise is being
  controlled.
- If the scaling-law fit is at one scale only, it is not a scaling
  law — at least two tiers are required to draw a line.
- If a decision rule is "we'll pick the one that looks best",
  reject and demand a τ.

---

## 5. Common mistakes

- **Two-knob ablations.** The most common failure mode.
  "SwiGLU + LR schedule change" moves loss but no decision rule
  can attribute the move. Split and redo.
- **Running the LR search before the tokenizer is picked.** Any
  LR number tuned on tokenizer A is not the LR number for
  tokenizer B. Fix the tokenizer first.
- **Treating "scaling law" as a vibe.** A fit at one scale is a
  guess; a fit at two is a line; a fit at three is a check. Name
  the fit error you will tolerate.
- **Not reserving a tier-C validation run on the finalist.** The
  first time the full recipe runs at tier-C, its loss either lies
  on the predicted band or it does not. If you discover it does
  not during the full run, the full run is already lost.
- **Running ablations in the order ideas came up.** Sequence is
  cheap at plan time and expensive at run time.
- **Omitting gates and owners.** The gate is what makes the full
  run authorised; "we felt good about it" is not an authorisation.
- **Ignoring the exercise-01 / exercise-02 feedback path.** If the
  finalist recipe forces D/N higher than scoped, exercise-01 needs
  to update. If mixture weights change, exercise-02 needs to
  update. The ablation plan is where that feedback is triggered.
- **Spending < 1 % on ablations because "we trust prior work".** The
  prior work was run on different data, a different tokenizer, and
  a different scale. Some re-measurement is always required.

---

## 6. References

- [1] NIST AI Risk Management Framework (AI RMF 1.0) — the
  **MEASURE** function covers testing, performance evaluation, and
  tracking for AI systems; this ablation program is the pre-launch
  MEASURE artefact.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- [2] Hoffmann, J. *et al.* (2022) — "Training Compute-Optimal Large
  Language Models" (the Chinchilla paper); the default D/N ≈ 20 anchor
  against which the scaling-law fits in this plan are compared. See
  also exercise-01 reference [1]. arXiv:2203.15556.
  <https://arxiv.org/abs/2203.15556>.
- [3] OWASP Machine Learning Security Top 10 — the ablation plan's
  stability / numerics choices (D11) and mixture re-validation
  (ablation 9) connect to the data-poisoning and model-robustness
  concerns catalogued here.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [4] MITRE ATLAS — training-time adversarial tactics (e.g. poisoned
  training data) relevant to the mixture-validation ablation.
  <https://atlas.mitre.org/>.
- Learning file:
  `lessons/mod-403-foundation-model-training-programs/exercises/exercise-03-ablation-sequencing-plan.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
