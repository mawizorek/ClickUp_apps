---
id: event-naming-normalization
kind: hook
version: 1.2
status: LIVE
steward: Mainstage Milo
execution: ownerless; fires as pre-pass 3 of morning-briefing, and at the open of any working session that touches Production EVENTS
born: 2026-12-18
repo: mawizorek/ClickUp_apps@main (brain-config, PUBLIC)
schema-of-record: Production EVENTS list description (ClickUp), section "Column contract" and "Normalization check". The list is the law; this file is the pointer and the history. If they disagree, the list wins and this file gets fixed.
report-to: the morning-briefing run report (Activity Board)
---

# Event naming normalization

Michael turned off the Production EVENTS rename automation on 2026-12-18. Milo now owns the Normalized tier of that list by hand, every brief and every working session. Two jobs: every production's events are captured and linked, and the schema gets stress-tested against real rows. FileMaker will eventually compute this passively; until then this hook does.

## HARD RULE: no blank normalized fields

No pass, and no record Milo creates on any list, ends with a Normalized-tier field blank. Infer the value from sibling records (same layer, same kind of thing), write it, and name the inference in the receipt so Michael can overrule it. A blank is never an acceptable "let Michael decide." Only when no sibling evidence exists at all does the row get a tag, and the tag names the empty field.

## Run it

1. Read the Production EVENTS list description fresh. Do not run from memory or from this file.
2. Pull every open row with: task type, tags, Canonical Event REVISION, Display Name, URITP Productions, URITP Production, start, due, Event Begins, Event Ends.
3. Apply the list's Normalization check, Normalized tier only.
4. Before flagging anything as a double link or a missing value, confirm with a direct task read. The search index holds stale alias ids (proven 2026-12-18: an old id of the Post-Mortem revision made two rows look double-linked).

## Layers

Instances link the Revisions layer (`| Display Name |`), which links Events (Canonical) (`[ Display Name ]`). Display Name comes from the linked revision. Never link an instance straight to Canonical. Paperwork mirrors this: Docs (Revisions) `| name |` links Document (Canonical) `[ name ]` and a Department Owner.

## Grammar (ruled 2026-12-18)

`{CODE}{ Display Name } N`. CODE comes from the production label, one per production. N only when a revision repeats within one production, ordered by start date, counting closed instances.

## Authority

Switch non-Joins to Join, rename, fill or resync Display Name, add the tags `unlinked`, `name-drift`, `production-drift`, `needs-display-name`, and post a preservation comment before a rename drops information. Never edits a revision or canonical record (tags only). Never writes dates, status, publication fields, or the production pair.

## Report shape

One block in the brief: renamed, filled (with any inferred values named), tagged (links), schema findings (links, one line each). A clean pass ships as one line.

## Provenance

- v1.0, 2026-12-18: Michael disabled the rename automation after it wrote blank `{ }` names off empty Display Names: "let you watchdog the naming normalization in our daily morning briefs and working sessions. it'll be how you make sure everything for each production is captured and we stress test our schemas." First fire was a stress test the same morning.
- v1.1, 2026-12-18: every row is a Join; Begins/Ends mirror start/due (Michael edits start/due only); the label + relationship production pair is watched for drift; the link field is Canonical Event REVISION and targets the Revisions layer. Mechanics moved into the list description's column contract.
- v1.2, 2026-12-18: Milo created | egress drawing | in Docs (Revisions) with Document (Canonical), Department Owner and Required Status left blank "for Michael to rule." Michael: "how dare you leave normalized fields blank at any pass." Hard rule added: infer from siblings, fill, name the inference.
