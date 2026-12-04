---
name: music-video
description: "Make an illustrated lyric music video in Bana Video at the level of a K-pop-style animated M/V: AI-generated characters in one consistent art style, giant poster lyrics the characters stand in front of, a word-by-word karaoke strip, story HUD (date stamp, escalating % counter), data-gag callouts, sunburst choruses, cut on the beat. Brings the user's song or generates one (Suno), transcribes it for word timing, finds the beat, plans shots on the grid, generates stills through Bana's image models, builds lyric/HUD overlays as HyperFrames scenes, and assembles everything on the timeline. Use when the user asks for a music video, lyric video, visualizer with characters, or an animated M/V."
---

# Illustrated lyric music video in Bana

The bar is `marketing/inspiration/full (1).mp4`: 2:21 long, 30fps, about 80 cuts. Frames are in `references/frames/`, one sheet per 20s. Read `references/visual-language.md` before planning. It has the anatomy of that video, measured.

Read, as you reach each phase:
- `references/visual-language.md`: layers, type, texture, cut rhythm, recurring systems
- `references/art-direction.md`: the style bible, character sheet and image-prompt patterns that keep every still consistent
- `references/shot-list.md`: how lyrics and beats become a shot list, with a template
- `references/lyric-graphics.md`: the HyperFrames overlay scenes (poster lyrics, karaoke strip, HUD), built from two tested, data-driven templates in `examples/`. `mv-poster-lyrics.html` and `mv-hud-karaoke.html` only need their `SCENE` object filled in. Their verified renders are in `examples/renders/`.
- the `bana:motion-graphics` skill: craft rules, recipes and QA for every code-drawn layer

**Money.** This workflow runs many paid generations: a song, 25–40 stills, a few optional video shots. Follow `bana:generate`:
- Price every batch with `estimate_generation`, and state the total for the whole video before the first run.
- Show the full prompts for approval.
- Never run a batch the user hasn't approved.

Code-drawn layers (`render_scene`) are free.

## Phases

Stop for the user's go-ahead at each ✋.

**1. The song**
- **Bring:** `import_media` the file, then `insert` it on a1 at 0.
- **Generate:** `list_generation_models` with `mode: "audio", audio: "music"`. Write the lyrics with the user. Leave room for a hook word to become poster type: short, repeatable, visual. Then price and run Suno.
- ✋ Approve the lyrics and the price first.

**2. Analyse** (free)
- `transcribe` the song, then `read_transcript` for word timings.
- `find_beats` for BPM, beats and bar lines. Note the first downbeat; the overlays need it as their offset.
- Build the **song map**: intro / verse / pre / chorus / bridge / outro, each with its time range snapped to bar lines, its energy, and its hook words. Repeated lines mark the chorus.

**3. Concept and art bible** (`art-direction.md`). Settle:
- a logline
- the lead character and a cast of 2–5
- one motif that opens and closes the video (the bookend)
- the palette: 4–5 spot inks on paper
- the type system
- the story HUD: what the date stamp and counter track as the song moves on

✋ Approve the bible.

**4. Character sheet.** Generate one model sheet per character (turnaround and expressions) with the style anchor. Every later still uses it as a reference image.
✋ Approve the sheets. Consistency depends on them.

**5. Shot list** (`shot-list.md`).
- One row per shot, on the beat grid, at the measured density: about 1 bar in verses, 2 beats in pre-choruses and choruses, half-beats in fills.
- Reuse is the norm. One pose serves several cuts with different type, crop and background. Plan 25–40 unique stills for a 2–3 minute song, not 80.
- Mark which layers each shot needs.
- ✋ Approve the list and the total price.

**6. Generate stills**
- Batch in approved groups, with the character sheet in `inputs.refs`.
- Characters on a transparent background where the model has `params.transparent` (GPT Image 2.6 Flare/Sunburst, Seedream 5.5). Otherwise use a plain flat paper background, then the clip effect `removebg`.
- Backgrounds and textures are usually code (step 7), not generated.
- `look_at` every result. Regenerate only what breaks the bible, and only with approval.

**7. Code-drawn layers** (free, `render_scene`, transparent unless they're a background). One scene per section, at most 30s, starting on a bar line:
- **Backgrounds:** sunburst, grid paper, halftone sky, flat ink with grain (`finish: "print"`).
- **Poster lyrics:** giant hook words on their beats.
- **Top layer:** karaoke strip, HUD date stamp, % counter, name cards, data callouts.

**8. Assemble.** Track order, bottom to top:

| track | holds | notes |
|---|---|---|
| v1 | background scenes and generated backgrounds | |
| v2 | poster lyric scenes | behind the character, so the character overlaps the letters |
| v3 | character cutouts | Ken Burns push with `set_keyframe` on `transform.scale`, 1.0 → 1.06 over the shot, `ease: "smooth"`; a 2–3% x drift for parallax against v2 |
| v4 | callouts, name cards | |
| v5 | karaoke strip and HUD | spans every cut |
| a1 | the song | |

- Cut points come from `find_beats` timeline times.
- Use `set_transition` only on chorus downbeats (a whip or zoom). Everything else is a hard cut.
- `add_track` as needed. New video tracks go on top.

**9. QA and export**
- Export a draft (`export_video`).
- Run `node .claude/skills/bana-motion-graphics/scripts/qa.mjs <export> --bpm <BPM> --offset <first downbeat>`. Every cut must be on the grid.
- `look_at` the chorus and every section boundary.
- Check that lyrics match the vocal within a frame, that no character covers a lyric word the shot needs readable, and that the HUD never jumps.
- Fix, then export the final.

## Non-negotiables

- **Style lock.** One style anchor, word for word, in every image prompt, plus the character sheet as a reference. A still that drifts in style is regenerated or cut, never shipped.
- **On the grid.** Cuts on beats; section changes on bar lines; hook words land on the sung syllable (`read_transcript` times), never early.
- **Layered frames.** Background, poster word, character, overlay, HUD. A shot with only a character on a flat ground is a bug, except a deliberate breath shot.
- **The story HUD moves forward.** The date and counter only ever advance, and jump on choruses.
- **Bookend.** The last shot answers the first.
- **Originality.** Don't reproduce the reference video's characters, names, logos or lyrics. Make the user's own.
