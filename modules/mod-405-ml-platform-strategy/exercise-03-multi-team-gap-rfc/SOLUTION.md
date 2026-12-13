# Exercise 03 — Multi-Team Gap RFC (Solution)

Reference solution for
`lessons/mod-405-ml-platform-strategy/exercises/exercise-03-multi-team-gap-rfc.md`.

---

## 1. Solution overview

The exercise asks the learner to author a **multi-team gap RFC**
against a specific paved-road feature that the peer platform team
should build but has not yet, using chapter 5's nine-section
template. The deliverable is a five-to-eight-page RFC that the peer
platform team's staff-plus IC could review this week and route to
their PM for the next quarter's roadmap.

The RFC's success criterion is **not** that it is accepted. The
criterion is that the platform team's response is *"accepted for
quarter X"*, *"rejected with specific reason Y"*, or *"held pending
information Z"* — but **never** *"unclear what is being asked or
why."*

The reference answer:

- Fixes the **nine-section skeleton** plus Section 1's authoring-
  last discipline.
- Walks a **worked RFC** against a plausible gap on exercise-01's
  `adopt-OSS = Feast` paved road: **streaming feature freshness
  SLA tightening plus push-source support**, driven by the fraud
  team's regulatory real-time-scoring deadline. The gap is
  narrow enough to size in a quarter and consequential enough to
  be worth the platform team's slot.
- Supplies a **rubric and validation protocol** a staff peer can
  score in 30 minutes, with named red flags from chapter 5's four
  common failure modes.

> Section 3 (Business impact) and Section 5 (Adoption commitment)
> are the two load-bearing sections. An RFC with a vague Section 3
> is a wish list; an RFC with a vague Section 5 is a complaint.
> The exercise is specifically designed to catch both.

The worked RFC fits the exercise-01 and exercise-02 thread. It
assumes:

- Exercise-01 verdict: `adopt-OSS = Feast` on the peer platform
  team's Kubernetes substrate.
- Exercise-02 consumer contract in force. Section 5d (producer
  commitments: 4-week RFC-disposition SLA) is what the platform
  team is on the hook to respond against.
- The gap is already named in exercise-01's revisit-trigger
  rationale and in exercise-02's Section 7 out-of-cycle review
  triggers — so filing this RFC inside the standing contract is
  consistent with the module's prior artefacts.

---

## 2. Worked answer

### 2.1 Vocabulary (chapter 5)

- **Gap RFC** — a bilateral document the consumer (ML Org) files
  with the producer (Platform Team) proposing a specific feature
  on the paved road. Named: business impact, adoption commitment,
  API sketch, alternatives.
- **Contribute-back RFC** — the *other* chapter-5 RFC shape (the
  consumer offers code to the producer). Exercise-04 covers that
  shape.
- **Paved road** — the supported, opinionated path the Platform
  Team maintains (exercise-02 Section 1's language).
- **Plan B** — the alternative the ML Org pursues if the RFC is
  rejected or delayed. Named inside Section 9; what makes the RFC
  bilateral rather than an ultimatum.
- **Adoption commitment** — named ML Org teams committing to adopt
  the feature within N months, at named use cases, at named
  volume (QPS, model count, feature count). Chapter 5's load-
  bearing second section.
- **Business impact** — a defensible number in **cost**, **revenue**,
  or **risk** language. Chapter 5's load-bearing first section.

### 2.2 Nine-section skeleton (chapter 5)

Each section has a reason the single-team feature request would not
need it.

1. **Summary.** One paragraph: feature, component, target quarter,
   sponsor. Written last.
2. **Motivation.** One-to-two paragraphs; named ML use case.
   Concrete before abstract.
3. **Business impact.** The load-bearing section. Named impact in
   cost / revenue / risk, with a defensible number and a citable
   source.
4. **Design proposal.** API-sketch level. Signatures, behaviours,
   error modes, compatibility. Not a specification.
5. **Adoption commitment.** Signed adopters, named teams, use
   cases, volume.
6. **Integration investment.** What the ML Org offers in exchange:
   dogfooding, staff-level design review, documentation,
   migration codemods.
7. **Alternatives considered.** Client-side workaround, OSS /
   vendor alternative, fork-and-maintain. Three sub-sections.
8. **Risks and unknowns.** 3–5 risks for the Platform Team to
   evaluate.
9. **Timeline and review triggers.** Requested quarter, ML Org's
   Plan B, escalation path.

Plus an appendix (failure-mode audit).

### 2.3 Worked RFC — streaming feature freshness + push-source support

> The RFC below is a scaffold written against the synthesised
> `MidscaleSaaS` example from exercise-01. Names, numbers, and
> dates are illustrative — do **not** copy them without
> validating with the actual counter-parties.

---

> **RFC-405-01: Streaming Feature Freshness + Feast Push-Source Support**
>
> *Status:* Draft · *Author:* ML-org Staff engineer `<name>`
> *Component:* Feast paved road (exercise-02 contract)
> *Target quarter:* Q+1 · *Requested platform-team disposition by:* `<effective date + 4 weeks>`

**Section 1 — Summary.**

The fraud team's regulatory real-time-scoring deadline requires a
feature freshness SLA of **≤ 1 second** from upstream event to
online-store availability. The current Feast paved road
supports batch materialisation (BigQuery → Redis, 15-minute SLA at
best) and does not expose a first-class push ingestion path for
streaming features [1]. This RFC asks the Platform Team to extend
the Feast paved road with **push-source support** (Feast's
`PushSource` concept) wired to the org's Kafka substrate, plus a
documented ≤ 1-second freshness SLA on the push path, delivered in
Q+1. Business impact: closes a named compliance obligation
(fraud, `<regulatory programme name>`, deadline end-of-Q+1). Named
adopting teams: fraud (primary), support-triage (secondary, Q+2).
Named sponsor: ML-org Staff engineer `<name>`; counter-signed by
fraud team tech lead `<name>`.

**Section 2 — Motivation.**

The fraud team ships a real-time transaction-scoring model whose
features include **last-5-minute transaction count per account**
and **last-5-minute distinct-device count per account**. The
regulatory requirement (`<regulatory programme name>`,
`<citation to the compliance plan / internal programme doc>`)
mandates that the model scores a transaction within 300 ms of
the transaction event and that the features used in scoring are no
staler than 1 second. The current Feast paved road's batch
materialisation path updates the online store on a 15-minute
cadence at best — three orders of magnitude outside the SLA. Two
non-starter workarounds are in place today:

- The fraud team runs a parallel ad hoc Redis populator fed by
  Kafka directly, bypassing Feast. This path is off-paved-road
  (exercise-02 Section 4c): the platform team is not on-call for
  it, and the feature definition drifts from the Feast registry.
- The home-feed team, which will need near-real-time *session*
  features in the next two quarters, is in the same bind without
  the regulatory-deadline forcing function.

The gap is named in exercise-01's revisit-trigger rationale and in
exercise-02's Section 7 (out-of-cycle review triggers). Filing
this RFC inside the standing contract is consistent with the
module's prior artefacts; it is the chapter-4 escalation path
Section 6 Step 1 for the clause gap.

**Section 3 — Business impact.**

Named in **risk** language (chapter 5's third option; here is the
one with a defensible number):

> The fraud team is on the hook to deliver real-time scoring with
> ≤ 1-second feature freshness by end-of-Q+1 per the
> `<regulatory programme name>` compliance plan
> (`<internal doc link>`). Without push-source support on the
> paved road, the fraud team ships off-paved-road (current state),
> which is itself a governance finding: the platform team is not
> on-call for the fraud feature path, Feast's registry does not
> reflect the features in production, and the feature-correctness
> audit trail is weaker than the NIST AI RMF **MANAGE** function
> expects for a regulated model [5]. The business impact is the
> regulatory gap plus the governance finding.

Named in **cost** language, as a cross-check:

> Four engineers across fraud (2), support-triage (1), and ML-org
> platform (1) spend an estimated 3 engineer-months per quarter
> maintaining the off-paved-road Kafka → Redis populator and its
> feature-definition drift (Feast registry + populator schema).
> Over the two-quarter horizon the RFC spans, that is ~6 engineer-
> months absorbed by work that disappears once the paved road
> supports push sources. `NEGOTIATE` on the specific number pending
> validation with the fraud team's planning sheet.

Named in **revenue** language, qualitatively (hardest to defend
without the product team's forecast):

> The real-time fraud score unlocks a product-team-forecasted
> reduction in false-positive declines on legitimate
> transactions. The specific $-value forecast is maintained by
> the product team; flag as `NEGOTIATE` pending their quarterly
> forecast refresh.

Chapter 5 was emphatic: the RFC proceeds only once Section 3 has
*one* defensible number. The **risk** framing above carries that
weight for this RFC; the **cost** cross-check is the secondary
anchor. The **revenue** framing is flagged `NEGOTIATE` rather than
fabricated.

**Section 4 — Design proposal.**

API-sketch level. The Platform Team owns the final API; the sketch
is enough to size the work and surface design questions.

**4a — New primitive: `PushSource`.**

Feast already defines a `PushSource` upstream [1]; the paved-road
addition is wiring it to the org's Kafka substrate with
Platform-Team-operated producers and consumers.

```python
# feast-repo/ml-org/fraud/sources.py
from feast import PushSource
from feast.data_source import KafkaSource

txn_events = KafkaSource(
    name="fraud_txn_events",
    kafka_bootstrap_servers="<kafka-bootstrap, resolved from Platform Team registry>",
    topic="fraud.transactions.v1",
    timestamp_field="event_timestamp",
    message_format=...
)

txn_push_source = PushSource(
    name="fraud_txn_push",
    batch_source=txn_events,     # fallback / backfill path
)
```

**4b — Feature view over the push source.**

```python
from datetime import timedelta
from feast import FeatureView, Field
from feast.types import Int64

fraud_realtime_fv = FeatureView(
    name="fraud_realtime_txn_features",
    entities=[account],
    ttl=timedelta(minutes=10),
    schema=[
        Field(name="txn_count_5m", dtype=Int64),
        Field(name="distinct_device_5m", dtype=Int64),
    ],
    online=True,
    source=txn_push_source,
)
```

**4c — Freshness SLA on the push path.**

The paved-road commitment the Platform Team is asked to sign to:
end-to-end latency from Kafka event publish → Feast online-store
visibility ≤ **1 second** at p95 over a 5-minute rolling window.
The Platform Team's push-ingest component is on the Feast on-call
rotation under the exercise-02 Section 5b SLO.

**4d — Backfill compatibility.**

`PushSource.batch_source` points at the Kafka topic's retained
batch export (BigQuery dataset `fraud.transactions_history`),
preserving the existing offline-store path for training-serving
skew measurement and point-in-time joins. Training continues to
read offline features by `event_timestamp`; the push path is an
online-only augmentation.

**4e — Error modes.**

- *Kafka consumer lag.* The push-ingest consumer lags behind the
  topic; freshness SLA breaches. Platform Team page; auto-scale
  consumer group.
- *Online store write failure.* Redis write fails; feature
  retrieval falls back to the TTL'd prior value. The retrieval
  API's `latest_available_timestamp` field is exposed so the
  fraud scorer can degrade gracefully.
- *Feature-definition drift.* A `FeatureView` referencing the push
  source is modified in ways that invalidate consumer schemas.
  Platform Team's existing Feast registry CI (exercise-02 Section
  3, shared feature-registry governance) catches via contract
  tests.

**Section 5 — Adoption commitment.**

| Team | Use case | Expected volume | Target production date | Sign |
|---|---|---|---|---|
| Fraud | Real-time transaction scoring with 1-sec feature freshness | ~2,000 scoring QPS peak; 2 feature views over push source | Within 30 days of Feast push-source GA | ML-org Staff engineer `<name>` on behalf of fraud team TL `<name>` |
| Support-triage | Session-recency features for incoming support contacts | ~50 scoring QPS peak; 1 feature view over push source | Q+2, month 2 | ML-org Staff engineer `<name>` on behalf of support-triage team TL `<name>` |

Neither commitment reads *will probably adopt*. Both commitments
name a team, a use case, a volume, a dated production target, and
a counter-signer. Chapter 5's load-bearing second section is
carried by the first row alone; the second row makes the RFC's
beneficiary set multi-team rather than single-team.

**Section 6 — Integration investment.**

The ML Org commits the following in exchange for the Platform
Team's roadmap slot:

- **Dogfooding during alpha.** Fraud team runs the Feast push
  source alpha internally against the existing Kafka topic for
  the entire alpha window (2 weeks); files structured bug
  reports; counter-signs the GA readiness checklist.
- **Staff-level design review.** ML-org Staff engineer `<name>`
  commits **8 hours** to Platform Team design-review sessions over
  the quarter (sketch review, GA readiness, post-launch review).
- **Documentation contribution.** ML-org documentation-lead
  `<name>` commits **2 hours per week** for 6 weeks to co-author
  the paved-road Feast push-source getting-started guide and the
  migration codemod docs.
- **Migration codemod for existing ad hoc populator.** ML-org
  engineers (fraud + ML-org platform) commit **~2 engineer-weeks**
  to the codemod that converts the current fraud-team ad hoc
  Redis populator into `PushSource` + `FeatureView` definitions in
  `feast-repo`. The codemod is open to the home-feed and support-
  triage teams for their analogous migrations.

This section is where the RFC tells the Platform Team: *we are
not just asking; we are investing*. Chapter 5 named this as the
single highest-signal differentiator between gap-RFCs that land
and gap-RFCs that go on the pile.

**Section 7 — Alternatives considered.**

**7a — Client-side workaround (rejected).**

Each adopting team continues to run its own Kafka → Redis
populator outside Feast (current fraud-team state). Rejected on
three grounds: (i) off-paved-road, no Platform Team on-call —
this is itself a governance finding for a regulated model;
(ii) feature-definition drift between the Feast registry and the
ad hoc populator; (iii) the workaround does not scale beyond one
team — home-feed's and support-triage's analogous needs would
each require a duplicate implementation. The *does-not-scale-
beyond-one-team* framing is chapter 5's named client-side-
workaround-rejection reason.

**7b — OSS or vendor alternative (rejected).**

The ML Org could adopt a dedicated streaming feature-store
component (Kafka Streams-based in-house build; a managed stream-
feature product; an alternative OSS project) directly, side-by-
side with Feast. Rejected on three grounds: (i) consumer-contract
integration — the exercise-02 contract covers Feast, not a
side-by-side system; adopting a side-by-side would require a
second contract, doubling the governance surface; (ii) feature-
registry fragmentation — the fraud real-time features would live
in a different registry from the fraud batch features, making
training-serving skew analysis worse; (iii) `adopt-OSS = Feast`
is the module's chosen verdict (exercise-01), and the module's
coherence argument says the paved road is the right surface to
extend.

**7c — Fork-and-maintain-ourselves (rejected).**

The ML Org could fork Feast internally and add push-source
wiring in the fork. Rejected on three grounds: (i) scope-drift
risk from chapter 1 — forking makes the ML Org the operator of a
substrate component; (ii) merge-divergence cost over quarters;
(iii) the Platform Team is better positioned to own the push-
source wiring long-term (it touches the Kafka substrate, which
the Platform Team already operates). Fork remains the escalation-
pathway fallback in Section 9 if the RFC is rejected and no
negotiated alternative is reached.

**Section 8 — Risks and unknowns.**

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| R1 | *Adoption risk.* Fraud team priority shifts mid-quarter; the signed adoption commitment slips. | Medium | Named owner at ML-org Staff level; alpha dogfooding (Section 6) gives the Platform Team early signal on priority drift. |
| R2 | *Operational risk.* The push-ingest consumer group adds on-call load to the Platform Team's Feast rotation. | Medium–High | Exercise-02 Section 5b SLO already covers Feast; the additional on-call volume is bounded by the fraud + support-triage QPS budget. If on-call-page rate attributable to push-ingest exceeds the exercise-02 Section 7 trigger (> 8 pages/quarter), the contract is reviewed. |
| R3 | *Design risk.* The proposed `PushSource` API collides with an existing paved-road pattern (e.g., the Platform Team's own event-bus abstraction over Kafka). | Medium | Section 4 is sketch-level; the Platform Team owns the final design. Section 6 commits 8 hours of ML-org staff time to the design review that catches collisions. |
| R4 | *Scope risk.* Push-source support becomes the first of many *streaming Feast features* asks (windowed aggregations, late-arrival handling, stateful transforms). | High | This RFC bundles **one** feature per chapter 5 discipline. Related future gaps are noted here, not smuggled in. Section 9's Plan B explicitly names a fork if the RFC is accepted but the stream-feature follow-ons are rejected. |
| R5 | *Compliance risk.* The `<regulatory programme>` deadline slips if the Platform Team cannot deliver in Q+1. | High | Section 9's Plan B names the ML Org's response: a time-boxed fork window beginning Q+1 week 4 if no Platform Team disposition is reached by that date; the fork is explicitly a bridging path, not a long-term build. |

**Section 9 — Timeline and review triggers.**

*Requested target quarter:* **Q+1** (delivery), with alpha at
Q+1 month 1, GA at Q+1 month 3. Requested Platform Team
disposition by `<effective date + 4 weeks>` (exercise-02 Section
5d SLA).

*ML Org's Plan B if the RFC is rejected or delayed:*

- **If rejected with a specific reason.** The ML Org pursues a
  **time-boxed fork** of Feast with push-source wiring internally,
  owned by the ML Org for one quarter only (bridging path to the
  fraud team's regulatory deadline). Exit-from-fork triggers: (a)
  Platform Team adopts the push-source path within the same
  quarter, in which case the ML Org migrates to the paved road
  and sunsets the fork; (b) Platform Team's refusal stands at
  quarter close, in which case the module's exercise-04 contribute-
  back RFC is the next step — offering the fork-work back to the
  Platform Team.
- **If held pending information X.** The ML Org commits 2
  engineer-weeks to producing the requested information within 2
  weeks. If information is unobtainable (e.g., the regulatory
  programme's $-impact forecast), the RFC is updated to label
  that number `NEGOTIATE` and the gap-RFC is re-filed.

*Escalation path if the RFC is not responded to by the SLA date:*

Follows exercise-02 Section 6 staircase. Step 1: ML-org Staff
engineer `<name>` with Platform Team Staff engineer `<name>`.
Step 2: ML-org EM with Platform Team EM. Step 3: ML-org Director
with Platform Team Director. Step 3 is the point at which the
regulatory deadline forces a cross-org decision; the regulatory
programme sponsor is cc'd at Step 2.

**Appendix — Failure-mode audit.**

Chapter 5 named four common failure modes. Audit against each:

- **Missing business impact.** Section 3 carries one defensible
  **risk** number (the regulatory deadline and the governance
  finding) and one cross-check **cost** number (~6 engineer-months
  over two quarters). The **revenue** anchor is flagged
  `NEGOTIATE` pending the product team's forecast — explicit, not
  invented.
- **Missing adoption commitment.** Section 5 has two named
  adopting teams with counter-signers, use cases, volumes, and
  dated production targets. Chapter 5's "will probably adopt"
  failure mode does not apply.
- **Bundled requests.** The RFC bundles **one** feature —
  push-source support with a documented freshness SLA. Related
  future gaps (windowed aggregations, late-arrival handling) are
  noted in R4 (Section 8), not in Sections 4–5.
- **Section 4 as specification.** Section 4 is sketch-level — two
  code-fences showing API shape, one SLA target, one error-mode
  table. The Platform Team owns the final API; the sketch is
  enough to size the work.

`NEGOTIATE` list: Section 3 revenue anchor (pending product team
forecast); Section 3 cost anchor specific engineer-month count
(pending fraud team planning sheet validation). Both are flagged
in-place, not hidden.

---

### 2.4 Decision rationale (why the RFC is shaped this way)

- **Risk, not revenue, is the Section 3 anchor.** The regulatory
  deadline is the most defensible number available for this gap;
  inventing a revenue figure would violate chapter 5's named
  failure mode (missing business impact ⇒ RFC not ready).
- **Two adopting teams make the RFC multi-team.** A one-team
  adoption commitment would make this a *transfer-the-fraud-
  problem-to-the-platform-team* request. The support-triage
  Q+2 counter-sign is what makes the RFC a paved-road ask.
- **Alternatives rejected in strongest form.** Chapter 5 named
  under-investment in Section 7 as the under-new-authors failure.
  Each sub-section carries the alternative's strongest argument
  and the specific rejection reason, not a hand-wave.
- **Plan B is a time-boxed fork, not a vague escalation.** Chapter
  5 named Plan B as what turns the escalation path from a threat
  into a plan. The fork is explicitly bounded to one quarter and
  its exit triggers are named. Exercise-04's contribute-back RFC
  is explicitly the next step if the fork persists.
- **Section 1 written last.** Chapter 5 authoring cadence. A
  first-draft summary over-promises; the final summary compresses
  what the rest of the RFC actually commits.
- **Cross-reference to exercise-02 everywhere.** Section 5d of
  the consumer contract is what gives the RFC its 4-week
  disposition SLA. Section 6's staircase is reused as Section 9's
  escalation path. The RFC lives inside the standing contract
  rather than beside it.

---

## Implementation

The reference artefact is a **multi-team gap RFC** filed against
the peer platform team, not code. The step-by-step execution for
a learner is:

1. Pin the chapter 5 vocabulary from §2.1 at the top of the RFC
   so reviewers agree on `gap`, `producer`, `consumer`, `paved
   road`, `off-road`, and `fork` before reading Section 1.
2. Instantiate the chapter 5 nine-section skeleton from §2.2 —
   Section 1 Summary, Section 2 Motivating Use Case, Section 3
   Impact Quantification, Section 4 Proposed Shape, Section 5
   Alternatives, Section 6 Risks and Mitigations, Section 7
   Open Questions, Section 8 Deprecation / Exit Plan, Section
   9 Decision Process — in order; empty sections are a chapter
   5 rejection signal.
3. Walk §2.3's worked RFC against the learner's chosen gap,
   using streaming feature freshness + push-source support as
   the shape to copy. Learners whose exercise-01 verdict was
   not `adopt-OSS` for a feature store substitute their own
   component and gap but keep the section shape invariant.
4. Section 3 must carry a **defensible number** in cost /
   revenue / risk language with a citable source; chapter 5's
   impact-quantification discipline is the chapter's named
   discriminator between a gap RFC and a feature request.
5. Section 4 is API-sketch level, not a full specification —
   at least one code-fence that commits to a shape decision
   without over-constraining the platform team's internal
   implementation.
6. Section 5 enumerates the fork option with its exit triggers;
   this is the forward pointer exercise-04's contribute-back
   RFC consumes when a fork hardens into an owned artefact.
7. Walk §2.4's decision rationale for each non-obvious shape
   choice (why Section 3's quantification lens, why Section 4's
   API shape, why Section 5's alternatives are the right three
   to enumerate) — reviewers read §2.4 when they disagree with
   the shape.
8. Validate against §3 and score against §4 before filing; the
   RFC binds exercise-04's contribute-back RFC (which the fork
   case escalates into) and reads against the consumer contract
   authored in exercise-02 (Section 5d gives the 4-week
   disposition SLA; Section 6's break-glass staircase becomes
   this RFC's Section 9 escalation path).

The output artefact is a four-to-eight-page RFC with API
sketches inline. No production code is produced by this
exercise.

---

## 3. Validation steps

A finished gap RFC should pass all of these checks:

- [ ] Section 1 summary is one paragraph with feature, component,
      target quarter, and sponsor.
- [ ] Section 2 names a specific ML use case; concrete before
      abstract.
- [ ] Section 3 carries a defensible number in cost / revenue /
      risk language, with a citable source.
- [ ] Section 4 is API-sketch level with at least one code-fence;
      not a full specification.
- [ ] Section 5 names specific adopting teams, use cases, volumes,
      dated production targets, and signatures or ML-org-staff
      commitments on behalf of teams.
- [ ] Section 6 names specific integration-investment offers —
      dogfooding, review-hours, documentation, migration codemod.
- [ ] Section 7 covers all three sub-sections — client-side
      workaround, OSS / vendor alternative, fork-and-maintain —
      each in its strongest form.
- [ ] Section 8 has 3–5 named risks with at least one adoption
      risk and one operational risk.
- [ ] Section 9 names a target quarter, a Plan B, and an escalation
      path.
- [ ] Appendix confirms none of chapter 5's four failure modes
      apply (missing business impact, missing adoption commitment,
      bundled requests, Section 4 as specification).
- [ ] The RFC bundles **one** feature; related follow-ons are in
      Section 8, not smuggled in.
- [ ] Exercise-02 cross-references are consistent (Section 5d SLA,
      Section 6 staircase, Section 7 out-of-cycle triggers).

Reviewer check — ask the author three cold questions:

- *"If the Platform Team held the RFC pending more information,
  which information?"* (Tests Section 3's defensibility.)
- *"If the fraud team's regulatory deadline slipped, would the
  Plan B change?"* (Tests Section 9's linkage to the business
  context.)
- *"Which of the three Section 7 alternatives is closest to
  winning?"* (Tests that the author walked the alternatives in
  their strongest form.)

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing RFC is ≥ 2 on every row and
≥ 17 total out of 24.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Summary (Section 1)** | missing or multi-paragraph | one paragraph, over-promises | one paragraph: feature, component, target quarter, sponsor | plus the ask + Plan B compressed to the summary |
| **Motivation (Section 2)** | abstract | named use case, no detail | one-to-two paragraphs, concrete-before-abstract, named team | plus cross-reference to exercise-02 out-of-cycle trigger |
| **Business impact (Section 3)** | absent or "would be useful" | one number, undefended | defensible number in cost / revenue / risk, citable source | plus a second cross-check anchor in a different framing |
| **Design proposal (Section 4)** | full spec or missing | prose only | sketch-level with at least one code-fence and error-mode table | plus prior-art citation (e.g., Feast `PushSource` upstream) |
| **Adoption commitment (Section 5)** | "will probably" | one team named | signed named teams, use cases, volumes, dated production targets | plus multi-team adoption, not single-team |
| **Integration investment (Section 6)** | absent | one offer | four offers — dogfooding, review-hours, documentation, codemod | plus named engineers / hours for each offer |
| **Alternatives (Section 7)** | one paragraph total | three alternatives, one each | three alternatives in strongest form, each rejected with a specific reason | plus a fork-and-maintain alternative that reads as the realistic Plan B |
| **Timeline + Plan B (Section 9)** | target quarter only | target + Plan B | target + Plan B + escalation path | plus time-boxed Plan B with exit triggers |

Reviewer heuristics — reject on sight if:

- Section 3 reads *"would be useful"* or *"improves developer
  experience"* without a number.
- Section 5 reads *"will probably adopt"* or has no counter-signer.
- Section 4 is a full IDL / spec (crossed over into specification).
- Section 7 is a single paragraph; three sub-sections required.
- Plan B is absent or reads as a threat (chapter 5 bilateral
  property).
- The RFC bundles two unrelated features.

---

## 5. Common mistakes

- **Section 3 without a defensible number.** The modal failure.
  Fix: either discover the number (ask the fraud team's tech lead
  for the engineer-month estimate; ask the product team for the
  revenue forecast) or mark `NEGOTIATE` and acknowledge the RFC
  is not yet review-ready on that anchor.
- **Section 5 as aspiration, not commitment.** "Team A will
  probably adopt" is not a commitment. Fix: name the team, use
  case, volume (QPS, model count, feature count), production
  date, and a counter-signer. Even the ML-org Staff engineer
  signing on behalf of the team is better than nothing.
- **Section 4 as specification.** The author writes a full IDL
  with error codes, versioning scheme, and backwards-compat
  policy. The Platform Team's design review will then grind on
  the specification instead of the sketch. Fix: pull back to
  signatures, behaviours, one error-mode table, and prior-art
  citations; let the Platform Team counter-propose.
- **Section 7 as hand-wave.** Three sub-sections required; each
  in the alternative's strongest form. "Fork is not an option" is
  not enough; name the rejection reason (scope drift, merge
  cost, operator-shift risk).
- **Bundled requests.** The author bundles "push-source support
  plus windowed aggregations plus late-arrival handling" into one
  RFC. Fix: split; file each as a separate RFC. Each adoption
  commitment gets evaluated separately.
- **No Plan B.** The RFC reads as a demand. Fix: name a specific
  alternative the ML Org pursues if rejected (time-boxed fork;
  side-by-side OSS adoption; deferred capability with a dated
  revisit). Time-bound the Plan B so it does not quietly become
  the permanent state.
- **Section 1 written first and not rewritten.** A first-draft
  summary over-promises; the final summary compresses what the
  RFC actually commits. Fix: rewrite after Sections 2–9 are
  landed.
- **No cross-reference to the consumer contract.** The RFC lives
  beside the contract rather than inside it. Fix: name the
  disposition SLA (exercise-02 Section 5d), the escalation path
  (exercise-02 Section 6), and the out-of-cycle review trigger
  (exercise-02 Section 7) where applicable.
- **Inventing numbers.** The author invents a $-value revenue
  estimate or a specific engineer-month count without a citable
  source. Fix: mark `NEGOTIATE` and list in the appendix; chapter
  5 was explicit that invented numbers break the RFC's
  defensibility entirely.

---

## 6. References

- [1] Feast (Feature Store for ML) — official project docs,
  specifically the **PushSource** and **streaming feature
  ingestion** concepts the worked RFC's Section 4 reads against.
  <https://docs.feast.dev/>.
- [2] Rust RFC repository — recommended prior-art reading in the
  exercise; the section shape and compression style are what the
  gap RFC imitates. <https://github.com/rust-lang/rfcs>.
- [3] Kubernetes Enhancement Proposals (KEPs) — the other
  recommended prior-art reading; same shape at a different scale.
  <https://github.com/kubernetes/enhancements>.
- [4] NIST AI Risk Management Framework (AI RMF 1.0) — the
  **MANAGE** function covers managing AI risks on an ongoing
  basis; the fraud team's regulatory-deadline Section 3 impact
  reads against MANAGE for the governance finding on off-paved-
  road feature paths.
  <https://www.nist.gov/itl/ai-risk-management-framework>.
- [5] OWASP Machine Learning Security Top 10 — risk framing for
  Section 3 (feature-correctness and provenance are the
  substrate for ML05 *model inversion / data leakage* and
  ML07 *data integrity* in the project's canonical list). Cited
  when the RFC's compliance anchor is a security-adjacent
  requirement.
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
- Related: exercise-01 (build-vs-adopt decision rubric) — the
  gap RFC is only applicable when the component's verdict is
  adopt (either managed or OSS); build-inside verdicts generate
  exercise-04's contribute-back RFC instead.
- Related: exercise-02 (consumer contract) — the gap RFC lives
  inside the standing consumer contract; Section 5d's RFC-
  disposition SLA, Section 6's escalation staircase, and
  Section 7's out-of-cycle review triggers are the interfaces the
  gap RFC uses.
- Related: exercise-04 (contribute-back RFC) — explicitly the
  next step if Section 9's Plan B fork persists beyond the time-
  boxed window; the contribute-back RFC offers the fork work
  back to the Platform Team under the chapter 5 ten-section
  template.
- Learning file:
  `lessons/mod-405-ml-platform-strategy/exercises/exercise-03-multi-team-gap-rfc.md`
  (authoritative source for the exercise brief; this solution
  should be read alongside it).
