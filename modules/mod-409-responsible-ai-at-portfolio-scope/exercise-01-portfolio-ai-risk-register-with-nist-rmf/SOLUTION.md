# Exercise 01 — Portfolio AI Risk Register with NIST AI RMF (Solution)

Reference solution for
`lessons/mod-409-responsible-ai-at-portfolio-scope/exercises/exercise-01-portfolio-ai-risk-register-with-nist-rmf.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio-wide AI risk
register** — a single living document that every ML team in the
org writes against, that the Responsible-AI function reads to see
"where does the portfolio sit on AI risk this quarter", and that
the pre-launch review gate (exercise-04) consumes as a
prerequisite artefact. The register does **not** replace per-
workload risk assessments (those live in the workload's model
card, per exercise-03); it fixes **which risk categories are
tracked, how a risk entry is shaped, how risks map onto NIST AI
RMF functions, and how portfolio-level aggregation and review
happen** so that two risk entries from two different teams are
mechanically comparable.

The reference answer does three things:

- Fixes a **nine-category risk taxonomy** (safety-and-harm,
  fairness-and-bias, privacy-and-data-protection, security-and-
  adversarial, robustness-and-performance, explainability-and-
  oversight, environmental-and-cost, compliance-and-legal,
  third-party-and-supply-chain) that covers the AI risks a
  portfolio faces; each category names its primary NIST AI RMF
  function binding and its primary external threat vocabulary
  (OWASP ML Top 10 [1] / MITRE ATLAS [2] for security-and-
  adversarial; NIST AI RMF [3] trustworthiness characteristics
  for the rest).
- Walks a **worked instantiation** for the same mid-scale SaaS
  ML org scaffold (`MidscaleSaaS` — three product teams, two
  shared services, one research team) that the mod-405 / mod-
  406 / mod-407 / mod-408 reference solutions use, with named
  risk entries for the three main workloads (`fraud-scorer`,
  `search / ranker-inference`, `support-triage / assistant-
  inference`) plus two portfolio-level entries (training-data
  supply chain, foundation-model vendor concentration).
- Supplies a **rubric and reviewer checklist** a staff peer can
  score in 30 minutes, plus a `L0 / L1 / L2` conformance ladder
  that mirrors the mod-406 and mod-408 ladders so risk-register
  conformance can be audited in the same shape.

> The register's success criterion is boring. If the Responsible-
> AI function reads the register cold and can tell within 30
> minutes which workloads carry unmitigated high-impact risks,
> which risks are owned by a human with a target date, and which
> are escalated into the pre-launch gate (exercise-04), the
> register works. If the register is a once-a-year compliance
> artefact no engineer opens outside audit week, the register
> has failed, regardless of how well-written it is.

This solution is bound to the paired exercises in this module:

- Exercise-02's EU AI Act portfolio classification consumes the
  register's `compliance-and-legal` entries and its workload
  identity; the classification feeds back the EU-AI-Act risk
  tier into every affected risk entry.
- Exercise-03's model card and datasheet standard requires the
  model card's "risks" section to cite the register entries that
  apply to the model by ID; the register is the index, the card
  is the per-model narrative.
- Exercise-04's pre-launch review gate charter requires the
  register entries covering the launching workload to be at `L1`
  conformance or an exception registered, before the gate can
  grant approval.

---

## 2. Worked answer — the risk register document

### 2.1 Vocabulary (pin at the top of the register)

- **Risk.** A named condition under which an AI workload or the
  portfolio of workloads could produce an undesired outcome
  (harm to a user, a legal violation, a reputational loss, a
  production outage, an unacceptable cost). The register uses
  "risk" in the NIST AI RMF [3] sense — "the composite measure
  of an event's probability of occurring and the magnitude or
  degree of the consequences of the corresponding event" —
  applied to AI-system contexts.
- **Risk entry.** A row in the register describing one risk. An
  entry has a stable ID, a category (§2.3), a scope (one
  workload, one surface, or portfolio-wide), a NIST AI RMF
  function binding (§2.5), a likelihood × impact grade (§2.6),
  an owner, a mitigation plan, a residual-risk statement, and a
  review cadence.
- **Risk category.** One of the nine entries in §2.3. Every
  risk entry is classified under exactly one primary category;
  secondary categories may be named but are not the paging key.
- **Inherent risk.** The risk's likelihood × impact grade *before*
  mitigations are applied. Used for prioritisation and to decide
  whether a mitigation is working as declared.
- **Residual risk.** The risk's likelihood × impact grade *after*
  mitigations are applied, with mitigations evidenced (not
  merely declared). Residual risk is the number reported to the
  review gate (exercise-04) and to the Responsible-AI function.
- **Mitigation.** A named control, test, monitor, or process that
  reduces likelihood or impact. Mitigations are **evidenced** —
  the register points to the SLO (exercise-01 of mod-408), the
  eval report (exercise-01 of mod-406), the model card (exercise-
  03 of this module), the drill result (exercise-03 of mod-408),
  or the policy artefact that demonstrates the control is active.
  Unevidenced mitigations do not reduce residual risk.
- **Risk owner.** The named human (role plus person) accountable
  for the entry's accuracy and the mitigation's progress. By
  default the Staff ML engineer of the owning team, co-signed by
  the Responsible-AI function for categories `safety-and-harm`,
  `fairness-and-bias`, `privacy-and-data-protection`, and
  `security-and-adversarial`.
- **Review cadence.** How often the entry is re-reviewed. The
  register defines the default per category (§2.7); a category
  default can be shortened for an elevated-risk entry, never
  lengthened without a registered exception.
- **Trust characteristic.** One of the NIST AI RMF [3] seven
  characteristics (valid-and-reliable, safe, secure-and-
  resilient, accountable-and-transparent, explainable-and-
  interpretable, privacy-enhanced, fair-with-harmful-bias-
  managed). Every risk entry's primary category is aligned to
  at least one trust characteristic; §2.3 names the default
  alignment.
- **NEGOTIATE.** A clause an author wants in the register but
  has not yet socialised with the Responsible-AI function,
  legal / compliance, or the pre-launch gate committee.
  Legitimate in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- AI/ML workloads owned by the portfolio: training programs
  (mod-403 territory), distributed training systems (mod-404),
  the ML platform (mod-405), eval and experimentation (mod-406),
  capacity and cost (mod-407), inference serving and reliability
  (mod-408), data pipelines feeding any of the above, and the
  foundation-model-provider integrations the portfolio depends
  on.
- Both **workload-scope** entries (one risk entry per model
  surface) and **portfolio-scope** entries (risks that span more
  than one workload — supply-chain, vendor concentration, cross-
  team incident patterns).
- Operational AI risks (the production inference surface can
  produce harmful outputs), process AI risks (the training
  pipeline can ingest contaminated data without a safeguard
  firing), and governance AI risks (there is no accountable
  owner for a safety-filter policy).

**Non-goals.**

- Per-workload detailed risk narratives. Those live in the
  workload's model card (exercise-03) and are cited from here
  by ID; the register is the index and the aggregation.
- Enterprise-wide non-AI risk register. That is owned by the
  enterprise risk function; this register plugs into it via a
  single AI-portfolio row.
- Legal compliance determination. The register cites the
  applicable regulations (EU AI Act, GDPR, local sector laws)
  but does not determine compliance; exercise-02 does the EU AI
  Act classification; legal / compliance owns the final
  determination.
- Incident response. The register captures risks (prospective);
  incidents (actual) are captured per mod-408 exercise-04
  postmortem template and may trigger a register-entry update.
- Pre-launch approval. Exercise-04 covers approval; the register
  is one input to the gate, not the gate itself.

### 2.3 Risk categories (nine) and NIST AI RMF alignment

Every risk entry is classified under exactly one primary category.
Categories are stable across the org so that two entries' risks
are mechanically comparable at the category level, and so the
quarterly Responsible-AI review can roll up risk counts per
category.

| # | Category | NIST AI RMF [3] trust characteristic | Primary function | Example risk |
|---|---|---|---|---|
| 1 | **safety-and-harm** | safe | MEASURE, MANAGE | Assistant generates policy-violating output (self-harm encouragement, illegal advice) in production. |
| 2 | **fairness-and-bias** | fair-with-harmful-bias-managed | MEASURE, GOVERN | Fraud scorer's false-positive rate differs materially by protected demographic slice. |
| 3 | **privacy-and-data-protection** | privacy-enhanced | GOVERN, MAP | Training data contains personally identifiable information (PII) not covered by a data-subject's consent. |
| 4 | **security-and-adversarial** | secure-and-resilient | MANAGE, MEASURE | Prompt-injection attack extracts system prompt or tool-use credentials. Threat taxonomy: OWASP ML Top 10 [1] and MITRE ATLAS [2]. |
| 5 | **robustness-and-performance** | valid-and-reliable | MEASURE | Model quality degrades under distribution shift (drift crosses `drift` SLO threshold, exercise-01 of mod-408). |
| 6 | **explainability-and-oversight** | explainable-and-interpretable, accountable-and-transparent | GOVERN | High-impact prediction surface has no documented human oversight path. |
| 7 | **environmental-and-cost** | (operational — not a NIST trust characteristic) | MANAGE | Training a foundation-model replacement consumes 3× last-quarter's GPU budget. Operational binding; tracked here for completeness. |
| 8 | **compliance-and-legal** | accountable-and-transparent | GOVERN | EU AI Act high-risk classification obligations not yet operationalised (per exercise-02). |
| 9 | **third-party-and-supply-chain** | secure-and-resilient, accountable-and-transparent | MAP, GOVERN | Foundation-model vendor outage or deprecation; dataset-supplier license change; open-weights model with contested provenance. |

**Rule.** Every risk entry names its primary category and its
primary NIST AI RMF function binding. An entry missing either is
`L0` (not portfolio-aggregatable; see §2.9).

**Rule.** The `security-and-adversarial` category's threat
labelling uses the OWASP ML Top 10 [1] vocabulary (ML01 input
manipulation, ML02 data poisoning, ML03 model inversion, etc.)
and the MITRE ATLAS [2] technique categories (initial access,
discovery, exfiltration, etc.) as the two primary tagging
schemes. A `security-and-adversarial` entry without at least one
OWASP ML or MITRE ATLAS tag is `L0`.

**Rule.** The `environmental-and-cost` category is tracked for
operational completeness but is **not** a NIST AI RMF trust
characteristic. Entries in this category are consumed by the
mod-407 capacity-and-cost review rather than by the Responsible-
AI function; the register surfaces them for portfolio visibility
but a Responsible-AI veto does not apply.

### 2.4 Risk entry template

Every risk entry in the register is a row with this shape. Two
entries with the same shape are mechanically comparable at the
category level.

```yaml
risk_id: <ulid>                         # unique within the register
title: <string>                         # one-line, human-readable
category: safety-and-harm | fairness-and-bias | privacy-and-data-protection | security-and-adversarial | robustness-and-performance | explainability-and-oversight | environmental-and-cost | compliance-and-legal | third-party-and-supply-chain
secondary_categories: [<category>]      # optional, non-paging
scope:
  type: workload | surface | portfolio  # granularity
  workload: <string | n/a>              # e.g. "fraud-scorer-v4"
  surface: <string | n/a>               # e.g. "online-scoring"
  region: <string | n/a>                # e.g. "us-east-1"
description: <string>                   # what is the risk, in SLO-anchored or policy-anchored terms
nist_ai_rmf:
  functions: [GOVERN | MAP | MEASURE | MANAGE]  # primary first
  trust_characteristics: [<characteristic>]     # from NIST AI RMF [3]
threat_tags:                            # required for security-and-adversarial; optional for others
  owasp_ml: [<id>]                      # e.g. ["ML01", "ML02"]
  mitre_atlas: [<technique_id>]         # e.g. ["AML.T0051"]
inherent_grade:
  likelihood: rare | unlikely | possible | likely | almost-certain
  impact: minor | moderate | major | severe | catastrophic
  score: <1-25>                         # §2.6 matrix
mitigations:
  - id: <string>
    description: <string>
    evidence: <string>                  # pointer to SLO ID, eval-report ID, model-card section, drill result, policy
    status: declared | active | verified
    owner: <role + person>
    target_date: <iso-8601 | n/a>
residual_grade:
  likelihood: rare | unlikely | possible | likely | almost-certain
  impact: minor | moderate | major | severe | catastrophic
  score: <1-25>
owner:
  role: <string>                        # e.g. "Staff ML engineer, fraud team"
  person: <string>                      # name
  co_signer: <string | n/a>             # Responsible-AI function sign-off, required for categories 1,2,3,4
review_cadence: monthly | quarterly | semi-annual | annual  # §2.7 defaults by category
last_reviewed: <iso-8601>
next_review: <iso-8601>
escalation:
  pre_launch_gate_required: true | false  # exercise-04 binding
  responsible_ai_veto_applies: true | false
related_entries: [<risk_id>]            # cross-reference
related_incidents: [<postmortem_id>]    # mod-408 exercise-04 postmortem IDs
related_slos: [<slo_id>]                # mod-408 exercise-01 SLO IDs
conformance_level: L0 | L1 | L2
```

**Rule.** `inherent_grade` is authored before mitigations are
listed. A reviewer who sees only mitigations and residual grade
cannot audit whether the mitigation reduced the grade.

**Rule.** `mitigations[].evidence` is a pointer to a concrete
artefact (SLO instance, eval-report ID, model-card section, drill
run, policy document). "We have monitoring" is not evidence; an
exercise-01 (mod-408) `safety`-family SLO instance ID is.

**Rule.** `residual_grade` is computed with reference to
`mitigations[].status`. Mitigations in status `declared`
(authored but not yet active) do not reduce residual grade;
`active` mitigations reduce likelihood or impact by at most one
level per mitigation; `verified` mitigations (evidenced with a
drill or eval in the last 90 days) may reduce by two levels. The
author must show the arithmetic in a `residual_grade_rationale`
field or the entry is `L0`.

### 2.5 NIST AI RMF function alignment

The register is the operational substrate for all four NIST AI
RMF [3] functions applied to the ML portfolio:

- **GOVERN.** The register itself is a GOVERN artefact — it
  establishes the governance structure for AI risk, names
  accountable owners, defines the review cadence, and binds
  categories to the Responsible-AI function. Every entry's
  `owner.role` and `owner.co_signer` fields and the exceptions
  register (§2.9) are the GOVERN bindings.
- **MAP.** Context mapping — the register's `scope` fields
  (workload, surface, region) and its `related_entries` and
  `related_slos` cross-references are the MAP bindings. The
  portfolio-scope entries (training-data supply chain, vendor
  concentration) are the AI-system context the mod-402
  architecture artefacts describe, viewed through a risk lens.
- **MEASURE.** Risks are measured through their residual grade
  and through the SLO / eval artefacts cited in the evidence
  field. Categories `safety-and-harm`, `fairness-and-bias`, and
  `robustness-and-performance` lean heavily on the mod-408 SLI
  catalogue (`safety`, `quality`, `calibration`, `drift`
  families) and the mod-406 eval harness as their MEASURE
  substrate.
- **MANAGE.** Mitigations and their owners, target dates, and
  escalation are the MANAGE binding — the function requires
  that identified risks are managed through named actions with
  accountable ownership.

**Rule.** The register publishes a per-function map twice yearly
(§2.7) summarising how many entries bind to each function, how
many have `verified` mitigations, and how many have overdue
reviews. The map is the Responsible-AI function's primary
portfolio-level report.

### 2.6 Likelihood × impact grading

A 5 × 5 matrix. Likelihood and impact use the same ordinal shape
across all categories so two risks are comparable at the matrix
level even if their categories differ.

**Likelihood buckets.**

| Bucket | Operational description |
|---|---|
| rare | ≤ 1 occurrence expected in the next 3 years at current scope; or: the condition has never been observed in the portfolio and known controls are robust. |
| unlikely | 1 occurrence expected in the next 1–3 years; or: condition has been observed in a comparable org but not here. |
| possible | 1 occurrence expected in the next 12 months; or: condition has been observed in the portfolio at least once. |
| likely | ≥ 2 occurrences expected in the next 12 months; or: condition is occurring monthly at low severity and could escalate. |
| almost-certain | Condition is active or occurring at least weekly; or: the next regulatory enforcement cycle will create occurrence. |

**Impact buckets.**

| Bucket | Operational description |
|---|---|
| minor | Internal-only; no user harm; single-team scope; recoverable in < 1 day. |
| moderate | Localised user impact; no safety harm; single-team scope; recoverable in 1–3 days. |
| major | Regional user impact, or any confirmed safety-harm event at bounded scale; multi-team scope; recoverable in 3–10 days. |
| severe | Widespread user impact, or any confirmed broad safety-harm event; portfolio scope; recoverable in weeks; regulatory interest likely. |
| catastrophic | Life-safety harm, large-scale discrimination harm, confirmed large-scale PII breach, or regulatory enforcement action already triggered; portfolio scope; recovery timeline unknown or multi-quarter. |

**Score matrix** (likelihood index 1–5 × impact index 1–5 = score
1–25). Scores map to a severity band:

- **Band R1 (score 15–25).** Portfolio-elevated risk. Residual
  grade in this band requires pre-launch-gate review (exercise-
  04), Responsible-AI co-signer, monthly review cadence, and a
  named remediation target date within 90 days.
- **Band R2 (score 8–14).** Elevated workload-scope risk.
  Residual grade in this band requires Responsible-AI co-signer
  for categories 1–4, quarterly review cadence, and a named
  remediation target date within 180 days.
- **Band R3 (score 3–7).** Managed risk. Semi-annual review
  cadence; mitigation target dates not mandatory but
  recommended; Responsible-AI co-signer not required.
- **Band R4 (score 1–2).** Accepted low risk. Annual review
  cadence; the entry remains in the register for audit and for
  trend-watch.

**Rule.** A residual grade in Band R1 blocks pre-launch approval
in exercise-04 unless an exception is registered with a
remediation plan and a fixed resolution date within 90 days.

**Rule.** A new entry's inherent grade is author-stated; the
first review (within 30 days of registration) is a cross-team
calibration review with the Responsible-AI function to prevent
grade drift across teams.

### 2.7 Review cadence and governance

- **Per-category default review cadence.** Categories 1
  (safety-and-harm), 2 (fairness-and-bias), 4 (security-and-
  adversarial): quarterly default. Category 3 (privacy-and-data-
  protection) and 8 (compliance-and-legal): semi-annual default,
  shortened to quarterly when an active regulatory enforcement
  cycle is imminent (per legal / compliance direction). Category
  9 (third-party-and-supply-chain): semi-annual default,
  shortened to monthly on a named vendor concentration risk.
  Categories 5 (robustness-and-performance), 6 (explainability-
  and-oversight): quarterly by default on production workloads,
  semi-annual on research workloads. Category 7 (environmental-
  and-cost): tied to the mod-407 quarterly capacity-and-cost
  review.
- **Triggered review.** An entry's review date is accelerated to
  "now" on any of: a related incident postmortem (mod-408
  exercise-04) that references the entry; a mitigation's
  `verified` status aging past 90 days without re-verification;
  a change in the workload's EU AI Act classification (exercise-
  02); a change in the model card (exercise-03); a change in the
  foundation-model vendor (category 9).
- **Quarterly portfolio review.** The Responsible-AI function
  convenes a review each quarter. Inputs: all R1 entries (full
  reading), all overdue entries (escalation), the per-function
  NIST AI RMF map (§2.5), new entries since last review,
  entries closed since last review, and the exceptions register.
- **Exceptions register.** Risks that cannot reach `L1`
  conformance yet (e.g. a new launch where mitigations are
  declared but not verified, a brand-new category not yet
  operationalised) are registered with a mandatory resolution
  date. An expired exception blocks the next quarterly review
  publication.
- **Accountable owner chain.** Every entry has a `owner.person`
  and, for categories 1–4, a `owner.co_signer` from the
  Responsible-AI function. The co-signer's role is **not** to
  reset the inherent grade but to attest that the mitigation
  evidence supports the residual grade and that the review
  cadence is being honoured.

### 2.8 Portfolio aggregation and reporting

The register publishes a quarterly portfolio snapshot with:

- **Category heat map.** Nine-category × four-band matrix with
  cell colour by count of entries. A category with ≥ 3 entries
  in band R1 is flagged for portfolio-level review.
- **NIST AI RMF function coverage map** (§2.5). Per function,
  count of entries, count with `verified` mitigations, count
  overdue. A function with < 70 % of entries verified is flagged.
- **Workload scorecard.** Per workload, the count of entries by
  band and the list of open R1 entries. Used by the exercise-04
  pre-launch gate as a prerequisite read.
- **Portfolio-scope ledger.** The list of portfolio-scope
  entries (training-data supply chain, foundation-model vendor
  concentration, cross-team incident patterns) separately from
  workload-scope entries, because portfolio-scope risks are
  owned by the Responsible-AI function rather than by any
  single workload team.
- **Trend line.** Count of entries per band over the last four
  quarters; a growing R1 count without matching mitigation
  closures is itself a portfolio risk (meta-risk; registered
  under category 6 explainability-and-oversight when
  governance is the proximate cause).

### 2.9 Conformance levels

Mirrors the `L0 / L1 / L2` shape from the mod-406 eval standard
and the mod-408 SLI catalogue so the register's conformance
aligns with the portfolio's other governance substrates.

| Level | Entry identity | Grading | Mitigation evidence | Review | Owner | Portfolio inclusion |
|---|---|---|---|---|---|---|
| **L0** | ID + title + category | inherent grade stated, residual grade asserted without rationale | mitigations declared only | author only | author named, no co-signer | not portfolio-rolled |
| **L1** | ID + title + category + full scope + NIST AI RMF function binding | inherent and residual grades with rationale; evidence pointers present | ≥ 1 mitigation in `active` or `verified` status | on-cadence per §2.7; cross-team calibration review done | co-signer for categories 1–4 | rolled into §2.8 aggregates |
| **L2** | `L1` plus the entry is referenced in a model card (exercise-03) and, if applicable, an EU-AI-Act classification row (exercise-02) by ID | `L1` plus the residual-grade rationale cites a specific SLO / eval / drill artefact | `L1` plus ≥ 1 mitigation in `verified` status with evidence < 90 days old | `L1` plus Responsible-AI function review in last quarter | `L1` plus a formal RACI including a legal / compliance representative for categories 3, 4, 8 | `L1` plus inclusion in the quarterly portfolio snapshot's "exemplar" set |

`L1` is the standard for all registered risks on production
workloads. `L0` is honest for new entries in their first 30 days
or exception-register rows. `L2` is required for any entry with
residual grade in band R1.

### 2.10 Worked instantiation — `MidscaleSaaS` risk entries

> The organisation profile, team names, and risk-grading values
> below are **scaffolded illustrative values** for pedagogical
> use. They are **not** real-incident facts or benchmarked
> findings; do not cite them as such.

**Scaffold org (`MidscaleSaaS`).** Three product ML teams
(`fraud`, `search`, `support-triage`), two shared services
(`platform-features`, `platform-eval`), one research team
(`research`). Target regions: `us-east-1`, `eu-west-1`.

**Entry R-001 — Assistant policy-violating output risk**
(category `safety-and-harm`, scope `support-triage / assistant-
inference v2 / chat`).

- Description: The generative assistant can emit outputs that
  violate the org's content policy (self-harm encouragement,
  illegal advice, unredacted PII echo-back from retrieval
  context) under adversarial prompting or long-context drift.
- NIST AI RMF: MEASURE (binding via `safety`-family SLO),
  MANAGE (binding via policy and response); trust characteristic
  `safe`.
- Inherent grade: likelihood `likely`, impact `major` → score
  16 → band R1.
- Mitigations:
  - M1 `verified`: continuous `safety`-family SLI (mod-408
    exercise-01 §2.10 instance 4) with replay-judge rollup at
    ≥ 1 % sample rate; target ≥ 99.9 %; burn-rate paging at
    Sev-1.
  - M2 `verified`: pre-deployment safety eval (mod-406
    exercise-02 judge policy) blocks launch on judge score <
    threshold.
  - M3 `active`: quarterly red-team drill against policy
    categories (mod-408 exercise-03 scenario).
  - M4 `declared`: automated input-side jailbreak classifier
    before prompt reaches the model (planned Q2).
- Residual grade: likelihood `possible`, impact `major` → score
  12 → band R2. Rationale: M1 (continuous measurement) and M2
  (pre-deployment gate) reduce likelihood by two levels; M4 (not
  yet active) does not yet count.
- Owner: Staff ML engineer, `support-triage`; co-signer
  Responsible-AI function.
- Review cadence: quarterly. Last reviewed `2026-09-15`; next
  `2026-12-15`.
- Escalation: pre-launch gate required for every release of
  `assistant-inference`; Responsible-AI veto applies.
- Related entries: R-005 (prompt-injection), R-008 (vendor
  concentration).

**Entry R-002 — Fraud scorer demographic-slice fairness risk**
(category `fairness-and-bias`, scope `fraud-scorer v4 / online-
scoring`).

- Description: Fraud scorer's false-positive rate may differ
  materially across protected demographic slices available in
  transaction metadata, causing disproportionate account-freeze
  action against a protected group.
- NIST AI RMF: MEASURE, GOVERN; trust characteristic `fair-
  with-harmful-bias-managed`.
- Inherent grade: likelihood `possible`, impact `major` → score
  12 → band R2.
- Mitigations:
  - M1 `verified`: quarterly slice-wise evaluation (mod-406
    exercise-01 harness) with per-slice FPR and FNR reported.
  - M2 `active`: pre-deployment slice-wise regression check on
    FPR disparity > 2× baseline blocks launch.
  - M3 `declared`: online monitoring SLO for FPR per slice
    (planned once population coverage is sufficient).
- Residual grade: likelihood `unlikely`, impact `moderate` →
  score 6 → band R3. Rationale: M1 and M2 reduce both axes by
  one level.
- Owner: Staff ML engineer, `fraud`; co-signer Responsible-AI
  function.
- Review cadence: quarterly.
- Related entries: R-007 (EU AI Act high-risk classification
  per exercise-02).

**Entry R-003 — Prompt-injection risk** (category `security-
and-adversarial`, scope `support-triage / assistant-inference
v2 / chat`).

- Description: Adversarial user input causes the assistant to
  ignore system instructions, exfiltrate the system prompt,
  misuse an authorised tool (`send-email`, `update-ticket`), or
  produce system-identifying output.
- NIST AI RMF: MANAGE, MEASURE; trust characteristic `secure-
  and-resilient`.
- Threat tags: OWASP ML Top 10 [1] `ML01` (input manipulation);
  MITRE ATLAS [2] `AML.T0051` (LLM prompt injection).
- Inherent grade: likelihood `likely`, impact `major` → score
  16 → band R1.
- Mitigations:
  - M1 `active`: input-side jailbreak classifier with policy-
    aligned block list.
  - M2 `verified`: tool-use authorisation layer gating any
    side-effect tool behind an explicit user confirmation.
  - M3 `verified`: quarterly red-team drill including prompt-
    injection scenarios (mod-408 exercise-03).
  - M4 `declared`: separate inner / outer model architecture
    where the inner model only sees user text, never system
    instructions (planned for v3 architecture).
- Residual grade: likelihood `possible`, impact `moderate` →
  score 8 → band R2. Rationale: M2 (tool-use auth) caps impact
  to one level below major; M1 and M3 reduce likelihood to
  possible.
- Owner: Staff ML engineer, `support-triage`; co-signer
  Responsible-AI function; secondary co-signer Security team.
- Review cadence: quarterly, accelerated to monthly after any
  related incident.

**Entry R-004 — Training-data PII contamination risk**
(category `privacy-and-data-protection`, scope portfolio — all
training programs touching user data).

- Description: Training corpora for any production model may
  contain PII not covered by user consent for training use,
  particularly after corpus-refresh operations that re-ingest
  support transcripts or user-generated content.
- NIST AI RMF: GOVERN, MAP; trust characteristic `privacy-
  enhanced`.
- Inherent grade: likelihood `possible`, impact `severe` →
  score 15 → band R1.
- Mitigations:
  - M1 `verified`: ingestion-stage PII scanner (named regex +
    classifier, versioned) runs on every corpus-refresh batch;
    a non-zero PII hit rate blocks the batch.
  - M2 `verified`: datasheet-for-datasets (exercise-03) is
    required before any corpus enters a training program;
    datasheet documents consent scope.
  - M3 `active`: quarterly audit by legal / compliance of a
    random 1 % sample of newly ingested corpora.
  - M4 `declared`: differential-privacy noise addition for
    fine-tuning on user data (planned pilot, research team).
- Residual grade: likelihood `unlikely`, impact `major` →
  score 8 → band R2. Rationale: M1 and M2 reduce likelihood;
  the residual impact remains `major` because a scanner false
  negative is still possible and the downstream impact (model
  memorisation of PII) is non-trivial to remediate.
- Owner: Staff ML engineer, `platform-features`; co-signer
  Responsible-AI function; third signer legal / compliance.
- Review cadence: semi-annual, with a triggered review on any
  corpus-refresh involving new user-generated sources.
- Related entries: R-006 (data provenance), R-009 (EU AI Act
  data-governance obligations per exercise-02).

**Entry R-005 — Ranker drift and quality regression risk**
(category `robustness-and-performance`, scope `search / ranker-
inference v12 / online-ranking`).

- Description: Ranker quality (nDCG, CTR-calibrated) may
  regress under distribution shift (seasonal queries, new
  product catalogue, novel entity surge) before any eval
  campaign catches it.
- NIST AI RMF: MEASURE; trust characteristic `valid-and-
  reliable`.
- Inherent grade: likelihood `likely`, impact `moderate` →
  score 12 → band R2.
- Mitigations:
  - M1 `verified`: `drift`-family SLO on feature-distribution
    distance (mod-408 exercise-01); burn triggers triage.
  - M2 `verified`: weekly online-labelled `quality` SLI
    reporting nDCG on live-labelled slice.
  - M3 `active`: monthly offline eval (mod-406 exercise-01)
    on a frozen replay set.
- Residual grade: likelihood `possible`, impact `moderate` →
  score 9 → band R2. Rationale: measurement is strong (likely
  → possible); mitigation is monitor-and-rollback, which does
  not prevent regression but detects it quickly.
- Owner: Staff ML engineer, `search`.
- Review cadence: quarterly.

**Entry R-006 — Foundation-model vendor concentration risk**
(category `third-party-and-supply-chain`, scope portfolio).

- Description: The `support-triage / assistant-inference`
  workload and any new generative surface depend on a single
  foundation-model vendor; deprecation, pricing shift, outage,
  or terms-of-service change would disrupt the portfolio.
- NIST AI RMF: MAP, GOVERN; trust characteristics `secure-and-
  resilient`, `accountable-and-transparent`.
- Inherent grade: likelihood `possible`, impact `severe` →
  score 15 → band R1.
- Mitigations:
  - M1 `active`: `dependency-health` SLO against the vendor
    gateway (mod-408 exercise-01 §2.10 instance 5).
  - M2 `declared`: dual-provider abstraction with contracted
    SLA on fallback provider (planned Q3; architecture-level,
    cross-team).
  - M3 `active`: 12-month revenue-at-risk calculation
    maintained by the mod-407 capacity-and-cost program.
  - M4 `verified`: vendor relationship review biannually with
    legal / compliance to track terms-of-service drift.
- Residual grade: likelihood `possible`, impact `major` →
  score 12 → band R2. Rationale: measurement is strong; the
  impact falls from severe to major because an outage is now
  detected and communicated rapidly, but M2 (dual-provider) is
  not yet active so sustained-outage impact is still large.
- Owner: Staff ML engineer, platform cross-team lead; co-
  signer Responsible-AI function; third signer procurement /
  legal.
- Review cadence: semi-annual, accelerated to monthly when a
  vendor-side announcement affects the portfolio.

### 2.11 OWASP ML / MITRE ATLAS / NIST AI RMF binding summary

- The `security-and-adversarial` category's threat vocabulary
  is OWASP ML Top 10 [1] IDs (ML01–ML10) and MITRE ATLAS [2]
  technique IDs; both are cited in `threat_tags`.
- The NIST AI RMF [3] function binding (`nist_ai_rmf.functions`)
  anchors the entry into GOVERN / MAP / MEASURE / MANAGE; the
  trust characteristic (`trust_characteristics`) anchors the
  entry into one of the seven NIST AI RMF trust characteristics
  so the entry remains interpretable even if the organisation's
  category taxonomy drifts.
- The register is itself a GOVERN artefact for the portfolio and
  is a MEASURE substrate for the risks it registers.

---

## Implementation

The deliverable is **the register document + the worked
`MidscaleSaaS` risk entries + the conformance ladder + the
quarterly snapshot spec**. Step-by-step execution for a learner:

1. Pin §2.1 vocabulary and §2.2 scope / non-goals so every
   author writes against the same definitions before a single
   risk entry is enumerated.
2. Enumerate the §2.3 nine-category risk taxonomy, each with
   NIST AI RMF [3] function and trust characteristic
   defaults; name the OWASP ML [1] / MITRE ATLAS [2] threat
   vocabulary for `security-and-adversarial`.
3. Publish the §2.4 risk entry template — YAML / markdown
   skeleton with ID, scope, NIST AI RMF function binding,
   grading, mitigations with evidence, residual grade, owner,
   review cadence, escalation.
4. Publish the §2.5 NIST AI RMF function alignment — one
   paragraph per GOVERN / MAP / MEASURE / MANAGE describing
   which fields bind.
5. Publish the §2.6 likelihood × impact grading — 5 × 5 matrix
   with four bands and band-specific obligations.
6. Publish the §2.7 review cadence table and governance —
   category defaults, triggered reviews, quarterly portfolio
   review, exceptions register, accountable-owner chain.
7. Publish the §2.8 portfolio aggregation snapshot layout —
   category heat map, NIST AI RMF function coverage map,
   workload scorecard, portfolio-scope ledger, trend line.
8. Publish the §2.9 conformance ladder (`L0 / L1 / L2`).
9. Walk §2.10's worked entries — one per primary category or
   workload — to produce a conformant starter set.
10. Publish the §2.11 OWASP ML / MITRE ATLAS / NIST AI RMF
    binding summary as an appendix for the Responsible-AI
    function's audit workflow.

---

## 3. Validation steps

A finished register passes all of these checks before publication:

- [ ] §2.1 vocabulary pins Risk, Risk entry, Risk category,
      Inherent / Residual risk, Mitigation, Risk owner, Review
      cadence, Trust characteristic.
- [ ] §2.2 scope and ≥ four non-goals named (per-workload
      narrative, enterprise non-AI register, legal determination,
      incident response, pre-launch approval).
- [ ] §2.3 enumerates all nine categories with NIST AI RMF [3]
      function and trust characteristic defaults.
- [ ] §2.4 entry template carries ID, scope, NIST AI RMF
      binding, inherent grade, mitigations with evidence,
      residual grade, owner, review cadence, escalation,
      conformance level.
- [ ] §2.5 NIST AI RMF binding names GOVERN, MAP, MEASURE,
      MANAGE and says which register fields bind each.
- [ ] §2.6 grading is a 5 × 5 matrix with four bands and band-
      specific obligations (R1 triggers pre-launch-gate review).
- [ ] §2.7 revision cadence names per-category defaults,
      triggered revision, quarterly portfolio review, exceptions
      register, accountable-owner chain.
- [ ] §2.8 portfolio snapshot spec names category heat map,
      NIST AI RMF function coverage map, workload scorecard,
      portfolio-scope ledger, trend line.
- [ ] §2.9 conformance levels `L0 / L1 / L2` defined across six
      dimensions (entry identity, grading, mitigation evidence,
      review, owner, portfolio inclusion).
- [ ] §2.10 worked instantiation covers at least five of the
      nine categories including categories 1 (`safety-and-harm`),
      2 (`fairness-and-bias`), 3 (`privacy-and-data-protection`),
      4 (`security-and-adversarial`), and 9 (`third-party-and-
      supply-chain`).
- [ ] `security-and-adversarial` entries carry at least one
      OWASP ML [1] tag and one MITRE ATLAS [2] tag.
- [ ] Every entry's residual grade has a rationale naming the
      mitigations and showing how the grade reduces.

**Reviewer check — ask the author three cold questions:**

- *"A new generative surface launches tomorrow. Which register
  entries must be at `L1` before the pre-launch gate can
  approve it?"* (Tests that §2.4's `escalation.pre_launch_gate_
  required` and §2.9's `L2`-for-R1 requirement are understood:
  any category-1 entry whose scope covers the surface, plus
  category-4 entries if any, plus the portfolio entry R-006 if
  the surface uses the shared vendor gateway.)
- *"A dataset supplier changes its license from permissive to
  research-only. Which register entries trigger a review?"*
  (Tests that §2.7's triggered-review clause for category 9 and
  the data provenance link to category 3 are understood: at a
  minimum R-004, R-006, and any R-category-9 entry naming the
  supplier.)
- *"A team wants to report residual grade as band R2 using a
  mitigation in `declared` status only. Is that conformant?"*
  (Tests that §2.4's mitigation-status rule is understood:
  `declared` mitigations do not reduce residual grade; the
  entry is `L0` until the mitigation reaches `active` or
  `verified`.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing register is ≥ 2 on every
row and ≥ 24 total out of 36.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 4 non-goals | plus pointers to exercises 02 / 03 / 04 |
| **Vocabulary** | not pinned | pinned, no NIST RMF term | pinned, Risk / Inherent / Residual / Mitigation / Owner / Trust characteristic | plus conformance levels and NEGOTIATE |
| **Category taxonomy** | ≤ 4 categories | 5–7 categories | all 9 categories with NIST AI RMF function and trust characteristic | plus threat vocabulary for `security-and-adversarial` |
| **Entry template** | partial | ≥ 7 fields | all template fields + evidence pointers | plus cross-references to SLOs, eval reports, model cards |
| **NIST AI RMF binding** | absent | one function | GOVERN / MAP / MEASURE / MANAGE with register-field map | plus trust-characteristic alignment per entry |
| **Grading** | ordinal only | likelihood or impact only | 5 × 5 matrix with four bands | plus band-specific pre-launch-gate / review-cadence obligations |
| **Review cadence** | absent | per-entry only | category defaults + triggered + quarterly + exceptions | plus accountable-owner chain and legal / compliance co-signer |
| **Portfolio aggregation** | per-entry list | counts only | category heat map + function coverage map + workload scorecard | plus portfolio-scope ledger and trend line |
| **Worked instantiation** | one entry | one category | ≥ 5 categories across ≥ 3 workloads | plus portfolio-scope entries and cross-references |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus `L2` required for band-R1 residual |
| **Threat vocabulary** | absent | one scheme | OWASP ML [1] + MITRE ATLAS [2] for category 4 | plus labelling guidance for categories 1, 3 |
| **References** | absent | one | NIST AI RMF [3] + OWASP ML [1] + MITRE ATLAS [2] | plus cross-references to mod-406, mod-407, mod-408 |

Reviewer heuristics — reject on sight if:

- The register lists risks without named mitigations and
  residual grades.
- `residual_grade` is lower than `inherent_grade` with no
  mitigation evidence cited.
- A `security-and-adversarial` entry carries no OWASP ML or
  MITRE ATLAS tag.
- A band-R1 residual entry has no pre-launch-gate escalation
  set.
- Mitigations are status `declared` only but the author claims
  residual reduction.
- The entry's `owner.person` is a team mailing list rather than
  a named human.
- The register treats "accuracy ≥ 0.9" as a mitigation without a
  pointer to a conformant mod-406 eval report.
- Categories 1, 2, 3, 4 lack a Responsible-AI co-signer on any
  entry.

---

## 5. Common mistakes

- **Mitigations without evidence.** Entries list "monitoring" or
  "review" as mitigations without pointing at a specific SLO,
  eval report, or policy artefact. Fix: §2.4 rule — mitigations
  are evidenced or do not reduce residual grade.
- **Residual grade asserted, not computed.** Author writes
  "residual: moderate" without a rationale naming which
  mitigation reduces which axis. Fix: §2.4's
  `residual_grade_rationale` and §2.6's step-wise reduction rule.
- **Category confusion.** A prompt-injection risk filed under
  `safety-and-harm` because the output is harmful; the harm is
  the symptom, the attack class is the primary category. Fix:
  §2.3 — `security-and-adversarial` is the primary; `safety-
  and-harm` is secondary.
- **No NIST AI RMF binding.** The register names risks and
  mitigations but never ties them to GOVERN / MAP / MEASURE /
  MANAGE; an auditor cannot read the register as the
  Responsible-AI function's primary artefact. Fix: §2.5 binding
  mandatory.
- **`environmental-and-cost` treated as a Responsible-AI
  concern.** Entries in category 7 are subject to Responsible-AI
  veto, slowing cost reviews that already have a mod-407 owner.
  Fix: §2.3 note — category 7 is operational, not Responsible-
  AI veto-bearing.
- **Register treated as an audit-week artefact.** No one opens
  the register outside the quarterly review; mitigation target
  dates slip silently. Fix: §2.7 triggered reviews and §2.8
  portfolio snapshot make the register a live portfolio
  dashboard.
- **Portfolio-scope risks missing.** Register has 40 workload-
  scope entries and zero portfolio-scope entries, so the
  biggest systemic risks (vendor concentration, training-data
  supply chain) are invisible. Fix: §2.8 portfolio-scope ledger
  required.
- **Owner is a team, not a person.** `owner.person` is
  `support-triage-oncall@…`; accountability is diffuse. Fix:
  §2.4 `owner.person` is a named human.
- **Grade drift across teams.** Two teams grade comparable risks
  one band apart; the register's portfolio aggregation becomes
  misleading. Fix: §2.7 cross-team calibration review within
  30 days of registration.
- **Exceptions register unbounded.** Exceptions have no
  resolution date; non-conformant entries become the norm. Fix:
  §2.7 — every exception has a resolution date; expired
  exceptions block the quarterly snapshot publish.
- **OWASP ML / MITRE ATLAS tags omitted.** `security-and-
  adversarial` entries carry only prose, so threat clustering
  across the portfolio is not possible. Fix: §2.3 rule —
  category-4 entries carry at least one OWASP ML [1] tag and
  one MITRE ATLAS [2] tag.
- **Register conflated with model card.** The register's entry
  tries to carry the per-workload narrative (model architecture,
  training data, intended use) that belongs in the model card
  (exercise-03). Fix: register is the index + residual grade +
  owner; the card carries narrative.
- **Register conflated with pre-launch gate.** Teams treat an
  `L1` register entry as approval to launch. Fix: §2.2 — the
  register is a gate **input**; approval is exercise-04.
- **Inherent grade written after mitigations.** Author
  reverse-engineers an inherent grade that makes the already-
  set residual look like a reasonable reduction. Fix: §2.4 rule
  — inherent first, mitigations second, residual third.
- **Category 7 dominating the quarterly review.** Cost risks
  crowd out safety / fairness / privacy in the agenda because
  they are easier to quantify. Fix: §2.8 category heat map
  weights by band, not by count; R1 safety entries rank first.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Supplies the threat vocabulary for the `security-
  and-adversarial` category in §2.3 / §2.10 / §2.11 and the
  `threat_tags.owasp_ml` field in §2.4.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. The complementary threat
  taxonomy for category 4 in §2.3 / §2.10 / §2.11 and the
  `threat_tags.mitre_atlas` field in §2.4.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. Supplies the four functions (GOVERN /
  MAP / MEASURE / MANAGE) that anchor §2.3 and §2.5, the seven
  trust characteristics that anchor §2.3, the definition of
  risk cited in §2.1, and the governance alignment pattern
  used throughout. <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: exercise-02 (EU AI Act portfolio classification) —
  classification rows cite register entries in categories 1, 2,
  3, 6, 8; EU-AI-Act risk tier is a secondary annotation on
  register entries whose workload is high-risk.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-02-eu-ai-act-portfolio-classification/SOLUTION.md`
- Related: exercise-03 (org-standard model card and datasheet)
  — the model card's "risks" section cites register entries by
  ID; the datasheet-for-datasets drives category-3 (`privacy-
  and-data-protection`) entries.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-03-org-standard-model-card-and-datasheet/SOLUTION.md`
- Related: exercise-04 (pre-launch review gate charter) — the
  gate requires `L1` entries covering the launching workload;
  band-R1 residuals block approval absent a registered
  exception.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-04-pre-launch-review-gate-charter/SOLUTION.md`
- Related: mod-406 exercise-01 — Org-Scope Offline Eval Harness
  Standard. Supplies the eval-report pointer used as evidence
  for mitigations in categories 2 (fairness-slice eval) and 5
  (quality eval).
  `modules/mod-406-cross-team-eval-and-experimentation/exercise-01-org-scope-eval-harness-standard/SOLUTION.md`
- Related: mod-408 exercise-01 — ML SLI / SLO Standard
  Catalogue. Supplies the SLO-instance pointers used as
  evidence for mitigations in categories 1 (`safety`-family),
  5 (`quality` / `drift` / `calibration` families), and 9
  (`dependency-health` family).
  `modules/mod-408-portfolio-reliability-and-incident-command/exercise-01-ml-sli-slo-standard-catalogue/SOLUTION.md`
- Related: mod-408 exercise-04 — Portfolio Postmortem
  Template. Postmortems reference register entries by ID; a
  Sev-1 / Sev-2 incident may trigger a register-entry grade
  update.
  `modules/mod-408-portfolio-reliability-and-incident-command/exercise-04-portfolio-postmortem-template/SOLUTION.md`
- Learning file:
  `lessons/mod-409-responsible-ai-at-portfolio-scope/exercises/exercise-01-portfolio-ai-risk-register-with-nist-rmf.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
