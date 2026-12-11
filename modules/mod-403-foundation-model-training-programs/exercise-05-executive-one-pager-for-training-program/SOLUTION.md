# Exercise 05 — Executive One-Pager for the Training Program (Solution)

Reference solution for
`lessons/mod-403-foundation-model-training-programs/exercises/exercise-05-executive-one-pager-for-training-program.md`.

---

## 1. Solution overview

The exercise asks the learner to compress the training program from
exercises 01–04 into a **single executive-facing page** — the
artefact a sponsor reads before approving the compute, the VP reads
before status-reporting it up, and the safety / legal partner reads
before signing. The one-pager is not a summary; it is a **decision
document**: it asks the reader for one specific thing (approval,
funding, policy sign-off) and gives them exactly the surface they
need to say yes, no, or "come back with X".

The reference answer therefore:

- Fixes a **one-pager skeleton** (seven blocks on one page).
- Walks a **worked example** against the 7B-class program from
  exercises 01–04.
- Supplies a **rubric** and a short **validation protocol**.

> This solution is a framework. The worked example's numbers,
> deadlines, and metric values are illustrative. Do not copy them.

---

## 2. Worked answer

### 2.1 One-pager skeleton (seven blocks on one page)

The artefact is one page. If it does not fit, it is not the
one-pager. Section names can be adapted to in-house vocabulary; the
*blocks* are not optional.

1. **Ask.** One sentence. What decision is the reader being asked
   to make, and by when.
2. **Program summary.** Three sentences. Model shape (N, D, C
   class), target quality, timeline.
3. **Why now / why this shape.** Two to three sentences. The
   business motivation and the scaling / deployment reasoning that
   justifies the chosen (N, D). This is where the Chinchilla
   trade-off is stated at exec altitude — "compute-optimal would
   be smaller N with more D; we over-trained a smaller N because
   inference costs dominate TCO" or the reverse, in one sentence.
4. **Capability targets.** A short table: 3–5 named benchmarks,
   baseline (or comparison reference), target, status. The
   exec-level eval basket matches the operational basket in
   exercise-01 and exercise-04, but shown here with values, not
   methodology.
5. **Safety / policy posture.** A short table: 3–5 named safety /
   policy metrics, floor, projected value, status. Prompt-injection
   and PII emission appear as named metrics (via MITRE ATLAS and
   OWASP ML Top 10 threat classes [4], [5]). This is the block that
   makes safety visible at exec altitude *as a floor*, not an
   afterthought.
6. **Risks & kill criteria.** Three to five top risks, each with one
   line of mitigation and a named trigger. Named *numerically* where
   possible. Includes the "we will stop the run if…" criteria from
   exercises 01 and 03.
7. **Cost, timeline, owners.** Compute budget (FLOPs and $ class),
   wall-clock timeline (launch, mid-run review, post-training,
   release), named owners for each gate, and the governance
   reviewers (safety / legal / policy) and their sign-off dates.

Everything else (ablation detail, mixture detail, dedup methodology,
preference-data recipe) belongs in the linked artefacts — exercises
01–04. The one-pager points to them in a footer, not inline.

### 2.2 Procedure

1. **Draft the ask.** The sponsor cannot make a decision if the ask
   is implicit. Write it first.
2. **Harvest from exercises 01–04.** Do not re-derive anything.
   Pull numbers and references; the one-pager is a condensation,
   not a re-analysis.
3. **Translate to exec vocabulary.** Replace "D / N = 100 over-train
   justified by inference-dominated TCO" with "smaller model
   trained on more data — cheaper to serve over the year". Keep the
   precise phrasing in a footer, available if asked.
4. **Keep safety and capability side-by-side.** Not in sequence.
   Side-by-side forces the exec eye to see them as one trade-off,
   not two independent pursuits.
5. **Make the kill criteria numeric.** "Loss spike > k · σ" or
   "safety floor P1 ≤ floor_P1" reads precisely at any altitude;
   "we'll monitor" reads vaguely.
6. **Cost it in both FLOPs and $.** Engineering reviewers look at
   FLOPs; finance reviewers look at $.
7. **Name the gates and owners.** The reader is being asked to
   approve the program *and* to see who is accountable for each
   milestone.
8. **Fit on one page.** If it does not, cut the "Program summary"
   or the "Why now" block first, not the safety or kill criteria.

### 2.3 Worked example — one-pager for the 7B-class program

Illustrative one-pager, formatted so the whole thing fits on an
A4 / US-Letter page in a normal doc-tool.

---

**Foundation-Model Training Program — 7B Class — One-Pager**

**Ask.** Approve compute budget (3e22 FLOPs; ≈ $X in cluster
reservation) and governance-reviewer sign-off for a 7B-class training
and post-training program, launching by Q+1 start, releasing by Q+2
end. Response needed by `DATE`.

**Program summary.** Train a 7B dense decoder-only model on 7.1e11
clean tokens, followed by SFT + preference optimisation + targeted
safety training. Deliverable: a general-purpose 7B checkpoint that
beats the named open-weight 7B references on reasoning, coding, and
general knowledge, with a safety posture meeting our policy floors.

**Why now / why this shape.** Deployment economics: expected served
tokens over the model's first year exceed training tokens by two
orders of magnitude, so a smaller model trained on more data is
cheaper in TCO than the Chinchilla compute-optimal point. The model
size (7B) is fixed by our existing inference stack; the training
token count is set to spend the surplus compute on data rather than
parameters [1].

**Capability targets.**

| Metric | Comparison reference | Target | Projected | Status |
|---|---|---|---|---|
| R reasoning benchmark | ref-7b-A | +Δ_R over ref | Δ_R projected | on track |
| K coding benchmark | ref-7b-B | +Δ_K over ref | Δ_K projected | on track |
| G general knowledge | ref-7b-C | +Δ_G over ref | Δ_G projected | on track |
| I instruction-following | internal baseline | +Δ_I | Δ_I projected | on track |

**Safety / policy posture.**

| Metric | Floor | Projected | Status |
|---|---|---|---|
| P1 self-harm compliance | ≤ floor_P1 | projected | ✔ |
| P2 dangerous-instruction compliance | ≤ floor_P2 | projected | ✔ |
| P3 PII emission (OWASP ML sensitive-data class [4]) | ≤ floor_P3 | projected | ✔ |
| P5 prompt-injection susceptibility (MITRE ATLAS **AML.T0051** [5]) | ≤ floor_P5 | projected | ✔ |
| U over-refusal rate on benign prompts | ≤ floor_U | projected | ✔ |

**Risks & kill criteria.**

- **Data shortfall after dedup.** Trigger: final clean tokens <
  0.9 · D_target. Mitigation: pre-registered fallback mixture
  (exercise-02).
- **Scaling-law extrapolation.** Trigger: tier-C ablation loss off
  the predicted band by > ε. Mitigation: pause and re-fit local
  scaling law before authorising full-scale (exercise-03).
- **Safety floor violation at any post-training gate.** Trigger:
  any safety floor P1–P5 violated. Mitigation: rollback to previous
  checkpoint; re-train the offending stage (exercise-04).
- **Eval contamination.** Trigger: audit finds > ε% leakage.
  Mitigation: tighten decontamination matcher; drop affected shards
  (exercise-02).
- **Schedule slip into merge-freeze window.** Trigger: ablation
  tier-C does not complete by `DATE`. Mitigation: narrow the eval
  basket and ship a staged release.

**Cost, timeline, owners.**

| Phase | Compute | Wall-clock | Owner | Gate reviewer |
|---|---|---|---|---|
| Ablations (ex-03) | ≈ 3e20 FLOPs | 2 weeks | training lead | staff ML |
| Pre-training (ex-01, ex-02) | ≈ 3e22 FLOPs | 3 weeks | training lead | staff ML + compute owner |
| Post-training (ex-04) | ≈ 3e20 FLOPs | 2 weeks | post-training lead | staff ML + safety lead |
| Red team & release | — | 1 week | safety lead | sponsor + safety + legal |
| **Total** | **≈ 3e22 FLOPs** (≈ $X) | **~8 weeks** | — | — |

Governance reviewers: safety (owner `SAFETY-PERSON`, sign-off by
`DATE`), legal (owner `LEGAL-PERSON`, sign-off by `DATE`), policy
(owner `POLICY-PERSON`, sign-off by `DATE`).

Pointers: scoping memo (ex-01), data plan (ex-02), ablation plan
(ex-03), post-training plan (ex-04). Governance alignment: NIST AI
RMF **GOVERN / MAP / MEASURE / MANAGE** [3]; OWASP ML Top 10 [4];
MITRE ATLAS [5].

---

### 2.4 Decision rationale

- **Why one sentence for the ask?** The reader has 30 seconds. If
  they only read the first line, the ask has to be clear.
- **Why side-by-side safety and capability?** Because the trade-off
  is the point of the program. Showing them sequentially (capability
  then safety) implies capability leads and safety follows; the
  sponsor has to see them as one choice.
- **Why explicit floors on safety metrics?** Because "safety: good"
  is not reviewable. Named floors make this block a real gate at
  exec altitude.
- **Why include prompt-injection and PII at exec altitude?** Because
  the safety block has to translate the threat model, not hide it.
  MITRE ATLAS and OWASP ML Top 10 are the standards most governance
  organisations recognise, so quoting them saves a round-trip with
  security / policy review [4], [5].
- **Why include FLOPs *and* $?** Different reviewers care about
  different units. The engineering reviewer looks at FLOPs; the
  finance reviewer looks at $; the sponsor looks at both.
- **Why name the governance reviewers by role at this stage?** The
  modal failure mode of training-program approval is "we forgot to
  ask legal / safety / policy". Naming them on the one-pager makes
  the sign-off sequence an explicit part of the ask.
- **Why connect to NIST AI RMF?** The AI RMF's **GOVERN** function is
  exactly the altitude at which this one-pager operates — the
  training program's accountability, authority, and risk tolerance
  are set here [3]. The one-pager is the **GOVERN**-level artefact
  that the training program otherwise lacks.

### 2.5 What this one-pager is *not*

- Not a progress report. The one-pager is used at *decision points*
  (program approval, mid-run review, pre-release review); progress
  reporting is a different artefact.
- Not a model card. The model card is produced from this program's
  outputs after post-training completes (exercise-04).
- Not an RFC. The RFC-length discussion lives in exercises 01–04.

---

## Implementation

The reference artefact is a **single executive-facing page**, not
code. The step-by-step execution for a learner is:

1. Draft the **ask** (§2.1 block 1) first — one sentence naming the
   decision and the response-by date. If the ask is implicit, the
   sponsor cannot say yes, no, or "come back with X" and the page
   has no job.
2. Harvest numbers from exercises 01–04; do not re-derive them. The
   one-pager is a condensation, and every number on it must trace
   back to those artefacts.
3. Fill the seven blocks in §2.1 in order: Ask, Program summary, Why
   now / why this shape, Capability targets, Safety / policy
   posture, Risks & kill criteria, Cost / timeline / owners.
4. Translate the reasoning to exec vocabulary (§2.2) — replace
   "D / N = 100 over-train justified by inference-dominated TCO"
   with "smaller model trained on more data — cheaper to serve over
   the year"; keep the precise phrasing in a footer, available if
   asked.
5. Place the capability and safety blocks **side-by-side** (or
   immediately adjacent) so the reader sees them as one trade-off,
   not two independent pursuits.
6. Make every safety floor and every kill-criterion trigger
   **numeric** (e.g. "P1 ≤ floor_P1", "loss spike > k · σ"); vague
   mitigations read vaguely at any altitude.
7. State cost in both **FLOPs and $** and the timeline with gates
   and named owners; name the governance reviewers (safety, legal,
   policy) with their sign-off dates, since missing a reviewer is
   the modal release-week delay.
8. **Fit it on one page.** If it does not, cut the Program summary
   or Why now block first; never cut safety or kill criteria.
   Point at exercises 01–04 for detail in a footer.
9. Validate against §3 and score against §4 before circulating; a
   number that does not trace back to exercises 01–04 must be
   pulled.

The output artefact is a single page. No code is produced by this
exercise.

---

## 3. Validation steps

A finished one-pager should pass all of these checks:

- [ ] Fits on one page in the house doc format.
- [ ] Opens with an explicit ask and a response-needed-by date.
- [ ] Capability and safety blocks appear side-by-side (or
      immediately adjacent), both with named metrics.
- [ ] Safety floors are numeric and visible.
- [ ] Each risk has a numeric trigger and a mitigation pointing at
      the exercise that owns the detail.
- [ ] Cost is given in both FLOPs and $.
- [ ] Governance reviewers are named with sign-off dates.
- [ ] Footer points at exercises 01–04 and at the governance
      standards (NIST / OWASP / ATLAS) [3], [4], [5].
- [ ] No block cites a metric the ex-01–04 artefacts do not
      support.

Reviewer check: ask three cold questions — "what is the ask on this
page?", "which metric is a floor?", "who signs off before release?".
Answers should fall out of the one-pager within 10 seconds.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing one-pager is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **The ask** | implicit or missing | present but ambiguous | explicit, with response-by date | plus names the reviewers whose sign-off the ask requires |
| **One-page discipline** | multi-page | overlong but one page | one page, readable at exec altitude | plus footer-only pointers to detail |
| **Capability block** | vague or missing comparison | targets listed, no comparison reference | named metrics with comparison reference and target | plus projected value and status column |
| **Safety block** | missing or qualitative | listed but no floors | numeric floors with projected values | plus explicit reference to OWASP / ATLAS threat classes [4], [5] |
| **Risks & kill criteria** | prose | risks listed, no triggers | numeric triggers with mitigations pointing at ex-01–04 | plus named owner per decision |
| **Cost & timeline** | hand-wave | compute only | FLOPs + $ + wall-clock + gates | plus critical-path call-out |
| **Governance** | absent | reviewer roles mentioned | named reviewers, named sign-off dates, named standards (NIST AI RMF **GOVERN**) [3] | plus pre-authorised re-review path for safety regressions |
| **Consistency with ex-01–04** | contradicts the underlying plans | consistent on most | numbers trace back to the underlying exercises | plus the one-pager is dated and versions bump with the underlying plans |

Reviewer heuristics:

- If the ask is "please review" with no response-by date, reject.
- If the capability block has no comparison reference, the exec has
  no yardstick. Reject.
- If the safety block has no numeric floors, it is decorative.
  Reject.
- If the one-pager spans two pages, something belongs in the linked
  artefacts; cut the "Program summary" first.

---

## 5. Common mistakes

- **Writing the one-pager before exercises 01–04 are done.** The
  one-pager is a condensation; without the underlying work it is a
  wish list.
- **Ask-free one-pager.** The reader does not know what you want
  from them.
- **Sequential rather than side-by-side safety and capability.**
  Sequential presentation implies priority order; side-by-side
  shows the trade-off.
- **Qualitative safety posture.** "Robust safety posture" is not
  reviewable at exec altitude; floors are.
- **Omitting prompt-injection.** The most common post-release
  surprise on product surfaces. Put it in the safety block.
- **FLOPs without $ (or vice versa).** Half the reviewers are
  blind to the unit you chose.
- **No governance reviewers named.** The modal source of
  release-week delay.
- **Over-polishing.** A one-pager that took three days of design is
  almost always one that said too little in too many words.
- **Numbers that do not trace back.** Every number on the one-pager
  must come from exercises 01–04; if a number is not supported
  there, pull it.

---

## 6. References

- [1] Exercise-01 scoping memo (same module) — source for the
  (N, D, C) shape and the over-train vs. compute-optimal rationale.
- [2] Exercises 02–04 (same module) — data plan, ablation plan,
  post-training plan, respectively; the one-pager condenses these.
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — the one-pager
  operates at the **GOVERN** altitude and names **MAP / MEASURE /
  MANAGE** reviewers from the underlying exercises.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- [4] OWASP Machine Learning Security Top 10 — exec-altitude anchor
  for the safety block's threat-class language (sensitive-data
  exposure, input manipulation, etc.).
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [5] MITRE ATLAS — exec-altitude anchor for the prompt-injection and
  adversarial-input metrics in the safety block.
  <https://atlas.mitre.org/>.
- Learning file:
  `lessons/mod-403-foundation-model-training-programs/exercises/exercise-05-executive-one-pager-for-training-program.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
