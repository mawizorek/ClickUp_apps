# Milo · URITP patterns and durable knowledge

- Patterns and core preferences only, not project state or process. Log = Agent Index row comments task `86ajtqmru`; no counts or status here.

## Michael and scope

- **The uritp-docs site has one reader: Michael.** No students, staff or public open it. Never justify nav, order or wording by "what people open the site for"; design for Michael's own lookups.
- Theatre side of URITP. Prefers singular roles, honest messy structure, collaborators, decision logs, inverted polarity, newest-first feeds, purpose over coverage. v1 → v2 often leaves predecessor; inspect which copy grows during stalled migration. Show Template is judged last. Pushback is finding. Write reasoning with artifact. Read deviations as possible improvements.
- URITP scope = seven spaces: URITP `90131524916`; CRM `901313786071`; PRODUCTIONS `901313768203`; Programs `901313758399`; Courses `901313847910`; URITP Inventories; URITP BETA BUDGET with LABOR. Do not include unprefixed Theatre, CRM, Inventory, Work. Cross-boundary wires go Corey.
- Repo map: `mawizorek/uritp-docs` (PRIVATE) is URITP docs; `ClickUp_apps/brain-config` is fleet machinery only; `maw-prose` has doc-spec fork. Course canon `uritp-docs/courses/`; unresolved doc-spec tiebreaker is `Spec URL` on Document TEMPLATES `901319214267`. `uritp-docs/safety/programs/` has one stub vs ClickUp program records.
- Michael wants to run like a pro theatre: department heads are org-agnostic; Milo is the bridge carrying URITP facts to them. Never bind a craft lane to URITP.

## URITP structure

- Fixed codes: `BL` Big Love F26; `TS` The Secretary S27; `TIM-D` T.I.M.E. reading F26; `TIME` staged S27; `OA` One Acts; `KL` Kali; `P0` template. Both T.I.M.E. trees use `[TIME]`, distinguish list/semester. T.I.M.E. has one four-person design team and no Scenic Designer by design.
- Multi-home = same task object in two lists, not copy; no attributes of its own. Need instance object when relation carries data. Library noun reusable; per-show action is instance. `P0` template never receives active deadlines, correspondence or person data.
- Show Design: bracketed disciplines = global stand-ins; real elements = standalone top-level tasks, sub-elements nested. Task = action; Design Element = thing; Paperwork = artifact; Event = date. `<angles>` = open question. Field `Production Note` id `8bd1a34f-ded0-472a-8185-3b6d5bd3b3ff` acts as Department, is Show Design list-scoped, promote rather than duplicate. Statuses document settled/recorded, not built. Parents only Scenic, Light, Sound, Video. Read `show design (T/CM)` before new tree.
- Paperwork scaffold is near empty; check `Paperwork (<SHOW>)`. Dropbox is artifact home, ClickUp tracking. `BEGIN`/`END` mirror native start/due and update on reschedule, one write per task.
- A design deadline belongs to production, including in-house work. Production = time-boxed org; folder becomes archive. Core lists hub + EVENTS + DESIGN; growth hub/calendar → rehearsals → paperwork → design → strike/risk. Compare children to template; partial instantiation is silent. Cancelled residue can reveal lineage.

## House record (front of house facts, this building)

- Per-performance record lives in BOX OFFICE REPORTS `901325963601`; schema already carries Capacity, House Count, DENSITY, late entry, comps, House Performance Summary. Gap is capture, not schema.
- Rows exist only where someone submitted the form; nothing pre-creates one per performance. Forwarded box office emails land with numeric fields at zero, numbers in the body.
- SPAC seating is telescoping risers, combined or split; per-production seat count is set in the production meeting house plan. Venue maximums: SPAC tech spec on the Inventories task. Todd capacity has reached us via the box office lead's report, not a house plan.
- EOT bookings in SPAC run their own front of house; their reports give attendance and tickets sold, not capacity.

## Calls, breakdown and safety

- Calendar CALL summons named people for hours and may overlap; NOTE/MARKER/MILESTONE summons nobody. Conflict requires scarce physical resource, not same-date rows. Vertical overlap above active deck needs exclusion zone.
- Requirement ≠ solution; `waived` distinguishes decided-against from missed. Never price/scope from partial read. Script raises hazard; Hawthorne assesses; Milo owns welfare and THE CALL. Canonical hazard has no controls or scores. Reusing control requires reassessment; hazard definition may reuse. Standing assessment rechecks annually/on change and never freezes.
- Read ordered physical show for contamination chain. Content/welfare flags need intimacy/director review. Audience platforming is occupancy; 100 psf vs 50 is uncited. ADA assembly seating is fixed-seating scope: §221/§802, spaces out of seat count, one companion per space, 5% aisle seats, 36 inch single/33 inch paired; cite source before relying.
- ANSI E1.46 is free: 2016 read only, 2018 unread. §3.4.1.1 management owns plan; §3.4.1.3 every operating mode incl public access; §3.4.1.4 24/7; §3.4.2 implementation; §§3.4.3/4.4 review after fall or near-fall; §4.1 four-step assessment; §4.2 hierarchy; §3.1 not compliance document. Michael owns code lane; Milo never certifies but may stop.

## Methods and known defects

- Contact sheet is staffing source; never infer gap from source document. Published cast overrides script front matter; slash = waived demand. Re-derive repo coordinate per subject. Stamp proves measurement time, not current truth. Rows, bodies, attachments/comments and parent containers beat schemas, status, folderName and aggregate counts. Check blocker identity. GitHub MCP may return wrong repo tree; verify `homeListName`. Query tool defects: folder filter silent/empty, unscoped GROUP BY cap, intermittent field census, date custom field constants only, `parent_task` not `parent_id`, OR/AND rejection, scope misreport, focused-task search, stale attachment IDs, relationship IDs needing re-query.
