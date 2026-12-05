# QA: scrub it like a motion designer

Never call a graphic done from its code. Look at the render.

## 1. Get the file

- **Route A** (`render_scene`) and **route B** both import the render into the project. `get_timeline` lists the asset with its file path.
- To iterate on a page outside Bana (faster and free), render it with the same pipeline Bana uses. See "Rendering outside Bana" below.

## 2. Run the QA script

```bash
node .claude/skills/bana-motion-graphics/scripts/qa.mjs <render.mp4> --bpm 128 [--offset 0] [--keys 32]
```

It writes `<render>-qa/`:
- **`keys.jpg`**: key frames on the beat grid (the "and" of each beat, thinned to `--keys`). Each is stamped with its time and beat.
- **`strip-N.jpg`**: 10 consecutive frames, 1/30s apart, around the three busiest moments that aren't cuts. This is where stutter, ghosting, too-slow eases and dead frames show up.
- **A cut report:** every hard cut, its beat, and whether it's within one frame of the grid (whole or half beats).

Then **look at every image** with the Read tool. Use `--offset` when the music's first beat isn't at 0. `find_beats` gives it.

`look_at` on the imported asset works too: up to 12 frames across a span you choose. Use a narrow span to see motion.

## 3. Rubric (every line must pass)

| # | check | fails when |
|---|---|---|
| 1 | **Grid** | any cut is off the grid by more than one frame; big changes not on bar lines |
| 2 | **Through-line** | an idea arrives without coming out of the last one (a crossfade or an unrelated pop-in); the ending doesn't echo the opening |
| 3 | **Hierarchy** | two heroes compete; nothing is clearly first |
| 4 | **Layers** | any key frame is one element on a flat fill (outside a deliberate type-run strobe) |
| 5 | **Composition** | type crowds an edge (under ~6% margin) without intent; collisions; lopsided by accident |
| 6 | **Type** | a default font, mistracking, shimmering letters (in a strip, letters wobble against each other), orphans |
| 7 | **Ease and speed** | a move that starts or ends linearly (outside drifts); every move the same length; a slam too slow to blur (it should cross most of its distance in 2–3 frames) |
| 8 | **Overlap** | each element waits for the last to stop; no follow-through or settle |
| 9 | **Life** | a frame span over ~0.3s where nothing moves, outside the final hold |
| 10 | **Colour** | off-palette colours; low contrast; an accent missing from a frame |
| 11 | **Artefacts** | ghosts, flicker, a layer visible before its entrance (an `immediateRender` bug), a measured element in the wrong place (a font-metric bug), clipped elements |
| 12 | **Ending** | the final idea held under a bar, or cut on an unresolved move |
| 13 | **Loop** (if looping) | frame 0 and the last frame differ |

Write the failures down the way the in-app critic does: time, element, what's wrong, the exact change (px, hex, seconds). Then fix and re-render. Repeat until every line passes.

**Loop seam check** (when the piece loops). The average difference should be under 1/255; a hotspot shows what doesn't match:

```bash
ffmpeg -i out.mp4 -vf "select='eq(n\,0)+eq(n\,LAST)'" -vsync 0 seam_%d.png      # LAST = frames − 1
ffmpeg -i seam_1.png -i seam_2.png -lavfi "[0][1]blend=all_mode=difference,signalstats,metadata=print" -f null - 2>&1 | grep YAVG
```

## 4. Typical fixes

| symptom | fix |
|---|---|
| element visible at its final spot before its entrance | `immediateRender: false` on that fromTo, or an explicit hidden state before it |
| dot or period lands in the wrong place | measure in function-based values at tween time (recipes §12), not at script start |
| jump at a cut in a canvas scene | carry the state across (tilt, zoom, colour); start the next chapter's blend from the last chapter's end |
| type too close to the edge | reduce the font size, or the camera's final scale (recipes §6); keep 6–8% margins |
| slam looks soft | shorter (0.18s) and longer travel (≥ 40% of the width), with `motion_blur: true` |
| frame feels empty | add a readout tied to the hero, a hairline rule, a corner label, or satellites (§8) |
| everything lands at once | stagger 30–60ms, and put the next element on the next beat |
| 3D: the screen reads small, the surface never fills the frame | dolly `#cam` closer (z ≈ 0.4–0.5 × perspective) and tilt 45–58° (recipes §23) |
| 3D: an element flips or vanishes mid-move | its cam z + own z went past the perspective; cap the whip-zoom at about 0.8 × perspective |
| 3D: something peeks in before its entrance | start it farther out; perspective pulls off-frame starts into view (recipes, 3D gotchas) |
| sticky, mechanical motion | swap power2 for expo.out on entrances, add back.out(1.4–1.8) on one element per beat, and add 2–3 frames of anticipation before big moves |

## Rendering outside Bana (drafts, free)

From the Bana repo, with the server's dependencies installed (`npm run server:install`), render a page through the same stage → lint → render pipeline as `render_scene`:

```bash
cd server && ./node_modules/.bin/tsx <path>/render.mts page.html out.mp4 <seconds> <aspect 16:9|9:16|1:1|4:5|3:4> <motionBlur 0|1> [film|print]
```

`render.mts` sets the server paths, runs `lintErrors` and `clipLayoutErrors`, then `stage`, `fitRoot(offline(html))` and `renderPage`, all from `server/src/hyperframes/render.ts`. Lint failures print and exit with code 2. The first render downloads Chrome Headless Shell once, into `.server-data/remotion`.
