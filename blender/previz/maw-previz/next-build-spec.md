# MAW Previz: next build spec

Feature requests for the MAW Previz add-on land here, not in comments. Flow: Scratch, then Next build or Futures, then In review. Owner: Scene Zed. Shape rule still holds: one panel, no scripts to edit, so every feature below is a panel section or button inside MAW Previz, never a separate add-on.

## Scratch

(empty)

## Next build

### Shot List (Tour v2)

Raised 2026-12-28 by Michael (tour path and waypoints need updating; how do pros plan, track and point cameras?). Ruled same day: yes to a shot list; cut or glide are both options per transition; path and aim stay, because cut vs glide is just a timeline choice; walk-in is just a chain of glides (no special case); must be able to fly around in 3D and see the camera path and aim together. Pulling cameras from VW stays the starting point.

**Why change:** v1 is one camera with a Track To (a constraint that keeps the camera pointed at a target) on a look empty (an invisible target object), sliding between stops on interpolated waypoints. Every fix fights one shared path; the floor-stare and flip scars in Zed's ledger come from that. Pros split the job into shots.

**Model (ruled):**

- **Shot = a framing.** Each shot owns one camera position, one aim target and a hold length. Import VW Cameras makes one shot per VW camera.
- **Transition = the timeline choice between two shots.** Each gap between shots is set to **Cut** or **Glide**, per transition, changeable any time without rebuilding anything.
  - **Cut:** a timeline marker (a labelled flag on the timeline) bound to the next shot's camera switches the view on that frame (Blender: Bind Camera to Markers).
  - **Glide:** the camera travels from shot A to shot B along that transition's path, over a set number of seconds, with an ease preset (linear, ease in-out, slow arrival).
- **Path is kept and reused.** Every transition has a path, a Bezier curve (a drawn line with drag handles) the camera follows via Follow Path. It's built the first time a transition is set to Glide and kept if you flip it to Cut, so flipping back costs nothing. Reshape a glide by dragging the curve, not re-placing waypoints.
- **Aim works the same way.** Each shot has its own draggable aim target. On a Cut, aim snaps to the next shot's target; on a Glide, aim travels between the two targets with the same ease (optional aim path for an arcing look). Where it looks stays decoupled from where it goes.
- **Walk-in (ruled):** no special shot type; a continuous walk-in is a chain of shots joined by Glides.
- **Rigs, optional per glide:** dolly (camera on a track) or crane (camera on an arm that arcs). Model on Blender's free Add Camera Rigs extension.

**Overview: 3D flyover of path + aim together (ruled):**

One toggle, **Overview**, that pops out of the camera view into a free 3D viewport (orbit, pan, Walk mode) with the whole camera plan drawn in the room. Edit while looking at it; changes update live.

- **Camera paths:** every glide path drawn as a bright line, cut transitions as a dashed jump line between shots, so the whole sequence reads as one route.
- **Aim:** each aim target as a large crosshair marker; on glides, the aim's own travel drawn as a second, different-colored line.
- **Sight lines:** thin lines from camera to aim at regular steps along each glide (like spokes), so you can see where it's looking at every point, not just at the shots. This is the main thing the overview answers.
- **Camera ghosts** (onion skin, meaning faded copies of the camera at earlier and later moments): small camera frustums (the pyramid showing what the lens sees) at each shot and at steps along glides. Density slider.
- **Playhead camera:** the live camera at the current frame drawn bold, with its frustum, so scrubbing the timeline moves it through the room while you watch from outside.
- **Labels:** shot names at each shot position; transition labels (Cut / Glide 4s) at each path midpoint.
- **Filter:** All shots / Selected shot and its two neighbours, so a dense plan doesn't turn into spaghetti.
- **Exit:** Back to Camera returns to the active shot's view.
- Build note: draw handler (overlay lines drawn by the add-on, not real objects) so nothing pollutes renders or exports; Blender's built-in Motion Paths as fallback for camera and aim travel.

**Panel:** 2 · Shots replaces 2 · Tour.

- Shot list: Import VW Cameras, Add Shot from View, reorder, rename, delete, hold length, lens. Objects named `MAW_Shot_*`, `MAW_Aim_*`, `MAW_Path_*`.
- Between each pair of shots: Cut / Glide switch, glide seconds, ease preset, Edit Path, Edit Aim.
- Overview toggle (above) with its display options.
- Scout: Lock Camera to View on/off, Walk mode button (MacBook, no numpad), Keep Shot (saves current framing to the selected shot).
- Play All, plus the existing Export video buttons. Contact sheet (Futures) reads stops from this shot list.
- Migration: v1 stops become shots; v1 waypoints convert to curve points on the matching glide path; v1 steer edits become per-shot camera edits.

**Steal, don't buy:** Previs Studio (paid) already does shot list + markers + lens maths; read it for ideas only.

**Edge cases / risks:** reorder must rebuild paths for the two transitions it touches and keep markers in sync; Track To flip when aim passes straight overhead (use Damped Track or an up-axis guard, per ledger); glide speed along a curve isn't uniform unless the path is evaluated by length (use Fixed Position, 0 to 1 along the path); overview overlay must hide in renders and exports and stay fast with many shots (cap sight-line and ghost counts); not verified in real Blender, Blender 5.2.2 LTS target.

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
