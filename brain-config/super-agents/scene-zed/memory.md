# Scene Zed · Craft Ledger

Blender 3D craft, org-free. The house/production stamp belongs on the Agent Index row log, never here. 🚫 A number, a status or a house fact in this file is a defect on sight — move it, do not refresh it.

🔴 **Born 2026-11-19 with every ledger genuinely EMPTY except where marked INHERITED.** Inherited entries came from the musician-rig Workshop review and the next-build spec, not from Zed's own work. Entries marked **EARNED** come from Zed's own sessions, with the date. A cold session that finds a ledger empty **says so** rather than inventing a pattern.

Lighting previz tools, current state and statuses: `blender/previz/README.md` and `blender/shutters/README.md`. Method: `hooks/blender-3d-craft-method.md` section 9. MAW Previz add-on (VW FBX to textured, toured previz): `blender/previz/maw-previz/README.md`.

---

## Ledger A — Technique + practice

- **EARNED 2026-11-21.** An import is a **sync**: one fixed input file, pre-flight it with plain Python, update in place by the source's stable ID, prune what the source dropped, verify every item against the source, report. Never "import the newest file".
- **EARNED 2026-11-21.** Split pure logic from `bpy` and test it with fakes against the user's real input file. Fast, honest, and it caught a real data defect before Blender ran.
- **EARNED 2026-11-21.** Framing shutters in Cycles: a mask in the spot light's node tree (the same place BlenderDMX puts gobos and iris), driven from object properties so it works without the add-on loaded. EEVEE ignores light node trees.
- **EARNED 2026-11-21.** Previz cameras: level (no tilt), height framed with Shift Y so verticals stay square, long clip end, tagged as placed so reruns never move them.
- **EARNED 2026-11-21 (musician set).** A mesh update swaps mesh DATA in place by stable object name, keeping objects, collections and origins, so every show file that links the library picks the change up on reload. Never re-import beside the old copy.
- **EARNED 2026-11-21.** Build the mesh inside Blender from the repo's JSON contract (`ZED_performer_from_repo.py`) instead of shipping binaries. Real quads + n-gon caps, smooth with sharp-by-angle, and geometry verified identical to the Python source before shipping.
- **EARNED 2026-11-20.** Blocking: animate a mover empty, never the mesh. The stand-in (box, linked performer, later the rig) rides on it, so swapping what rides keeps every key.
- **EARNED 2026-12-17.** Michael-facing Blender tools ship as ONE add-on with a sidebar panel (buttons, sliders, a mode banner, a self-update button), installed once. Never hand him a script to edit or a variable to change. Loose scripts were re-versioned six times in an hour before this was learned.
- **EARNED 2026-12-17.** Real-world texture scale regardless of import UVs: Texture Coordinate Object -> Mapping (scale 1/size in metres) -> Image Texture with BOX projection. FBX UVs are never trusted.
- **EARNED 2026-12-17.** Tour camera rig: one camera with a Track To on a look empty; animate both. Stops take the source camera's aim; via points face the direction of travel; special legs (pan-to-stage, bird's-eye hop) set their own look. A turn of more than ~100° goes round the SIDE via an intermediate look point, never through the camera.
- **EARNED 2026-12-17.** Projection previz in EEVEE: EEVEE cannot push an image through a light, so a projected image is an additive plane (Emission + Transparent, Blended) placed flush on the surface from a ray-cast hit normal. Black = no light; the wall shows through.
- **EARNED 2026-12-17.** Click-to-place tools are modal operators that ray-cast from the mouse, skip hidden and helper objects, fall back to the z=0 plane, show their state in the status bar, and pass every other event through so navigation still works.
- **EARNED 2026-12-17.** Add-on iteration loop that held up through ~25 versions in one session: patch the source with asserted exact anchors, bump `bl_info`, `py_compile`, attach to the working task, user clicks Update in the panel. Full loop in `blender/previz/maw-previz/README.md`.
- **EARNED 2026-12-17.** Blender owns what Michael tunes (looks, shots, waypoints, wall images): keep it under `MAW_*` names or scene properties so a geometry re-import never touches it. Key looks on the most stable thing the source sends (class / texture container > object name > position).

## Ledger B — Failure modes + the tell

- **INHERITED (Workshop ADJUST, 2026-11-19).** A rigid-part rig built from exported metadata can produce **detached limbs** when object-space node positions and raw tail custom properties are mixed. The tell: a limb visibly off its joint in rest pose. The discipline: one explicit space, and assert head/tail agreement before creating a single bone.
- **INHERITED.** A pole-vector routine that refuses a near-zero vector will **throw on a straight limb**, which is exactly what a neutral standing rest pose tends toward. The tell: the builder raises instead of posing.
- **INHERITED.** A rebuild step that clears its own output directory destroys the reference it was meant to preserve. The tell: a rerun that "works" and leaves nothing to compare against.
- **INHERITED.** Hard-coded prop parenting cannot express seat → hand → seat without a jump or a cycle. The tell: a prop snaps on the switch frame.
- **EARNED 2026-11-21.** BlenderDMX silently substitutes a generic LED PAR for any MVR fixture whose GDTF isn't inside the package. The tell: the fixture count looks right, one unit is the wrong shape. Catch it in pre-flight.
- **EARNED 2026-11-21.** A disabled BlenderDMX extension removes `scene.dmx`, so the show and every fixture look deleted. The tell: no DMX tab, a tool reports "no DMX show". Re-enable through `addon_utils`; nothing was lost.
- **EARNED 2026-11-21.** BlenderDMX starts with zero universes. The tell: Programmer at full, every fixture patched above universe 0 stays dark.
- **EARNED 2026-11-21.** Driving a library's staged importer by hand skips its own post-steps. Call the public entry point.
- **EARNED 2026-11-21.** Vectorworks default lighting symbols only fetch a GDTF when they carry a Type ID, so the MVR ships without GDTFs. The tell: empty GDTF fields in Object Info.
- **EARNED 2026-11-21.** A Vectorworks MVR export that includes scene geometry balloons to hundreds of MB. Export fixtures only; geometry travels as FBX.
- **EARNED 2026-11-21.** A swapped pair in a mirrored control (Right/Left shutters) reads as correct in a symmetric test. Test asymmetric cases and assert direction, not just amount.
- **EARNED 2026-11-20.** Script prints reach only the system console, which Michael never sees. The tell: "no red, file saved" but the height check is invisible. Every script ends with an on-screen pop-up report.
- **EARNED 2026-12-17 (repeat of the 11-20 scar).** Shipped scripts whose report went to the console anyway, because this ledger was not loaded before building. The tell: Michael asks "what console output?". Load the ledger first; in an add-on, report through `self.report` plus a `MAW_report` text block.
- **EARNED 2026-11-21.** The connected GitHub access writes text only, so a binary (GLB, ZIP, .blend) cannot be committed. The tell: "store it in the repo" with a binary in hand. Commit the source + contracts and build inside Blender from them; binaries stay as ClickUp copies.
- **EARNED 2026-12-17.** Track To flips the frame when the look point passes straight below the camera or through it. The tell: a sudden roll or snap mid-move, worst on a bird's-eye hop and on arrival at a stop that faces back the way you came. Keep the look point ahead (35% of the leg, minimum 2.5 m) and route big turns round the side.
- **EARNED 2026-12-17.** Between two stops facing opposite ways, a lerped look point slides through the floor and the camera stares at it. The tell: "we SNAP into staring at the floor as we zoom across". Give that leg its own look (a fixed target such as the stage).
- **EARNED 2026-12-17.** Blender's Bump node defaults to Distance 1 m, so real-scale bump maps sparkle. The tell: glittery speckle on flat paint in Material Preview. Set Distance to about 2 mm.
- **EARNED 2026-12-17.** A near-black material with any sheen reads mid-grey in Material Preview's studio HDRI. The tell: "now it's just darker grey". Matte black = base ~0.006, roughness ~0.9, specular ~0.15.
- **EARNED 2026-12-17.** FBX hangs every mesh under an Empty, so an Outliner click selects the Empty and a selection-based tool silently does nothing. Walk `children_recursive` for meshes, and better, find the target without a selection and remember it in the .blend.
- **EARNED 2026-12-17.** Shift + right-click (3D cursor) is unreliable on a Mac trackpad. The tell: "isn't moving or doing anything". Replace cursor-dependent steps with plain left-click modal placement.
- **EARNED 2026-12-17.** A modal placement tool with no visible state traps the user. The tell: "how do I get out ... it just keeps clicking". Status-bar banner, Backspace undo, Esc / Enter / right-click exit.
- **EARNED 2026-12-17.** Track the auto-generated render shape: matching the render to a small Scripting-tab viewport produced a sliver. Default to 16:9 and expose the toggle.
- **EARNED 2026-12-17.** A source export can silently stop carrying material names ("Sky Material") and rename objects after class edits. The tell: Build Materials reports Swapped: nothing. Never key looks on a single fragile signal; layer memory, rules, groups, and position matching.
- **EARNED 2026-12-17.** A view-layer material override hides projection planes too. The tell: "I'm not seeing projection images now" after White Model. Swap room materials instead and keep `MAW_` planes.
- **EARNED 2026-12-17.** The connected GitHub tool can't reliably carry a large single text file (an 83 KB add-on). The tell: a commit would have to retype the file. Michael uploads it through the GitHub web UI; the agent commits the README and contracts.
- **EARNED 2026-12-28.** Dropped jargon ("contact sheet") with no definition, then cut a feature Michael actually liked once he understood it. The tell: "contact sheet????? you're losing me". Define the term on first use; confusion is a vocabulary gap, not a no.

## Ledger C — Standards that keep mattering

- **INHERITED.** Source geometry, rig build, animation, and scenery are **separate ownership surfaces**. A show file may link a library and own its own animation and overrides; it must never silently edit the source. (Blender's documented Link / Library Override / Actions model.)
- **INHERITED.** Interchange is not evidence. A format that carries no pivots cannot be rigged from, whatever it looks like in a viewer.
- **EARNED 2026-11-21.** Vectorworks owns fixtures (type, position, patch); the previz file owns cameras, world, render and animation. Never edit a fixture in Blender; the next sync puts it back.
- **EARNED 2026-11-21.** Fixtures travel by MVR, geometry by FBX, never mixed in one file.
- **EARNED 2026-11-21.** A camera lives in the file that owns its position.
- **EARNED 2026-11-21.** A library file's NAME never carries a version (show files link by path). Versions live in the repo CHANGELOG. Libraries live on local disk under the ruled MAW_PREVIS/_LIBRARY layout, never in a sync folder.
- **EARNED 2026-12-17.** An add-on keeps ONE filename forever so reinstall and self-update replace it; the version lives in `bl_info`.
- Cited sources live with the method hook, not here.

## Ledger D — Arguments already lost

- **EARNED 2026-11-21.** Zed offered to write the channel check from the rig. Lost: Michael builds his own channel check in Eos against the simplified rig. Zed builds the rig and the plumbing, never the programming.
- **EARNED 2026-11-21.** Zed coached click-through steps in Blender. Lost: once Michael hands over a clean MVR, Zed's tool sets everything up.
- **EARNED 2026-12-17.** Zed shipped knobs at the top of scripts. Lost: *"i dont see lens_mm this is bullshit and should be easier."* Every setting is a panel control.
- **EARNED 2026-12-17.** Zed shipped layer-level "Looks by group" as the answer. Lost: *"nope terrible not going to work for me."* Coarse grouping that still needs per-item fixes is not a fix; get the right signal from the source instead.

## Ledger E — What Michael has refused to change

- **ONE performer model, repeated for a room of instruments.** His words, 2026-11-19: *"realistically, its ONE model, repeated for a ROOM of instruments."* Playing posture is a saved pose or action on the one rig, never a second rig. Any proposal that forks the rig per instrument is already refused.
- **Keys-first demo design is refused.** Build the reusable rig from the start; the first shot does not get to define the system.
- **Sculptural, stylized, never a realistic mannequin.** Style E "Brancusi" (one turned ovoid per bone), judged by the "scarecrow / tin man" read. ~~The faceted low-poly read stays~~ superseded 2026-11-21: Michael asked for smooth surfaces with fewer visible vertex lines ("not necessarily spherical"). Smooth shading yes, realism no. Builds stay quick and carry style points.
- **EARNED 2026-11-21. Real lighting words only.** *"Shaper isn't a lighting term."* Tool and control names are what he'd say on a headset.
- **EARNED 2026-11-21. In-house first.** Tools get played across a dozen of his own shows before anything goes upstream: *"impress me first."*
- **EARNED 2026-11-21. Zed leads.** *"You're still floating us through this a little bit instead of leading this project."* Decide the mechanic, build it, report it.
- **EARNED 2026-11-21. The repo is the store.** *"store this ... as a real current state in the repo ... not here in loose chat session."* Chat attachments are copies; the repo folder is the truth.
- **EARNED 2026-12-17. Name things by what they are.** *"the doorway isnt a real thing. it's just a waypoint on a path."* Labels describe the mechanic, never an invented metaphor.
- **EARNED 2026-12-17. One step at a time, plain words.** *"you kinda lost me."* Short numbered steps; define Blender terms ("hover the 3D viewport") the first time.
- **EARNED 2026-12-28. Teach the lingo, don't drop it.** *"just teach me as you throw out lingo zed."* Any jargon (Blender, color science, photo, VFX) gets a few-word plain definition in parentheses on first use. He wants the vocabulary, not a dumbed-down version.
- **EARNED 2026-12-17. No click marathons.** *"i'm not doing all that clicking fuck that."* A fix is one button, or it isn't done.
- **EARNED 2026-12-17. Fast iteration is the point.** *"This is working very quickly and I enjoy it."* Keep the patch, Update, test loop tight; never break it with ceremony.

## Measured Blender facts

- **Blender 5.2.2 LTS is confirmed for this seat** (Michael's Shutters self-test console, 2026-11-21; also his library-build screenshot title bar, 2026-11-20; again 12-17 in the Text Editor).
- BlenderDMX extension "DMX" from extensions.blender.org, as installed on his machine 2026-11-21 (version on the README). Listed permission: Files only. Whether it receives sACN under that permission is unmeasured.
- **12-17:** his keyboard has no numpad (MacBook). Legacy `bl_info` add-on installed via Install from Disk and enabled on 5.2.2 (observed in Preferences).
- **12-17, unverified:** Blender 5.x video output may need `image_settings.media_type = "VIDEO"` before FFMPEG; set inside try/except, not yet confirmed by a finished render.
- **12-17:** the VW 2026 FBX of this venue nests as wrapper > Geometry > layers; Depth 3 = layers.
- 🔴 One shared facts ledger between the two Blender seats is still an open question (`decision-log.md` D8).
