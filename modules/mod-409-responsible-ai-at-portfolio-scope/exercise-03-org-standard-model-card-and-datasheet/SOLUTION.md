# Exercise 03 — Org-Standard Model Card and Datasheet-for-Datasets (Solution)

Reference solution for
`lessons/mod-409-responsible-ai-at-portfolio-scope/exercises/exercise-03-org-standard-model-card-and-datasheet.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio-wide pair
of document standards** — one **Model Card** standard (the per-
model artefact a workload owner writes before launch and
re-attests on major release) and one **Datasheet-for-Datasets**
standard (the per-corpus artefact the owner of a training /
evaluation / production-feature dataset writes before the
dataset enters any production workload). The two standards are
deliberately paired: a conformant Model Card points at the
Datasheets for every dataset it depends on, and a conformant
Datasheet lists the Model Cards that consume it. Together they
form the portfolio's primary **transparency and accountability
substrate** — the artefacts that the Responsible-AI function,
the pre-launch gate (exercise-04), legal / compliance
(exercise-02), and auditors read to see how a model and its
training data were built, what they are intended for, how they
have been evaluated, and what risks attach.

The reference answer does three things:

- Fixes a **Model Card template** derived from the Mitchell et
  al. 2019 "Model Cards for Model Reporting" convention [1],
  extended with portfolio-specific sections covering the EU
  AI Act [5] Annex IV [5] technical-documentation crosswalk, a
  NIST AI RMF [4] trust-characteristic matrix, and explicit
  links to the mod-406 eval harness, the mod-408 SLO catalogue,
  the mod-409 risk register (exercise-01), and the EU AI Act
  classification ledger (exercise-02).
- Fixes a **Datasheet-for-Datasets template** derived from the
  Gebru et al. 2021 "Datasheets for Datasets" convention [2],
  extended with portfolio-specific sections covering consent
  scope (for user-generated data), PII-handling evidence, EU
  AI Act [5] Art. 10 data-governance crosswalk, and the
  dataset's upstream / downstream dependency graph.
- Walks a **worked instantiation** of the paired artefacts on
  the `MidscaleSaaS` scaffold the mod-405 / mod-406 / mod-407 /
  mod-408 / mod-409 exercise-01 reference solutions use —
  specifically a Model Card for `fraud-scorer v4` and a
  Datasheet for its primary training corpus — plus a `L0 /
  L1 / L2` conformance ladder, a review cadence, and a
  reviewer rubric.

> The pair's success criterion is boring. If a staff-level
> reader unaffiliated with the model or the dataset can read
> the Card and the Datasheet six months after publication, see
> who built them and when, understand what the model is
> intended for and what populations it has been evaluated on,
> and judge whether the data provenance supports the intended
> deployment without re-interviewing the author, the standards
> work. If the pre-launch gate (exercise-04) reviewer can read
> the Card and verify the required artefacts exist (SLOs, eval
> reports, risk register entries, datasheets) without a bespoke
> walkthrough, the standards work.

This solution is bound to the paired exercises in this module:

- Exercise-01's risk register — the Model Card's "risks"
  section cites register entries by ID; the Datasheet's
  "composition / collection / preprocessing" sections feed
  category-3 (`privacy-and-data-protection`) and category-9
  (`third-party-and-supply-chain`) register entries.
- Exercise-02's EU AI Act classification ledger — the Model
  Card's header carries the classification; the Model Card
  body includes an EU AI Act Annex IV [5] crosswalk appendix
  for high-risk workloads; the Datasheet's "collection /
  consent" section is the primary engineering evidence for
  Art. 10 [5] data governance.
- Exercise-04's pre-launch review gate charter — the Card and
  the Datasheet are prerequisite artefacts; the gate's
  approval is conditioned on both being at `L1` or higher.

---

## 2. Worked answer — the two standards

### 2.1 Vocabulary (pin at the top of both standards)

- **Model Card.** A structured, versioned document describing
  a trained model — its purpose, inputs, outputs, training data,
  evaluation results, intended use, out-of-scope use, and
  known risks — authored by the model's owning team and
  reviewed by at least one cross-team reviewer. Per Mitchell et
  al. 2019 [1], extended with portfolio obligations.
- **Datasheet.** A structured, versioned document describing a
  dataset — its motivation, composition, collection process,
  preprocessing, uses, distribution, and maintenance —
  authored by the dataset's owning team. Per Gebru et al. 2021
  [2], extended with portfolio obligations.
- **Model Card version.** A SemVer-shaped identifier
  (`major.minor.patch`). Major bumps on a change to intended
  use, training data generation, model architecture, or
  reported performance of material magnitude. Minor bumps on
  a new eval slice or a new risk entry. Patch bumps on typos /
  clarifications.
- **Dataset version.** A SemVer-shaped identifier for the
  corpus. Major bumps on a change to collection process, consent
  scope, or population. Minor bumps on a cleaning-pipeline or
  label-schema change. Patch bumps on content additions that
  do not alter composition statistics materially.
- **Intended use.** The specific user-facing or system-facing
  purpose the model is designed and evaluated for. Expressed as
  a bounded statement; "fraud scoring for transactional
  payments at `MidscaleSaaS` online-scoring surface in the
  us-east-1 and eu-west-1 regions" is intended use; "fraud
  scoring" is not.
- **Out-of-scope use.** Named uses the model is **not**
  designed for and should not be deployed into without a
  separate evaluation and a separate Card. Required field
  per Mitchell et al. 2019 [1] §4.2.
- **Consent scope** (Datasheet). The user consent or legal
  basis under which the data were collected and under which
  they may be used for training, evaluation, or production
  features. Required for any dataset containing data from
  natural persons.
- **Provenance.** The documented chain from source to current
  state — original source (first-party collection, vendor
  purchase, open-source corpus), licensing, pre-processing
  steps, and any transformations that affect downstream rights
  (removal, de-identification, synthetic augmentation).
- **NEGOTIATE.** A field the author wants in a Card or
  Datasheet but has not yet socialised with the Responsible-
  AI function, legal / compliance, or the pre-launch gate
  committee. Legitimate in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- Every model surfaced in production or used for production-
  feature generation has a Model Card. Research-stage models
  have a Card at the `L0` level that upgrades to `L1` on
  release-readiness.
- Every dataset used for training, validation, testing, or
  production feature generation has a Datasheet. First-party,
  vendor, open-source, and synthetic datasets are all in
  scope.
- Both standards cover discriminative and generative models;
  generative models have additional required sections (safety
  evaluation, training-data provenance for copyright, policy-
  evaluation judge).

**Non-goals.**

- Marketing collateral. The Card is a factual engineering
  artefact; product-marketing claims live elsewhere and must
  not be substituted for the Card.
- Legal determinations. The Card and the Datasheet carry
  evidence for legal / compliance review; they do not make
  determinations (exercise-02 does that).
- Full research reports. The Card and the Datasheet summarise
  and point at evidence; detailed experiments live in the
  mod-406 eval reports and in research repositories.
- Operational runbooks. The Card points at SLOs (mod-408
  exercise-01) and the postmortem template (mod-408
  exercise-04); the Card is not itself the runbook.

### 2.3 Model Card template (required sections)

Derived from Mitchell et al. 2019 [1], with portfolio
extensions. A conformant Model Card has all of the following
sections in order. Missing sections are a §2.8 conformance
violation.

**Section A — Header.**

```yaml
model_card_id: <ulid>
model_name: <string>                   # e.g. "fraud-scorer"
model_version: <string>                # SemVer; e.g. "v4.2.0"
model_card_version: <string>           # SemVer for the Card itself
status: draft | review | published | superseded
authors: [<role + person>]             # named humans, not teams
approvers:
  model_owner: <role + person>
  cross_team_reviewer: <role + person>
  responsible_ai_signoff: <role + person | n/a>
  legal_signoff: <role + person | n/a>  # required for EU-AI-Act high-risk
dates:
  created: <iso-8601>
  last_reviewed: <iso-8601>
  next_review: <iso-8601>
eu_ai_act_classification: prohibited | high-risk | limited-risk | minimal-risk | out-of-scope
eu_ai_act_classification_ref: <classification_id from exercise-02>
gpai_axis: not-gpai | gpai | gpai-with-systemic-risk
nist_ai_rmf_trust_characteristics: [<characteristic>]  # per §2.5
conformance_level: L0 | L1 | L2
```

**Section B — Model details** (Mitchell et al. 2019 [1] §4.1).

- Owning team and on-call rotation.
- Model type (classifier / regressor / ranker / generative /
  embedding / etc.).
- Architecture summary (family, parameter count order of
  magnitude; precise architecture may be pointed at a
  research doc).
- Training compute order of magnitude (FLOPs) — required
  because it determines Art. 51 [5] GPAI-systemic-risk
  classification in exercise-02.
- Model date (first-production date and this-version's date).
- Licenses and dependencies.
- Pointers to source control, build artefact, and model
  registry entry.

**Section C — Intended use** (Mitchell et al. 2019 [1] §4.2).

- Primary intended use — bounded statement (see §2.1).
- Primary intended users — named user population, surface, and
  region.
- Out-of-scope use — named uses the model is not designed for
  (e.g. "fraud-scorer v4 is **not** intended for credit-worthiness
  evaluation of natural persons under EU AI Act Annex III
  point 5(b) [5]").
- Deployer-side reuse policy — if other teams want to deploy
  this model elsewhere, named conditions and a required
  separate Card.

**Section D — Factors** (Mitchell et al. 2019 [1] §4.3).

- Relevant factors — demographic / geographic / device /
  environmental factors the model's performance may depend on.
- Evaluation factors — which factors have been evaluated and
  why. If a relevant factor has not been evaluated, a stated
  reason and a target date.

**Section E — Metrics** (Mitchell et al. 2019 [1] §4.4).

- Model performance measures — the metrics reported, with
  definitions.
- Decision thresholds — if the model's output is thresholded
  for action, the chosen thresholds and their rationale.
- Variation approaches — approaches to measure uncertainty (CI,
  bootstrap, holdout variance).
- Pointer to the mod-406 exercise-01 conformant eval report
  (`L1` or `L2`).

**Section F — Evaluation data** (Mitchell et al. 2019 [1]
§4.5).

- Datasets — named with Datasheet IDs (§2.4).
- Motivation — why this evaluation data.
- Preprocessing — pointer to the Datasheet's
  preprocessing section.

**Section G — Training data** (Mitchell et al. 2019 [1] §4.6).

- Named Datasheet IDs for every corpus used in training.
- Weighting / mixing if more than one corpus.
- Deduplication, filtering, and contamination-check evidence —
  pointer to the eval-vs-training contamination check.

**Section H — Quantitative analyses** (Mitchell et al. 2019
[1] §4.7).

- Unitary results — overall metrics.
- Intersectional results — per-factor and per-slice metrics;
  this is where fairness-slice evaluation lives.
- Pointer to mod-406 eval report sections; the Card
  summarises, it does not duplicate.

**Section I — Ethical considerations** (Mitchell et al. 2019
[1] §4.8).

- Sensitive data — enumeration of whether sensitive-attribute
  data was used in training; consent evidence pointer.
- Human life / safety impact — enumeration of any safety-
  impact use.
- Mitigations — pointer to risk register entries (exercise-01)
  and their residual-grade rationales.
- Risks and harms — enumeration of known risks with register
  IDs.
- Uses out of scope — reiterated from Section C with explicit
  harm rationale.

**Section J — Caveats and recommendations** (Mitchell et al.
2019 [1] §4.9).

- Known limitations.
- Open research questions.
- Recommendations for safe use.

**Section K — Portfolio extensions.**

- K.1 — EU AI Act Annex IV [5] crosswalk (required for high-
  risk classification). A table mapping each Annex IV [5]
  element (intended purpose; provider description; design
  specifications; training methodologies; data requirements;
  oversight measures; accuracy / robustness / cybersecurity
  measures; post-market monitoring plan) to a section of this
  Card or a pointed-at artefact.
- K.2 — NIST AI RMF [4] trust-characteristic matrix. A 7-row
  table (one per trust characteristic) × 3 columns (status /
  evidence pointer / residual-risk register ID).
- K.3 — SLO pointers. The SLO instance IDs from mod-408
  exercise-01 (`availability`, `latency`, `quality`,
  `calibration`, `drift`, `safety`, `dependency-health`,
  `freshness`, `cost-per-successful-request`) that the model
  is governed by.
- K.4 — Incident history. Link to postmortems (mod-408
  exercise-04) involving this model version. A new version's
  Card inherits the incident history of the superseded
  version with an inheritance pointer.
- K.5 — Change log. SemVer-ordered; each entry names the
  change, the author, the date, and whether the change
  triggered a cross-team re-review.

**Rule.** Sections B–J are required for every Card. Section K
subsections K.1 is required for EU-AI-Act high-risk; K.2 is
required for every production model; K.3 is required for every
production model; K.4 and K.5 are required for every model
that has existed at least 90 days.

### 2.4 Datasheet-for-Datasets template (required sections)

Derived from Gebru et al. 2021 [2], with portfolio extensions.
A conformant Datasheet has all of the following sections, each
answering the specific questions enumerated by Gebru et al.
2021 [2]; §2.4 names the section plus portfolio-specific
required fields.

**Section A — Header.**

```yaml
datasheet_id: <ulid>
dataset_name: <string>
dataset_version: <string>              # SemVer
datasheet_version: <string>
status: draft | review | published | superseded
authors: [<role + person>]
approvers:
  dataset_owner: <role + person>
  cross_team_reviewer: <role + person>
  responsible_ai_signoff: <role + person | n/a>
  legal_signoff: <role + person | n/a>  # required for any dataset carrying natural-person data
dates:
  created: <iso-8601>
  last_reviewed: <iso-8601>
  next_review: <iso-8601>
used_by_models: [<model_card_id>]      # cross-reference
natural_person_data: true | false
consent_scope: <string>                # named consent / legal basis; n/a if no natural-person data
eu_ai_act_art_10_binding: true | false # true when used by a high-risk workload
pii_handling_status: scanned-and-clean | scanned-with-findings-remediated | not-applicable
conformance_level: L0 | L1 | L2
```

**Section B — Motivation** (Gebru et al. 2021 [2] §3.1).

- For what purpose was the dataset created?
- Who created the dataset (owning team) and on behalf of
  which entity (portfolio / research / vendor)?
- Who funded the creation of the dataset?

**Section C — Composition** (Gebru et al. 2021 [2] §3.2).

- What do instances represent?
- How many instances?
- Does the dataset contain all possible instances or a sample?
- What data does each instance consist of?
- Is there a label or target associated with each instance?
- Is any information missing from individual instances?
- Are relationships between individual instances made explicit?
- Are there recommended data splits?
- Are there any errors / sources of noise / redundancies?
- Is the dataset self-contained, or does it rely on external
  resources?
- Does the dataset contain data that might be considered
  confidential / sensitive?
- Does the dataset contain data that, if viewed directly, might
  be offensive / threatening?
- Does the dataset relate to people? If yes: does it identify
  subpopulations? Is it possible to identify individuals? Does
  it contain data that might be considered sensitive?

**Section D — Collection process** (Gebru et al. 2021 [2] §3.3).

- How was the data associated with each instance acquired?
- What mechanisms or procedures were used to collect the data?
- If the dataset is a sample, what was the sampling strategy?
- Who was involved in the data collection process?
- Over what timeframe was the data collected?
- Were any ethical review processes conducted?
- Were individuals notified about the data collection?
- Did individuals consent to the collection / use?
- Was a Data Protection Impact Assessment (DPIA) conducted
  where required?

**Section E — Preprocessing / cleaning / labeling** (Gebru et
al. 2021 [2] §3.4).

- Was any preprocessing / cleaning / labeling of the data done?
- Was the "raw" data saved in addition to the processed data?
- Is the software that was used to preprocess / clean / label
  the data available?

**Section F — Uses** (Gebru et al. 2021 [2] §3.5).

- Has the dataset been used for any tasks already? (List
  model-card IDs.)
- Is there a repository that links to papers / systems that
  use the dataset?
- What (other) tasks could the dataset be used for?
- Is there anything about the composition of the dataset or
  the way it was collected that might impact future uses?
- Are there tasks for which the dataset should not be used?

**Section G — Distribution** (Gebru et al. 2021 [2] §3.6).

- Will the dataset be distributed outside the organization?
- How will the dataset be distributed?
- When will the dataset be distributed?
- Will the dataset be under copyright or other IP license?
- Have any third parties imposed IP-based or other restrictions?
- Do any export controls or regulatory restrictions apply?

**Section H — Maintenance** (Gebru et al. 2021 [2] §3.7).

- Who will maintain the dataset?
- How can the owner be contacted?
- Is there an erratum?
- Will the dataset be updated? On what schedule?
- Will older versions of the dataset continue to be supported?
- If others want to extend / augment / contribute, is there
  a mechanism?

**Section I — Portfolio extensions.**

- I.1 — Consent / legal basis evidence. For datasets carrying
  natural-person data, a pointer to the consent flow, the
  legal basis (contract, consent, legitimate interest, legal
  obligation), and the data-subject rights handling process.
  Required for EU AI Act Art. 10 [5] compliance on high-risk
  usage.
- I.2 — PII scan evidence. Named PII scanner (regex +
  classifier) run on the dataset with the result (clean / N
  findings remediated). Required for every dataset that may
  contain user-generated content.
- I.3 — Provenance chain. For each component of the dataset
  (if combined), source / license / modification history.
- I.4 — Vendor terms (for vendor datasets). Contract summary,
  termination clauses, usage restrictions.
- I.5 — Risk register links. Register entries whose scope
  touches this dataset (exercise-01 category-3 and category-9
  entries typically).

**Rule.** Sections B–H are required for every Datasheet.
Section I subsections I.1 and I.2 are required for every
dataset containing natural-person or user-generated data; I.3
is required for every composite dataset; I.4 is required for
every vendor dataset; I.5 is required for every dataset
consumed by a non-minimal-risk workload.

### 2.5 NIST AI RMF trust-characteristic matrix (Card Section K.2)

The Model Card's K.2 is a 7-row table, one row per NIST AI
RMF [4] trust characteristic. Each row carries:

- **Status** — `strong` / `adequate` / `in-progress` / `n/a`.
- **Evidence pointer** — named SLO ID, named eval-report ID,
  named policy document, named model-card section.
- **Residual-risk register ID** — if status is not `strong`,
  which exercise-01 risk register entry bounds the residual.

| Trust characteristic [4] | Typical evidence sources |
|---|---|
| valid-and-reliable | mod-406 eval report; `quality` / `calibration` SLOs |
| safe | `safety` SLO; policy evaluator; red-team drill |
| secure-and-resilient | OWASP ML [3] / MITRE ATLAS [6] threat-controls register; incident history |
| accountable-and-transparent | this Card itself; ownership chain; change log |
| explainable-and-interpretable | feature-importance report; prediction-explanation surface |
| privacy-enhanced | Datasheet I.1, I.2; PII scan evidence |
| fair-with-harmful-bias-managed | slice-wise eval; fairness risk register entry |

### 2.6 Review cadence and governance

- **Default re-review cadence.** Published Cards: at every
  major model-version bump, and semi-annually otherwise.
  Published Datasheets: at every major dataset-version bump
  and annually otherwise. High-risk Cards (per exercise-02):
  quarterly re-attestation.
- **Triggered re-review.** Any of: an incident postmortem
  (mod-408 exercise-04) referencing the model / dataset; a
  tier change in exercise-02; a new risk register entry
  (exercise-01) covering the model / dataset; a vendor
  change for a dataset with vendor provenance; a consent-
  scope change; a Commission / AI-Office template revision
  for the EU AI Act Annex IV [5] crosswalk.
- **Cross-team reviewer.** Required for every Card and every
  Datasheet. The reviewer is a Staff-level engineer not on
  the owning team; the reviewer's job is to verify the Card /
  Datasheet reads correctly to a reader who does not know the
  work, not to re-design the system.
- **Responsible-AI signoff.** Required for any Card or
  Datasheet whose associated workload or data falls in a
  category 1–4 risk entry at residual Band R2 or R1 (exercise-
  01 §2.6), or whose EU AI Act classification (exercise-02)
  is high-risk.
- **Legal signoff.** Required for any Datasheet with natural-
  person data (always); required for any Card whose EU AI Act
  classification is high-risk.

### 2.7 Transparency publication policy

Portfolio choice points for external publication of Cards /
Datasheets:

- **Internal-only (default).** Published to the internal portal;
  all authors, reviewers, and stakeholders can read. No external
  distribution.
- **Partner / customer excerpt.** For contracted-customer or
  partner surface, named sections (B intended use, K.1 Annex
  IV [5] crosswalk summary, SLO summary from K.3) may be
  published as an excerpt under a transparency agreement.
- **Public.** For published / open-sourced models and public-
  benefit datasets, the full Card / Datasheet may be published
  with sensitive sub-sections (I.4 vendor terms, full training
  data pointers) redacted if appropriate.

**Rule.** Any Card or Datasheet associated with an EU AI Act
Art. 50 [5] transparency obligation (interactive AI, generated
content) must publish the relevant Card excerpt (at least the
intended-use and the content-disclosure sections) at the user-
facing surface or via the in-product information flow.

### 2.8 Conformance levels

| Level | Model Card | Datasheet | Review |
|---|---|---|---|
| **L0** | Sections A–B present; others missing or stub | Sections A–B present; others missing or stub | author only |
| **L1** | All sections A–J present and substantive; K.2 (NIST matrix) + K.3 (SLO pointers) present | All sections A–H present and substantive; I.1 and I.2 present if applicable | cross-team reviewer signed |
| **L2** | `L1` plus K.1 Annex IV [5] crosswalk (for high-risk) + K.4 incident history + K.5 change log; Responsible-AI and legal signoff where applicable | `L1` plus I.3 provenance chain + I.4 vendor terms + I.5 risk-register links; Responsible-AI and legal signoff where applicable | `L1` plus Responsible-AI function review in last quarter |

`L1` is the standard for all production Cards and Datasheets.
`L0` is honest for draft / new-launch / research-stage. `L2` is
required for every EU-AI-Act high-risk workload before the
pre-launch gate (exercise-04) can approve.

### 2.9 Worked instantiation — `fraud-scorer v4` Model Card

> The organisation profile, team names, and values below are
> **scaffolded illustrative values** for pedagogical use. They
> are **not** actual model metrics or legal determinations; do
> not cite them as such.

**Header (Section A).**

- `model_card_id`: `01HY00FRAUDCARD`
- `model_name`: `fraud-scorer`
- `model_version`: `v4.2.0`
- `model_card_version`: `2.3.1`
- `status`: `published`
- `authors`: Staff ML engineer (fraud team), named ML engineer
  (fraud team)
- `approvers`: model owner (fraud team lead); cross-team
  reviewer (`platform-eval` staff engineer); Responsible-AI
  function signoff; legal signoff pending for EU-region
  launch.
- `eu_ai_act_classification`: `high-risk` (pending legal
  signoff; see C-001 in exercise-02).
- `nist_ai_rmf_trust_characteristics`: `valid-and-reliable`,
  `fair-with-harmful-bias-managed`, `accountable-and-
  transparent`.
- `conformance_level`: `L2` (target).

**Model details (Section B).**

- Owning team: `fraud`; on-call rotation: `fraud-oncall`.
- Model type: binary classifier producing calibrated fraud
  probability.
- Architecture: gradient-boosted decision tree ensemble
  (~1e3 trees, ~1e4 parameter order of magnitude).
- Training compute: ~1e15 FLOPs (well below GPAI threshold).
- Model date: first-production `2024-03-15`; v4.2.0
  `2026-11-20`.
- Pointers: source control `repo/fraud-scorer @v4.2.0`;
  model-registry entry `models/fraud-scorer/v4.2.0`.

**Intended use (Section C).**

- Primary intended use: produce a calibrated fraud probability
  on a transactional-payment event at `MidscaleSaaS` online-
  scoring surface in `us-east-1` and `eu-west-1`; downstream
  consumers use the probability for triage routing and
  (above threshold `τ = 0.92`) automated step-up
  authentication.
- Primary intended users: internal operations teams and the
  authentication service; end-user impact is indirect.
- Out-of-scope use: not for credit-worthiness evaluation of
  natural persons under EU AI Act Annex III point 5(b) [5];
  not for employment screening; not for law-enforcement use;
  not for production outside the two named regions without a
  new Card.

**Factors (Section D).**

- Relevant factors: transaction geography, merchant category,
  device category, time-of-day, user-tenure bucket, any
  available demographic proxy signals.
- Evaluation factors: the first six are reported in Section H;
  demographic proxies are **not** used as features and are
  evaluated as **slice variables only** for fairness analysis.

**Metrics (Section E).**

- Metrics: AUC-PR, false-positive rate, false-negative rate,
  calibration (Brier score), per-slice FPR and FNR.
- Thresholds: triage threshold `τ_t = 0.5`, step-up threshold
  `τ_s = 0.92`. Rationale: triage threshold calibrated to
  reviewer-queue capacity; step-up threshold set to yield
  step-up rate ≤ 0.5 % of traffic.
- Variation: bootstrap 95 % CI reported on all point estimates.
- Eval report pointer: `fraud-scorer-eval-v4.2.0` (mod-406
  exercise-01 `L2`).

**Evaluation data (Section F).**

- Datasheet: `fraud-eval-v4` (ID `01HY00FRAUDEVAL`); held-out
  temporal slice from 2026-Q3 production traffic with
  chargeback labels.

**Training data (Section G).**

- Datasheet: `fraud-train-v4` (ID `01HY00FRAUDTRAIN`); 18-month
  historical window up to 2026-09-30.
- Weighting: positive examples oversampled 3× to address class
  imbalance.
- Contamination check: pointer to eval-vs-training deduplication
  run `dedup-fraud-v4.2.0.log`; result: zero exact-match
  overlap at `(user_id, transaction_id)` key.

**Quantitative analyses (Section H).**

- Unitary results: AUC-PR 0.84, FPR at `τ_t` = 0.05, FNR at
  `τ_t` = 0.12 (illustrative).
- Intersectional / per-slice: FPR and FNR reported for each
  slice variable; the maximum FPR disparity across slices is
  reported with 95 % CI; any disparity > 2× baseline blocks
  release per R-002 (exercise-01).
- Eval report pointer: `fraud-scorer-eval-v4.2.0` sections 3
  (unitary) and 5 (slice-wise).

**Ethical considerations (Section I).**

- Sensitive data: no protected attributes used as features;
  demographic proxies used for slice analysis under
  legitimate-interest basis, retention bounded, documented in
  the Datasheet I.1.
- Human life / safety impact: none direct; indirect via
  false-positive step-up (user friction).
- Mitigations: R-002 (fairness slice), R-001-adjacent
  (safety-and-harm not applicable), R-004 (training-data PII).
- Risks and harms: documented in R-002 and R-007 (exercise-01).
- Out-of-scope use: see Section C (credit scoring, employment,
  law enforcement).

**Caveats and recommendations (Section J).**

- Known limitations: the model's calibration drifts under
  novel-merchant surge; the mod-408 `drift` SLO is the
  mitigation.
- Open research: better slice-wise evaluation on low-support
  demographic slices.
- Recommendations: do not deploy on new geographies without a
  new Card.

**Portfolio extensions (Section K).**

- K.1 Annex IV [5] crosswalk (high-risk):

| Annex IV element [5] | Card section / artefact |
|---|---|
| Intended purpose | §C |
| Provider identification | §A, §B |
| Design specifications | §B, source control pointer |
| Training methodology | §G, Datasheet `fraud-train-v4` |
| Data requirements | §G, Datasheet I.1–I.5 |
| Oversight measures | reviewer-queue hook; see exercise-04 |
| Accuracy / robustness / cybersecurity | §E, §H, mod-408 SLO IDs in K.3, OWASP ML [3] controls |
| Post-market monitoring | mod-408 `drift` / `calibration` SLOs; incident register |

- K.2 NIST AI RMF [4] trust-characteristic matrix — 7 rows,
  per-row status + pointers.
- K.3 SLO pointers: mod-408 exercise-01 instances for
  `availability`, `latency`, `quality`, `calibration`,
  `drift`.
- K.4 Incident history: none for v4.2.0 at time of writing;
  inherited v4.1.3 postmortem `pm-2026-10-12-frd-001`.
- K.5 Change log — SemVer-ordered.

### 2.10 Worked instantiation — `fraud-train-v4` Datasheet

> Illustrative only; same caveats as §2.9.

**Header (Section A).**

- `datasheet_id`: `01HY00FRAUDTRAIN`
- `dataset_name`: `fraud-train`
- `dataset_version`: `v4.0.0`
- `datasheet_version`: `1.2.0`
- `natural_person_data`: `true` (transaction metadata derived
  from accounts; pseudonymised but person-linked).
- `consent_scope`: `contractual processing for fraud
  prevention per the MidscaleSaaS platform terms of service;
  legitimate-interest basis reviewed with legal 2026-08-01`.
- `eu_ai_act_art_10_binding`: `true` (consumed by `fraud-
  scorer v4` which is high-risk per exercise-02).
- `pii_handling_status`: `scanned-and-clean` (named scanner,
  `pii-scan-v3.1.0`; run `2026-11-15`; zero findings).
- `conformance_level`: `L2`.

**Motivation (Section B).**

- Purpose: train the `fraud-scorer` family of models.
- Creator: `fraud` team on behalf of `MidscaleSaaS`.
- Funding: operational budget.

**Composition (Section C).**

- Instances: ~1e8 transaction events over the 18-month window.
- Sample vs all: sampled from production stream, stratified by
  merchant category and geography.
- Data per instance: transaction features (amount, merchant,
  device, time, geography-proxy), the chargeback label at 30-
  day horizon.
- Missing data: ≤ 0.3 % of instances missing device signal;
  imputed with "unknown" category.
- Confidentiality / sensitivity: transaction metadata is
  confidential business data; personal data is pseudonymised
  per the ingest pipeline.
- Relates to people: yes, via pseudonymous `user_id`.
- Sensitive subpopulations identifiable: no; demographic
  attributes are **not** in the dataset.

**Collection process (Section D).**

- Acquisition: in-line capture from the production transaction
  pipeline.
- Procedures: event capture → PII-scan → pseudonymisation →
  storage in the governed `fraud-train` corpus bucket.
- Sampling strategy: see §C.
- Timeframe: rolling 18 months; refreshed monthly.
- Ethical review: reviewed by Responsible-AI function at
  `v4.0.0` corpus-refresh 2026-08.
- Notification / consent: covered by the platform ToS; the
  mechanism is documented at the account-signup surface.
- DPIA: completed 2024-02 at v1.0.0; refreshed 2026-08 at
  v4.0.0.

**Preprocessing / cleaning / labeling (Section E).**

- Preprocessing: PII-scan, pseudonymisation, feature
  normalisation.
- Raw data retention: retained with access controls for 180
  days for debugging; after 180 days, only the processed
  dataset is retained.
- Software: `fraud-ingest-pipeline` repo at tag
  `v4.0.0-prep`; pipeline is reproducible.

**Uses (Section F).**

- Already used by: `fraud-scorer-v4` model family (Model Card
  `01HY00FRAUDCARD`).
- Future uses: potentially by other fraud-adjacent models;
  separate Model Cards required.
- Composition-related use restrictions: not for credit-
  worthiness evaluation, not for employment screening — these
  are out-of-scope for the data's consent and legitimate-
  interest basis.
- Should not be used for: any application not covered by the
  §D consent scope; downstream transfer outside the governed
  storage locale without legal signoff.

**Distribution (Section G).**

- Distribution: internal only.
- When: continuously, through the governed corpus bucket.
- License: proprietary; portfolio-internal use only.
- Export controls / regulatory: processing complies with
  applicable data protection law; EU-region processing follows
  the EU-region governed bucket.

**Maintenance (Section H).**

- Maintainer: `platform-features`.
- Erratum: none.
- Updates: monthly refresh, versioned.
- Older-version support: `v3.x` retained until `2027-03-01`
  then sunset.

**Portfolio extensions (Section I).**

- I.1 Consent / legal basis: contract + legitimate interest;
  pointer to legal memo `legal-2026-08-01-fraud-dpia`.
- I.2 PII scan: `pii-scan-v3.1.0`; zero findings on `v4.0.0`
  corpus-refresh.
- I.3 Provenance: 100 % first-party; no combination.
- I.4 Vendor terms: n/a.
- I.5 Risk register links: R-004 (training-data PII
  contamination risk — this Datasheet is M1 and M2 evidence).

---

## Implementation

The deliverable is **the two template documents + the paired
worked instantiations + the conformance ladder + the review
cadence**. Step-by-step execution for a learner:

1. Pin §2.1 vocabulary and §2.2 scope / non-goals at the top of
   both standards so authors write against the same definitions.
2. Publish the §2.3 Model Card template — Sections A through
   K with their required sub-fields.
3. Publish the §2.4 Datasheet-for-Datasets template —
   Sections A through I.
4. Publish the §2.5 NIST AI RMF [4] trust-characteristic matrix
   for Card Section K.2.
5. Publish the §2.6 review cadence and governance.
6. Publish the §2.7 transparency publication policy (internal /
   partner excerpt / public).
7. Publish the §2.8 conformance ladder.
8. Walk §2.9's worked Model Card (`fraud-scorer v4`) producing
   a fully filled `L2` Card.
9. Walk §2.10's worked Datasheet (`fraud-train v4`) producing a
   fully filled `L2` Datasheet.
10. Publish the §2.6 reviewer checklist and the §2.4 / §2.5
    rubric.

---

## 3. Validation steps

A finished pair of standards passes all of these checks before
publication:

- [ ] §2.1 vocabulary pins Model Card, Datasheet, versioning,
      Intended use, Out-of-scope use, Consent scope,
      Provenance.
- [ ] §2.2 scope and ≥ four non-goals named (marketing
      collateral, legal determination, full research reports,
      operational runbooks).
- [ ] §2.3 Model Card template enumerates all required sections
      A–K, follows Mitchell et al. 2019 [1], and extends with
      K.1 Annex IV [5] crosswalk, K.2 NIST [4] matrix, K.3 SLO
      pointers, K.4 incident history, K.5 change log.
- [ ] §2.4 Datasheet template enumerates all required sections
      A–I, follows Gebru et al. 2021 [2], and extends with
      I.1 consent evidence, I.2 PII scan, I.3 provenance, I.4
      vendor terms, I.5 risk register links.
- [ ] §2.5 NIST AI RMF [4] trust-characteristic matrix spec'd
      with 7 rows and per-row status / evidence / residual
      risk ID.
- [ ] §2.6 cadence names Card and Datasheet re-review
      defaults, triggered re-reviews, cross-team reviewer,
      Responsible-AI signoff, legal signoff.
- [ ] §2.7 transparency policy spells out internal / partner
      excerpt / public tiers and names the Art. 50 [5]
      binding.
- [ ] §2.8 conformance levels `L0 / L1 / L2` defined with
      per-level section-presence requirements.
- [ ] §2.9 worked Model Card covers all sections A–K at
      `L2`.
- [ ] §2.10 worked Datasheet covers all sections A–I at
      `L2`.
- [ ] Card and Datasheet cross-reference each other by ID.
- [ ] High-risk Card has Annex IV [5] crosswalk in K.1.
- [ ] Datasheet with natural-person data has consent-scope,
      legal basis, and PII scan evidence.

**Reviewer check — ask the author three cold questions:**

- *"A new team wants to deploy `fraud-scorer v4` at an
  insurance-pricing surface. Is that covered by the Card?"*
  (Tests that §2.3 Section C out-of-scope use is understood:
  insurance-pricing is a new surface outside the intended use
  and the EU-AI-Act classification; requires a new Card and a
  new exercise-02 classification.)
- *"The `fraud-train v4` corpus is extended by appending 3
  months of fresh events. What version bump?"* (Tests that
  §2.1 Dataset version SemVer rule is understood: patch if
  composition statistics are unchanged; minor if the cleaning
  pipeline changed; major if the collection process or consent
  scope changed. Simple append with same process is patch,
  possibly minor.)
- *"A reviewer sees Section H (quantitative analyses) reports
  a unitary AUC-PR but no slice-wise numbers. Can the Card be
  `L2`?"* (Tests that §2.8 `L2` + §2.3 Section H's
  intersectional requirement is understood: no; intersectional
  / slice-wise results are required for `L1` on any production
  classification model and especially for the fairness slice
  analysis.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing pair is ≥ 2 on every row
and ≥ 24 total out of 36.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Model Card structure** | partial sections | Sections A–E present | all Sections A–J per Mitchell et al. 2019 [1] | plus K.1–K.5 portfolio extensions |
| **Datasheet structure** | partial sections | Sections A–D present | all Sections A–H per Gebru et al. 2021 [2] | plus I.1–I.5 portfolio extensions |
| **Intended / out-of-scope use** | prose only | intended use bounded | plus named out-of-scope uses with harm rationale | plus deployer-side reuse policy |
| **Quantitative analyses** | overall metric only | overall + one slice | intersectional / slice-wise with CIs | plus eval-report pointer at mod-406 `L2` |
| **NIST AI RMF matrix** | absent | one row | all 7 rows with status + evidence | plus residual-risk register ID per row |
| **EU AI Act Annex IV crosswalk** | absent | partial | all Annex IV elements mapped | plus post-market monitoring pointer |
| **Datasheet consent / legal basis** | absent | named only | named + legal reviewer + DPIA pointer | plus data-subject rights handling evidence |
| **Datasheet PII scan** | absent | scanner named | scanner + run date + result | plus remediation evidence if non-clean |
| **Review cadence** | absent | per-artefact only | Card + Datasheet re-review + triggered + cross-team | plus Responsible-AI + legal signoff rules |
| **Transparency policy** | absent | internal-only | internal / partner excerpt / public tiers | plus Art. 50 [5] binding and user-facing publication |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus `L2` required for EU-AI-Act high-risk |
| **Worked instantiation** | one section each | partial each | Card at `L1` + Datasheet at `L1` | Card at `L2` + Datasheet at `L2`, cross-linked |

Reviewer heuristics — reject on sight if:

- The Card declares `L1` or higher without an `intended use`
  bounded statement.
- The Card declares `L1` or higher without a Section H slice-
  wise analysis for a classification model.
- The Card declares `L2` for a high-risk workload without a
  K.1 Annex IV [5] crosswalk.
- The Datasheet declares `L1` or higher for natural-person
  data without consent-scope and PII-scan evidence.
- The Card lists risks without register-entry IDs
  (exercise-01).
- The Card / Datasheet pair do not cross-reference each other
  by ID.
- The Card's EU AI Act classification does not match
  exercise-02's ledger for the workload.
- The Card is treated as marketing copy (unqualified
  superlatives, hidden limitations).

---

## 5. Common mistakes

- **Marketing voice in the Card.** Unqualified claims
  ("state-of-the-art", "best-in-class") instead of measured
  intervals. Fix: §2.1 Card is factual; §2.8 §E / §H require
  measured intervals.
- **Intended-use statement too vague.** "Fraud scoring" rather
  than named surface, user population, region. Fix: §2.3
  Section C bounded statement rule.
- **No out-of-scope use.** The Card lists intended use only; a
  downstream team can safely reuse the model for any purpose.
  Fix: §2.3 Section C out-of-scope list required.
- **Section H skipped.** Only overall metrics, no slice-wise.
  Fix: Mitchell et al. 2019 [1] §4.7 — intersectional results
  required.
- **Card and Datasheet drift apart.** Card version advances
  but still points at an old Datasheet; Datasheet refreshed
  but no Card updates. Fix: §2.3 Section G and §2.4 I.5
  cross-reference required; triggered re-review per §2.6.
- **PII-scan evidence missing.** Datasheet claims clean without
  naming the scanner / date / result. Fix: §2.4 I.2 required.
- **Consent-scope prose only.** "Users consented to all uses."
  Not evidence; legal / compliance cannot audit against a
  prose statement. Fix: §2.4 I.1 specific legal basis +
  reviewer + DPIA pointer.
- **Annex IV [5] crosswalk missing on high-risk.** The Card is
  `L1` without K.1. Fix: §2.3 K.1 required for high-risk; §2.8
  L2 requirement.
- **Trust-characteristic matrix with one blank cell.** The
  NIST [4] matrix has `n/a` on `privacy-enhanced` without
  justification. Fix: §2.5 matrix completeness with per-row
  status or justification.
- **SLO pointers missing.** The Card's K.3 is empty; the Card
  reader has no way to see how the model is monitored. Fix:
  §2.3 K.3 required for every production Card.
- **Incident history only on this version.** New version bump
  drops the prior postmortem references. Fix: §2.3 K.4
  inheritance pointer.
- **Vendor-dataset terms missing.** A vendor-sourced dataset
  lacks I.4; license drift is invisible. Fix: §2.4 I.4
  required for vendor datasets.
- **Change log skipped.** K.5 is "see git log" — not
  readable to a legal / compliance auditor. Fix: §2.3 K.5
  must be prose entries in SemVer order.
- **Reviewer same team as author.** Cross-team review
  requirement bypassed. Fix: §2.6 cross-team reviewer rule.
- **Card used as runbook.** Section J becomes a response
  playbook. Fix: §2.2 non-goals — runbooks live elsewhere.
- **Datasheet omits "should not be used for".** Section F does
  not enumerate out-of-scope uses; a downstream team reuses the
  dataset for an out-of-consent use. Fix: Gebru et al. 2021
  [2] §3.5 — "tasks for which dataset should not be used"
  required.
- **Research-stage model with no Card.** The Card standard
  only kicks in at release; research models can leak into
  production without a Card. Fix: §2.2 scope — research models
  have an `L0` Card from day one.
- **`L2` without legal signoff on high-risk.** Fix: §2.6 legal
  signoff is `L2` prerequisite for high-risk.
- **Public publication omitting redaction.** Section G training
  data or I.4 vendor terms published publicly without
  redaction. Fix: §2.7 publication policy with redaction
  checklist.

---

## 6. References

- [1] Mitchell, M., Wu, S., Zaldivar, A., Barnes, P., Vasserman,
  L., Hutchinson, B., Spitzer, E., Raji, I. D., Gebru, T.
  (2019). "Model Cards for Model Reporting." Proceedings of
  the Conference on Fairness, Accountability, and Transparency
  (FAT* '19). The source convention for §2.3 Model Card
  structure (Sections B–J); §2.3 cites Mitchell et al. 2019
  section numbers for each required sub-section. Used here as
  a practitioner-standard convention (widely adopted; not an
  official standard body).
  <https://dl.acm.org/doi/10.1145/3287560.3287596>
- [2] Gebru, T., Morgenstern, J., Vecchione, B., Vaughan, J. W.,
  Wallach, H., Daumé III, H., Crawford, K. (2021). "Datasheets
  for Datasets." Communications of the ACM 64(12). The source
  convention for §2.4 Datasheet structure (Sections B–H);
  §2.4 cites Gebru et al. 2021 section numbers for each
  required sub-section. Used here as a practitioner-standard
  convention (widely adopted; not an official standard body).
  <https://cacm.acm.org/magazines/2021/12/256932-datasheets-for-datasets/>
- [3] OWASP Machine Learning Security Top 10 — official
  project. The threat vocabulary for the Card's K.2
  `secure-and-resilient` row evidence and for the Datasheet's
  I.5 security risk entries.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [4] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The seven trust characteristics that
  anchor §2.5 Card K.2 matrix.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- [5] EU AI Act — Regulation (EU) 2024/1689. Article 10 data
  governance (Datasheet I.1 primary binding); Article 11 and
  Annex IV technical documentation (Card K.1 primary
  binding); Article 50 transparency (Card §2.7 publication
  binding for interactive and content-generating AI).
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- [6] MITRE ATLAS — Adversarial Threat Landscape for AI
  Systems. The complementary threat taxonomy for §2.5 K.2
  `secure-and-resilient` row.
  <https://atlas.mitre.org/>
- Related: exercise-01 (portfolio AI risk register) — Card
  Section I and K cite register entries by ID; Datasheet I.5
  links to register entries.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-01-portfolio-ai-risk-register-with-nist-rmf/SOLUTION.md`
- Related: exercise-02 (EU AI Act portfolio classification) —
  Card header carries the classification; Card K.1 is the
  Annex IV [5] crosswalk; Datasheet I.1 feeds Art. 10 [5]
  evidence.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-02-eu-ai-act-portfolio-classification/SOLUTION.md`
- Related: exercise-04 (pre-launch review gate charter) — the
  Card and the Datasheet are prerequisite artefacts; the gate
  verifies `L1` and (for high-risk) `L2`.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-04-pre-launch-review-gate-charter/SOLUTION.md`
- Related: mod-406 exercise-01 — Org-Scope Offline Eval
  Harness Standard. Supplies the eval-report pointers cited
  in Card Section E and H.
  `modules/mod-406-cross-team-eval-and-experimentation/exercise-01-org-scope-eval-harness-standard/SOLUTION.md`
- Related: mod-408 exercise-01 — ML SLI / SLO Standard
  Catalogue. Supplies the SLO-instance pointers cited in
  Card K.3.
  `modules/mod-408-portfolio-reliability-and-incident-command/exercise-01-ml-sli-slo-standard-catalogue/SOLUTION.md`
- Learning file:
  `lessons/mod-409-responsible-ai-at-portfolio-scope/exercises/exercise-03-org-standard-model-card-and-datasheet.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
