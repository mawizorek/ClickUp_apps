# MAW Previz (Blender add-on)

A single Blender add-on that turns a Vectorworks FBX export into a textured, lit, camera-toured previz. Owner: Scene Zed. Built 2026-12-17 with Michael, and the shape is ruled: one panel, no scripts to edit.

## Where the source lives

- **Canonical file:** `maw_previz_addon.py` in this folder. Until Michael uploads it here by hand (the connected GitHub tool can't reliably carry an 83 KB file), the newest copy is the newest `maw_previz_addon.py` attachment on ClickUp task MAW-1071 `{VWX}{ Renderworks Textures }`.
- **Texture generator:** `maw_texture_generator.py` (Python with numpy and PIL, using seamless FFT noise). It rebuilds every map in the texture pack. The pack zip also sits on MAW-1071.
- **Install:** once, through Blender Preferences > Add-ons > Install from Disk. After that, updates go through the panel's **Update Add-on from Downloads** button, which picks the highest `bl_info` version among `~/Downloads/maw_previz_addon*.py`.

## What's in the panel (N > MAW)

- **View row:** Plan View, Tour View, Hide/Show Roof (viewport only).
- **1 · Look:** texture folder, Build Materials, Black Deck, Paint Selected, Paint All Named Like (name rules), Remember Looks, Copy Looks from Old .blend (matches by position and size), Looks by group (VW classes, layers or texture containers, at a chosen Depth), Re-import Venue FBX.
- **2 · Tour:** lens, move and hold seconds, bird's-eye height, 16:9, Build Tour, Play/Stop.
- **3 · Fix a stop:** a stepper card (camera vs waypoint, Prev, Steer This, Next), Keep Shots in Blender (`MAW_Stop_<LABEL>`), Reset Shot to Vectorworks, Steer Selected Waypoint, Add Waypoints (click the floor), Clear Waypoints. A STEERING banner shows with a Done button, and Done returns to the frame you were working on.
- **4 · Wall images:** Fit Image to Surface (click an object), an image list with show/hide and delete, Re-fit Images to Surfaces, width and brightness. The images are additive emissive planes that remember their target and re-fit after a re-import.
- **5 · Light:** White Model (a material swap that keeps the images), Work Lights, Pre-show, Cyc Glow, Tame VW Lights, Lights Off, Exposure.
- **Export video:** Quick Preview (viewport capture), Draft Render (50%, low samples, every 2nd frame at half fps), Final Render.

## Ownership rules

Vectorworks owns the geometry. Blender owns the looks, the shots, the waypoints and the wall images. Everything Blender owns is named `MAW_*`, or stored as scene properties (`MAW_LOOKS`, `MAW_RULES`, `MAW_GROUPS`, `MAW_DECK`, `MAW_POINTS`), so it survives **Re-import Venue FBX**, which removes and replaces every non-`MAW_` object.

## Dev loop (how a cold agent continues this)

1. **Get the source into the sandbox:** load the newest `maw_previz_addon.py` from this folder, or from the MAW-1071 attachment if this folder is still empty.
2. **Patch it in Python** with exact-anchor string replaces, and assert that every anchor is found. The embedded scripts (`SRC_TOUR`, `SRC_MAT`, `SRC_DECK`) are `repr()` strings: patch the plain script, then re-embed it with `re.sub(r'^SRC_TOUR = .*$', ...)`.
3. **Bump** `bl_info` version (minor + 1). Never change the filename.
4. **Check it:** run `py_compile`, and where you can, run the logic against a small fake `bpy` module.
5. **Ship it:** copy it to the output dir, attach it to MAW-1071, and append a short `### Add-on 1.x` note to that task's description.
6. **Tell Michael:** "download, hit **Update**", plus numbered plain-word steps. Flag anything that hasn't been run in real Blender.

## Open items (2026-12-17)

- The VW FBX export now sends "Sky Material" and renamed objects. Test Scene Organization = Sort by Texture, so groups carry the VW texture names, then auto-map by name.
- Light preset power values are first guesses.
- Door open-in-3D is set in Vectorworks before export (Show 3D Open plus an angle).
- Nothing in the add-on has been verified in real Blender except what Michael's screenshots show.
