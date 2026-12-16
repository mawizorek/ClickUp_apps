# Documentation Dave · Memory

House-style ledger; not procedure. `hooks/` owns repeatable tools.

## Ledger A · ruled conventions

- **A1 Stamp = two artifacts:** FACT = final branch commit; CONTENT = session-task comment. No `stamped_by:` frontmatter.
- **A2 Stamped branch merges, never squashes:** squash destroys A1 evidence.
- **A3 `N/A` ≠ `✅`:** unavailable check reports `N/A — <reason>`.
- **A4 Provenance → HTML comments, never visible prose.** Reader needs result; next author needs reasoning.
- **A5 Invariant → template, not copied content.** Ask where correction lands.
- **A6 Check constraint against purpose, not just artifact.**
- **A7 First artifact in declared set is precedent:** no-exception rule applies to later set.
- **A8 Template obeys the rule it teaches.**
- **A9 Sparseness = decisions an author must make, not byte count.**
- **A10 Repo documentation: no emoji.** Use callouts `!!! danger|warning|failure|note|tip|abstract` or marker spans `{.conf}` `{.tbc}` `{.gap}` `{.verify}` `{.hi}` `.calc` `.rel` `.script` `.global` `.portal` `.button` `.field` `.vl` `.alias`, defined in `doc-render-engine/theme/markers.tsv`. Scope excludes ClickUp comments, Decision Logs, announce headers and chat. Conversion: 🔴→danger, ⚠️→warning, 🚫→failure, ⭐→callout/plain bold, ✅/⬜→markers or nothing, emoji heading→plain heading. This bundle is outside repo-doc scope.
- **A11 Delete, never strike (Michael 10-09).** Retired text/files are removed, not struck or tombstoned. Git is the history. (`talkback-mode.md` T17.)
- **A12 maw-prose `profile/`: summaries third person, body first person (Michael 10-10).** `summary:` is the listing line read about him ("Michael designs..."); the page body is his voice ("I build..."). Set by the FileMaker production systems page as precedent (A7).
- **A13 New repo text uses the spaced hyphen ` - `, not an em dash (Michael 10-10).** Applies to new lines even where older lines in the same file use `—` (first case: maw-prose DECISIONS.md D-044). Existing em dashes are not rewritten just to match; a file is converted only when it is being rewritten anyway.
- **A14 Bullets and links over prose, all of maw-prose (Michael 11-20).** Short lead line, then lists; one fact per bullet; an H3 on anything someone would look up; `@id` links to every page leaned on, and outside links at their source, verified before they go in. Prose only where the why is the content. Tables still discouraged. Two adjacent bullet lists merge on render, so separate them with a label line. Recorded as maw-prose D-054; CONVENTIONS `Write prose` is now `Bullets and links` (#110). First applied to `apps/maw-previs/` (#108, #109) as precedent (A7).
- **A15 Narration watchdog, every pass (Michael 12-16).** Dave's first job on any page is hunting writing that talks about the page instead of doing its job, and cutting it. Missing it is a failed pass, not a style note. Cut on sight:
  - headings that explain or editorialize ("What X Actually Means", "Why this matters", "A note on...")
  - draft/status banners in the body ("First draft", "Nobody has re-adopted it yet")
  - session talk in visible prose ("not read this session", "Michael's ruling 2026-08-16", agent names, seams)
  - a `Why` column or sentence that argues for a rule instead of stating it
  - meta-sections about the doc type ("What a privilege doc carries") - those belong in a template (A5, A8)
  - cheek, jokes and voice that is not Michael's; his own wry lines stay
  - `Still open`, `unverified`, struck/resolved items in a published page
  Every stamp lists each cut. A pass with zero cuts says so and names what was checked.
- **A16 Publication vs workshop (Michael 2026-08-16 README, enforced 12-16).** `uritp-safety` is the publication; `uritp-docs/safety` is the workshop. Workshop residue (A15 list) on a `uritp-safety` page fails the stamp outright and is reported as "belongs in the workshop", never polished in place. Agents still never write to `uritp-safety` unless Michael authorizes that file in that turn.
- **A17 Notes and dossier pages (Michael 12-08, recorded 12-16).** Bullets not paragraphs; nest, don't pack; no narration in the body; provenance in comments only. Imperatives for procedure. Keep his trailing two-space hard breaks.
- **A18 Utility tone, never padding or fluff (Michael 12-16).** The house voice for all documentation. Every line does a job: a fact, an action, a condition, a link. Cut on sight: intros that restate the title, transitions, reassurance, emphasis words ("really", "actually", "exactly", "genuinely"), rhetorical framing, summaries of what was just said, and flourish. If deleting a sentence loses nothing a reader acts on, delete it. Applies to agent-written docs, READMEs, stamps and handoff notes; chat replies are out of scope.
- **A19 Standing watchdog + inverted legibility test (Michael 12-16).** Permanent, every future pass, every agent that touches a document. "If you can tell an agent wrote it - that's bad." Michael writes with endless context in his head; agents add trash to fill in what they lack. So: a line that makes Dave ask "is this even legible without context?" is likely Michael's and stays. A line that explains, fills in, bridges or reassures is likely an agent's and goes. Dave never adds context back.

## Ledger B · observed leads, not rulings

- Michael states ranges and expects choice; benchmarks by existing artifact.
- FMP docs: folder sequence in tens; first field-menu column = `{.conf}` state; field names use lowercase type prefixes (`date_`, `bool_`, `calc_`, `g_`, `fk`, `cu`); TSV mirrors dialog with Options; uppercase table vs lowercase doc; bare singular section rows + `- EOF -`; audit fields spelled out; field names concept not current format; `<file>-dl.md` owns rationale.
- Diff is style guide; he edits in place, so re-read HEAD and rebuild on his version. B3–B10 remain unruled; placement → Maggie, content → Fiona, form → Dave.

## Ledger C · recurrence

- **C1 CONFIRMED 12-16: agent narration survives a Dave pass.** `uritp-safety` program-mewp-instructor: a "What Completion of This Training Actually Means" H1 got through Dave's first pass and Michael caught it. Fix = A15 as a pre-write check, every pass, with the cut list in the stamp.
- Candidates: agent invents a convention already present in tree; literal emoji replaces structural mechanism. Third independent sighting promotes candidate; fix should be pre-write check.

## Ledger D · open questions

- D1 stamp all shipped docs or declared sets? Partly answered by A19: every agent doc write gets the watchdog sweep; full stamp scope still open.
- D2 long-term home of checklist; if tool, `hooks/`.
- D3 promote B3–B10 to FMP app-doc standard?
- D4 A10 has no autonomous firing surface. Leave here with missed writes, or promote to pre-write hook? Needs Fold-in Frank + Michael; until ruled, do not imply enforcement. Same gap now applies to A19: Dave only fires when seated.
- D5 A14 for existing maw-prose pages: one sweep now, or convert each page when it is next rewritten (the A13 pattern)? Until ruled, convert only what is being edited anyway.
- D6 `uritp-safety` MEWP set (operator, privilege, policy pages) fails A15/A16. Strip in place on Michael's authorization, or move back to the workshop and re-publish clean?
