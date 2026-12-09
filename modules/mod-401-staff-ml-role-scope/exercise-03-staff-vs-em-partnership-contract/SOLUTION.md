# Exercise 03 — Staff / EM Partnership Contract (Solution)

Reference solution for
`lessons/mod-401-staff-ml-role-scope/exercises/exercise-03-staff-vs-em-partnership-contract.md`.

---

## 1. Solution overview

The exercise asks the learner to write a **partnership contract** between
themselves (Staff ML IC) and their Engineering Manager — a short document
that both people sign, that says who decides what, how they communicate,
and how they will handle conflict before it happens. The point is not the
artefact; it is the *conversation* that produces it. Teams in which the
Staff and the EM have never explicitly discussed decision rights almost
always re-litigate the same disagreement every quarter.

The reference answer therefore:

- Provides a **fill-in template** for the contract.
- Walks through one **worked example** with representative decisions.
- Supplies a **rubric** that a reviewer can use in a 1:1 with the pair.

This is a design exercise; the deliverable is a short written document,
not code.

---

## 2. Worked answer

### 2.1 Contract template

```
# Staff / EM Partnership Contract — <team name>

Between:  <IC name, Staff ML Engineer>
          <EM name, Engineering Manager>
Starting: <date>
Review:   <date, typically next quarter kickoff>

## 1. Decision rights (RACI-flavoured)

| Decision                       | Staff IC | EM | Notes |
|--------------------------------|----------|----|-------|
| Technical direction of the team|   D      | C  |       |
| Headcount, hiring loop design  |   C      | D  |       |
| Who works on what this quarter |   C      | D  | IC advises on fit; EM owns |
| Project technical design       |   D      | I  |       |
| "Should we take on this ask"   |   R      | R  | joint decision, escalate if stuck |
| Performance review inputs       |   C      | D  | IC provides calibration data |
| On-call rotation & policy      |   C      | D  |       |
| Which eval signals we ship on  |   D      | C  |       |
| When to ship / revert          |   D      | I  |       |
| Headcount spend decisions      |   I      | D  |       |

D = Decides, R = Recommends (joint), C = Consulted, I = Informed.

Any decision not listed here defaults to: raise it in the next 1:1; if it
blocks work before then, the person closer to the problem decides and
backfills the other within 24h.

## 2. Operating cadence

- 1:1: weekly, <day/time>, <IC owns the agenda / EM owns the agenda — pick>.
- Roadmap: co-authored, reviewed at the start of each quarter.
- Written async update: <who writes, where, how often>.

## 3. Communication norms

- Disagreements go to the next 1:1 first, not Slack, not standup.
- Either person can call a "we need to decide this now" synchronous
  meeting; the other guarantees availability within 24h.
- Neither person surprises the other in a public forum (planning meetings,
  all-hands, promo calibrations).
- The IC is the public face of technical direction; the EM is the public
  face of staffing and prioritisation.

## 4. Conflict protocol

1. First attempt: next 1:1.
2. Second attempt: joint doc, each writes their position, pair of trusted
   peer reviewers reads before the follow-up 1:1.
3. Escalation: to the Director / Director's skip. Both parties attend.
   Neither escalates without telling the other first.

## 5. Specific gotchas for this team

- <A sentence per known friction point: e.g., "Research team routinely
  reaches out to IC directly for eval support; IC loops EM in on anything
  that will cost > 1 week.">

## 6. Review

We review this contract at <date>. Earlier if (a) either of us changes
role, (b) a conflict required escalation, (c) team scope changes
materially.

Signed:  <IC>, <EM>, <date>
```

### 2.2 Worked example — one decision, resolved

Scenario: *The research team asks for a new offline eval harness. It will
cost one engineer-quarter. The ranking team has three commitments already
on the quarterly roadmap.*

Applying the contract:

- **Technical direction** of the eval harness: IC *decides* (row 1 of §1).
  The IC says yes to the feature, no to the proposed architecture (it
  reuses a deprecated internal library), and counter-proposes a thin
  adapter.
- **Who works on it this quarter**: EM *decides* (row 3). The EM says no
  to doing it in this quarter — ranking cannot absorb another engineer-
  quarter — and proposes slotting it to the next one.
- **Should we take on this ask at all**: joint (row 5). IC and EM agree
  to yes-next-quarter, with the IC drafting a one-page technical sketch
  now so the research team can plan.
- **Communication**: the IC does not go to the research team and say
  "sure, we'll do this" (would undercut the EM on staffing). The EM does
  not go and say "fine but you'll get whatever architecture we pick"
  (would undercut the IC on direction). They respond jointly, in writing.

This is the shape of a healthy pairing: both people say the thing only
they can say, and neither says the thing only the other can say.

### 2.3 Decision rationale

- **Why a written contract at all?** Because partnership is a *recurring*
  negotiation. A contract makes the easy questions ("who signs off on
  this design?") instant and reserves the 1:1 for the hard ones.
- **Why RACI-flavoured, not pure RACI?** Pure RACI gets argued over for
  weeks. Four columns (Decides / Recommends / Consulted / Informed) is
  enough to make the common failure modes impossible: a decision with
  two Deciders, a decision with no Decider.
- **Why a specific row for "should we take on this ask"?** This is the
  highest-friction decision in most Staff/EM pairings. Making it
  explicitly joint — with a tie-break rule — prevents the pattern where
  the IC commits to work the EM has to staff.
- **Why schedule a review?** Because teams change. A contract that was
  right at Q1 may be wrong at Q3 when the team doubles in size or the
  scope shifts. A review date forces re-examination before friction
  shows up as a performance signal.

---

## Implementation

To apply this solution:

1. Book a 60–90 minute working session with your EM; do not write the
   contract alone. The conversation is the deliverable; the document is
   the receipt.
2. Fill in the template together, row by row. Expect two or three rows
   to generate real disagreement — those are the rows the contract is
   paying for, so slow down on them rather than papering over.
3. Both parties sign and store a copy somewhere both can find it (shared
   drive, team wiki, 1:1 doc). Put the review date on both calendars;
   without the calendar event the review will not happen.
4. Re-open earlier than the scheduled review if any of the tripwires in
   §6 of the template fire (role change, escalated conflict, team-scope
   change). The contract is cheap to amend and expensive to ignore.

---

## 3. Validation steps

A finished contract should pass all of these checks:

- [ ] Both people's names, the start date, and the review date are
      filled in.
- [ ] Decision table has ≥ 8 rows. Every row resolves unambiguously:
      either exactly one Decider (D), or — for the joint rows below —
      a Recommends / Recommends pair with an explicit tie-break in the
      Notes column (e.g., "escalate to <named role> if stuck").
- [ ] At least one row is explicitly joint (a Recommends / Recommends
      pair with a tie-break).
- [ ] An operating cadence is named with a specific day/time.
- [ ] Communication norms include at least one rule about public
      forums (standup, all-hands, promo).
- [ ] A conflict protocol exists with at least two steps before
      escalation.
- [ ] A review date is set within the next two quarters.
- [ ] Both parties have actually read and acknowledged it (signatures
      or equivalent). Unread contracts are worse than no contract.

---

## 4. Rubric / review checklist

Score each dimension 0–3; a passing contract is ≥ 2 on every row.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| **Decision table** | missing or <5 rows | has rows, has ambiguous Deciders | 8+ rows, one Decider each, joint rows handled | plus team-specific rows beyond the template |
| **Operating cadence** | no 1:1 scheduled | 1:1 only | 1:1 + roadmap cadence + async update | plus explicit owner for each |
| **Communication norms** | none | general ("be respectful") | includes rule about public forums | plus explicit rule about who is the public face of what |
| **Conflict protocol** | none | "we'll talk about it" | ≥ 2 steps + escalation path | plus a rule that neither escalates without telling the other |
| **Team-specific gotchas** | none | listed but generic | 2+ named frictions for *this* team | plus a plan for each |
| **Review** | not scheduled | vague ("quarterly maybe") | specific date within 2 quarters | plus explicit tripwires that trigger earlier review |

Reviewer heuristics:

- A contract where every row is "joint" is a contract that will not
  resolve any disagreement. Push back.
- A contract with no "gotchas" section is a contract written by two
  people who are not actually working together yet. Ask for examples.
- If the IC owns every technical row and the EM owns every people row,
  that's a reasonable default — but ask whether the IC is involved at
  all in performance signals for the team, because they should be.

---

## 5. Common mistakes

- **Decision rows with two Deciders.** The most common failure. If both
  sign off on technical direction, both can veto, which means nothing
  ships. Pick one.
- **Omitting the "should we take on this ask" row.** Or hiding it inside
  "roadmap planning". It deserves its own row; it's where most Staff/EM
  friction lives.
- **No review date.** The contract becomes a time capsule. Six months
  later nobody remembers what it said.
- **Writing it alone and emailing it for signature.** The *conversation*
  is the point. If the contract was written alone, it will miss the
  disagreements only the pair can surface.
- **Treating it as HR / policy.** It is not. It is a working agreement
  between two people. Do not legalistic-ise it; keep it under two pages.
- **No team-specific gotchas section.** Without it, the contract is a
  generic template. The gotchas are what make it *your* contract.
- **Over-indexing on titles.** "Staff decides architecture, EM decides
  people" is the starting point, not the whole table. Many decisions
  (eval criteria, on-call policy, which eval signals block launch) are
  genuinely shared and benefit from being thought through.

---

## 6. References

- Will Larson, *Staff Engineer* — <https://staffeng.com/> and
  <https://lethain.com/staff-engineer/>. The Staff / EM pairing is a
  recurring theme; several of the interviews describe explicit working
  agreements.
- Lara Hogan, *Resilient Management* — <https://larahogan.me/management-book/>.
  Source of the "operating agreement" / "manager README" genre this
  exercise borrows from.
- Lara Hogan, "Questions for Our First 1:1" — <https://larahogan.me/blog/first-one-on-one-questions/>.
  Practical prompts that pair naturally with the contract template in §2.1.
- Camille Fournier, "The Manager's Path" discussion of IC/manager
  partnerships — <https://www.oreilly.com/library/view/the-managers-path/9781491973882/>.
  Useful counterpart reading for the EM side of this contract.
- Learning file: `lessons/mod-401-staff-ml-role-scope/exercises/exercise-03-staff-vs-em-partnership-contract.md`
  (authoritative source for the exercise brief).
