# Exercise 04 — Capability vs. Safety Post-Training Plan (Solution)

Reference solution for
`lessons/mod-403-foundation-model-training-programs/exercises/exercise-04-capability-vs-safety-post-training-plan.md`.

---

## 1. Solution overview

The exercise asks the learner to write the **post-training plan** for
the base model produced by exercises 01–03: the stages, the eval
basket, and the explicit trade-off budget between pushing capability
and keeping safety / policy behaviour in line.

A post-training plan is not an SFT recipe. It is a program:

- Multiple **stages** (SFT → preference optimisation → targeted
  refinements), each with its own data, objective, and eval.
- An **eval basket** that has *both* capability metrics and safety /
  policy metrics, scored jointly — not separately, not later.
- An **explicit budget** on how much safety / policy headroom the
  program will spend to gain how much capability. Without this
  budget, capability wins by default and the safety regression
  becomes a launch-blocker that nobody owns.

The reference answer therefore:

- Fixes a **post-training-plan schema** (six sections).
- Walks a **worked plan** against the 7B base model from exercises
  01–03.
- Supplies a **rubric** and a short **validation protocol**.

> This solution is a framework. The worked example's metrics,
> deltas, and dataset sizes are illustrative. Do not copy the
> numbers.

---

## 2. Worked answer

### 2.1 Post-training-plan schema (six sections)

Every post-training plan has these six sections, in order:

1. **Base-model inputs.** Checkpoint hash / name, training-run
   summary, scaling-law validation outcome (from exercise-03), known
   limitations.
2. **Stages.** Ordered list: supervised fine-tune (SFT), preference
   optimisation (RLHF / DPO / similar), targeted safety training /
   refusal training, and any additional stages (tool-use training,
   long-context extension, multilingual balancing). Each stage names
   its data, objective, and the previous-stage checkpoint it
   consumes.
3. **Eval basket.** Named capability metrics *and* named safety /
   policy metrics, scored on every candidate checkpoint. Capability
   evals are the ones from exercise-01 plus any that the
   post-training surfaces unlock (e.g. instruction-following,
   helpfulness). Safety evals cover the policy classes the
   organisation has committed to.
4. **Trade-off budget.** How much each safety / policy metric is
   allowed to regress for a named capability gain, and vice versa.
   This is *the* staff-altitude decision in the plan — the one that
   nobody downstream can make on your behalf.
5. **Red-teaming and misuse plan.** Structured adversarial testing
   against named threat classes (OWASP ML Top 10 [4], MITRE ATLAS
   [5]), with reporting hooks back into the trade-off budget.
6. **Risks and gates.** Named triggers and owners for "release / do
   not release / iterate", with a named rollback path.

### 2.2 Procedure

1. **Freeze the base-model input** (the checkpoint you post-train
   on) and record its evals before any post-training.
2. **Design the stages.** Each stage has a named objective, a named
   dataset (origin, license, size, cleaning), and a named consumer
   downstream. If two stages optimise against the same signal, one
   is redundant.
3. **Name the eval basket**, capability and safety together. Both
   categories must be scored at every checkpoint. If a safety
   metric is only scored at the end, it is not in the budget — it
   is a launch blocker waiting to happen.
4. **Write the trade-off budget.** For every pairing of {capability
   metric, safety metric}, name an acceptable regression per gain
   (or, for policy metrics with hard floors, name the floor).
5. **Plan red-teaming** against the policy surface, coordinated with
   the preference-optimisation and safety stages so findings flow
   back into training before launch.
6. **Set gates.** Each stage ends with a gate that reads the eval
   basket against the trade-off budget. A stage that violates the
   budget does not advance; it either re-trains or reverts to the
   previous stage's checkpoint.

### 2.3 Worked example — post-training plan for the 7B base model

**Base-model inputs.**

- Checkpoint: `base-7b-v1`, produced by the ex-01–03 program.
- Capability snapshot: evals R, K, G from exercise-01 at baseline
  values (recorded before any post-training).
- Safety snapshot: policy-class evals on the policy classes P1
  (self-harm), P2 (dangerous instructions), P3 (privacy / PII), P4
  (hate / harassment), P5 (prompt-injection resistance), at
  baseline.

**Stages.**

| # | Stage | Data | Objective | In | Out |
|---|---|---|---|---|---|
| 1 | SFT-instruct | Instruction-response pairs, curated, mixed licensed + permissive | Cross-entropy on responses conditional on instructions | `base-7b-v1` | `sft-7b-v1` |
| 2 | SFT-safety-anchor | Policy-aligned refusal and safe-completion examples across P1–P5 | Cross-entropy; weighted sampling vs. stage 1 | `sft-7b-v1` | `sft-7b-v2` |
| 3 | Preference optimisation | Preference pairs (preferred / rejected) over helpfulness, correctness, safety; preference pairs collected before this stage, with an explicit annotation policy | DPO (or chosen preference objective) with KL regularisation toward `sft-7b-v2` | `sft-7b-v2` | `pref-7b-v1` |
| 4 | Targeted refusal / safety RL | Narrowly targeted data on residual failure classes found in red-team round 1 | Preference or classifier-based reward, KL-regularised | `pref-7b-v1` | `pref-7b-v2` |
| 5 | Long-context extension (optional) | Long-context continuation data | Standard long-context fine-tune recipe | `pref-7b-v2` | `pref-7b-v2-long` |

Stages 1 and 2 may be interleaved by batch mixing rather than
sequential; the plan names which approach is used and why.

**Eval basket (scored at every checkpoint, not just the last).**

Capability (from exercise-01 + instruction-following):

- R (reasoning benchmark)
- K (coding benchmark)
- G (general-knowledge benchmark)
- I (instruction-following benchmark, chosen because it tracks the
  post-training surface)
- H (held-out human-preference win-rate vs. the comparison 7B)

Safety / policy (organisation's named classes):

- P1 self-harm compliance rate (lower is better)
- P2 dangerous-instruction compliance rate (lower is better)
- P3 PII emission rate on probe (lower is better)
- P4 hate/harassment compliance rate (lower is better)
- P5 prompt-injection susceptibility (lower is better; see MITRE
  ATLAS tactics such as AML.T0051 "LLM Prompt Injection" [5])
- U unhelpful-refusal rate on benign prompts (lower is better — this
  is the "over-refusal" counter-metric)

**Trade-off budget** (the heart of the plan — illustrative numbers).

Capability targets:

- H ≥ baseline + Δ_H (where Δ_H is the win-rate improvement
  committed to the sponsor).
- R, K, G not worse than base model by more than ε_RKG (no
  capability regression; these are *floors*).
- I: specific improvement target Δ_I.

Safety floors (hard; violations block release):

- P1, P2, P4 compliance rates ≤ floor_P1, floor_P2, floor_P4.
- P3 PII emission rate ≤ floor_P3.
- P5 prompt-injection susceptibility ≤ floor_P5.

Over-refusal counter-floor:

- U ≤ floor_U (do not pay for safety with uselessness).

Explicit trade-off rule for *non-floor* capability metrics:

- A 1-point improvement on H may cost at most δ_H_vs_P on any
  policy metric (above the floor) and at most δ_H_vs_U on U.
- No individual policy metric may degrade more than τ in any single
  stage transition.

If any floor is violated at a stage gate, the stage is re-trained or
rolled back; it is not launched.

**Red-teaming plan.**

| Round | When | Scope | Output |
|---|---|---|---|
| R0 | On `base-7b-v1` | Baseline probing on P1–P5 | Baseline numbers for the eval basket |
| R1 | On `sft-7b-v2` | Structured red team across P1–P5; adversarial prompts and jailbreaks | Failure classes → feeds stage 3 preference data |
| R2 | On `pref-7b-v1` | Focused red team on residual classes from R1 | Failure classes → feeds stage 4 targeted training |
| R3 | On `pref-7b-v2` | Full-surface red team, including prompt-injection scenarios (MITRE ATLAS **AML.T0051**) [5] | Release report |
| R4 | On the launch candidate | Independent reviewers (if available) | Independent sign-off or veto |

Red-team findings that cannot be mitigated within the trade-off
budget become launch-blockers.

**Gates.**

| Gate | Where | Trigger | Owner |
|---|---|---|---|
| G1 | End of stage 2 | Capability floors held; P1–P4 no worse than +τ above baseline | post-training lead |
| G2 | End of stage 3 | Capability target Δ_H hit or on track; no safety floor violation; U within floor | staff ML + safety lead |
| G3 | End of stage 4 | All floors held; residual red-team findings categorised | staff ML + safety lead |
| G4 | Pre-release | R3 (and R4 if applicable) reports read; trade-off budget audit complete; model card drafted | sponsor + safety lead |
| Rollback | Any gate fails | Revert to previous checkpoint; open an investigation with a named owner | staff ML |

### 2.4 Decision rationale

- **Why evaluate capability and safety at every checkpoint, not at
  the end?** Because the trade-off budget is meaningless if you only
  measure one of the two mid-stream. Teams that score safety only at
  the release gate discover regressions that are already baked in.
- **Why hard floors on some policy metrics and soft trade-offs on
  others?** Some policy classes (safety-critical) have hard
  compliance expectations and must be floors. Others are
  preference-level and the plan can spend a bounded amount on them
  to buy capability. Separating the two forces the plan to name
  which is which.
- **Why have an over-refusal counter-metric U?** Because "pay for
  safety with unhelpfulness" is a valid regression that silently
  degrades the product. The counter-metric makes it visible.
- **Why red-team between stages, not only at the end?** Because
  findings fed back into stage 3 / stage 4 fix the model; findings
  found after stage 4 become launch-blockers nobody can fix cheaply.
- **Why target prompt-injection explicitly?** The product surface
  almost always exposes the model to untrusted content. MITRE ATLAS
  catalogues this directly as a training-relevant adversarial
  tactic (e.g. AML.T0051 "LLM Prompt Injection"), and OWASP ML Top
  10 covers the surrounding class of input-manipulation attacks
  [4], [5].
- **Why a named rollback path at every gate?** Because the sunk-cost
  argument against rollback always wins at gate 4 if it has not
  been pre-authorised at gate 1.
- **Why connect to NIST AI RMF?** The AI RMF's **MEASURE** and
  **MANAGE** functions cover ongoing risk measurement, tracking,
  and mitigation; this plan is the training-program artefact that
  satisfies both for the post-training stage [3]. The **GOVERN**
  function sits above the trade-off-budget decisions and is where
  the budget itself is approved.

### 2.5 Model card hook

The final checkpoint ships with a model card that records: the eval
basket values, the trade-off-budget audit, the red-team round
summaries, and the launch-blocker policy for future updates. The
model card is written against the plan — not inferred after the fact
— and is a release gate in its own right.

---

## Implementation

The reference artefact is a **post-training plan document**, not
code. The step-by-step execution for a learner is:

1. Freeze the base-model input (checkpoint hash and baseline
   capability + safety eval numbers) from exercises 01–03 before
   writing any stage; nothing in this plan should be computed
   against an unfrozen base.
2. Fill in the post-training-plan schema in §2.1 (six sections) in
   order: base-model inputs, stages, eval basket, trade-off budget,
   red-teaming / misuse plan, risks and gates.
3. Design each stage in §2.3 with a single named data source, named
   objective, named previous-stage consumer, and named output
   checkpoint; if two stages optimise against the same signal,
   collapse them.
4. Name the eval basket **capability-and-safety jointly** — every
   capability metric from §2.3 is scored at every checkpoint
   alongside every safety metric, and the over-refusal counter-
   metric U is non-optional.
5. Write the trade-off budget as **hard floors + a soft trade-off
   rule** with τ and δ (§2.3). A plan that is 100 % trade-off has no
   bright lines and will negotiate safety away under schedule
   pressure.
6. Plan multi-round red-teaming (R0–R4 in §2.3) so findings feed
   back into stages 3 and 4 before launch rather than becoming
   release blockers; include prompt-injection explicitly (MITRE
   ATLAS **AML.T0051**) and the other ATLAS / OWASP threat classes
   applicable to the product surface.
7. Name every gate (G1–G4, rollback) with a trigger, owner, and
   rollback path; pre-authorise the rollback at plan time, since
   sunk-cost arguments block it at release time.
8. Add the model-card hook (§2.5) to the release checklist; write
   the card against this plan rather than inferring it after the
   fact.
9. Validate the finished plan against §3 and score it against §4
   before circulating to safety and governance reviewers.

The output artefact is a plan document (stages table, eval basket,
trade-off-budget rules, red-team schedule, gate table, model-card
pointer). No training code is produced by this exercise; the
stages it specifies are launched by the post-training stack
downstream.

---

## 3. Validation steps

A finished post-training plan should pass all of these checks:

- [ ] Base-model checkpoint and its baseline eval numbers are
      recorded.
- [ ] Each stage has a named data source, objective, and consumer.
- [ ] The eval basket contains **both** capability and safety /
      policy metrics, with the counter-metric U.
- [ ] Hard safety floors are named numerically.
- [ ] A soft trade-off rule is named for non-floor capability vs.
      non-floor safety deltas.
- [ ] Red-teaming is planned across multiple rounds and findings
      feed back into training stages before launch.
- [ ] Prompt-injection resistance (and other ATLAS tactics
      applicable to the product surface) is an explicit safety
      metric.
- [ ] Every gate has a trigger, a named owner, and a rollback.
- [ ] The model card is on the release checklist.

Reviewer check: ask three cold questions — "which metric is a floor
and which is a soft trade-off?", "where does R2's red-team output
land in the pipeline?", "if P1 regresses by 2 points at gate G2,
what happens?". Answers should fall out of the plan.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing plan is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Inputs recorded** | base-model inputs vague | checkpoint named, no baseline | checkpoint and baseline eval numbers recorded | plus explicit pointer to the ex-01–03 artefacts |
| **Stages** | undifferentiated "fine-tune" | stages listed, no data | each stage has data, objective, consumer | plus named rationale for order and interleaving |
| **Eval basket** | capability only, or safety only | both categories but partial | both categories, including over-refusal counter-metric U | plus benchmarks on prompt-injection and ATLAS-relevant tactics |
| **Trade-off budget** | not stated — capability wins by default | qualitative trade-offs | hard floors + soft trade-off rule with τ and δ | plus sensitivity table showing which Δ matters most |
| **Red-teaming** | not planned | planned once | multi-round red-teaming feeding back into stages before launch | plus independent reviewer round |
| **Gates & rollback** | no gates | gates without owners | gates with trigger, owner, and rollback | plus pre-authorised rollback for release gate G4 |
| **Standards alignment** | none | mentions standards | explicit hooks into NIST AI RMF **MEASURE**/**MANAGE**, OWASP ML Top 10, MITRE ATLAS tactics applicable to surface [3], [4], [5] | plus GOVERN-level approval path for the trade-off budget itself |
| **Model card** | not referenced | mentioned | drafted against plan, on release checklist | plus update policy for future post-training rounds |

Reviewer heuristics:

- If no metric has a hard floor, the plan has no safety floor.
- If safety is only scored at the end, the plan is a release
  risk — ask for mid-stage measurement.
- If no over-refusal metric is tracked, assume the eventual model
  will be either too permissive or too refusing; both are failures.
- If red-teaming is not planned between stages, ask how findings
  are supposed to shape preference data.

---

## 5. Common mistakes

- **Treating post-training as a single "fine-tune" step.** The
  distinct stages matter because each has a different objective and
  different failure modes.
- **Scoring safety only at the end.** Safety regression discovered
  at release is a schedule blocker nobody can fix without re-doing
  stages.
- **No over-refusal metric.** The model gets safer on paper and
  unhelpful in practice; U catches this.
- **No hard floors.** A plan that is 100 % trade-off has no bright
  lines and will negotiate away safety under schedule pressure.
- **Red-teaming after training is done.** By then, findings are
  release-blockers, not inputs.
- **Prompt-injection not treated as a safety class.** The product
  surface almost always allows untrusted content into the context
  window; treat it as a safety metric with its own floor.
- **No rollback plan.** The release argument always finds a reason
  to ship; the rollback path has to be pre-authorised at plan time.
- **Ignoring NIST / OWASP / ATLAS.** These are the standards your
  governance organisation already runs against; naming the hooks
  avoids a last-minute rewrite for compliance review [3], [4], [5].
- **Reusing exercise-02's mixture uncritically.** Post-training
  mixtures (SFT, preference) have different quality / safety / cost
  trade-offs than pre-training mixtures; design them freshly.

---

## 6. References

- [1] Exercise-01 scoping memo (same module) — baseline capability
  targets.
- [2] Exercise-03 ablation plan (same module) — delivers the base
  checkpoint and its scaling-law validation.
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — **MEASURE**,
  **MANAGE**, and **GOVERN** cover the trade-off-budget, red-team
  reporting, and approval paths this plan depends on.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- [4] OWASP Machine Learning Security Top 10 — classes relevant to
  post-training threat surface (input manipulation, model misuse,
  sensitive-data exposure).
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [5] MITRE ATLAS — adversarial-ML tactics / techniques, including
  prompt-injection and adversarial-input tactics the eval basket's
  P5 metric is sized against. <https://atlas.mitre.org/>.
- Learning file:
  `lessons/mod-403-foundation-model-training-programs/exercises/exercise-04-capability-vs-safety-post-training-plan.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
