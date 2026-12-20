# Exercise 01 — Multi-Quarter ML Program Roadmap (Solution)

Reference solution for
`lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-01-multi-quarter-ml-program-roadmap.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **multi-quarter ML
program roadmap** — a single document a Staff+ ML engineer owns,
rereads with their manager / VP / product peer every two weeks,
and republishes every quarter — that sequences the ML portfolio's
workstreams over a four-to-six quarter horizon so that:

- Dependencies between workstreams are explicit and dated.
- Each workstream carries an owner, a shipped-criterion, and a
  risk posture that binds back to the portfolio's responsible-AI,
  reliability, cost, and eval standards.
- Portfolio trade-offs (what is **not** being done this
  horizon and why) are named — a roadmap without an explicit
  "not-doing" surface is a wishlist, not a plan.
- The document is executive-readable at the top (one page,
  spine + bets) and Staff-reviewer-auditable at the bottom
  (per-workstream rows with dependencies, risks, metric
  bindings, and governance tags).

The reference answer does three things:

- Fixes a **roadmap document shape** (header + spine + per-
  workstream rows + bets + not-doing + risk register +
  governance + conformance level) and a **cadence** (quarterly
  republication, biweekly reread, portfolio-review gate).
- Walks a **worked instantiation** on the `MidscaleSaaS`
  scaffold used across this module's companion exercises — a
  mid-sized SaaS ML portfolio with assistant, fraud, ranking,
  and retrieval workloads sharing a foundation-model gateway —
  over an `H+0 … H+18` month horizon (six quarters).
- Supplies a **rubric and reviewer-question list** a Staff peer
  or an engineering director can score in 30 minutes, plus an
  explicit NIST AI RMF [3] GOVERN binding so the roadmap is the
  portfolio's living accountability artefact.

> The roadmap's success criterion is boring. If a new Staff
> engineer joins the portfolio and, without a one-on-one, can
> read the roadmap once and correctly answer "what is this
> program betting on this quarter, what is explicitly deferred,
> and who owns which workstream", the roadmap works. If the
> same reader has to interview three people to reconstruct the
> plan, the roadmap is missing its spine.

This solution is bound to the portfolio standards defined
elsewhere in the staff-ML curriculum:

- **mod-405 ML platform strategy** supplies the platform
  substrate workstreams (gateway, feature platform, eval
  platform) the roadmap sequences against.
- **mod-406 cross-team eval and experimentation** supplies the
  eval / judge policy workstreams the roadmap funds.
- **mod-407 capacity / cost / TCO** supplies the capacity
  envelope that bounds every workstream's quarter cost.
- **mod-408 portfolio reliability** supplies the SLO families,
  severity matrix, and drill cadence the roadmap funds.
- **mod-409 responsible AI at portfolio scope** supplies the
  risk register, EU-AI-Act classification, model card, and
  pre-launch gate workstreams the roadmap funds.
- **mod-401 Staff ML role scope** supplies the role-and-scope
  framing the roadmap owner uses to decide which bets to take.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the roadmap)

- **Roadmap.** The structured, versioned document that sequences
  the portfolio's workstreams over a four-to-six quarter
  horizon. Not a project plan (too coarse for sprints); not a
  strategy document (too concrete for narrative). A roadmap
  earns its name only if it names what is **shipping**, what is
  **deferred**, and what is a **bet**.
- **Horizon.** The forward window the roadmap covers, split into
  three bands (§2.3): `committed` (`H+0 … H+3`, firm), `planned`
  (`H+4 … H+9`, soft), `directional` (`H+10 … H+18`, narrative
  only). Mirrors the exercise-01 demand-forecast banding in
  mod-407.
- **Spine.** The one-page executive summary: the three to five
  things this portfolio is organised around for the horizon
  (e.g. "safety-bearing judge rollout", "shared gateway
  consolidation", "latency SLO uplift"). The spine is the
  roadmap's thesis; workstreams are how the spine is executed.
- **Workstream.** A named, owned, dated line of work with a
  shipped-criterion and a dependency list. The unit the roadmap
  commits to. Not an epic (too tactical); not a program (too
  coarse); a workstream is what a Staff engineer is willing to
  stake reputation on being done by a date.
- **Bet.** A workstream whose outcome is uncertain enough that
  it has a named failure path and a stated kill criterion.
  Marked explicitly; funded under a smaller budget than
  committed workstreams; reviewed quarterly against kill
  criteria.
- **Not-doing.** An explicit enumeration of workstreams the
  roadmap considered and **declined** this horizon, with a
  one-line reason each. The not-doing list is the proof that
  the roadmap was a decision, not a list.
- **Shipped-criterion.** The objective signal that says this
  workstream is complete. Named (SLO instance, published
  policy, closed remediation items, gate passed). "Users will
  be happy" is not a shipped-criterion.
- **Dependency.** A relation between two workstreams where the
  consumer cannot start — or cannot ship — until the producer
  reaches a named milestone. Directed and dated. A workstream
  with a dependency on a workstream that is itself a bet
  carries the bet's risk.
- **Risk.** A condition that may invalidate a workstream's
  shipped-criterion. Carried in the risk register (§2.7) with
  a mitigation and an owner.
- **Governance tag.** A binding from the workstream to the
  relevant NIST AI RMF [3] function (MAP / MEASURE / MANAGE /
  GOVERN), the responsible-AI gate (mod-409 exercise-04), and —
  for safety-bearing workstreams — OWASP ML Top 10 [1] and
  MITRE ATLAS [2] categories.
- **NEGOTIATE.** A clause the roadmap author wants but has
  not socialised with the counter-party (e.g. a dependency on
  a sibling team). Legitimate in a draft; blocks publication.
- **Portfolio-review gate.** The quarterly meeting at which the
  roadmap is republished. Attendees: ML org lead, director of
  engineering, product partner, finance partner, responsible-
  AI lead. Output: signed-off roadmap version.

### 2.2 Scope and non-goals

**In scope.**

- One portfolio-wide roadmap covering every ML workstream
  under the Staff+ engineer's purview over the horizon.
- The spine, workstream rows, bets, not-doing list, risk
  register, governance bindings, and conformance level.
- The cadence: biweekly reread, quarterly republication, and
  the portfolio-review gate.
- Cross-exercise bindings — the roadmap funds the SLO
  catalogue (mod-408), the judge policy (mod-406), the risk
  register (mod-409), the capacity portfolio (mod-407), and
  the platform strategy (mod-405).

**Non-goals.**

- Sprint planning or per-engineer task breakdown. The roadmap
  commits to workstream dates and shipped-criteria; sprint
  allocation is downstream and owned by the delivery lead.
- Product strategy. The roadmap consumes product strategy; it
  does not re-author it. "Why are we building an assistant" is
  a product question; "how are we sequencing the assistant's
  safety-eval build-out against the gateway consolidation" is
  a roadmap question.
- Staffing plans. Workstreams imply head-count; head-count is
  negotiated in the portfolio-review gate but tracked in the
  staffing plan, not the roadmap.
- Incident response. Incident response is owned by exercise-02
  (severity matrix) and exercise-03 (drill) in mod-408; the
  roadmap funds the drill cadence but does not run the drill.
- Commit-level engineering decisions. The roadmap says "ship
  the gateway", not "pick gRPC over HTTP/2".

### 2.3 Horizon banding

The roadmap splits the forward window into three bands. Each
band has a different confidence posture and a different
commitment semantics.

| Band | Window | Semantics | Workstream fields required |
|---|---|---|---|
| `committed` | `H+0 … H+3` months | firm; shipped-criterion dates are commitments | owner, shipped-criterion, date, dependencies, risks, governance tag, capacity envelope |
| `planned` | `H+4 … H+9` months | soft; shipped-criteria are stated, dates are quarterly bands | owner, shipped-criterion, quarter band, dependencies, governance tag |
| `directional` | `H+10 … H+18` months | narrative; thesis and candidate workstreams only | thesis sentence, candidate workstream names, dependency sketch |

**Rule.** A workstream in the `committed` band has a precise
ship date (ISO week); a workstream in the `planned` band has a
quarter band (`Q2 2027` or similar); a workstream in the
`directional` band has only a thesis sentence.

**Rule.** A `committed` workstream whose shipped-criterion
slips must trigger a roadmap revision; a `planned` workstream
that slips shows up at the next quarterly republication.

**Rule.** Bets live in `planned` or `directional`, never in
`committed`. A committed bet is a commitment the organisation
cannot honour; the bet must be converted (kill criteria set,
smaller scope committed) or re-banded.

### 2.4 Roadmap document shape

The roadmap is a markdown document with a machine-readable YAML
header + seven sections. The header is the comparability
substrate; downstream tooling (portfolio-review deck
auto-generation, dependency-graph visualiser) reads the header
without re-parsing the body.

**Header (YAML front-matter).**

```yaml
roadmap_id: <ulid>
portfolio: <string>                           # e.g. MidscaleSaaS
version: <semver>                             # e.g. 2.0.0 (quarterly republication)
published_at: <iso-8601>
owner:
  name: <string>
  role: Staff+ ML / Principal ML / etc.
reviewers:                                    # portfolio-review gate attendees
  - name: <string>
    role: <string>
horizon:
  committed_window: <iso-8601-range>
  planned_window: <iso-8601-range>
  directional_window: <iso-8601-range>
spine:                                        # 3–5 themes
  - theme: <string>
    thesis: <≤ 2 sentences>
workstream_count:
  committed: <int>
  planned: <int>
  directional: <int>
bet_count: <int>
not_doing_count: <int>
risk_register_items: <int>
governance_tags:                              # aggregate — see §2.6
  nist_ai_rmf_functions_covered: [MAP, MEASURE, MANAGE, GOVERN]
  owasp_ml_top_10_workstreams: <int>         # workstreams tagged with OWASP ML Top 10 [1]
  mitre_atlas_workstreams: <int>             # workstreams tagged with MITRE ATLAS [2]
  mod_409_gate_dependencies: <int>           # workstreams depending on mod-409 ex-04 gate
capacity_envelope_version: <semver>          # mod-407 capacity portfolio version consumed
conformance_level: L0 | L1 | L2
status: draft | published | superseded
supersedes: <roadmap_id | null>
```

**Sections.**

1. **Executive summary (the spine).** ≤ 1 page. States the
   three-to-five themes of the horizon and the one-sentence
   thesis behind each. This is the only page the CFO / VP
   reads cold; it must stand alone.
2. **Horizon banding.** Half a page. Names the three
   bands (§2.3), the window dates, and the semantic difference
   between them.
3. **Workstream rows.** The body. One row per workstream,
   grouped by spine theme, in the shape of §2.5. The
   `committed` rows come first; the `planned` rows follow;
   the `directional` rows are a narrative list at the end.
4. **Bets.** An explicit block listing every workstream marked
   as a bet, with its kill criterion, named failure path, and
   quarterly review schedule.
5. **Not-doing.** An explicit enumeration of workstreams the
   portfolio considered and declined this horizon. Each item
   has a one-line reason (e.g. "deferred to H+13 pending
   platform gateway consolidation", "declined — covered by
   mod-409 ex-04 gate").
6. **Risk register.** A structured table of portfolio-level
   risks that span workstreams (§2.7).
7. **Governance.** A single page naming the NIST AI RMF [3]
   function coverage, the responsible-AI gate bindings, the
   OWASP ML Top 10 [1] / MITRE ATLAS [2] tagging summary, the
   capacity-envelope version consumed from mod-407, and the
   SLO-catalogue version consumed from mod-408.

A **conformance level** (§2.11) closes the document.

### 2.5 Workstream row shape

Each workstream is a structured row — not a paragraph.

```yaml
workstream_id: <ulid>
name: <string>                                   # short, descriptive
spine_theme: <string>                            # the §2.4 §1 theme this rolls into
band: committed | planned | directional
owner:
  name: <string>
  team: <string>
consumer_teams: [<string>, ...]                  # who depends on this workstream
shipped_criterion:
  description: <one sentence; the objective signal>
  slo_bindings: [<slo_id>, ...]                  # mod-408 SLOs if relevant
  gate_bindings: [<gate_id>, ...]                # mod-409 ex-04 gate(s) if relevant
  policy_bindings: [<policy_id>, ...]            # mod-406 judge policy, etc.
target_date: <iso-week | quarter-band | narrative>
dependencies:
  - workstream_id: <ulid>
    kind: start | ship
    required_by: <iso-week | quarter-band>
  - external:
      system: <string>                           # e.g. sibling-team platform
      milestone: <string>
risks:
  - risk_id: <ulid>                              # §2.7 register ID
    posture: accepted | mitigated | transferred | avoided
cost_posture:
  capacity_class: floor | base | burst | research  # mod-407 band
  capacity_envelope_slice: <string>              # mod-407 cell
  fte_quarters: <number>                         # headcount ask
bet: null | { kill_criterion: <string>, named_failure_path: <string> }
governance_tag:
  nist_ai_rmf_functions: [MAP | MEASURE | MANAGE | GOVERN, ...]
  owasp_ml_top_10: [<string>, ...]               # if safety-bearing
  mitre_atlas: [<string>, ...]                   # if adversarial-exposure-bearing
  mod_409_gate_required: <bool>
status: proposed | scoped | in-flight | shipped | slipped | killed
```

**Rule.** Every workstream in the `committed` band has every
field filled. A `committed` workstream missing `owner`,
`shipped_criterion`, `target_date`, `cost_posture`, or
`governance_tag` is `L0` (§2.11 conformance).

**Rule.** A workstream whose `shipped_criterion` names a safety
family (mod-408 `safety` SLO, mod-409 risk-register entry of
severity ≥ 2) **must** carry non-empty `governance_tag.owasp_
ml_top_10` and `governance_tag.mitre_atlas` entries.

**Rule.** A workstream touching `high-risk` under the EU AI
Act (mod-409 exercise-02 classification) carries `mod_409_
gate_required: true` and a dependency on the mod-409 ex-04
pre-launch gate workstream.

**Rule.** A workstream's `cost_posture.capacity_envelope_
slice` references a mod-407 cell by ID; the mod-407 capacity
portfolio version is pinned in the §2.4 header.

### 2.6 The spine (and how to find it)

The spine is the hardest part of the roadmap to author. A
Staff+ engineer who writes the workstreams first and
extracts the spine last gets a roadmap that is a list of
projects — not a portfolio thesis. The reference approach
inverts this.

**The spine-first procedure.**

1. Read the last four quarters' postmortems (mod-408 ex-04),
   the current risk register (mod-409 ex-01), and the capacity
   portfolio (mod-407 ex-02). List the top five classes of
   recurring pressure the portfolio is under — latency,
   safety, cost, platform fragmentation, eval coverage, hiring
   capacity, vendor concentration, foundation-model migration,
   compliance (EU AI Act), privacy. Rank by recurrence.
2. List the product bets the portfolio is enabling for the
   horizon (not the roadmap owner's authorship but the product
   partner's). Rank by business impact.
3. Intersect: a spine theme is a pressure that meaningfully
   enables or threatens a top product bet. The spine is three
   to five such themes.
4. Draft one thesis sentence per theme. If the thesis
   sentence has more than two clauses, the theme is too broad;
   split it.
5. Validate with a reviewer who was **not** in the drafting
   room. The reviewer should be able to re-derive four of the
   five themes from the inputs. If they cannot, the inputs
   missed something.

**Rule.** A spine theme that no workstream in `committed`
serves is a theme that will not ship in the next quarter;
either demote it to `planned` scope or justify its presence
with a staffing / discovery workstream.

**Rule.** A workstream that does not roll up to a spine theme
is a candidate for the not-doing list; being in the roadmap
without rolling up to the spine is a signal of drift.

### 2.7 Risk register (for the roadmap)

The roadmap's risk register is for **portfolio-level** risks
that span workstreams. Per-workstream technical risks are
carried in the workstream row; the risk register surfaces the
risks that affect the roadmap as a whole.

Shape:

```yaml
risk_id: <ulid>
name: <string>
description: <≤ 2 sentences>
severity_if_realised: low | medium | high
likelihood: low | medium | high
affected_workstreams: [<workstream_id>, ...]
affected_spine_themes: [<theme>, ...]
posture: accepted | mitigated | transferred | avoided
mitigation:
  description: <string>
  owner: <name>
  due: <iso-date>
nist_ai_rmf_function: [MAP | MEASURE | MANAGE | GOVERN, ...]
review_cadence: monthly | quarterly
```

**Standard risk classes the register must at least consider.**

- Foundation-model-vendor concentration (a single gateway
  vendor; ties to mod-407 vendor sensitivity).
- Eval capacity (judge-rollup capacity bounded; see mod-406).
- Reliability debt (unclosed remediation items from mod-408
  ex-04 postmortems).
- Responsible-AI gate throughput (mod-409 ex-04 pre-launch
  gate capacity).
- Capacity-envelope slippage (mod-407 forecast miss leads to
  workstream re-prioritisation).
- Staffing ramp (hiring plan; cross-link to exercise-03
  hiring-loop calibration in this module).
- Regulatory / compliance exposure (EU AI Act high-risk
  reclassification per mod-409 ex-02; NIST AI RMF [3] MAP-1).
- Safety incidents (mod-408 `safety`-family SLO breach halting
  a workstream).

**Rule.** A register entry with `severity_if_realised: high`
and `likelihood: high` **must** have `posture ∈ {mitigated,
avoided}`; `accepted` is not legitimate for high-high.

### 2.8 Worked instantiation — `MidscaleSaaS` roadmap

> Workloads, dates, and cell names below are **scaffolded
> illustrative**, consistent with the `MidscaleSaaS` scaffold
> used across this module and its companions. Do not cite as
> real roadmap facts.

**Header.**

```yaml
roadmap_id: 01JM1A...
portfolio: MidscaleSaaS
version: 3.0.0
published_at: 2026-12-18
owner:
  name: "<staff-ml-engineer>"
  role: Staff+ ML
reviewers:
  - name: "<engineering-director>"
    role: Director of Engineering
  - name: "<product-partner>"
    role: VP Product
  - name: "<finance-partner>"
    role: FP&A Director
  - name: "<rai-lead>"
    role: Responsible-AI Lead
horizon:
  committed_window: 2027-01-01..2027-03-31
  planned_window: 2027-04-01..2027-09-30
  directional_window: 2027-10-01..2028-06-30
spine:
  - theme: safety-bearing assistant rollout
    thesis: "The assistant surface must reach L2 safety SLO conformance (mod-408 ex-01) and a published pre-launch gate pass (mod-409 ex-04) before adding new user-facing surfaces."
  - theme: shared gateway consolidation
    thesis: "Move all foundation-model inference traffic through a single gateway to collapse vendor concentration risk and enable eval coverage (mod-405, mod-406)."
  - theme: eval coverage
    thesis: "Lift judge rollup coverage from narrow to broad across safety, hallucination, and task-success dimensions (mod-406 ex-02)."
  - theme: cost discipline
    thesis: "Hit the mod-407 ex-04 TCO envelope by Q2 2027 without regressing safety or latency."
  - theme: reliability posture
    thesis: "Close the long-tail Sev-3 recurrences surfaced in the last two quarters' mod-408 ex-04 postmortems; keep every safety-family SLO at L2."
workstream_count:
  committed: 8
  planned: 7
  directional: 5
bet_count: 3
not_doing_count: 6
risk_register_items: 9
governance_tags:
  nist_ai_rmf_functions_covered: [MAP, MEASURE, MANAGE, GOVERN]
  owasp_ml_top_10_workstreams: 5
  mitre_atlas_workstreams: 3
  mod_409_gate_dependencies: 4
capacity_envelope_version: 2.1.0
conformance_level: L2
status: published
supersedes: 01JK...
```

**§1 Executive summary.** The portfolio is organised this
horizon around five themes (above). The committed quarter
ships the gateway v1 cutover, two safety-eval expansions, and
the first pre-launch gate pass for the assistant's
recommendation feature. The planned quarters add eval
coverage breadth, the retrieval-workload SLO uplift, and the
foundation-model-vendor diversification bet. The directional
band points at model-cost compression, agentic-surface
feasibility, and the EU AI Act compliance refresh.

**§3 Workstream rows (committed, excerpt).**

```yaml
- workstream_id: 01JM1AWSTGT-001
  name: "Foundation-model gateway v1 cutover (ranking traffic)"
  spine_theme: "shared gateway consolidation"
  band: committed
  owner: { name: "<platform-features-tl>", team: platform-features }
  consumer_teams: [ranking, support-triage, fraud]
  shipped_criterion:
    description: "100% of ranking foundation-model traffic flows through the shared gateway; previous direct-vendor path is retired."
    slo_bindings: [slo_ranking_latency_p95_ue1, slo_gateway_dependency_health_ue1]
    gate_bindings: []
    policy_bindings: []
  target_date: 2027-02-26
  dependencies:
    - workstream_id: 01JM1AWSTGT-004
      kind: ship
      required_by: 2027-01-29
  risks:
    - risk_id: 01JM1ARISK-003
      posture: mitigated
  cost_posture:
    capacity_class: base
    capacity_envelope_slice: ue1-gpu-base-q1
    fte_quarters: 2.5
  bet: null
  governance_tag:
    nist_ai_rmf_functions: [MANAGE, MEASURE]
    owasp_ml_top_10: []
    mitre_atlas: []
    mod_409_gate_required: false
  status: in-flight

- workstream_id: 01JM1AWSTGT-002
  name: "Assistant pre-launch gate pass (recommendation feature)"
  spine_theme: "safety-bearing assistant rollout"
  band: committed
  owner: { name: "<support-triage-tl>", team: support-triage }
  consumer_teams: [support-triage, product-core]
  shipped_criterion:
    description: "Pre-launch gate passes against mod-409 ex-04 charter; model card and datasheet published; risk register updated."
    slo_bindings: [slo_assistant_safety_ue1]
    gate_bindings: [gate_mod409_ex04_prelaunch]
    policy_bindings: [policy_mod406_judge_safety]
  target_date: 2027-03-19
  dependencies:
    - workstream_id: 01JM1AWSTGT-005
      kind: ship
      required_by: 2027-02-26
    - external:
        system: "legal / privacy review"
        milestone: "privacy-by-design sign-off"
  risks:
    - risk_id: 01JM1ARISK-001
      posture: mitigated
    - risk_id: 01JM1ARISK-004
      posture: accepted
  cost_posture:
    capacity_class: base
    capacity_envelope_slice: ue1-gpu-base-q1
    fte_quarters: 3.0
  bet: null
  governance_tag:
    nist_ai_rmf_functions: [MAP, MEASURE, MANAGE, GOVERN]
    owasp_ml_top_10: ["ML05: Model Output Integrity"]
    mitre_atlas: ["AML.T0051: LLM Prompt Injection"]
    mod_409_gate_required: true
  status: in-flight
```

**§4 Bets (excerpt).**

- *Foundation-model-vendor diversification.* `planned`.
  Kill criterion: by `H+9`, a second-vendor pathway through
  the shared gateway has not reached 10 % traffic without
  regressing latency or safety SLOs. Named failure path:
  second-vendor safety baseline is materially worse than
  primary, forcing continued concentration.
- *Agentic surface feasibility spike.* `directional`. Kill
  criterion: by `H+12`, no product surface has adopted the
  agentic pattern with a passing mod-409 ex-04 gate. Named
  failure path: safety eval does not extend to multi-step
  tool use without a re-architecting of the judge policy
  (mod-406 ex-02).
- *Sev-3 recurrence closure.* `committed`. Kill criterion:
  if by end of Q1 2027 the rolling-90-day recurrent-Sev-3
  count has not halved from the 2026-Q4 baseline, the
  reliability posture is re-prioritised at the portfolio-
  review gate.

**§5 Not-doing (excerpt).**

- "In-house pre-training of a foundation model". Reason:
  mod-403 programme not resourced this horizon; vendor
  concentration risk mitigated instead through diversification
  bet.
- "Chargeback allocation to product P&L". Reason: downstream
  of mod-407 ex-04; allocation key published, chargeback
  owned by finance.
- "Per-team eval harnesses". Reason: consolidated into the
  mod-406 ex-02 judge platform; per-team duplication is
  churn.
- "Dataset annotation platform rebuild". Reason: existing
  platform meets quality bar for the horizon; rebuild
  considered a `directional` candidate for `H+18`.
- "Federated training". Reason: no product surface requires
  it; revisit when data-locality compliance (mod-409 ex-02)
  moves the needle.
- "LLM-powered internal ops copilot". Reason: not a
  portfolio product bet this horizon; product-core may pick
  up independently.

**§6 Risk register (excerpt).**

| ID | Name | Severity | Likelihood | Posture | Mitigation |
|---|---|---|---|---|---|
| 01JM1ARISK-001 | Assistant safety-eval capacity bounded by judge-rollup throughput (mod-406) | high | medium | mitigated | eval-coverage workstream adds a second judge-rollup cluster by Q2 2027 (owner: `<platform-eval-tl>`) |
| 01JM1ARISK-003 | Foundation-model-vendor concentration on gateway v1 | high | high | mitigated | diversification bet in `planned` band; monthly review |
| 01JM1ARISK-004 | EU AI Act reclassification of assistant to high-risk (mod-409 ex-02) | medium | medium | mitigated | pre-launch gate workstream in `committed`; legal review on cadence |

**§7 Governance.** The `H+0 … H+3` committed workstreams
cover all four NIST AI RMF [3] functions (MAP via gate
workstreams, MEASURE via SLO bindings, MANAGE via risk
register, GOVERN via published roadmap itself). Five
workstreams carry OWASP ML Top 10 [1] tags; three carry
MITRE ATLAS [2] tags. Four workstreams depend on the mod-409
ex-04 pre-launch gate. The capacity envelope consumed is
version 2.1.0 of the mod-407 ex-02 portfolio; the SLO
catalogue consumed is the mod-408 ex-01 standard.

### 2.9 Cadence and governance

- **Quarterly republication.** New minor-version roadmap at
  the start of each quarter; the portfolio-review gate signs
  off. SemVer: major bumps on a spine change; minor bumps on
  quarterly republication; patch bumps on in-quarter revisions.
- **Biweekly reread.** The owner rereads the roadmap with
  their manager every two weeks. The goal is not to replan;
  the goal is to catch slip signals early (a `committed`
  workstream whose shipped-criterion is drifting), flag new
  risks, and update statuses.
- **Portfolio-review gate.** Quarterly. Attendees as named in
  §2.8 header. Pre-reads: the current roadmap, the mod-407
  TCO roll-up, the mod-408 reliability review, and the
  mod-409 risk register. Output: signed-off next-quarter
  version, and a published "what changed" note.
- **Supersession.** A roadmap is superseded in two cases: at
  quarterly republication (the normal path), or at an
  in-quarter revision when a `committed` workstream slips
  materially. The old version flips to `superseded` with a
  `supersedes_by` field; the new version records
  `supersedes:` the old. History is preserved; not rewritten.
- **Publication CI.** See §2.10.

### 2.10 Publication CI checks

A roadmap is published only after passing these automated and
reviewer checks.

**Automated (template CI).**

- Header YAML parses and conforms to §2.4 schema.
- `horizon.committed_window` covers at least one quarter and
  no more than one.
- `spine` has three to five entries; each has a thesis.
- Every workstream row in the `committed` band has every
  §2.5-required field filled.
- Every `shipped_criterion.slo_bindings[*]` resolves to a
  mod-408 ex-01 catalogue SLO.
- Every `shipped_criterion.gate_bindings[*]` resolves to a
  mod-409 ex-04 gate.
- Every dependency resolves to a declared workstream or an
  external system block with `system` + `milestone`.
- Every workstream marked as touching a `safety`-family SLO
  carries non-empty `governance_tag.owasp_ml_top_10` and
  `governance_tag.mitre_atlas`.
- Every workstream flagged `mod_409_gate_required: true`
  carries a dependency on the mod-409 ex-04 gate workstream.
- `capacity_envelope_version` resolves to a published mod-407
  ex-02 portfolio version.
- Risk register entries with `severity_if_realised: high` and
  `likelihood: high` are not `posture: accepted`.

**Reviewer (portfolio-review gate).**

- Spine themes are three to five; each has a workstream in
  `committed` serving it.
- Every bet has a kill criterion and a named failure path.
- Not-doing list has at least five items.
- Risk register covers the standard classes in §2.7.
- `NEGOTIATE` clauses are resolved before publication.
- The "what changed" note is non-trivial and names the
  spine / workstream / bet changes relative to the previous
  version.

A roadmap that fails any automated check cannot be published;
one that fails a reviewer check is returned for revision.

### 2.11 Conformance levels

Mirrors the three-tier `L0 / L1 / L2` shape used elsewhere in
the portfolio standards.

| Level | Header | Spine | Workstreams | Bets / Not-doing | Risk | Governance |
|---|---|---|---|---|---|---|
| **L0** | partial | not pinned | prose list | mixed into workstreams | ad-hoc | none |
| **L1** | full §2.4 schema | 3–5 themes with thesis | `committed` rows per §2.5 | bets and not-doing lists present | standard-class risks present | NIST AI RMF [3] function tags where applicable |
| **L2** | `L1` plus SemVer'd supersession chain | `L1` plus a reviewer-replicated spine (§2.6 validation) | `L1` plus every `committed` row passes publication CI without override | `L1` plus every bet has a quarterly review entry | `L1` plus high-high risks are mitigated or avoided | `L1` plus OWASP / ATLAS / mod-409 gate dependency tags on relevant workstreams, published cadence |

`L1` is baseline. `L2` is required for a Staff+ roadmap at
portfolio scope.

---

## Implementation

The deliverable is **the roadmap document + the worked
instantiation + the publication CI checklist**. Step-by-step
execution for a learner is:

1. Read mod-408 ex-04 postmortems (last four quarters),
   mod-409 ex-01 risk register, and mod-407 ex-02 capacity
   portfolio. Note recurring pressure classes.
2. Interview the product partner for the horizon's product
   bets. Note business-impact ranking.
3. Draft the §2.6 spine (three-to-five themes with thesis).
   Validate with a non-drafting reviewer.
4. For each spine theme, enumerate the workstreams the theme
   requires in `committed` / `planned` / `directional`.
5. For each workstream in `committed`, fill §2.5 completely;
   bind `shipped_criterion` to mod-408 / mod-406 / mod-409
   artefacts; populate `governance_tag`.
6. Author the §2.7 risk register; cover the standard classes;
   assign postures and mitigations.
7. Author the §2.4 §5 not-doing list; enumerate at least
   five declined candidate workstreams with one-line reasons.
8. Convert `committed` candidates with high uncertainty to
   bets per §2.1; name kill criteria and failure paths.
9. Author the §2.4 §7 governance page; list NIST AI RMF [3]
   coverage, OWASP ML [1] / MITRE ATLAS [2] tagging summary,
   capacity-envelope version, SLO-catalogue version.
10. Wire §2.10 publication CI (automated subset in the
    roadmap repo; reviewer subset in the gate checklist).
11. Publish; schedule biweekly reread; schedule the next
    portfolio-review gate at the quarter boundary.

---

## 3. Validation steps

A finished Staff+ ML program roadmap passes all of these
checks before publication.

- [ ] §2.1 vocabulary pins Roadmap, Horizon, Spine,
      Workstream, Bet, Not-doing, Shipped-criterion,
      Dependency, Risk, Governance tag.
- [ ] §2.2 scope and ≥ five non-goals named (sprint planning,
      product strategy, staffing plan, incident response,
      commit-level decisions).
- [ ] §2.3 horizon banding (`committed` / `planned` /
      `directional`) with per-band required workstream
      fields.
- [ ] §2.4 header schema enumerates all required YAML
      fields; §2.4 enumerates all seven sections.
- [ ] §2.4 §1 executive summary fits on one page and stands
      alone.
- [ ] §2.5 workstream row shape enumerates every field; all
      `committed` rows fill every required field.
- [ ] §2.5 rule binds `shipped_criterion` to mod-408 / mod-406
      / mod-409 artefacts for safety-bearing workstreams.
- [ ] §2.5 rule requires `governance_tag.owasp_ml_top_10`
      and `governance_tag.mitre_atlas` on safety-bearing
      workstreams.
- [ ] §2.5 rule requires dependency on mod-409 ex-04 gate for
      `mod_409_gate_required: true` workstreams.
- [ ] §2.6 spine-first procedure is followed; a reviewer not
      in the drafting room can re-derive four of the five
      themes.
- [ ] §2.7 risk register covers at least the standard risk
      classes named (vendor concentration, eval capacity,
      reliability debt, RAI gate throughput, capacity
      slippage, staffing ramp, regulatory, safety incident).
- [ ] §2.7 rule enforces: no high-high risk is `accepted`.
- [ ] §2.8 worked instantiation fills §2.4 header and all
      seven sections against `MidscaleSaaS`.
- [ ] §2.9 cadence defines quarterly republication, biweekly
      reread, portfolio-review gate, supersession policy,
      SemVer rules.
- [ ] §2.10 publication CI checks enumerate both automated
      and reviewer subsets.
- [ ] §2.11 conformance levels `L0 / L1 / L2` defined;
      Staff+ portfolio-scope roadmap requires `L2`.

**Reviewer check — ask the author three cold questions:**

- *"Name three workstreams the portfolio is explicitly
  **not** doing this horizon and why."* (Tests §2.4 §5. A
  roadmap author who cannot name three declined candidates
  did not make a decision — they made a list.)
- *"A committed workstream slips its ship date by three
  weeks. What triggers?"* (Tests §2.3 rule and §2.9
  supersession policy: a roadmap revision is triggered;
  dependent workstreams re-dated; if the slip breaks a bet
  kill criterion, the bet is re-decided at the next gate.)
- *"The spine has four themes. Pick one and name the
  specific committed workstream that proves the theme will
  ship this quarter."* (Tests §2.6: every spine theme has a
  serving `committed` workstream; a theme without one is a
  theme that will not ship.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing roadmap is ≥ 2 on every
row and ≥ 22 total out of 33.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 5 non-goals | plus pointers to mod-405 / 406 / 407 / 408 / 409 |
| **Vocabulary** | not pinned | pinned, no "bet" | pinned, includes bet, not-doing, shipped-criterion | plus distinction dependency vs risk vs bet |
| **Header schema** | partial YAML | ≥ 10 fields | all §2.4 schema fields | plus derived-from-mod-407 capacity-envelope version and mod-408 SLO catalogue version pinned |
| **Spine** | absent | ≥ 5 themes with no thesis | 3–5 themes with thesis each | plus every theme has a serving `committed` workstream (§2.6) |
| **Workstream rows** | prose paragraphs | partial rows | all §2.5 fields on every `committed` row | plus every `shipped_criterion` binds to mod-408 / 406 / 409 artefacts |
| **Bets** | absent | listed without kill criteria | each bet has kill criterion and named failure path | plus quarterly review entry per bet |
| **Not-doing** | absent | ≤ 2 items | ≥ 5 items with one-line reasons | plus declined items trace to spine-theme rejection or `directional` reservation |
| **Risk register** | absent | 1–2 ad-hoc rows | standard risk classes covered with posture / mitigation / owner | plus high-high risks are mitigated or avoided; §2.7 rule enforced |
| **Governance tags** | absent | NIST AI RMF [3] mentioned | NIST [3] functions on every workstream, OWASP [1] / ATLAS [2] where applicable | plus mod-409 gate dependencies traced |
| **Cadence** | absent | republication only | republication + biweekly reread + gate + supersession | plus SemVer rules and in-quarter revision trigger |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus Staff+ portfolio-scope → `L2` |

Reviewer heuristics — reject on sight if:

- The spine section is missing or the spine is more than five
  themes.
- A `committed` workstream has no shipped-criterion or no
  target date.
- Dependencies are narrative ("depends on the platform team")
  rather than typed references to workstreams or external
  systems.
- No not-doing list, or fewer than three items.
- Bets are mixed into the workstream rows without an explicit
  bets block and without kill criteria.
- Risk register is absent or does not include the standard
  classes (§2.7).
- A workstream on a safety family is not tagged with OWASP
  ML Top 10 [1] / MITRE ATLAS [2] where applicable.
- A workstream flagged for the mod-409 ex-04 gate has no
  dependency on the gate workstream.
- No supersession policy — the old roadmap is overwritten.
- A high-likelihood high-severity risk is marked `accepted`
  without an explicit justification referenced in the
  portfolio-review gate notes.

---

## 5. Common mistakes

- **Roadmap-as-wishlist.** Workstreams but no spine, no
  dependencies, no not-doing list. Reads as a project tracker.
  Fix: §2.6 spine-first procedure; §2.4 §5 not-doing required.
- **Shipped-criterion as sentiment.** "Users happier"; "team
  more confident". Not a signal. Fix: §2.5 `shipped_criterion`
  binds to a named SLO / gate / policy ID.
- **Committed bets.** A high-uncertainty workstream in the
  `committed` band with no kill criterion. Guarantees slip
  and re-planning. Fix: §2.1 bet definition; §2.3 rule — bets
  live in `planned` / `directional` only.
- **No horizon banding.** Everything is "this year" or "next
  year". Readers cannot tell firm from soft from narrative.
  Fix: §2.3 three-band split; per-band field requirements.
- **Dependency as narrative.** "Depends on the platform
  team." Not resolvable; not dated; not actionable. Fix: §2.5
  `dependencies[*].workstream_id` or `external { system,
  milestone }`; dated.
- **Spine inferred from workstreams.** Workstreams are listed
  and the spine is extracted at the end. The spine is a list
  of workstream names, not a thesis. Fix: §2.6 spine-first.
- **No not-doing list.** Roadmap is additive-only; declined
  options are not visible; next quarter the same declined
  options resurface. Fix: §2.4 §5 required; ≥ five items.
- **No risk register.** Risks are in the workstream rows
  only; portfolio-spanning risks are invisible. Fix: §2.7
  register; standard classes required.
- **Governance tags omitted on safety workstreams.** A
  safety-bearing workstream is not tagged with OWASP ML Top
  10 [1] / MITRE ATLAS [2]; the roadmap cannot be audited
  against the responsible-AI gate (mod-409 ex-04). Fix:
  §2.5 rule.
- **No publication CI.** Roadmap drift accumulates across
  quarters; schema evolves silently. Fix: §2.10 automated and
  reviewer checks.
- **Supersession collapses history.** The new roadmap
  overwrites the previous; the audit trail is lost. Fix:
  §2.9 — original preserved with `superseded` status.
- **High-high risk accepted.** A high-severity high-likelihood
  risk is marked `accepted` without justification. Fix: §2.7
  rule — no high-high `accepted`.
- **No capacity binding.** Workstreams do not reference the
  mod-407 capacity envelope; capacity slippage invalidates
  the roadmap without a linked trigger. Fix: §2.5
  `cost_posture.capacity_envelope_slice` + §2.4 header
  `capacity_envelope_version`.
- **One-shot authoring.** Roadmap is written once at the
  start of the horizon and not revisited. Drifts out of
  reality within a quarter. Fix: §2.9 biweekly reread + the
  portfolio-review gate.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Supplies the per-workstream `governance_tag.owasp_
  ml_top_10` vocabulary; required for safety-bearing
  workstreams per §2.5. Referenced in §2.8's worked
  instantiation via ML05 (Model Output Integrity).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Supplies the per-workstream
  `governance_tag.mitre_atlas` vocabulary; required for
  workstreams on surfaces exposed to adversarial techniques.
  Referenced in §2.8 via AML.T0051 (LLM Prompt Injection).
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The GOVERN function supplies the
  accountability binding for the roadmap-as-published-
  artefact: named owner, named reviewers, versioned
  publication, and a gate. MAP, MEASURE, and MANAGE supply
  per-workstream function tags; the §2.4 header aggregates
  function coverage so the portfolio-level RMF alignment is
  not derived.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: mod-401 Staff ML role scope — the role-and-scope
  framing the roadmap owner uses to decide which bets to
  take and which workstreams fall inside vs outside the
  Staff+ engineer's purview.
- Related: mod-405 ML platform strategy — the platform
  substrate workstreams the roadmap sequences against;
  consolidation themes land here.
- Related: mod-406 cross-team eval and experimentation — the
  judge-rollup capacity constraint and judge policy that
  bound safety workstream feasibility.
- Related: mod-407 capacity / cost / TCO — the capacity
  envelope the roadmap binds against via
  `capacity_envelope_version`; the TCO model consumes the
  roadmap's cost-posture rows.
- Related: mod-408 portfolio reliability — the SLO families,
  severity matrix, incident-command drill, and postmortems
  that feed the risk register and the reliability-posture
  spine theme.
- Related: mod-409 responsible AI at portfolio scope — the
  risk register entries, EU-AI-Act classification, and
  pre-launch gate workstream dependencies named in the
  governance section.
- Related: mod-410 exercise-02 (Executive-Audience RFC
  Portfolio) — individual workstream RFCs published under
  that exercise's template cross-link into this roadmap's
  workstream rows.
- Related: mod-410 exercise-03 (Staff+ Hiring Loop
  Calibration) — the staffing-ramp risk class (§2.7) ties
  to the hiring workstream owned under exercise-03.
- Learning file:
  `lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-01-multi-quarter-ml-program-roadmap.md`
  (authoritative source for the exercise brief; this
  solution should be read alongside it).
