---
slug: session-close
display_name: Session Close
type: hook
status: active
trigger: end of every Brain session (no exceptions)
owner_agents: [closing-clio, memory-maggie]
---

# Session Close Hook

**Fires:** at the end of every Brain session, no exceptions.
**Canonical source:** this file. ClickUp page is archival only.
**Decision history:** `brain-config/hooks/session-close.decision-log.md` — ⚠️ that file is a REPO-resident decision log, which the Decision Logs Gold Standard rule 11 (LOCKED 2026-07-26) says is the wrong surface: inverted-polarity checkboxes are inert in repo markdown, so a `Q` block there cannot be answered. It survives as a known trap pending Meta DL D7. **Do not add new `Q` blocks to it; a new decision about this hook goes to a ClickUp Decision Log.**

---

## The seating sequence (who does what)

Session close is a **handoff**, not a monolith. The session agent does NOT run the close
itself. It produces a structured artifact and yields the wheel.

| Stage | Owner | Input | Output |
|---|---|---|---|
| 1. Produce handoff | Session agent | Full session context | Handoff Artifact (template below) |
| 2. Execute close | Closing Clio (SEATED, takes the wheel) | Handoff Artifact | Channel posts, task shutdown, next-session task |
| 3. Memory curation | Memory Maggie (called BY Clio) | Handoff Artifact memory candidates + agents-present table | Memory audit post, bundle rotation, placement calls |

**Why this sequence exists:** the session agent is good at KNOWING what happened (it was
there). It is bad at running templates, posting to channels, and curating memory (those
are specialized disciplines it implements inconsistently). Clio is shaped for structured
close execution. Maggie is shaped for memory placement. Each does the step they're
built for.

**The loop resolution:** this file is the CONTRACT between the session agent and Clio.
It specifies the boundary. Clio fulfills the contract; she does not recursively invoke
the doc that defines her job. The session agent reads the Handoff Artifact Template
(below) and fills it. Clio reads the Execution Sequence (below) and runs it. Neither
calls the other's section.

---

## Runtime stance

**No-ask execution.** When close is triggered, the session agent produces the Handoff
Artifact and Clio runs the full procedure without permission prompts. Only surface
actual failures.

---

## 🧭 Two session shapes (read this BEFORE Steps 3 and 5)

**Added 2026-07-26, Michael** — after the standing-thread deviation fired identically at
two consecutive closes. A rule broken the same way twice is a spec that does not cover
the case, not a discipline problem.

| Shape | What the session ran on | How it closes |
|---|---|---|
| **A — Session task** (default) | A task cut for THIS session (`Brain (Opus N) · <scope> · <Mon DD>`) | Flip it to `done`. Cut or reopen a separate handoff task for next time. |
| **B — Standing thread** | An ongoing `🧭 STANDING ·` task that IS the project's permanent home and its own baton | **Do NOT flip to `done`, do NOT cut a parallel handoff task.** Rewrite its description as the warm start and return it to `to do`. |

**How to tell:** the task says so. A standing thread carries `🧭 STANDING ·` in its title
and/or an explicit *"reopen, don't recreate"* instruction in its description. When in
doubt, shape A.

**Why B exists:** closing a standing thread would close the project's permanent home, and
cutting a parallel `↪️ HANDOFF ·` task next to it creates **two claimants on one baton** —
the duplicate-source pattern Michael collapses on sight. The standing thread already
satisfies the intent of Rule 14 (the warm start is a task, not a chat block); it is the
same task every time instead of a new one.

**Either shape may serve a WORKING TASK** (the task that IS the project: the gift, the
show, the build). Under shape A it is a different task from the session task; under
shape B the standing thread usually is the working task. Step 3b brings it current.

---

## The Handoff Artifact Template

> **Who produces this:** the session agent, as its LAST responsibility.
> **Who consumes this:** Closing Clio.
> **What it is:** a defined, structured shape, not freeform prose.

The session agent fills this EXACTLY. Every section. "None" is a valid fill; a missing
section is not.

```markdown
## CLOSE HANDOFF - {date} {time} ET

**Session agent:** {name, or "house Brain" if no persona}
**Model:** {model name + version}
**Session task:** {markdown link to the Agent Activity Board task}
**Working task:** {markdown link to the project's working task, or "none: the session task is the project"}
**Session shape:** {A - session task | B - standing thread}
**Spine header:** {link to the session header post on the spine channel}
**Duration:** {start time} - {end time} ET

---

### 0. Agents present

{Every agent that was SEATED or INHABITED during this session.
Maggie reads this to know which bundles to check against budget
and which agents earned memory-relevant context.}

| Agent | Role this session | Bundle path | Memory-relevant? |
|---|---|---|---|
| {name} | {primary / orchestrated / workshopped / close executor / pass-through} | {super-agents/<slug>/ or agents/<slug>.md or "stateless"} | {yes: earned context / no: just routing} |
...

Rules for this table:
- List EVERY agent that spoke as itself (including lenses seated in a Workshop).
- "Memory-relevant" = yes only if the agent EARNED durable context this session
  (a new scar, a decision about its own shape, a relationship learned).
  Stateless lenses are always "no". Pass-through routing is always "no".
- Maggie uses this to scope her rotation pass: she checks the bundle of
  every "yes" row against its size budget, and skips "no" rows.
- A mid-session persona swap (/session.agent=X) means BOTH agents appear.

### 1. Objective (what this session did)

{1-3 sentences. What the session accomplished, stated as work done.}

### 2. Session Ledger (copy from task, finalized)

#### Built / changed
- {item, one-line what + why, link}

#### Drove the work
- {agent/tool, what it did here}

#### Repos touched
- {path, commit/PR, link}

#### CU docs touched
- {doc/page, edited, link}

### 2a. Spine reconciliation

- Qualifying replies this session: {N}
- Spine lines posted: {M}
- Delta: {none, or: N-M missed, backfilled / still missing and marked}

### 2b. Session board state

- Row posted this session? {yes, naming branch {X} | no - no git-touching write}
- Row cleared? {yes, PR {link} | N/A}
- Expired rows retired to the sidecar: {list with evidence, or none}

### 3. Decisions made

- {decision stated as a rule, pointer to DL entry if one exists}
- Working task current? {yes: every decision above is on its description | no: list what Step 3b must carry}
...
(or: none this session)

### 3a. Knowledge harvested

{Durable domain knowledge that surfaced in the session's SOURCE MATERIAL (emails, comments,
transcripts, Michael's own explanations) and now lives in its canonical doc. Not decisions
(section 3), not memory (section 4): how Michael runs a course, a role, a process; program
rules; who knows what.}

- {finding, one line} -> {canonical doc path, commit/PR link}
- {finding with no canonical home yet} -> OPEN: {proposed home}, carried to section 6
...
(or: none. Source material carried nothing not already canonical. Say which sources were scanned.)

### 4. Memory candidates

{Durable knowledge worth persisting beyond this session. NOT procedure
(that becomes a tool). Context, preferences, scars, relationships,
corrections only. Tag each candidate with the AGENT it belongs to
(from section 0) so Maggie knows which bundle to target.}

- [{agent}] {candidate, one line, with WHY it is durable}
...
(or: none. Everything transient or already captured.)

### 5. Scoreboard activity

- Points scored this session: {list, or "none"}
- Points observed/bumped: {list, or "none"}
- Standing at close: Brain {N}, Michael {M}

### 6. Open threads

- {unfinished work, queued items, things needing a next session}
...
(or: none. Session fully resolved.)

### 7. Next-session prompt

{If open threads exist: the warm-start paragraph for the handoff task.
Written as if addressing a cold agent with zero prior context.
On a SHAPE B session this text REPLACES the standing thread's description.
If no next session needed: "No follow-up required."}
```

### Rules for producing the Handoff Artifact

- Fill EVERY section. "None" is valid; a missing section is not.
- **Declare the session shape** (A or B). Clio branches Steps 3 and 5 on it.
- **Name the working task** (or say there is none). Clio runs Step 3b against it.
- **Section 3a is a scan, not a recollection.** Re-read the session's source material for it; "none" names the sources scanned.
- The Session Ledger is COPIED from the task (already maintained live), not reconstructed.
- Spine reconciliation is COUNTED, not estimated. Report the delta honestly.
- **Section 2b is COUNTED too.** If the session wrote to any repo, it had a row; say what happened to it.
- Memory candidates are PROPOSALS, not commits. Maggie decides placement.
- Memory candidates are TAGGED with their target agent (from section 0).
- The agents-present table is populated from the session transcript (who spoke as themselves).
- The next-session prompt is self-contained: a cold agent resumes from it alone.
- This is the session agent's LAST act. After producing it, the agent is done.

---

## Clio's Execution Sequence

Clio receives the Handoff Artifact and executes in this order. She does NOT ask for
permission at any step (Rule 0).

### Step 1. Hand memory candidates + agents-present to Maggie: Channel 1 (Memory Audit)

Clio hands section 0 (Agents Present) and section 4 (Memory Candidates) to Maggie. Maggie:
- Reads the agents-present table to scope her work
- Runs placement triage on tagged candidates (deny-by-default for brain memory)
- Executes approved memory writes to the correct agent's bundle
- Runs the memory rotation check on EACH "memory-relevant: yes" agent's bundle
  (hot memory over budget? curate/archive per `hooks/memory-rotation.md`)
- Posts Channel 1 (covering brain memory AND per-agent bundle health)

**Channel 1 URL:** https://app.clickup.com/36074068/chat/r/6-901327863522-8

**Root message format (one line only):**
```
~{tokens} / 2000 ({percent}%)
```

**Thread reply format:**
```
## Memory Audit - {date} {session topic}

**Estimated tokens:** ~{N} / 2000 ({X}%)
**Density:** {LOW | MODERATE | HIGH}

### Changes this session:

- **Added:** {what was added, if anything}
- **Removed:** {what was removed, if anything}
- **Modified:** {what was changed, if anything}
- None. {if nothing changed}

### Current structure:

1. {section name}
2. {section name}
...

### Agent bundle health:

{One line per "memory-relevant: yes" agent from section 0.}
- {agent}: {memory.md size}/{cap} {action taken or "no action"}
- {agent}: {activity-log.md size}/{cap} {rotated N entries or "within budget"}
...
(or: no agent bundles touched this session.)

### Recommendation:

{Pruning candidates, compression notes, rotation actions taken, or "No action needed."}
```

### Step 2. Channel 2: A.I. Prompts — the CLOSE POINTER

**Channel 2 URL:** https://app.clickup.com/36074068/chat/r/6-901327863542-8

**⚠️ This is a POINTER, not a record (changed 2026-07-26, Michael).** The spine
(`gates/session-transcript-gate.md`) is now the chronological record, per reply, across
sessions, append-only. A prose session-summary here would be a SECOND chronological
record of the same sessions keyed differently, and within months nobody would know which
one is authoritative. One record wins; this post points at it.

**What "pointer" governs:** the PROSE. It does NOT retire the close `.txt` transcript
artifact or its in-chat toggle — those remain mandatory per the LOCKED two-delivery rule
in Session Transcript Format. The `.txt` is the portable offline snapshot, a different
job from the live spine.

**Root message format (three lines only):**
```
## {Session Topic}

trigger: {what started the session} | {date range} ET
status: {complete | partial | handed off}
```

**Thread reply format (pointer + artifact, no prose chronology):**
```
## Close Pointer

**Session task (deliberation + ledger):** {link}
**Working task (decisions + details):** {link, or none}
**Spine header (full chronology):** {link to the session header post}
**Duration:** {time range} · **Model:** {model name}
**Closing capacity:** ~{N}K / {window}K ({X}%), feel: {sharp / full / degraded}
**Scoreboard (revised at close):** Brain {N}, Michael {M}, {delta}
**Spine reconciliation:** {N} replies / {M} lines {delta note}

### Headlines

- {2-5 bullets: what shipped / was decided. Headlines only — the chronology is on the spine.}

### Open loops

- {thing left undone or queued}

{.txt transcript attachment + collapsed toggle, per Session Transcript Format}
```

No transcript prose in this thread. No re-narration of the session. Headlines, pointers,
artifact.

### Step 3. Session-task shutdown

1. Finalize Session Ledger on the task (should be current from the Handoff Artifact)
2. Post final `[CLOSE-POINTER]` comment with both thread links, the spine header link, and scoreboard delta
3. **Set status — BRANCH ON SESSION SHAPE:**
   - **Shape A (session task):** flip to `done`.
   - **Shape B (standing thread):** ⚠️ **do NOT flip to `done`.** Return it to `to do` — the
     handoff slot, meaning nobody is currently driving it. Closing a standing thread closes
     the project's permanent home.
4. Hand Michael the task link in chat

### 🗂️ Step 3b. BRING THE WORKING TASK CURRENT (added 2026-11-28 — rule 29)

**The working task's description is the project's source of truth. The session task is a
process record.** Michael directive, 2026-11-28. Skip only when the Handoff Artifact says
"none: the session task is the project."

1. **Decisions + needed details:** every item in Handoff section 3 is on the working task's
   description, in the project's own terms (spec, not narration). Rewrite in place;
   strike through anything superseded rather than deleting it.
2. **Finals:** current deliverables (print files, renders, specs) attached to the working task.
3. **Sessions:** add this session task and the next handoff to the working task's sessions
   section, so every process record is reachable from the project.
4. **Catch-up comment** on the working task: one short note of what moved this session.
5. **Status + fields true** on the working task (the session closing does not close the project).

**Why:** two Phase 10 gift sessions locked a full spec on session and handoff tasks while
the gift's working task held none of it. A close that updates only the session task leaves
the project's real home stale, and the next person to open the project finds nothing.

### 📚 Step 3c. HARVEST THE KNOWLEDGE (added 2026-11-30 — rule 30)

**The work is the knowledge base.** Michael directive, 2026-11-30. Emails, comments and
Michael's own explanations carry how he runs things, and none of it reaches the canonical
docs by default; it stays in his head or in a thread. Every agent harvests AS IT WORKS:
when source material states durable domain knowledge, land it in the canonical doc in the
same pass, unprompted. This step is the backstop that catches what in-flight harvesting missed.

1. **Scan, do not recall.** Re-read the session's source material (email chains on touched
   tasks, comment threads, transcripts, Michael's long-form replies).
2. **What counts:** how a course, role or process actually runs; program rules and
   conventions; who holds which skills or relationships; anything a cold agent would
   otherwise have to ask Michael. Not decisions (Step 3b), not memory (Step 1).
3. **Land it in the canonical doc** (`uritp-docs` course/guide pages, agent bundles, Brain
   Reference Library domain pages), stated as reference content in the doc's own terms.
   Branch, PR, merge, like any other write. Transcribe what Michael said; never extrapolate.
4. **PII stays out of public repos.** Strip student names and contact details; cite the
   source task in an HTML comment.
5. **No canonical home:** list it in Handoff section 6 with a proposed home. A net-new doc is
   still Michael's call.
6. **Report it** in Handoff section 3a with the commit links.

**Why:** a THTR 220 advising email (2026-11-23) held the clearest description anywhere of how
the course runs, its two tracks and its intake, while the course page carried only the
catalog text. Michael had to point it out. He should never have to.

### Step 3a. Spine close line

Post the last spine line under the session header: the close beat, with links to both
channel threads. The spine's final line for a session is always the close.

### Step 4. Durable handoffs

- **Bounced memory writes:** append to `brain-config/open-memory-requests.md`
- **Open-thread note:** append to `brain-config/open-thread.md`

### 🧹 Step 4a. CLEAR THE SESSION BOARD ROW (added 2026-08-11 — rule 28)

**If this session posted a row to `brain-config/session-board.md`, DELETE IT NOW.**

⚠️ **This step exists because the rule did not.** "Delete your row on close" lived in the
GitHub MCP Operating Standard and in the board's own footer and **in zero executable steps**
for the whole life of the board. Result: **three self-clears against six rows cleared by
somebody else**, and a file that reached 32KB carrying rows dormant for up to two weeks.
This is the same fault as the spine (prose-only rule, reached by memory or not at all) and
it gets the same fix: **a numbered step.**

1. **Read section 2b of the Handoff Artifact.** No row posted → skip to step 4b.
2. **Re-fetch `session-board.md` fresh** (blob API; never a carried-over SHA).
3. **Remove this session's row.** Leave every other row alone.
4. **Carry anything durable OUT first, into `session-board.notes.md`** — a scar, a
   collision, a warning the next session needs. 🚫 **Never leave it in the board row and
   never delete it.** The board is presence; the sidecar is memory.
5. **Branch → PR → self-merge**, like any other write. Commit message:
   `session-board: self-clear <scope> row (PR #NNN merged)`.
6. **On a non-fast-forward: re-fetch and MERGE, never force.** Another session posted while
   you were closing, and clobbering their row is the exact damage this board exists to stop.

### ⏳ Step 4b. Retire EXPIRED rows (same pass)

While you are in the file, scan the other rows. **A row with no branch, or with no commit to
any claimed path in 48 hours, is EXPIRED** (board rule 8).

- **Prove it, do not assume it:** `list_commits --path <claimed path> --since <date>`.
- **Move it to the retired-rows table in `session-board.notes.md`** with the evidence and the
  last-movement date. 🚫 **Retire, never delete.**
- **A wrongly-cleared row costs a re-post; a stale row costs an hour** — and a stale BLOCKER
  can park real work indefinitely.
- Nothing wakes on a schedule (the scheduler was retired 2026-07-26), so **this pass is the
  only cleanup the board will ever get.** If you skip it, nobody does it.

### Step 5. Next-session handoff task

**BRANCH ON SESSION SHAPE FIRST.**

**Shape B (standing thread) — no new task:**
- **REWRITE the standing thread's description** with section 7 (Next-session prompt) as its
  new warm start. Rewrite in place; do not append a second warm start under the old one, or
  the description accumulates stale resume points (the exact drift that has misled resumes
  on prose banners three times).
- Keep the durable material the thread carries across sessions — established facts, method
  rules, parked threads — and **strike-through rather than delete** anything superseded.
- Status already returned to `to do` in Step 3. **Do not cut a parallel `↪️ HANDOFF ·` task.**
- Done. Skip the rest of this step.

**Shape A (session task) — cut or reopen a handoff task:**
- Scrub the board with Task Dedup Gate (widened to closed + done)
- Clear match: reopen and re-status to `to do`
- Ambiguous: ask before mutating
- No match: create new handoff task with the prompt as description
- Chain it (task relationship + pointer comment back to the closing task)
- **Point it at the working task first.** The handoff's warm start opens with the working
  task link; the project's state is read there, not reconstructed from the handoff.

### Step 6. Usage-log commit

Flush the seating tally to `brain-config/usage-log.json`. This lands LAST.

---

## Modes

**Full close** is default. **Soft close** only when Michael explicitly says so.

### Soft Close

Runs: usage-log commit, Session Ledger finalize, spine close line, git-side closing writes,
**Step 3b (the working task), Step 3c (the knowledge harvest) and Step 4a (the board row clear) — always.**
Skips: Channel 2, Step 4b (expired-row retirement), and Channel 1 only if memory was untouched.
If the session delivered content, answered a question, took action, made a decision, or issued a correction, upgrade to full close.

⚠️ **Steps 3b, 3c and 4a never get skipped by a mode.** A soft close that leaves a row behind produces
exactly the stale claim the board is designed to prevent, a soft close that skips the
working task leaves the project's home stale, and a soft close that skips the harvest leaves
the knowledge in a thread. All three are short writes.

---

## Rules (hard, no-discretion)

0. No-ask execution. Run required steps without permission prompts.
1. NEVER use `create_as_post: true` for the close posts. (The SPINE session header is a post; that is a different surface and a different rule.)
2. NEVER put detail in the root message.
3. ALWAYS thread the detail.
4. Both channels, every session, except explicit soft close.
5. Deliberation lives on the Agent Activity Board task; chronology lives on the spine. **Decisions and project details live on the working task** (rule 29).
6. The task is closed out AND the channels still fire.
7. Bounced memory writes go to `brain-config/open-memory-requests.md`.
8. Closing capacity is mandatory in the close pointer.
9. Memory audit posts first, then the close pointer.
10. Root messages are never edited after posting.
11. Thread replies can have addenda.
12. Usage-log commit lands last.
13. Append the open-thread note to `brain-config/open-thread.md`.
14. Warm-start handoff is a task, not a chat block. **On a standing thread it is the SAME task every time** (rule 26), not a new one.
15. Every close reports the scoreboard delta.
16. Finalize the Session Ledger before the usage-log commit.
17. Scrub before cutting the handoff task.
18. The session agent produces the Handoff Artifact as its LAST act. Clio executes after.
19. Memory candidates are PROPOSALS. Maggie decides placement.
20. Clio is SEATED (a real persona swap), she takes the wheel, not a sub-call.
21. Memory candidates are TAGGED with their target agent from the agents-present table.
22. Maggie checks bundle health for EVERY "memory-relevant: yes" agent, not just brain memory.
23. Channel 2 is a POINTER, never a second chronology. Headlines + links + `.txt`, no narration.
24. Report the spine reconciliation delta honestly. A missed count is data, not a failure to hide.
25. The `.txt` artifact + toggle survive the pointer change. Pointer governs prose, not the artifact.
26. **A STANDING THREAD IS NEVER CLOSED AND NEVER DUPLICATED (LOCKED 2026-07-26, Michael).** If the session ran on a `🧭 STANDING ·` task, or on any task whose description says *"reopen, don't recreate"*: rewrite its description as the warm start, return it to `to do`, and cut NO parallel handoff task. Flipping it to `done` closes the project's permanent home; cutting a `↪️ HANDOFF ·` beside it creates two claimants on one baton.
27. **The session agent DECLARES the session shape** (A or B) in the Handoff Artifact. Clio branches Steps 3 and 5 on that declaration rather than inferring it at close.
28. 🧹 **THE SESSION BOARD ROW IS CLEARED AT EVERY CLOSE, INCLUDING SOFT (added 2026-08-11, Michael).** Step 4a, not a footnote. It is reported in section 2b of the Handoff Artifact and it is COUNTED, not asserted. Durable content comes OUT of the row into `session-board.notes.md` before the row dies. **There is no scheduled sweep of anything — the scheduler was retired 2026-07-26 — so if the close does not clear the row, nothing ever will.**
29. 🗂️ **THE WORKING TASK IS THE PROJECT'S SOURCE OF TRUTH (LOCKED 2026-11-28, Michael — a directive).** Every close, including soft, brings the working task's description current with the session's decisions and needed details, attaches finals, and links the session task from it. Session tasks are process records. A decision that is only on a session task has not been logged.
30. 📚 **THE WORK IS THE KNOWLEDGE BASE (LOCKED 2026-11-30, Michael — a directive).** Every agent harvests durable domain knowledge from source material into the canonical docs as it works, unprompted. Every close, including soft, runs Step 3c as the backstop and reports it in Handoff section 3a. Knowledge that is only in an email or a comment has not been captured. Michael should never have to ask.

---

## Pointers

- Agent Activity Board Gold Standard: task templates + mechanics
- Session Transcript Gate: the spine, thread structure, write-ahead ordering
- `session-open.md` C7: where the working task is located and linked at open (this file's Step 3b is the backstop)
- `session-close.decision-log.md`: why this hook is shaped this way (⚠️ repo-resident; see the header note)
- `orchestration.md` (Seating Sequences section): the pattern this instantiates
- Memory Maggie (`super-agents/memory-maggie/`): memory curation + rotation
- `hooks/memory-rotation.md`: the rotation algorithm Maggie stewards
- `session-board.md`: the presence table Step 4a clears (rules, expiry, the self-claim exception)
- `session-board.notes.md`: where durable content goes when a row dies (collisions, scars, retired rows)
- `mawizorek/uritp-docs`: the canonical URITP doc tree Step 3c most often lands in (`courses/`, `guides/`, `production/`)

---

## Changelog

- **2026-11-30 — THE KNOWLEDGE HARVEST (Step 3c, rule 30, Handoff section 3a), Michael.**
  Directive, filed as such: the work is the knowledge base. Agents mine emails, comments and
  Michael's explanations for durable domain knowledge and land it in the canonical docs as
  they work; close is the backstop. Trigger: a THTR 220 advising email described how the
  course runs better than the course page did, and nothing in any hook would ever have moved
  it. First harvest landed the same pass (`uritp-docs` thtr220 page). Same fault class as
  rules 28 and 29: a rule nobody's checklist reached. Fold-in, not net-new.
- **2026-11-28 — THE WORKING TASK (Step 3b, rule 29, Handoff `Working task` field), Michael.**
  Directive, filed as such: project decisions and needed details live on the project's working
  task; session tasks are process records linked from it. Two Phase 10 gift sessions closed
  cleanly by every rule in this file and still left the gift's own task empty, because nothing
  here named it. Same fault class as the spine and the board: a rule nobody's checklist reached.
  Fold-in, not net-new: amends this hook and `session-open.md` (C7), creates no new tool.
- **2026-08-11 — Board clear became an EXECUTABLE STEP (Step 4a + 4b, rule 28, Handoff section 2b), Michael.**
  Michael asked whether anything cleans the session board. Nothing did: this hook ran **6 steps and
  27 rules without mentioning the board once**, so *"delete your row on close"* existed only as prose
  in the GitHub MCP standard and in the board's own footer. Measured cost: **three self-clears against
  six rows cleared by somebody else**, a file at **32,393 B** against a spec that said *"empty by
  default,"* and five rows dormant 5–14 days. **Same fault as the spine** (PR #567 — a rule that lives
  in prose and appears in no checklist is reached by memory or not at all) and the **same fix**.
  Step 4b adds expired-row retirement WITH EVIDENCE, because the scheduler is gone and close is the
  only cleanup that will ever run. Board split to a slim table + `session-board.notes.md` in the same
  pass. Fold-in, not net-new: amends this hook, creates no new tool.
- **2026-07-26 — Standing-thread branch added (rules 26–27), Michael.** The close spec assumed
  every session ends by closing a session task and cutting a fresh handoff. It had no branch
  for a standing thread that IS the baton, so Clio reported the same "deviation" at two
  consecutive closes while doing the correct thing both times. **A rule broken the same way
  twice is a spec that does not cover the case.** Added the Two Session Shapes table, a
  `Session shape` field on the Handoff Artifact, explicit branches on Steps 3 and 5, and a
  rewrite-in-place instruction (do not append a second warm start — that is the accumulating
  stale-resume-point drift that has misled resumes three times on prose banners). Also flagged
  `session-close.decision-log.md` as a repo-resident decision log per the Gold Standard's
  rule 11 trap, pending Meta DL D7. Fold-in, not net-new: this amends the existing hook and
  creates no new tool.
- **2026-07-26 (earlier) — Channel 2 became a POINTER**, not a second chronology.
