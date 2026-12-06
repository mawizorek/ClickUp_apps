# Assignment Join Spawn · AI Toolkit

**Purpose:** Create the per-student Join tasks in GRADED Assignments for one assignment (and its subtasks), nested the way the FINAL PROJECT sample proved out. Also audits the grid for missing, duplicate, and orphaned joins.

**Steward:** Tutor Tate

**Mode:** On-demand routine

**Invocation:** `/assignment-joins` · "make the joins for (assignment)" · "spawn the assignment joins" · "assignment joins for each student". Audit: `/assignment-joins audit` · "missing joins" · "audit the joins" · "are any joins missing".

**Trigger:** A new task lands in POINTS AVAILABLE (Assignments) and has no joins yet, a student is added to STUDENTS, or Michael asks for joins or an audit.

**Front door: this file, and nothing else.** No ClickUp Skill. Tools live in git only (LOCKED 2026-07-25).

**Established 2026-12-06** by Tutor Tate with Michael. Pattern chosen by Michael on the live FINAL PROJECT sample: NESTED.

---

## Coordinates

| Surface | Location |
| --- | --- |
| **Roster (source of truth)** | STUDENTS list, `901328971604` (SCHEMA folder). One task per student, named `{123}{F26}@{First Last}`. NEVER derive the roster from existing joins. |
| **Assignments** | POINTS AVAILABLE (Assignments), `901327774564`. Parent task = assignment; its subtasks = parts. |
| **Joins home** | GRADED Assignments, `1400600000001435`. Task type `Join`, status `new`. |
| **Student (Local)** | custom field `7cc30396-3912-4903-ab20-238346d28ae9` (list_relationship to STUDENTS) |
| **Points Available** | custom field `ae493a43-a1cc-442c-8223-934b38b1c31c` (list_relationship to POINTS AVAILABLE) |
| **Points Earned** | custom field `fe2cd432-674e-4bee-a1d3-ca17d041d092` (number). Leave blank; filled at grading. |
| **Audit view** | `AUDIT: joins per assignment`, a list view on GRADED Assignments grouped by Points Available, closed tasks shown. Healthy = every group holds one join per student. |

---

## Procedure

1. **Resolve the assignment.** Load the Points Available task and its direct subtasks. No subtasks = single-join assignment.
2. **Load the roster.** Query STUDENTS (open tasks, no subtasks). One student per row. Record each student's task id.
3. **Dedup.** For each student x assignment node, check GRADED Assignments for an existing join with the same Student (Local) and Points Available. Existing = skip, never recreate.
4. **Gate.** Total creates = students x (1 parent + parts). 5 or more: show the count and 3 sample names, get a go-ahead before creating.
5. **Create parents first.** One top-level Join per student, named per the Naming rule, linked to that student and to the assignment parent task.
6. **Create parts as subtasks.** For each part, one Join per student created with `parent_task` = that student's parent join, linked to the same student and to the part's own Points Available task.
7. **Single-join assignments** skip step 6.
8. **Verify.** Count top-level and subtask joins created since the run started; report students x nodes expected vs actual.

### Naming (LOCKED 2026-12-06)

Exact form: `{ First } { ASSIGNMENT NAME }`. One space inside each brace, one space between the braces.

- **Assignment name:** copied character for character from the linked Points Available task. Never retype, recase, or shorten. If the source name has a typo, fix the source first (it is the one place a rename is allowed), then copy.
- **First name:** the roster entry's legal first name, from the STUDENTS task `{123}{F26}@{First Last}`. No nicknames, no short forms (Benjamin, not Ben; Zhiyi, not Charlie). Exception: where the roster itself stores a preferred first name, use that.
- **Parts:** the part's own Points Available name, not prefixed with the parent.

Result for the Fall 26 grid: all 165 joins follow this rule. Normalized 2026-12-06: 110 older joins renamed, 4 source names fixed (`ATTENDNACE` to `ATTENDANCE`, `INIATIVE` to `INITIATIVE` x2, `P1 Load-In` to `P1 LOAD-IN`).

### Tool gotchas

- `list_relationship` values MUST use the `task:` prefix on the id (`task:17tuucqmda6`). Bare ids fail with "Could not find task(s)".
- Parent join must exist before its subtask joins. Take the parent URL from the create result.
- To nest an existing flat join, `update_task` with `parent_task` set to the parent join.
- Queries on GRADED Assignments and POINTS AVAILABLE hide closed tasks and subtasks by default. Always pass `is_subtask IN (true,false) AND is_closed IN (true,false)` or the audit undercounts.
- Bulk rename through `UPDATE tasks SET name = REPLACE(...)` caps at 150 distinct patches per statement; scope with `created_at` or id batches. Name search can lag the index right after a rename; verify by id.

---

## Audit mode

Read-only. Never creates or edits unless Michael says to fill gaps.

1. **Expected grid.** Roster (STUDENTS, open) x assignment nodes (every POINTS AVAILABLE task, parents and subtasks, closed included).
2. **Actual joins.** All joins in GRADED Assignments, closed and subtasks included. Group by Points Available and by Student (Local).
3. **Diff** per student x node:
   - **Missing:** expected pair with no join.
   - **Duplicate:** more than one join for the same pair.
   - **Orphan:** join whose student is not on the roster, or whose assignment no longer exists.
   - **Unnested:** a part join that is top-level, or a parent join with fewer part joins than the assignment has parts.
   - **Misnamed:** join whose name differs from the Naming rule built from its linked student and assignment. Report with the expected name.
   - **Closed:** report separately; closed is not missing.
4. **Fast check.** Per-assignment count equals roster size and per-student count equals node count. Uniform counts do not prove clean (a duplicate can mask a gap), so run the pair-level diff when counts are uniform but anything looks off.
5. **Report** in stacked lines: Expected, Found, Missing (links), Duplicates (links), Orphans (links), Unnested (links), Misnamed (links). All zero = say so in one line.
6. **Fix.** Offer to fill Missing through the normal create path (steps 5 to 6, gate applies) and to rename Misnamed. Duplicates and orphans are listed only; the user decides.

The saved view `AUDIT: joins per assignment` is the eyeball version of step 4. It cannot show a missing pair, only a short group.

---

## Guardrails

- Roster comes from the STUDENTS list only.
- Never overwrite or delete an existing join. Skip and report.
- Points Earned stays blank. This hook never grades.
- Do not edit the assignment tasks in POINTS AVAILABLE, except to fix a typo in a name before joins copy it.
- New students mid-term: re-run; dedup makes it safe.
- Audit mode is read-only until the user asks for the fill.

---

## Composes with

- **task-dedup-gate**: step 3 is the batch form of it.
- **roster-reconcile**: upstream. It keeps STUDENTS true; this hook trusts it. Run the audit after any roster reconcile that adds students.
- **fmp-first-gate**: joins are the ClickUp-side bridge until the FMP schema takes over; flag if the volume grows past one course.

---

## Changelog

- **v3 (2026-12-06)** Naming rule locked and applied. 110 older joins normalized (Ben to Benjamin, Charlie to Zhiyi, stray formats, casing), 4 Points Available typos fixed. Audit gains a Misnamed check.
- **v2 (2026-12-06)** Added Audit mode and the `AUDIT: joins per assignment` view. First run: 11 students x 15 nodes = 165 expected, 165 found, 0 missing.
- **v1 (2026-12-06)** Established by Tutor Tate with Michael. Nested pattern proven on FINAL PROJECT: 11 students, 11 parent joins, 44 subtask joins.
