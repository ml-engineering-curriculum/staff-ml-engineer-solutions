# Exercise 02 — Archetype Mapping and Self-Placement (Solution)

Reference solution for
`lessons/mod-401-staff-ml-role-scope/exercises/exercise-02-archetype-mapping-and-self-placement.md`.

---

## 1. Solution overview

The exercise asks the learner to (a) map the four Staff Engineer archetypes
popularised by Will Larson onto Staff-ML-flavoured variants, and then (b)
place themselves — as of today, not aspirationally — on the map, with
evidence. The purpose is to make the learner commit to one archetype so the
rest of the module's exercises (partnership contract, hand-off map) can
specialise. A "25% of each" answer is a failure state; it almost always
means the learner hasn't chosen and is hedging.

The reference answer therefore:

- Restates the four archetypes and provides ML-flavoured descriptions.
- Gives a **worked self-placement** that commits to one primary and one
  secondary archetype with specific evidence.
- Supplies a **rubric** that rewards commitment + evidence and penalises
  hedging.

---

## 2. Worked answer

### 2.1 The four archetypes, with ML-flavoured descriptions

The archetypes come from Will Larson's *Staff Engineer* (staffeng.com):
**Tech Lead**, **Architect**, **Solver**, **Right Hand**. ML teams map onto
them like this:

| Archetype | What the role does (general) | ML-flavoured version |
|---|---|---|
| **Tech Lead** | Leads one team's technical direction; paired with an EM | Owns the technical direction of one ML team (e.g., ranking, safety eval, foundation-model training). Partners tightly with one EM. Does design, unblocks ICs, still ships. |
| **Architect** | Owns direction for a technology area across many teams | Owns direction of an ML *area* that spans teams — e.g., the eval platform, the training stack, retrieval, serving. Not the day-to-day lead of any one team. |
| **Solver** | Parachutes into the hardest / most ambiguous problems | The person you assign when a model is regressing and nobody can tell why, when a prod incident involves training-serving skew, or when a long-running research-to-prod migration has stalled. Rotates. |
| **Right Hand** | Extends the reach of a senior leader; operates across the full org | Works directly with a VP of ML / Head of Applied Research. Carries complex multi-team programs on behalf of that leader. Often ghost-writes strategy documents. |

Key points the learner should state back:

- Archetypes are **loci of influence**, not seniority levels. A Staff
  Architect and a Staff Tech Lead can be the same level; they do different
  jobs.
- Archetypes are **not permanent**. Engineers rotate — Solver work in
  particular is often a tour, not a terminal destination.
- Most companies **don't name the archetype in the title**. The learner has
  to infer it from the actual work, usually from their last two quarters of
  committed hours.

### 2.2 Worked self-placement example

Below is a reference answer written in the first person, as the exercise
expects. It commits to one primary and one secondary archetype, grounds the
claim in evidence, and names the risk of staying where they are.

> **Primary archetype: Tech Lead.** I lead the ranking team's technical
> direction, paired with EM Priya. Evidence from the last two quarters:
>   - Owned the technical design for the query-understanding refactor
>     (design doc `qu-v2-tdd`, reviewed by two peer staff and the Director).
>   - Unblocked three ICs on eval-pipeline flakiness; the fix propagated to
>     two sibling teams.
>   - Still shipping — ~20% of my commits land in the ranking service repo,
>     mostly on the retrieval-boundary code that only I and one other
>     person understand well.
>   - My 1:1 cadence with Priya is weekly; we co-author the quarterly
>     roadmap. That's the Tech Lead/EM pairing described in staffeng.com.
>
> **Secondary archetype: Solver (occasional).** Twice this year I was
> pulled off ranking to debug long-running training jobs for the
> foundation-model team. I spent ~4 weeks total on that. That is Solver
> work, but it is not my steady state — I did not seek more of it, and I
> would not describe myself as the on-call Solver for the org.
>
> **What I am *not* right now, and why it matters.** I am not an Architect.
> I do not own the direction of a technology area across teams; the ML
> Platform Staff owns the eval and training platforms. I am not a Right
> Hand; I do not have a standing working relationship with any VP+.
>
> **Risk of staying put.** The ranking team's domain is narrowing as the
> org centralises retrieval under a new platform team. If I don't widen my
> scope within two quarters, the Tech Lead role here shrinks to Senior+
> work. Candidate next step: pitch an Architect-flavoured charter for the
> retrieval-boundary (where I already have authority by proximity), with
> my EM's support.

### 2.3 Decision rationale

- **Why force a single primary?** The archetype is a *tool for
  prioritisation*. If you are "a bit of everything", you will say yes to
  every ask because every ask matches some archetype you claim. Picking
  one makes "no" available to you again.
- **Why also name a secondary?** Pure single-archetype answers tend to be
  aspirational ("I am an Architect") rather than descriptive. The secondary
  is where you *also* spend real time, even if you wish you didn't.
- **Why insist on evidence from the last two quarters?** Because the
  learner's self-image lags their work by about a year. Grounding the
  placement in commits, design docs, and calendar prevents them from
  claiming an archetype they left two years ago, or one they want but have
  not yet started doing.
- **Why name what they are *not*?** Negative space is usually where the
  next move comes from — if you're not an Architect but want to be, the
  gap between today's work and that archetype is the roadmap.

---

## Implementation

To apply this solution:

1. Pull two quarters of evidence before writing a word: design docs you
   owned, named projects, 1:1 cadences, incidents you led. If you cannot
   find concrete evidence for an archetype you want to claim, that is
   the signal — not a reason to claim it anyway.
2. Write the self-placement in the same first-person format shown in
   §2.2 and keep it to one page. Include the "what I am *not*" section;
   negative space is where the reviewer sanity-checks the claim.
3. Share the draft with your EM for a sanity-check read before treating
   it as settled. Expect them to challenge either the primary or the
   "not me" claim — both are useful signal.
4. Revisit in six months. The archetype you occupy is a lagging
   indicator; the point of the exercise is to catch drift early enough
   to steer.

---

## 3. Validation steps

A finished self-placement should pass all of these checks:

- [ ] Exactly one primary archetype is named.
- [ ] Exactly one secondary (or explicit "none — I only do primary work").
- [ ] Each claim is grounded in ≥ 2 pieces of concrete evidence from the
      last two quarters (design docs, incidents, named projects, 1:1
      cadences — not vibes).
- [ ] At least one archetype is named as *not* describing the learner,
      with a one-sentence reason.
- [ ] A named risk of remaining in the current primary archetype, plus a
      candidate next step.
- [ ] No "25% of each" / "it depends" cop-outs.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing placement is ≥ 2 on every row and ≥ 2
on **Commitment** specifically.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Archetype restatement** | wrong or missing | names them but confuses two | correct ML-flavoured descriptions | plus explicit note that archetypes are loci, not levels |
| **Commitment** | hedges across all four | names two primaries | one primary, one secondary | plus explicit "not me" for at least one |
| **Evidence quality** | none | vague ("I do a lot of design") | ≥ 2 named artefacts/projects per archetype claimed | plus evidence spans both shipped work and influence (docs, reviews) |
| **Honesty signal** | self-promoting only | neutral | includes work the learner wishes they did less of | plus names a time they tried an archetype and it didn't stick |
| **Next move** | missing | aspirational mood | concrete change with a sponsor / partner named | plus a tripwire (date or signal that would trigger the move) |

Reviewer heuristics:

- "I'm a Tech Lead / Architect hybrid" usually means Tech Lead with
  aspiration toward Architect. Push back and ask them to pick.
- "I'm a Right Hand" from someone who doesn't name the senior leader
  they're the Right Hand *of* is almost always wrong. The Right Hand
  archetype is defined by the specific sponsor relationship.
- Evidence that's all from the last four weeks is suspect — archetype
  placement is a two-quarter rolling view.

---

## 5. Common mistakes

- **Picking the archetype you want, not the one you do.** The exercise is
  descriptive first, prescriptive second. "I want to be an Architect" is
  fine as a *next move*; it is not a self-placement.
- **Treating Right Hand as a prestige slot.** Right Hand work is
  specifically scoped to one senior leader. Learners without a standing
  VP+ sponsor should not claim it.
- **Confusing "I work on a platform" with Architect.** A Platform Staff
  who leads one platform team is a Tech Lead, not an Architect. Architect
  is defined by **cross-team** direction-setting.
- **Treating Solver as a dumping ground for "I do varied work".** Solver
  is specifically the firefighter / parachute role. A varied workload that
  is largely planned work is not Solver — it's just a Tech Lead with
  multiple projects.
- **No negative space.** Learners who list what they are but never what
  they are *not* produce placements that read as marketing. Negative
  space is how the reviewer sanity-checks the claim.
- **Dropping "I'm all four".** This is the modal failure. Everything
  else in the module gets harder if the learner refuses to commit here.

---

## 6. References

- Will Larson, *Staff Engineer: Leadership Beyond the Management Track* —
  <https://staffeng.com/> and <https://lethain.com/staff-engineer/>.
  Source of the four archetypes (Tech Lead, Architect, Solver, Right
  Hand) used throughout this exercise.
- Will Larson, "Work on what matters" — <https://staffeng.com/guides/work-on-what-matters/>.
  Companion essay often cited alongside the archetype model; useful when
  learners confuse archetype with prestige.
- Tanya Reilly, *The Staff Engineer's Path* (O'Reilly) —
  <https://www.oreilly.com/library/view/the-staff-engineers/9781098118723/>.
  Complementary taxonomy (big-picture thinking / project leadership /
  levelling-up) that is compatible with but not identical to the
  four-archetype model.
- Learning file: `lessons/mod-401-staff-ml-role-scope/exercises/exercise-02-archetype-mapping-and-self-placement.md`
  (authoritative source for the exercise brief).
