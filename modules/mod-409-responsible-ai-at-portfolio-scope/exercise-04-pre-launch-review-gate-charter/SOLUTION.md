# Exercise 04 — Pre-Launch Review Gate Charter (Solution)

Reference solution for
`lessons/mod-409-responsible-ai-at-portfolio-scope/exercises/exercise-04-pre-launch-review-gate-charter.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **portfolio-wide pre-
launch review gate charter** — the single document that
defines, for every ML workload the portfolio ships, **what the
gate is, who sits on it, which artefacts it requires as inputs,
what the decision rules are, how escalation and appeal work,
and how post-launch obligations attach to a gate decision**. The
gate is the portfolio's binding chokepoint between "a team
believes its model is ready" and "the portfolio accepts the
model into production or into material external use". It is not
a rubber stamp; it is not a design review; it is the place
where the earlier mod-409 artefacts (risk register exercise-01,
EU AI Act classification exercise-02, model card and datasheet
exercise-03) and the earlier modules' artefacts (eval reports
mod-406, SLOs mod-408) are read **together** and a release /
no-release / conditional-release decision is made on the
record.

The reference answer does three things:

- Fixes a **gate charter** — scope, committee composition,
  tier-indexed required artefacts, five-stage decision
  procedure, outcome taxonomy, SLO-and-risk-register binding —
  that applies uniformly across the portfolio while scaling by
  the workload's EU AI Act classification (exercise-02) and
  its risk register residual grade (exercise-01).
- Walks a **worked dry-run of the gate** on the `MidscaleSaaS`
  scaffold — the gate meeting for a hypothetical `fraud-scorer
  v4.2.0` launch into `eu-west-1` — producing a complete gate
  packet (inputs, committee notes, decision, conditions) that
  a learner can copy as a template.
- Supplies a **rubric and reviewer checklist** a staff peer can
  score in 30 minutes, plus an `L0 / L1 / L2` conformance
  ladder for the charter itself, an escalation / appeal path,
  and a post-launch attestation cadence that keeps the gate's
  decision honest after launch.

> The gate's success criterion is boring. If a Staff ML engineer
> unaffiliated with the launching team can read the gate packet
> cold, understand what is being asked for, verify every input
> artefact is at the required conformance level, and either
> approve or state a specific missing artefact / condition
> within 30 minutes of the meeting, the gate works. If the gate
> cannot articulate its decision rule in one page, or cannot
> explain in one paragraph **why** a given outcome was reached,
> the gate is theatre — regardless of the outcome.

This solution is bound to the paired exercises in this module:

- Exercise-01's risk register — the gate requires `L1`
  register entries covering the launching workload; band-R1
  residual blocks approval absent a registered exception.
- Exercise-02's EU AI Act classification ledger — the gate's
  required-artefact stack scales by tier; a high-risk workload
  gets the full stack and a legal signoff gate-step.
- Exercise-03's model card and datasheet standard — the Card
  at `L1` (or `L2` for high-risk) and every consumed Dataset's
  Datasheet at `L1` are hard prerequisites.

The gate is also the attachment point for the NIST AI RMF [3]
GOVERN function on the portfolio's launch flow — a named,
accountable, cross-functional review with recorded decisions is
the GOVERN binding for operational AI deployment.

---

## 2. Worked answer — the gate charter

### 2.1 Vocabulary (pin at the top of the charter)

- **Pre-launch review gate ("the gate").** The named governance
  event at which a cross-functional committee reviews a
  workload's readiness artefacts and issues a release / no-
  release / conditional-release decision on the record.
- **Workload.** An ML model + surface + region tuple, as
  defined in mod-408 exercise-01 (`model_version`, `surface`,
  `region`). The gate reviews workloads, not models in the
  abstract.
- **Launch.** First production deployment to end-users of a
  workload (first-launch), or a material change to a workload
  already in production (re-launch). Material-change
  thresholds are defined in §2.6.
- **Launch tier.** The gate's composition, required artefacts,
  and decision rule scale by the workload's EU AI Act
  classification (exercise-02): minimal-risk / limited-risk /
  high-risk / GPAI (GPAI handling attaches to high-risk-scale
  procedure by default).
- **Required artefact.** A document / signal / pointer that
  must be at the stated conformance level before the gate can
  meet. Missing required artefacts block the meeting from
  convening; conditional artefacts become conditions on
  approval.
- **Gate packet.** The structured record of a single gate
  meeting — the workload identity, the launch tier, the list
  of required artefacts and their verified conformance levels,
  the committee roster, the committee's recorded notes, the
  decision, the conditions on approval (if any), and the
  post-launch attestation schedule.
- **Outcome.** One of: approve, approve-with-conditions,
  decline, defer. §2.5 specifies each.
- **Appeal.** A workload owner's right to request a second
  reading by a larger committee if they believe the first
  reading applied the charter in error. §2.7 specifies the
  appeal path.
- **Attestation.** A post-launch commitment by the workload
  owner that the conditions (if any) remain satisfied and the
  SLOs continue to be met; the gate sets the cadence (§2.8).
- **NEGOTIATE.** A charter clause an author wants but has not
  yet socialised with the Responsible-AI function, legal /
  compliance, security, or the committee chairs. Legitimate
  in a draft; blocks publication.

### 2.2 Scope and non-goals

**In scope.**

- Every workload launch or material-change re-launch across the
  portfolio: online inference surfaces, batch inference
  pipelines whose outputs feed end-user decisions, feature
  pipelines feeding named production models, and research-
  stage GPAI models at release-readiness.
- The committee composition, required-artefact stack, and
  decision rule per launch tier.
- The record-keeping obligations on each meeting and the
  post-launch attestation cadence.
- The escalation and appeal path.
- The gate's own self-conformance (a Responsible-AI-function-
  level attestation that the gate itself is being run per this
  charter at least annually).

**Non-goals.**

- Design review. Workload architecture review happens earlier
  (mod-402); the gate assumes the design has been reviewed and
  does not re-litigate architecture choices.
- Incident response. The gate predicts risk; mod-408 exercise-
  03 / exercise-04 handle incidents after launch.
- Procurement gating of vendor models. The gate attaches to
  portfolio-owned workload launches; vendor contract
  procurement is a parallel function, cited here via the
  Deployer-role field but not resolved here.
- Research publication review. Publishing a paper or model
  weights externally is a separate publication-review path
  (often with the Responsible-AI function); the gate is about
  production use, not publication.
- Product-marketing / positioning claims. The Card (exercise-
  03) is the factual engineering artefact; marketing claims
  are reviewed in a separate marketing-review workflow.

### 2.3 Committee composition by launch tier

The gate is a **named** committee. "The Responsible-AI team" is
not a committee member; a named role on that team filling a
named seat is. Every seat is held by an identifiable human with
a named backup.

**Base committee (all tiers, all launches).**

| Seat | Role | Vote? |
|---|---|---|
| Chair | Staff ML engineer, platform or Responsible-AI function | yes; breaks tie |
| Workload owner | Staff ML engineer, launching team | yes |
| Cross-team reviewer | Staff ML engineer, not on the launching team | yes |
| Responsible-AI representative | member of Responsible-AI function | yes |
| Secretary / scribe | platform or Responsible-AI function | no; records the packet |

**High-risk tier additions.**

| Seat | Role | Vote? |
|---|---|---|
| Legal / compliance representative | legal / compliance team member | yes; **veto on legal grounds** |
| Security representative | security / adversarial-ML team member | yes; **veto on security grounds** |
| Human-oversight owner | named human who will operate the Article 14 [4] oversight hook post-launch | no; must attest readiness |

**GPAI (portfolio-provider) additions.**

| Seat | Role | Vote? |
|---|---|---|
| GPAI documentation owner | author of the Article 53 [4] GPAI technical dossier | no; must attest readiness |
| (if systemic-risk under Art. 51 [4]) Red-team lead | author of the Article 55 [4] adversarial evaluation report | no; must attest readiness |

**Rules of order.**

- Quorum: all voting seats present or their named backups.
  Below quorum, the gate cannot issue a decision; the meeting
  is **deferred**, not conducted with reduced quorum.
- Decision: supermajority (≥ 75 % of voting seats, chair
  breaking tie) for approve and approve-with-conditions. A
  veto from legal / compliance (high-risk) or security (high-
  risk) is **final for that meeting** — the outcome is
  decline, appealable per §2.7.
- The chair cannot be the workload owner for the launch under
  review; a backup chair fills in.

### 2.4 Required artefacts by launch tier

Every required artefact has a named conformance level. The gate
cannot convene if any required artefact is below the stated
level. Conditional artefacts can be satisfied as conditions on
approval.

**All tiers (every launch).**

| Artefact | Source | Required level |
|---|---|---|
| Model Card | exercise-03 §2.3 | `L1` |
| Datasheet(s) for consumed datasets | exercise-03 §2.4 | `L1` |
| Risk register entries covering the workload | exercise-01 §2.9 | `L1` on every entry; no band-R1 open absent exception |
| EU AI Act classification ledger entry | exercise-02 §2.9 | `L1` (legal signoff) |
| mod-406 eval report | mod-406 exercise-01 | `L1` with slice-wise analysis |
| mod-408 SLO instances for the workload (`availability`, `latency`, `quality` or `safety` as applicable) | mod-408 exercise-01 | `L1` (multi-window burn-rate paging configured) |
| Change log since last gate (first launch: full genesis) | gate packet | present |

**Limited-risk tier additions.**

| Artefact | Source | Required level |
|---|---|---|
| Transparency disclosure UX evidence (EU AI Act Art. 50 [4]) | product / UX | screenshot or test harness run |
| Content-labelling evidence (for generated content under Art. 50(2) [4]) | platform | sample of marked output |

**High-risk tier additions.**

| Artefact | Source | Required level |
|---|---|---|
| Model Card | exercise-03 §2.3 | `L2` (Annex IV [4] crosswalk in K.1) |
| EU AI Act classification entry | exercise-02 §2.9 | `L2` (legal + Responsible-AI signoff) |
| Human-oversight hook design and drill result | exercise-04 §2.5; mod-408 exercise-03 | drill-tested in last quarter |
| Post-market monitoring plan | this charter §2.8 | present with on-cadence attestation schedule |
| Fundamental Rights Impact Assessment (Art. 27 [4]) where applicable | legal / compliance | present |
| Registration packet for the EU database (Art. 49 [4]) where applicable | legal / compliance | draft ready for submission |
| Security / OWASP ML [1] + MITRE ATLAS [2] threat controls audit | security team | completed in last 90 days |

**GPAI (portfolio-provider) additions.**

| Artefact | Source | Required level |
|---|---|---|
| Article 53(1)(a) technical documentation [4] | this charter §2.5; Card K.1 | present |
| Article 53(1)(b) downstream-provider information [4] | GPAI documentation owner | present |
| Article 53(1)(c) copyright-compliance policy [4] | legal / compliance | signed |
| Article 53(1)(d) public training-data summary [4] | GPAI documentation owner | drafted to Commission template <!-- needs-research: confirm final AI Office template --> |
| (if Art. 51 systemic risk) Article 55 adversarial evaluation [4] | red-team lead | completed in last 90 days |

**Rule.** "Required at `L1`" means the artefact exists, has
been cross-team reviewed, and has its required signoffs per
its own standard. The gate does **not** re-verify the standard's
internals; it verifies the conformance level. The standard
owner is responsible for the standard.

**Rule.** "Conditional artefact" is an artefact that is not
blocking but must be present for approval-with-conditions; the
condition's resolution date is bound to the post-launch
attestation cadence (§2.8).

### 2.5 Decision procedure (five stages)

Every gate meeting follows the same five stages in order. The
secretary records against each stage.

**Stage 1 — Packet acceptance.**

- The chair confirms every required artefact for the launch
  tier is at the required conformance level. The secretary
  records the artefact IDs and levels into the packet.
- If any required artefact is below level, the chair declares
  the meeting **deferred**, states which artefacts are
  missing, and sets the re-meeting date.
- Deferred meetings do not count against the committee's
  decision quota.

**Stage 2 — Workload presentation.**

- The workload owner presents the launch summary: intended use
  (Card §C), out-of-scope use (Card §C), key eval results
  (Card §H plus mod-406 eval report highlights), named SLOs
  (Card K.3), and the risk register entries covering the
  workload.
- Time-boxed: 15 minutes. The presentation does not re-explain
  the architecture; architecture was reviewed earlier.

**Stage 3 — Cross-team reviewer and seat-specific reads.**

- The cross-team reviewer walks a 10-minute independent read of
  the packet: does the Card read correctly cold? Do the eval
  results support the intended use? Are the risk-register
  residual grades consistent with the Datasheets?
- The Responsible-AI representative reads for Responsible-AI
  obligations: are the trust-characteristic matrix (Card K.2)
  entries evidenced? Is the risk register's co-signer chain
  complete?
- High-risk tier: legal / compliance reads for Annex IV [4]
  crosswalk completeness, Art. 10 [4] data governance, Art.
  14 [4] human-oversight readiness, Art. 15 [4] accuracy /
  robustness / cybersecurity evidence. Security reads for
  OWASP ML [1] / MITRE ATLAS [2] threat coverage.
- GPAI tier: GPAI documentation owner reads for Art. 53 [4]
  completeness; red-team lead (if systemic-risk) reads for
  Art. 55 [4].

**Stage 4 — Committee deliberation.**

- Open questions are raised; the workload owner answers. The
  chair enforces time (10 minutes total).
- The chair moves to a decision call once questions have been
  addressed or are tabled.

**Stage 5 — Decision call and recording.**

- The chair calls each voting seat for approve / approve-with-
  conditions / decline / defer.
- The secretary records the vote per seat. A tie goes to the
  chair; a legal / compliance or security veto goes to decline.
- The decision is read back to the workload owner with the
  conditions (if any) stated by seat.
- The packet is signed by the chair and the secretary and
  stored.

### 2.6 Material-change triggers (when a re-launch gates again)

Not every change requires a full gate. The charter defines
which changes **do** trigger a gate.

| Change class | Trigger | Gate required? |
|---|---|---|
| Patch (Card §K.5 patch) | typo / clarification in Card | no |
| Minor (Card §K.5 minor) | new eval slice; new monitoring; Datasheet patch | no, chair re-attestation only |
| Minor (material) | new risk register entry; new SLO; vendor change for Deployer workload | yes, abbreviated gate (cross-team reviewer + Responsible-AI rep sign in writing; chair convenes only if dissent) |
| Major (Card §K.5 major) | new region; new user population; new modality; new intended use; EU AI Act tier change; new consumed dataset | yes, full gate |
| Any tier escalation to high-risk | exercise-02 tier change | yes, full gate with high-risk committee |
| GPAI compute crossing Art. 51 [4] threshold | 10^25 FLOPs crossed | yes, full GPAI systemic-risk gate |
| Incident-driven | Sev-1 or repeated Sev-2 postmortem (mod-408 exercise-04) names the workload with a structural remediation that changes behaviour | yes, abbreviated gate, chair-called |

**Rule.** The chair makes the material-change-vs-not call
before scheduling. A workload owner who disagrees with the
chair's call can escalate per §2.7.

### 2.7 Escalation and appeal

- **Chair-level escalation.** During a meeting, a voting seat
  may escalate a charter-interpretation dispute to the chair
  (e.g. "is a Datasheet at `L1` sufficient, or does this
  dataset require `L2` because it is first-party user data?").
  The chair rules on the record.
- **Appeal (post-decline or conditional-approval disputes).**
  A workload owner may appeal a decision within 10 business
  days. Appeal path:
  - Written appeal submitted to the chair and the Responsible-
    AI function head stating the grounds (charter-
    interpretation error, factual error about an artefact,
    changed facts since the meeting).
  - Appeal committee: the gate's chair, the Responsible-AI
    function head, and one additional Staff-level engineer not
    present at the original meeting. The appeal committee
    rules within 10 business days of filing.
  - The appeal committee may **uphold** (original decision
    stands), **reverse** (original decision replaced), or
    **remand** (send back to a re-run of the original gate
    with specified changes).
- **Anti-circumvention.** A workload cannot proceed to launch
  under a declined or deferred decision. Shipping anyway is a
  governance incident reportable to the Responsible-AI
  function and is itself a risk register entry under category
  6 (`explainability-and-oversight`).
- **Transparency.** Decisions, appeals, and the appeal
  outcomes are recorded in the gate's quarterly report and
  available to any portfolio engineer; identifying details
  may be redacted where appropriate.

### 2.8 Post-launch attestation cadence

An approval is not the end of the gate's obligations; the gate
sets the post-launch attestation schedule.

- **All tiers.** The workload owner re-attests 30 days after
  launch that: the SLOs are performing per their targets; no
  post-launch incidents have materially changed the risk
  register; the conditions from the gate (if any) are
  satisfied or on track.
- **High-risk tier.** Quarterly re-attestation for the first
  year; semi-annual thereafter. Re-attestation is signed by
  the workload owner, the Responsible-AI representative, and
  legal / compliance. Re-attestation refreshes the Card to
  `L2` conformance.
- **GPAI tier.** Semi-annual re-attestation of the Art. 53 [4]
  technical documentation currency and (for systemic-risk) of
  the Art. 55 [4] red-team report currency.
- **Trigger for re-gating.** Any of: an incident with
  structural remediation (per §2.6); a tier change in
  exercise-02; a material drift in the SLO landscape (new
  failing SLO family); a change in vendor or dependency with
  blast-radius ≥ multiple-teams.

### 2.9 Charter self-conformance

The charter is itself governed:

- Annual charter review. The Responsible-AI function convenes
  a review of the charter at least annually; inputs are the
  year's gate packets, the appeal outcomes, the
  attestation-cycle findings, and any Commission / AI Office
  guidance or Act revision.
- Gate operations report. Quarterly, the secretary(ies)
  publish a report with: number of gates held per tier,
  outcome distribution, deferred-gate counts (artefact gap
  analysis), appeal counts and outcomes, average time-in-
  gate, median time-to-approval.
- Charter conformance level. The charter itself has a
  conformance ladder (§2.10) mirroring the other mod-409
  standards'; the charter's conformance is attested by the
  Responsible-AI function head.

### 2.10 Conformance levels (of the charter)

| Level | Scope / committee | Artefacts | Procedure | Post-launch | Review |
|---|---|---|---|---|---|
| **L0** | committee named by role only, no backup | tier-specific artefacts listed but no conformance-level requirement | decision rule stated | attestation voluntary | charter unreviewed |
| **L1** | committee named by role plus backup per seat; tier-specific seats named | tier-specific artefacts listed at named conformance level; required vs conditional distinguished | five-stage procedure with quorum rule | 30-day attestation standard; tier-specific cadence | annual charter review |
| **L2** | `L1` plus named humans per seat (updated at least annually) and named-human backups | `L1` plus required artefacts bound to specific standard owner and §2.4 required signoffs | `L1` plus seat-specific read checklists and appeal path | `L1` plus re-attestation in last quarter | `L1` plus quarterly operations report |

`L1` is the standard for the charter in steady state. `L0` is
honest during the first quarter of charter adoption. `L2` is
required for a portfolio that ships any EU-AI-Act high-risk
workload.

### 2.11 Worked instantiation — gate meeting dry-run

> The organisation profile, team names, and findings below are
> **scaffolded illustrative values** for pedagogical use. They
> are **not** actual gate records; do not cite them as such.

**Workload under review.** `fraud-scorer v4.2.0` launching into
`eu-west-1` (new region; previously in `us-east-1` only).

**Launch tier.** High-risk per exercise-02 ledger entry C-001
(Annex III point 5(b) [4]; carve-out rejected).

**Committee roster (named humans redacted; roles shown).**

- Chair: Staff ML engineer, platform.
- Workload owner: Staff ML engineer, `fraud`.
- Cross-team reviewer: Staff ML engineer, `search`.
- Responsible-AI rep: senior Responsible-AI engineer.
- Legal / compliance rep: data-protection counsel.
- Security rep: adversarial-ML lead.
- Human-oversight owner: `fraud` operations lead.
- Secretary: Responsible-AI function PM.

**Packet acceptance (Stage 1).**

- Model Card `01HY00FRAUDCARD` v2.3.1 — `L2` (K.1 Annex IV
  [4] crosswalk present). ✓
- Datasheet `01HY00FRAUDTRAIN` v1.2.0 — `L2` with I.1 consent
  evidence; I.2 PII scan `2026-11-15` clean. ✓
- Datasheet `01HY00FRAUDEVAL` v1.0.0 — `L1`. ✓
- Risk register entries R-002 (fairness slice), R-004
  (training-data PII), R-007 (EU AI Act high-risk obligations)
  — all `L1`; R-002 residual R3; R-004 residual R2; R-007
  residual R2. ✓
- EU AI Act ledger entry C-001 — `L2` with legal signoff for
  `eu-west-1` launch received 2026-11-28. ✓
- mod-406 eval report `fraud-scorer-eval-v4.2.0` — `L2` with
  slice-wise analysis; no slice exceeds R-002's 2× FPR
  disparity threshold. ✓
- mod-408 SLOs: `availability`, `latency`, `quality`,
  `calibration`, `drift` — all `L1`; `safety` family not
  applicable (non-generative). ✓
- Human-oversight drill: last drill `2026-11-05`, reviewer-
  queue cycle time < 1 hour on 95 % of flagged cases. ✓
- OWASP ML / MITRE ATLAS security audit: completed
  `2026-10-20`; one medium finding (training-data access
  logging) remediated 2026-11-10. ✓
- Art. 27 [4] FRIA: completed `2026-11-12` with legal signoff. ✓
- Art. 49 [4] registration packet: draft ready. ✓

All required artefacts present at required conformance levels;
meeting proceeds.

**Workload presentation (Stage 2).**

- Intended use for `eu-west-1`: fraud scoring on EU transaction
  surface; automated step-up authentication at `τ_s = 0.92`;
  reviewer-queue triage at `τ_t = 0.5`; reviewer-queue hook
  is the Art. 14 [4] oversight path.
- Out-of-scope use: not for credit-worthiness evaluation; not
  for employment; not for law enforcement.
- Key eval results: AUC-PR 0.84; max FPR slice disparity 1.4×
  (below 2× block).
- SLOs: 99.5 % availability; 200 ms p99 latency; 90 % top-1
  accuracy on live-labelled slice; `drift` 99.5 % on feature
  JS-distance ≤ 0.1.
- Risks: R-002 residual R3 after mitigation; R-004 residual
  R2 after mitigation; R-007 residual R2 with evidence for
  all high-risk obligations.

**Cross-team and seat-specific reads (Stage 3).**

- Cross-team reviewer: Card reads correctly cold; eval slices
  include the new `eu-west-1` cohort via back-filled EU-origin
  transactions in the training data; nDCG analogue not
  applicable (classifier).
- Responsible-AI rep: Card K.2 trust-characteristic matrix
  `fair-with-harmful-bias-managed` evidenced by R-002 and
  eval slice report; `privacy-enhanced` evidenced by Datasheet
  I.1 and I.2; concern raised on `explainable-and-
  interpretable` row (status `adequate` with evidence pointer
  to per-prediction feature-importance surface; Responsible-AI
  asks whether this is drill-tested on a sample of adverse
  decisions).
- Legal / compliance: FRIA satisfactory; Art. 49 [4]
  registration proposed to submit on approval day;
  transparency-to-users (Art. 13 [4]) copy approved.
- Security: OWASP ML [1] ML02 (data poisoning) and ML03
  (model inversion) controls audited; no outstanding
  findings.
- Human-oversight owner: attests readiness; the `fraud`
  operations rotation is staffed in `eu-west-1` time zone
  with 24 × 7 coverage.

**Deliberation (Stage 4).**

- Open question (Responsible-AI): is the explainability
  evidence sufficient for the Art. 13 [4] user-transparency
  path? Workload owner proposes a conditional on approval:
  within 30 days post-launch, run a drill of the
  explainability surface on 50 recent adverse decisions and
  publish findings as Card K.2 `explainable-and-interpretable`
  row upgrade to `strong`.
- Open question (Legal): confirm that the `eu-west-1`
  ingestion locale is the governed-bucket locale for `fraud-
  train v4`; workload owner confirms with pointer to platform
  configuration.

**Decision call (Stage 5).**

- Chair, workload owner (vote requested by chair to record
  disclosure), cross-team reviewer, Responsible-AI rep,
  legal, security — all vote **approve-with-conditions**.
- Condition 1 (30-day): explainability drill and K.2 row
  upgrade.
- Condition 2 (60-day): Art. 49 [4] EU database registration
  submission confirmation.
- Decision: **approve-with-conditions**.
- Post-launch attestation cadence: 30-day initial; quarterly
  thereafter for the first year.
- Record stored by secretary; packet available in gate
  registry; next gate for `fraud-scorer` triggered on next
  material-change or on quarterly attestation drift.

---

## Implementation

The deliverable is **the charter document + the committee
rosters + the required-artefact tables + the decision procedure
+ the attestation cadence + the worked dry-run**. Step-by-step
execution for a learner:

1. Pin §2.1 vocabulary and §2.2 scope / non-goals at the top of
   the charter.
2. Enumerate §2.3 committee composition by launch tier (base,
   limited-risk, high-risk, GPAI); name seats and vote
   privileges; name veto holders.
3. Publish §2.4 required-artefact tables per tier; name
   required conformance level; distinguish required from
   conditional.
4. Publish §2.5 five-stage decision procedure with time
   budgets.
5. Publish §2.6 material-change-trigger table so re-launches
   are gated or not consistently.
6. Publish §2.7 escalation and appeal path with anti-
   circumvention clause.
7. Publish §2.8 post-launch attestation cadence by tier.
8. Publish §2.9 charter self-conformance and §2.10 charter
   conformance ladder.
9. Walk §2.11 dry-run of a high-risk launch, producing a gate
   packet template that includes packet acceptance, workload
   presentation, cross-team / Responsible-AI / legal / security
   reads, deliberation notes, decision call, and conditions.
10. Publish the §3 validation checklist and §4 rubric so
    future charter revisions are scored the same way.

---

## 3. Validation steps

A finished charter passes all of these checks before publication:

- [ ] §2.1 vocabulary pins Pre-launch review gate, Workload,
      Launch, Launch tier, Required artefact, Gate packet,
      Outcome, Appeal, Attestation.
- [ ] §2.2 scope and ≥ four non-goals named (design review,
      incident response, vendor procurement, publication
      review, marketing claims).
- [ ] §2.3 committee composition is named by tier; voting /
      non-voting seats distinguished; veto seats for high-risk
      named.
- [ ] §2.4 required-artefact table covers all tiers with
      conformance levels; references exercise-01 (risk
      register), exercise-02 (classification), exercise-03
      (Card and Datasheet), mod-406 (eval report), mod-408
      (SLO instances).
- [ ] §2.5 decision procedure is five stages in order with
      quorum rule, time budgets, and record-keeping.
- [ ] §2.6 material-change triggers distinguish patch / minor /
      major / tier-escalation / GPAI-threshold / incident-
      driven.
- [ ] §2.7 appeal path names appeal committee, time bounds,
      possible outcomes (uphold / reverse / remand), anti-
      circumvention clause.
- [ ] §2.8 attestation cadence named per tier with triggers
      for re-gating.
- [ ] §2.9 charter self-conformance: annual charter review +
      quarterly operations report.
- [ ] §2.10 charter conformance levels `L0 / L1 / L2` defined.
- [ ] §2.11 dry-run covers a high-risk launch end-to-end with
      a filled packet and recorded decision.

**Reviewer check — ask the author three cold questions:**

- *"A team schedules a gate meeting but the Datasheet for one
  training corpus is at `L0`. What happens?"* (Tests §2.5
  Stage 1 — packet acceptance fails; the meeting is deferred
  with the missing artefact named; the workload cannot proceed
  until the Datasheet reaches `L1`.)
- *"The gate approves a high-risk workload but legal /
  compliance later discovers the FRIA was incomplete. Can the
  gate's decision be reversed?"* (Tests §2.8 post-launch
  attestation and §2.7 appeal interplay: the FRIA incompleteness
  is a condition-breach; legal / compliance raises it as an
  attestation failure; the chair convenes an abbreviated gate
  to re-evaluate with option to withdraw approval or impose
  additional conditions.)
- *"A workload owner wants to ship a minor model update that
  changes the eval slice composition materially. Gate or
  not?"* (Tests §2.6 material-change-trigger — depends on
  whether the slice change affects the Card §H slice-wise
  analysis materially; if yes, major → full gate; if no, minor
  → chair re-attestation.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing charter is ≥ 2 on every
row and ≥ 24 total out of 36.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Scope and non-goals** | absent | scope only | scope + ≥ 4 non-goals | plus "design review is not here" and vendor-procurement clarity |
| **Vocabulary** | not pinned | pinned, missing terms | pinned, all §2.1 terms | plus NEGOTIATE clause and material-change definition |
| **Committee composition** | single committee | tier-based roles | tier-based with backups and vote privileges | plus named veto holders for high-risk and GPAI seats |
| **Required-artefact stack** | absent | base tier only | all tiers with conformance levels | plus required vs conditional distinction + explicit cross-references |
| **Decision procedure** | one-step | three-stage | five-stage with quorum and time budgets | plus seat-specific read checklists |
| **Material-change triggers** | absent | one axis | patch / minor / major / tier change | plus GPAI threshold and incident-driven triggers |
| **Escalation / appeal** | absent | chair-level only | appeal committee named with time bounds | plus anti-circumvention clause and outcome taxonomy |
| **Attestation cadence** | absent | one tier | per-tier cadence with re-gating triggers | plus re-attestation signoff chain (owner + RAI + legal) |
| **Charter self-conformance** | absent | annual review | annual + quarterly operations report | plus charter conformance ladder |
| **Worked dry-run** | one stage | two stages | full five-stage walk at high-risk | plus conditions on approval and post-launch cadence |
| **Alignment to NIST AI RMF [3]** | absent | mentioned | GOVERN binding stated | plus MAP / MEASURE / MANAGE pointers to exercise-01, -02, -03 |
| **References** | absent | one | EU AI Act [4] + NIST [3] + OWASP ML [1] + MITRE ATLAS [2] | plus cross-references to mod-406, mod-408 |

Reviewer heuristics — reject on sight if:

- The charter's committee has no backups on any seat.
- The required-artefact stack does not name conformance levels
  (the gate becomes "we read the stuff" rather than "we
  verify conformance").
- High-risk committee omits legal / compliance or security.
- GPAI committee omits the Art. 53 [4] documentation owner.
- Decision procedure allows approve under reduced quorum.
- Material-change triggers are vague ("significant change").
- Appeal path lacks a time bound.
- Anti-circumvention clause missing (ships-anyway is unaddressed).
- Attestation cadence is vague ("periodic").
- Charter is not itself reviewable (no self-conformance
  level).
- The dry-run is a template without decision or conditions.

---

## 5. Common mistakes

- **Gate is theatre.** The meeting is held, the decision is
  pre-determined, no artefact is actually read. Fix: §2.5
  Stage 1 — packet acceptance requires every required
  artefact at its named conformance level; §2.5 Stage 3
  requires seat-specific reads on the record.
- **Design review in disguise.** The gate becomes "Let's
  critique the architecture"; artefacts are not read. Fix:
  §2.2 non-goal; §2.5 Stage 2 is time-boxed presentation of
  the launch summary, not the design.
- **Committee is a mailing list.** "The gate is held by
  Responsible-AI" — no named seat, no quorum rule. Fix: §2.3
  named seats with vote privileges and backups.
- **Required artefacts without conformance levels.** "The
  Model Card must be present." Present at what quality? Fix:
  §2.4 named conformance level per artefact.
- **Legal veto absent.** High-risk gate lacks a legal /
  compliance seat with veto. Fix: §2.3 high-risk additions.
- **Security veto absent.** High-risk gate lacks a security
  seat. Fix: §2.3 high-risk additions.
- **GPAI seats conflated with high-risk.** GPAI documentation
  owner is attached to a high-risk gate rather than to a GPAI
  gate. Fix: §2.3 GPAI additions as a separate stack.
- **Material-change gates skipped.** Teams ship "minor"
  changes that are actually tier escalations. Fix: §2.6
  tier-change trigger explicit; chair makes the call.
- **Appeal path missing or rubber-stamp.** Appeal lives with
  the original chair alone. Fix: §2.7 appeal committee is
  three people including a non-original-meeting Staff
  engineer.
- **Approvals never expire.** First launch approved, no
  attestation; a year later the workload has drifted and the
  gate's decision is stale. Fix: §2.8 attestation cadence.
- **Attestation drift.** Owners miss the 30-day attestation
  and nothing happens. Fix: §2.8 missed attestation triggers
  chair-called abbreviated gate; §2.9 quarterly operations
  report surfaces the miss.
- **Charter not self-reviewed.** The charter has no annual
  review; a new regulation or incident never updates it.
  Fix: §2.9 annual review.
- **Conditions not tracked.** Approve-with-conditions issued;
  conditions are not bound to an attestation date; they rot.
  Fix: §2.5 Stage 5 records conditions with dates; §2.8
  attestation names condition closure.
- **Anti-circumvention absent.** A declined workload ships
  anyway through a side channel. Fix: §2.7 anti-circumvention
  clause + category-6 risk register entry.
- **Gate chair is the workload owner.** Obvious conflict. Fix:
  §2.3 rules of order.
- **Secretary doubles as voting seat.** The record-keeper has
  skin in the vote. Fix: §2.3 secretary non-voting.
- **Deferred meetings ignored.** A deferred gate is not
  rescheduled. Fix: §2.5 Stage 1 — deferral sets a re-meeting
  date.
- **One gate for GPAI and high-risk.** The committee runs the
  same required-artefact stack regardless of whether the
  workload is GPAI, high-risk, or both. Fix: §2.4 tier
  stacking; both apply if both tiers attach.
- **Transparency hidden.** Decisions and appeals are opaque to
  the portfolio. Fix: §2.7 quarterly operations report
  available to any engineer.

---

## 6. References

- [1] OWASP Machine Learning Security Top 10 — official
  project. The threat vocabulary for the high-risk security
  seat's read (§2.5 Stage 3) and for the OWASP ML / MITRE
  ATLAS audit required at §2.4.
  <https://owasp.org/www-project-machine-learning-security-top-10/>
- [2] MITRE ATLAS — Adversarial Threat Landscape for AI
  Systems. The complementary adversarial-technique taxonomy
  used in the security seat's read at §2.5 Stage 3.
  <https://atlas.mitre.org/>
- [3] NIST AI Risk Management Framework (AI RMF 1.0) —
  official standard. The gate is the operational substrate for
  the NIST AI RMF GOVERN function on the portfolio's launch
  flow; the charter's named, accountable, cross-functional
  review with recorded decisions is the GOVERN binding for
  operational AI deployment. MAP / MEASURE / MANAGE bind
  through the required artefacts.
  <https://www.nist.gov/itl/ai-risk-management-framework>
- [4] EU AI Act — Regulation (EU) 2024/1689. Article 9 risk
  management, Article 10 data governance, Article 11 + Annex
  IV technical documentation, Article 12 logging, Article 13
  transparency, Article 14 human oversight, Article 15
  accuracy / robustness / cybersecurity, Article 26 deployer
  duties, Article 27 FRIA, Article 49 EU database
  registration, Article 50 transparency, Chapter V GPAI
  provider obligations (Article 53), Article 51 systemic-risk
  threshold, Article 55 GPAI-with-systemic-risk obligations.
  All cited in §2.4 and §2.5.
  <https://eur-lex.europa.eu/eli/reg/2024/1689/oj>
- Related: exercise-01 (portfolio AI risk register) — risk
  register at `L1` is a required artefact at every tier;
  band-R1 residual blocks approval absent exception.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-01-portfolio-ai-risk-register-with-nist-rmf/SOLUTION.md`
- Related: exercise-02 (EU AI Act portfolio classification) —
  the classification entry at `L1` (and `L2` for high-risk)
  is a required artefact; classification determines launch
  tier for this charter.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-02-eu-ai-act-portfolio-classification/SOLUTION.md`
- Related: exercise-03 (org-standard model card and datasheet)
  — the Card (`L1` / `L2` by tier) and the Datasheet (`L1`)
  are required artefacts; Card K.1 Annex IV [4] crosswalk is
  required for high-risk launches.
  `modules/mod-409-responsible-ai-at-portfolio-scope/exercise-03-org-standard-model-card-and-datasheet/SOLUTION.md`
- Related: mod-406 exercise-01 — Org-Scope Offline Eval
  Harness Standard. The eval report at `L1` (with slice-wise
  analysis) is a required artefact at every tier.
  `modules/mod-406-cross-team-eval-and-experimentation/exercise-01-org-scope-eval-harness-standard/SOLUTION.md`
- Related: mod-408 exercise-01 — ML SLI / SLO Standard
  Catalogue. SLO instances at `L1` are required artefacts;
  `safety`-family SLOs required for generative workloads.
  `modules/mod-408-portfolio-reliability-and-incident-command/exercise-01-ml-sli-slo-standard-catalogue/SOLUTION.md`
- Related: mod-408 exercise-03 — Multi-Team Incident Command
  Drill. The human-oversight hook (Art. 14 [4]) is drill-
  tested through this program; the drill result is a required
  high-risk artefact.
  `modules/mod-408-portfolio-reliability-and-incident-command/exercise-03-multi-team-incident-command-drill/SOLUTION.md`
- Learning file:
  `lessons/mod-409-responsible-ai-at-portfolio-scope/exercises/exercise-04-pre-launch-review-gate-charter.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
