# Exercise 01 — Org-Scope Offline Eval Harness Standard (Solution)

Reference solution for
`lessons/mod-406-cross-team-eval-and-experimentation/exercises/exercise-01-org-scope-eval-harness-standard.md`.

---

## 1. Solution overview

The exercise asks the learner to author an **organisation-wide
offline evaluation harness standard** — a single document that every
ML team in the portfolio reads before they publish an offline
eval number. The standard does not tell teams *which metric to
optimise for* (that is a per-product decision); it tells them
**how an offline eval must be structured, versioned, reported, and
audited** so that two eval numbers from two different teams can be
placed next to each other without a reviewer silently re-deriving
their comparability.

The reference answer does three things:

- Fixes a **standard skeleton** (ten sections + a conformance level +
  an exceptions register) that maps onto the NIST AI RMF
  MEASURE function [3] and names its own scope and non-goals.
- Walks a **worked instantiation** for a synthesised mid-scale SaaS
  ML org (same `MidscaleSaaS` scaffold the mod-405 solutions use)
  covering a classifier, a ranker, and a generative assistant so
  that the standard is visibly shaped by three task families, not
  one.
- Supplies a **rubric and conformance checklist** a staff peer can
  score in 30 minutes, plus an exceptions register so the standard
  has a safety valve instead of silent non-compliance.

> The standard's success criterion is boring. If two ML teams
> publish eval numbers under this standard and a third team can
> read both reports, understand the comparability constraints, and
> choose the better model without a one-on-one meeting with either
> author, the standard works.

This solution is bound to the paired exercises in this module:

- Exercise-02 reads this standard's Section 6 (judge-model policy
  pointer) when it instantiates an LLM-as-judge policy — the
  standard says *when* LLM-as-judge is allowed, exercise-02 says
  *how*.
- Exercise-03 reads this standard's Section 8 (go/no-go gate)
  when its experiment review charter decides whether an offline
  eval report is admissible as pre-launch evidence.
- Exercise-04's consumer contract (Section 5's producer
  commitments) reads against this standard for what the
  experimentation platform owes consumers in the way of eval
  infrastructure (dataset registry, metric libraries,
  reproducibility tooling).

---

## 2. Worked answer — the standard document

### 2.1 Vocabulary (pin at the top of the standard)

- **Offline evaluation.** A model-quality measurement performed on
  a fixed dataset (or fixed set of prompts) without routing live
  user traffic. Distinct from online A/B experimentation
  (exercise-03/04 territory) and from pre-training evaluation
  (foundation-model benchmark eval, mod-403 territory).
- **Eval harness.** The tooling — datasets, scoring code, report
  renderer — that produces an **eval report** for a named model
  version against a named dataset version.
- **Eval report.** The deliverable: a signed document (JSON +
  rendered Markdown) carrying the fields enumerated in Section 5.
  A number written in a slide without an eval report is not an
  eval.
- **Dataset card.** The metadata document that travels with every
  eval dataset — provenance, licence, PII classification, known
  biases, construction procedure. Shape is standard across the
  org; content is dataset-specific.
- **Metric card.** The metadata document that travels with every
  metric — definition, implementation pointer, known failure modes,
  expected range, confidence-interval policy.
- **Conformance level.** `L0` (prototype, not comparable across
  teams), `L1` (meets the standard; cross-team comparable within
  stated constraints), `L2` (meets `L1` plus third-party replay
  audit passed in the last 12 months). Section 10 defines them.
- **NEGOTIATE.** A clause an author wants in the standard but has
  not yet socialised with the counter-parties (platform team,
  responsible-AI team, legal). Legitimate in a draft; blocks
  publication.

### 2.2 Standard skeleton (ten sections)

0. **Scope and non-goals.** What the standard covers (offline eval
   artefacts for training-to-production decisions), what it does
   not (online experimentation, pre-training benchmark eval,
   incident-response forensics). Non-goals are explicit so the
   standard does not silently expand.
1. **Vocabulary.** §2.1, restated.
2. **Dataset requirements.** Dataset card, versioning, provenance,
   splits, contamination controls, refresh cadence.
3. **Metric requirements.** Metric card, implementation registry,
   confidence intervals, significance testing, metric per-slice
   reporting.
4. **Harness and reproducibility requirements.** Seeded runs,
   environment capture, retrieval-of-record for every reported
   number, replay SLO.
5. **Report schema.** The JSON + Markdown fields every eval report
   must carry. This is the comparability substrate.
6. **Judge and annotator policy.** When human annotators,
   programmatic scorers, or LLM-as-judge are allowed; what each
   requires for conformance. Pointer to exercise-02 for the
   LLM-as-judge policy.
7. **Security and integrity requirements.** Dataset leak controls,
   training-set contamination controls, adversarial-robustness
   expectations where applicable, pointer to OWASP ML Top-10 [1]
   and MITRE ATLAS [2] threat categories that offline eval must
   actively measure.
8. **Go/no-go gate and reporting cadence.** When an eval report is
   required before a model may ship to an online experiment
   (exercise-03 gate), what a failing report triggers.
9. **Governance.** Conformance self-attestation, third-party replay
   audit, exceptions register, amendment process.
10. **Conformance levels.** `L0` / `L1` / `L2` definitions.

### 2.3 Section 0 — Scope and non-goals

**In scope.**

- Offline evaluation artefacts (datasets, metrics, scoring code,
  reports) produced by any ML team in the portfolio for the
  purpose of a training-to-production decision: model-version
  selection, gate into online experiment, gate into user-visible
  deployment.
- Both discriminative (classification, ranking, regression) and
  generative (text, code, summarisation) tasks. Where a Section
  differs by task family, the Section names the branch
  explicitly (Sections 3, 6, and 7 do).
- Both in-house trained models and adopted / fine-tuned foundation
  models. The provenance of model weights does not exempt a team
  from this standard; it only changes which Sections of Section 7
  (integrity) are load-bearing.

**Non-goals.**

- Online A/B experimentation (exercise-03 charter + exercise-04
  consumer contract cover this).
- Pre-training benchmark evaluation of foundation models prior to
  any downstream use (mod-403 covers this; the overlap is Section
  2's dataset-contamination controls, which this standard inherits
  from mod-403 and does not re-derive).
- Incident-response forensics (mod-408 covers this; replay SLO in
  §2.6 is the handshake).
- Prescribing *which metric* a given product optimises for. The
  standard requires the metric card exists and the number is
  reported under the standard — not which metric to pick.

**Audience.** Every ML engineer and data scientist who publishes
an offline eval number that any other team might read. Reviewers:
ML-org Staff engineers, platform team, responsible-AI team.

### 2.4 Section 2 — Dataset requirements

Every eval dataset referenced in an eval report at `L1` or above
must carry a **dataset card**. The card is a Markdown document
version-controlled alongside the dataset; its fields are:

| Field | Required at | Notes |
|---|---|---|
| `dataset_id`, `version` | `L0` | SemVer-compatible; version is immutable once published |
| `description`, `task_family` | `L0` | One paragraph; `task_family` ∈ {classification, ranking, regression, generation, retrieval, agentic} |
| `provenance` | `L1` | Source, collection procedure, consent and licence basis — the MAP function in NIST AI RMF [3] requires this |
| `pii_classification` | `L1` | None / low / medium / high; high-PII datasets require the responsible-AI team's co-sign (Section 9) |
| `splits` | `L1` | Train / val / test / held-out, with row counts and construction procedure (random, stratified, time-split, adversarial, user-cohort) |
| `contamination_controls` | `L1` | How the authors verified no train/test leakage; for foundation-model-era datasets, how they verified the eval set was not in the pre-training corpus (see §2.4 contamination) |
| `known_biases` | `L1` | Known demographic, temporal, distributional skews — authored honestly, not omitted; the NIST AI RMF MEASURE function [3] expects this |
| `refresh_cadence` | `L1` | How often the dataset is regenerated and what the versioning rule is for a refreshed dataset (patch for additions; minor for schema; major for construction-procedure change) |
| `maintainer` | `L0` | Named human or role, with a backup; a dataset without a maintainer is `L0` only |
| `stakeholders` | `L1` | Any team that depends on this dataset's identity being stable (pointer to Section 9 governance) |

**Contamination controls (the critical bit for generative tasks).**
For any eval dataset used to evaluate a foundation model or a
fine-tune thereof, the dataset card must state the controls used
to verify the eval set is not present in the model's pre-training
corpus. Acceptable controls (one of):

- **Canary strings.** The eval set is constructed around canary
  strings generated after the model's training cut-off, with the
  canaries load-bearing for the evaluated content (embedded in
  prompts or expected answers that were authored together with
  the canary, so a correct response is impossible without having
  seen the fresh string). Augmenting a pre-existing benchmark
  with newly generated canaries only certifies the strings
  themselves and does *not* satisfy this control for the
  inherited questions and answers; such a dataset must
  additionally cite one of the other three controls below to
  cover the prior content.
- **Freshness constraint.** The eval set is constructed from data
  published after the model's training cut-off, with the cut-off
  date cited.
- **N-gram overlap check.** Measured n-gram overlap against the
  pre-training corpus (requires provider cooperation; often
  infeasible for closed-weights models — in that case the card
  must say so and rely on freshness or canary).
- **Held-out construction.** The eval set is drawn from a
  distribution the pre-training corpus did not have access to by
  construction (internal data, synthetic data with a known seed).

An eval report that fails to cite its contamination control is
`L0` for generative-task evaluation. Named absence is acceptable
and must be stated.

**Splits and the time-axis rule.** For any task where temporal
drift exists (nearly all of them in a real product), the standard
requires a **time-split holdout** in addition to a random holdout.
Section 3's reporting requires the metric to be reported on
*both*; a model that wins on random split and loses on
time-split is flagged for extra scrutiny at Section 8's go/no-go
gate.

**Dataset registry.** The platform team maintains a dataset
registry (pointer to exercise-04 Section 5's producer commitments).
Datasets referenced in a `L1` or higher report must be registered.
Registration is the handshake that turns a dataset into a stable
identity cross-team.

### 2.5 Section 3 — Metric requirements

Every metric referenced in an eval report at `L1` or above must
carry a **metric card**. The card is a Markdown document
version-controlled in the org's metric registry; its fields are:

| Field | Required at | Notes |
|---|---|---|
| `metric_id`, `version`, `task_family` | `L0` | SemVer; `task_family` controls which failure-mode section applies |
| `definition` | `L0` | Mathematical definition, not an English gloss |
| `implementation_pointer` | `L1` | Canonical implementation (library + version) the harness must use; forbidden to roll your own without exceptions-register entry |
| `expected_range`, `interpretation_guide` | `L1` | What is a *good* value for this metric on this task family; typical gap between SOTA and random baseline; direction (higher-is-better / lower-is-better) |
| `confidence_interval_policy` | `L1` | How CI is computed (bootstrap with N resamples, closed-form, etc.); 95 % two-sided by default |
| `significance_test_policy` | `L1` | How a reported "improvement" is tested for significance; paired bootstrap, permutation test, or named alternative |
| `slice_requirements` | `L1` | Mandatory slices for this metric on this task family (per-cohort for user-facing models, per-label for classifiers, per-prompt-family for generative) |
| `known_failure_modes` | `L1` | Metric-specific pathologies: does this metric reward length? Does it correlate with model confidence rather than correctness? Does it saturate at the ceiling of the dataset? |

**Three rules on metric usage.**

1. **Primary vs secondary vs guardrail.** Every eval report
   declares *one* primary metric (the metric the model-selection
   decision is tied to), 0–3 secondary metrics (additional signal),
   and ≥ 2 guardrail metrics (metrics whose regression blocks
   selection even when primary improves). The exercise-03 review
   charter requires these three categories; publishing a report
   without them is `L0`.
2. **Point estimate without CI is `L0`.** Every reported number
   carries a 95 % CI by default; the metric card can lower this
   where justified (e.g. metrics with closed-form variance). A
   number without a CI is not a result.
3. **Significance claim without a test is `L0`.** The phrases
   *better*, *improvement*, *regression*, *parity* require the
   significance test named in the metric card to have been run,
   with the p-value or posterior probability reported. A naked
   point-estimate comparison is `L0`.

**Slices are mandatory for `L1`.** The MEASURE function of NIST
AI RMF [3] names subgroup fairness evaluation as a required
practice; the metric card's `slice_requirements` row operationalises
this. Minimum slices for `L1`:

- **Protected-class slices** where legally relevant (varies by
  jurisdiction and product); where protected-class attributes are
  not directly collected, named proxies with the responsible-AI
  team's sign-off.
- **High-value-cohort slices** for user-facing products (top N %
  users by value, new vs returning, etc. — product-specific).
- **Task-family slices** for generative models (code vs prose vs
  structured-output, short vs long context, etc.).
- **Time slices** where temporal drift is a known concern.

### 2.6 Section 4 — Harness and reproducibility requirements

The harness is the tooling that turns a (model, dataset, metric)
triple into an eval report. The standard requires:

- **Seeded runs.** Every stochastic step in the harness takes a
  seed; the seed is recorded in the report. Determinism within a
  single run is a `L1` requirement; bitwise reproducibility across
  runs is `L2` (hard to achieve given GPU nondeterminism in CUDA
  / cuDNN / flash-attention kernels, so the `L2` replay bar is
  "within stated CI," not bitwise identical).
- **Environment capture.** Model weights hash, dataset version,
  harness version, library versions (requirements.txt / lock
  file), container image digest, hardware class. Captured in a
  machine-readable block in the report (§2.7).
- **Retrieval of record.** Every number reported is retrievable
  from storage by its `(model_id, dataset_id, metric_id, run_id)`
  tuple. If a reviewer cannot pull the raw per-example scores by
  this tuple, the report is `L0`.
- **Replay SLO.** `L1` reports must be replayable within 30 days
  of publication; `L2` within 180 days. "Replayable" means: a
  reviewer running the published command on the captured
  environment and dataset version reproduces the reported numbers
  within the stated CI. Replay failure is a Section 8 go/no-go
  trigger.

### 2.7 Section 5 — Report schema

Every `L1` eval report carries a machine-readable JSON header
(enumerated below) plus a rendered Markdown body. The JSON header
is the comparability substrate: downstream consumers (dashboards,
the exercise-03 review charter's checklist, the model registry)
read it, not the Markdown.

```json
{
  "report_id": "<ulid>",
  "report_version": "1.0.0",
  "conformance_level": "L1",
  "model": {
    "model_id": "<id>",
    "version": "<semver>",
    "weights_hash": "<sha256>",
    "provenance": "trained | adopted | fine-tuned",
    "base_model": "<id+version if applicable>"
  },
  "dataset": {
    "dataset_id": "<id>",
    "version": "<semver>",
    "split": "test",
    "card_pointer": "<url to dataset card>"
  },
  "metrics": [
    {
      "metric_id": "<id>",
      "version": "<semver>",
      "category": "primary | secondary | guardrail",
      "slice": "overall",
      "value": 0.812,
      "ci_lower": 0.804,
      "ci_upper": 0.820,
      "ci_method": "bootstrap_n=1000_two_sided_95",
      "significance_test": {
        "baseline_run_id": "<id>",
        "test": "paired_bootstrap",
        "p_value": 0.003
      }
    }
  ],
  "slices": [
    { "slice_name": "<...>", "metric_id": "<...>", "value": 0.78, "ci_lower": 0.76, "ci_upper": 0.80 }
  ],
  "harness": {
    "harness_version": "<semver>",
    "container_image_digest": "<sha256>",
    "seed": 42,
    "hardware_class": "<e.g. a100-40gb>",
    "command": "<replayable invocation>"
  },
  "run": {
    "run_id": "<ulid>",
    "started_at": "<iso-8601>",
    "ended_at": "<iso-8601>",
    "cost_usd": 12.40
  },
  "judge": {
    "type": "human | programmatic | llm-as-judge | mixed | none",
    "policy_pointer": "<url to exercise-02 policy if llm-as-judge>"
  },
  "security": {
    "contamination_control": "freshness_post_cutoff | canary | ngram_overlap | held_out_by_construction | not_applicable",
    "adversarial_eval_pointer": "<url if applicable>"
  },
  "signatures": [
    { "role": "author", "name": "<human>", "date": "<iso-8601>" },
    { "role": "reviewer", "name": "<human>", "date": "<iso-8601>" }
  ]
}
```

The rendered Markdown body is the human-facing report; it
summarises the JSON header, explains the setup, discusses slices
and failure modes, and names the recommended decision (go /
no-go / needs review). The JSON is the contract; the Markdown is
the argument.

### 2.8 Section 6 — Judge and annotator policy (pointer)

The standard enumerates *what judges are allowed* per task family;
exercise-02 defines *how LLM-as-judge is instantiated*. The
pointer:

| Task family | Allowed judges | Requires exercise-02 policy? |
|---|---|---|
| Classification | programmatic (label match) | no |
| Ranking | programmatic (nDCG, MRR, etc.); human relevance ratings for subjective relevance | no (programmatic); yes (humans — see Section 6b) |
| Regression | programmatic | no |
| Retrieval | programmatic + human relevance; LLM-as-judge for relevance where human annotation is cost-prohibitive | yes if LLM-as-judge |
| Generation (text) | human preference, programmatic (BLEU/ROUGE/exact-match where defined), LLM-as-judge | yes if LLM-as-judge |
| Generation (code) | execution-based (unit tests, static checks) is preferred; LLM-as-judge for style / explanation quality | yes if LLM-as-judge |
| Agentic | task-completion from execution environment is primary; LLM-as-judge for process-quality is secondary and must be guardrailed | yes if LLM-as-judge |

**Section 6b — human annotator baseline.** Where human annotation
is used, the standard requires: ≥ 3 annotators per item for
subjective labels, inter-annotator agreement reported (Cohen's κ
or Krippendorff's α), demographic characteristics of the annotator
pool reported at the aggregate level, and an audit trail of
annotator training materials. Below the agreement threshold, the
annotations are `L0` and a different measurement approach is
required.

**Section 6c — LLM-as-judge gate.** LLM-as-judge is `L1`-eligible
only if the exercise-02 policy is instantiated. Without the
policy pointer in the JSON header, the report is `L0` for any
metric category where LLM-as-judge is the scorer.

### 2.9 Section 7 — Security and integrity requirements

The standard requires that offline eval reports actively measure
against named threat categories, mapped to OWASP ML Top-10 [1]
and MITRE ATLAS [2]. The minimum `L1` requirements:

| OWASP / ATLAS threat | Required offline eval control | Applies to |
|---|---|---|
| OWASP ML01 Input Manipulation / ATLAS Evade ML Model | Adversarial eval set (named construction procedure) with reported robustness metric where the product has a hostile-input surface | user-facing models |
| OWASP ML02 Data Poisoning / ATLAS Poison Training Data | Dataset provenance in the dataset card; for fine-tunes, pre-training corpus provenance either stated by the base model provider or marked unverified | all training-data-sourced models |
| OWASP ML03 Model Inversion & ML04 Membership Inference | Eval report does not expose raw per-example model outputs where membership inference is a concern; access control on the per-example scores | all models trained on sensitive data |
| OWASP ML06 Output Integrity Attack / ATLAS LLM Prompt Injection | For generative models with tool use or RAG: adversarial prompt-injection eval set, reported injection-resistance metric | generative models with external data or tool use |
| OWASP ML07 Model Theft (distillation) | N/A at offline eval time — a security property, not an eval metric. Named as out-of-scope in the dataset card where relevant | out-of-scope; named explicitly |
| ATLAS Reconnaissance | N/A at offline eval time | out-of-scope |

The point of this table is that an offline eval report can be
`L1` without doing *every* row, but a report must state which
threat categories are applicable to the product and which rows
were measured. Silently omitting prompt-injection evaluation for a
RAG product is a Section 8 go/no-go failure.

### 2.10 Section 8 — Go/no-go gate and reporting cadence

**Gate.** An offline eval report at `L1` or above is required
before:

- A model may enter an online A/B experiment (exercise-03 reads
  this).
- A model may be promoted in the model registry from `staging`
  to `production` for any surface that routes user traffic.
- A model's weights may be re-deployed after a significant
  training-data change, prompt change (for prompt-engineered
  systems), or base-model upgrade.

**Gate verdict.** The Section 7 (success metrics) of the eval
report produces one of three verdicts:

- `go` — primary metric improves significantly; no guardrail
  regresses significantly; slices look clean; security table rows
  that apply are green.
- `needs-review` — one or more of: primary metric improves but a
  guardrail regresses non-significantly; one or more slices
  regress; a `NEGOTIATE` row in the metric card is load-bearing;
  the time-split result diverges from the random-split result.
  Resolution: exercise-03 cross-team experiment review.
- `no-go` — primary metric does not improve significantly, OR a
  guardrail regresses significantly, OR a security row that
  applies is red, OR replay fails.

**Reporting cadence.**

- One `L1` eval report per **model version** deployed to
  production (so: one per re-train, one per prompt change, one
  per base-model upgrade; not one per week).
- A standing `L1` eval report refreshed **monthly** against
  current-production for drift detection; the dataset is the
  time-split holdout refreshed on the same cadence, with the
  dataset-card `refresh_cadence` row updated per cadence.
- `L2` reports (replay-audited) every **12 months** for any model
  that touches a regulated surface (lending, hiring, healthcare,
  moderation, etc.), per NIST AI RMF MANAGE guidance [3] on
  ongoing measurement.

### 2.11 Section 9 — Governance

- **Conformance self-attestation.** The report author signs the
  JSON header's `signatures` block; a second signer (any other
  `L1`-trained ML engineer, not on the author's team) counter-
  signs. The second signer's job is to confirm the dataset card,
  metric card, and harness block are complete — not to re-run
  the eval.
- **Third-party replay audit (`L2`).** For `L2` conformance, an
  independent reviewer from the responsible-AI team or the
  platform team replays the report and produces a replay record.
  Replay records are filed alongside the original report.
- **Exceptions register.** A time-bounded, named-owner exception
  can downgrade a specific requirement for a specific report.
  Exceptions are logged in the exceptions register; the register
  is read-only to teams and reviewed quarterly by the
  responsible-AI team. An exception without an expiry date is not
  valid.
- **Amendment process.** The standard itself is versioned (SemVer);
  amendments are RFC-reviewed by a standing eval-governance
  working group (responsible-AI + platform + one Staff ML
  engineer per adopting team).
- **Non-conformance consequence.** A model deployed under a `L0`
  report is logged as a policy violation in the exceptions
  register, with a named owner and a remediation date. Repeated
  violations by a team trigger exercise-03's charter remediation
  path.

### 2.12 Section 10 — Conformance levels

| Level | Dataset card | Metric card | Harness | Report schema | Security table | Replay |
|---|---|---|---|---|---|---|
| **L0** | required | required | seeded | partial JSON | optional | optional |
| **L1** | required, `L1` fields | required, `L1` fields | `L1` harness fields | full JSON header | applicable rows named and measured | ≤ 30 days |
| **L2** | required, `L2` provenance | required, `L2` CI method | `L1` + replay audit trail | full JSON header + replay record | all applicable rows green or exception-noted | ≤ 180 days + replayed by 3rd party |

`L1` is the standard; `L0` is honest for prototypes and exceptions-
register items; `L2` is for regulated surfaces.

### 2.13 Worked instantiation — three task families at `MidscaleSaaS`

> The organisation profile and model names below are a scaffolded
> example. They are **not** case-study facts — do not cite them in
> a real eval report.

**Model A — fraud classifier.**

- Primary metric: PR-AUC at the operating threshold's
  neighbourhood; metric card version 2.1.0.
- Guardrails: FPR at the operating threshold (regulatory ceiling);
  per-cohort FNR for the top three user cohorts (fraud team's
  cohort definitions).
- Dataset: `fraud_eval_2026Q3` v1.4.0; time-split on
  `transaction_timestamp`; stratified across cohorts.
- Contamination control: time-split (post model-training cut-off);
  model is in-house trained, no foundation-model contamination
  risk.
- Judge: programmatic (label match).
- Security: ML01 (adversarial) — out-of-band adversarial eval
  pending; marked in exceptions register with a Q4 remediation
  date.
- Conformance: `L1` (standing report refreshes monthly; `L2`
  pursued because fraud scoring touches a regulated surface).

**Model B — search ranker.**

- Primary metric: nDCG@10 on a human-rated relevance holdout;
  metric card version 3.0.0.
- Secondary: MRR; click-through proxy (for correlation, not for
  model selection — see metric card §known_failure_modes on
  reward-hacking the proxy).
- Guardrails: per-query-type nDCG for the top five query types;
  freshness (median age of top result) with a lower bound.
- Dataset: `search_relevance_2026Q3` v2.2.0; human-rated with 5
  raters per query, Krippendorff's α = 0.72; random holdout plus
  time-split holdout.
- Judge: human (ratings) plus programmatic (nDCG computation from
  ratings); exercise-02 policy not triggered because no LLM-
  as-judge in this report.
- Security: not applicable rows named; ML01 applicable (hostile
  queries) — adversarial query set construction procedure named
  in dataset card.
- Conformance: `L1`.

**Model C — support-triage generative assistant.**

- Primary metric: task completion rate (end-to-end, measured by
  execution against a set of 300 scripted support scenarios);
  metric card version 1.2.0.
- Secondary: response-quality via LLM-as-judge (exercise-02 policy
  version 1.0.0 instantiated); human preference pairs (sampled
  slice only, due to cost).
- Guardrails: safety-policy violation rate (OWASP ML06 + ATLAS
  LLM Prompt Injection); hallucination rate on a factuality
  holdout; refusal rate on benign requests.
- Dataset: `support_eval_2026Q3` v1.0.0 (new); canary strings
  generated on dataset publication day; freshness from internal
  tickets opened post the base-model's stated cut-off.
- Judge: LLM-as-judge for response quality (exercise-02 policy
  v1.0.0); execution-based for task completion; human preference
  pairs on a 10 % sample.
- Security: ML06 + ATLAS LLM Prompt Injection — an injection
  holdout of 150 scripted injection scenarios; reported
  injection-resistance metric with CI.
- Conformance: `L1`; `L2` not pursued because support triage is
  not a regulated surface at `MidscaleSaaS`.

The three worked instantiations above visibly exercise different
Sections of the standard — Model A hits dataset-provenance and
regulated-surface governance; Model B hits human-annotator
agreement and slice reporting; Model C hits contamination
control, LLM-as-judge policy, and ATLAS LLM prompt injection.
That is the test of the standard: one document, three task
families, no re-derivation.

---

## Implementation

The reference artefact is a **ten-section org-wide offline eval
harness standard**, not code. The step-by-step execution for a
learner is:

1. Pin the vocabulary and the three conformance levels (§2.1) at
   the top of the standard so reviewers do not re-litigate `L0` /
   `L1` / `L2` definitions.
2. Write Section 0 (§2.3) with scope and at least three named
   non-goals; cite the mod-403 pre-training boundary and the
   mod-408 incident-response boundary explicitly so the standard
   does not silently expand.
3. Fill Section 2 (§2.4) — dataset card rows per §2.4's table,
   contamination-controls row mandatory for generative tasks, and
   the random-plus-time-split rule for any temporally drifting
   task family.
4. Fill Section 3 (§2.5) — metric card rows, the primary /
   secondary / guardrail three-category rule, confidence-interval
   and significance-test policies, and the mandatory slice
   requirements per task family.
5. Fill Section 4 (§2.6) — seeded runs, environment capture,
   retrieval-of-record, and the replay SLO per level (30 days at
   `L1`, 180 days at `L2`).
6. Fill Section 5 (§2.7) — the JSON header is the comparability
   substrate; reproduce the schema verbatim and bind it to the
   rendered Markdown body as the argument-layer around the JSON
   contract.
7. Fill Section 6 (§2.8) — allowed judges per task family with
   the exercise-02 pointer for any LLM-as-judge usage and the
   human-annotator baseline (§2.8 Section 6b).
8. Fill Section 7 (§2.9) — the OWASP ML Top-10 [1] and MITRE
   ATLAS [2] threat table; applicable rows measured, inapplicable
   rows named explicitly as out-of-scope.
9. Fill Section 8 (§2.10) — the `go` / `needs-review` / `no-go`
   verdicts with explicit conditions and the reporting cadence
   per surface.
10. Fill Section 9 (§2.11) — governance roles, the exceptions
    register with mandatory expiry dates, the SemVer amendment
    process, and the non-conformance consequence.
11. Fill Section 10 (§2.12) — the conformance-level table that
    enumerates the `L0` / `L1` / `L2` requirements per Section.
12. Append the §2.13 worked instantiation covering at least three
    task families (one discriminative, one ranking or retrieval,
    one generative) to prove the standard is shaped by the real
    workload mix, not one favoured task.
13. Validate against §3 and score against §4 before circulating;
    cross-reference exercises 02 / 03 / 04 to confirm the Section
    6 / Section 8 / Section 5 handshakes land cleanly.

The output artefact is a Markdown standard document (eight to
twelve pages) with the JSON schema and the conformance-level
table inline. No runtime code is produced by this exercise; the
harness tooling the standard governs is the platform team's
deliverable (exercise-04).

---

## 3. Validation steps

A finished org-scope eval-harness standard passes all of these
checks before publication:

- [ ] Section 0 names scope and at least three non-goals.
- [ ] Vocabulary pins conformance levels `L0` / `L1` / `L2` at the
      top.
- [ ] Dataset card has at least the nine rows from §2.4; the
      contamination-controls row is mandatory.
- [ ] Metric card has at least the eight rows from §2.5; the
      slice-requirements row is mandatory.
- [ ] Report JSON schema covers model / dataset / metrics /
      slices / harness / run / judge / security / signatures.
- [ ] Judge policy enumerates allowed judges per task family and
      has a pointer to exercise-02 for any LLM-as-judge use.
- [ ] Security table maps to OWASP ML Top-10 [1] and MITRE ATLAS
      [2] threat categories with a row per applicable threat.
- [ ] Section 8 go/no-go gate specifies `go` / `needs-review` /
      `no-go` verdicts with explicit conditions.
- [ ] Section 9 governance names an exceptions register with
      mandatory expiry dates on exceptions.
- [ ] Section 10 conformance table enumerates `L0` / `L1` / `L2`
      requirements per Section.
- [ ] At least one worked instantiation per task family (one
      discriminative, one ranking or retrieval, one generative)
      lives in an appendix.
- [ ] Every `NEGOTIATE` is listed in a NEGOTIATE register with a
      named owner and resolution date.

**Reviewer check — ask the author three cold questions:**

- *"Point at a published report in the org today — would it be
  `L0`, `L1`, or `L2` under this standard, and why?"* (Tests
  that the standard is operationalisable against today's state.)
- *"If a team wants to skip the time-split holdout because their
  task has no temporal drift, what do they do?"* (Tests that the
  exceptions register has teeth — the answer should be: file an
  exception with a named owner and an expiry.)
- *"What breaks if a dataset's `pii_classification` moves from
  low to high?"* (Tests that the governance Section has explicit
  co-sign flows, not just a label.)

If any question requires the author to re-derive from first
principles, the standard is under-specified somewhere.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing standard is ≥ 2 on every row
and ≥ 18 total out of 27.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 3 non-goals | plus pointer to mod-403 / mod-408 / exercise-03 / exercise-04 for the hand-offs |
| **Vocabulary and conformance levels** | not pinned | pinned, no levels | pinned, `L0` / `L1` / `L2` defined | plus named amendment process |
| **Dataset requirements** | partial card | ≥ 7 of 9 rows | all 9 rows including contamination | plus explicit split-and-time-axis rule |
| **Metric requirements** | partial card | ≥ 6 of 8 rows | all 8 rows plus primary/secondary/guardrail rule | plus slice requirements per task family |
| **Harness and reproducibility** | seeds only | seeds + env capture | seeds + env + retrieval-of-record | plus named replay SLO per level |
| **Report schema** | prose only | partial JSON | full JSON header | plus a rendered Markdown template |
| **Judge policy** | absent | allowed-judges table only | table + exercise-02 pointer + annotator agreement rule | plus per-task-family failure modes named |
| **Security and integrity** | absent | one threat category | OWASP ML Top-10 [1] mapped per applicable threat | plus MITRE ATLAS [2] cross-reference per applicable TTP |
| **Governance** | roles only | roles + exceptions register | roles + register + amendment process + non-conformance consequence | plus a quarterly review cadence with a named chair |

Reviewer heuristics — reject on sight if:

- The standard does not define what `L1` means.
- The contamination-controls row is missing from the dataset
  card requirements (the single most common gap for generative
  tasks).
- The report is Markdown-only with no machine-readable JSON
  header (the comparability substrate is missing).
- "LLM-as-judge is allowed" without a pointer to a policy
  (exercise-02) and without a `L0` / `L1` gating rule.
- The exceptions register has no mandatory expiry (exceptions
  become permanent silently).
- The go/no-go gate does not name guardrail regression as a
  blocking condition (primary-only gating is reward-hackable).

---

## 5. Common mistakes

- **Markdown-only reports.** Humans can read them; comparators
  cannot. Fix: machine-readable JSON header is mandatory at `L1`;
  the Markdown body is the argument around the JSON.
- **Metric card absent; metric implemented per-team.** Two teams
  report "F1" and mean different F1s. Fix: canonical metric
  registry with implementation pointer; roll-your-own requires
  exception-register entry.
- **No confidence intervals on reported numbers.** Point
  estimates look definitive; CI reveals they often are not. Fix:
  CI mandatory at `L1`; method named in the metric card.
- **Significance claim without a test.** "Our v4 is better than
  v3" with no p-value or posterior. Fix: significance test method
  named in the metric card; test result reported in the eval
  report.
- **Random holdout only on temporally drifting tasks.** The model
  wins on random, loses on time-split, ships anyway, regresses in
  production. Fix: time-split holdout mandatory where temporal
  drift exists; both reported.
- **Contamination control silent for generative tasks.** The
  model was pre-trained on the eval set; nobody checked. Fix:
  contamination-controls row mandatory; named absence is
  acceptable, silent absence is `L0`.
- **"LLM-as-judge" without a policy.** The judge model drifts;
  the judge model has a known family bias; nobody validates
  against humans. Fix: exercise-02 policy is a prerequisite; the
  policy pointer is a required JSON field.
- **Slice reporting optional.** Aggregate numbers hide subgroup
  regressions. Fix: slices required at `L1`; subgroup slice list
  in the metric card.
- **Security section absent because "we're not a security
  product".** Prompt injection, data poisoning, and output
  integrity are offline-eval-measurable quality concerns, not
  just security concerns. Fix: OWASP ML Top-10 [1] + MITRE
  ATLAS [2] table with applicable rows named and measured.
- **Exceptions register permanent by default.** An exception
  gets filed, no expiry, becomes the new standard. Fix: expiry
  date is a mandatory exceptions-register field; quarterly review
  by the responsible-AI team.
- **No go/no-go gate.** Teams publish reports but nothing in the
  release flow reads them. Fix: Section 8 wires the report into
  the model-registry promotion and the exercise-03 online-
  experiment gate.
- **Replay SLO absent.** 60 days later nobody can reproduce the
  number. Fix: 30 days at `L1`, 180 days at `L2`; replay failure
  is a go/no-go trigger.
- **Pricing or performance claims inside the standard.** The
  standard does not price BigQuery, does not rank judges by
  preference, does not pick annotator vendors. Fix: implementation
  pointers to the platform team's offerings (exercise-04); the
  standard is shape, not vendor choice.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official project.
  Used in §2.9 (Section 7) to enumerate the threat categories
  that an offline eval report must actively measure where
  applicable. <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — the Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Used in §2.9 (Section 7) as
  the TTP vocabulary (Evade ML Model, Poison Training Data, LLM
  Prompt Injection, etc.) that cross-references OWASP's threat
  categories into named adversary behaviours.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) — official
  standard. The MAP function supplies the dataset-provenance
  and context-mapping requirements in §2.4; the MEASURE function
  supplies the slice-reporting, significance-testing, and
  ongoing-measurement requirements in §§2.5 and 2.10; the
  MANAGE function supplies the replay-audit cadence for `L2` in
  §2.10. <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: exercise-02 (LLM-as-judge org policy) — the Section 6
  pointer in this standard assumes exercise-02's policy is the
  instantiation for any `L1` report using LLM-as-judge.
- Related: exercise-03 (cross-team experiment review charter) —
  the Section 8 go/no-go gate is the handshake: the charter
  reads this standard's eval report as pre-launch evidence.
- Related: exercise-04 (experimentation-platform consumer
  contract) — this standard specifies *what* the dataset
  registry, metric registry, and replay tooling must do;
  exercise-04 binds the platform team to providing them.
- Related: mod-403 (foundation-model training programs) — the
  pre-training-contamination controls referenced in §2.4 are
  inherited from mod-403's handling of pre-training corpora; the
  non-goals list in §2.3 names the boundary.
- Related: mod-408 (portfolio reliability and incident command)
  — the retrieval-of-record and replay SLO in §2.6 are the
  handshake for incident forensics.
- Learning file:
  `lessons/mod-406-cross-team-eval-and-experimentation/exercises/exercise-01-org-scope-eval-harness-standard.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
