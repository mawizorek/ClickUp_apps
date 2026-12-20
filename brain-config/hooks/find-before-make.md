# Find Before You Make

**Purpose:** One rule for every intake path. Before creating or moving anything into a canonical surface, assume its home already exists and search for it.

**Mode:** Always-on, fires on any intake write: scan, inbox chain, receipt, contact, report, revision, instance.

**Established 2026-12-20** by Mainstage Milo, from Michael's ruling on paperwork-instance intake:

> *"You should assume it does exist and you need to rigorously search for it first before making or moving. The task should default to merging, although getting it out of the scan and into the paperwork instance makes it visible for other agents to then try and dedupe it from there as well."*

## The ladder

1. **Assume it exists.** Search the canonical list, the parent entity's own lists and fields, and closed rows. Vary the terms: name, Also Known As, department, production code, merchant, person. One empty search is not absence.
2. **Found → merge or link into it.** Merge is the default for duplicates; it is destructive and gated, one confirm per merge.
3. **Not found → move the item into the canonical list**, named to its schema, linked to its parents. Being in the canonical list is what lets the next agent catch a missed duplicate.
4. **Never create a fresh row beside the incoming item.** The incoming task is the candidate.
5. **Never file an instance as a subtask of its type.** Instances live in their instance list and link to the type (Michael, 2026-12-20: "no subtask").
6. **Post the search** (lists + terms) on the item before a move or create, so "not found" is auditable.

## Where it fires

- **Show paperwork scans** → `URITP Paperwork Instances`. Detail in `hooks/scan-intake.md` v5.2.
- **Imported-report scans** (budget summaries, FOA/FAO balances, payroll, timecards, grant breakdowns, staff and contact rosters) → `REPORT INSTANCES` (`901328331141`), named `{URITP}{ <report type> }{ <date> }` and task-linked to the report type row in `REPORTs Available to Import`. These hold personal and HR data: never route them to a shared or production surface.
- **Receipts and quotes** → assume the Purchase Request exists (`Purchase Requests`, `901324360093`).
- **Business cards** → assume the person exists in CRM/PEOPLE.
- **Scanned rehearsal/performance reports** → assume the emailed report already landed in `REPORT INSTANCES`; the scan is likely the duplicate. See `hooks/report-normalization.md`.
- **New revision rows** → search `Docs (Revisions)` and its Also Known As before adding a `| name |` row.

## Changelog

- **v1.1 (2026-12-20)**: Added imported-report scans → REPORT INSTANCES and the no-subtask rule (ladder step 5). Rosters moved from "contacts" to report instances per Michael.
- **v1 (2026-12-20)**: Created as the shared form of scan-intake v5.2 so each intake hook points here instead of carrying its own copy.
