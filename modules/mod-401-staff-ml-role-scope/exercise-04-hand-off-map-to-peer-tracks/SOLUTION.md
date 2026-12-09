# Exercise 04 — Hand-Off Map to Peer Specialist and Peer Platform Tracks (Solution)

Reference solution for
`lessons/mod-401-staff-ml-role-scope/exercises/exercise-04-hand-off-map-to-peer-tracks.md`.

---

## 1. Solution overview

The exercise asks the learner to draw an explicit **hand-off map** between
themselves (Staff ML Engineer) and two adjacent tracks they share work
with: the **peer specialist track** (Research Scientist / Applied
Scientist / Research Engineer, depending on the org) and the **peer
platform track** (ML Platform Engineer / Infrastructure Engineer / Data
Engineer). The map names, for each shared surface, (a) who decides, (b)
when a hand-off starts, (c) what artefacts travel with the hand-off, and
(d) how the receiver signals "accepted" or "bounced back".

Staff ML work sits on seams between these tracks. Most dysfunction on
multi-team ML projects is a hand-off that was never made explicit — a
training job that ran "on the platform" but whose eval harness nobody
owns, a research prototype that lands in review with no reproducibility
bar, a data contract change nobody told the research team about. The
hand-off map prevents the modal failure.

The reference answer therefore:

- Fixes the **three shared surfaces** that matter most for Staff ML.
- Provides a **hand-off table** per surface.
- Walks through a **worked scenario** — a research prototype going to
  production — end-to-end against the map.
- Supplies a **rubric**.

---

## 2. Worked answer

### 2.1 Who are the peers?

| Track | Typical titles | What they own that you don't |
|---|---|---|
| **Peer specialist** | Research Scientist, Applied Scientist, Research Engineer | Novel modelling ideas, publishable experiments, state-of-the-art tracking in a narrow area |
| **Peer platform** | ML Platform Engineer, ML Infra, Data Platform Engineer, SRE-for-ML | Training/serving infrastructure, feature stores, eval harness as a product, data contracts |

As Staff ML, you do neither of these full-time. You own the *product
model*: the model that is in prod, that drives a product metric, whose
eval you are accountable for. You are the glue between the specialist's
"here is a result" and the platform's "here is a slot you can run in".

### 2.2 The three shared surfaces

| # | Surface | Specialist peer involved? | Platform peer involved? |
|---|---|---|---|
| S1 | **Research prototype → prod candidate** | yes | sometimes (if infra constraints bite) |
| S2 | **Training job on shared infrastructure** | sometimes | yes |
| S3 | **Data contract / feature / eval signal change** | sometimes | yes |

These three are where Staff ML teams and their peers most often collide.
The exercise's hand-off map covers all three.

### 2.3 Hand-off tables

Each table answers: **decider**, **start trigger**, **required artefacts**,
**acceptance signal**, **bounce-back signal**.

#### S1. Research prototype → prod candidate

| Field | Content |
|---|---|
| **Decider: "is this ready to try in prod?"** | Staff ML (you), after reading the specialist's result |
| **Start trigger** | Specialist writes an experiment summary showing the prototype beats the current prod model on the agreed eval, offline. |
| **Artefacts that travel with the hand-off** | 1. experiment summary (what changed, offline deltas, eval version used); 2. training recipe (config + code pointer + data snapshot ID); 3. known failure modes / slice regressions; 4. reproducibility note (can I retrain from scratch and get within tolerance of the reported number). |
| **Acceptance signal (from Staff ML)** | A written response that names: (a) the eval the prototype must pass to be deployable, (b) the shadow / A/B plan, (c) the owner of the rollout. |
| **Bounce-back signal (from Staff ML)** | A written list of blockers (missing slice evals, non-reproducible run, config diverges from training stack). Not "we need to chat". |

#### S2. Training job on shared infrastructure

| Field | Content |
|---|---|
| **Decider: "will the platform run this?"** | Platform peer owns admission; Staff ML owns the model + eval; they are *joint* on whether a job is a good use of shared capacity. |
| **Start trigger** | Staff ML (or their IC) files a job intake with resource estimate, expected runtime, dependency on data snapshots. |
| **Artefacts that travel** | 1. resource estimate (GPU hours, memory, interconnect assumption); 2. data snapshot dependency (which contracts, which dates); 3. eval plan (what proves the run succeeded); 4. rollback / failure handling (what happens if the job OOMs, dies, or produces garbage). |
| **Acceptance signal (from platform)** | Scheduled slot, assigned job ID, named on-call rotation for infra failures during the run. |
| **Bounce-back signal (from platform)** | Named constraint ("this will not fit in the current cluster slice", "the data contract you depend on is deprecated in 30 days"). Not "we'll think about it". |

#### S3. Data contract / feature / eval signal change

| Field | Content |
|---|---|
| **Decider** | Whoever **owns** the contract — may be you, may be the platform peer, may be the specialist. Most contested row on the map. |
| **Start trigger** | A proposed change is drafted (new column, new slice, new eval metric) with a migration plan. |
| **Artefacts that travel** | 1. before/after schema or signal definition; 2. backfill plan; 3. list of downstream consumers (models, dashboards, eval harnesses); 4. deprecation timeline; 5. what breaks if we do nothing. |
| **Acceptance signal (from consumers)** | A dated ack per downstream consumer — not a thumbs-up emoji, a dated line in the migration doc. |
| **Bounce-back signal** | Named blocker ("this breaks the ranking model's online feature parity"), optionally with a proposed phased plan. |

### 2.4 Worked scenario — research prototype to prod

A specialist writes you an experiment summary: *"New ranker beats
production by 1.4% on offline NDCG@10. Suggest we deploy."*

Walking the map:

1. **Surface = S1.** You (Staff ML) are the decider on readiness.
2. **Start trigger met?** Not yet. The summary cites offline NDCG@10 but
   does not report slice regressions or reproducibility. You bounce back
   in writing: *"Please add slice evals for our top five content
   categories and a from-scratch reproducibility delta vs. the reported
   number. Ping me when both are in; I'll turn this around in a day."*
   This is **not** a conflict; it is the map doing its job.
3. **Hand-off completes.** Slice evals show +1.6% on three categories,
   −0.4% on one that is small-volume; reproducibility within 0.1%.
4. **Acceptance signal (from you):** written response — shadow for two
   weeks, then 1% A/B gated on no regression in the three guardrail
   metrics, with the ranking team's on-call owning the rollout; the
   specialist stays on-call for model-quality questions during shadow.
5. **Surface shift: now S2.** The retraining-at-cadence job needs
   admission to the shared training cluster. Staff ML files the intake
   with resource estimate; platform peer accepts with a job ID and
   schedules it. The specialist is informed but not blocking here.
6. **Surface shift: possibly S3.** If the new ranker depends on a new
   feature column, trigger S3 *before* S2 — the data contract change has
   to land and be acked by all downstream consumers before the first
   full training run uses it.

The point of walking the scenario is that *each hand-off is a small
explicit event*, not a long debate. The map turns most multi-team
friction from an argument into a checklist.

### 2.5 Decision rationale

- **Why three surfaces and not ten?** S1, S2, S3 are where 80% of
  real-world Staff ML friction sits. Extra surfaces (model governance
  sign-off, prod rollout gates, on-call hand-off for a live model) are
  real but better modelled in later modules.
- **Why written acceptance / bounce-back?** Verbal hand-offs rot. The
  specialist remembers "we agreed to deploy"; you remember "we agreed
  to add slice evals *before* deploying". Writing is cheap; divergence
  is expensive.
- **Why name the bounce-back signal explicitly?** Because the modal
  failure is a hand-off that neither closes nor bounces. The receiver
  "has it on their list", the sender is "waiting on them". Naming
  bounce-back makes limbo impossible.
- **Why put data contracts (S3) in the Staff ML's lane at all?** Because
  cross-track ML projects fail at the contract layer more than at the
  model layer. Staff ML is often the only person with visibility into
  both ends (training *and* serving) and is therefore the right person
  to insist that S3 hand-offs happen before anyone writes training code.

---

## Implementation

To apply this solution:

1. Identify the real counterpart on each peer track (not a title, a
   person). If you cannot name one on either side, the map is
   hypothetical and the exercise will not bind to real work.
2. Walk one in-flight project through all three surfaces this week and
   patch the map wherever it doesn't match reality — the first pass
   almost always reveals a missing artefact or an unclear decider.
3. Store the map somewhere visible to all three tracks (team README,
   working-agreement doc, project wiki). A map that only you can see
   is not a map.
4. Set a maintenance owner and a cadence (quarterly, or whenever a peer
   team reorgs or a platform migration lands). The map goes stale faster
   than anyone expects; treat the review as cheap, the failure it
   prevents as expensive.

---

## 3. Validation steps

A finished hand-off map should pass all of these checks:

- [ ] Both peer tracks (specialist and platform) are named with the
      actual titles used in the learner's org.
- [ ] Each of the three surfaces has a filled-in hand-off table.
- [ ] Every table names a single decider (or an explicit joint pair).
- [ ] Every table lists start trigger, artefacts, acceptance, and
      bounce-back.
- [ ] At least one worked scenario is walked end-to-end referencing
      the map.
- [ ] The S3 (data contract) row is **not** left blank or deferred to
      "we'll handle it case by case".
- [ ] There is at least one note about how the map will be *maintained*
      (who updates it, how often).

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing map is ≥ 2 on every row, and ≥ 2 on
**Bounce-back specificity** specifically.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Peer naming** | generic ("the research team") | names titles but not real people | real titles + at least one named counterpart per track | plus explicit note on team boundaries that differ from org chart |
| **Surface coverage** | <2 surfaces | all 3 but shallow | all 3 with full tables | plus named out-of-scope surfaces (e.g., governance, on-call) |
| **Decider clarity** | every row joint | some rows ambiguous | single decider or explicit joint with tie-break | plus escalation path when decider blocks |
| **Artefact lists** | missing | 1–2 items | 4+ concrete artefacts per hand-off | plus acceptance *format* specified (doc template, ticket) |
| **Bounce-back specificity** | missing or "we'll discuss" | present but vague | concrete, written, time-bounded | plus examples of past real bounce-backs |
| **Worked scenario** | missing | 1 surface | walks ≥ 2 surfaces | plus names where the map would have failed last quarter |
| **Maintenance** | none | "I'll update it" | owner + cadence | plus tripwire (team reorg, platform migration) |

Reviewer heuristics:

- If the specialist column has no artefacts, the learner probably hasn't
  worked on a real research→prod hand-off recently. Ask them to walk
  one.
- If the platform column is just "file a ticket", push for what goes in
  the ticket. "File a ticket" is the problem, not the solution.
- If S3 is empty or deferred, reject the map. Data contracts are where
  this exercise earns its keep.
- A map where Staff ML is the decider on *every* row is wrong; some
  rows genuinely belong to the peer tracks.

---

## 5. Common mistakes

- **Treating "we work together" as a hand-off map.** It isn't. A map is
  a sequence of named events with artefacts.
- **Only mapping S1 (research → prod).** S2 and S3 are where the
  expensive failures live. Learners who have not been bitten by a data
  contract change often skip S3 — and then end up in an incident.
- **Vague artefacts.** "Documentation" is not an artefact; "experiment
  summary with slice evals and reproducibility note" is.
- **Making every decision joint.** Reduces the map to "we'll figure it
  out". The specialist owns research methodology; the platform owns
  infra admission; Staff ML owns the prod model. The joint rows should
  be rare.
- **Confusing on-call hand-off with research hand-off.** On-call hand-
  off is a separate surface; don't fold it into S1.
- **Forgetting that platform peers have customers too.** The platform
  track may have several ML teams competing for the same training
  slots. Your intake has to include enough detail that the platform
  peer can make a scheduling decision, not just an approval decision.
- **No maintenance plan.** A hand-off map written once and never updated
  will be wrong within a quarter, because at least one peer team will
  have reorg'd or renamed something.

---

## 6. References

- Will Larson, *Staff Engineer* — <https://staffeng.com/> and
  <https://lethain.com/staff-engineer/>. Framing of Staff ICs as the
  connective tissue between adjacent tracks.
- Tanya Reilly, *The Staff Engineer's Path* (O'Reilly) —
  <https://www.oreilly.com/library/view/the-staff-engineers/9781098118723/>.
  The "working on the seams" framing and the general argument that
  explicit interfaces beat implicit coordination.
- Google, *Site Reliability Engineering* and *The Site Reliability
  Workbook* — <https://sre.google/books/>. The hand-off / on-call /
  platform-vs-product-team framing is heavily borrowed from the SRE
  literature and transfers cleanly to ML platform vs ML product-model
  teams; the SRE Workbook chapter "How SRE Relates to DevOps" and the
  SRE Book chapter on "Managing Incidents" are the closest direct
  analogues to S1 and S2 above.
- Fournier, *The Manager's Path* — <https://www.oreilly.com/library/view/the-managers-path/9781491973882/>.
  Useful for the peer-platform (ML Platform / Infra manager) side of
  the hand-off conversation.
- Learning file: `lessons/mod-401-staff-ml-role-scope/exercises/exercise-04-hand-off-map-to-peer-tracks.md`
  (authoritative source for the exercise brief).
