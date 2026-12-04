# Style: kinetic type reel

References: `full.mp4` and `full (2).mp4` (frames: `reel-a-*.jpg`, `reel-b-*.jpg`, `type-*.jpg`, `hud-*.jpg`). A 15s motion-designer reel at 128 BPM: chapters of shape, type, pattern and 3D, all cut to bar lines, inside a steady HUD frame.

## Anatomy

| layer | what | how |
|---|---|---|
| ground | full-bleed colour card that swaps on a bar line: black, red, paper, ultramarine, mustard, occasionally lime | back-to-back `.clip` layers; the swap *is* the cut |
| hero | one of: a word slam, a morphing shape, a dot field, a 3D point object, a ribbon, text rings | recipes §3–§11 |
| readouts | small mono text tied to the hero: `ROT 212.0°  SHAPE · TRIANGLE`, `SPHERE · 820 PTS`, `TRUCHET · 4×4` | updated in the hero's onUpdate, so it really counts |
| gizmo | a thin bounding box with 8 square handles and a centre crosshair that rotates and scales with the hero | recipe §8 |
| HUD | corner ticks, project and chapter labels top, timecode + FPS + progress rule bottom-left, BPM + beat squares + BAR n/m bottom-right | recipe §2; ink colour flips with the ground (dark on light, light on dark) |

## Chapters and their signature moves

1. **Dot genesis (bar 1).** The first dot, then a split, then rings, then a merge to a disc. Each step is on a beat or half-beat, with back.out pops.
2. **Type statement (bar 2).** "EVERY [FRAME] ON PURPOSE." Word slams with horizontal blur, letters arcing in, corner brackets snapping around a key word, the group whipping to re-frame as lines are added.
3. **Shape morph (bar 3).** Circle → rounded square → triangle → flower on beats, blue and yellow swaps inside the gizmo, rotation accumulating (60° to 300°+), a readout counting.
   - Variant in Reel B: 12 satellites orbit the hero and morph with it (dots → triangles → stars), staggered.
4. **Easing demo (Reel B).** Six rows ("linear, ease-in-out, expo-out, back-out, elastic, bounce"), each with a curve icon, racing the same distance. The curves are the content.
5. **Pattern (Reel B).** A Truchet tile field (quarter-circle arcs on a grid) with a red colour wave sweeping through it diagonally. Tiles rotate 90° on the wave front.
6. **Dot field → 3D (bar 4–5).** A flat grid of dots with a radial ripple: dots near the wave front grow and turn red. The grid tilts into perspective, wraps into a sphere, flows into a torus, then to a wireframe cube with an accent edge. See recipe §9.
7. **Ribbon (bar 6).** A thick striped stroke (outline, red, white and blue bands) draws on, loops into a knot with impact ticks at the crossing, and exits off-frame.
8. **Text rings (bar 7).** Discipline words ("MOTION DESIGN • ANIMATION • ART DIRECTION…") first scroll as horizontal rows, then curl into 4 concentric rings rotating in alternate directions, then blur-spin and collapse into the centre dot. See recipe §10.
9. **Type run (Reel B, half-beats).** EASE / IN. / EASE / OUT. / NEVER / LINEAR. Each word is a hard cut with a new ground. Each enters differently:
   - letters squeezing
   - a scaleX streak from the right
   - letters falling one by one
   - echo marquee rows filling the frame behind "NEVER"
   - a straight line drawn under "LINEAR." with no ease, the joke being that it's linear
10. **Lockup (bar 8).** The through-line dot becomes the logo's period or asterisk.
    - Reel A: a serif wordmark rises from a mask, the red dot drops into place as its period, a tiny tracked subtitle ("MOTION DESIGNER") fades up, then a metadata line types on ("900 FRAMES · 60 FPS · 128 BPM · WRITTEN ENTIRELY IN CODE").
    - Reel B: an asterisk bursts with particles and an expanding ring, the wordmark slides out from behind it, then an italic serif subline and a rule with four metadata columns.
    - Hold at least 1 bar with gentle particle drift.

## Building one

1. Choose 5–8 chapters for the length: one bar each, and two bars for 3D or the lockup.
2. Fix the through-line (usually a dot) and plan how it enters and leaves each chapter.
3. One page per 15–30s, with each chapter a `.clip` of exactly `n × bar` seconds. The HUD sits outside the clips so it spans every cut.
4. Ground order: alternate dark and light so every cut reads. Never two saturated grounds back to back without black or paper between them, except in the half-beat type run, which deliberately strobes.
5. Render with `motion_blur: true` and `finish: "clean"`. Use "film" only if the brief wants texture.

## Prompting Bana's writer instead (route B)

Look `kinetic` or `hud`, writer `opus`, `motion_blur: true`, the reference video as `styleVideo`. Then write the prompt as the beat sheet from `craft.md` §7. Name the BPM, every bar's ground colour, hero, entrance move and exit move, the HUD contents, and the bookend. Short prompts produce generic results. The beat sheet is what gets this level.
