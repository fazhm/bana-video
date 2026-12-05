---
name: motion-graphics
description: "Make studio-grade motion graphics in Bana Video — kinetic type reels cut to a beat grid, UI micro-interaction morph loops, and data/explainer callouts (counters, odometers, charts, taped labels, karaoke strips) — written as HyperFrames HTML + GSAP with Bana's HFKit and rendered on the user's computer. Use whenever the user asks for a title sequence, kinetic typography, a motion reel, a logo lockup, an animated UI demo, a product micro-interaction, an animated chart/stat/callout, a 3D app or product promo (a phone tumbling in, the camera flying over a real UI, the logo rising out of it as a hologram), lyric kinetic typography, or says 'make it look like a real motion designer made it'. Works with bana:generate (its approval rule applies to every paid run)."
---

# Motion graphics in Bana, at studio level

The bar is the six reference videos studied for this skill (frames in `references/frames/`). Every graphic you make has to hold up next to them. **Smooth, on the beat, layered, continuous, and never idle.** A graphic that reads as a web page that moves has failed.

Read before writing any scene:
- `references/craft.md`: the standard, with measured timings. Always read it.
- The style file for the job: `references/kinetic-reel.md`, `references/ui-morph-loop.md`, `references/data-callouts.md` or `references/device-flythrough.md`.
- `references/recipes.md`: working HyperFrames code for each signature move. Build from these instead of improvising.
- `references/qa.md`: how to check a render frame by frame before you call it done.

Look at the matching frames in `references/frames/` too. The pictures carry the feel better than words.

**Start from a working example, not a blank page.** These are complete pages, rendered through Bana's own pipeline and checked frame by frame:

| example | what it is |
|---|---|
| `examples/kinetic-reel.html` | 15s, 16:9, 128 BPM, 8 chapters, one per bar: dot genesis, type slam with re-framing, shape morph in a gizmo, dot field → 3D sphere/torus/cube, striped ribbon knot, word rings, a lockup where the dot becomes the period. A beat HUD runs throughout. |
| `examples/ui-morph-loop.html` | 12s, 1:1, a seamless loop. One container through 9 UI states, cursor-driven: number roll, chart hover, scrubber drag. |
| `examples/data-callouts.html` | 10s, 16:9, 144 BPM, riso print. Percent badge, odometer, taped name card, stamp with shake, a chart that draws, a karaoke strip, a live date stamp. |
| `examples/device-flythrough.html` | 15s, 9:16, 140 BPM, one continuous 3D camera. A phone tumbles in, the camera dives onto the screen and skims the UI as cards lift off it, a hologram tile rises out of the avatar, a match cut to a glass cube orbited by letters, a neon letter swap with prison-bar props, camera-tracked type on a lit plane (caret → block → label), a drum with an ellipse spotlight, an iris close and a rack-focus logo. |

The verified render of each is in `examples/renders/`. That's the level a new piece has to match.

Scripts:
- `scripts/render.mts` renders a page through the same lint → stage → render pipeline as `render_scene`, free, outside the app.
- `scripts/qa.mjs` makes the key-frame sheet and motion strips and checks cuts against the beat. Usage is in `references/qa.md`.

Draft without motion blur (about 5× faster). Do the final render with it: roughly 17s of render time per second of 1080p.

## Two ways to make a graphic

**A. You write the page yourself and render it with `render_scene`.** This is the default for this level of work. It's free (no Claude call on Bana's side, nothing charged), and it gives you full control of every beat. Write one HyperFrames page following `recipes.md`, then call `render_scene` with `engine: "hyperframes"`, `code`, `name`, and `params`:
- `aspect_ratio`: "16:9" (1920×1080), "9:16", "1:1", "4:5" or "3:4"
- `duration_seconds`: 5–30. A longer piece is several scenes cut together on the timeline.
- `transparent`: true for an overlay on footage
- `motion_blur`: **true for kinetic reels and UI morphs.** The renderer blends 8 sub-frames, so whips and slams smear like the references.
- `finish`: "clean", "film" (moving grain and vignette) or "print" (still paper grain, for riso and poster looks)

To revise one, call `render_scene` again with `replace: <asset id>`. Clips already on the timeline update in place.

If this session's Bana MCP doesn't list `render_scene`, the running Bana build predates it. Say so, and fall back to route B.

**B. Bana's writer, through `generate_media` with model `hyperframes`.** Use this when the user wants the in-app generator, or when route A isn't available. To push it to this level:
- `params.writer: "opus"`
- `params.look`: the closest Look ("kinetic" or "hud" for reels, "editorial" for calm pieces)
- `params.motion_blur: true`
- a style video in `inputs.styleVideo`: import one of the reference videos from `marketing/inspiration/` if the user agrees
- a prompt written as a beat sheet: the BPM, then each bar's idea, colour and move, as in `craft.md` § "Beat sheet"

Bana's critic then reviews the render and the writer fixes it. Use `edit_graphic` for later changes.

Route B costs money. **Follow `bana:generate`:** show the full prompt and settings in chat, get approval, then call. Route A is free, but still say what you're about to render.

## Workflow

1. **Brief.** Settle the message, length, aspect ratio, overlay or full-frame, and the music. If there's a track, call `find_beats` on it and use its BPM and bar lines. Otherwise pick 120–128 BPM and say so. Settle the palette too: 3–5 colours with roles.
2. **Beat sheet.** Before any code, write the piece bar by bar: what is on screen, the move that enters it, and the move that carries into the next bar. Show it to the user when the piece is longer than about 8s or the brief was loose. The template is in `craft.md`.
3. **Through-line.** Name the one element that travels the whole piece and becomes each next scene: a dot, a line, a container, a word. Every transition is that element changing, or a hard cut on a beat. Never a crossfade between ideas.
4. **Write** the page, copying the closest example and the moves in `recipes.md`:
   - Put all timing on the beat helper, as `beat(n)`, never loose seconds.
   - Set a HUD or metadata layer, unless the piece is a clean overlay. A 3D piece can take its quiet layers from depth instead: lifted cards, rings, ghost type, vignette.
   - Move type only with transforms.
5. **Render** with `motion_blur: true`.
6. **QA**, following `qa.md`:
   - Pull a key-frame sheet and 30fps motion strips around the two busiest moments.
   - Run the cut-to-beat check.
   - Score against the rubric, fix, and re-render with `replace`.
   - Do at least one fix round for any piece longer than 6s. Stop when every rubric line passes, not when it "looks OK".
7. **Deliver.** Place the result with `insert`: v2 or above for an overlay, a matching v-track for a full-frame scene. Tell the user what's there, where, and anything you left out.

## Non-negotiables

- **Grid.** Every hard cut lands on a beat; big scene changes land on bar lines. In the references, scene changes fall exactly on beats 4, 12, 16, 20, 24 and 28 at 128 BPM. In a lyric piece, the transcript's word start times are the grid: land each word on its syllable.
- **Nothing idle.** Every hold has a slow drift, a rotation, a counter, a scroll or a blinking caret.
- **Layers.** Every frame has a hero, two or three quiet layers (labels, rules, counters, texture), and a background with intent.
- **Ease.** Entrances use expo.out or power4.out, with one overshoot where it adds life. Exits are faster than entrances. Linear motion is only for drifts and scrolls.
- **Type** moves by x, y, scale, scaleX and rotation only. Never tween letter-spacing, font size, width or filter on text.
- **Determinism.** Every frame is a function of the timeline. Seeded randomness only (`HFKit.rand`).
- **Bookend.** The last beat echoes the first: the same dot, word or shape. A loop's last frame equals its first.
- **Branding.** Don't copy the reference videos' brand marks, names or characters. Take the craft, not the content.
