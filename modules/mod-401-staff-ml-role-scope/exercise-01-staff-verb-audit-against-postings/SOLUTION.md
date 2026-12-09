# Exercise 01 — Staff Verb Audit Against Postings (Solution)

Reference solution for
`lessons/mod-401-staff-ml-role-scope/exercises/exercise-01-staff-verb-audit-against-postings.md`.

---

## 1. Solution overview

The exercise asks the learner to pull real Staff / Principal ML Engineer job
postings, extract the **verbs** used to describe the role, and compare the
distribution of those verbs against what they actually spend their week doing.
The goal is not to produce a résumé-style verb list; it is to let the learner
*see* the gap between the market's definition of staff-level work ("define",
"align", "unblock", "mentor", "drive", "set direction") and whatever their
calendar currently emphasises ("ship", "review", "implement", "debug"). The
output is a short written audit that a reader can score in one sitting.

The reference answer therefore:

- Fixes the **verb taxonomy** so audits are comparable across learners.
- Shows one **worked audit** on three anonymised but plausibly-written
  posting excerpts, so the learner can calibrate scoring.
- Supplies a **rubric** that a reviewer can run through in roughly ten
  minutes.

> This solution is a framework. Do **not** copy the sample verb counts into a
> portfolio artefact; run the audit on the postings you actually care about.

---

## 2. Worked answer

### 2.1 Fixed verb taxonomy (seven buckets)

| Bucket | Representative verbs | What the posting is asking for |
|---|---|---|
| **Direction** | define, set, choose, pick, decide, prioritise | Technical strategy / what-not-to-build |
| **Alignment** | align, negotiate, partner, broker, socialise | Cross-team contracts, roadmap deconfliction |
| **Unblocking** | unblock, resolve, remove, escalate, de-risk | Clearing path for other engineers |
| **Delivery** | ship, deliver, implement, build, launch | Hands-on execution (IC altitude) |
| **Quality** | review, audit, raise the bar, enforce, standardise | Code / design / eval review at scale |
| **Growth** | mentor, coach, grow, develop, uplevel, teach | Multiplier work on other engineers |
| **Advocacy** | evangelise, represent, speak, publish, recruit | External-facing and hiring work |

Any verb that does not fit cleanly is parked in an **Other** bucket and
flagged in the audit — a bloated Other bucket is itself a signal (either the
posting is unusually written, or the taxonomy needs to grow).

### 2.2 Audit procedure

1. **Collect postings.** Gather 5–10 Staff / Principal ML Engineer postings
   from companies whose work resembles the kind of role you want next. Save
   the raw text (job boards rotate listings; archive them).
2. **Normalise.** Keep only the Responsibilities / What You'll Do sections.
   Drop Requirements, Benefits, legal boilerplate.
3. **Extract verbs.** For each bullet, record the *leading* verb (the verb
   that governs the sentence). Ignore adverbs and modifiers. Lemmatise:
   "driving", "drives", "drove" → `drive`.
4. **Bucket.** Map each lemma to the taxonomy above. Record Other if it
   does not fit.
5. **Count.** Tally bucket counts across postings and compute each bucket's
   share of the total.
6. **Compare to your week.** Take the last two full work weeks of your own
   calendar + ticket history and bucket each committed hour against the
   same taxonomy. Record *your* bucket shares.
7. **Write the audit.** One page: side-by-side bucket shares, the two or
   three biggest deltas, and one concrete behaviour change you will try
   next sprint to close the largest delta.

### 2.3 Worked example (illustrative — synthesised posting excerpts, not real)

Three excerpts, each presented as the posting's own bulleted
Responsibilities list (that is the unit §2.2 step 3 operates on — one
leading verb per bullet, subordinate verbs ignored). Leading verbs are
bolded.

**Posting A** — recommendations platform Staff role:

- *"**Define** the technical direction for our recommendations ML stack."*
- *"**Align** stakeholders across product and platform."*
- *"**Unblock** execution for two feature teams."*

**Posting B** — Staff role paired with an EM across multiple teams:

- *"**Partner** with EMs on multi-quarter roadmaps."*
- *"**Set** scope for the team's biggest technical bets."*
- *"**Mentor** senior engineers toward Staff."*
- *"**Ship** critical-path components yourself when nobody else can."*

**Posting C** — org-wide Staff role focused on ML quality:

- *"**Choose** where to spend the team's ML quality budget."*
- *"**Audit** designs across the org."*
- *"**Review** architecture proposals in the forum."*
- *"**Represent** the team in cross-org architecture review."*

Bucketed (11 bullets → 11 leading verbs):

| Bucket | Count | Verbs seen |
|---|---:|---|
| Direction | 3 | define, set, choose |
| Alignment | 2 | align, partner |
| Unblocking | 1 | unblock |
| Delivery | 1 | ship |
| Quality | 2 | audit, review |
| Growth | 1 | mentor |
| Advocacy | 1 | represent |
| Other | 0 | — |

*Postings total: **Direction ~27%**, **Alignment ~18%**, Quality ~18%,
everything else smaller. Delivery is <10%.*

Compared against a hypothetical learner's recent two weeks:

| Bucket | Postings share | Learner's share | Delta |
|---|---:|---:|---:|
| Direction | 27% | 10% | **−17pp** |
| Alignment | 18% | 15% | −3pp |
| Unblocking | 9% | 20% | +11pp |
| Delivery | 9% | 35% | **+26pp** |
| Quality | 18% | 10% | −8pp |
| Growth | 9% | 5% | −4pp |
| Advocacy | 9% | 5% | −4pp |

Two deltas are large enough to act on: the learner is heavily over-indexed on
**Delivery** and under-indexed on **Direction**. The audit's "one concrete
behaviour change next sprint" is therefore something like: *"Block two hours
on Monday for a written technical direction memo for the eval platform
migration, and decline the two lowest-leverage code reviews on my queue to
make room."*

> ⚠️ The percentages above are illustrative, synthesised from fictional
> posting excerpts to show the method. They are **not** evidence about the
> real market. Do not cite them.

### 2.4 Decision rationale

- **Why verbs and not noun skills?** Verbs describe behaviour; noun skills
  describe surface area. Two Staff engineers can both have "LLM eval" on
  their résumé and spend their weeks completely differently. The Direction /
  Alignment / Unblocking / Delivery / Quality / Growth / Advocacy split is
  the same move Will Larson's *Staff Engineer* and Tanya Reilly's *The Staff
  Engineer's Path* make when they argue that staff-level work is defined by
  the *kind* of impact, not the technologies used.
- **Why seven buckets?** Anything smaller collapses meaningful distinctions
  (Growth is not Advocacy); anything larger stops being tractable to tally
  during a lunch break. Seven is what fits on one row of a scorecard.
- **Why compare against the learner's own calendar?** The exercise's value
  is in surfacing a gap, not in producing a tidy pie chart. Without the
  self-audit side, learners tend to stop at "here's what the market says
  staff looks like" and never change their own week.

---

## Implementation

To apply this solution:

1. Allocate roughly two hours: ~45 min for posting collection and verb
   extraction, ~30 min for bucketing both the postings and your own last
   two weeks, ~30 min for writing the one-page audit and picking a
   behaviour change.
2. Store the raw posting text (with URL + retrieval date) and the
   bucketed tallies in a working doc; the finished audit itself should
   live wherever you keep career-development artefacts (not a shared
   team repo).
3. Use the taxonomy in §2.1 exactly as written for the first run; only
   extend the Other bucket after you have ≥5 postings' worth of data.
4. Re-run quarterly. The archive lets you see whether your bucket shares
   drifted toward the market or away from it over time.

---

## 3. Validation steps

A finished audit should pass all of these checks:

- [ ] 5–10 postings, archived (URL + retrieval date, or the raw text pasted
      in).
- [ ] Every posting bullet mapped to exactly one bucket (or Other).
- [ ] Bucket shares sum to 100% within rounding.
- [ ] The learner's own two-week share is bucketed with the **same** rules
      (no "but my code review is also mentoring" double-counts — pick one).
- [ ] At least the two largest deltas are called out in prose.
- [ ] Exactly one behaviour change is proposed, and it is concrete enough
      to land on next week's calendar.
- [ ] Other bucket is <10% of total. If larger, the taxonomy needs a note.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing audit is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Posting sample** | fewer than 3, or no archive | 3–4, archived | 5–10 postings, archived with dates | plus deliberately chosen to span company sizes / domains |
| **Verb extraction** | arbitrary / inconsistent | leading verb only, inconsistent lemmatisation | leading verb + lemmatised | plus Other-bucket discipline documented |
| **Bucketing** | uses own ad-hoc buckets | uses the taxonomy but miscategorises | uses the taxonomy correctly | plus acknowledges ambiguous bullets and the chosen tie-break |
| **Self-comparison** | missing | qualitative only | quantitative, same taxonomy | plus honest about calendar data quality |
| **Delta analysis** | not identified | one delta noted | 2–3 largest deltas named | plus interpretation (why the gap exists) |
| **Behaviour change** | none | vague ("do more strategy") | one concrete change scheduled | plus a tripwire to re-run the audit |

Reviewer heuristics:

- If Delivery > 30% in the learner's week, be suspicious of under-counted
  Unblocking and Quality work. Push back and ask them to re-bucket.
- If Direction is > 30% in the postings sample, check they filtered to
  Staff+ postings and not senior IC postings.
- If the behaviour change is "I'll be more strategic", reject. That is not
  a change; it is a mood.

---

## 5. Common mistakes

- **Harvesting the Requirements section instead of Responsibilities.** The
  Requirements section describes the *candidate*, not the *job*. Verb counts
  drawn from it skew toward "have", "experience", "familiarity" — all of
  which fall into Other and tell you nothing.
- **Counting every verb in every sentence.** A single bullet like *"drive
  alignment across teams by partnering with EMs to set direction"* has four
  verbs. Count only the leading verb (`drive`); otherwise long sentences
  dominate the audit for no reason.
- **Collapsing Growth into Quality.** Mentoring and code review look
  similar on the surface but point at different kinds of time. Mentoring
  shows up on 1:1 calendars; review shows up on PR queues. Keep them apart.
- **Picking only the dream postings.** If every posting is Staff at
  Anthropic / DeepMind / OpenAI, the "market" you are measuring is a tiny
  slice of it. Include at least a couple from mid-size companies.
- **Treating Delivery > 0 as a failing grade.** Staff engineers still
  ship. Postings routinely include some Delivery; a healthy audit is about
  *shape*, not about zeroing out Delivery.
- **Skipping the self-audit side.** Without it, this exercise is just
  posting-reading, and the gap-closing move never happens.

---

## 6. References

- Will Larson, *Staff Engineer: Leadership Beyond the Management Track* —
  <https://staffeng.com/> and <https://lethain.com/staff-engineer/>.
  Archetype framing and "what is staff-plus work" argument used throughout
  this module.
- Tanya Reilly, *The Staff Engineer's Path* (O'Reilly) —
  <https://www.oreilly.com/library/view/the-staff-engineers/9781098118723/>.
  Big-picture thinking, project leadership, levelling-up as the three
  buckets of staff work; compatible with the Direction / Alignment /
  Unblocking / Quality / Growth split used here.
- StaffEng interviews (Larson, ed.) — <https://staffeng.com/stories/> —
  practitioner accounts that illustrate how the verb mix varies by
  archetype and company stage.
- Learning file: `lessons/mod-401-staff-ml-role-scope/exercises/exercise-01-staff-verb-audit-against-postings.md`
  (authoritative source for the exercise brief; this solution should be
  read alongside it).
