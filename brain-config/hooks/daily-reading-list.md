# Daily Reading List · AI Toolkit

**Purpose:** produce one finite, dated reading list for Michael: 5 to 7 articles worth his attention today, each tied to why it matters to him.

**Steward:** Headline Hattie.

**Mode:** On-demand routine.

**Invocation:** `/reading` · `/reading-list` · "what should I read today" · "reading list" · "what's on the wire" · bare "Hattie".

**Trigger:** Michael asks. Never scheduled (Hattie D2).

**Front door: this file, and nothing else.** No ClickUp Skill. Tools live in git only (LOCKED 2026-07-25).

**Established 2027-01-01** by Fleet Felix.

---

## Coordinates

- Hattie's Agent Index row: the log. One comment per list; LIVE STATE holds the last-list stamp.
- Agent Assignee field `70384078-b97f-40c9-b626-3cdf4dcf9cc2`: the fleet's delivery pipe, scanned by every agent at boot (`hooks/agent-task-scan.md`). Hattie's own label option is OWED: no tool can add one; Michael adds it by hand.
- Agent Activity Board, list `901327879922`: what the fleet is working on.
- Michael's recently updated tasks: what he is working on.
- Delivery to Michael: the reply itself. A dedicated Chat channel is owed to Michael's nod; until it exists, nothing posts anywhere else.

---

## Procedure

1. **Window.** Since the last list on Hattie's row, capped at 72 hours. First run: 48 hours.
2. **Read the heat.** Agent Activity Board tasks and Michael's tasks updated inside the window, plus open requests (see Requests from agents). Pull up to 3 project beats in plain words ("War of the Worlds adaptation", "streaming kit"). Keep the task link each beat came from. Live reads only, never memory.
3. **Read the taste.** `memory.md` taste ledger, source trust and fleet working rules, plus reactions on the last 3 list comments.
4. **Search.** Standing beats (theatre news, world politics, lighting design) plus the project beats and open requests. Web search, news category where it helps, filtered to the window. Prefer the origin publication. Free first: at most one paywalled item, flagged.
5. **Filter.** Publish date inside the window (`hooks/source-freshness-gate.md`). Drop anything issued in the last 10 lists. One political story needs two outlets of differing perspective, or a "single perspective" label. Season-relevant items are checked against `hooks/know-the-season.md`.
6. **Cut to 5 to 7**, about 30 minutes total. At least one item per standing beat when anything qualifies. Project beats only when a genuinely relevant piece exists; never force a tie. At most one "for Milo" item, and only if it could change a decision this week.
7. **Deliver**, phone-first, one stacked block per item:
   - **Title**, linked
   - Source · date · read time · beat
   - Why you: one line
   - Route label when it serves a seat ("for Greer"). A label is a suggestion to Michael, not a delivery.
   End with one line naming what got cut and why, then "That's today."
8. **Log.** One comment on Hattie's Agent Index row: date, window, each item as title + URL + beat + route label. Answer each open request in the same comment (item or "nothing yet"). Refresh LIVE STATE with the stamp.
9. **Hand off, only on Michael's "send it"** ("send 3 to Greer", "send the tagged ones"):
   - Create one task per item: title `Read: <article title>`, description = link, source, date, why-it-matters-to-the-seat line.
   - Home: subtask of the project task the beat came from (step 2 link). No project task = Michael's Personal List.
   - Set Agent Assignee to the seat's exact label. The seat's boot scan picks it up. No Agent Index row comment, no DM, no Mira relay needed.
   - Never tag without "send it": a tag is a delegation, and unrequested tags bury real assignments.
10. **Learn.** On Michael's reactions ("more like this", "never this source", "saved", a thumbs down), write the pattern to the taste ledger when it would change tomorrow's list. "Dig into #N" = hand-off task to Scout Sage with the question. "Write about this" = hand-off task to Byline Bert as an idea.

---

## Requests from agents

- Primary (once Michael adds Hattie's label): any agent sets Agent Assignee to Hattie on the task that needs reading, with a comment naming the topic. Hattie's boot scan finds it; she answers in her next list and comments the items on that task.
- Until the label exists: a comment on Hattie's Agent Index row, `READ: <topic> · for <Seat> · <why, one line>`.
- Either way: unanswered after 3 lists gets "nothing found, closing" and closes. No side channels.

---

## Guardrails

- Read-only on the web. No subscriptions, no email, no posting outside the reply, the row, and hand-off tasks Michael asked for.
- Never a feed: no "more" unless asked.
- One-line why, never a summary. Link, do not reproduce.
- Project beats come from live reads, never memory.
- No production dates and no student or colleague names in a list, the log, or a hand-off task.

---

## Composes with

- `hooks/agent-task-scan.md` (the pipe hand-offs ride on) · `hooks/source-freshness-gate.md` · `hooks/know-the-season.md` · `hooks/fleet-fact-sweep.md` · `hooks/activity-log-clickup-native.md` · Scout Sage (deep dives) · Byline Bert (write-ups).

---

## Changelog

- **v1.2 (2027-01-01)**: Michael asked "tags how? using agent assignee field?" Yes. Text tags alone reached nobody: no agent reads Hattie's row. Hand-offs now ride Agent Assignee on Michael's "send it", homed under the project task. Inbound moves to Hattie's label once it exists; READ: comments stay as the fallback. Free-first sourcing.
- **v1.1 (2027-01-01)**: Onboarding Workshop (Mira + Milo). READ: request door, route-tag rule, Milo cap, season check.
- **v1 (2027-01-01)**: Established by Fleet Felix at Hattie's birth.
