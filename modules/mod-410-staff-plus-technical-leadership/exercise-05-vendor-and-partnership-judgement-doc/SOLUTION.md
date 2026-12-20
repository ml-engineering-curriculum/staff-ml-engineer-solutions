# Exercise 05 — Vendor and Partnership Judgement Doc (Solution)

Reference solution for
`lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-05-vendor-and-partnership-judgement-doc.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **vendor and
partnership judgement doc** — a single, versioned artefact a
Staff+ ML engineer owns that sequences, scores, and governs
every live vendor relationship and inter-team partnership the
ML portfolio depends on over a four-to-six quarter horizon.
The problem the exercise targets is specific. ML portfolios
accumulate third-party exposure (foundation-model APIs,
inference-platform vendors, data-labelling vendors, eval /
judge vendors, feature-store vendors, hosting providers) and
inter-team partnerships (the peer platform team, the security
team, the data team, the trust-and-safety team) without ever
publishing *one* document that says: here is what we rely on,
here is what each provider owes us, here is what we owe them,
here is the risk posture, and here is what we do if a
provider fails. The judgement doc closes that gap.

The document is **not** a build-vs-adopt decision for a single
component (that is mod-405 exercise-01), **not** a vendor
procurement contract (that is Legal and Procurement), and
**not** an inter-team working agreement (that is mod-401
exercise-03). It is the portfolio-scope *meta-document* that
composes those other artefacts into a single, reviewable
judgement — a Staff+ engineer's standing answer to the
question *"what third parties and partners are we relying on,
why, and what happens when any one of them fails?"*

The reference answer does three things:

- Fixes a **judgement-doc shape** (header + scope + vocabulary +
  relationship register + per-relationship rows + risk posture +
  exit-plan register + governance block + cadence + conformance
  level) that the Staff+ engineer owns and
  re-reads every two weeks, republishes every quarter, and
  presents at a portfolio-review gate.
- Walks a **worked instantiation** on the `MidscaleSaaS`
  scaffold used across this module's companions — a mid-sized
  SaaS ML portfolio with assistant, fraud, ranking, and
  retrieval workloads sharing a foundation-model gateway —
  over an `H+0 … H+18` month horizon.
- Supplies a **rubric and reviewer-question list** a Staff
  peer, an engineering director, a security partner, and a
  procurement partner can each score in 30 minutes, plus an
  explicit NIST AI RMF GOVERN binding so the doc is the
  portfolio's living third-party-risk accountability artefact.

> The judgement doc's success criterion is boring. If a
> foundation-model vendor announces a 30-day deprecation of
> the model class the portfolio's assistant workload depends
> on, and a Staff+ peer who did not author the doc can open
> it, find the exit plan for that vendor, read the
> prerequisites, and start executing without re-interviewing
> the author, the doc works. If the same reader has to
> interview three people to reconstruct which workloads depend
> on the vendor and what the fallback is, the doc is missing
> its spine.

This solution is bound to the portfolio standards defined
elsewhere in the staff-ML curriculum:

- **mod-401 exercise-03 (Staff / EM partnership contract)**
  supplies the inter-team partnership template that the
  judgement doc's partnership rows compose, not re-author.
- **mod-405 exercise-01 (build-vs-adopt rubric)** supplies the
  per-component decision rationale the judgement doc cites,
  not re-derives, when a row's provider is a vendor.
- **mod-406 exercise-02 (judge policy)** supplies the eval
  binding each vendor whose output enters a user-facing path
  must be scored against.
- **mod-407 exercise-04 (CFO-readable TCO)** supplies the
  cost posture and the walk-away-cost field for each vendor
  row.
- **mod-408 exercise-01 (SLO catalogue)** supplies the SLO
  families the vendor row's `delivers_sla` claim binds to;
  **exercise-02 (severity matrix)** supplies the severity
  classes the exit-plan trigger references; **exercise-03
  (drill cadence)** supplies the vendor-failure scenario the
  judgement doc's exit plan is drilled against.
- **mod-409 exercise-01 (risk register)** carries the third-
  party-risk entries the judgement doc feeds into; **exercise-
  04 (pre-launch gate)** blocks launches that depend on an
  un-exited high-risk vendor.
- **mod-410 exercise-01 (roadmap)** sequences vendor-migration
  workstreams the judgement doc sources; **exercise-02 (RFC
  portfolio)** carries the per-adoption RFCs the judgement
  doc's rows link to.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the doc)

- **Judgement doc.** The versioned, portfolio-scope document
  that composes every live vendor relationship and inter-team
  partnership into one reviewable artefact. Not a vendor
  shortlist. Not a procurement record. Not a per-component
  decision doc. A judgement doc earns its name only if it
  names each relationship's **dependency surface**, **risk
  posture**, and **exit plan**, and binds each to the
  portfolio standards it draws from.
- **Relationship.** A single third-party or inter-team
  dependency the ML portfolio relies on. Two shapes:
  **vendor** (an external paid or free third-party provider)
  and **partnership** (an internal peer team whose work the
  portfolio depends on at a bounded contract level, not a
  shared-codebase level). Each relationship is one row in
  §2.4's register.
- **Dependency surface.** The specific portfolio workloads,
  SLOs, workstreams, and governance artefacts that depend on
  the relationship. Enumerated so a reader can answer
  *"if this provider fails, what breaks?"* in a single read.
- **Risk posture.** The per-relationship risk classification
  across **supply-chain-integrity** (OWASP ML Top 10 ML06;
  MITRE ATLAS AML.T0010), **output-integrity** (OWASP ML09),
  **availability** (SLO-binding; mod-408), **cost** (walk-
  away-cost; mod-407), and **governance** (NIST AI RMF
  GOVERN 6). Not a single score; five axes.
- **Exit plan.** The documented procedure for leaving a
  relationship. Has a **trigger** (what event invokes it),
  **prerequisites** (what must be true before it is
  executable), a **runbook** (the steps), and a **last-
  drilled-at** timestamp. An exit plan without a last-
  drilled-at is aspirational, not operational.
- **Walk-away cost.** The engineering effort + revenue-at-
  risk + wall-clock duration the portfolio would pay to exit
  the relationship on the 30-day horizon the worst-case
  vendor-deprecation announcement forces.
- **Lock-in surface.** The specific API shape, model
  fingerprint, data format, or operational practice that
  binds the portfolio to this provider and inflates walk-
  away cost. Named so it is visible before it is paid for.
- **Shadow dependency.** A dependency that is not in the
  register but that a workload relies on anyway (a model
  version pinned in a notebook; a free-tier API someone's
  test harness calls; a Slack bot a runbook depends on).
  §2.10's CI check surfaces these.
- **NEGOTIATE.** A relationship row the author wants to list
  but has not confirmed with the vendor contact, the
  procurement partner, the security partner, or the
  partner-team lead. Legitimate in a draft; blocks
  publication.

### 2.2 Scope and non-goals

**In scope.**

- A portfolio-scope register of every vendor and every
  inter-team partnership the ML portfolio depends on at a
  non-trivial level ("non-trivial" = §2.4 inclusion rule).
- Per-relationship risk posture, dependency surface, lock-in
  surface, and exit plan.
- A `third-party-risk` cross-cut the doc feeds into the risk
  register (mod-409 exercise-01).
- A vendor-failure drill cadence and the pointer to the
  drill scenario (mod-408 exercise-03) the exit plans are
  stress-tested under.
- A conformance ladder (§2.11) so a workload cannot claim
  dependence on a listed vendor until the row reaches `L1`,
  and cannot be classified `user-facing-inference` without
  the row at `L2`.

**Non-goals.**

- Procurement contracts, MSAs, SOWs. Those are owned by
  Legal and Procurement; the judgement doc cites them by
  reference, does not re-author.
- Vendor shortlist / RFP. The shortlist is produced upstream
  of this doc (by mod-405 exercise-01 for a specific
  component); the judgement doc composes the *results*.
- Build-vs-adopt decision for a specific component. That is
  mod-405 exercise-01; its output lands in a row of this doc.
- Per-team working agreement for an inter-team partnership.
  That is mod-401 exercise-03; the judgement doc cites the
  agreement ID, does not re-author.
- Security review of a single vendor. That is the security
  partner's artefact; the judgement doc cites the review ID
  and records its outcome.
- The engineering-management chain's vendor portfolio. The
  Staff+ engineer owns the *ML portfolio's* judgement doc;
  if the broader engineering org has a parent doc, this one
  cites up, not duplicates.
- A static document. The judgement doc is a living artefact
  on the biweekly-reread / quarterly-republication cadence
  (§2.9). A doc republished less often than once per
  quarter is out of scope of the conformance ladder.

### 2.3 Doc shape

The doc is a markdown artefact with a machine-readable YAML
header + seven sections.

**Header (YAML front-matter).**

```yaml
judgement_doc_id: <ulid>
portfolio: <string>                              # e.g. MidscaleSaaS
owner_staff_plus: <string>                       # the Staff+ engineer
owner_role_contract_id: <ulid>                   # mod-401 ex-03 binding
version: <semver>                                # bumped on quarterly republication
published_at: <iso-8601>
horizon:
  active_window: <iso-8601-range>                # the next 4-6 quarters
counts:
  vendors_total: <int>
  vendors_user_facing_inference: <int>
  partnerships_total: <int>
  rows_at_L2: <int>
  rows_at_negotiate: <int>                       # should be 0 at publication
risk_posture_rollup:
  supply_chain_integrity:                        # OWASP ML06; ATLAS AML.T0010
    high: <int>
    medium: <int>
    low: <int>
  output_integrity:                              # OWASP ML09
    high: <int>
    medium: <int>
    low: <int>
  availability:
    high: <int>
    medium: <int>
    low: <int>
  cost:
    high: <int>
    medium: <int>
    low: <int>
  governance:                                    # NIST AI RMF GOVERN 6
    high: <int>
    medium: <int>
    low: <int>
exit_plans:
  total: <int>
  drilled_within_90d: <int>                      # count where last_drilled_at ≤ 90d
  drilled_within_180d: <int>
  undrilled: <int>                               # should be 0 at L2
governance_bindings:
  nist_ai_rmf_function_coverage:
    - GOVERN
    - MAP
    - MEASURE
    - MANAGE
  risk_register_ids: [<ulid>, ...]               # mod-409 ex-01 bindings
  drill_scenario_ids: [<ulid>, ...]              # mod-408 ex-03 bindings
cadence:
  biweekly_reread_last: <iso-date>
  quarterly_republication_next: <iso-date>
conformance_level: L0 | L1 | L2
```

**Body sections.**

1. **Scope and non-goals** — §2.2 copy, trimmed for the
   portfolio.
2. **Vocabulary** — §2.1 copy, trimmed.
3. **Relationship register** — §2.4 the per-row table.
4. **Risk posture** — §2.5 the five-axis rollup + per-row
   risk cells.
5. **Exit plans** — §2.6 the per-row exit-plan index +
   drill cadence.
6. **Shadow-dependency sweep** — §2.7 the enumerated
   discoveries this cycle + closure plan.
7. **Governance** — §2.8 the NIST AI RMF binding, risk-
   register pointers, severity-matrix pointers, review-gate
   log.

### 2.4 Relationship register

The register is a table. One row per relationship. A
relationship is included when any of:

- The portfolio pays the provider (vendor).
- The portfolio relies on the provider's output to meet an
  SLO in the mod-408 catalogue.
- The portfolio relies on the provider's output in a user-
  facing-inference path.
- The portfolio is contractually bound (internal or external)
  to the provider at a published SLA level.
- The portfolio's responsible-AI classification (mod-409
  exercise-01) relies on the provider's attestation, model
  card, or datasheet.

Partnership rows are included under the same bar: a peer
team whose work the portfolio depends on at an SLA level
belongs in the register. The `Platform Team runs Kubernetes
for everyone` partnership does; the `Slack #ask-platform
channel` does not.

**Row schema (one row per relationship).**

| Field | Type | Notes |
|---|---|---|
| `row_id` | ulid | stable |
| `name` | string | the vendor or partner team |
| `kind` | `vendor` \| `partnership` | one of two shapes |
| `provides` | string | what the relationship provides (e.g. "foundation-model API", "feature-store substrate", "labelling capacity") |
| `dependency_surface.workloads` | list\<string> | which portfolio workloads depend on this (e.g. `assistant`, `fraud`, `ranking`) |
| `dependency_surface.slos` | list\<slo_id> | mod-408 SLO families bound to the relationship |
| `dependency_surface.workstreams` | list\<workstream_id> | mod-410 ex-01 workstreams sequencing on it |
| `dependency_surface.governance_artefacts` | list\<ulid> | model cards, datasheets, risk-register entries |
| `integration_mode` | `serve-time` \| `offline` \| `infrastructure-substrate` \| `NEGOTIATE` | how the provider's output enters the portfolio. `serve-time` iff the output flows through an online user-request path (inference-gateway response, online feature-store read, judge verdict on live traffic). `offline` iff the output is consumed only off the request path (training-data-only, offline-eval-only, internal-analytics-only). `infrastructure-substrate` iff the provider carries no model output at all (compute, storage, network, CI/CD). `NEGOTIATE` iff the mode is itself the open question. Enum, not prose; drives the `user_facing_inference` derivation below. |
| `user_facing_inference` | bool | mechanically derived from `dependency_surface.slos` + `integration_mode` per the rule below; stored on the row so §2.10's CI checks (`l2:high-risk-cadence-90d`, `rows:security-review-present`) and the §2.3 header's `vendors_user_facing_inference` count read a single field rather than re-derive. `true` iff a user-facing SLO is bound AND `integration_mode == serve-time`. Required field at `L1`; drives the 90-day drill cadence (§2.5) and the vendor security-review requirement (rule below). |
| `substrate_decision_id` | ulid \| null | mod-405 ex-01 build-vs-adopt decision, if applicable |
| `partnership_contract_id` | ulid \| null | mod-401 ex-03 inter-team contract, if applicable |
| `security_review_id` | ulid \| null | security partner's review, if applicable |
| `legal_contract_ref` | string \| null | MSA / SOW reference; opaque |
| `delivers_sla.availability` | numeric \| null | provider-published availability SLA |
| `delivers_sla.latency_p95_ms` | numeric \| null | provider-published or measured p95 |
| `delivers_sla.breach_credit` | string \| null | credit mechanism on breach |
| `our_fallback.strategy` | `cache` \| `degrade` \| `fail-over-to` \| `outage` | what the portfolio does on breach |
| `our_fallback.fallback_provider` | string \| null | if `fail-over-to`, the row_id of the fallback |
| `risk_posture` | object | §2.5 the five-axis cells |
| `lock_in_surface` | string | the specific bind (API shape, model fingerprint, data format) |
| `walk_away_cost.engineering_weeks` | integer | §2.5's engineering effort estimate |
| `walk_away_cost.revenue_at_risk_usd` | integer | §2.5's revenue-at-risk estimate |
| `walk_away_cost.wall_clock_days` | integer | wall-clock on 30-day-deprecation scenario |
| `exit_plan_id` | ulid | §2.6 pointer; must be set at L1+ |
| `row_level` | `L0` \| `L1` \| `L2` \| `NEGOTIATE` | §2.11 conformance |
| `row_owner` | string | the Staff+ or Senior engineer accountable for this row |

**Rule.** A row cannot reach `L2` without:

- A populated `exit_plan_id` whose `last_drilled_at` is within
  the last 180 days (90 days for `supply-chain-integrity.
  high`, `output-integrity.high`, or `user_facing_inference ==
  true` rows).
- All five `risk_posture` axes populated (not `UNKNOWN`).
- `delivers_sla.availability` either populated or explicitly
  marked `no_published_sla` with a `measured_availability_
  30d` fallback.
- `lock_in_surface` populated with a concrete binding (not
  "general API usage"; the actual endpoint name, model
  fingerprint, or data-format version).
- If `kind == partnership`: `partnership_contract_id`
  populated.
- If `kind == vendor` and `user_facing_inference == true`:
  `security_review_id` populated.

**Rule — derivation of `user_facing_inference`.** The field is
computed mechanically from two structured fields already on
the row (`dependency_surface.slos` + `integration_mode`), so
two reviewers reading the same row produce the same value and
a CI script can recompute it without parsing prose.

- `true` iff **both** hold: (i) at least one `slo_id` under
  `dependency_surface.slos` is tagged `user-facing` in the
  mod-408 ex-01 SLO catalogue; **and** (ii) `integration_mode
  == serve-time`.
- `false` iff `integration_mode ∈ {offline, infrastructure-
  substrate}`, regardless of whether the supported workloads
  are themselves user-facing. An offline labelling vendor
  feeding an online fraud model is still `false`; an internal
  Kubernetes substrate underneath user-facing workloads is
  still `false`.
- `false` also iff no SLO under `dependency_surface.slos` is
  tagged `user-facing`, even when `integration_mode == serve-
  time` (the provider contributes to no user-facing SLO
  budget, so the field is not load-bearing for §2.10's checks).
- `NEGOTIATE` iff `integration_mode == NEGOTIATE` (the serve-
  time-versus-offline mode is itself the open question, e.g.
  an eval-judge whose online-vs-offline deployment is pending);
  such rows block the doc from `L2` per §2.11.

**Rule.** A row at `NEGOTIATE` on publication date blocks the
whole doc from reaching `L2` — the author ships the doc at
`L1` and lists NEGOTIATE rows as explicit draft surface.

### 2.5 Risk posture — five axes

Each row's `risk_posture` is a five-axis cell. Each axis is
`low`, `medium`, `high`, or `UNKNOWN`; `UNKNOWN` blocks `L2`.
Anchors are stated below so two independent Staff reviewers
produce the same score.

**Axis 1: supply-chain-integrity.** Does the relationship
expose the portfolio to the OWASP ML Top 10 ML06 (AI Supply
Chain Attacks) [1] or the MITRE ATLAS AML.T0010 (ML Supply
Chain Compromise) [2] threat?

- `low` — the provider's artefacts the portfolio consumes
  have a published attestation (signed model fingerprint,
  published dataset lineage, SBOM for container images) and
  the portfolio verifies the attestation on ingest.
- `medium` — attestation is published but not verified on
  ingest, OR consumed artefact is versioned but not signed,
  OR the provider's upstream dependencies are not themselves
  attested.
- `high` — no attestation; artefact is consumed by
  reference-to-latest; or the provider's build chain is
  opaque; or the artefact is a model whose training-data
  provenance the provider does not publish.

**Axis 2: output-integrity.** Does the relationship's output
reach a user-facing-inference path such that OWASP ML Top 10
ML09 (Output Integrity Attack) [1] is relevant?

- `low` — output never reaches a user-facing path (dev /
  test / internal-analytics only), OR output reaches a user-
  facing path but is gated by an eval-platform judge
  (mod-406 ex-02) with coverage ≥ 95 % and a post-judge
  override path recorded.
- `medium` — output reaches a user-facing path; eval-judge
  coverage 50–95 %, or coverage is on the input side only
  (prompt-injection gating) and not the output side, or
  eval-judge policy is rolled out but not enforced.
- `high` — output reaches a user-facing path with no eval-
  judge coverage, or judge coverage is < 50 %, or output is
  consumed by a downstream automated action without a
  human-in-the-loop fallback.

**Axis 3: availability.** What is the blast radius if the
provider is unavailable for one hour / one day / one week?

- `low` — `our_fallback.strategy == cache` or `degrade` with
  measured degradation ≤ 10 % of workload capacity; SLO
  budget consumption during a day-long outage ≤ 20 % of the
  quarterly SLO budget (mod-408 ex-01).
- `medium` — `our_fallback.strategy == fail-over-to` with a
  drilled fallback provider; OR `cache` / `degrade` with
  measured degradation 10–40 %; OR day-long outage consumes
  20–60 % of quarterly SLO budget.
- `high` — `our_fallback.strategy == outage` (the portfolio
  simply takes the outage); OR day-long outage consumes
  > 60 % of quarterly SLO budget; OR fallback is documented
  but has never been drilled.

**Axis 4: cost.** How exposed is the portfolio to the
provider's pricing changes or usage growth?

- `low` — annual spend < 5 % of the portfolio's TCO (mod-407
  ex-04); walk-away cost is < 2 engineering-weeks; usage
  can be throttled without workload degradation.
- `medium` — annual spend 5–20 % of TCO; walk-away cost 2–8
  engineering-weeks; throttling causes degradation to one
  workload.
- `high` — annual spend > 20 % of TCO; walk-away cost > 8
  engineering-weeks; or walk-away cost is unknown; or
  pricing is per-token and growth is super-linear with
  traffic without a published cap.

**Axis 5: governance.** Does the relationship compose cleanly
into the NIST AI RMF function coverage [3] the portfolio
needs for its workloads?

- `low` — provider publishes a model card, a datasheet, and
  responsible-AI documentation the portfolio's model-card
  system (mod-409) can cite verbatim; provider's
  attestations satisfy GOVERN 6.1-class third-party-
  responsibilities policy requirements [3]; provider has
  published incident-notification commitments the portfolio
  can bind its severity matrix (mod-408 ex-02) to.
- `medium` — model card or datasheet present but incomplete;
  or provider publishes responsibility documentation but no
  incident-notification commitment; or the portfolio has
  not yet cited the provider's documentation in its own.
- `high` — provider publishes no model card, no datasheet,
  and no responsibility documentation; OR the portfolio's
  RAI classification depends on a provider attestation the
  provider has not published.

**Rollup.** The header's `risk_posture_rollup` reports counts
of `high` / `medium` / `low` per axis across all rows. The
doc does **not** produce a single aggregate score — chapter-
level framing throughout mod-410 is that single aggregate
scores hide the axes the reader needs to see.

### 2.6 Exit-plan register

Every row has an exit plan. The register is an appendix table.

**Exit-plan schema.**

| Field | Notes |
|---|---|
| `exit_plan_id` | ulid, stable |
| `row_id` | ulid, the relationship row |
| `trigger` | ≥ 1 of: `provider_30d_deprecation`, `provider_outage_> 24h`, `security_breach_notification`, `pricing_change_> 2x`, `partnership_contract_terminated`, `attestation_withdrawn` |
| `prerequisites` | list of what must be true before the plan is executable (e.g. "fallback provider onboarded", "data schema shim merged", "eval-judge coverage ≥ 95 % on fallback") |
| `runbook` | ordered steps, each with owner + expected duration |
| `estimated_duration_days` | wall-clock, assuming prerequisites hold |
| `estimated_engineering_weeks` | effort estimate |
| `last_drilled_at` | iso-date; `null` if never |
| `drill_scenario_id` | mod-408 ex-03 scenario the drill ran |
| `drill_outcome` | `pass` / `partial` / `fail` + notes |
| `next_drill_due` | iso-date |
| `status` | `operational` (drilled within SLA) / `aspirational` (never drilled) / `stale` (> SLA since drill) |

**Rule.** The judgement doc reports `exit_plans.undrilled >
0` as a `L2` blocker. A row's exit plan may be `aspirational`
only while the row is at `L0` or `L1`.

**Rule.** Vendor-failure drill cadence binds against mod-408
exercise-03's cadence. The judgement doc does not set a
new cadence; it cites the existing drill scenario and
reports the drill outcome. A portfolio with no drill
cadence is a precondition the doc cannot author around.

### 2.7 Shadow-dependency sweep

The register captures intended dependencies. The sweep
captures accidental ones. Each quarterly republication runs
a sweep with four probes.

- **Code probe.** A grep for API hostnames and SDK imports
  across all portfolio repositories. Each hit is checked
  against the register. Each un-registered hit is a shadow
  dependency.
- **Infra probe.** A read of egress allow-lists / firewall
  rules / VPC peering records. Each endpoint is checked
  against the register. Each un-registered endpoint is a
  shadow dependency.
- **Runbook probe.** A grep for vendor names in on-call
  runbooks. Each hit is checked. A vendor named in a
  runbook but not in the register is a shadow dependency.
- **Data-pipeline probe.** A read of the data-pipeline
  catalogue (if one exists) for external-source references.
  Each hit is checked.

Each discovered shadow dependency is logged in a `shadow_
sweep` table with:

| Field | Notes |
|---|---|
| `sweep_date` | iso-date |
| `probe` | `code` / `infra` / `runbook` / `data-pipeline` |
| `discovered` | string, the dependency surfaced |
| `disposition` | `register-as-row` / `remove` / `accept-as-dev-only` |
| `closure_target` | iso-date |

**Rule.** A disposition of `accept-as-dev-only` requires a
documented reason and an audit note that the dependency is
not reachable from a user-facing path. A disposition of
`register-as-row` schedules a new row; the row starts at
`L0` and must reach `L1` within one republication cycle.

### 2.8 Worked instantiation — `MidscaleSaaS` portfolio

The following is a minimal worked instance to show what a
publication-ready doc looks like. Numbers, provider names,
and workload names are illustrative scaffolding — a real doc
instantiates against its own portfolio.

**Header (compact).**

```yaml
judgement_doc_id: 01J...VDJDMSS
portfolio: MidscaleSaaS
owner_staff_plus: Priya Rangan           # illustrative
version: 0.4.0
published_at: 2026-12-18T09:00:00Z
horizon:
  active_window: 2027-01-01/2028-06-30   # six quarters
counts:
  vendors_total: 7
  vendors_user_facing_inference: 3
  partnerships_total: 4
  rows_at_L2: 8
  rows_at_negotiate: 1                   # ships at L1 overall
risk_posture_rollup:
  supply_chain_integrity: {high: 1, medium: 4, low: 6}
  output_integrity:       {high: 0, medium: 3, low: 8}
  availability:           {high: 1, medium: 5, low: 5}
  cost:                   {high: 2, medium: 4, low: 5}
  governance:             {high: 1, medium: 3, low: 7}
exit_plans:
  total: 11
  drilled_within_90d: 2
  drilled_within_180d: 5
  undrilled: 4                           # L2 blocker — ships at L1
governance_bindings:
  nist_ai_rmf_function_coverage: [GOVERN, MAP, MEASURE, MANAGE]
cadence:
  biweekly_reread_last: 2026-12-16
  quarterly_republication_next: 2027-03-15
conformance_level: L1
```

**Relationship register (compact worked rows).**

> 11 rows in a real portfolio; 4 are shown below. Each is
> abridged for the worked example; a real row carries every
> field in §2.4.

Row 1 — vendor, foundation-model gateway provider.

```yaml
row_id: 01J...FM01
name: fm-gateway-vendor-A               # illustrative
kind: vendor
provides: foundation-model API (chat + embeddings)
dependency_surface:
  workloads: [assistant, retrieval]
  slos: [slo-assistant-user-facing-latency, slo-assistant-availability]
  workstreams: [ws-assistant-2027q1, ws-retrieval-index-2027q2]
  governance_artefacts: [mcard-assistant-v3, risk-register-r14]
integration_mode: serve-time                       # inference-gateway response + online embeddings
user_facing_inference: true                        # derived: user-facing SLO bound + serve-time
substrate_decision_id: adopt-managed-dec-05        # mod-405 ex-01
security_review_id: sec-rev-2026q4-fm-A
legal_contract_ref: MSA-2026-112
delivers_sla:
  availability: 0.995
  latency_p95_ms: 900
  breach_credit: service-credit-10pct-monthly
our_fallback:
  strategy: fail-over-to
  fallback_provider: 01J...FM02                    # row for vendor B
risk_posture:
  supply_chain_integrity: medium   # signed model fingerprint; attestation not verified on ingest
  output_integrity: low            # judge coverage 97 %; output-side gating
  availability: medium             # 1-day outage ~35 % of quarterly SLO budget; drilled fallback
  cost: high                       # ~28 % of portfolio TCO; token-based; growth super-linear
  governance: medium               # model card published; datasheet partial
lock_in_surface: chat-completions API shape v2; embedding dim 3072
walk_away_cost:
  engineering_weeks: 10
  revenue_at_risk_usd: 1_900_000
  wall_clock_days: 30
exit_plan_id: 01J...EXIT-FM01
row_level: L2
row_owner: Priya Rangan
```

Row 2 — vendor, labelling capacity provider.

```yaml
row_id: 01J...LBL01
name: labelling-vendor-C                # illustrative
kind: vendor
provides: human-labelled data for fraud and ranking training
dependency_surface:
  workloads: [fraud, ranking]
  slos: []                              # no user-facing SLO
  workstreams: [ws-fraud-retrain-2027q1, ws-ranking-eval-2027q1]
  governance_artefacts: [dataset-sheet-fraud-v5]
integration_mode: offline               # labels feed offline retrains; no serve-time path
user_facing_inference: false            # derived: integration_mode == offline
substrate_decision_id: adopt-managed-dec-11
security_review_id: sec-rev-2026q3-lbl-C
legal_contract_ref: MSA-2025-063
delivers_sla:
  availability: 0.98                    # measured, not published
  latency_p95_ms: null
  breach_credit: null
our_fallback:
  strategy: degrade                     # fall back to stale labels + confidence floor
  fallback_provider: null
risk_posture:
  supply_chain_integrity: high          # no SBOM; labelling guidelines versioned only internally to vendor
  output_integrity: medium              # labels gate retrain; no post-retrain eval policy coverage > 90 %
  availability: low
  cost: low                             # ~3 % of TCO
  governance: high                      # no model card; datasheet partial; no incident-notification commitment
lock_in_surface: labelling-guideline file format v4; label schema v2
walk_away_cost:
  engineering_weeks: 3
  revenue_at_risk_usd: 300_000
  wall_clock_days: 45
exit_plan_id: 01J...EXIT-LBL01
row_level: L1                           # governance high + undrilled exit plan
row_owner: Mo Patel
```

Row 3 — partnership, peer platform team (Kubernetes
substrate).

```yaml
row_id: 01J...PLAT01
name: platform-team-kubernetes-substrate
kind: partnership
provides: Kubernetes substrate for inference-gateway, feature-store, eval-platform
dependency_surface:
  workloads: [assistant, fraud, ranking, retrieval]
  slos: [slo-cluster-availability, slo-cluster-admission-p95]
  workstreams: [ws-gateway-ha-2027q1]
  governance_artefacts: [risk-register-r09]
integration_mode: infrastructure-substrate   # Kubernetes substrate; carries no model output
user_facing_inference: false            # derived: integration_mode == infrastructure-substrate
partnership_contract_id: mod-401-ex-03-pc-02     # mod-401 ex-03 binding
security_review_id: null                         # internal; security covered by platform team
legal_contract_ref: null
delivers_sla:
  availability: 0.9995                 # platform team's published SLA
  latency_p95_ms: null
  breach_credit: escalation-to-director + joint-postmortem
our_fallback:
  strategy: outage                     # no ML-side fallback; outage is a portfolio incident
  fallback_provider: null
risk_posture:
  supply_chain_integrity: low          # internal; shared CI/CD attested
  output_integrity: low                # substrate; no direct output
  availability: high                   # outage scenario; drilled with platform team
  cost: low                            # internal
  governance: low                      # joint incident-notification; model-card substrate satisfied
lock_in_surface: platform-team-maintained CRDs (gateway CRD v1.3; feature-store CRD v2.1)
walk_away_cost:
  engineering_weeks: 24                # hypothetical; the portfolio does not "walk away" from the platform team — this exists only to force honesty
  revenue_at_risk_usd: 5_000_000
  wall_clock_days: 180
exit_plan_id: 01J...EXIT-PLAT01       # cited as "substrate-handover scenario"
row_level: L2
row_owner: Priya Rangan
```

Row 4 — vendor, eval-judge model provider (NEGOTIATE).

```yaml
row_id: 01J...JDG01
name: judge-vendor-D                   # illustrative
kind: vendor
provides: judge model for mod-406 ex-02 judge policy
dependency_surface:
  workloads: [assistant, retrieval]
  slos: [slo-assistant-user-facing-quality]
  workstreams: [ws-judge-rollout-2027q1]
  governance_artefacts: [judge-policy-v2]
integration_mode: NEGOTIATE            # online-judge vs offline-sample mode pending
user_facing_inference: NEGOTIATE       # derived: integration_mode == NEGOTIATE
substrate_decision_id: NEGOTIATE       # mod-405 ex-01 draft, not yet decided
security_review_id: NEGOTIATE
legal_contract_ref: null
delivers_sla: NEGOTIATE
our_fallback:
  strategy: NEGOTIATE
risk_posture:
  supply_chain_integrity: UNKNOWN
  output_integrity: UNKNOWN
  availability: UNKNOWN
  cost: UNKNOWN
  governance: UNKNOWN
lock_in_surface: NEGOTIATE
walk_away_cost: NEGOTIATE
exit_plan_id: null
row_level: NEGOTIATE
row_owner: Ana Chen
```

Row 4 forces the overall doc to `L1` because the NEGOTIATE
row is a block on `L2`.

**Exit plans — two worked entries.**

Exit plan `01J...EXIT-FM01` (fm-gateway-vendor-A).

```yaml
exit_plan_id: 01J...EXIT-FM01
row_id: 01J...FM01
trigger:
  - provider_30d_deprecation           # of chat-completions API shape v2
  - provider_outage_> 24h
  - pricing_change_> 2x
prerequisites:
  - fm-gateway-vendor-B row row_id 01J...FM02 at L2
  - chat-completions API shape v2 ↔ v1 shim merged in the inference gateway
  - judge-vendor-D (01J...JDG01) at L1 on vendor B's embeddings
runbook:
  - step: flip inference-gateway chat traffic to vendor B
    owner: ranking-team-oncall
    duration_minutes: 30
  - step: flip embeddings traffic to vendor B; rebuild index on vendor B embeddings
    owner: retrieval-team-oncall
    duration_hours: 6
  - step: run mod-406 ex-02 judge sweep on vendor B outputs; compare to vendor A baseline
    owner: eval-team-oncall
    duration_hours: 8
  - step: publish customer-facing notice if judge-sweep p95 quality < 95 % of baseline
    owner: assistant-team-tl
    duration_hours: 2
estimated_duration_days: 3
estimated_engineering_weeks: 10
last_drilled_at: 2026-10-14            # 65 days ago → within 90-day SLA
drill_scenario_id: ic-drill-2026q4-fm-depre
drill_outcome: partial                 # note: judge sweep failed for 2h; eval-team added capacity
next_drill_due: 2027-01-12             # 90-day cadence (high supply-chain, high cost)
status: operational
```

Exit plan `01J...EXIT-LBL01` (labelling-vendor-C).

```yaml
exit_plan_id: 01J...EXIT-LBL01
row_id: 01J...LBL01
trigger:
  - security_breach_notification
  - pricing_change_> 2x
  - attestation_withdrawn
prerequisites:
  - labelling-vendor-E onboarded through procurement
  - label-schema v3 ↔ v2 shim merged in the training pipeline
  - fraud / ranking teams signed off on confidence floor during degradation window
runbook:
  - step: freeze retrains on vendor C labels; move to confidence-floor degrade
    owner: fraud-team-tl, ranking-team-tl
    duration_hours: 4
  - step: migrate active labelling batches to vendor E
    owner: data-ops
    duration_days: 14
  - step: re-run quarter's labelling backlog on vendor E
    owner: data-ops
    duration_days: 28
  - step: re-run mod-406 ex-01 harness on vendor-E-labelled data
    owner: eval-team
    duration_days: 3
estimated_duration_days: 45
estimated_engineering_weeks: 3
last_drilled_at: null                  # aspirational; L2 blocker for the row
drill_scenario_id: null
drill_outcome: null
next_drill_due: 2027-02-01
status: aspirational
```

**Shadow-dependency sweep (this cycle).**

```yaml
sweep_date: 2026-12-10
findings:
  - probe: code
    discovered: direct SDK import of monitoring-vendor-F in fraud-team retrain notebook
    disposition: register-as-row
    closure_target: 2027-03-15
  - probe: infra
    discovered: egress allow-list entry for images-cdn-vendor-G
    disposition: accept-as-dev-only
    closure_target: n/a
    audit_note: image CDN used by eval-team docs site; not on user-facing-inference path
  - probe: runbook
    discovered: assistant-team runbook names chat-logger-vendor-H
    disposition: register-as-row
    closure_target: 2027-03-15
  - probe: data-pipeline
    discovered: null
```

**Governance section.**

> Published model cards, risk-register IDs, and incident-
> notification bindings are cross-linked. The Staff+ owner
> publishes the doc, sends the quarterly republication
> notice, runs the portfolio-review gate, and files the
> `third-party-risk` cross-cut into the mod-409 exercise-01
> risk register. The NIST AI RMF function coverage
> `[GOVERN, MAP, MEASURE, MANAGE]` is reported in the header;
> the GOVERN function's third-party-risk subfunction binds
> to this doc as the portfolio's accountability artefact for
> third-party AI resources [3].

### 2.9 Cadence

The doc operates on three nested cadences.

- **Biweekly reread.** The Staff+ owner rereads the doc,
  updates `biweekly_reread_last`, and identifies any rows
  that moved. Deltas are logged in a rolling changelog
  appended to the doc, not threaded in email.
- **Quarterly republication.** `version` bumps (minor /
  patch); `published_at` updates; the shadow-dependency
  sweep is run; the header rollups are recomputed; the
  portfolio-review gate presentation is prepared; the
  exit-plan drill schedule for the next quarter is set.
- **Portfolio-review gate.** Once per quarter, the Staff+
  owner presents the doc at the portfolio-review meeting
  (co-attended by engineering director, security partner,
  procurement partner, and TL of each workload). The gate's
  success criterion is that the doc is accepted at its
  claimed conformance level; a gate rejection pins the doc
  at `L0` until re-presented.

**Supersession.** A judgement doc may be superseded by a
later `version` of itself. A supersession bumps the major
component of `version` when scope changes (new portfolio
boundary, new workload class).

### 2.10 CI checks

The doc ships with lightweight CI that the engineering
infrastructure enforces on each publication.

- `yaml:valid` — the YAML header parses.
- `rows:every-field-populated-or-NEGOTIATE` — each row's
  schema fields are either populated or explicitly
  `NEGOTIATE`.
- `l2:no-negotiate` — `rows_at_negotiate == 0` is a
  precondition for `conformance_level: L2`.
- `l2:exit-plans-drilled` — all exit plans have `last_
  drilled_at` within SLA.
- `l2:high-risk-cadence-90d` — any row with `supply_chain_
  integrity: high` OR `output_integrity: high` OR
  `user_facing_inference == true` has `last_drilled_at`
  within 90 days.
- `rows:slo-crossref` — every `dependency_surface.slos`
  entry resolves against the mod-408 ex-01 catalogue.
- `rows:workstream-crossref` — every `dependency_surface.
  workstreams` entry resolves against the current mod-410
  ex-01 roadmap version.
- `rows:partnership-contract-present` — every `kind:
  partnership` row has a non-null `partnership_contract_id`.
- `rows:security-review-present` — every `kind: vendor`
  row with `user_facing_inference == true` has a non-null
  `security_review_id`.
- `shadow:closure-targets-honoured` — any shadow finding
  from last cycle with `disposition: register-as-row` is
  now a row in the register (or is justified in a comment).
- `governance:rmf-function-coverage` — the header's
  `nist_ai_rmf_function_coverage` list is non-empty.
- Reviewer-enforced: the doc's rollup matches the body;
  no row claims `L2` with `UNKNOWN` risk axes.

### 2.11 Conformance levels

A publication must declare a conformance level.

- **`L0`.** The doc enumerates the vendors and partnerships
  but rows may carry `NEGOTIATE` on any field. Acceptable
  only for first-cycle publication; downstream artefacts
  cannot depend on `L0`.
- **`L1`.** All rows present; all schema fields populated
  or explicitly `NEGOTIATE`; every row has an `exit_plan_
  id` (even if `aspirational`); the shadow sweep has run
  this cycle. Required for the doc to be cited by any
  workstream in the roadmap.
- **`L2`.** `L1` plus: no `NEGOTIATE` rows; all exit plans
  drilled within SLA; all high-risk / user-facing-
  inference rows drilled within 90 days; every risk axis
  populated (no `UNKNOWN`); the portfolio-review gate has
  accepted the current version. Required for the portfolio
  to claim completeness of third-party-risk coverage; a
  user-facing-inference launch depends on `L2`.

**Promotion cadence.** `L0 → L1` within one quarter of
initial publication; `L1 → L2` within two quarters of the
first `L1` publication. A doc that stays at `L1` for
three quarters flags a portfolio-level third-party-risk
accountability finding.

---

## Implementation

The deliverable is **the judgement doc markdown + the YAML
header + the exit-plan appendix + the publication CI
checklist**. Step-by-step execution for a learner:

1. Enumerate the portfolio's vendors and partnerships
   against §2.4's inclusion rule; file one row per
   relationship, starting at `L0`.
2. Populate the §2.4 row schema fields; cite mod-405 ex-01
   decisions via `substrate_decision_id` and mod-401 ex-03
   partnership contracts via `partnership_contract_id`
   rather than re-authoring either.
3. Score each row's §2.5 five-axis risk posture against the
   OWASP ML Top 10 [1], MITRE ATLAS [2], and NIST AI RMF [3]
   anchors; leave `UNKNOWN` only on `NEGOTIATE` rows.
4. Author §2.6 exit plans with trigger, prerequisites,
   runbook, and `drill_scenario_id` pointing at mod-408
   ex-03's scenario bank.
5. Run the §2.7 four-probe shadow-dependency sweep; file
   discoveries as rows (`register-as-row`) or audited
   exceptions (`accept-as-dev-only`).
6. Compute the §2.3 header rollups; set
   `conformance_level: L0 | L1 | L2` per §2.11 gates.
7. Wire §2.10 CI checks (yaml-valid, slo-crossref,
   workstream-crossref, partnership-contract-present,
   security-review-present, closure-targets-honoured).
8. Publish `v0.1.0`; schedule §2.9 biweekly reread and
   quarterly republication; book the portfolio-review gate.
9. Drill the highest-risk exit plans (supply-chain-high,
   output-integrity-high, user-facing-inference) within 90
   days; drill the rest within 180 days; log outcomes on
   each exit plan's `last_drilled_at` / `drill_outcome`.
10. Promote to `L2` once no `NEGOTIATE` rows remain, no
    `UNKNOWN` risk axes remain, all exit plans are drilled
    within SLA, and the portfolio-review gate has accepted
    the current version.

---

## 3. Validation steps

A finished vendor-and-partnership judgement doc passes all
of these checks.

- [ ] §2.1 vocabulary pins Judgement doc, Relationship,
      Dependency surface, Risk posture, Exit plan, Walk-
      away cost, Lock-in surface, Shadow dependency.
- [ ] §2.2 scope and ≥ six non-goals named (procurement
      contracts, vendor shortlist, build-vs-adopt, per-team
      working agreement, single-vendor security review,
      engineering-management parent doc).
- [ ] §2.3 header schema populates every field; `counts.
      rows_at_negotiate == 0` at `L2`; rollups computed.
- [ ] §2.4 every row carries dependency surface (workloads,
      SLOs, workstreams, governance artefacts), lock-in
      surface, walk-away cost, exit-plan pointer, and row
      owner.
- [ ] §2.5 every row's risk posture populates all five
      axes; `UNKNOWN` present only on `NEGOTIATE` rows.
- [ ] §2.6 every row has an exit plan with trigger,
      prerequisites, runbook, duration, and status;
      `undrilled == 0` at `L2`; high-risk / user-facing-
      inference rows drilled within 90 days.
- [ ] §2.7 shadow-dependency sweep run this cycle; findings
      with `register-as-row` disposition are rows in the
      register.
- [ ] §2.8 worked instantiation fills all sections against
      `MidscaleSaaS` with illustrative scaffolding
      explicitly flagged as not-to-copy.
- [ ] §2.9 cadence defines biweekly / quarterly / gate;
      supersession policy stated.
- [ ] §2.10 CI checks enumerate automated and reviewer
      subsets.
- [ ] §2.11 conformance levels `L0 / L1 / L2`; `L2` required
      for user-facing-inference workloads to claim the doc
      as their third-party-risk coverage.

**Reviewer check — ask the owner four cold questions:**

- *"A foundation-model vendor announces a 30-day
  deprecation of the model class the assistant workload
  depends on. Walk me through what the doc tells me to do."*
  (Tests §2.6 exit-plan readiness: the owner should open the
  row, read the exit plan, and walk the runbook steps in
  order. Any reach for an off-doc artefact — a Slack thread,
  a notebook, an unversioned doc — is a doc-is-incomplete
  signal.)
- *"Which row is at the highest supply-chain-integrity risk
  and what's the next drill date?"* (Tests §2.5 risk-axis
  literacy: the owner should name the row, name the OWASP
  ML06 [1] / ATLAS AML.T0010 [2] binding, and name the drill
  date without looking it up outside the doc.)
- *"We're launching a new user-facing-inference workload
  next quarter. What does this doc require?"* (Tests §2.11
  conformance-ladder literacy: the owner should name `L2`
  as the gate, and name the specific rows whose row-level
  must reach `L2` for the launch to be eligible.)
- *"Show me a row whose risk axes are not what you'd expect
  from the cost axis alone."* (Tests §2.5 axis-separation
  literacy: the owner should produce a row where cost is low
  but governance is high, or cost is high but supply-chain
  is low — the point is that single-aggregate scores hide
  axes.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing doc is ≥ 2 on every row
and ≥ 24 total out of 36.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 6 non-goals | plus pointers to mod-401 / 405 / 407 / 408 / 409 |
| **Vocabulary** | not pinned | pinned, no "lock-in surface" | pinned, includes risk posture, exit plan, walk-away cost | plus "shadow dependency" distinct from registered dep |
| **Header schema** | partial YAML | ≥ 10 fields | all §2.3 fields with rollups | plus SemVer on quarterly republication + undrilled count |
| **Relationship register** | prose | rows without schema | rows with all §2.4 schema fields | plus every row's workloads and SLOs resolve against mod-408 |
| **Risk posture axes** | aggregate score only | 1–2 axes | all five axes with anchors | plus `UNKNOWN` present only on NEGOTIATE rows |
| **Exit plans** | absent | present without triggers | triggers + prerequisites + runbook + duration | plus `last_drilled_at` + drill scenario + outcome |
| **Shadow sweep** | absent | one probe | all four probes with dispositions | plus closure targets honoured cycle-over-cycle |
| **Dependency surface** | names only | workloads only | workloads + SLOs + workstreams | plus governance-artefact pointers (model cards, risk register) |
| **Lock-in surface** | "general API usage" | component-level | specific API shape / model fingerprint / data-format version | plus walk-away cost's three-field decomposition |
| **Cadence** | ad-hoc | biweekly only | biweekly + quarterly + gate | plus supersession policy stated |
| **Governance** | absent | NIST AI RMF [3] mentioned | GOVERN + MAP + MEASURE + MANAGE function coverage reported | plus OWASP ML06 [1] and ATLAS AML.T0010 [2] cited on supply-chain axis |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` | plus `L2` requirements for user-facing-inference and 90-day drill cadence for high-risk rows |

Reviewer heuristics — reject on sight if:

- Any row at `L2` has an `UNKNOWN` risk axis.
- Any row at `L2` has an undrilled exit plan.
- Any `user_facing_inference == true` row's exit plan was
  last drilled > 90 days ago.
- The shadow-dependency sweep has not been run this cycle.
- Any `kind: partnership` row has no `partnership_contract_
  id`.
- The doc reports a single aggregate risk score rather than
  five axes.
- Walk-away cost is unspecified or reported as a single
  scalar ("$high") rather than engineering-weeks + revenue-
  at-risk + wall-clock-days.
- The doc duplicates mod-405 ex-01 build-vs-adopt reasoning
  rather than citing it by `substrate_decision_id`.
- The doc is republished less often than once per quarter
  but claims `L2`.
- The portfolio has a user-facing-inference launch pending
  but the doc is at `L1`.

---

## 5. Common mistakes

- **Register-as-vendor-list.** The doc is a spreadsheet of
  vendor names and nothing else. No dependency surfaces,
  no exit plans, no governance. Fix: §2.4 schema.
- **Single aggregate risk score.** The doc rolls up to one
  number per row. Readers can't tell whether a `high`-risk
  row is a cost problem or a supply-chain-integrity
  problem. Fix: §2.5 five-axis separation + §2.3 header
  rollup per axis.
- **Exit plans as aspirations.** Every row has an `exit_plan_
  id`; none has a `last_drilled_at`. The doc claims
  coverage but the coverage is theoretical. Fix: §2.6
  `status: aspirational` is not operational; §2.11 `L2`
  requires drilling.
- **Shadow-sweep skipped.** The register is clean because
  the sweep never ran. Workloads continue to depend on
  un-registered vendors. Fix: §2.7 four-probe sweep
  mandatory per quarterly republication; §2.10 closure-
  targets-honoured CI check.
- **Partnership-as-vendor.** An inter-team partnership is
  logged as `kind: vendor` and treated like an external
  provider. The partnership contract (mod-401 ex-03) is
  never cited. Fix: §2.4 `kind: partnership` + `partnership_
  contract_id` required.
- **Walk-away cost as scalar.** `walk_away_cost: "high"`.
  Unhelpful; readers can't compare rows or sequence exits.
  Fix: §2.4 engineering-weeks + revenue-at-risk + wall-
  clock-days decomposition.
- **Lock-in surface as prose.** `lock_in_surface: "general
  API usage"`. Doesn't tell a reader what to shim or what
  to shadow. Fix: §2.4 rule — concrete endpoint / model
  fingerprint / data-format version.
- **User-facing without security review.** A vendor on a
  user-facing-inference path has no `security_review_id`.
  Fix: §2.4 rule — vendor + user_facing_inference requires
  a security review.
- **Build-vs-adopt re-derivation.** The doc re-argues the
  component-level build-vs-adopt decision rather than
  citing mod-405 ex-01's output. Fix: §2.2 non-goal; §2.4
  `substrate_decision_id` pointer.
- **SLO-free dependency surface.** The dependency surface
  names workloads but not SLOs. On an incident, the on-
  call cannot bind the vendor's outage to a specific SLO
  budget. Fix: §2.4 `dependency_surface.slos` is a required
  field; §2.10 slo-crossref CI check.
- **Drill cadence inherited from nothing.** The doc
  invents its own drill cadence instead of binding to
  mod-408 ex-03. Fix: §2.6 rule — cite the existing drill
  scenario; do not author a new cadence.
- **Governance axis as "we trust them".** `governance:
  low` on a vendor with no published model card and no
  incident-notification commitment, because the author
  likes the vendor's engineering blog. Fix: §2.5 axis 5
  anchors are artefact-based; a `low` requires named
  published artefacts.
- **One-time publication.** The doc is published once and
  rots. Vendors change; prices change; exit plans rot.
  Fix: §2.9 biweekly reread + quarterly republication;
  §2.11 `L2` requires published_at ≤ one quarter old.
- **NEGOTIATE as deferral.** A row has stayed at
  `NEGOTIATE` for three cycles because the author hopes
  the vendor contact will return mail. Fix: §2.11 rule —
  three cycles at `NEGOTIATE` is a portfolio-level
  finding; escalate or remove the row.
- **Risk-posture bleedover.** A row with `cost: high`
  gets `supply_chain_integrity: high` as cargo-culting.
  The axes are supposed to be independent. Fix: §2.5
  axis-separation; reviewer-question "show me a row
  whose axes diverge" exists for this.
- **Portfolio-review gate skipped.** Doc versions bump
  without a gate; `conformance_level: L2` is claimed
  without acceptance. Fix: §2.9 gate is the acceptance
  criterion for level claims; §2.11 `L2` requires gate
  acceptance.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Supplies the per-row `risk_posture.supply_chain_
  integrity` axis vocabulary (ML06, AI Supply Chain Attacks)
  and the `risk_posture.output_integrity` axis vocabulary
  (ML09, Output Integrity Attack). Required citation on
  §2.5's axis-1 and axis-2 anchors; referenced in §2.8's
  worked rows via the fm-gateway and labelling-vendor risk
  cells.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Supplies the per-row
  `risk_posture.supply_chain_integrity` threat binding
  (AML.T0010 ML Supply Chain Compromise). Required
  citation on §2.5 axis-1 anchors for rows where consumed
  artefacts (models, training data, container images,
  SDKs) originate outside the portfolio's attested build
  chain.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The GOVERN function supplies the
  accountability binding for the judgement doc as the
  portfolio's third-party-risk artefact (named Staff+
  owner, versioned publication, portfolio-review gate,
  biweekly reread). The GOVERN function's third-party-
  resources policy area binds to §2.4's per-row `kind:
  vendor` governance fields and §2.5's axis-5 anchors.
  MAP, MEASURE, and MANAGE functions supply the
  dependency-surface, risk-posture, and exit-plan /
  shadow-sweep structures respectively; the §2.3 header
  aggregates function coverage so the portfolio-level
  RMF alignment is not derived.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: mod-401 exercise-03 (Staff / EM partnership
  contract) — supplies the partnership-contract template
  the §2.4 `partnership_contract_id` field binds to; the
  judgement doc cites, does not re-author.
- Related: mod-405 exercise-01 (build-vs-adopt decision
  rubric) — supplies the per-component decision rationale
  the §2.4 `substrate_decision_id` field binds to; the
  judgement doc composes decisions, does not re-derive.
- Related: mod-406 exercise-02 (LLM-as-judge org policy) —
  supplies the eval-judge coverage the §2.5 axis-2 anchors
  reference (`judge coverage ≥ 95 %` on `low`).
- Related: mod-407 exercise-04 (CFO-readable TCO model) —
  supplies the portfolio TCO baseline the §2.5 axis-4 cost
  anchors reference as percentages; the TCO model consumes
  the judgement doc's walk-away-cost rows.
- Related: mod-408 exercise-01 (SLO catalogue) — supplies
  the SLO families the §2.4 `dependency_surface.slos`
  field binds to and the §2.5 axis-3 availability anchors
  reference as budget percentages.
- Related: mod-408 exercise-02 (severity matrix) — supplies
  the severity classes the §2.6 exit-plan trigger field
  references for `provider_outage_> 24h`-class events.
- Related: mod-408 exercise-03 (multi-team incident command
  drill) — supplies the drill cadence and scenario bank
  the §2.6 `drill_scenario_id` field binds to; the
  judgement doc cites, does not author a new cadence.
- Related: mod-409 exercise-01 (risk register) — the
  `third-party-risk` cross-cut feeds entries into the
  risk register; the §2.3 header's `risk_register_ids`
  list carries the pointers.
- Related: mod-409 exercise-04 (pre-launch gate) — the
  pre-launch gate blocks launches whose dependency
  surface includes a row below the required conformance
  level.
- Related: mod-410 exercise-01 (multi-quarter ML program
  roadmap) — vendor-migration workstreams sequence under
  the roadmap; the §2.4 `dependency_surface.workstreams`
  field binds against the roadmap's workstream rows;
  §2.10 workstream-crossref CI check enforces.
- Related: mod-410 exercise-02 (executive-audience RFC
  portfolio) — the per-adoption or per-exit RFC is an
  RFC under that portfolio; the judgement doc rows link
  out to those RFCs, not duplicate them.
- Related: mod-410 exercise-04 (coach a Senior tech lead
  plan) — authoring a judgement-doc row end-to-end is a
  legitimate Staff-scope stretch assignment under that
  plan's ladder.
- Learning file:
  `lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-05-vendor-and-partnership-judgement-doc.md`
  (authoritative source for the exercise brief; this
  solution should be read alongside it).
