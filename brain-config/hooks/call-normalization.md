---
id: call-normalization
kind: hook
version: 1.2
status: LIVE (direct invocation on a Production Calls intake task, a sweep of the list, or the FIRST half of the /morning pre-pass)
steward: Mainstage Milo
schema owner: FMP Fiona (CALLS / CALL_LINES are hers; this file may not rename a field)
execution: per intake task; sweep on request; sweep as the first half of the morning pre-pass
born: 2026-11-16
revised: 2026-12-11 (v1.1 one shared list, double-forward and flattened-table rules; v1.2 one events list, calls create missing events, calls run before reports)
repo: mawizorek/ClickUp_apps@main (brain-config, PUBLIC)
trigger: /call-normalize, /normalize-calls, "normalize the calls", "normalize this call", a forwarded call sitting in Production Calls, or /morning (via morning-briefing.md)
companion: hooks/report-normalization.md (the report half, runs after this one) - hooks/morning-briefing.md (fires both before the briefing) - hooks/reports-intake.next-build-spec.md (the ruling record for identity, outcomes and accuracy checks)
---

# Call Normalization -- production call intake, normalized toward MAWnster

The call half of SM document intake. A forwarded call email lands as its own task in Production Calls (`1400600000005546`); this hook turns it into one legible call record whose shape is the shape Michael will enter in Production MAWnster, so entering it is transcription rather than interpretation.

## 🔴 CALLS RUN FIRST, AND A CALL CREATES THE EVENT IT NAMES (v1.2, Michael 2026-12-11)

Michael, 2026-12-11, after the first report run stalled on a missing event: *"this will not be uncommon tho... although the call instance should preempt that"* and *"we are phasing out the per-production events lists for the more database friendly single list with production links."*

- **Production EVENTS (`1400600000001087`) is the ONE events list.** Every event, every production, linked by the `URITP Production` relationship. The per-production `Events (<show>)` lists are being phased out: read them as hints at most, never link a call or report to them, never create in them.
- **A call is the stage manager's most current statement of the schedule, so it creates the event when Production EVENTS has none.** The report for that night then always has an event to attach to. This is the reason calls run BEFORE reports in `/morning`.
- **Creating an event is not inventing one.** Create only what a call explicitly summons people to: a date, a time, a place. A call line you cannot pin to a production and a date is UNMATCHED, not a creation.

### Creating an event in Production EVENTS

Mirror an existing row in the list (read one before the first write of a session). As of 2026-12-11:

- **Name:** `{<URITP Productions label>}{ <Canonical display name> } <n>` -- e.g. `{One Acts (F26)}{ Tech Rehearsal } 1`. `<n>` is the sequence number of that event kind for that production.
- **Task type** `Event`. Start and due = the event window (the call's first summons for the work itself, not the crew pre-call; a later report's start/end may refine it).
- **Relationships:** `URITP Production` (the production in URITP PRODUCTION ARCHIVE), `Canonical Event` (Production Events (Revisions), e.g. `| Tech Rehearsal |`), `Location` (LOCATIONS, e.g. `TODD UNION 1::TODD THEATER`).
- **Fields:** `Display Name`, `Sort Index` and `text_Sort_Index` (= `<n>`), `URITP Productions` label (marked workaround, J26), `Calendar COLOR`.
- **Description:** one line citing the source call (link) and the SM's send time, then the call's lines for that event as written.
- 🚫 **Never set `GCal STATUS`.** It drives the external calendar. Observed 2026-12-11: the list's defaults set `GCal STATUS = NEW` and `🌐 PUBLIC = true` on every new row. Leave them as the defaults set them and name both on the receipt, so Michael decides what publishes.
- ⚠️ **Relationship writes need the task URL, not the bare ID**, for tasks with the newer `17tuuc...` IDs (verified 2026-12-11: bare IDs return "could not find task", URLs succeed).

## 🔴 ONE SHARED LIST -- every call from every production lands in Production Calls (v1.1, Michael 2026-12-11)

Michael, 2026-12-11: *"all reports go to one shared CU list and all calls go to one CU list."*

- **Calls:** every production's call email lands in Production Calls (`1400600000005546`, folder CALL Instances), one email = one task. Observed 2026-12-11: plain Tasks at status `to do`. **Reports** land in the shared Production Reports list (`901328331141`) as `form_response` tasks at Open; see `hooks/report-normalization.md`.
- **There is no per-show `| calls |` surface, and none is needed.** Nothing is swept, created or flagged per show. The earlier per-show asymmetry (some shows had call tasks, some had none) is history.
- **Production is read from the email and the event, never from where it landed.** Subject codes ([OA], [TIME-D], [FitS], [OE], [TOE], SFNW, IBEY...) are the stage manager's hints, not identity. Identity is Production + event (below). A code this file cannot resolve to an exact production is flagged, never guessed. ⚠️ Subjects do not always carry a code at all (`Weekly call 12/10-12/13` is One Acts only by its body); read the body.

### Reading the source -- double forwards and flattened tables

- **Send time = the INNERMOST forwarded header.** Forwards chain (SM to Michael to the intake address) and each hop carries its own `Date:` line. The innermost one is the SM's own send; the outer ones are forwards. Never ClickUp's created time.
- **Relative-day words never decide the date.** A call sent after midnight that says "tomorrow" or "tonight" means the event named in the subject. Key on the event date, as reports do.
- **The email text flattens the call table.** Columns (time, description, location, actors, management) arrive as one run of lines, and which names belong to which row is lost. **When the text table is flattened, the attached HTML or PDF is the source for line structure.** Read it and compare. If it cannot be read, flag `TABLE FLATTENED` on the receipt and never assign names to rows by position.
- **Shapes in the list:** single-event calls, daily calls, weekly calls spanning several days, and tech-week schedules. Multi-day and multi-event emails are split into one candidate per event before matching (see Identity).
- **A forward that summons nobody** (no time and no target lines) is flagged `NOT A CALL`, never imported.

## The target is the FMP schema, not a ClickUp convention (J28)

Michael, 2026-11-14: *"FileMaker will be the actual storage for the data and the build. ClickUp will be the working surface that receives and normalizes the data."* And 2026-11-16: the call and report hooks are normalization **toward the FMP methods and schema**.

So the rule that governs every choice in this file: **normalize to MAWnster's grain, in MAWnster's vocabulary, and write nothing MAWnster would not hold.** A field that exists only because ClickUp cannot do something is marked a workaround the moment it goes in (J26's house rule), so it does not survive the migration it was meant to precede.

J24 is the framing to keep: *"you're just doing the FileMaker automation until we have the FileMaker schema built."*

## The target tables (J22, J27, J31)

Calls are deliberately thin. Two tables, no extensions.

**`CALLS`** -- one row per event call document, permanently. Carries the production link, the event link, the author, the issued time, and the source. State is live or cancelled.

**`CALL_LINES`** -- one row per event x group-or-person x call time. Per-person exceptions (arrives late, leaves early, absent-notified) are their own lines, never a note squeezed onto someone else's.

A call line targets **`fkRole` XOR `fkAssignment`**, never both (W1).

No call type field. Event type lives once, on `EVENTS`, read through `fkEvent` (J22). A single call document routinely spans dry tech, techs, dresses and a show, so a type on the call would describe the email's shape rather than the work.

`CALL_LINES` and `REPORT_ATTENDANCE` share the person x event grain on purpose: called-versus-attended is a comparison between two tables, not a status field on either.

### Field names, conformed to MAWnster data standards

Read `apps/production-mawster/data-standards.md` in `mawizorek/maw-prose` before using any name from an older block. The conventions that bind this hook:

- `PrimaryKey`, UUID, never a serial. Never `pk_`-prefixed, never `pkCallID`.
- `fk<Parent>` for foreign keys: `fkProduction`, `fkEvent`, `fkRole`, `fkAssignment`, `fkCall`.
- `date_` + CamelCase for dates, `bool_` for booleans, `calc_` for calculations, `ovr_` for overrides where empty means inherit.
- `cu` prefix, camel, no underscore, for integration keys: **`cuEventTaskID`**, `cuProductionID`.
- Five audit fields spelled out on every table: `PrimaryKey`, `CreationTimestamp`, `CreatedBy`, `ModificationTimestamp`, `ModifiedBy`.

**Why this is not pedantry:** `ExecuteSQL` embeds table and field names as text, so a rename returns empty rather than an error. Names lock before any calc queries them. J20's original spellings (`pkReportID`, `date_start`, `notes_done`) were already corrected by Fiona on exactly this ground; do not reintroduce them from the old blocks.

`fkSupersedes` is **dropped** (J31). There are no call version rows.

## Identity: one call per event, permanently (J30)

Key = **`Production`** (the exact show, J26, narrowest) **+ the Production EVENTS task the call summons people to** (`cuEventTaskID`).

- An email covering several days is split into one candidate per event **before** matching.
- The umbrella (`URITP Productions` label) is derived by walking the relationship's parent chain. Never hand-set. It does not port to MAWnster; `PRODUCTIONS::fkParentProduction` replaces it.
- **No event in Production EVENTS = create it** (v1.2, section above), then proceed as NEW. Only when the production or the date cannot be resolved is the candidate UNMATCHED.

## Authority over a call

- **Only the Production Calls intake address creates or changes a call.**
- **A report's next-call block is a WITNESS, never a source.** It corroborates the call or raises a named mismatch. It cannot create, edit or cancel one, and it never creates an event.
- **Order changes by the SM's send time** read from the innermost forwarded header. Never by ClickUp's created time: forwards arrive late and out of order.

## Update in place (J31)

The first call email for an event becomes the call task. Every later email edits that call's lines in place and appends one receipt line. The later intake task is closed and task-linked to the call. History lives in the surviving source emails and the receipt, not in version records. There is no superseded state.

## Outcomes -- every intake task gets exactly one

Lines are compared as a normalized set: target as written, resolved role or assignment, time, location, note.

1. **NEW** -- no call exists for the key. This task becomes the call. If the event had to be created first, the receipt says `NEW (event created)` and links it.
2. **APPLIED** -- differs from the call and was sent later. Lines updated, diff written in plain words (`+ Actor A 6:00p`, `Crew B 6:30p -> 7:00p`, `- Actor C removed`), task closed as applied and linked.
3. **APPLIED (DELTA)** -- an email listing only changes. Applied onto the current lines, marked delta. A delta **never** replaces the full set; that silently un-calls everyone it does not mention.
4. **DUPLICATE** -- same line set. Task closed as duplicate and linked, source added to the receipt, nothing on the call changes. Not merged: a merge destroys a separate source object.
5. **STALE** -- differs but was sent earlier than the last applied email. Noted, flagged, changes nothing.
6. **CANCELLATION** -- call or event cancelled. The call's state becomes cancelled. Never a deletion.
7. **UNMATCHED** -- the production or the date cannot be resolved, so no event can be found or created. Flagged, not imported.

## Accuracy checks -- run on every NEW and APPLIED change

Each failure is a named flag on the receipt. Never a silent fix; source wording is preserved verbatim.

- **Date / weekday agreement.** `Tuesday 9/29` must be a Tuesday. A disagreement is flagged, not resolved by picking one.
- **Event fit.** Call times sit at or before the event window from Production EVENTS. A call after the event ends, or on a different date, is flagged.
- **AM/PM sanity.** Times read against the event's time of day: a `6:00` call for an evening rehearsal is 6:00p.
- **Target resolution.** Each line resolves to exactly one role XOR one assignment. Ambiguous or unresolved names are flagged and spelling is kept as written.
- **Dropped people.** Anyone on the call before the change and absent after it is listed by name. An unannounced drop is the most dangerous error a call can carry.
- **Witness cross-check.** The most recent report's next-call block against the call, each disagreeing line named.
- **Missing call.** An event in the next 48 hours that calls people and has no call is a finding, the same species as a report that never arrived.
- **Table integrity.** Flattened text table with no readable attachment: `TABLE FLATTENED`, no positional name assignment.
- **Restricted content.** Health, body, injury, allergy, accommodation text stays fenced and restricted (J23). Default when unsure is restricted.

## Receipt -- one comment on the call, appended per source email

```
<SM send time> - outcome - source: <intake task link> - event: <link, and "created" if it was> - diff: <plain words> - dropped: <names or none> - flags: <named checks or none>
```

## What ClickUp holds, and what it does not (J27)

**No new ClickUp fields for calls.** Normalization uses what the list already has, plus task links and the receipt comment.

- The raw forwarded email stays as it landed. The description becomes the clean record: the house's own **Original Statement / CUT & TRIMMED** vocabulary (FMP Tables, Report Imports), not invented source/record names.
- The call -> event link is a task link.
- A standardized source filename is recorded on the task as text. ClickUp attachments cannot be renamed by an agent; the name is applied when the file goes into an FMP container.
- Inherited `BASELINE_*` fields are unwanted. Never build on them. `_Temp` is fine (Michael: *"_temp i love"*).
- **Call targets are never built as `URITP People` or `URITP Assignee`.** Both are flagged duplicate "who" fields; the real target is a role or an assignment, resolved in MAWnster.

### Fields on Production Calls worth using

- `Event Begins` `ce248b20-c746-4ee1-8eba-c4e3136bf427` and `Event Ends` `149454b1-ba25-4d3a-8787-f340361f69e9` -- the event window the call is checked against.
- Notes `63506962-b7ee-4f06-855d-a66c03b4947a` -- the condensed one-liner.
- Resolve every option ID from the live field before writing a dropdown or label value. Option IDs are not recorded here on purpose: a stale ID writes the wrong value silently.

## Authority -- what this hook may write

1. Normalizing an intake task: description, the existing fields above, task links, the receipt comment.
2. Closing an intake task as applied, duplicate or flagged, and linking it to the call.
3. Editing the call's lines in place when a later source says so.
4. **Creating a Production EVENTS row for an event a call explicitly summons people to** when none exists (v1.2), never setting `GCal STATUS`.

**NEVER:** delete a call, an event or an intake task, edit or delete the raw forwarded email, create an event no call names, create in or link to a per-production `Events (<show>)` list, set `GCal STATUS`, create a call for an unmatched email, merge two sources, attach a new field to the list, define a status, send or draft any email, or write live call content into this public repo.

## Idempotence

A rerun over the same intake tasks changes nothing: no line edits, no new links, no new events, no repeated receipt lines. A source already closed and linked is left alone. Before creating an event, search Production EVENTS for that production + date + canonical event; one created by an earlier run is reused.

## Known limits -- say them out loud when they bite

- **First run is a first run.** As of 2026-12-11 no call has been normalized; the first one reports itself as one. The first EVENT created by this hook was `{One Acts (F26)}{ Tech Rehearsal } 1` (2026-12-11), from the One Acts weekly call, to anchor that night's report.
- **Production Calls has no `Production` relationship and no `URITP Productions` label attached** (verified 2026-11-16, not re-verified since). Until Michael attaches the existing fields (J29, a manual step, an agent cannot attach a field to a list), identity can be resolved and stated but not stored. Normalization still runs; the link is recorded in the description and the receipt.
- **Unnormalized forwards accumulate in the list.** Read the list for the live backlog; no count is stored here because it rots on the next forward.
- **Per-production `Events (<show>)` lists still exist mid-phase-out** and hold events Production EVENTS does not (One Acts' tech block and Dress Rehearsal 1, 2026-12-11). Do not migrate them in bulk from this hook; that is a structural move for Michael. A call creates only what it names.
- **A flattened email table cannot be read by position.** The attachment is the fallback; if it is unreadable the line structure is a finding, not a guess.
- **`fkEvent` requires EVENTS to exist in MAWnster** before a call can be entered. J19's hub path is blocked on URITP People's `SYNC_Run`, so events arrive by CSV or by hand until it is not.
- **Call generation from rehearsal blocks is future work.** `fkUnit` is nullable and the script-breakdown schema is undefined.
- Call statuses for live / cancelled, and source states for applied / duplicate / flagged, are Michael's to define. An agent cannot define a list's status set.

## Provenance

Built 2026-11-16 in the REPORT + CALL bulk dump session, on Michael's instruction that both hooks normalize toward the FMP methods and schema. The rules are not new: identity, authority, outcomes, the accuracy checks and the receipt were ruled as J30 and J31 on 2026-11-14 and recorded in `hooks/reports-intake.next-build-spec.md`. **That spec remains the ruling record; this file is the procedure.** Where they disagree, the spec and the Decision Log win and this file gets corrected.

The schema is Fiona's (J20 as amended by J22, J27 and J31, with the data-standards names). The W1 workshop converged on *one intake, one parser, two record types*; shipping the call side as its own file is a deliberate departure in favour of a legible pair of hooks, and it is flagged for Michael rather than quietly decided.

**v1.1, 2026-12-11**, from a live review of today's forwarded call: Michael ruled that all reports go to one shared list and all calls to one list, so the per-show asymmetry limit is retired. Adds the double-forward rule (innermost header is send time), the relative-day rule, the flattened-table rule (attachment is the source for line structure), the `NOT A CALL` and `TABLE FLATTENED` flags, and wires the hook into `/morning`.

**v1.2, 2026-12-11**, same session, after the first report run stalled on a missing One Acts tech event: Michael ruled that the call instance should preempt the missing event, and that the per-production events lists are being phased out for the single Production EVENTS list with production links. Calls now run before reports, a call creates the Production EVENTS row it names, `GCal STATUS` is never set, and the UNMATCHED outcome narrows to unresolvable production or date. W1's "only ClickUp authors events" stands: the created row is a ClickUp event.
