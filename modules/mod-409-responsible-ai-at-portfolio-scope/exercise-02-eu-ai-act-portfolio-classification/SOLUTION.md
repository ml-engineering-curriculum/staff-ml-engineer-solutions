# Exercise 02 — EU AI Act Portfolio Classification (Solution)

Reference solution for
`lessons/mod-409-responsible-ai-at-portfolio-scope/exercises/exercise-02-eu-ai-act-portfolio-classification.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio-wide EU AI
Act classification ledger** — a single document that places every
AI/ML workload the org operates into one of the EU AI Act risk
tiers (prohibited / high-risk / limited-risk / minimal-risk) plus
a separate axis for general-purpose AI (GPAI) obligations when
the org develops or materially modifies GPAI models. The ledger
is not a legal determination — legal / compliance owns that — but
a structured **engineering-side classification worksheet** that
(a) gives legal a consistent set of facts to work from, (b) gives
each workload owner a clear picture of which obligations attach
under the Act, and (c) feeds the risk register (exercise-01) and
the pre-launch gate (exercise-04) a classification value that
can be gated on.

The reference answer does three things:

- Fixes a **classification taxonomy** aligned with the EU AI Act
  [1] — the four Article-based risk tiers plus the GPAI axis —
  and names the triggering clauses (Article 5 for prohibited;
  Article 6 and Annex I / Annex III for high-risk; Article 50
  for transparency / limited-risk; Chapter V for GPAI) so a
  classifier can trace a workload to the Act text without
  interpretation.
- Walks a **classification worked example** on the same
  `MidscaleSaaS` scaffold the mod-405 / mod-406 / mod-407 /
  mod-408 / mod-409 exercise-01 reference solutions use,
  placing each workload into a tier with written reasoning, and
  enumerates the obligations that then attach per tier.
- Supplies a **decision procedure + reviewer checklist** a staff
  peer can run in 30 minutes, plus a `L0 / L1 / L2` conformance
  ladder, an **engineering-side obligation map** (which engineer
  does what by tier), and a jurisdictional-scope guard
  (territorial applicability per Article 2 [1]) so workloads
  that never serve or affect persons in the EU are not over-
  classified.

> The ledger's success criterion is boring. If legal /
> compliance reads the ledger cold and can answer "are we a
> high-risk provider for workload X" with a single reading plus
> at most one clarifying question, the ledger works. If the
> engineering team reads the ledger and knows which SLOs,
> datasheets, model cards, logs, and human-oversight hooks they
> owe per workload before the launch gate, the ledger works.

> **This solution is engineering reference material, not legal
> advice.** Final classification and obligation scoping are
> owned by legal / compliance in collaboration with the
> Responsible-AI function.

This solution is bound to the paired exercises in this module:

- Exercise-01's risk register (`compliance-and-legal` category)
  consumes this ledger as evidence; a tier-change in the ledger
  triggers a §2.7 register review.
- Exercise-03's model card and datasheet standard requires the
  model card to carry the EU AI Act tier as a header field and
  the datasheet-for-datasets to carry the Article-10 [1] data-
  governance obligations when the workload is high-risk.
- Exercise-04's pre-launch review gate charter requires the
  ledger entry for the launching workload to be at `L1`
  conformance; the gate's approval steps differ by tier.

---

## 2. Worked answer — the classification ledger

### 2.1 Vocabulary (pin at the top of the ledger)

- **AI system.** As defined in Article 3(1) of the EU AI Act
  [1] — a machine-based system that infers from inputs how to
  generate outputs that can influence physical or virtual
  environments. This definition is broader than "an ML model"
  (it includes rule-based systems with learning components) and
  narrower than "all software" (purely deterministic logic
  without inference is out of scope).
- **Provider.** The party that develops an AI system or GPAI
  model and places it on the market or puts it into service
  under its own name or trademark (Article 3(3) [1]). The
  portfolio org is a Provider when it builds and ships its own
  models; it is a **Deployer** when it uses a third-party model.
- **Deployer.** The party using an AI system under its
  authority (Article 3(4) [1]). Many portfolio workloads are
  both a Provider (for the end-system) and a Deployer (for the
  foundation model they fine-tune or call).
- **Risk tier.** One of four — prohibited / high-risk / limited-
  risk / minimal-risk — plus the parallel GPAI axis (not-GPAI /
  GPAI / GPAI-with-systemic-risk). Every workload sits in
  exactly one risk tier; GPAI axis is independent.
- **Annex III use case.** A specific use case enumerated in
  Annex III of the Act [1] that makes a workload high-risk
  under Article 6(2) [1] when deployed in that use case
  (biometrics, critical infrastructure, education, employment,
  essential services (including credit scoring and insurance),
  law enforcement, migration, administration of justice and
  democratic processes).
- **Annex I product.** A product covered by one of the EU
  harmonisation laws listed in Annex I [1] (e.g. medical
  devices, machinery, toys, radio equipment); an AI system that
  is a safety component of such a product is also high-risk
  under Article 6(1) [1].
- **GPAI model.** A general-purpose AI model as defined in
  Article 3(63) [1] — a model trained on a large amount of data
  using self-supervision at scale, displaying significant
  generality and able to perform a wide range of distinct
  tasks.
- **GPAI with systemic risk.** A GPAI model whose cumulative
  compute used for training exceeds the threshold set in
  Article 51 [1] (currently 10^25 floating-point operations
  per the Act text, subject to Commission revision by
  delegated act). <!-- needs-research: confirm the exact FLOPs threshold value in the final adopted Act text if it has been updated via delegated act -->
- **Territorial scope.** The ledger applies when the AI system
  is placed on the EU market, put into service in the EU, or
  its output is used in the EU, per Article 2 [1]. Workloads
  that never touch EU users, EU markets, or EU-located outputs
  are recorded as "out-of-territorial-scope" with evidence.
- **NEGOTIATE.** A classification clause the engineering author
  wants but has not yet socialised with legal / compliance.
  Legitimate in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- Every AI/ML workload in the portfolio — training programs,
  inference surfaces, eval harnesses that themselves make
  classifications (e.g. a judge model that gates output), data
  pipelines whose downstream consumer is an in-scope workload.
- The engineering-side classification facts legal / compliance
  needs: use case, user population, output type, decision
  materiality, modality, training-compute order of magnitude,
  territorial scope.
- The engineering-side obligation map: which obligations
  translate into which engineering artefacts per tier (SLO,
  datasheet, model card, log retention, human-oversight hook,
  CE marking packet).
- The GPAI axis for models the portfolio **develops or
  materially modifies**; downstream use of a vendor-supplied
  GPAI model records the vendor-of-record and the portfolio's
  Deployer role.

**Non-goals.**

- Final legal determination. Legal / compliance owns the final
  classification and the associated obligations; the ledger is
  engineering's structured input. A ledger row's "proposed
  tier" field is explicitly not the legal determination until
  legal signs it off (`legal.signoff` boolean on the entry).
- Non-EU jurisdictional analysis. The ledger covers the EU AI
  Act only. Comparable regimes (UK AI framework, Colorado AI
  Act, NYC AEDT, California automated-decisioning rules, etc.)
  have their own ledgers or extensions; pointers only.
- Contract drafting with foundation-model vendors. Procurement
  owns vendor contracts; the ledger cites the Deployer role
  and the vendor-of-record but does not draft contractual
  clauses.
- Per-model implementation of obligations. The ledger names
  the obligations; the implementation lives in the model card
  (exercise-03), the SLO catalogue (mod-408 exercise-01), the
  eval harness (mod-406 exercise-01), the logs retention
  policy (platform), and the pre-launch gate (exercise-04).

### 2.3 Risk tier taxonomy

| Tier | Triggering clause (EU AI Act [1]) | Portfolio stance | Primary engineering obligations |
|---|---|---|---|
| **prohibited** | Article 5 | do not build, do not deploy; existing workloads in this tier must be sunset by the Article's application date | immediate shutdown plan; sunset postmortem |
| **high-risk** | Article 6(1) (Annex I products) or Article 6(2) (Annex III use cases) | permitted with full obligation stack | risk-management system (Art. 9 [1]); data governance (Art. 10 [1]); technical documentation (Art. 11, Annex IV [1]); logging (Art. 12 [1]); transparency to users (Art. 13 [1]); human oversight (Art. 14 [1]); accuracy, robustness, cybersecurity (Art. 15 [1]); registration in the EU database (Art. 49 [1]) where applicable |
| **limited-risk / transparency obligations** | Article 50 | permitted with transparency obligations | disclosure to users that they are interacting with an AI system (where applicable); labelling of AI-generated / manipulated content; informing people of emotion-recognition or biometric categorisation use (where in scope) |
| **minimal-risk** | not covered by Articles 5 / 6 / 50 | permitted without Act-specific obligations beyond general ones | voluntary code-of-conduct adherence encouraged; still subject to the org's Responsible-AI policy and the risk register (exercise-01) |

Separate GPAI axis (not mutually exclusive with the risk tier):

| GPAI axis | Triggering clause | Portfolio stance | Primary engineering obligations |
|---|---|---|---|
| **not-GPAI** | not a GPAI model (per Art. 3(63) [1]) | n/a | n/a |
| **GPAI** | Art. 3(63) [1]; Chapter V [1] | permitted with Provider obligations | technical documentation (Art. 53(1)(a) [1]); information for downstream providers (Art. 53(1)(b) [1]); copyright-compliance policy (Art. 53(1)(c) [1]); public summary of training data (Art. 53(1)(d) [1]) |
| **GPAI with systemic risk** | Art. 51 [1] (compute threshold or Commission designation) | permitted with full Chapter V stack | Chapter-V GPAI stack plus model evaluations including adversarial, serious-incident reporting (Art. 55 [1]), systemic-risk assessment and mitigation, cybersecurity protection for the model |

**Rule.** A workload's primary risk tier is determined by
whether it falls under Article 5, 6(1), 6(2), or Article 50; if
none, it is minimal-risk. The GPAI axis is determined
independently by whether the workload is a GPAI model under
Article 3(63) [1] and whether the portfolio is its Provider.

**Rule.** When the portfolio is a **Deployer** of a vendor
GPAI model rather than its Provider, the portfolio's
obligations are Deployer-side (Art. 26 [1] for high-risk
deployment; Art. 50 [1] transparency where applicable). The
ledger's `role` field (`provider` / `deployer` / `both`) is
required.

**Rule.** Territorial scope is a gate: a workload that is out
of territorial scope per Art. 2 [1] records that fact with
evidence (named user-population, named market, named output
destination) and is classified "out-of-scope", not minimal-
risk.

### 2.4 Classification entry template

Every ledger entry is a row with this shape.

```yaml
classification_id: <ulid>
workload:
  name: <string>                       # e.g. "fraud-scorer-v4 / online-scoring"
  model_version: <string>
  surface: <string>
  region_served: [<string>]            # e.g. ["us-east-1", "eu-west-1"]
  user_population: <string>            # "EU and US end-users"; "US-only employees"; etc.
role: provider | deployer | both
territorial_scope:
  in_scope: true | false
  evidence: <string>                   # named market, user population, output destination
proposed_tier: prohibited | high-risk | limited-risk | minimal-risk | out-of-scope
tier_rationale:
  trigger_clause: <string>             # "Article 6(2) via Annex III(5)(b) — credit scoring"
  evidence: <string>                   # concrete facts supporting the trigger
gpai_axis: not-gpai | gpai | gpai-with-systemic-risk
gpai_rationale:
  is_gpai: true | false
  is_portfolio_provider: true | false
  training_flops_order_of_magnitude: <string | n/a>  # e.g. "1e23", "1e25"
  trigger_clause: <string | n/a>       # Chapter V / Art. 51
obligations:                           # engineering-side obligation map (§2.5)
  - name: <string>
    article: <string>                  # e.g. "Art. 10 — data governance"
    implementation_pointer: <string>   # datasheet-for-datasets entry; SLO instance ID; model-card section
    status: not-started | in-progress | implemented | verified
    owner: <role + person>
    due_date: <iso-8601 | n/a>
risk_register_entries: [<risk_id>]     # exercise-01 cross-references
model_card: <string | n/a>             # exercise-03 artefact ID
pre_launch_gate_status: <string>       # exercise-04 status
legal:
  reviewer: <string>
  signoff: true | false
  signoff_date: <iso-8601 | n/a>
conformance_level: L0 | L1 | L2
last_reviewed: <iso-8601>
next_review: <iso-8601>
```

**Rule.** `tier_rationale.trigger_clause` cites an Article /
Annex of the Act [1] by number. "High-risk because it affects
customers" is not a trigger clause; "Article 6(2) via Annex III
point 5(b) (credit-worthiness evaluation of natural persons)"
is.

**Rule.** `legal.signoff: true` is required before the entry
can reach `L1` (§2.9); the engineering-side proposal can sit
at `L0` while awaiting legal review but must not be used by
the pre-launch gate.

### 2.5 Engineering-side obligation map

For each risk tier, a fixed list of which Act obligations
translate into which engineering artefacts. The map is the
ledger's load-bearing operationalisation: an obligation listed
here is one an engineer owes a concrete artefact for, not a
prose promise.

**High-risk (Article 6 [1]) — the heavy stack.**

| Act article [1] | Obligation (summary) | Engineering artefact | Source exercise |
|---|---|---|---|
| Art. 9 | risk management system | risk register entries covering the workload at `L1`; residual-grade rationale cited | exercise-01 |
| Art. 10 | data governance (training / validation / testing data) | datasheet-for-datasets for every corpus used | exercise-03 §2.4 |
| Art. 11 + Annex IV | technical documentation | model card at `L1`; Annex-IV crosswalk appendix | exercise-03 §2.5 |
| Art. 12 | logging | operational logs retained ≥ named retention period; log schema documented in model card | exercise-03 §2.5; mod-405 platform |
| Art. 13 | transparency to users | user-facing disclosure; in-app label; model-card excerpt published | exercise-03 §2.7 |
| Art. 14 | human oversight | named oversight hook (reviewer queue, override button, pause switch); drill under mod-408 exercise-03 | exercise-04 §2.5; mod-408 exercise-03 |
| Art. 15 | accuracy, robustness, cybersecurity | mod-406 eval report with required slices; `quality`/`drift`/`calibration`/`safety` SLOs at mod-408 exercise-01 §2.11 `L1`; OWASP ML / MITRE ATLAS tagged controls on the risk register | mod-406 exercise-01; mod-408 exercise-01; this-mod exercise-01 |
| Art. 16–22 | provider duties post-market | post-market monitoring plan; serious-incident reporting path | exercise-04 §2.7; mod-408 exercise-04 |
| Art. 26 | deployer duties (when applicable) | deployer-side logs; staff training record; Fundamental Rights Impact Assessment (Art. 27 [1]) where in scope | exercise-04 §2.5 |
| Art. 49 | registration in EU database (where applicable) | entry in the EU high-risk AI database; link stored on the classification entry | legal / compliance |

**Limited-risk (Article 50 [1]) — transparency stack.**

| Act article [1] | Obligation | Engineering artefact |
|---|---|---|
| Art. 50(1) | disclose AI interaction to natural persons | UX-level disclosure; model-card section; platform-level flag |
| Art. 50(2) | mark AI-generated / manipulated content | content-watermarking or metadata marker; model-card section |
| Art. 50(3) | inform natural persons of emotion-recognition / biometric categorisation (where used) | consent-and-notice UX; model-card section |

**GPAI (Chapter V [1]).**

| Act article [1] | Obligation | Engineering artefact |
|---|---|---|
| Art. 53(1)(a) | technical documentation for the GPAI model | model card at `L1` + GPAI technical dossier |
| Art. 53(1)(b) | information for downstream providers | provider-facing documentation; training-data-type disclosure |
| Art. 53(1)(c) | policy to comply with Union copyright law | copyright-compliance policy; filtering evidence in corpus datasheets |
| Art. 53(1)(d) | public summary of training data | public training-data summary following Commission template <!-- needs-research: confirm template format published by the AI Office --> |
| Art. 55 (systemic risk only) | adversarial model evaluation; serious-incident reporting | red-team report; systemic-risk assessment; SIR path |

**Minimal-risk.** No Act-specific obligations beyond general
org Responsible-AI policy; still appears in the ledger for
portfolio visibility and for trigger-review on scope change.

**Rule.** Each obligation's `implementation_pointer` is a
concrete artefact. "Data governance implemented" is not a
pointer; "`platform-features / feature-pipeline-v7 / corpus-
A / datasheet-v2.1`" is.

### 2.6 Decision procedure

The engineering classifier walks six steps per workload, in
order. The procedure is designed so that a staff engineer plus
a legal reviewer can complete it in 30 minutes for a known
workload and 1 hour for a new workload.

1. **Is it an AI system under Art. 3(1) [1]?** If the system
   does not infer from inputs to generate outputs that influence
   environments, it is out of Act scope and is recorded "not an
   AI system"; no further steps.
2. **Is it a GPAI model developed or materially modified by the
   portfolio?** If yes, record `gpai_axis = gpai` and check Art.
   51 [1] systemic-risk threshold; the GPAI obligations attach
   regardless of the primary risk tier.
3. **Is it in territorial scope under Art. 2 [1]?** If no,
   record out-of-scope with evidence and stop. Otherwise
   continue.
4. **Is it prohibited under Art. 5 [1]?** Walk Art. 5 clause by
   clause; if any applies, record `prohibited` and open an
   immediate sunset plan. Otherwise continue.
5. **Is it high-risk under Art. 6 [1]?**
   - 5a. Is it a safety component of an Annex I [1] product?
     If yes, high-risk.
   - 5b. Does it fall within any Annex III [1] use case? If
     yes, apply the Art. 6(3) [1] carve-out check — a system
     is **not** high-risk if it performs a narrow procedural
     task, improves the outcome of a previously completed
     human activity, detects decision patterns without
     replacing human assessment, or performs a preparatory
     task; the carve-out does not apply to biometric Annex III
     systems. Record the carve-out outcome with rationale.
6. **Is it limited-risk under Art. 50 [1]?** Check the Art. 50
   list (chatbots / interactive AI, synthetic / manipulated
   content, emotion recognition and biometric categorisation
   where exposed to natural persons). If yes, record
   `limited-risk`. Otherwise record `minimal-risk`.

**Rule.** Each step's determination is recorded on the entry
with the Article number and the specific fact used (the
workload's user population, the decision type, the modality,
the compute order of magnitude). A step without evidence is
a §2.9 `L0` finding.

### 2.7 Review cadence and governance

- **Default review cadence.** High-risk entries: quarterly.
  Limited-risk entries: semi-annual. Minimal-risk entries:
  annual, with a triggered review on any scope change.
  Prohibited entries should not exist in steady state; if one
  does, it is on an active sunset plan reviewed weekly.
- **Triggered review.** Any of: (a) material change to the
  workload's user population, modality, or decision type; (b)
  a related incident postmortem (mod-408 exercise-04); (c) a
  change in the risk register (exercise-01) that affects the
  entry's trigger evidence; (d) a change in the foundation-
  model vendor (affects `role`); (e) a Commission delegated
  act, implementing act, or AI Office guidance changing a
  threshold or a template used by the ledger; (f) a change in
  the workload's territorial scope.
- **Cross-functional review board.** Quarterly convening of
  legal / compliance, Responsible-AI function, and
  engineering ledger-owner. Inputs: new entries, re-reviewed
  entries, obligations now overdue, high-risk entries whose
  `implementation_pointer`s are not `verified`.
- **Exceptions register.** Workloads where classification is
  provisional (pending legal review, pending Commission
  guidance, pending a scope change) sit here with a mandatory
  resolution date. Expired exceptions block the next quarterly
  review publication.
- **Accountable owner chain.** Every entry has a `owner` (Staff
  ML engineer for the workload) and a `legal.reviewer` (legal
  / compliance). High-risk entries additionally require the
  Responsible-AI function's sign-off.

### 2.8 Portfolio aggregation and reporting

The ledger publishes a quarterly portfolio snapshot:

- **Tier heat map.** Workloads × tier matrix with cell colour
  by count; prohibited count should be zero in steady state.
- **High-risk obligation coverage.** Per high-risk entry, the
  fraction of Art. 9–15 obligations whose `implementation_
  pointer.status` is `verified`. A portfolio-level target is
  set (e.g. "90 % verified on every high-risk entry").
- **GPAI coverage.** Count of GPAI entries and of GPAI-with-
  systemic-risk entries; coverage of Art. 53 and (if any)
  Art. 55 obligations.
- **Deployer / Provider ratio.** Count of entries by `role`;
  used by procurement to prioritise vendor contractual review.
- **Out-of-scope ledger.** Workloads out of territorial scope
  with evidence; separately listed so a scope change
  (e.g. launching a EU region for a previously non-EU workload)
  triggers a re-review.
- **Trend line.** Count of entries per tier over the last four
  quarters; a growing high-risk count without matching
  obligation-coverage growth is itself a portfolio issue
  (meta-risk; register entry in exercise-01 under category 8
  `compliance-and-legal`).

### 2.9 Conformance levels

| Level | Classification | Rationale | Obligation map | Legal | Portfolio inclusion |
|---|---|---|---|---|---|
| **L0** | proposed tier stated, trigger clause not cited by Article number | evidence asserted without concrete facts | obligations named only | legal reviewer named, not yet signed | not portfolio-rolled |
| **L1** | proposed tier with Article-level trigger (Art. 5 / Art. 6(1) / Art. 6(2) via Annex III point / Art. 50 / minimal / out-of-scope); carve-out check documented where relevant | `tier_rationale.evidence` cites concrete facts (user population, decision type, modality) | each listed obligation has an `implementation_pointer` and a `status` | `legal.signoff: true` with date | rolled into §2.8 snapshot |
| **L2** | `L1` plus a legal-confirmed Annex-IV crosswalk for high-risk, or Commission-template summary for GPAI | `L1` plus evidence linked to specific user flows and specific SLO / eval / model-card artefacts | `L1` plus ≥ 80 % of listed obligations in `verified` status with evidence < 90 days old | `L1` plus Responsible-AI function sign-off | `L1` plus inclusion in the quarterly snapshot's "exemplar" set |

`L1` is the standard for all classifications in steady state.
`L0` is honest only during the first 30 days after initial
classification or during a triggered review. `L2` is required
for high-risk entries before the pre-launch gate (exercise-04)
can approve a launch into the EU.

### 2.10 Worked instantiation — `MidscaleSaaS` classification

> The organisation profile, team names, and classification
> values below are **scaffolded illustrative values** for
> pedagogical use. They reflect how an engineering team would
> prepare the classification facts for legal; they are **not**
> legal determinations. Do not cite them as legal advice.

**Scaffold org (`MidscaleSaaS`).** Three product ML teams
(`fraud`, `search`, `support-triage`), two shared services
(`platform-features`, `platform-eval`), one research team
(`research`). Target regions: `us-east-1`, `eu-west-1`. The EU
region exists so part of the portfolio is in territorial scope
per Art. 2 [1].

**Entry C-001 — `fraud-scorer v4 / online-scoring`.**

- Workload: scores transactions for fraud likelihood; output
  used by operations teams to triage reviews; some outputs feed
  automated account-action decisions (freeze, step-up
  authentication).
- Role: provider (portfolio builds the model) and deployer (on
  own operational pipeline).
- Territorial scope: in scope for EU users on the EU surface.
- Steps 1–3: AI system (yes); not GPAI; in scope.
- Step 4 (Art. 5 [1]): no prohibited practice applies —
  transaction fraud scoring is not social scoring; account
  action is risk-based not based on "evaluation or
  classification of natural persons over time based on social
  behaviour or personal characteristics".
- Step 5 (Art. 6 [1]): not Annex I; Annex III point 5(b) [1]
  (credit-worthiness evaluation of natural persons or
  establishing their credit score) — evaluate whether fraud
  scoring that gates account-level action counts as credit-
  worthiness evaluation. **Proposed tier: high-risk (pending
  legal review).** Carve-out (Art. 6(3) [1]) likely does not
  apply — the automated account-action pathway is not a
  "narrow procedural task" and does not merely "detect decision
  patterns".
- Trigger clause: Article 6(2) via Annex III point 5(b) [1].
- GPAI axis: not-gpai.
- Obligations map: full Art. 9–15 [1] + Art. 10 data governance
  with datasheet; Art. 11 technical docs via model card (`L1`);
  Art. 12 logging retention ≥ required period; Art. 13
  disclosure to users; Art. 14 human-oversight — reviewer-
  queue hook before automated account action; Art. 15 accuracy
  reported per slice via mod-406 eval.
- Risk-register links: R-002 (fairness slice), R-007 (EU AI
  Act high-risk obligations).
- Legal reviewer: named; signoff pending.
- Conformance: `L0` (pending signoff); target `L2` before
  EU-region launch.

**Entry C-002 — `search / ranker-inference v12 / online-
ranking`.**

- Workload: ranks items in a product-search result; output is
  the sorted result list shown to the user.
- Role: provider and deployer.
- Territorial scope: in scope (EU users on EU surface).
- Steps 1–3: AI system (yes); not GPAI; in scope.
- Step 4 (Art. 5 [1]): no.
- Step 5 (Art. 6 [1]): not Annex I; not Annex III (product
  search ranking is not among the eight Annex III categories).
- Step 6 (Art. 50 [1]): no — not an interactive conversational
  agent, not generating or manipulating synthetic content for
  disclosure purposes, no emotion recognition or biometric
  categorisation.
- Proposed tier: minimal-risk.
- Trigger clause: n/a (none of Articles 5 / 6 / 50 applies).
- GPAI axis: not-gpai.
- Obligations map: none Act-specific; voluntary adherence to
  the Union AI Pact; continues to carry portfolio-wide
  Responsible-AI obligations.
- Conformance: `L1` once legal signs off.

**Entry C-003 — `support-triage / assistant-inference v2 /
chat`.**

- Workload: generative AI assistant used by end-users in a
  support surface; the assistant converses in natural language
  and may call tools (ticket-update, article-lookup).
- Role: deployer of a vendor foundation model via the gateway;
  provider of the surrounding system.
- Territorial scope: in scope.
- Steps 1–3: AI system (yes); the foundation model is GPAI but
  the portfolio is its **deployer**, not provider; the end-
  system itself is not the GPAI model (record vendor-of-record
  and the deployer relationship).
- Step 4 (Art. 5 [1]): no.
- Step 5 (Art. 6 [1]): not Annex I; not Annex III (support
  chat is not among the eight categories). Carve-out question
  does not arise.
- Step 6 (Art. 50 [1]): yes — Art. 50(1) applies, the assistant
  interacts with natural persons and must disclose its AI
  nature; Art. 50(2) applies if content synthesis (generated
  summaries, responses) is presented, with appropriate
  marking.
- Proposed tier: limited-risk.
- Trigger clause: Art. 50(1) and Art. 50(2) [1].
- GPAI axis: not-gpai for the portfolio-owned system (the
  foundation model is GPAI but the portfolio is its
  deployer); record `gpai_vendor_of_record` for the vendor
  so procurement tracks the vendor's Chapter-V stance.
- Obligations map: Art. 50(1) in-UX disclosure; Art. 50(2)
  content labelling; Art. 26 [1] deployer duties where the
  assistant is used for anything that touches a high-risk
  deployer flow; Fundamental Rights Impact Assessment (Art.
  27 [1]) not required unless the chat becomes a high-risk
  decision surface.
- Risk-register links: R-001 (safety-and-harm), R-003 (prompt-
  injection), R-006 (vendor concentration).
- Conformance: `L1` on legal signoff.

**Entry C-004 — `platform-features / feature-pipeline v7 /
batch-refresh`.**

- Workload: offline feature pipeline producing features
  consumed by downstream models (C-001, C-002, C-003).
- Role: provider (portfolio builds it); not a user-facing AI
  system by itself.
- Territorial scope: in scope (downstream systems serve EU
  users).
- Step 1 (Art. 3(1) [1]): the pipeline is not itself an AI
  system producing outputs that influence environments; it is
  data infrastructure. Record "not an AI system in its own
  right".
- Proposed tier: n/a (not in Act scope as a standalone AI
  system); appears in the ledger to anchor Art. 10 [1] data-
  governance obligations whose implementation (the dataset
  datasheets) is this pipeline's artefact when consumed by
  C-001.
- Conformance: `L1` (not-in-scope entry with evidence).

**Entry C-005 — `research / inhouse-foundation-model-pretrain
v0.5`.**

- Workload: research-stage pretraining of a candidate
  foundation model on mixed public and licensed-corpora text;
  not yet deployed to any user-facing surface.
- Role: provider (portfolio develops the model).
- Territorial scope: once deployed, likely in scope; during
  research, no users yet.
- Step 2 (GPAI check): training-compute order-of-magnitude is
  currently ≈ 10^23 FLOPs (illustrative). Below the Art. 51
  systemic-risk threshold (currently 10^25 FLOPs under the
  Act text, subject to Commission delegated acts) <!-- needs-research: confirm Art. 51 compute threshold has not been revised -->.
  The model is GPAI if it displays significant generality
  under Art. 3(63) [1]; researcher-designed general-purpose
  text model → likely GPAI.
- Proposed tier: minimal-risk (standalone, not yet deployed);
  but GPAI axis `gpai` applies once released.
- Trigger clause: Art. 3(63) [1] + Chapter V [1] (on release).
- Obligations map (on release): Art. 53(1)(a)–(d) [1]; Art.
  55 [1] does not apply unless FLOPs threshold is reached
  (currently not).
- Risk-register links: R-004 (training-data PII contamination),
  R-010 (copyright-compliance policy for Art. 53(1)(c) [1]).
- Conformance: `L0` (pre-release); target `L1` at release-
  readiness gate.

### 2.11 Jurisdictional pointer appendix

The ledger is EU-AI-Act-centric. The appendix lists parallel
regimes for workloads that may trigger them, as **pointers
only**; each gets its own ledger under a comparable shape when
the portfolio enters that jurisdiction materially:

- UK AI regulatory framework (principle-based, sector-led).
- US federal and state frameworks (NIST AI RMF [3] is the
  portfolio's primary governance substrate; state-level
  automated-decisioning statutes — e.g. Colorado SB24-205, NYC
  AEDT — apply by sector / geography).
- OECD AI Principles and the Council of Europe Framework
  Convention on AI (ratified parties' implementations may
  attach).

These are **not** part of this ledger's conformance; they are
tracked so a scope change triggers a stand-up of the matching
ledger.

---

## Implementation

The deliverable is **the classification ledger + the worked
`MidscaleSaaS` entries + the obligation map + the conformance
ladder + the quarterly snapshot spec**. Step-by-step execution
for a learner:

1. Pin §2.1 vocabulary and §2.2 scope / non-goals so every
   classification author writes against the same definitions
   before a single entry is drafted; note the
   "engineering-side classification, not legal determination"
   stance.
2. Enumerate the §2.3 tier taxonomy with triggering Articles /
   Annexes of the EU AI Act [1].
3. Publish the §2.4 entry template.
4. Publish the §2.5 engineering-side obligation map for each
   tier; each obligation maps to an engineering artefact owned
   by an identifiable exercise / module.
5. Publish the §2.6 six-step decision procedure.
6. Publish the §2.7 review cadence and governance.
7. Publish the §2.8 portfolio aggregation snapshot.
8. Publish the §2.9 conformance ladder.
9. Walk §2.10's worked entries — covering at least one high-
   risk (proposed), one minimal-risk, one limited-risk, one
   GPAI-adjacent, and one out-of-scope.
10. Publish the §2.11 jurisdictional pointer appendix for
    non-EU regimes.

---

## 3. Validation steps

A finished ledger passes all of these checks before publication:

- [ ] §2.1 vocabulary pins AI system, Provider, Deployer, Risk
      tier, Annex III use case, Annex I product, GPAI model,
      GPAI with systemic risk, Territorial scope.
- [ ] §2.2 scope and ≥ four non-goals named (final legal
      determination, non-EU jurisdictional analysis, contract
      drafting, per-model obligation implementation).
- [ ] §2.3 enumerates all four tiers plus the GPAI axis with
      triggering Articles / Annexes.
- [ ] §2.4 entry template carries workload identity, role,
      territorial scope, proposed tier with Article-level
      trigger, GPAI axis, obligations with pointers, risk-
      register cross-references, legal signoff, conformance
      level.
- [ ] §2.5 obligation map maps high-risk, limited-risk, and
      GPAI obligations to engineering artefacts (datasheet,
      model card, SLO, log retention, oversight hook, eval
      report).
- [ ] §2.6 decision procedure is six steps in order, with Art.
      5 / Art. 6 / Art. 50 / Art. 3(63) / Art. 51 covered.
- [ ] §2.7 cadence names per-tier defaults, triggered reviews,
      cross-functional review board, exceptions register.
- [ ] §2.8 snapshot spec names tier heat map, high-risk
      obligation coverage, GPAI coverage, Deployer / Provider
      ratio, out-of-scope ledger.
- [ ] §2.9 conformance levels `L0 / L1 / L2` defined across
      five dimensions (classification, rationale, obligation
      map, legal, portfolio inclusion).
- [ ] §2.10 worked entries cover at least one of each: high-
      risk, limited-risk, minimal-risk, GPAI-related, and an
      in-portfolio but not-an-AI-system case.
- [ ] Every entry's `tier_rationale.trigger_clause` cites an
      Article / Annex of the Act [1] by number.
- [ ] High-risk entries carry an Annex-IV [1] crosswalk pointer
      at `L2`.

**Reviewer check — ask the author three cold questions:**

- *"A new fraud-scorer surface launches in the EU next quarter.
  Which obligations are blocking?"* (Tests that §2.5's high-
  risk obligation map and §2.9's `L2`-for-high-risk requirement
  are understood: Art. 9–15 implementation pointers must be
  `verified`; the datasheet and model card must be `L1`; the
  reviewer-queue oversight hook must be drill-tested.)
- *"The `support-triage` team argues the assistant is not an AI
  system because it only calls a vendor model. Is that
  defensible?"* (Tests that §2.1's AI-system definition and
  §2.4's role field are understood: the surrounding system
  with tool-calling behaviour is an AI system; the portfolio is
  deployer of the GPAI model and provider of the end-system;
  the ledger records both.)
- *"The research team trains a GPAI model at 10^24 FLOPs. Which
  axis applies?"* (Tests that §2.3 GPAI axis and §2.1 GPAI-
  with-systemic-risk thresholds are understood: GPAI under
  Art. 3(63) [1] applies; Art. 51 [1] systemic-risk threshold
  does not apply until 10^25 FLOPs per current Act text;
  Chapter V obligations apply, Art. 55 [1] does not.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing ledger is ≥ 2 on every row
and ≥ 22 total out of 33.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 4 non-goals | plus "engineering input, not legal determination" stance |
| **Vocabulary** | not pinned | pinned, no Provider / Deployer | pinned, all tier terms + Provider / Deployer / Territorial | plus Annex III use cases and GPAI thresholds |
| **Tier taxonomy** | ≤ 2 tiers | 3 tiers | all 4 tiers plus GPAI axis | plus out-of-scope tier with Art. 2 evidence rule |
| **Entry template** | partial | ≥ 7 fields | all template fields + implementation pointers + legal signoff | plus cross-references to risk register and model card |
| **Obligation map** | tier → obligation list only | obligations named | obligations map to engineering artefacts for high-risk + limited-risk + GPAI | plus post-market obligations and deployer duties (Art. 26) |
| **Decision procedure** | 3 steps | 4 steps | 6 steps in the Act order + carve-out check | plus GPAI compute threshold step |
| **Review cadence** | absent | per-tier only | per-tier + triggered + cross-functional board + exceptions | plus accountable-owner chain with legal reviewer named |
| **Portfolio aggregation** | per-entry list | tier counts only | tier heat map + obligation coverage + Deployer / Provider ratio | plus out-of-scope ledger and trend line |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus `L2` required for high-risk pre-launch |
| **Worked instantiation** | one entry | one tier | ≥ 4 tiers plus GPAI | plus a "not an AI system" entry and a research-stage entry |
| **References** | absent | the Act text only | EU AI Act [1] plus NIST AI RMF [3] crosswalk | plus pointers to Commission guidance / AI Office |

Reviewer heuristics — reject on sight if:

- The proposed tier is stated without citing an Article /
  Annex of the Act [1].
- An obligation is listed without an `implementation_pointer`
  and `status`.
- The decision procedure omits the Art. 6(3) [1] carve-out
  check for an Annex III [1] workload.
- The ledger presents itself as a legal determination rather
  than as engineering input.
- The GPAI axis is conflated with the risk tier (a GPAI model
  is placed into "high-risk" or "limited-risk" instead of
  carrying GPAI as a parallel axis).
- Territorial scope is assumed in-scope with no evidence
  (workload serves EU → yes; non-EU-only workload
  misclassified as "minimal-risk" instead of "out-of-scope").
- A `deployer` of a vendor foundation model has GPAI
  Chapter-V obligations attached to it as if it were the
  provider.

---

## 5. Common mistakes

- **Treating the ledger as a legal determination.** The ledger
  describes itself as compliance; legal / compliance is left
  with no distinguishable role, and when a determination is
  later revised, the ledger drifts out of date. Fix: §2.2 and
  §2.4 — `legal.signoff` is the determination; the ledger is
  engineering input.
- **Tier by intuition.** Author assigns "high-risk" because the
  workload "sounds important" rather than tracing to an
  Article / Annex. Fix: §2.4 rule — `tier_rationale.trigger_
  clause` cites an Article by number.
- **Carve-out omitted.** An Annex III [1] workload is
  classified high-risk without checking Art. 6(3) [1]; or a
  procedural-task workload is classified high-risk when the
  carve-out applies. Fix: §2.6 step 5b.
- **GPAI conflated with risk tier.** A GPAI model is placed in
  "high-risk" instead of the GPAI axis, or a non-GPAI system
  deploying a GPAI model gets Chapter V applied to it. Fix:
  §2.3 — tier and GPAI axis are independent.
- **Deployer / Provider roles not distinguished.** A workload
  that is deployer of a vendor model gets Art. 53 [1]
  obligations attached to it. Fix: §2.1 Provider vs Deployer;
  §2.4 `role` field.
- **Obligations without implementation pointers.** "Art. 10
  data governance — implemented" with no pointer to a
  datasheet. Fix: §2.5 rule — each obligation has a concrete
  artefact pointer.
- **Out-of-scope not distinguished from minimal-risk.** A
  workload that never touches the EU is tagged minimal-risk;
  on a later EU-region launch, nothing triggers reclassification.
  Fix: §2.3 out-of-scope tier; §2.7 triggered review on scope
  change.
- **Annex III sub-point omitted.** "Annex III" is cited without
  the point number; two classifications sharing "Annex III"
  cannot be compared, and the Art. 6(3) [1] carve-out check is
  ambiguous. Fix: §2.4 rule — trigger cites the Annex III
  point (e.g. "Annex III point 5(b)").
- **Fundamental Rights Impact Assessment misapplied.** Art. 27
  [1] FRIA is attached to every high-risk entry; it is applied
  to deployers in specific contexts. Fix: §2.5 note — FRIA is
  deployer-side under Art. 27 [1] and applies only in named
  contexts.
- **GPAI Article 55 confused with Article 53.** Author attaches
  Art. 55 adversarial evaluation obligations to every GPAI
  entry. Fix: §2.3 — Art. 55 [1] attaches only to GPAI with
  systemic risk (Art. 51 [1] threshold).
- **GPAI compute threshold left out of evidence.** The ledger
  classifies a model as GPAI-with-systemic-risk by intuition.
  Fix: §2.4 `gpai_rationale.training_flops_order_of_magnitude`
  is required for the axis determination.
- **Transparency obligations for chatbot omitted.** An
  interactive AI assistant surface is classified minimal-risk
  because it is not Annex III. Fix: §2.6 step 6 — Art. 50 [1]
  attaches to interactive AI regardless of Annex III status.
- **No post-market obligations.** High-risk entries list Art.
  9–15 obligations but omit post-market monitoring, serious-
  incident reporting, and the EU-database registration. Fix:
  §2.5 full high-risk stack includes Art. 16–22, Art. 26, and
  Art. 49 as applicable.
- **Research-stage GPAI not pre-registered.** A pretraining run
  with no user-facing deployment is left out of the ledger
  entirely. Fix: §2.10 C-005 — pre-release GPAI sits in the
  ledger with `L0`, moves to `L1` at release-readiness.
- **Ledger stale.** No triggered-review mechanism; a vendor
  change or a Commission delegated act is not reflected. Fix:
  §2.7 triggered review clauses.
- **Non-EU regimes imported wholesale.** Author tries to cover
  UK and US rules in the same ledger; it becomes
  ungovernable. Fix: §2.11 pointer appendix; parallel ledgers
  for parallel regimes.

---

## 6. References

- [1] EU AI Act — Regulation (EU) 2024/1689 of the European
  Parliament and of the Council laying down harmonised rules
  on artificial intelligence (Artificial Intelligence Act).
  The primary legal text for every classification in this
  solution. Article citations throughout §2.1–§2.11 (Art. 2
  territorial scope; Art. 3 definitions; Art. 5 prohibited
  practices; Art. 6 high-risk classification; Art. 6(3)
  carve-out; Annex I products; Annex III use cases; Art. 9–15
  high-risk provider obligations; Art. 16–22 post-market
  obligations; Art. 26–27 deployer duties and FRIA; Art. 49
  EU database registration; Art. 50 transparency; Art. 51
  GPAI systemic risk threshold; Chapter V / Art. 53 GPAI
  provider obligations; Art. 55 GPAI-with-systemic-risk
  obligations).
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- [2] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The portfolio's primary governance
  substrate; the ledger's `obligations` fields map to NIST AI
  RMF MANAGE and MEASURE bindings in exercise-01.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- [3] OWASP Machine Learning Security Top 10 — official
  project. Used for the Art. 15 [1] cybersecurity obligation's
  evidence (OWASP ML Top 10 controls on high-risk workloads).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [4] MITRE ATLAS — Adversarial Threat Landscape for AI
  Systems. Complementary threat taxonomy used for Art. 15 [1]
  robustness evidence on high-risk workloads.
  <https://atlas.mitre.org/>
- Related: exercise-01 (portfolio AI risk register with NIST
  AI RMF) — this ledger's trigger clauses feed category 8
  (`compliance-and-legal`) register entries; Art. 10 data-
  governance, Art. 14 oversight, and Art. 15 cybersecurity
  obligations become register entries in categories 3, 6, 4.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-01-portfolio-ai-risk-register-with-nist-rmf/SOLUTION.md`
- Related: exercise-03 (org-standard model card and datasheet)
  — the model card is the primary engineering artefact for
  Art. 11 [1] technical documentation; the datasheet-for-
  datasets is the primary artefact for Art. 10 [1] data
  governance.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-03-org-standard-model-card-and-datasheet/SOLUTION.md`
- Related: exercise-04 (pre-launch review gate charter) — the
  gate consumes the ledger's `L1` / `L2` classification and
  requires `L2` for every high-risk workload launching into
  the EU.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-04-pre-launch-review-gate-charter/SOLUTION.md`
- Related: mod-406 exercise-01 — Org-Scope Offline Eval
  Harness Standard. Provides the eval-report pointers used as
  evidence for Art. 15 [1] accuracy obligations.
  `modules/mod-406-cross-team-eval-and-experimentation/exercise-01-org-scope-eval-harness-standard/SOLUTION.md`
- Related: mod-408 exercise-01 — ML SLI / SLO Standard
  Catalogue. Provides the SLO instances used as evidence for
  Art. 15 [1] accuracy and robustness obligations and Art.
  12 [1] logging retention periods.
  `modules/mod-408-portfolio-reliability-and-incident-command/exercise-01-ml-sli-slo-standard-catalogue/SOLUTION.md`
- Learning file:
  `lessons/mod-409-responsible-ai-at-portfolio-scope/exercises/exercise-02-eu-ai-act-portfolio-classification.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
