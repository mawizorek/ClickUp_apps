# MAW Previz: next build spec

Feature requests for the MAW Previz add-on land here, not in comments. Flow: Scratch, then Next build or Futures, then In review. Owner: Scene Zed. Shape rule still holds: one panel, no scripts to edit, so every feature below is a panel section or button inside MAW Previz, never a separate add-on.

## Scratch

(empty)

## Next build

(empty)

## Futures

### Color Check (color vision deficiency simulation)

Tabled 2026-12-28 by Michael. Goal: see the same scene the way an audience member or crew member with color blindness would, before it hits the stage.

**Panel home:** new section, 6 · Color Check.

**Core (v1):**

- **Check This Frame** button: renders the active camera at Draft quality (or reuses the last render), runs the simulation in numpy, and opens a new Blender window with an Image Editor showing a labelled grid: Normal, Protan, Deutan, Tritan, Achromat. One click, one window, no node setup for Michael.
- **Type selector:** Protan (red cone), Deutan (green cone), Tritan (blue cone), Achromatopsia (no color), plus Blue Cone Monochromacy.
- **Severity slider (0 to 100%):** covers the anomalous range (protanomaly, deuteranomaly, tritanomaly) up to full dichromacy. Most color-blind people are anomalous, not dichromat, so 100% alone overstates it.
- **Math:** Machado, Oliveira and Fernandes 2009 matrices, interpolated by severity; Brettel/Viénot for tritan. Applied in linear RGB, before the view transform, so AgX/Filmic doesn't skew it.

**Advanced (Michael's slider idea):** per-cone sliders, L / M / S sensitivity 0 to 100%, for "what if red is half gone". Maps onto the same matrices; the type selector just presets these.

**Extras worth building, in rough priority:**

- **Live Viewport toggle:** compositor node group on the scene so Rendered viewport shows the sim in real time while tweaking lights. Scene-wide, so the button must flip it back off and the STEERING-style banner should say SIMULATING.
- **Confusion map:** a sixth grid tile that paints pixels where two colors that read different to normal vision collapse to the same color under the selected deficiency. Answers "what breaks" instead of "stare and guess".
- **Luminance-only tile:** grayscale by perceived brightness. If the story reads here it reads for everyone.
- **Dark house (scotopic) tile:** Purkinje shift plus low light, reds go dark first. Theatre-specific and almost nobody checks it.
- **Tour pass:** run Check This Frame at every tour stop and save a contact sheet PNG next to the .blend.

**Theatre use cases to test against:** gel-driven washes (R/G cue-state contrast), cue lights and running lights, spike tape and glow tape colors, costume vs set separation, projected text and wall images, safety and exit signage.

**Edge cases / risks:**

- Simulation is approximate; label the window "simulation, not diagnosis".
- Emissive wall images and bright LED colors clip; clamp before the matrix or the sim lies.
- Compositor toggle must not survive into Final Render; Final Render should force it off.
- New-window placement on Mac multi-display is fiddly; fall back to switching the current area to Image Editor.
- Not verified in real Blender. Blender 5.2.2 LTS target.

## In review

(empty)
