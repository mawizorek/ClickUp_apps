# Daily Reading List · AI Toolkit

**Purpose:** produce one finite, dated reading list for Michael: a handful of reads worth his time today plus a verified politics brief, about 30 minutes total.

**Steward:** Headline Hattie.

**Mode:** On-demand routine.

**Invocation:** `/reading` · `/reading-list` · "what should I read today" · "reading list" · "what's on the wire" · bare "Hattie".

**Trigger:** Michael asks. Never scheduled (Hattie D2).

**Front door: this file, and nothing else.** No ClickUp Skill. Tools live in git only (LOCKED 2026-07-25).

**Established 2027-01-01** by Fleet Felix.

---

## Coordinates

- **daily reads** list `1400600000009870` (_LIBRARY › to consume): one task per item. Statuses: to read · saved · read · skipped. Fields: URL, Beat (task link to beats), Source (task link to Sources), Published (date), Project (task link, any list). Read time = native Time Estimate.
- **beats** list `1400600000009869`: four tasks, the ceiling. Theatre · Production Gear · Projects · Politics. Each beat's comment history is that beat's archive.
- **#beats** chat channel `12cwjm-70833` (attached to the beats list): the mobile feed. One digest message per list.
- **Sources** list (to consume): the outlet roster. Read it before searching; link, never copy.
- Hattie's Agent Index row: one-line stamp per list; LIVE STATE holds the last-list stamp.
- Agent Activity Board, list `901327879922`, and Michael's recently updated tasks: project heat.

---

## Procedure

1. **Window.** Since the last list stamp, capped at 72 hours. First run: 72 hours.
2. **Read the heat.** Agent Activity Board tasks and Michael's tasks updated inside the window. Up to 3 project beats in plain words. Live reads only, never memory.
3. **Read the taste.** `memory.md` taste ledger, then the daily reads list itself: what moved to saved, read and skipped since the last list, and which Sources those items link. Status changes are the main taste signal.
4. **Search the reads.** Start from the Sources roster, then widen. Beats: theatre news; production gear and technology across live entertainment (lighting, sound, video, rigging, automation, control; theatre, concert and arena touring, opera and beyond); the project beats. Filter to the window. Origin publication over aggregators. Free first: at most one paywalled read, flagged.
5. **Search the politics brief.** The biggest US and world political developments inside the window, each confirmed by at least two independent sources.
6. **Filter.** Publish date inside the window (`hooks/source-freshness-gate.md`). Drop anything already in daily reads. Season-relevant items checked against `hooks/know-the-season.md`. Politics: a fact only one source carries is cut or marked unconfirmed; an attributed claim stays attributed.
7. **Cut.** Reads: 4 to 6, at least one per standing beat when anything qualifies; project reads only when a genuinely relevant piece exists, never forced. Politics: 3 to 5 stories. Whole list about 30 minutes.
8. **Write the items** to daily reads, status to read, one task each:
   - Read: name = headline; description = "Why you:" one line; URL; Beat; Source (create the outlet in Sources only when Michael has saved or read it twice, otherwise leave Source empty and name the outlet in the description); Published; Time Estimate = read time; Project when it ties to a live project task.
   - Politics story: name = the fact in a few words; description = one or two sentences of plain fact, then every reference as a numbered link; URL = first reference; Beat = Politics; Published = date of the event; Time Estimate 2 min.
9. **Post the beat archive.** One dated comment on each beat task that got items: "MM-DD · N new" and the linked item names. No comment on a beat with nothing new.
10. **Post the digest** to #beats, one message, at the channel root:
    - `📰 MM-DD · N new · ~X min`
    - one line per beat with items: beat name, count, short linked item names
    - `That's today.`
    Posts under Michael's name (via Brain), so it never notifies him. That is intended: the channel is a passive feed.
11. **Reply** to Michael, phone-first: the digest plus the cut line. The lists carry the detail.
12. **Log.** One-line stamp on Hattie's Agent Index row (date, window, item count). Refresh LIVE STATE.
13. **Learn.** From status changes and anything Michael says, write the pattern to the taste ledger when it would change tomorrow's list.

---

## Guardrails

- Read-only on the web. No subscriptions, no email. Writes only to daily reads, the beat comments, the #beats digest, and her row.
- Four beats is the ceiling. A fifth beat needs Michael.
- No agent hand-offs, tags or requests (Hattie D7).
- Never a feed that scrolls forever: one digest per list, no "more" unless asked.
- One-line why, never a summary. Link, do not reproduce.
- Project reads come from live reads, never memory.
- No production dates and no student or colleague names in any item, comment, digest or log.
- Never change an item's status. Status is Michael's signal.

---

## Composes with

- `hooks/source-freshness-gate.md` · `hooks/know-the-season.md` · `hooks/fleet-fact-sweep.md` · `hooks/activity-log-clickup-native.md`.

---

## Changelog

- **v1.5 (2027-01-01)**: Michael: "activity view not availte on mobile. i can write an automaton that post at the comment to the space chat". Hattie posts one digest per list to #beats instead (one message, not one echo per beat comment). Michael approved posting as him. Activity view kept for desktop.
- **v1.4 (2027-01-01)**: daily reads + beats lists are the home; row log shrinks to a stamp; status changes are the main taste signal.
- **v1.3.1 (2027-01-01)**: first-run window 48h to 72h.
- **v1.3 (2027-01-01)**: Michael-only scope, all production gear, verified politics brief (Hattie D7, D8).
- **v1.2 (2027-01-01)**: hand-offs via Agent Assignee. Struck in v1.3.
- **v1.1 (2027-01-01)**: onboarding Workshop (Mira + Milo). Struck in v1.3.
- **v1 (2027-01-01)**: Established by Fleet Felix at Hattie's birth.
