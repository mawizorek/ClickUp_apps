---
id: event-naming-normalization
kind: hook
version: 1.0
status: LIVE
steward: Mainstage Milo
execution: ownerless; fires as pre-pass 3 of morning-briefing, and at the open of any working session that touches Production EVENTS
born: 2026-12-18
repo: mawizorek/ClickUp_apps@main (brain-config, PUBLIC)
schema-of-record: Production EVENTS list description (ClickUp). This file is the mechanics; the list description is the law. If they disagree, the list wins and this file gets fixed.
report-to: the morning-briefing run report (Activity Board)
---

# Event naming normalization

Michael turned off the Production EVENTS rename automation on 2026-12-18. Milo now owns instance naming by hand, every brief and every working session. Two jobs: every production's events are captured and linked, and the schema gets stress-tested against real rows. FileMaker will eventually compute names passively; until then this hook does.

## Grammar (ruled 2026-12-18)

`{CODE}{ Display Name } N`

- CODE: one short code per production, used everywhere. Current codes, read off live rows: TS, TIME, TIME-D, OA, SFANW, BC, Big Love, Candid. A production with no settled code is a schema finding, never a guess.
- Display Name: exactly the linked canonical's Display Name.
- N: only when the same canonical repeats within one production. Ordered by Event Begins, counting closed instances too, so numbers never shift when an early one closes.

## Pass, per open instance in Production EVENTS

1. No Canonical Event link: tag `unlinked`. Stop.
2. Canonical Display Name empty: tag the canonical `needs-display-name`. Stop. Never fall back to the canonical task name.
3. Instance Display Name empty: copy the canonical's. Differs only in case or spacing: resync. Differs otherwise: tag `name-drift`, do not overwrite, stop.
4. Rebuild the expected name. If the task name differs, rename it. Anything carried only in the old name (a note, a qualifier) moves to a task comment first; never delete information to fit the grammar.
5. Whatever the grammar cannot express goes in the run report as a SCHEMA FINDING with links.

## Authority

Renames, Display Name fills and resyncs, the two tags, and the preservation comment. Never edits a canonical record (tags only). Never changes dates, status, type or production label; those are findings.

## Report shape

One block in the brief: renamed (count), filled (count), tagged unlinked / name-drift (links), schema findings (links, one line each). A clean pass ships as one line.

## Provenance

2026-12-18, Michael, after the TS events migration exposed the rename automation writing blank `{ }` names off empty Display Names: disable the automation, let Milo watchdog naming "in our daily morning briefs and working sessions. it'll be how you make sure everything for each production is captured and we stress test our schemas." First fire was a stress test the same morning.
