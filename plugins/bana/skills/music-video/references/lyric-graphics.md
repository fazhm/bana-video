# Lyric and HUD layers (code-drawn, free)

Two data-driven templates in `../examples/`. Fill in their `SCENE` object only, then render each with `render_scene` (engine `hyperframes`, `transparent: true`, `finish: "print"`). Every other rule (beat grid, easing, QA) is in the `bana:motion-graphics` skill.

| template | track | what it draws |
|---|---|---|
| `mv-poster-lyrics.html` | v2: above the ground, **below the character** | the hook words, huge, each in one of five styles |
| `mv-hud-karaoke.html` | top track, over every cut | the story date stamp (LIVE / ▶▶ FFWD), the escalating counter badge, the karaoke slip |

## Sections and timing

- A Graphics scene is at most 30s. Split the song along the section map into scenes of ≤ 30s, **each starting on a bar line**. Put each scene on its track at exactly `SCENE.start`.
- All times in `SCENE` are **timeline seconds**: word onsets from `read_transcript`, beats from `find_beats`. The page subtracts `SCENE.start`, so the numbers you paste are the ones the tools gave you.
- A poster word's `at` is the **sung onset of its first syllable**, not the nearest beat. Letters landing 1–2 frames early read as tight; late reads as wrong.
- Carry state across sections. The next HUD scene's `date.from` is the last one's `date.to`. The counter's `from` is the last step reached.

## Poster word styles (`mv-poster-lyrics.html`)

| style | use for | how it moves | where the character goes |
|---|---|---|---|
| `slam` | the hook on a downbeat ("P(DOOM)", "SHOW") | letters land with a 25ms stagger from below and large; drifts to 104% | over the band the word sits in (`pos: bottom` puts it in the lower third, under the hands) |
| `stack` | a phrase in a verse ("I SEE / SPARKS / OF YOU") | one line per beat, each rising out of its mask | right two thirds |
| `split` | a word the body should cut in two ("DIS · OBEY") | the halves slide in from the sides half a beat apart and stop short of centre | dead centre, between the halves |
| `bleed` | a big emotional word ("ROOM", "FREE") | enters oversized, cropped by the frame edge, slides slowly the whole hold | the opposite side |
| `soft` | a quiet line ("with your gentle eyes") | italic serif, word by word | the other side |

Inks: `ink` is the word's colour and `shadow` the 5px offset print shadow. Pick from the bible's inks, and make the word contrast with the ground underneath. On a pink sunburst, use orange or navy, never pink.

Draft with `PREVIEW = true`. That paints paper and a navy stand-in character so you can check the overlap in QA. **Set it back to false before `render_scene`**, or the paper ground covers the real background.

## HUD and karaoke (`mv-hud-karaoke.html`)

- **`date`:** `from` → `to` across the scene. It only moves forward. `ffwd` windows race the clock and show ▶▶ FFWD; use them for a time jump in the story. Choose dates that tell the story (the reference runs 2019 → 2026).
- **`counter`:** `label` and an optional `sub` (a second-language label is a nice touch). It's `show`n from a beat, then `steps` jump on chorus beats. It never goes down. Set `counter: null` for songs without a running stake.
- **`lines`:** one per sung phrase, each `[word, onset]` straight from `read_transcript`. Split long transcript lines at breaths so a line fits the slip (about 6 words). Words are grey until sung, navy after, and the active word carries a pink underline.

## Checking a layer

1. Render a draft outside the app (free, fast), with PREVIEW on for the poster layer:
   `server/node_modules/.bin/tsx .claude/skills/bana-motion-graphics/scripts/render.mts <page> <out.mp4> <seconds> 16:9 0`
2. `node .claude/skills/bana-motion-graphics/scripts/qa.mjs <out.mp4> --bpm <BPM> --offset <SCENE.start − first downbeat>`. Then look at the sheet:
   - words on their syllables
   - no word crossing the 6% margin unless it's `bleed`
   - the stand-in covers what it should and no more
3. Then `render_scene` the real one (PREVIEW off, transparent, print finish), insert it at `SCENE.start` on its track, and `look_at` the composite on the timeline.
