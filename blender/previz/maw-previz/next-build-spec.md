# MAW Previz: next build spec

Feature requests for the MAW Previz add-on land here, not in comments. Flow: Scratch, then Next build or Futures, then In review. Owner: Scene Zed. Shape rule still holds: one panel, no scripts to edit, so every feature below is a panel section or button inside MAW Previz, never a separate add-on.

## Scratch

### Tour v2: shot list instead of one roaming camera

Raised 2026-12-28 by Michael: the tour path and waypoints need updating; how do pros plan, track and point cameras in Blender? Pulling cameras from VW stays the starting point.

**Why change:** v1 is one camera with a Track To (a constraint that keeps the camera pointed at a target) on a look empty (an invisible target object), sliding between stops with interpolated waypoints. It works, but every fix is a fight with one shared path, and the floor-stare and flip scars in Zed's ledger all come from that. Pros split the job into shots.

**Pro pattern (what v2 copies):**

- **One camera per shot.** Each VW camera becomes its own shot, with its own Blender camera.
- **Cuts by timeline markers.** A marker (a labelled flag on the timeline) bound to a camera switches the view at that frame (Blender: Marker > Bind Camera to Markers, Ctrl+B). Reordering shots = moving flags.
- **Moves ride a visible path.** A moving shot uses a Bezier curve (a drawn line with drag handles) plus a Follow Path constraint; speed and ease come from animating the camera's position along it. You reshape the move by dragging the curve, not re-placing waypoints.
- **Aim is a separate draggable target.** Track To on an aim empty per shot, so where it looks is decoupled from where it goes.
- **Rigs for real moves:** dolly (camera on a track) and crane (camera on an arm that arcs). Blender's free Add Camera Rigs extension does both.
- **Scout, then keep.** Fly the viewport like a handheld (Walk/Fly navigation), lock the camera to the view, and hit Keep Shot when it's framed.

**v2 panel, proposed:** 2 · Shots replaces 2 · Tour.

- Shot list: Import VW Cameras (one shot each), Add Shot from View, reorder, rename, delete. Each shot owns one camera and one marker, all `MAW_Shot_*`.
- Per shot: Hold (static) / Move (path) / Cut in vs Blend in, length in seconds, lens, ease preset (linear, ease in-out, slow arrival).
- Move shots: Draw Path (click points on the floor, becomes a curve), Aim Target (click what to look at), optional Dolly or Crane rig.
- Scout: Lock Camera to View on/off, Walk mode button (MacBook, no numpad), Keep Shot.
- Play All (markers cut between shots), plus the existing Export video buttons.
- Migration: v1 waypoints convert to curve points on the matching move shot; v1 steer stops become per-shot camera edits.

**Steal, don't buy:** Previs Studio (paid) already does shot list + markers + lens maths; read it for ideas only.

**Open questions for Michael:** cut or always glide between stops? does the walkthrough need a continuous single move (audience walk-in) as one special shot?

**Sources:** Blender Extensions, Add Camera Rigs: https://extensions.blender.org/add-ons/add-camera-rigs/ · CG Boost, Animate Cameras like a Pro: https://www.youtube.com/watch?v=COwENnPwWJ8 · marker camera binding: https://hackmd.io/@joeykhuang/Bk-kb0EXq · Previs Studio: https://superhivemarket.com/products/previs-studio

## Next build

(empty)

## Futures

### Color Check (color vision deficiency simulation)

Tabled 2026-12-28 by Michael; shape ruled same day. Goal: see the same scene the way an audience member or crew member with color blindness would, before it hits the stage.

**Panel home:** new section, 6 · Color Check.

**Core shape (ruled): live sliders with presets.** The feature is fundamentally a live viewport toggle driven by sliders. Everything else is a preset or skin on top of those sliders. Quick whole-show check: leave it on and play the existing 2 · Tour.

- **Live toggle:** On/Off. Puts a compositor node group on the scene so the Rendered viewport shows the simulation in real time while Michael tweaks lights, gels and looks. A SIMULATING banner (same style as STEERING) shows while it's on, with an Off button.
- **Sliders (the engine):** L / M / S cone sensitivity, 0 to 100% each (red, green, blue cones), plus a Color amount slider (100% normal down to 0% no color). Machado 2009 matrices interpolated per slider; Brettel/Viénot for the S cone. Applied in linear RGB before the view transform, so AgX/Filmic doesn't skew it.
- **Presets (one click, they just set the sliders):** Normal, Red-weak (protanomaly), Red-blind (protanopia), Green-weak (deuteranomaly, the most common), Green-blind (deuteranopia), Blue-weak / Blue-blind (tritan), No color (achromatopsia), Blue cone only. Moving a slider after a preset flips the label to Custom.
- **Skins (fun, optional):** preset buttons as color-swatch chips showing how a reference R/G/B/Y strip reads under that preset, so the preset row doubles as a legend.

**Second wave (after the live toggle works):**

- **Check This Frame:** render the active camera at Draft quality and open a new window with a labelled grid of every preset side by side.
- **Contact sheet** (one image, a grid of small thumbnails, one per tour stop, labelled with the stop name; photographer term): one button steps through every stop of 2 · Tour (the named VW cameras), renders each at Draft quality under the current sliders, and saves the sheet as a PNG next to the .blend. Option: Normal and simulated side by side per stop. Handy for a design meeting or a printed handout.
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
