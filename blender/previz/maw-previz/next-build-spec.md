# MAW Previz: next build spec

Feature requests for the MAW Previz add-on land here, not in comments. Flow: Scratch, then Next build or Futures, then In review. Owner: Scene Zed. Shape rule still holds: one panel, no scripts to edit, so every feature below is a panel section or button inside MAW Previz, never a separate add-on.

## Scratch

(empty)

## Next build

(empty)

## Futures

### Color Check (color vision deficiency simulation)

Tabled 2026-12-28 by Michael; shape ruled same day. Goal: see the same scene the way an audience member or crew member with color blindness would, before it hits the stage.

**Panel home:** new section, 6 · Color Check.

**Core shape (ruled): live sliders with presets.** The feature is fundamentally a live viewport toggle driven by sliders. Everything else is a preset or skin on top of those sliders.

- **Live toggle:** On/Off. Puts a compositor node group on the scene so the Rendered viewport shows the simulation in real time while Michael tweaks lights, gels and looks. A SIMULATING banner (same style as STEERING) shows while it's on, with an Off button.
- **Sliders (the engine):** L / M / S cone sensitivity, 0 to 100% each (red, green, blue cones), plus a Color amount slider (100% normal down to 0% no color). Machado 2009 matrices interpolated per slider; Brettel/Viénot for the S cone. Applied in linear RGB before the view transform, so AgX/Filmic doesn't skew it.
- **Presets (one click, they just set the sliders):** Normal, Red-weak (protanomaly), Red-blind (protanopia), Green-weak (deuteranomaly, the most common), Green-blind (deuteranopia), Blue-weak / Blue-blind (tritan), No color (achromatopsia), Blue cone only. Moving a slider after a preset flips the label to Custom.
- **Skins (fun, optional):** preset buttons as color-swatch chips showing how a reference R/G/B/Y strip reads under that preset, so the preset row doubles as a legend.

**Second wave (after the live toggle works):**

- **Check This Frame:** render the active camera at Draft quality and open a new window with a labelled grid of every preset side by side.
- **Confusion map:** paint pixels where colors that read different to normal vision collapse under the current sliders. Answers "what breaks" instead of "stare and guess".
- **Dark house (scotopic):** Purkinje shift plus low light, reds go dark first.
- **Tour pass:** run Check This Frame at every stop of the existing 2 · Tour (the named VW cameras plus any waypoints) and save one contact sheet PNG next to the .blend. Reuses the tour's stop list, so no new camera setup.

**Theatre use cases to test against:** gel-driven washes (R/G cue-state contrast), cue lights and running lights, spike tape and glow tape colors, costume vs set separation, projected text and wall images, safety and exit signage.

**Edge cases / risks:**

- Simulation is approximate; banner reads "simulation, not diagnosis".
- Emissive wall images and bright LED colors clip; clamp before the matrix or the sim lies.
- Compositor is scene-wide: Final Render and Draft Render must force Color Check off unless Michael opts in.
- Viewport compositor needs Rendered shading; in Solid/Material view the toggle should switch shading or say why nothing changed.
- Not verified in real Blender. Blender 5.2.2 LTS target.

### Grayscale / No Color previz look

Added 2026-12-28. Michael: useful for previz on its own, not just as an accessibility check. Belongs in 5 · Light (next to White Model) as a **Grayscale** toggle plus an amount slider (desaturate 0 to 100%). Use: judge light levels, contrast and focus without color doing the work. Shares the Color amount node with Color Check, so build them together; it just lives in two places in the panel.

## In review

(empty)
