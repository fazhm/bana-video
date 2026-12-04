# Style: data and explainer callouts

Reusable overlay pieces taken from the music video (`full (1).mp4`, frames `callouts-mv-*.jpg`) and the analytics card in the UI loop. Each is small, punchy, and lands on a beat. Make them as overlays (`transparent: true`) over footage or illustration, or as part of a full-frame scene.

## The pieces

| piece | look | motion | recipe |
|---|---|---|---|
| **Counter / percent badge** | small paper tab in a corner (`8.0%`, `30%`, `99.9%`), heavy grotesk in an accent colour, slight rotation, a hairline border | rolls up when the story escalates; ticks with a tiny overshoot on beats | §16 |
| **Odometer display** | a boxed "device" readout: label strip (`TOTAL COMPUTE`, `MAX 10^30`), big segmented or mono digits in cells, unit beside (`FLOP/S`) | digits roll per column, the leftmost settling last; a digit that changes flashes the accent | §16 |
| **Taped label / name card** | mustard or pink card, bold name, a secondary script line, `POSITION · …` in tiny caps, a strip of translucent tape at the top | slaps on: scale 1.15 → 1 and rotation −6° → −3°, back.out 0.25s, a 2-frame shadow drop; holds with a 1° wobble | §17 |
| **Stamp** | outlined box text (`NONE ON FILE`, `SOLVED ✓`, `SANDBOX ESCAPED`), condensed caps, accent ink | scale 1.6 → 1 in 0.12s, rotation −8°, opacity 0 → 1; a 2-frame screen shake of 6px on impact | §17 |
| **Line chart** | grid paper or a white card; axis labels mono; the line in the accent, drawn thick with a soft area fill | draws left to right (DrawSVG) with the end dot riding the tip (MotionPath); value counter follows; milestones pop as labelled dots | §18 |
| **Bar / race** | rows with a label, a curve icon and a track; dots or bars race | each row eases differently (the comparison is the content) | §18 |
| **Lower-third quote / subtitle strip** | paper strip bottom-left with the current line; key words underlined | words reveal on their timing; the active word's underline draws in | §19 karaoke |
| **Date / live stamp** | tiny box top-right: `● LIVE  2026.09.08` in mono; the red dot blinks | the date advances with the story (counts days) | §16 counter variant |
| **Ticket / card stack** | index cards on paper with stamped headers (`NAVIER-STOKES`, `ERDŐS PROBLEM #728`) | cards flick in from off-frame in a fan, the next on each beat; the top card holds | §17 |
| **Big-number tile** | 120–220px numeral plus a tiny caption (`total views`) | number rolls; caption fades up 2 frames after it settles | §16 |

## Rules for callouts

- **One callout enters per beat**, never several at once. They stack as the story builds.
- **Anchor** them to the grid and margins (6% inset). Give them a slight rotation (−4° to 4°) only in a playful or collage style. In a clean or HUD style, use none.
- **Contrast over any picture.** Every callout sits on its own card or strip, so it reads over footage it can't see.
- **The number is the hero** of the callout: 3–5× the size of its label.
- **Real counting.** Values go through `onUpdate` so every frame shows a correct intermediate number with tabular figures.
- **Exit.** Out on a cut, or slap off faster than it came in (0.15s). Never a slow fade.
- **Data honesty.** Use the user's numbers. If they gave none, use obviously placeholder values and say so.
