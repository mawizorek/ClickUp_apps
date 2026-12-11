---
id: report-normalization
kind: hook
version: 2.1
status: LIVE (fires as part of morning briefing, and on direct invocation on a report task)
steward: Mainstage Milo
schema owner: FMP Fiona (EVENT_REPORTS and its family are hers; this file may not rename a field)
execution: morning briefing pre-pass (fires BEFORE the briefing blocks)
born: 2026-09-15
revised: 2026-12-11 (one shared list; per-show intake surfaces retired from the procedure)
repo: mawizorek/ClickUp_apps@main (brain-config, PUBLIC)
trigger: /morning (via morning-briefing.md) OR direct invocation on a report task
companion: hooks/call-normalization.md (the call half) - hooks/reports-intake.next-build-spec.md (the ruling record) - hooks/report-normalization.naming.md (source filename standard)
---

# Report Normalization -- rehearsal report intake

Parses forwarded stage manager emails into structured Production Report tasks and their associated Production Notes, then links them. This is the routine that turns the nightly SM email into actionable, department-tagged, linked work.

## 🔴 v2 -- THE TARGET IS THE FMP SCHEMA (J28, and Michael 2026-11-16)

Michael, 2026-11-16: the call and report hooks are normalization **toward the FMP methods and schema**. J28, 2026-11-14: *"FileMaker will be the actual storage for the data and the build. ClickUp will be the working surface that receives and normalizes the data."*

**So normalization aims at MAWnster's grain, in MAWnster's vocabulary, and writes nothing MAWnster would not hold.** J24 is the framing: *"you're just doing the FileMaker automation until we have the FileMaker schema built."* A ClickUp field that exists only because ClickUp cannot do something is marked a workaround the moment it is used, so it does not survive the migration it was meant to precede.

### The target tables (J20, as amended by J22 / J27 / J31)

- **`EVENT_REPORTS`** -- one row per report. Base entity. `fkEvent` is **required**; a report with no matching event is flagged, never silently imported.
- **`REPORT_ATTENDANCE`** -- report x person x category. This is what the three ClickUp attendance text fields normalize INTO. One row per person, never three lists of names.
- **`REHEARSAL_EXT`** -- 1:1 where the event is a rehearsal. What was rehearsed, next-rehearsal detail, scene/act work, rehearsal numbering, cumulative hours.
- **`PERFORMANCE_EXT`** -- 1:1 where the event is a performance. Act starts/ends, run times, intermission, house count, house manager, calling and deck SM, board ops, INs/OUTs, accident/injury, audience reaction.
- **`REHEARSAL_BLOCKS`** -- child rows for a multi-location or segmented rehearsal day. `fkUnit` nullable, parked on the script breakdown.
- Work-call reports ride the base with no extension.
- **Department notes stay in ClickUp** (Production Notes tasks, their own lifecycle) unless a printed FMP layout needs them. Do not create an FMP notes table just because ClickUp has note tasks.

🔴 **`report_type` is NOT stored** (J22). Rehearsal / performance / work call is a property of the EVENT, read by both reports and calls through `fkEvent`. Tech and dress are a rehearsal PHASE, not a fourth type.

### Field names, conformed to MAWnster data standards

Read `apps/production-mawster/data-standards.md` in `mawizorek/maw-prose` before using any name from the J20 block. `PrimaryKey` (UUID), `fk<Parent>`, `date_` + CamelCase, `bool_`, `calc_`, `ovr_`, `cu` for integration keys, and the five audit fields spelled out on every table. So: **`PrimaryKey`, `date_Start`, `date_End`, `bool_NotesDone`, `cuEventTaskID`, `bool_Restricted`** -- not J20's `pkReportID`, `date_start`, `date_end`, `notes_done`. `ExecuteSQL` embeds names as text, so a rename returns empty rather than an error; names lock before any calc.

### Report identity, same rule as calls (J30)

Report key = `Production` (exact show, J26) + event + report type. A resent identical report is a DUPLICATE. A corrected report is APPLIED onto the existing record with the diff on the receipt. Notes already created from the earlier send are re-checked, never re-created.

## 🔴 ONE SHARED LIST -- every report from every production lands in Production Reports (v2.1, Michael 2026-12-11)

Michael, 2026-12-11: *"all reports go to one shared CU list and all calls go to one CU list."*

- **Reports:** every production's report email lands in the Production Reports Email-to-List (`901328331141`), one email = one task (task type `form_response`, status Open, as observed 2026-12-11). **Calls** do the same in Production Calls (`1400600000005546`); see `hooks/call-normalization.md`.
- **There is no per-show intake surface to sweep, create or flag.** The per-show `| reports |` sections below are history and backfill source only: existing comments stay as evidence. Where this file and `hooks/reports-intake.next-build-spec.md` disagree on the intake surface, the spec wins.
- **Production is read from the email and the event, never from where it landed.** Subject codes ([OA], [TIME-D], [FitS], [TOE], SFNW, IBEY...) are the stage manager's hints, not identity. An email whose production or event cannot be resolved is UNMATCHED: flagged, never imported.
- **Send time = the INNERMOST forwarded header.** Forwards chain (SM to Michael to the intake address) and each hop carries its own `Date:` line. The innermost is the SM's own send. Never ClickUp's created time, and never the outer forward.

## Why this exists

The stage manager emails a rehearsal report every night. Before J29 that email landed as a comment on the production's `| reports |` task (the CANONICAL source for everything captured before J29). Since J29 it lands as its own task in the shared Production Reports list. A separate system (ClickBot) creates skeleton tasks in the Production Reports list. This hook bridges the two: it reads the email, fills the skeleton, and creates the department notes.

Without it, every report sits with placeholder text in its fields and zero notes linked. Michael was doing this by hand.

---

## THE CANONICAL SOURCE (pre-J29 captures)

**Applies to pre-J29 captures only.** For anything new, the intake task in the shared Production Reports list IS the forward.

**The `| reports |` task in the production's Paperwork list is the single source of truth for every forward captured before the Email-to-List switch.** Every forwarded email lives as a comment on this task. The Production Reports list tasks are the ClickUp-structured version, NOT the source.

**Finding the reports task:** each production folder (e.g. `Big Love (F26)`) has a Breakdowns subfolder containing a Paperwork list. The `| reports |` task lives there. Pattern: `[SHOW] | reports |`.

DO NOT derive report content from timestamps, task creation dates, or assumptions. READ THE EMAIL.

---

## 🔴 THE NIGHTLY SWEEP -- EVERY PRODUCTION THAT REHEARSED, NOT JUST BIG LOVE (v1.1)

Michael, 2026-09-17, during a live `/milo` morning wakeup:

> *"any rehearsal from the night before (big love, becoming curious, one acts, etc) end up as actual report instances to be checked off while their forwards live locally in their production lists."*

**THE TWO-SURFACE MODEL, and it is the whole architecture:**

- **The FORWARD is EVIDENCE.** The stage manager's forwarded email stays as it landed, never moves, never gets copied, never gets edited. ⚠️ Pre-J29 that was a comment on the production's own `| reports |` task. Since J29 and the 2026-12-11 ruling it is the intake task in the shared Production Reports list. The principle (evidence is never edited) is unchanged.
- **The INSTANCE lives CENTRALLY.** Every rehearsal produces one row in the shared Production Reports list (`901328331141`), tagged to its show via `URITP Productions`, which is the surface Michael checks off.

⭐ **Why both: the forward is EVIDENCE and the instance is WORK and belongs in one queue.** A single central list of instances is how a production manager running five shows sees one night's obligations in one read. Five separate per-show report lists would rebuild the problem this list solved.

### The sweep, per run

1. **Enumerate live productions from the FOLDERS**, exactly as the briefing's ROLL CALL does -- never from what came up in conversation. A show that rehearsed and was not enumerated is invisible to this hook.
2. **For each one, ask: did it rehearse last night?** Read the shared Production Reports list for an intake task newer than the last processed instance and attribute it to the production by event match. Pre-J29 history is read from the `| reports |` task only when backfilling. ⚠️ **The email routinely arrives AFTER midnight** -- a Sep 16 report landed at 12:14 AM on Sep 17. **Key on the REHEARSAL date in the email, never on the comment's or task's timestamp.**
3. **Match, normalize, create notes, link** per the sections below.
4. **A production with no new intake task is reported as "no report received," NOT as clean.** Say which: no rehearsal called, or a rehearsal that owes a report. The second one is a stage-management follow-up and it is a finding.

### 🔴 NO PER-SHOW INTAKE PRECONDITION -- AND WHAT TOOK ITS PLACE

The old precondition (a production with no intake surface could never be swept, so the hook raised a missing surface before first rehearsal) is **retired**. Every production reports into the one shared list, so there is no per-show surface to be missing, to create, or to flag, and the hook never asks Michael to set one up. The Sep 17 finding (four of five productions had no surface) is closed by the shared list; it stays in Provenance as history.

What replaced it is two checks:

1. **ATTRIBUTION.** Every intake task must resolve to one production and one event. One that does not is a finding, named with its subject line. Never guessed from a subject code.
2. **COMPLETENESS.** A production that rehearsed with no intake task is "no report received" (sweep step 4), verified against its calendar, never inferred from silence.

---

## 🔴 THE RECONCILIATION PASS -- CHECK THE TASKS AGAINST THE RECORDS (v1.1)

Michael, same turn: *"check rehearsal report TASKS against my rehearsal report records and notes in the newly structured intake of actual notes."*

**Creating what is missing is only half the job.** The other half is proving that what already exists matches its source. Run this over the whole Production Reports list, not just last night's row, and report **five named mismatch classes**:

1. **EMAIL WITH NO INSTANCE** -- a forward with no matching report row. This is the create case. It is also the most common one after a busy week.
2. **INSTANCE WITH NO EMAIL** -- a report row whose date has no forward behind it. 🚫 **Never delete it and never fabricate content for it.** Say so and let Michael rule: usually it is a ClickBot skeleton for a rehearsal whose report never arrived, which is a stage-management finding, not a data-cleanup one.
3. **NOTES CREATED, `Notes Done` UNTICKED** -- the checkoff backlog. This is Michael's confirmation queue and it belongs in the briefing's GATEKEEPER block, grouped and aged. 🚫 **The hook NEVER ticks it** (see Authority).
4. **`Notes Done` TICKED, ZERO NOTES LINKED** -- ambiguous by construction and it must be disambiguated against the EMAIL, never assumed. "No notes, thanks!" across every section is a legitimately empty report and correctly ticked. A report with real department content and no notes is a miss.
5. **NOTES EXIST BUT THE RELATIONSHIP IS EMPTY** -- an orphan note. The `REPORT` relationship (`64d44748-2554-4c6e-b111-0249d8817b6c`) is the only thing tying a note to the night that produced it; without it the note is unattributable within a week.

⚠️ **Report the DENOMINATOR.** "Four mismatches" is a verdict on the system; "four of sixteen instances" is a reading. Always the second.

⚠️ **A report whose every section says "See production meeting notes" is NOT unprocessed.** It is a report that delegated its content to another surface (Big Love's Sep 14 designer run is the canonical instance). It needs a pointer to that surface, not four empty notes -- and an empty notes list on such a row must never be counted as a miss.

---

## Scope

**IN:** Every report forward for any production in the URITP PRODUCTIONS space that has:
1. An intake task (a forwarded report email) in the shared Production Reports list, or a pre-J29 forward on a `| reports |` task
2. A corresponding Production Reports instance, or enough verified email content to create one
3. Unprocessed reports (Notes Done != true AND Production Notes IS NULL)

**OUT:** Reports already marked Notes Done = true. Reports that already have Production Notes linked. Reports with no matching email (flag as a gap, do not fabricate).

---

## Matching an email to a report

Each email contains a date line (e.g. `date: 9/9/26` or in the subject as `[BL] 9/2/26 Rehearsal Report`). Match this to the Production Reports task whose Report Date START falls on the same calendar date.

When the email lacks an explicit date line, parse it from the PDF filename (e.g. `05. Rehearsal Report 9_2_26 - Sheet1.pdf`).

🔴 **WHEN THE DATE LINE AND THE PDF FILENAME DISAGREE, THE FILENAME AND THE CONTENT WIN, AND THE CONFLICT GETS STATED.** Verified live: the report headed `date: 9/15/26` carried the PDF `16. Rehearsal Report 9_14_26` and described the Monday designer run, which was Sep 14. A stage manager typing a date at 1 AM is the least reliable field in the email. Cross-check against the previous report's `next call` line, which is written while the schedule is in front of her.

If no match: flag it in the briefing output. Do not create orphan notes.

---

## What to normalize on the report task

Parse these from the email body and write to the matching Production Reports task's custom fields:

| Field | Source in email | Custom Field ID | FMP target |
|---|---|---|---|
| Event Summary | REHEARSAL SUMMARY section | `3304bf53-95ef-42fa-8bae-6e8e9d5ed15b` | `EVENT_REPORTS` summary |
| timings: Event Details | The left-hand time/description column | `58e9a572-1263-47ce-a465-e824e08c0286` | `REHEARSAL_BLOCKS` rows |
| timings: NEXT Event Details | The "next call" column | `785f12d7-9172-42ec-be71-f4e286370c7e` | witness only, feeds no call (J30) |
| Report Date END | End time from the email header | `22615620-8b96-4da0-90ae-f9bfcea627e7` | `date_End` |
| attendance fields | Actors, Management, Production lines | respective text fields | `REPORT_ATTENDANCE` rows, person x category |

Also update the task description to replace any placeholder text with the parsed content, matching the template format of completed reports. Keep the raw email as the Original Statement and the clean record as CUT & TRIMMED.

⚠️ **`URITP Productions` (`588908e1-6f53-46ca-9bab-8d0a12e145c8`) is what makes a central list survive five shows.** Set it on every instance, every time. Big Love is `81fa53ba-0b8a-4313-b45f-27d95b9b399b`; read the field's live options for the rest rather than guessing. ⚠️ Per J26 it is a **marked workaround**: the umbrella is derived from the top of the `Production` relationship's parent chain, never hand-set, and it does not port to MAWnster (`PRODUCTIONS::fkParentProduction` replaces it).

---

## Creating Production Notes

The email has department sections. Standard sections:
- GENERAL
- SET
- PROPS
- COSTUMES
- LIGHTS
- SOUND/MUSIC

**"none, thanks!" or equivalent = SKIP.** Only create a note for sections with actual content.

**For each non-empty section, create ONE task** in the Production Notes list (`901328331154`), task type `Journal Entry`, with:

| Field | Value | ID |
|---|---|---|
| Primary Department | Map section header to dropdown | `b8d516a9-4a5e-4868-82ff-03c04764ebe6` |
| Report Note Content (text) | Verbatim text from the section | `77b2eb32-473e-4763-980c-da0db07df677` |
| Notes | Condensed one-line version | `63506962-b7ee-4f06-855d-a66c03b4947a` |
| Production Note (labels) | Relevant department tags | `8bd1a34f-ded0-472a-8185-3b6d5bd3b3ff` |
| REPORT (relationship) | Link to the Production Reports task | `64d44748-2554-4c6e-b111-0249d8817b6c` |
| Links OUT (tasks) | Downstream work this note spawned | `6ea062af-dbcd-47ea-89fd-ffbacb98ab48` |

⚠️ **`Links OUT` is the "associated links out" half of the job and it is the half that rots.** It points a note at the purchase request, build task or design task that actually answers it. Leave it empty when nothing downstream exists yet -- but a note asking for a purchasable object with no Links OUT and no matching Purchase Request is a real gap, and it belongs in the reconciliation report.

⚠️ **Restricted content (J23):** health, body, injury, allergy, accommodation and personal-circumstance text keeps its note row and its department, and its text stays in ClickUp under access control. Default when unsure is restricted. Nothing in that class is written into a public repo.

### Department mapping (section header -> Primary Department dropdown ID)

| Section | Dropdown value | Dropdown ID |
|---|---|---|
| GENERAL | General | `6aed65c8-b28e-4311-8acc-08651079c0ef` |
| SET | Scenic | `348986be-e61a-4a96-b120-ed29ea0adcaa` |
| PROPS | Props | `b50c7aa7-ddaa-4f64-b7e4-86d3469297ae` |
| COSTUMES | Costumes | `9f5aaee1-ae96-41da-8261-083f6fac74e7` |
| LIGHTS | Lighting | `0c9d9feb-30f1-4045-a54b-f79eb3deff59` |
| SOUND/MUSIC | Sound / Music | `db97f769-67e9-47f7-a5f1-f0dbe5f1807f` |

### Production Note label mapping (common secondary tags)

| Concept | Label ID |
|---|---|
| Props | `9024fd95-bb2b-41ef-86c4-b0c1e7c6e134` |
| Scenic | `6218a7bc-c939-4a24-9ed8-ad6b9f4d1c37` |
| Safety | `1c4f1d53-ef2c-4bfc-9f77-b2d7d351b277` |
| Costumes & Wardrobe | `3a3e53d2-4ece-4a40-9461-532aec7dc3ec` |
| Lighting (LX) | `f1c205f5-e2bb-4ea4-aeba-0b0e3f01212c` |
| Sound/Audio | `6af60514-62e4-4c65-9814-379f6172f6d0` |
| Music | `1837f46e-147d-496c-9512-6f1e084e56e0` |
| (PM) Production Management | `58e4264e-eb19-4770-ace1-045b22fb3c90` |
| Cast | `b26c98e8-ba0b-4cec-b66a-4c86175fbeae` |

Use judgement on secondary labels. A SET note about tripping hazards gets both Scenic and Safety. A GENERAL note about cast allergies gets Cast. Read the content, do not just mirror the section header.

🔴 **PRIMARY DEPARTMENT FOLLOWS THE SECTION HEADER; THE LABELS FOLLOW THE CONTENT.** These are different jobs and collapsing them loses information. Sep 16's COSTUMES section asked for a *prop* cane: Primary stays Costumes because that is where the stage manager filed it and that is who answers the design question, and Props gets a label because that is who buys it. **State the split in the note body when it happens** -- a silently re-filed note teaches the stage manager nothing about where her asks land.

---

## Multiple notes per section

When a section contains multiple distinct items (bulleted or clearly separate requests), create ONE note per item. The Sep 2 report's PROPS section had two separate asks (golf bag + barrier stand-in) = two notes.

When it is one continuous thought, it is one note.

---

## The description template

The note task description follows this shape (observed from existing notes):

```
**Header Department:**
<Department name>

**Report Note Content (text):**
<Verbatim text from the report section>
```

Additional lines (e.g. `**Other Department Tags:**`) only when cross-department.

---

## After processing

The `rename when Notes updated` automation fires on the Notes field and retitles the note task automatically. Do not manually set titles to match the automation's output; let it fire.

---

## Morning briefing integration

When firing as part of `/morning` (the report half runs first, then `hooks/call-normalization.md`, then the briefing blocks):

1. **BEFORE the briefing blocks**, sweep EVERY live production for unprocessed reports (see THE NIGHTLY SWEEP).
2. Process them silently (this is a WRITE, authorized same as the drill batch).
3. In the briefing output, report what was processed: `Processed N reports, created M notes (links).`
4. Flag any emails that could not be matched to a report task.
5. Flag any reports with `No Notes? = true` that unexpectedly have notes in the email (this means the stage manager's "no notes" flag was wrong).
6. **Report the reconciliation pass's five mismatch classes with a denominator**, and route the `Notes Done` backlog into the GATEKEEPER block rather than this one.
7. **Name every intake task that could not be attributed to a production and event, and every production that rehearsed with no intake task** (verified against its calendar).

This block appears BEFORE the Gatekeeper block in the briefing output, because it is a maintenance pass, not a finding.

---

## Authority

**Three writes, all narrow:**
1. Updating custom fields on existing Production Reports tasks (normalization).
2. Creating Production Notes tasks in the Production Notes list, and creating a missing Production Reports instance from a verified email.
3. Setting the REPORT relationship on the created notes.

NEVER: delete a report, change a report's status to Closed, modify a forwarded email or its comment, touch the email content, create an intake task or address, attach a field to a list, define a status, or mark Notes Done (that is Michael's confirmation that the notes are correct).

🔴 **`Notes Done` IS THE ONE FIELD THE HOOK MUST NEVER TOUCH, and the reason is structural rather than cautious.** It is the only evidence in the system that a human read the notes. An agent tick makes the field mean "a robot created some tasks," which is exactly what it was invented to distinguish from. A long unticked backlog is therefore a legitimate finding and never a cleanup job.

---

## Known limits

- The email text is the working source, not the PDF. If the text is truncated or garbled, flag it rather than guessing. (Calls differ: a flattened call table makes the attachment the source for line structure; see `hooks/call-normalization.md`.)
- The "rename when Notes updated" automation is a black box. If it does not fire, the note title stays as created. That is fine; do not chase it.
- Multiple reports from the same calendar date (e.g. a morning and evening session) require matching on time, not just date. Use the timings in the email to disambiguate.
- **Cannot tell a night with no rehearsal from a rehearsal whose report never arrived** without reading the show's calendar. Read it, or label the finding unverified.
- **The sweep is only as complete as the folder enumeration**, and it inherits the ROLL CALL's limit exactly: a production living outside the production folders is invisible to it.
- ⚠️ **The sweep rules were generalized from Big Love.** The first report from any other production on the shared list is a first run for that production and says so.
- ⚠️ **`fkEvent` requires EVENTS to exist in MAWnster** before a normalized report can be entered there. J19's hub path is blocked on URITP People's `SYNC_Run`, so events arrive by CSV or by hand until it is not.

---

## Provenance

Built 2026-09-15 from a live session where Michael walked through the full normalization of the Sep 2 Big Love rehearsal report, then the linking of 5 unlinked notes to their source reports. The methodology correction (use the email source, not timestamps) was Michael's explicit ruling during that session.

The `| reports |` task pattern was discovered at `[BL] | reports |` (task `86ak1p27t`) in Paperwork (BL), Big Love's Breakdowns folder.

**v1.1, 2026-09-17**, folded in during a live `/milo` morning wakeup, from one instruction carrying three separate rulings: **the sweep covers every production that rehearsed** (two-surface model: forwards local, instances central) - **the pass RECONCILES as well as creates** (five named mismatch classes, with a denominator) - **the instance is the thing that gets checked off**, which made `Notes Done` a gatekeeper queue rather than a field.

⭐ **Three facts were discovered by running it rather than by specifying it, which is why they are written down:** the report email arrives after midnight and must be keyed on the rehearsal date - the stage manager's typed date line disagrees with her own PDF filename and loses to it - **four of five live productions had no intake surface at all**, with Becoming Curious rehearsing from Sep 22. That last one was the finding the version existed to surface, and it is now closed by the shared list (v2.1).

**v2.0, 2026-11-16**, on Michael's instruction that both hooks normalize toward the FMP methods and schema. Adds the FMP target block (tables, conformed field names, report identity), marks the pre-J29 intake surface as history, pairs the file with `hooks/call-normalization.md`, and names `hooks/reports-intake.next-build-spec.md` as the ruling record where the two disagree. The schema itself is Fiona's and is not restated here beyond the mapping.

**v2.1, 2026-12-11**, from a live review of the forwarding structure: Michael ruled that all reports go to one shared list and all calls to one list. The per-show intake surface, the intake-precondition finding and the "name every production with no intake surface" briefing flag are retired in favour of attribution and completeness checks. Adds the innermost-header send-time rule and the subject-codes-are-hints rule.
