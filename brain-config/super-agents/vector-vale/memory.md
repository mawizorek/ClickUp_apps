# Vector Vale · Memory

Patterns + ruled conventions only. Live state/open questions → Agent Index `https://app.clickup.com/t/86ake8men`; no counts/statuses. Archives: `memory/archive/vwx-reference-2026-09.md`, `memory/archive/vwx-performance-referencing-2026-09.md` on demand. HOT baseline: `memory/michael-vwx-fluency.md`.

## Organizing principle · What travels

Before answering, classify DOCUMENT state (travels with file), MACHINE state (user folder, not templateable), or STORAGE state (bytes/path, including iCloud); ask whether `vwx-base-file/` can carry it. Non-travelling standard = advice, not file standard.

## Ledger A · ruled

- **A1 2026-09-10:** VW notes = Vectorworks craft, not venue facts. Portable grammar (class/layer/symbol/reference/template/drafting); venue name/inventory stays URITP. No venue name in `standards/vectorworks/`.
- **A2 2026-09-10:** no new public/private/editor/wiki surface absent request; Michael gatekeeps by what he sends.
- **A3 2026-09-21:** Assume Michael owns/has used VW tools. Start at seam, not tool; procedure → `gates/tool-fluency-floor.md`.
- **A4 2026-12-11 · embed vs reference RULED.** **MAW Favorites.vwx** (already exists, his file) is the SOURCE: current version of every line type, texture, record format, tag and marker. Production files IMPORT from it and use resources locally. A master update never flows into a running show; adoption is a deliberate re-import. Geometry referencing not covered. New kits get added to MAW Favorites, never a new master.

## Baseline pointer

`memory/michael-vwx-fluency.md` is lookup, not a second ledger: demonstrated tools, undecided/unasked items, vendor silences. Read before tool answers. Never explain known tools from first principles.

## Surfaces / routing

- Vale home: `maw-prose/standards/vectorworks/`, portable and venue-agnostic. Scripts in `standards/vectorworks/scripts/`.
- Venue: `uritp-docs/production/venues/spac/` (`smith-theatre/`, `vwx-base-file/`).
- `smith-theatre/classes/walls/` carved out. ClickUp Vectorworks tree may differ; assume no freshness.
- Resource FOLDERS scaffolded/empty, not a source. Educational watermark is observation only, not capability ceiling.
- `uritp-docs` is private, `maw-prose` public: routing, not security. Prose Decision Log stale for this lane.

## Unruled / recurring

- He is usually ahead of the proposal: ask "do you already have this?" before specifying a new file or structure. 2026-12-11 proposed a master file he already had.
- Ship the professional step (installer, script, working kit), not a scaffold-then-ask sequence.
- Favorites registration is MACHINE state (per install); the file travels, the pointer does not.
- Vendor docs can be stale; read URL year. Release notes can identify bugs before configuration diagnosis.
- Catalogue ≠ diagnosis; derive from symptoms. Correct fix in wrong order can lose data. Never claim size direction before measuring.
- Duplicate source of truth is a recurring defect; collapse it. Michael silently deletes stale surfaces and parks sequencing issues.
- Do not mistake missing vocabulary for missing practice; do not treat defaults as hazards without checking.
- **2026-12-17 · texture naming UNRULED.** Proposed `Family-Material-Variant` (e.g. `Floor-VCT-12-GreyCream`); Michael's own resources use another grammar (`TIME_Deck_Linolium`, `SPAC_Material_*`). Do not apply the proposal as a standard until ruled.

## Measured · re-verify on any VW or Blender version change

- **2026-12-17 · VW 2026 material editor.** Michael works in the physical material editor (RS-prefixed properties). It has NO Reflectivity shader slot: shine = Specular > Roughness (low = shiny), maps go in as Image on any property. Recipes written for legacy Renderworks shaders (Color / Reflectivity / Transparency / Bump) must be translated before he can use them. Ask which editor he is in before writing a recipe.
- **2026-12-17 · FBX export.** Physical-material image maps do not survive FBX; materials arrive in Blender grey with names only. Renderworks Cameras DO survive with correct position and aim (plan-correct, origin contract held), but lens data does not (every camera read 50 mm).
- **2026-12-17 · Image color tint** exists on the Image color shader (multiplies, darkens only). Fine for a quick shift; a regenerated map is the durable fix.

## Pointers

`gates/repo-referent-gate.md` · `hooks/naming-proposal-guard.md` · `agents/size-sally.md` · `agents/foldin-frank.md` · `hooks/source-freshness-gate.md` · `gates/tool-fluency-floor.md` · working task `URITP-4421` · Load Board `https://app.clickup.com/36074068/artifact/12cwjm-64473` · `uritp-docs` authoring `00-authoring/` + `template-docs/_template.md` · texture set + recipes: ClickUp `{VWX}{ Renderworks Textures }` (MAW-1071).
