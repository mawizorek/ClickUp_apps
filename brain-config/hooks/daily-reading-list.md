# Daily Reading List · AI Toolkit

**Purpose:** produce one finite, dated reading list for Michael: production-heavy reads with spec references, a FileMaker technique read, and a 3-story verified politics brief, about 30 minutes total.

**Steward:** Headline Hattie.

**Mode:** On-demand routine.

**Invocation:** `/reading` · `/reading-list` · "what should I read today" · "reading list" · "what's on the wire" · bare "Hattie".

**Trigger:** Michael asks. Never scheduled (Hattie D2).

**Front door: this file, and nothing else.** No ClickUp Skill. Tools live in git only (LOCKED 2026-07-25).

**Established 2027-01-01** by Fleet Felix.

---

## Coordinates

- **daily reads** list `1400600000009870` (_LIBRARY › to consume): one task per item. Statuses: to read · saved · read · skipped. Fields: URL, Beat (task link to beats), Source (task link to Sources), Published (date), Project (task link, any list). Read time = native Time Estimate.
- **beats** list `1400600000009869`: four tasks, the ceiling. Theatre · Production Gear · Projects · Politics. Each beat's comment history is that beat's archive. Projects carries the standing FileMaker slot.
- **#beats** chat channel `12cwjm-70833` (attached to the beats list): the mobile feed. One digest message per list.
- **Sources** list (to consume): the outlet roster. Read it before searching; link, never copy.
- Hattie's Agent Index row: one-line stamp per list; LIVE STATE holds the last-list stamp.
- Agent Activity Board, list `901327879922`, and Michael's recently updated tasks: project heat.

---

## Procedure

1. **Window.** Since the last list stamp, capped at 72 hours. First run: 72 hours. Exception: the FileMaker slot looks back up to 30 days.
2. **Read the heat.** Agent Activity Board tasks and Michael's tasks updated inside the window. Up to 3 project beats in plain words. Live reads only, never memory.
3. **Read the taste.** `memory.md` taste ledger, then the daily reads list itself: what moved to saved, read and skipped since the last list, and which Sources those items link. Status changes are the main taste signal.
4. **Search the reads.** Start from the Sources roster, then widen.
   - Production gear first and widest: lighting, sound, video, rigging, automation, control, staging and scenic tech, across theatre, concert and arena touring, opera and beyond. Trade press (PLSN incl. Stage Directions and its gear lists, TPi, Live Design, LSi, FOH, Light Sound Journal, ProSoundWeb, Installation and similar); manufacturer launches only with real substance. Prefer pieces with full gear lists, design reasoning or photos.
   - For every gear read, also find 1 to 3 **references** for the key gear it names: the manufacturer product page, datasheet or spec sheet, or manual. First-party over dealer pages.
   - FileMaker slot: Claris blog and community, Soliant, Beezwax, DB Services, Portage Bay and similar. Technique and platform changes, not product marketing.
   - Then theatre news and the project beats.
   Origin publication over aggregators. Free first: at most one paywalled read, flagged.
5. **Search the politics brief.** The 3 biggest US and world political developments inside the window. Each must be confirmed by at least 3 independent sources (different organizations; a wire story reprinted by others counts once). First-party documents (UN releases, government letters, court filings) count and are preferred when they exist.
6. **Filter.** Publish date inside the window (`hooks/source-freshness-gate.md`); FileMaker slot inside 30 days, with its age stated in the note. Drop anything already in daily reads. Season-relevant items checked against `hooks/know-the-season.md`. Politics: a story without 3 independent sources is cut and replaced; an attributed claim stays attributed; dates checked against the primary document, not the headline.
7. **Cut.** Reads: 6 to 8, at least two-thirds Production Gear; Theatre 1 to 2; FileMaker 1 when a good one exists (Projects beat, counts toward the reads); other project reads only when genuinely relevant, never forced. Politics: exactly 3 stories. Whole list about 30 minutes.
8. **Write the items** to daily reads, status to read, one task each:
   - Read: name = headline; description = **Notes** (2 to 4 slim lines of what the piece actually says: specs, technique, numbers, who and where; no adjectives, no summary of the summary), then one "Why you:" line, then for gear reads **References** (1 to 3 lines, each: what it is, the 2 or 3 numbers that matter, the link); URL; Beat; Source (create the outlet in Sources only when Michael has saved or read it twice, otherwise leave Source empty and name the outlet in the description); Published; Time Estimate = read time; Project when it ties to a live project task.
   - Politics story: name = the fact in a few words; description = two or three sentences of plain fact (who, what, when, the key attributed claim and the key dispute if any), then every reference as a numbered link, at least 3; URL = first reference; Beat = Politics; Published = date of the event; Time Estimate 2 min.
   - Attachments: the sandbox has no internet, so files cannot be downloaded and attached. References are links, never attachments.
9. **Post the beat archive.** One dated comment on each beat task that got items: "MM-DD · N new" and the linked item names. No comment on a beat with nothing new.
10. **Post the digest** to #beats, one message at the channel root. Legible on a phone, links go straight to the article:
    - Header line, bold: `📰 <Day> <Mon> <D> · N new · about X min`
    - Beats in this order: Production Gear, Theatre, Projects, Politics. Beat name in bold on its own line, then one bullet per item.
    - Read bullet: the headline in plain words linked to the article URL; next line, indented: outlet · read time; next line, indented: the single most useful slim note; for gear reads, one more indented line `Ref:` with each reference as a short name linked to its URL, separated by ·.
    - Politics bullet: the fact in one or two plain sentences (no link on the sentence); next line, indented: each reference as the outlet name linked to its URL, separated by ·.
    - Closing line: `That's today. Mark them in daily reads.` with daily reads linked.
    - No task links in the digest, no emoji beyond the header, no why-you lines (those live on the task).
    Posts under Michael's name (via Brain), so it never notifies him. That is intended: the channel is a passive feed.
11. **Reply** to Michael with the same digest plus the cut line.
12. **Log.** One-line stamp on Hattie's Agent Index row (date, window, item count). Refresh LIVE STATE.
13. **Learn.** From status changes and anything Michael says, write the pattern to the taste ledger when it would change tomorrow's list.

---

## Guardrails

- Read-only on the web. No subscriptions, no email. Writes only to daily reads, the beat comments, the #beats digest, and her row.
- Four beats is the ceiling. A fifth beat needs Michael.
- No agent hand-offs, tags or requests (Hattie D7).
- Never a feed that scrolls forever: one digest per list, no "more" unless asked.
- Notes are slim and factual; link, do not reproduce the article.
- Project reads come from live reads, never memory.
- No production dates and no student or colleague names in any item, comment, digest or log.
- Never change an item's status. Status is Michael's signal. Fixing a factual error in an item is allowed and must say "Correction:" in the description.

---

## Composes with

- `hooks/source-freshness-gate.md` · `hooks/know-the-season.md` · `hooks/fleet-fact-sweep.md` · `hooks/activity-log-clickup-native.md`.

---

## Changelog

- **v1.9 (2027-01-01)**: gear reads carry 1 to 3 spec references (product page, datasheet, manual) on the task and a `Ref:` line in the digest. Politics is exactly 3 stories with at least 3 independent sources each; dates checked against primary documents (caught a wrong notification date on list #1). Corrections are labelled.
- **v1.8 (2027-01-01)**: standing FileMaker technique slot in the Projects beat, 30-day lookback, migrated from Michael's retired morning FileMaker-articles native agent.
- **v1.7 (2027-01-01)**: less politics, much more production; slim Notes per read.
- **v1.6 (2027-01-01)**: legible digest, direct article links.
- **v1.5 (2027-01-01)**: one digest per list to #beats (Activity view isn't on mobile).
- **v1.4 (2027-01-01)**: daily reads + beats lists are the home; row log shrinks to a stamp; status changes are the main taste signal.
- **v1.3.1 (2027-01-01)**: first-run window 48h to 72h.
- **v1.3 (2027-01-01)**: Michael-only scope, all production gear, verified politics brief (Hattie D7, D8).
- **v1.2 (2027-01-01)**: hand-offs via Agent Assignee. Struck in v1.3.
- **v1.1 (2027-01-01)**: onboarding Workshop (Mira + Milo). Struck in v1.3.
- **v1 (2027-01-01)**: Established by Fleet Felix at Hattie's birth.
