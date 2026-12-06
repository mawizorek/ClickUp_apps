# Assignment Join Spawn · AI Toolkit

**Purpose:** Create the per-student Join tasks in GRADED Assignments for one assignment (and its subtasks), nested the way the FINAL PROJECT sample proved out.

**Steward:** Tutor Tate

**Mode:** On-demand routine

**Invocation:** `/assignment-joins` · "make the joins for (assignment)" · "spawn the assignment joins" · "assignment joins for each student"

**Trigger:** A new task lands in POINTS AVAILABLE (Assignments) and has no joins yet, or Michael asks for joins for an assignment.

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

---

## Procedure

1. **Resolve the assignment.** Load the Points Available task and its direct subtasks. No subtasks = single-join assignment.
2. **Load the roster.** Query STUDENTS (open tasks, no subtasks). One student per row. Record each student's task id.
3. **Dedup.** For each student x assignment node, check GRADED Assignments for an existing join with the same Student (Local) and Points Available. Existing = skip, never recreate.
4. **Gate.** Total creates = students x (1 parent + parts). 5 or more: show the count and 3 sample names, get a go-ahead before creating.
5. **Create parents first.** One top-level Join per student, named `{ First } { ASSIGNMENT }`, linked to that student and to the assignment parent task.
6. **Create parts as subtasks.** For each part, one Join per student created with `parent_task` = that student's parent join. Named `{ First } { PART }`, linked to the same student and to the part's own Points Available task.
7. **Single-join assignments** skip step 6.
8. **Verify.** Count top-level and subtask joins created since the run started; report students x nodes expected vs actual.

### Naming

`{ First } { ASSIGNMENT }`, spaces inside the braces, assignment name copied exactly from the Points Available task. First name: reuse the prefix already on that student's existing joins (Josh, Benjamin, Emily); if none, first word of the roster name. Known drift: older joins carry mixed case (`Midterm`) and `Ben` vs `Benjamin`. Normalization of those is a separate pass, not part of this hook.

### Tool gotchas

- `list_relationship` values MUST use the `task:` prefix on the id (`task:17tuucqmda6`). Bare ids fail with "Could not find task(s)".
- Parent join must exist before its subtask joins. Take the parent URL from the create result.
- To nest an existing flat join, `update_task` with `parent_task` set to the parent join.

---

## Guardrails

- Roster comes from the STUDENTS list only.
- Never overwrite or delete an existing join. Skip and report.
- Points Earned stays blank. This hook never grades.
- Do not edit the assignment tasks in POINTS AVAILABLE.
- New students mid-term: re-run; dedup makes it safe.

---

## Composes with

- **task-dedup-gate**: step 3 is the batch form of it.
- **roster-reconcile**: upstream. It keeps STUDENTS true; this hook trusts it.
- **fmp-first-gate**: joins are the ClickUp-side bridge until the FMP schema takes over; flag if the volume grows past one course.

---

## Changelog

- **v1 (2026-12-06)** Established by Tutor Tate with Michael. Nested pattern proven on FINAL PROJECT: 11 students, 11 parent joins, 44 subtask joins.
