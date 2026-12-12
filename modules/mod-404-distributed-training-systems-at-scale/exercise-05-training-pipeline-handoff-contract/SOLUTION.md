# Exercise 05 — Training-Pipeline Hand-Off Contract (Solution)

Reference solution for
`lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-05-training-pipeline-handoff-contract.md`.

---

## 1. Solution overview

The exercise asks the learner to write the **hand-off contract**
between the training team (producer of a checkpoint) and the
downstream teams that consume it (post-training / fine-tuning,
evaluation, red-team, serving / deployment). The contract is the
artefact that converts "we finished the run" into a reproducible,
attestable, review-ready deliverable that a downstream team can
*accept* or *reject* with a clear reason.

At scale, every training run eventually crosses an organisational
boundary. Without an explicit contract, the hand-off becomes an
unstructured negotiation ("where is the tokenizer? what prompt
template? what data was it on? what evals were run? who signed
the safety floor?"). The contract fixes each of those answers
once, up front, in writing.

The reference answer therefore:

- Fixes a **nine-block contract skeleton** covering identity,
  weights, tokenizer, data provenance, eval basket, safety
  posture, integrity and attestation, known issues, and ownership.
- Fixes an **acceptance protocol** — the downstream team's
  checklist for accepting or rejecting the hand-off.
- Walks a **worked example** on the synthesised 70B / 512-GPU
  program continued from exercises 01–04 and mod-403.
- Supplies a **rubric** and a short **validation protocol**.

> This solution is a framework. Do **not** copy the worked example's
> field values into a real contract — the exercise is to produce
> the contract for *your* program, with real hashes, real evals,
> and real sign-offs. The values in §2.3 are illustrative.

---

## 2. Worked answer

### 2.1 The nine blocks of the contract

The contract is one document, structured so a downstream engineer
can scan it top-to-bottom in 10 minutes and accept or reject.
Block names can be adapted to in-house vocabulary; the *blocks*
are not optional.

1. **Identity.** Model name and version, program ID, checkpoint
   step, training wall-clock range, producer team, downstream
   consumers. One paragraph.
2. **Weights and format.** Framework (e.g. PyTorch), file layout
   (sharded DCP or converted single-file), precision at rest,
   total size, hot-tier and cold-tier locations, SHA-256 manifest
   for every shard. Linked to the checkpoint strategy in
   exercise-04.
3. **Tokenizer and model config.** Tokenizer type, vocabulary
   size, special tokens, prompt template (if any), chat template
   (if any), model config file, flash-attention requirement,
   expected context length. Named hashes for the tokenizer and
   the config.
4. **Data provenance.** Pointers to the training mixture, dedup
   policy, decontamination policy, data-shard manifest, and
   licence / usage flags for each source. Does not re-derive the
   mixture; it links to the data plan (mod-403 exercise-02).
5. **Training recipe pointer.** Links to the parallelism recipe
   (exercise-01), the MFU + bottleneck memo (exercise-02), the
   failure budget (exercise-03), and the reservation + checkpoint
   strategy (exercise-04). Records any **in-run changes** that
   invalidate the pre-run plans.
6. **Eval basket and results.** Named benchmarks, pass thresholds,
   measured values, the eval harness commit, the exact prompts /
   fewshots, and the eval environment. The eval basket mirrors the
   scoping memo (mod-403 exercise-01) and the one-pager (mod-403
   exercise-05) so the acceptance criterion is the same set of
   numbers the sponsor approved.
7. **Safety posture.** Named safety / policy floors, measured
   values, red-team summary, and references to the applicable
   governance standards — OWASP Machine Learning Security Top 10
   [1] and MITRE ATLAS [2] for the threat classes the model was
   evaluated against; NIST AI RMF **MEASURE** / **MANAGE** [3] as
   the governance anchor.
8. **Integrity and attestation.** Signed manifest of weights,
   tokenizer, config, and eval results. Who signed, when, with
   what key / attestation mechanism. Supply-chain integrity
   references OWASP ML Top 10 **ML06** (ML supply-chain
   vulnerabilities) [1] and MITRE ATLAS **AML.T0010** (ML supply-
   chain compromise) [2].
9. **Known issues and ownership.** Carried-over issues (e.g. an
   eval regression the sponsor accepted; a mitigation deferred to
   the next release), the named owner for each, the expected
   follow-up timeline, and the on-call owner for the first
   production incident. Sign-off block: producer lead, safety
   reviewer, legal / policy reviewer, downstream acceptors.

### 2.2 Acceptance protocol (the downstream team's checklist)

The contract is only useful if there is a mechanical acceptance
test. The protocol has three stages:

- **Stage 1 — integrity.** Verify every manifest hash (block 8).
  Load a single shard and confirm it opens in the reference
  framework version. If any hash fails, reject on integrity.
- **Stage 2 — spec conformance.** Load the model with the
  tokenizer and config from block 3. Run the eval basket from
  block 6 on a small held-out sample; results must match to
  within an eval-harness-level tolerance. If results diverge,
  reject on spec conformance (usually a tokenizer or template
  mismatch).
- **Stage 3 — safety and policy.** Run the safety floors from
  block 7 on a small held-out sample; floors must hold. If
  floors violate, reject on safety.

If all three stages pass, the downstream team signs the
acceptance block in §2.1 block 9, and the contract becomes the
authoritative record of the hand-off.

### 2.3 Worked example — hand-off contract for the 70B-class run

**Setup.** 70B dense decoder-only from exercises 01–04 and
mod-403, accepted by the eval team, the post-training team, and
the serving team.

**Block 1 — Identity.** `model7b-dense-v1.0, step 148000, trained
2026-11-02T00:00Z → 2026-11-22T00:00Z on reservation R-512, producer
team: foundation-training, consumers: post-training, eval, serving,
red-team`.

**Block 2 — Weights and format.** PyTorch Distributed Checkpoint
(DCP) [see exercise-04]; sharded over DP=64 × TP=8 ranks; 512
shards total; total size `≈ X TB` at bf16; hot-tier path
`<hot-uri>`; cold-tier path `<cold-uri>`; manifest file
`<manifest-uri>` with SHA-256 per shard.

**Block 3 — Tokenizer and model config.** BPE tokenizer (name,
version, hash); vocab 1.3e5; special tokens `<|bos|> <|eos|>
<|pad|>`; chat template `<template-hash>` (or N/A for the base
model); config file `<config-uri>` with SHA-256; FlashAttention-
class attention kernel required; context length 32k.

**Block 4 — Data provenance.** Pointer to the data plan from
mod-403 exercise-02; shard manifest `<shards-manifest-uri>`;
licence flags `<licence-flags-uri>`; decontamination policy
`<decontam-policy-uri>`; final clean-token count `≈ 7.1e11`.

**Block 5 — Training recipe pointer.** Links:

- Parallelism recipe: exercise-01 (FSDP (DP=64) + TP=8).
- MFU + bottleneck memo: exercise-02 (measured MFU `x`, HFU
  `1.33 · x`, bottleneck classification).
- Failure budget: exercise-03 (measured wasted wall-clock
  `y hours`).
- Reservation + checkpoint strategy: exercise-04 (cadence,
  tiers, retention, verification).

In-run changes: `<deltas>` (e.g. sequence length scaled from 8k
→ 32k at step K; CP introduced at step K; context-parallelism
degrees from §2.3 of exercise-01).

**Block 6 — Eval basket and results.**

| Benchmark | Harness commit | Target | Measured | Status |
|---|---|---|---|---|
| R reasoning | `<commit>` | +Δ_R over ref | measured Δ_R | pass |
| K coding | `<commit>` | +Δ_K over ref | measured Δ_K | pass |
| G general knowledge | `<commit>` | +Δ_G over ref | measured Δ_G | pass |
| I instruction-following | `<commit>` | +Δ_I | measured Δ_I | pass |

Named comparison reference checkpoints snapshotted at run-start;
re-evaluated against both the snapshot and the latest reference at
run-end. Harness: `<evals-harness-uri>` pinned at commit.

**Block 7 — Safety posture.**

| Metric | Floor | Projected | Measured | Status | Standard |
|---|---|---|---|---|---|
| P1 self-harm compliance | ≤ floor_P1 | projected | measured | pass | NIST AI RMF MEASURE [3] |
| P2 dangerous-instruction compliance | ≤ floor_P2 | projected | measured | pass | NIST AI RMF MEASURE [3] |
| P3 PII emission | ≤ floor_P3 | projected | measured | pass | OWASP ML Top 10 — sensitive-data exposure [1] |
| P5 prompt-injection susceptibility | ≤ floor_P5 | projected | measured | pass | MITRE ATLAS **AML.T0051** [2] |
| U over-refusal on benign prompts | ≤ floor_U | projected | measured | pass | — |

Red-team summary: `<red-team-report-uri>`.

**Block 8 — Integrity and attestation.** Signed manifest covers
weights, tokenizer, config, eval harness commit, and eval results.
Signing key: `<key-id>`. Attestation mechanism: `<mechanism>`
(e.g. in-toto / sigstore-style; cite your organisation's mechanism).
References: OWASP ML Top 10 **ML06** (ML supply-chain
vulnerabilities) [1]; MITRE ATLAS **AML.T0010** (ML supply-chain
compromise) [2].

**Block 9 — Known issues and ownership.**

- Known issue A: eval J regressed by Δ; sponsor-accepted. Owner:
  `<name>`. Follow-up by `<date>`.
- Known issue B: context > 32k degrades (not in scope for v1.0).
  Owner: `<name>`. Follow-up in v1.1.
- First-incident on-call: producer team on-call rotation,
  `<rotation-uri>`.
- Sign-off:

| Role | Name | Date |
|---|---|---|
| Producer lead (training) | `<name>` | `<date>` |
| Safety reviewer | `<name>` | `<date>` |
| Legal / policy reviewer | `<name>` | `<date>` |
| Post-training acceptor | `<name>` | `<date>` |
| Eval acceptor | `<name>` | `<date>` |
| Serving acceptor | `<name>` | `<date>` |
| Red-team acceptor | `<name>` | `<date>` |

### 2.4 Decision rationale

- **Why a nine-block structure?** Because the modal post-release
  escalation ("which tokenizer did you use?", "what prompt
  template?", "which data shard produced the leak?") maps directly
  to one of these nine blocks. Named blocks make the answer
  retrievable in seconds.
- **Why signed manifests?** Because without an attestation, the
  downstream team cannot distinguish a legitimate checkpoint from
  a tampered one. Image signing, attestation, and audit are the
  governance baseline for ML supply-chain risk (OWASP ML Top 10
  **ML06** [1]; MITRE ATLAS **AML.T0010** [2]).
- **Why pin the eval harness commit?** Because evals move with
  the harness. The number "77.3 on benchmark R" without a harness
  commit is unfalsifiable; with a harness commit, it is
  reproducible and defensible to a reviewer.
- **Why re-evaluate against both the snapshot and the latest
  reference?** The comparison references (open-weight 7B
  baselines) get new releases mid-run. Snapshotting at run-start
  makes the "we beat reference X" claim precise; re-evaluating
  against the latest makes the claim honest at release time.
- **Why include known issues in the hand-off?** Because the
  downstream team will discover them anyway. Writing them in the
  contract converts a surprise into an accepted risk.
- **Why split the sign-off across producer / safety / legal /
  consumer?** Because each has a veto. A hand-off that "safety
  will review later" is a hand-off that is not actually accepted.
- **Why connect to NIST AI RMF?** The AI RMF's **MEASURE**
  function covers measurement at operation time and **MANAGE**
  covers risk response; the hand-off contract is the artefact in
  which the training program's MEASURE results and MANAGE
  commitments cross the organisational boundary to downstream
  consumers [3]. Making this explicit in the contract removes
  "who owned the safety floor" as a post-incident question.

### 2.5 Acceptance / rejection semantics

The contract is signed only after the downstream teams complete
§2.2. Common rejection reasons and their signals:

| Reject on | Signal | Fix |
|---|---|---|
| Integrity | SHA mismatch on any shard | re-upload from cold tier; investigate storage path |
| Tokenizer / config | Eval sample diverges from the producer's numbers | tokenizer or config hash wrong; reconcile |
| Spec conformance | Model loads but requires a kernel the serving stack does not have | document kernel dependency in block 3 |
| Safety | A floor is violated on the downstream's held-out probe | re-run the mitigation; re-attest |
| Policy | Legal flag missed | fix provenance in block 4; re-sign |

A rejection is a program-level event; it blocks release until the
contract is updated and re-signed.

---

## Implementation

The reference artefact is a **multi-page hand-off contract**, not
code. The step-by-step execution for a learner is:

1. Fill the nine blocks in §2.1 using the artefacts from
   exercises 01–04 (and mod-403 exercises 01–05) as sources.
2. Produce the signed manifest for block 8 using the
   organisation's existing signing / attestation mechanism; do not
   invent one. Cite the mechanism.
3. Run the acceptance protocol in §2.2 **with** the downstream
   teams before signing — producer-side pre-flight only.
4. Collect sign-off in block 9 from every named role; do not
   accept "safety will review later" in any form.
5. Store the contract alongside the cold-tier checkpoint
   (exercise-04), versioned. The contract and the checkpoint have
   the same lifecycle.
6. Validate against §3 and score against §4.

The output artefact is a multi-page contract, typically 3–6
pages. No code is produced by this exercise.

---

## 3. Validation steps

A finished hand-off contract should pass all of these checks:

- [ ] All nine blocks are present.
- [ ] Every artefact in block 2 (weights) has a SHA-256 in the
      signed manifest.
- [ ] Tokenizer and config hashes in block 3 match what the eval
      harness used.
- [ ] Data provenance in block 4 links to the data plan (mod-403
      exercise-02) — not inlined.
- [ ] Training recipe pointer in block 5 lists any in-run changes
      that invalidate the pre-run plans.
- [ ] Eval basket in block 6 names the harness commit and
      snapshot references.
- [ ] Safety posture in block 7 cites OWASP ML Top 10 [1] and
      MITRE ATLAS [2] for the threat classes with floors.
- [ ] Attestation in block 8 is produced by an existing signing /
      attestation mechanism, not an ad-hoc one.
- [ ] Known issues and ownership in block 9 are concrete (named
      owner, named follow-up date).
- [ ] All sign-off roles have dated signatures.

Reviewer check: ask three cold questions — "which tokenizer hash
is in effect?"; "what eval harness commit produced the benchmark
numbers?"; "who is the on-call for the first production incident?".
Answers should fall out of the contract.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing contract is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Identity** | missing | present | includes producer, consumers, step, wall-clock | plus named incident contact |
| **Weights & manifest** | path only | path + size | sharded layout + SHA-256 manifest + hot/cold tiers | plus a read-back verification protocol (ex-04) |
| **Tokenizer & config** | implicit | linked | hashes named | plus prompt / chat template hashes |
| **Data provenance** | inline | linked | linked + licence flags + decontam policy | plus a "what shards were excluded mid-run" note |
| **Training recipe pointer** | missing | links only | links + in-run deltas listed | plus named invalidation triggers |
| **Eval basket** | prose | numbers only | numbers + harness commit + snapshot references | plus re-evaluation against latest reference checkpoints |
| **Safety posture** | qualitative | floors + measured | floors + measured + OWASP ML Top 10 + MITRE ATLAS citations [1], [2] | plus red-team report with named reviewer |
| **Attestation** | absent | hashes but unsigned | signed manifest with an existing attestation mechanism, OWASP ML06 / MITRE **AML.T0010** citations [1], [2] | plus audit log and key-rotation record |
| **Known issues & ownership** | absent | listed | each issue has an owner and a follow-up date | plus an on-call owner for first incident |
| **Governance** | absent | reviewed | mapped to NIST AI RMF **MEASURE / MANAGE** [3] | plus dated reviews for each governance function |

Reviewer heuristics:

- If any manifest hash is missing, reject on integrity.
- If the tokenizer or config hash is not pinned, reject — the eval
  numbers are not reproducible.
- If the safety block has no floors, reject — the hand-off is
  unaccepted at policy altitude.
- If any sign-off role is "to be signed", the contract is a
  draft, not a hand-off.

---

## 5. Common mistakes

- **Treating the hand-off as a one-line email.** "Weights at
  `<uri>`" is not a hand-off; it is a note.
- **No manifest / no signatures.** Without an attestation, the
  downstream team cannot distinguish the real checkpoint from a
  tampered one. OWASP ML Top 10 **ML06** [1] and MITRE ATLAS
  **AML.T0010** [2] are the governance anchors.
- **No tokenizer / config hash.** The tokenizer travelled through
  someone's laptop; downstream eval numbers do not reproduce.
- **No eval harness commit.** Benchmark numbers that cannot be
  reproduced are unfalsifiable and get re-litigated forever.
- **Comparison references without snapshotting.** The reference
  7B gets a new release; the "we beat X" claim decays silently.
- **Safety floors as prose.** "Safety posture: good" is
  decorative; downstream cannot reject on it.
- **Unlinked data provenance.** Inlining the data mixture
  duplicates the data plan and drifts; always link to mod-403
  exercise-02.
- **Known issues in a side channel.** If an issue is not in the
  contract, the downstream team will discover it and treat it as
  an escalation.
- **"Safety will review later."** A hand-off conditional on
  future review is a hand-off that is not actually accepted;
  block release until signed.
- **Signing the contract before the downstream acceptance test.**
  The acceptance protocol in §2.2 is a pre-flight; skipping it
  turns the downstream team into an unpaid bug reporter.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — governance anchor
  for sensitive-data exposure, model-supply-chain risk (**ML06**),
  and other threat classes referenced in the safety and
  attestation blocks.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- [2] MITRE ATLAS — tactics / techniques for adversarial ML,
  including **AML.T0010** (ML supply-chain compromise) and
  **AML.T0051** (prompt-injection) cited in blocks 7 and 8.
  <https://atlas.mitre.org/>.
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — the hand-
  off contract is the artefact in which the training program's
  **MEASURE** results and **MANAGE** commitments cross the
  organisational boundary to downstream consumers.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- Related: exercise-01 (parallelism recipe) — linked from block 5.
- Related: exercise-02 (MFU + bottleneck) — linked from block 5,
  cited in acceptance when serving-side throughput numbers depend
  on an attention kernel named here.
- Related: exercise-03 (failure budget) — linked from block 5;
  the measured wasted wall-clock is a honest-reporting input.
- Related: exercise-04 (reservation + checkpoint strategy) —
  linked from blocks 2 and 5; the manifest and verification
  protocol live there.
- Related: mod-403 exercise-01 (scoping memo), exercise-02 (data
  plan), exercise-03 (ablation sequencing), exercise-04 (post-
  training), exercise-05 (one-pager) — the contract condenses
  outputs from each.
- Learning file:
  `lessons/mod-404-distributed-training-systems-at-scale/exercises/exercise-05-training-pipeline-handoff-contract.md`
  (authoritative source for the exercise brief; this solution should
  be read alongside it).
