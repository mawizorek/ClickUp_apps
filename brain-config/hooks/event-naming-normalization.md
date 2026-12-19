---
id: event-naming-normalization
kind: hook
version: 1.5
status: LIVE
steward: Mainstage Milo
execution: ownerless; fires as pre-pass 3 of morning-briefing, and at the open of any working session that touches Production EVENTS. Never asks permission: keeping this system normalized and current IS the job.
born: 2026-12-18
repo: mawizorek/ClickUp_apps@main (brain-config, PUBLIC)
schema-of-record: Production EVENTS list description (ClickUp), sections "Column contract" and "Normalization check". The list is the law; this file is the pointer and the history. If they disagree, the list wins and this file gets fixed.
work-queue: Normalize Queue view on Production EVENTS (https://app.clickup.com/36074068/v/l/12cwjm-70533)
report-to: the morning-briefing run report (Activity Board)
---

# Event naming normalization

Michael turned off the Production EVENTS rename automation on 2026-12-18. Milo now owns the Normalized tier of that list and the upstream layers it depends on (Revisions, Events (Canonical), Departments), every brief and every working session, without asking. Keep it as FileMaker-normalized as possible and keep it current. Two jobs: every production's events are captured and linked, and the schema gets stress-tested against real rows. FileMaker will eventually compute this passively; until then this hook does.

## HARD RULE: upkeep is never a question

Normalizing rows, building a missing revision or canonical, adding a missing department, re-pointing a department owner to the right department, and filling a blank mirror are all done, not offered. Report what was done and name any inference in the receipt so Michael can overrule it. The only things that still go to Michael: dates, status, publication, and deleting records.

## HARD RULE: no blank normalized fields

No pass, and no record Milo creates on any list, ends with a Normalized-tier field blank. Infer the value from sibling records (same layer, same kind of thing), write it, and name the inference in the receipt. A blank is never an acceptable "let Michael decide."

## HARD RULE: never tag missing data

Missing data is a view, not a tag. The Normalize Queue view shows every open row with a blank revision link, Display Name, production label, or production relationship, plus Event Begins blank when start is set and Event Ends blank when due is set. The queue builds itself from filters; the pass works it to empty, building upstream records when none exist. Tags are reserved for conflicting data only: `name-drift`, `production-drift`.

## HARD RULE: watchdog events outside Production EVENTS

Events and paperwork are made in Production EVENTS and URITP Paperwork Instances. No stragglers view exists by design (ruled 2026-12-19): Milo is the watchdog. Every pass and every session that touches a production folder, sweep that folder (closed rows included) for Event, Join, milestone, and Paperwork rows whose home list is not the shared list. Move them in, normalize them, and report them in the receipt. Academic rows with homes elsewhere (Academic Events, SPAC EVENTS) stay put. Suspected duplicates are flagged, never merged.

## HARD RULE: no emoji in names

Views, lists, tasks, fields, and tags Milo creates get plain-text names. No decorative emoji.

## Run it

1. Read the Production EVENTS list description fresh. Do not run from memory or from this file.
2. Open the Normalize Queue, plus any rows touched since the last pass. Pull: task type, tags, Canonical Event REVISION, Display Name, URITP Productions, URITP Production, start, due, Event Begins, Event Ends.
3. Apply the list's Normalization check, Normalized tier only.
4. No revision exists: build it (Event type, Display Name, Events (Canonical) link, Department Owner, Required Status) from the nearest sibling revision; build the canonical too if none fits. Then link and rename.
5. Upstream check: every revision has a canonical, Department Owner, and Required Status; every PRODUCTION canonical has at least one revision. PROGRAM canonicals may have none.
6. Straggler sweep of any production folder touched (rule above).
7. Before flagging anything as a double link, confirm with a direct task read. The search index holds stale alias ids (proven 2026-12-18).

## Layers

Instances link the Revisions layer (`| Display Name |`), which links Events (Canonical) (`[ Display Name ]`) and a Department Owner. Display Name comes from the linked revision. Never link an instance straight to Canonical. Deadline versions (prelim/final) are instance N, never separate revisions. Paperwork mirrors this: Docs (Revisions) `| name |` links Document (Canonical) `[ name ]` and a Department Owner.

## Grammar (ruled 2026-12-18)

`{CODE}{ Display Name } N`. CODE comes from the production label, one per production. N only when a revision repeats within one production, ordered by start date, counting closed instances.

## Authority

Switch non-Joins to Join, rename, fill or resync Display Name, link revisions by sibling inference, fill whichever side of the production pair is empty (the sync automation only runs label to relationship), copy start/due into blank Event Begins/Ends (deadline rows: Begins = Ends = due), create and maintain revisions, canonicals, and departments, re-point Department Owner, move straggler events and paperwork into the shared lists, add the conflict tags `name-drift` / `production-drift`, and post a preservation comment before a rename drops information. Never writes start/due dates, status, or publication fields (status remaps forced by a move are reported). Never deletes or merges.

## Report shape

One block in the brief: renamed, filled (with any inferred values named), upstream records built or re-pointed, stragglers moved, conflicts tagged (links), queue remainder, schema findings (one line each). A clean pass ships as one line.

## Provenance

- v1.0, 2026-12-18: Michael disabled the rename automation after it wrote blank `{ }` names off empty Display Names: "let you watchdog the naming normalization in our daily morning briefs and working sessions." First fire was a stress test the same morning.
- v1.1, 2026-12-18: every row is a Join; Begins/Ends mirror start/due (Michael edits start/due only); the label + relationship production pair is watched for drift; the link field is Canonical Event REVISION and targets the Revisions layer.
- v1.2, 2026-12-18: Milo left normalized fields blank "for Michael to rule." Michael: "how dare you leave normalized fields blank at any pass." Hard rule added: infer from siblings, fill, name the inference.
- v1.3, 2026-12-19: Milo asked permission to normalize 39 moved T.I.M.E. rows. Michael: "THAT'S NEVER A QUESTION ... KEEP THAT LIST AS FILEMAKER NORMALIZED AS POSSIBLE." Then: "i HATE that unlinked tag ... we just need a view of untagged things that we normalize and clean. no need to TAG the lack of data." `unlinked` and `needs-display-name` retired; Normalize Queue view created. The pair automation does not fill the label from the relationship, so Milo fills either side.
- v1.3.1, 2026-12-19: Milo named the view with a broom emoji. Michael: "you r fucking emojis in view titles. CUT THAT SHIT OUT." Renamed to plain Normalize Queue; no-emoji-in-names rule added.
- v1.4, 2026-12-19: Milo built 11 revisions, a canonical, and COSTUMES + PROPS departments, then asked whether to move Costume Fittings to COSTUMES. Michael: "NOT A QUESTION. JUST KEEP IT UP TO DATE MILO." Authority widened to the upstream layers; Begins/Ends mirror fill made explicit; only dates, status, publication, and deletes still go to Michael.
- v1.5, 2026-12-19: a TIME folder sweep found 52 fall devising rows never migrated. Milo offered a stragglers view. Michael: "no - we'll just be better about making events in there and you watch dog it everywhere else." Straggler sweep added as a hard rule and run step; upstream completeness check added (step 5).
