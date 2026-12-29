# MAW Previz: next build spec

Feature requests for the MAW Previz add-on land here, not in comments. Flow: Scratch, then Next build or Futures, then In review. Owner: Scene Zed. Shape rule still holds: one panel, no scripts to edit, so every feature below is a panel section or button inside MAW Previz, never a separate add-on.

## Scratch

(empty)

## Next build

### Shot List (Tour v2)

Raised 2026-12-28 by Michael (tour path and waypoints need updating; how do pros plan, track and point cameras?). Ruled same day: yes to a shot list; cut or glide are both options per transition; path and aim stay, because cut vs glide is just a timeline choice; walk-in is a chain of glides (no special shot type); must be able to fly around in 3D and see the camera path and aim together; glides get walking pace; height is just part of the 3D path, shaped by dragging the curve in Overview, with Elevation + Take Eye Level on each shot row. Pulling cameras from VW stays the starting point.

**Why change:** v1 is one camera with a Track To (a constraint that keeps the camera pointed at a target) on a look empty (an invisible target object), sliding between stops on interpolated waypoints. Every fix fights one shared path; the floor-stare and flip scars in Zed's ledger come from that. Pros split the job into shots.

**Model (ruled):**

- **Shot = a framing.** Each shot owns one camera position (a point in 3D, including height), one aim target and a hold length (0 allowed, so a chain of glides can pass through a shot without stopping). Import VW Cameras makes one shot per VW camera at the VW camera's position and height.
- **Transition = the timeline choice between two shots.** Each gap between shots is set to **Cut** or **Glide**, per transition, changeable any time without rebuilding anything.
  - **Cut:** a timeline marker (a labelled flag on the timeline) bound to the next shot's camera switches the view on that frame (Blender: Bind Camera to Markers).
  - **Glide:** the camera travels from shot A to shot B along that transition's path, with an ease preset (linear = constant speed, ease in-out, slow arrival).
- **Path = the whole move, height included (ruled).** Every transition has a fully 3D Bezier curve (a drawn line with drag handles) the camera follows via Follow Path. Its ends are pinned to the two shots; everything between is free in every direction, up and down included. There is no separate height setting or mode: the shape of the curve is the move. New glides start as a straight line between the two shots (so height naturally ramps), then get reshaped by dragging. Built the first time a transition is set to Glide and kept if flipped to Cut, so flipping back costs nothing.
- **Aim works the same way.** Each shot has its own draggable aim target. On a Cut, aim snaps to the next shot's target; on a Glide, aim travels between the two targets with the same ease (optional aim path, also a draggable 3D curve, for an arcing look). Where it looks stays decoupled from where it goes.
- **Walk-in (ruled):** no special shot type; a walk-in is a chain of glides, holds at 0, ease linear, Pace timing.
- **Rigs, optional per glide:** dolly (camera on a track) or crane (camera on an arm that arcs). Model on Blender's free Add Camera Rigs extension; a crane is just a path shape preset.

**Shaping paths in Overview (ruled): drag, push, pull.**

- Clicking a path in Overview drops straight into editing it (curve Edit Mode, no menu digging). Shot ends stay pinned; drag a point or its handles anywhere in 3D.
- Blender keys, taught as hints in the panel: G = grab (move) a point; G then Z = move it straight up or down only; G then Shift+Z = move it flat, height locked; Ctrl+right-click = add a point at the cursor; X = delete a point; Tab = back out of editing.
- Path tools, one-shot buttons (not modes): **Add Point** (midway on the selected stretch), **Smooth** (evens out kinks), **Level** (sets every free point to the start shot's height, for a flat walk), **Reset** (back to a straight line).
- The camera ghosts, sight lines and playhead camera update live while dragging, so you shape the move by watching where it looks.

**Elevation / eye level (ruled): a readout and a grab button on each shot row.**

- Every shot row on the panel timeline shows **Elevation**, which is just that shot's height on the path (feet and inches from the stage-floor zero). Type a number or drag the field and the path end moves with it; drag the point in Overview and the field updates. Same value, two handles.
- **Take Eye Level** button on each shot row: captures the current height of the view (camera view, or the viewport while scouting/Walk mode) into that shot. Walk to where an audience member's head is, press it.
- Small dropdown beside it, optional: **Standing / Seated** snaps the shot to that eye height above whatever floor is directly under it (casts a line straight down to find the floor; Standing 5'4", Seated 3'10", editable in defaults). This is what makes a raked house or stairs work: each seat shot takes its own height.
- Aim is never height-locked; you can still look up at the grid or down at the deck.

**Glide timing (ruled): scene default + per-glide override.**

- **Defaults** live at the top of 2 · Shots: Timing mode (Seconds or Pace), default pace (start at 4 ft/s, an easy walk), Standing and Seated eye heights.
- **Each glide** shows the same controls greyed out as "Default"; touching one overrides it for that glide only, with a reset arrow back to default.
- **Pace mode:** glide length = path length divided by pace, so dragging a path longer (including up and over) makes the move longer instead of faster. Seconds mode keeps the length fixed.

**Timeline (how it reads):**

- **The panel shot list is the editable timeline.** Rows alternate shot and transition, e.g. S01 Lobby, elev 5'4", hold 2s / Glide, Pace, 6.5s / S02 Aisle, elev 5'10", hold 0 / Glide / S03 Seat, elev 7'2", hold 3s / Cut / S04 Stage. Each row shows its computed seconds and start time; a running total sits at the bottom.
- **Blender's Timeline mirrors it.** One marker per shot at its start frame, named after the shot (S01 Lobby); cuts are marker camera switches; glides are keyframes spanning from the end of the hold to the next shot's marker. Scene start and end frames are set to the total automatically.
- **Rebuild, don't hand-key.** Any change in the panel rebuilds the keyframes and markers. Dragging a marker in Blender's timeline is read back as a new hold length for the shot before it; hand-made keyframes on MAW cameras are overwritten on rebuild (warn once). Path shapes are never overwritten by a rebuild.
- **Scrubbing** the timeline moves the playhead camera, live in camera view and in Overview.

**Overview: 3D flyover of path + aim together (ruled):**

One toggle, **Overview**, that pops out of the camera view into a free 3D viewport (orbit, pan, Walk mode) with the whole camera plan drawn in the room. This is also where paths get shaped (above). Changes update live.

- **Camera paths:** every glide path drawn as a bright line, cut transitions as a dashed jump line between shots, so the whole sequence reads as one route.
- **Aim:** each aim target as a large crosshair marker; on glides, the aim's own travel drawn as a second, different-colored line.
- **Sight lines:** thin lines from camera to aim at regular steps along each glide (like spokes), so you can see where it's looking at every point, not just at the shots. This is the main thing the overview answers.
- **Height ticks:** a short vertical drop line from each shot (and each free path point) to the floor, with the shot's Elevation label, so heights and dips read at a glance.
- **Camera ghosts** (onion skin, meaning faded copies of the camera at earlier and later moments): small camera frustums (the pyramid showing what the lens sees) at each shot and at steps along glides. Density slider.
- **Playhead camera:** the live camera at the current frame drawn bold, with its frustum, so scrubbing the timeline moves it through the room while you watch from outside.
- **Labels:** shot names at each shot position; transition labels (Cut / Glide 4s) at each path midpoint.
- **Filter:** All shots / Selected shot and its two neighbours, so a dense plan doesn't turn into spaghetti.
- **Exit:** Back to Camera returns to the active shot's view.
- Build note: draw handler (overlay lines drawn by the add-on, not real objects) so nothing pollutes renders or exports; the paths themselves are real curve objects (that's what makes them draggable), hidden from renders. Blender's built-in Motion Paths as fallback.

**Panel:** 2 · Shots replaces 2 · Tour.

- Defaults block (timing mode, pace, Standing and Seated eye heights).
- Shot list / timeline rows: Import VW Cameras, Add Shot from View, reorder, rename, delete, Elevation + Take Eye Level, hold length, lens. Objects named `MAW_Shot_*`, `MAW_Aim_*`, `MAW_Path_*`.
- Between each pair of shots: Cut / Glide switch, ease preset, timing override, Edit Path (jumps into Overview with that path selected), Edit Aim, path tools.
- Overview toggle (above) with its display options.
- Scout: Lock Camera to View on/off, Walk mode button (MacBook, no numpad), Keep Shot (saves current framing to the selected shot).
- Play All, plus the existing Export video buttons. Contact sheet (Futures) reads stops from this shot list.
- Migration: v1 stops become shots at their current position and height; v1 waypoints convert to curve points on the matching glide path; v1 steer edits become per-shot camera edits.

**Steal, don't buy:** Previs Studio (paid) already does shot list + markers + lens maths; read it for ideas only.

**Edge cases / risks:** reorder must rebuild paths for the two transitions it touches (keep their middle shapes where possible) and keep markers in sync; Track To flip when aim passes straight overhead (use Damped Track or an up-axis guard, per ledger); glide speed along a curve isn't uniform unless the path is evaluated by length (use Fixed Position, 0 to 1 along the path); dragged handles can overshoot and make loops or dips below the floor (drop lines show it; Smooth fixes it; warn if any path point goes below the floor under it); Pace mode on a very short path gives a sub-second glide (floor at 0.5s); Standing/Seated floor-find needs a floor under the shot (no hit = keep current height and say so); overview overlay must hide in renders and exports and stay fast with many shots (cap sight-line and ghost counts); not verified in real Blender, Blender 5.2.2 LTS target.

**Sources:** Blender Extensions, Add Camera Rigs: https://extensions.blender.org/add-ons/add-camera-rigs/ · CG Boost, Animate Cameras like a Pro: https://www.youtube.com/watch?v=COwENnPwWJ8 · marker camera binding: https://hackmd.io/@joeykhuang/Bk-kb0EXq · Previs Studio: https://superhivemarket.com/products/previs-studio

## Futures

### Color Check (color vision deficiency simulation)

Tabled 2026-12-28 by Michael; shape ruled same day. Goal: see the same scene the way an audience member or crew member with color blindness would, before it hits the stage.

**Panel home:** new section, 6 · Color Check.

**Core shape (ruled): live sliders with presets.** The feature is fundamentally a live viewport toggle driven by sliders. Everything else is a preset or skin on top of those sliders. Quick whole-show check: leave it on and Play All in 2 · Shots.

- **Live toggle:** On/Off. Puts a compositor node group on the scene so the Rendered viewport shows the simulation in real time while Michael tweaks lights, gels and looks. A SIMULATING banner (same style as STEERING) shows while it's on, with an Off button.
- **Sliders (the engine):** L / M / S cone sensitivity, 0 to 100% each (red, green, blue cones), plus a Color amount slider (100% normal down to 0% no color). Machado 2009 matrices interpolated per slider; Brettel/Viénot for the S cone. Applied in linear RGB before the view transform, so AgX/Filmic doesn't skew it.
- **Presets (one click, they just set the sliders):** Normal, Red-weak (protanomaly), Red-blind (protanopia), Green-weak (deuteranomaly, the most common), Green-blind (deuteranopia), Blue-weak / Blue-blind (tritan), No color (achromatopsia), Blue cone only. Moving a slider after a preset flips the label to Custom.
- **Skins (fun, optional):** preset buttons as color-swatch chips showing how a reference R/G/B/Y strip reads under that preset, so the preset row doubles as a legend.

**Second wave (after the live toggle works):**

- **Check This Frame:** render the active camera at Draft quality and open a new window with a labelled grid of every preset side by side.
- **Contact sheet** (one image, a grid of small thumbnails, one per shot, labelled with the shot name; photographer term): one button steps through every shot in 2 · Shots, renders each at Draft quality under the current sliders, and saves the sheet as a PNG next to the .blend. Option: Normal and simulated side by side per shot. Handy for a design meeting or a printed handout.
- **Confusion map:** paint pixels where colors that read different to normal vision collapse under the current sliders. Answers "what breaks" instead of "stare and guess".
- **Dark house (scotopic, meaning low-light rod vision):** Purkinje shift (in dim light reds go dark first and blues hold), plus low light.

**Theatre use cases to test against:** gel-driven washes (R/G cue-state contrast), cue lights and running lights, spike tape and glow tape colors, costume vs set separation, projected text and wall images, safety and exit signage.

**Edge cases / risks:**

- Simulation is approximate; banner reads "simulation, not diagnosis".
- Emissive wall images and bright LED colors clip; clamp before the matrix or the sim lies.
- Compositor is scene-wide: Final Render and Draft Render must force Color Check off unless Michael opts in. The contact sheet turns it on for its own renders only.
- Viewport compositor needs Rendered shading; in Solid/Material view the toggle should switch shading or say why nothing changed.
- Not verified in real Blender. Blender 5.2.2 LTS target.

### Grayscale / No Color previz look

Added 2026-12-28. Michael: useful for previz on its own, not just as an accessibility check. Belongs in 5 · Light (next to White Model) as a **Grayscale** toggle plus an amount slider (desaturate 0 to 100%). Use: judge light levels, contrast and focus without color doing the work. Shares the Color amount node with Color Check, so build them together; it just lives in two places in the panel. The contact sheet can use it too (grayscale sheet).

## In review

(empty)
