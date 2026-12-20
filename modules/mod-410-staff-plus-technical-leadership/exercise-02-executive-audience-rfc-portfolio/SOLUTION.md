# Exercise 02 — Executive-Audience RFC Portfolio (Solution)

Reference solution for
`lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-02-executive-audience-rfc-portfolio.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio of
executive-audience RFCs** — a template plus three worked RFCs
plus a review cadence — that let a Staff+ ML engineer run
cross-team technical decisions with a VP-or-above as a
primary reader. The problem the exercise targets is
specific: Staff+ ML engineers typically write engineer-to-
engineer RFCs and discover, at the portfolio-review gate,
that the exec reader could not reconstruct the decision from
the document. This exercise fixes the gap at the template
level, not the author level.

The reference answer does three things:

- Fixes an **RFC template shape** (header + one-page exec
  summary + context + options + decision + risks +
  implementation + governance tags + conformance level)
  that works for both engineer and exec readers from the
  same artefact.
- Walks **three worked RFC instantiations** on the
  `MidscaleSaaS` scaffold — one per decision shape (a go /
  no-go on a bet; a sequence / dependency decision; a
  standards / policy decision) — so the learner sees the
  template exercised under all three load patterns.
- Supplies a **rubric, a reviewer-question list, and a
  publication cadence** so the RFCs are discoverable,
  versioned, and auditable without re-interviewing the
  author.

> The RFC's success criterion is boring. If a VP who has
> not been in the drafting room can read the one-page exec
> summary, ask one question, read the §4 decision section's
> answer, and sign off within 20 minutes, the RFC works.
> If the same reader has to scroll through an engineer-level
> design doc to find the decision, the RFC is missing its
> exec surface.

This solution is bound to the module and its companions:

- **mod-410 exercise-01 (roadmap)** sequences the RFCs. An
  RFC that is not referenced by a workstream in the current
  roadmap is suspect; an RFC that lands outside the
  roadmap's spine is a candidate for the not-doing list.
- **mod-409 exercise-04 (pre-launch gate)** supplies the
  safety-bearing RFC governance block (model card,
  datasheet, risk register binding).
- **mod-408 exercise-04 (postmortem template)** supplies the
  precedent block an RFC may cite — if the RFC is addressing
  a class of incident, the postmortem IDs are named.
- **mod-406 exercise-02 (judge policy)** supplies the
  eval binding for RFCs touching safety or quality SLOs.

---

## 2. Worked answer

### 2.1 Vocabulary (pin at the top of the template)

- **RFC.** A versioned, structured, portfolio-scope technical
  decision document. Not a design doc (RFCs decide; design
  docs describe). Not a one-pager (RFCs carry options and
  rejection reasoning). Not a strategy document (RFCs commit
  to a specific decision at a specific time).
- **Exec reader.** The highest-ranking reviewer the RFC
  requires a sign-off from — a Director, VP, or above. The
  exec reader's time-budget is 20 minutes; the exec surface
  of the RFC (header + §1) must fit that budget.
- **Engineer reader.** A Staff+ peer, a tech lead, or an
  implementing engineer. Reads the full RFC; the engineer
  surface (§2 context, §3 options, §4 decision, §5 risks,
  §6 implementation) must give them enough to execute.
- **Option.** A named alternative the RFC considered. Every
  RFC enumerates at least three options (including the
  status-quo / "do-nothing" option); fewer than three means
  the author did not explore.
- **Decision.** The option chosen, with the reasoning that
  bound the choice to the context and the rejection
  reasoning for each other option. The decision section is
  the only section the exec reader must trust; its
  truthfulness is the RFC's integrity.
- **Decision kind.** One of three shapes (§2.3): `bet`
  (yes / no on a workstream whose outcome is uncertain),
  `sequence` (the order and dependencies of two or more
  workstreams), `standard` (a policy or template that
  constrains future work).
- **Reversibility.** The cost of reversing the decision if
  the RFC turns out wrong. Named: `cheap` (hours–days to
  reverse), `moderate` (weeks), `expensive` (quarters).
  Reversibility ties directly to the depth of exec review
  required — cheap decisions do not need an RFC; expensive
  ones need the full §2.4 shape.
- **Precedent.** A prior RFC, postmortem, or standards
  document whose outcome bounds this RFC. Cited by ID.
- **NEGOTIATE.** A clause the author wants but has not
  socialised with the counter-party. Legitimate in a draft;
  blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- An RFC template that produces engineer- and exec-readable
  artefacts from the same document.
- Three worked RFC instantiations covering the three
  `decision_kind` shapes (`bet`, `sequence`, `standard`).
- A publication, review, and supersession cadence.
- Bindings into roadmap, postmortem template, risk register,
  pre-launch gate, and judge policy.

**Non-goals.**

- Design docs. An RFC decides; a design doc describes. The
  RFC may reference a design doc as an appendix, but the RFC
  is not the design doc.
- Post-decision execution tracking. An RFC commits to a
  decision; the roadmap (mod-410 ex-01) tracks the
  workstream that executes it.
- Low-reversibility decisions. Decisions with
  `reversibility: cheap` and no safety-SLO / RAI-gate
  exposure can be made in pull requests or ADRs, not RFCs.
- One-reviewer sign-offs. An RFC has at least an exec reader
  and a non-author Staff peer reviewer; sign-off from only
  one person is a design doc, not an RFC.
- Draft-forever documents. An RFC that has been in draft
  for ≥ 30 days without a decision is closed as `expired`
  and must be reopened explicitly (§2.9 cadence).

### 2.3 Decision kinds (three shapes the template covers)

Every RFC is exactly one of three shapes. The shape affects
the §4 decision section's structure and the §3 options
enumeration.

| Kind | What it decides | Options look like | Decision section emphasises |
|---|---|---|---|
| `bet` | Whether to take an uncertain workstream | "take with budget X", "take with reduced scope X′", "do not take; revisit at H+N" | kill criteria, named failure path, reversibility |
| `sequence` | The order / dependencies of two or more workstreams | "A before B", "B before A", "parallelise with explicit synchronisation", "do neither" | critical-path analysis, dependency graph, slip impact |
| `standard` | A policy or template that constrains future work | "adopt proposal X", "adopt proposal X with modifications", "adopt a different proposal Y", "do not adopt a standard" | scope of applicability, conformance ladder, revision cadence |

**Rule.** The `decision_kind` is declared in the §2.4 header;
the §3 options and §4 decision sections conform to the
kind-specific emphases.

**Rule.** An RFC that does not fit one of the three shapes is
either a design doc (if it describes rather than decides) or
a strategy document (if it decides at a higher-than-portfolio
level).

### 2.4 Template shape

The RFC is a markdown document with a machine-readable YAML
header + seven sections. The header + §1 constitute the exec
surface; the full document is the engineer surface.

**Header (YAML front-matter).**

```yaml
rfc_id: <ulid>
title: <string>                                  # ≤ 80 chars, decision-naming
decision_kind: bet | sequence | standard
portfolio: <string>                              # e.g. MidscaleSaaS
version: <semver>                                # bumped on material revisions
status: draft | in-review | decided | superseded | expired
decided_at: <iso-8601 | null>
author:
  name: <string>
  team: <string>
exec_reader:                                     # the VP-level sign-off
  name: <string>
  role: <string>
reviewers:                                       # non-author Staff peers
  - name: <string>
    role: <string>
  - name: <string>
    role: <string>
reversibility: cheap | moderate | expensive
roadmap_bindings:                                # mod-410 ex-01 workstreams
  - workstream_id: <ulid>
    kind: funds | serves | blocks
precedents:
  - kind: rfc | postmortem | standard
    id: <ulid>
    note: <≤ 1 sentence>
governance_tag:
  nist_ai_rmf_functions: [MAP | MEASURE | MANAGE | GOVERN, ...]
  owasp_ml_top_10: [<string>, ...]               # if safety-bearing
  mitre_atlas: [<string>, ...]                   # if adversarial-exposure-bearing
  mod_409_gate_required: <bool>
  mod_409_gate_binding_id: <ulid | null>
option_count: <int>
conformance_level: L0 | L1 | L2
supersedes: <rfc_id | null>
supersedes_by: <rfc_id | null>
```

**Sections.**

1. **Executive summary.** ≤ 1 page. Structured in four
   subsections — all ≤ 100 words each: *context in one
   paragraph; the decision; the top risk; what signs off*.
   The exec reader reads this and nothing else to sign off.
   If the decision or the top risk is not on this page, the
   RFC is `L0` (§2.11).
2. **Context.** What is the system, what is the pressure
   creating the decision, what precedent (roadmap workstream,
   postmortem, prior RFC) applies. ≤ 2 pages.
3. **Options.** An enumeration of alternatives (≥ 3; the
   first is always the status-quo / "do-nothing"). Per
   option: name, short description, cost, risk, time to
   value, reversibility. Options compared on a single
   consistent set of criteria, declared at the top of the
   section.
4. **Decision.** The option chosen. States the chosen
   option by name; states the reasoning that bound the
   choice to the context (the §2 pressure); states the
   rejection reasoning for each other option — one sentence
   each. For `bet` kind, states kill criteria and named
   failure path. For `sequence` kind, states critical-path
   analysis and slip impact. For `standard` kind, states
   scope of applicability and revision cadence.
5. **Risks and mitigations.** Risks the decision opens or
   leaves open. Per risk: severity, likelihood, posture,
   mitigation, owner. Ties into mod-410 ex-01 §2.7 risk
   register where portfolio-level.
6. **Implementation.** What ships and by when. For a `bet`
   RFC, the workstream row (mod-410 ex-01 §2.5) referenced
   is named by ID. For a `sequence` RFC, the two or more
   workstreams and their revised dependencies. For a
   `standard` RFC, the policy artefact and its version /
   publication path.
7. **Governance and tags.** NIST AI RMF [3] function
   coverage of the decision; OWASP ML Top 10 [1] / MITRE
   ATLAS [2] tags if safety- or adversarial-exposure-
   bearing; mod-409 ex-04 gate binding if `high-risk` under
   mod-409 ex-02 classification.

A **conformance level** (§2.11) closes the document.

### 2.5 The exec surface — what fits on §1

The §1 exec summary is the hardest page to write and the
easiest to get wrong. The reference approach is to write §2–7
first, draft §1 last from those sections, then test §1 in
isolation with a VP-level reader who has not read §2–7.

**Rule.** §1's *context in one paragraph* names the system
and the pressure in plain language. Jargon is spelled out
once or avoided. The exec reader must not be required to
read §2 to understand §1.

**Rule.** §1's *decision* names the chosen option, the
reversibility, and the top one or two expected costs. It does
not re-explain the options.

**Rule.** §1's *top risk* is the single risk that, if it
materialises, would invalidate the decision. Not a list — one
risk, named. If the author cannot pick one, the decision is
underspecified.

**Rule.** §1's *what signs off* names the exec reader, the
reviewer list, and the date by which the decision closes.

### 2.6 Worked instantiation A — `bet` RFC

> Workloads, dates, and cell names below are **scaffolded
> illustrative**, consistent with the `MidscaleSaaS` scaffold
> used across this module and its companions. Do not cite as
> real RFC facts.

**Title.** "Diversify foundation-model gateway to a second
vendor for ranking traffic."

**Header.**

```yaml
rfc_id: 01JMBET-001
title: "Diversify foundation-model gateway to a second vendor for ranking traffic"
decision_kind: bet
portfolio: MidscaleSaaS
version: 1.0.0
status: in-review
decided_at: null
author: { name: "<staff-ml-engineer>", team: platform-features }
exec_reader: { name: "<vp-engineering>", role: VP Engineering }
reviewers:
  - { name: "<director-ml>", role: Director of ML }
  - { name: "<staff-ranking>", role: Staff ML Engineer, Ranking }
  - { name: "<finance-partner>", role: FP&A Director }
reversibility: moderate
roadmap_bindings:
  - { workstream_id: 01JM1AWSTGT-009, kind: funds }
precedents:
  - { kind: postmortem, id: 01PMGW-2026Q3-02, note: "gateway vendor regional outage; concentration risk surfaced." }
  - { kind: rfc, id: 01JMGW-2026-02, note: "gateway v1 cutover decision." }
governance_tag:
  nist_ai_rmf_functions: [MAP, MEASURE, MANAGE]
  owasp_ml_top_10: ["ML05: Model Output Integrity", "ML06: AI Supply Chain Attacks"]
  mitre_atlas: ["AML.T0010: ML Supply Chain Compromise"]
  mod_409_gate_required: false
  mod_409_gate_binding_id: null
option_count: 4
conformance_level: L2
supersedes: null
```

**§1 Exec summary.**

*Context.* The ranking workload's foundation-model inference
flows entirely through a single vendor via the shared
gateway. A regional outage in 2026-Q3 (postmortem
`01PMGW-2026Q3-02`) exceeded the latency SLO's budget for
the quarter and forced manual traffic draining. A single-
vendor posture carries both availability and pricing
sensitivity.

*Decision.* Take the bet. Stand up a second vendor pathway
through the gateway, routed by a feature flag, and ramp
ranking traffic to the second vendor to 10 % of total by
`H+9` (end of Q3 2027). Expected incremental cost: ~`X %` of
the ranking capacity envelope (mod-407 ex-02 cell `ue1-
gpu-base-q2`). Reversibility: moderate — the pathway can be
retired in ~4 weeks if the bet fails. Kill criterion: if
the second vendor's latency P95 regresses by ≥ 15 % against
the primary, or if its safety SLO is materially worse, the
bet is retired.

*Top risk.* The second vendor's safety baseline (judge-
rollup on mod-406 ex-02 safety policy) is materially worse
than the primary, forcing continued concentration.
Mitigation: judge-rollup extension in `H+0 … H+3`; see §5.1.

*What signs off.* `<vp-engineering>` by 2027-01-10;
reviewers above.

**§2 Context.**

The gateway v1 cutover (RFC `01JMGW-2026-02`) consolidated
ranking traffic through one vendor at the cost of
concentration risk. The postmortem `01PMGW-2026Q3-02`
assigned a remediation item to "introduce a second-vendor
pathway" with no owner at close. This RFC claims the
remediation, binds it to a roadmap workstream
(`01JM1AWSTGT-009`), and converts it to a bet because the
outcome is uncertain on both cost and safety dimensions.

The pressures are (a) vendor-outage availability, (b)
vendor-pricing sensitivity (mod-407 ex-04 sensitivity lever
`P_od_classA`), and (c) regulatory posture on single-vendor
AI supply chains (NIST AI RMF [3] MAP-4: third-party AI
risks).

**§3 Options.**

Criteria: cost (incremental quarterly spend vs the current
envelope), risk (safety-SLO risk, latency-SLO risk, cost-
sensitivity risk), time to value (quarters to 10 % traffic
on second vendor), reversibility.

1. **Do nothing.** Cost: 0. Risk: unchanged concentration;
   next outage repeats the Q3 pattern. Time to value: n/a.
   Reversibility: trivially reversible.
2. **Full dual-vendor cutover (50/50).** Cost: ~`2X %`.
   Risk: high — safety SLO against two vendor baselines;
   eval capacity doubled (mod-406 ex-02 judge-rollup).
   Time to value: ~3 quarters. Reversibility: expensive.
3. **Flag-routed 10 % second-vendor ramp (this RFC's
   choice).** Cost: ~`X %`. Risk: moderate — ramp-bounded
   safety exposure. Time to value: ~2 quarters.
   Reversibility: moderate.
4. **Multi-cloud primary-plus-DR (same vendor, two
   regions).** Cost: ~`0.6X %`. Risk: addresses availability
   but not concentration. Time to value: ~1 quarter.
   Reversibility: cheap. Rejection: addresses only one of
   the three §2 pressures.

**§4 Decision.**

Option 3 (flag-routed 10 % second-vendor ramp). The §2
pressures are availability (outage repeat), pricing
sensitivity, and regulatory third-party posture; option 3
addresses all three while bounding the eval and safety-SLO
risk at the ramp level. Option 1 accepts the unchanged
concentration. Option 2 is too large a bet to take in this
horizon and would double eval capacity before the mod-406
ex-02 extension workstream delivers. Option 4 addresses only
availability.

*Bet.* Kill criterion: by `H+9`, if latency P95 on the
second-vendor path regresses ≥ 15 % against primary, or if
the safety SLO (mod-408 `safety`-family instance) is
materially worse (burn rate ≥ 2× primary on comparable
traffic), the ramp is retired. Named failure path: second-
vendor safety-eval baseline is materially worse than
primary, and the mitigation (judge-rollup policy extension)
does not close the gap.

**§5 Risks.** (excerpt)

| Risk | Severity | Likelihood | Posture | Mitigation | Owner |
|---|---|---|---|---|---|
| 5.1 Second-vendor safety baseline worse than primary | high | medium | mitigated | judge-rollup extension to second vendor in `H+0 … H+3`; mod-406 ex-02 | `<staff-eval>` |
| 5.2 Gateway routing bug blends traffic | medium | low | mitigated | feature flag per-request; canary first week | `<platform-features-tl>` |
| 5.3 Eval capacity bounded by second-vendor judge cost | medium | medium | mitigated | eval capacity envelope increase in mod-407 ex-02 Q2 | `<platform-eval-tl>` |

**§6 Implementation.** Roadmap workstream
`01JM1AWSTGT-009` (planned band): ship the pathway by
`H+6`; ramp to 10 % by `H+9`; quarterly bet review at the
mod-410 ex-01 portfolio-review gate.

**§7 Governance and tags.** NIST AI RMF [3] functions
covered: MAP (third-party vendor risk identified), MEASURE
(safety-SLO burn-rate kill criterion against the mod-406
ex-02 judge rollup), MANAGE (ramp bounded, kill criterion
stated). The ramp changes the model-provider substrate for a
fraction of user-facing ranking inference, so the RFC is
safety-bearing on the output axis: OWASP ML [1] ML05 (Model
Output Integrity, since a 10 % slice of user-facing
inference now flows through a provider whose safety baseline
is the §1 top risk) and ML06 (AI Supply Chain Attacks, since
a second foundation-model vendor extends the portfolio's
model-supply chain) apply, and MITRE ATLAS [2] AML.T0010 (ML
Supply Chain Compromise) is the adversarial-exposure
binding on the new provider pathway. No mod-409 ex-04 gate
required — not a new user-facing surface, only a ramp of an
existing one — but the mod-406 ex-02 judge rollup must
achieve `L1` coverage on the second vendor before the ramp
exceeds 1 %.

### 2.7 Worked instantiation B — `sequence` RFC (abbreviated)

**Title.** "Sequence the gateway v1 cutover and the
assistant pre-launch gate pass."

**Header (excerpt).**

```yaml
rfc_id: 01JMSEQ-001
decision_kind: sequence
reversibility: moderate
roadmap_bindings:
  - { workstream_id: 01JM1AWSTGT-001, kind: serves }     # gateway v1 cutover
  - { workstream_id: 01JM1AWSTGT-002, kind: serves }     # assistant pre-launch gate pass
precedents:
  - { kind: rfc, id: 01JMGW-2026-02, note: "gateway v1 cutover decision." }
governance_tag:
  nist_ai_rmf_functions: [MANAGE, MEASURE]
  owasp_ml_top_10: ["ML05: Model Output Integrity"]
  mitre_atlas: ["AML.T0051: LLM Prompt Injection"]
  mod_409_gate_required: true
  mod_409_gate_binding_id: gate_mod409_ex04_prelaunch
```

**§1 Exec summary.**

*Context.* Two Q1 2027 committed workstreams — the gateway
v1 cutover for ranking traffic and the assistant pre-launch
gate pass — share capacity, eval, and operational attention.
The sequence they ship in materially affects the Q1 risk
posture.

*Decision.* Ship the gateway v1 cutover first (target
2027-02-26), then the assistant pre-launch gate pass
(target 2027-03-19). Rationale: the gateway cutover is a
prerequisite for the assistant's foundation-model safety-
eval pathway (mod-406 ex-02 judge rollup runs through the
gateway); shipping the assistant gate pass first would
require re-doing the pathway verification once the gateway
cuts over.

*Top risk.* A slip in the gateway v1 cutover cascades the
assistant pre-launch gate; the two workstreams must stay
on-sequence. Mitigation: dependency binding in roadmap
(mod-410 ex-01 §2.5 `dependencies`); biweekly reread
specifically tracks this dependency.

*What signs off.* `<vp-engineering>` by 2026-12-20;
reviewers above.

**§3 Options.** (excerpt, same four-criterion comparison as
§2.6)

1. Ship assistant gate pass first, gateway second.
2. Ship gateway first, assistant gate pass second (this
   choice).
3. Parallelise with explicit sync at 2027-02-26.
4. Split the assistant gate pass across both — partial
   pass before gateway, full pass after.

**§4 Decision.** Option 2. Critical-path analysis: the
assistant's judge-rollup latency SLO (mod-406 ex-02 §3.2)
cannot be verified across both gateway vendors in parallel
with the gate pass; the gateway v1 cutover is a strictly
simpler problem that reduces the gate pass's surface area.
Option 1 doubles eval work. Option 3 has no sync point
that is cheap to achieve. Option 4 fragments the pre-launch
gate's audit trail (mod-409 ex-04 charter requires a single
pass).

### 2.8 Worked instantiation C — `standard` RFC (abbreviated)

**Title.** "Adopt the portfolio-wide judge-policy conformance
ladder from mod-406 ex-02."

**Header (excerpt).**

```yaml
rfc_id: 01JMSTD-001
decision_kind: standard
reversibility: expensive
roadmap_bindings:
  - { workstream_id: 01JM1AWSTGT-011, kind: funds }
precedents:
  - { kind: standard, id: mod406-ex02, note: "judge policy ladder definition." }
governance_tag:
  nist_ai_rmf_functions: [MEASURE, MANAGE, GOVERN]
  owasp_ml_top_10: []
  mitre_atlas: []
  mod_409_gate_required: false
  mod_409_gate_binding_id: null
```

**§1 Exec summary.**

*Context.* Three ML workloads run independent judge-rollup
policies with different quality bars, different adjudication
cadences, and different reviewer sign-offs. Cross-workload
comparability is impossible; a `safety`-family SLO breach on
one workload cannot be audited against another's judge
rollup.

*Decision.* Adopt mod-406 ex-02's judge-policy ladder
(`L0 / L1 / L2`) portfolio-wide. All safety-bearing
workloads must reach `L2` by `H+9`; all quality-bearing
workloads must reach `L1` by `H+6`. The ladder is pinned at
mod-406 ex-02 version 2.0.0; revisions are quarterly.
Reversibility: expensive — once adopted, the rollup
infrastructure consolidates.

*Top risk.* Judge-rollup capacity bounded by the shared
infrastructure; a workload may not reach `L2` in the ramp
window. Mitigation: mod-407 ex-02 Q2 capacity envelope
reserves rollup capacity.

*What signs off.* `<vp-engineering>` by 2027-01-15.

**§4 Decision.** Option 2 (adopt the ladder as-is, portfolio-
wide). Scope of applicability: every workload with a user-
facing inference path. Conformance ladder: mod-406 ex-02
`L0 / L1 / L2`. Revision cadence: quarterly at the mod-410
ex-01 portfolio-review gate.

### 2.9 Publication, review, and supersession cadence

- **Draft.** RFC lives in a shared RFC registry (filesystem,
  repo, wiki — platform-specific). Status `draft`. Open to
  comment from reviewers.
- **In-review.** Author declares `in-review` when §1–7 are
  complete and §1 passes the exec-surface test (§2.5).
  Decision window: ≤ 10 business days from `in-review` to
  `decided` or back-to-draft.
- **Decided.** Exec reader sign-off recorded; status flips
  to `decided` with `decided_at` timestamp. Implementation
  section's workstream(s) activated in the roadmap.
- **Superseded.** A later RFC may supersede an earlier one.
  The original's status flips to `superseded`; both carry
  cross-links (`supersedes` / `supersedes_by`). History is
  preserved, not rewritten.
- **Expired.** An RFC in `draft` or `in-review` for ≥ 30
  days without decision is closed as `expired`. Reopening
  requires a new version.
- **Review cadence.** Portfolio-wide: open RFCs listed on
  the mod-410 ex-01 portfolio-review gate agenda. `bet`
  RFCs: quarterly kill-criterion check.

### 2.10 Publication CI checks

A RFC is published (status flip to `decided`) only after
passing these automated and reviewer checks.

**Automated (template CI).**

- Header YAML parses and conforms to §2.4 schema.
- `decision_kind ∈ {bet, sequence, standard}`.
- `option_count ≥ 3`; §3 enumerates at least three options
  including a status-quo option.
- `decided_at` is non-null for `status: decided`.
- §1 exec summary subsections (context, decision, top risk,
  what signs off) are present and each ≤ 100 words.
- For `decision_kind: bet`, §4 contains an explicit kill
  criterion and a named failure path.
- For `decision_kind: sequence`, §4 contains a named
  critical-path analysis and a slip-impact statement.
- For `decision_kind: standard`, §4 contains a scope-of-
  applicability statement and a revision cadence.
- `roadmap_bindings[*].workstream_id` resolves to mod-410
  ex-01 workstream IDs.
- For `governance_tag.mod_409_gate_required: true`,
  `mod_409_gate_binding_id` is non-null.
- For safety-bearing RFCs, `governance_tag.owasp_ml_top_10`
  and `governance_tag.mitre_atlas` are non-empty.

**Reviewer (exec and Staff peer).**

- Exec reader can sign off after reading §1 alone (the
  exec-surface test); if §2 is required to understand §1,
  §1 is returned for revision.
- Staff peer reviewer confirms every §3 option has a
  rejection reason in §4.
- `NEGOTIATE` clauses are resolved before publication.
- Precedent citations resolve (RFC IDs, postmortem IDs,
  standard IDs).

### 2.11 Conformance levels

| Level | Header | Exec surface | Options | Decision | Governance |
|---|---|---|---|---|---|
| **L0** | partial | decision not on §1 | < 3 options | option chosen without rejection reasoning | none |
| **L1** | full §2.4 schema | §1 four-subsection shape present | ≥ 3 options including status-quo, single criterion set | chosen option + rejection reasoning for each other + kind-specific emphasis | NIST AI RMF [3] function tags |
| **L2** | `L1` plus SemVer'd supersession chain | `L1` plus exec-surface test passed with a non-drafting-room reader | `L1` plus comparison criteria declared at top of §3 | `L1` plus kill criteria or critical path or revision cadence (per kind) verifiable | `L1` plus OWASP [1] / MITRE ATLAS [2] / mod-409 gate binding where applicable |

`L1` is baseline. `L2` is required for RFCs with
`reversibility: expensive` or any `mod_409_gate_required:
true`.

---

## Implementation

The deliverable is **the RFC template + three worked RFCs +
the publication CI checklist**. Step-by-step execution for a
learner is:

1. Pin the §2.1 vocabulary and §2.3 decision kinds at the
   top of the template.
2. Publish the §2.4 skeleton (`rfc-template.md`): header
   schema + seven sections with placeholders.
3. Define the §2.5 exec-surface rules; wire into the
   reviewer checklist.
4. Fill §2.6 — worked `bet` RFC — against the `MidscaleSaaS`
   gateway diversification scenario.
5. Fill §2.7 — worked `sequence` RFC — against the gateway /
   assistant pre-launch sequence.
6. Fill §2.8 — worked `standard` RFC — against the mod-406
   ex-02 judge-policy adoption.
7. Define the §2.9 publication / review / supersession
   cadence; wire into the portfolio-review gate agenda.
8. Define the §2.10 publication CI; wire the automated
   subset into the RFC repository's CI; wire the reviewer
   subset into the exec and Staff-peer review checklist.
9. Publish the §2.11 conformance ladder; wire `L2`
   requirement for `reversibility: expensive` or
   `mod_409_gate_required: true`.
10. Cross-link the three worked RFCs into mod-410 ex-01
    workstream rows.

---

## 3. Validation steps

A finished RFC portfolio passes all of these checks before
publication.

- [ ] §2.1 vocabulary pins RFC, Exec reader, Engineer reader,
      Option, Decision, Decision kind, Reversibility,
      Precedent.
- [ ] §2.2 scope and ≥ five non-goals named (design doc,
      execution tracking, low-reversibility decisions, one-
      reviewer sign-offs, draft-forever documents).
- [ ] §2.3 three decision kinds (`bet` / `sequence` /
      `standard`) and the kind-specific decision-section
      emphases.
- [ ] §2.4 header schema enumerates all required YAML fields;
      §2.4 enumerates all seven sections.
- [ ] §2.5 exec-surface rules pin the four §1 subsections
      with word budgets.
- [ ] §2.6–2.8 three worked RFCs demonstrate the three
      decision kinds.
- [ ] §2.9 cadence defines draft / in-review / decided /
      superseded / expired statuses with decision-window
      SLA.
- [ ] §2.10 publication CI checks enumerate automated and
      reviewer subsets.
- [ ] §2.11 conformance levels `L0 / L1 / L2` defined; `L2`
      required for `expensive` reversibility or mod-409
      ex-04 gate binding.

**Reviewer check — ask the author three cold questions:**

- *"A bet RFC's §4 decision has no kill criterion. Can it
  pass publication CI?"* (Tests §2.10 automated check: no;
  the CI blocks on `decision_kind: bet` without an explicit
  kill criterion and named failure path.)
- *"A VP reader signs off after reading §1 only. The
  reviewer then finds that §1 does not name the top risk.
  What happens?"* (Tests §2.5 and §2.10 reviewer check: §1
  is returned for revision; the sign-off is deferred; the
  status does not flip to `decided` until §1 names the top
  risk.)
- *"An RFC's §3 options are three but all three are
  variations of the same approach. Is this `L1`?"* (Tests
  §2.4 §3 rule and §2.11: `L0` — the three-option
  requirement is not satisfied substantively; the options
  must materially differ across the §3 criterion set.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing RFC portfolio is ≥ 2 on
every row and ≥ 22 total out of 33.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 5 non-goals | plus pointers to roadmap, postmortem, judge policy, pre-launch gate |
| **Vocabulary** | not pinned | pinned, no "decision kind" | pinned, includes exec reader, decision kind, reversibility | plus distinction RFC vs design doc |
| **Header schema** | partial YAML | ≥ 10 fields | all §2.4 schema fields | plus `decision_kind` drives §3/§4 shape |
| **Exec surface** | §1 absent or long | §1 present but unstructured | §1 four-subsection shape with word budgets | plus exec-surface test with non-drafting reader passed |
| **Options** | ≤ 2 options | ≥ 3 options without criterion set | ≥ 3 options with single criterion set and status-quo included | plus material differentiation across criteria |
| **Decision** | no rejection reasoning | chosen option + partial rejection | chosen + rejection reasoning for each other + kind-specific emphasis | plus kill-criterion / critical-path / revision-cadence verifiable |
| **Risks** | absent | 1–2 ad-hoc rows | severity / likelihood / posture / mitigation / owner per row | plus portfolio-level risks linked to mod-410 ex-01 register |
| **Implementation** | absent | narrative | workstream ID bindings | plus dependency lines in roadmap resolved |
| **Governance tags** | absent | NIST AI RMF [3] mentioned | NIST [3] functions, OWASP [1] / MITRE ATLAS [2] where applicable, mod-409 gate binding | plus binding IDs resolve |
| **Cadence** | absent | draft only | draft / in-review / decided / superseded / expired with SLA | plus bet RFCs on quarterly review |
| **Conformance levels** | absent | one level | `L0 / L1 / L2` defined | plus `L2` requirement for expensive reversibility or mod-409 gate |

Reviewer heuristics — reject on sight if:

- §1 is not a one-page exec surface with the four
  subsections.
- §3 has fewer than three options or no status-quo option.
- §4 has no rejection reasoning for any rejected option.
- `bet` RFC has no kill criterion or no named failure path.
- `sequence` RFC has no critical-path analysis.
- `standard` RFC has no scope-of-applicability or revision
  cadence.
- Safety-bearing RFC has empty OWASP / MITRE ATLAS tags.
- `mod_409_gate_required: true` has no gate binding ID.
- Precedents are narrative ("per our recent outage") rather
  than typed references with IDs.
- No supersession policy — old RFCs are overwritten.
- Options differ only cosmetically (same approach three
  ways).
- Exec reader is also the author (no independent sign-off).

---

## 5. Common mistakes

- **Design-doc-in-RFC-clothing.** The document describes a
  system but makes no decision; §4 is missing or vague. Fix:
  §2.1 vocabulary — RFC decides; §2.10 CI blocks on empty
  decision.
- **Exec summary as abstract.** §1 is a 400-word paragraph;
  the decision is on page 4. Exec reader cannot sign off in
  20 minutes. Fix: §2.5 four-subsection shape with word
  budgets.
- **Three options that are one option in disguise.** "A at
  100 %, A at 50 %, A at 25 %" — same approach three ways.
  Fix: §2.4 §3 rule — options differ materially across the
  criterion set.
- **Status-quo omitted.** No "do-nothing" option. Author
  cannot articulate what happens if the RFC is rejected.
  Fix: §2.4 §3 rule — first option is always status-quo.
- **Rejection reasoning collapsed into "chose option X".**
  §4 names the choice but not why each other option was
  rejected. Fix: §2.4 §4 rule — one sentence per rejected
  option.
- **Bet without kill criterion.** The RFC takes the bet but
  does not name how it will know the bet failed. Fix: §2.3
  rule; §2.10 CI check.
- **Sequence without critical path.** The RFC asserts an
  order but does not analyse what slips if the order
  reverses. Fix: §2.3 rule; §2.10 CI check.
- **Standard without conformance ladder.** The RFC adopts a
  policy but does not say how adoption is measured. Fix:
  §2.3 rule; cite the adopted standard's ladder (e.g.
  mod-406 ex-02's `L0/L1/L2`).
- **Governance tags omitted on safety RFCs.** A safety-
  bearing decision is published without OWASP ML Top 10 [1]
  / MITRE ATLAS [2] tags. Fix: §2.4 §7 + §2.10 CI check.
- **Precedents narrative.** "Per the recent outage" rather
  than postmortem ID. Breaks auditability. Fix: §2.4
  `precedents[*]` typed references.
- **One reviewer.** Only the exec reader signs off; no Staff
  peer review. Fix: §2.2 non-goals — one-reviewer sign-off
  is a design doc, not an RFC.
- **Draft-forever.** The RFC lives in draft for three
  months; eventually everyone ships the thing anyway without
  a decision. Fix: §2.9 — expired after 30 days.
- **Supersession collapses history.** New RFC overwrites the
  old; audit trail lost. Fix: §2.9 — `supersedes_by`
  cross-link; old status flips to `superseded`.
- **Implementation inline.** §6 duplicates roadmap workstream
  content instead of referencing by ID. Drifts out of sync.
  Fix: §2.4 §6 — reference by `workstream_id`.
- **No publication CI.** Template drift accumulates;
  conformance is self-attested. Fix: §2.10 automated and
  reviewer checks.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. Supplies the per-RFC `governance_tag.owasp_ml_
  top_10` vocabulary; required for safety-bearing RFCs per
  §2.4. Referenced in §2.7's worked `sequence` RFC via ML05
  (Model Output Integrity).
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for
  Artificial-Intelligence Systems. Supplies the per-RFC
  `governance_tag.mitre_atlas` vocabulary; required for
  RFCs on surfaces exposed to adversarial techniques.
  Referenced in §2.7 via AML.T0051 (LLM Prompt Injection).
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The GOVERN function supplies the
  accountability binding for the RFC as published-decision
  artefact; MAP and MANAGE supply per-RFC function tags.
  Referenced in §2.6 (MAP-4 third-party AI risk) and
  elsewhere.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- Related: mod-410 exercise-01 (Multi-Quarter ML Program
  Roadmap) — RFC `roadmap_bindings` resolve against
  workstream IDs defined in the roadmap.
- Related: mod-408 exercise-04 (Portfolio Postmortem
  Template) — RFCs cite postmortems by ID as precedents.
- Related: mod-406 exercise-02 (Judge Policy) — the
  worked `standard` RFC adopts the mod-406 judge-policy
  ladder portfolio-wide.
- Related: mod-409 exercise-04 (Pre-Launch Review Gate
  Charter) — safety-bearing RFCs with `mod_409_gate_
  required: true` bind to a gate instance by ID.
- Related: Internet Engineering Task Force (IETF) RFC
  convention. Operational convention the §2.4 shape
  partially mirrors (title, status, authors, options,
  precedents). Practitioner reference, not an official
  standard for ML portfolios.
- Learning file:
  `lessons/mod-410-staff-plus-technical-leadership/exercises/exercise-02-executive-audience-rfc-portfolio.md`
  (authoritative source for the exercise brief; this
  solution should be read alongside it).
