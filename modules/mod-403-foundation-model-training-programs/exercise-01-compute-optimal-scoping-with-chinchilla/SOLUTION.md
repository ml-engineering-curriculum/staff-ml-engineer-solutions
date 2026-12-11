# Exercise 01 — Compute-Optimal Scoping With Chinchilla (Solution)

Reference solution for
`lessons/mod-403-foundation-model-training-programs/exercises/exercise-01-compute-optimal-scoping-with-chinchilla.md`.

---

## 1. Solution overview

The exercise asks the learner to scope a foundation-model or
large-scale fine-tune training run before the run is launched: given a
fixed compute budget (or a fixed quality target), decide **how big the
model should be** and **how many tokens it should train on**, and
defend that trade-off in writing the way a staff IC has to defend it
to the people paying for the H100s.

The point is not to re-derive Chinchilla. The point is to make the
training program's cost, timeline, and quality target *consistent*
with each other and with what the field knows about scaling laws —
before anyone reserves a cluster.

The reference answer therefore:

- Fixes a **scoping framework** (budget → shape → risks → decision)
  the learner uses to go from a one-line business ask to a one-page
  scoping memo.
- Shows a **worked example** on a synthesised 7B-class pre-training
  scoping problem.
- Supplies a **rubric** and a short **validation protocol** a staff
  peer can run on the memo in roughly 30 minutes.

> This solution is a framework. Do **not** copy the worked example's
> numbers into a real scoping memo — the whole point of the exercise
> is to run the arithmetic on *your* budget, *your* data corpus, and
> *your* quality bar. The numbers in §2 are illustrative.

---

## 2. Worked answer

### 2.1 Vocabulary (fix this before any arithmetic)

Three variables dominate the memo. Fix the symbols up front so
reviewers do not have to reverse-engineer them:

- **N** — number of trainable parameters in the model (not counting
  embeddings separately unless the recipe treats them as free).
- **D** — number of training tokens the run will consume (post-dedup,
  post-mixture — the number actually fed to the optimizer).
- **C** — training compute in FLOPs. The standard order-of-magnitude
  approximation for a decoder-only transformer is **C ≈ 6 · N · D**
  training FLOPs, counting one forward + one backward pass per token.

Two derived quantities the memo has to name explicitly:

- **Tokens-per-parameter ratio** (D / N). Compute-optimal pre-training
  for a dense decoder-only transformer, under the Chinchilla result,
  sits at roughly **D / N ≈ 20**. "Chinchilla-optimal" is a
  short-hand for that ratio.
- **Over-training factor**. If the deployment story demands a smaller
  model than compute-optimal (because inference cost dominates
  training cost), the memo trains a smaller N on **more than 20×**
  its parameter count in tokens. The factor (e.g. D / N ≈ 100, 200,
  …) is a *deliberate* choice and has to be named.

### 2.2 Scoping framework (five steps)

Every scoping memo answers these five questions, in order. Skipping
one is the usual way training programs go over-budget.

1. **What is fixed and what is floating?** One of {compute budget,
   quality target, deadline, model size} is usually fixed by the
   business. The other three float. Name the fixed variable first —
   the rest of the memo is a search over the floating ones.
2. **What is the quality target, in evals, not loss?** "Beat
   model X on benchmark Y by Z points" is a quality target. "Loss
   under L" is not — loss does not translate across tokenizers,
   mixtures, or architectures. The memo pins one or two downstream
   evals the run will be measured against.
3. **What is the Chinchilla-optimal (N, D) for the fixed variable?**
   If compute is fixed at C, pick N and D such that D / N ≈ 20 and
   6 · N · D = C. If quality is fixed and compute floats, pick the
   smallest C that hits the target at D / N ≈ 20, and name the
   reference scaling-law source [1].
4. **What deployment constraint, if any, forces an over-train?** If
   inference cost dominates training cost over the model's lifetime,
   a smaller-than-optimal N over-trained on a larger D is cheaper
   overall. State the inference-to-training cost ratio assumption
   and the resulting D / N target.
5. **What are the risks and the kill criteria?** Data exhaustion
   (there are not D tokens of the right quality), scaling-law
   extrapolation (the point is far off the regime the scaling laws
   were fit on), and recipe risk (optimizer / schedule / batch size
   untested at this N). Each risk gets a **kill criterion** — a
   signal during training that justifies stopping the run.

### 2.3 Worked example — a 7B-class scoping problem

**Business ask (synthesised).** "We want a general-purpose 7B-class
model that beats open-weight 7B references on standard reasoning and
coding benchmarks, deployable in our existing inference stack, by end
of next quarter. Training budget signed off: 3e22 FLOPs."

**Step 1 — Fixed and floating.** Fixed: compute budget (3e22 FLOPs),
model-size *class* (7B), deadline (end of next quarter). Floating:
token count D (bounded above by what we can clean out of our corpus).
Quality target is a soft fixed — "beat open-weight 7B references" is
a comparison target, not a numeric threshold.

**Step 2 — Quality target in evals.** Translate "beat open-weight 7B
references" into a short, named eval basket *before* committing
compute. In our example: reasoning benchmark R, coding benchmark K,
general-knowledge benchmark G. The run passes if the final checkpoint
beats the chosen reference checkpoint on all three (with ties broken
by average).

**Step 3 — Chinchilla-optimal (N, D).** At N = 7e9 and
D / N = 20, D ≈ 1.4e11 tokens. Training FLOPs at
C ≈ 6 · N · D = 6 · 7e9 · 1.4e11 ≈ 5.9e21 FLOPs. Our budget is
3e22 FLOPs — **more** than compute-optimal for a 7B at D / N = 20.
The budget allows an over-trained 7B.

**Step 4 — Deployment constraint pushes to over-train.** Inference
dominates training cost over the model's expected one-year lifetime
at expected QPS (back-of-envelope: expected served tokens per year
≫ 1.4e11). A smaller N served over a lot of inference is cheaper.
Per step 1, model size is class-fixed at ~7B for deployment
compatibility, so we spend the surplus compute on **more tokens** at
the same N. 3e22 / (6 · 7e9) ≈ 7.1e11 tokens, i.e. D / N ≈ 100.

**Step 5 — Risks and kill criteria.**

| Risk | What it looks like | Kill / adjust criterion |
|---|---|---|
| Data exhaustion | Dedup leaves < 7.1e11 high-quality tokens; multi-epoch pressure starts memorising instead of generalising | Final clean-token count < 0.75 · D_target before launch → down-scope D (and C) or adjust the mixture (see exercise-02) |
| Scaling-law extrapolation | D / N ≈ 100 is well past the Chinchilla fit regime; actual loss vs. predicted diverges mid-run | Intermediate checkpoint eval worse than the scaling-law-predicted band → pause and re-fit a local scaling law before continuing |
| Recipe risk | Optimizer / schedule / batch size not validated at this N and D; loss spike or instability | Loss spikes > k · σ from the moving window, or gradient-norm blow-up → checkpoint-and-roll-back protocol; see exercise-03 for the ablation sequencing that should have de-risked this |
| Eval target drift | The reference open-weight 7B gets a new release mid-run | Snapshot the comparison references at run-start; re-evaluate against both the snapshot and the latest at run-end |

**Scoping decision (the one-paragraph output).**

> We will train a 7B dense decoder-only model on 7.1e11 clean tokens
> within a 3e22 FLOP budget (D / N ≈ 100, an over-train by a factor
> of ~5 vs. Chinchilla-optimal). The over-train is justified by
> deployment economics: served inference tokens over the first year
> are expected to exceed training tokens by two orders of magnitude,
> so smaller-and-longer is cheaper in TCO than Chinchilla-optimal at
> higher N. Run passes if the final checkpoint beats the named 7B
> reference on reasoning benchmark R, coding benchmark K, and
> general-knowledge benchmark G. Named kill criteria in §2.3 step 5;
> data-mixture and dedup plan in exercise-02; ablation and scaling
> validation plan in exercise-03.

### 2.4 Decision rationale

- **Why name the fixed variable first?** Because the search over
  N and D is otherwise ill-posed. Teams routinely argue over model
  size and token count for weeks without agreeing on which one the
  business already pinned.
- **Why pin eval targets in benchmarks, not loss?** Training loss is
  not comparable across tokenizers or data mixtures. A 10 % loss
  improvement from a vocab change is not the same thing as a 10 %
  loss improvement from a scaling move. Evals translate across
  runs; loss does not.
- **Why reference Chinchilla's D / N ≈ 20 as the default and name
  over-training explicitly?** It gives the memo a *default anchor*
  reviewers can compare against. Any deviation (over-train,
  under-train, non-standard architecture) then has to be defended in
  writing instead of sliding in silently.
- **Why force kill criteria at scoping time?** A training run with
  no named kill criterion is almost never stopped — the sunk-cost
  argument always wins at hour 300. Naming the criteria before
  launch is the only time this decision is cheap.
- **Why connect the memo to the NIST AI RMF?** The AI RMF's **MAP**
  function covers scoping model purpose, constraints, and risks at
  design time; the scoping memo is the training-program artefact that
  satisfies MAP for this run [3].

### 2.5 Sanity-check arithmetic sheet (reviewers use this)

A reviewer should be able to verify the memo's arithmetic in under
five minutes:

```
C_train  ≈ 6 · N · D
D_opt    ≈ 20 · N                   # Chinchilla-optimal
D_target = C_budget / (6 · N)       # for a fixed N and fixed budget
ratio    = D_target / N             # must be named (20 = optimal, >20 = over-train)
```

If `ratio` is far from 20 the memo has to say why in one sentence
(deployment economics, data abundance, data scarcity, etc.).

---

## Implementation

The reference artefact is a **one-page scoping memo**, not code. The
step-by-step execution for a learner is:

1. Fix the vocabulary in §2.1 for N, D, and C; write the symbols at
   the top of their own memo so reviewers do not have to recover them.
2. Walk the five-step scoping framework in §2.2 end-to-end — name the
   fixed variable, translate the quality target into named evals,
   compute the Chinchilla-optimal (N, D), decide whether to over- or
   under-train for deployment, and attach a numeric kill criterion to
   every named risk.
3. Run the arithmetic cheat-sheet in §2.5 inline in the memo so any
   reviewer can verify C ≈ 6 · N · D and D / N in under five minutes.
4. Compare the shape (not the numbers) against the illustrative 7B
   worked example in §2.3; the example is synthesised and must not be
   copied into a real memo.
5. Validate the finished memo against §3 and score it against §4
   before circulating it to the sponsor; attach pointers to the
   downstream exercise-02 (data plan) and exercise-03 (ablation
   plan) artefacts rather than duplicating their detail.

The output artefact is a single page. No code is produced by this
exercise.

---

## 3. Validation steps

A finished scoping memo should pass all of these checks:

- [ ] The fixed variable is named in the first paragraph.
- [ ] N, D, and C are stated numerically, with units.
- [ ] D / N is named and compared to the Chinchilla-optimal reference
      ratio of ~20 [1].
- [ ] The quality target is expressed as a named eval basket, not as
      training loss.
- [ ] If the memo proposes an over-train (D / N > 20) or under-train
      (D / N < 20), the deployment or data reason is stated in one
      sentence.
- [ ] Every risk in §2.3 step 5 has a kill criterion.
- [ ] The arithmetic in §2.5 holds.
- [ ] The memo fits on one page; attachments live in exercises 02 and
      03.

Reviewer check: ask the memo author three cold questions — "if we lost
a quarter of the budget, which variable floats?"; "which eval do you
expect to move least, and why?"; "what is the stop-the-run signal in
week two?". Answers should fall out of the memo without hesitation.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing memo is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Framing** | fixed variable not named; memo reads as a wish list | fixed variable implied | fixed variable named in first paragraph; floating variables listed | plus names which stakeholder owns each |
| **Arithmetic** | N, D, C missing or inconsistent | numbers present but C ≠ 6ND | N, D, C consistent; D / N named | plus the arithmetic sheet in §2.5 is reproduced inline |
| **Scaling-law grounding** | no reference to Chinchilla-optimal regime | handwave at "scaling laws" | explicit D / N ≈ 20 anchor with citation; deviation defended in one sentence [1] | plus explicit note on whether the (N, D) chosen is inside or outside the fit regime of the reference law |
| **Quality target** | loss-only | eval mentioned but unnamed | one or more named evals, with pass/fail threshold | plus comparison-reference checkpoints snapshotted at run-start |
| **Deployment coupling** | ignores inference | mentions inference cost qualitatively | states training-vs-inference cost ratio assumption; over/under-train decision follows from it | plus names the inference stack / hardware class the model must fit |
| **Risks & kill criteria** | risks listed without triggers | risks listed, one or two triggers | every risk has a named, measurable kill criterion | plus a named owner for each kill decision |
| **Fit to downstream exercises** | memo stands alone, duplicates work | points at exercises 02/03 vaguely | explicitly delegates data-mixture (ex-02) and ablation (ex-03) decisions | plus flags which of those downstream decisions, if changed, invalidate this scoping |

Reviewer heuristics:

- If the memo quotes Chinchilla but D / N is not within a factor of
  ~5 of 20 and there is no inference-cost or data-scarcity reason
  given, reject and request the reason.
- If the "quality target" row says "lower loss", reject — ask for
  evals.
- If the kill criteria are qualitative ("we'll monitor and decide"),
  reject — ask for numeric thresholds.

---

## 5. Common mistakes

- **Confusing compute-optimal with best possible.** Chinchilla
  compute-optimal minimises training loss *for a fixed training
  compute budget*. If your real optimisation target is total cost of
  ownership (training + a year of inference), compute-optimal is
  usually not best — you over-train a smaller N [1], [2].
- **Picking N first because "the deployment stack wants 7B".** Legal
  move, but the memo has to say so. Treat N as fixed by deployment
  and let D float; do not pretend both were free.
- **Quoting a loss target instead of eval targets.** Loss across
  tokenizers, mixtures, and context lengths is not comparable. Fix
  evals at scoping time; use loss only as an *internal* training
  signal.
- **Assuming the clean-token count is whatever the raw corpus has.**
  Dedup and quality filtering reduce effective D by a large and
  recipe-specific factor. Scope D as *clean, deduplicated tokens*
  and defer the dedup math to exercise-02.
- **Extrapolating the scaling law far past its fit regime without
  saying so.** A 7B at D / N = 100 is past the regime most public
  scaling laws were fit on. The memo should say "we are extrapolating
  by factor X past fit regime; we will re-fit a local scaling law
  mid-run" rather than pretend the law holds exactly.
- **No kill criteria.** The modal failed training program is one that
  nobody could stop because nobody wrote down what would justify
  stopping it.
- **Scoping as a wall of prose.** The scoping memo is a decision
  artefact; a page of prose without arithmetic is not reviewable.

---

## 6. References

- [1] Hoffmann, J. *et al.* (2022) — "Training Compute-Optimal Large
  Language Models" (the Chinchilla paper). The source for D / N ≈ 20
  as the compute-optimal default for dense decoder-only transformers.
  arXiv:2203.15556. <https://arxiv.org/abs/2203.15556>.
- [2] Discussion of over-training for deployment economics is a
  practitioner pattern (smaller model, more tokens, cheaper
  inference). Treat quantitative over-training targets as deployment-
  specific — the ratio is set by your inference economics, not by a
  universal rule.
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — the **MAP**
  function covers scoping model purpose, constraints, and risks at
  design time; this scoping memo is the training-program artefact
  that satisfies MAP for a pre-training run.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- Learning file:
  `lessons/mod-403-foundation-model-training-programs/exercises/exercise-01-compute-optimal-scoping-with-chinchilla.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
