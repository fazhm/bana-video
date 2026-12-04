# Art direction: one style, held for 80 cuts

An illustrated M/V lives or dies on consistency. Every still must look like the same artist drew it on the same day. Three things hold it:
1. **a style anchor**, the same sentence pasted into every image prompt
2. **character sheets**, given as reference images to every shot
3. **few generated layers.** Grounds, type and props are code, so only characters (and the odd set) are generated.

## 1. The style bible (fill this in with the user, then freeze it)

```
TITLE / LOGLINE   one sentence: who, what changes over the song
LEAD              name · age/vibe · silhouette hook (hair shape, one accessory) · outfit · signature colour
CAST (2–5)        name · role in the story · one shape that tells them apart at thumbnail size · their ink
INKS              paper #dfded7 · line ink (navy #3d4675) · accent 1 (orange #e8743f) · accent 2 (hot pink #e3409e) · accent 3 (mustard #e8b23a) [· teal #2f9e8f]
TYPE              poster: Anton / Archivo wdth 70 900 · soft lyric: Instrument Serif italic · data: JetBrains Mono
TEXTURE           paper grain · halftone shading · 2–6px misregistration · no gradients
STORY HUD         date stamp runs from <start> to <end> · counter <label> rises <from> → <to> · what each chorus jumps to
BOOKEND           the image that opens and closes the video, and what changes between the two
MOTIFS            2–3 props that recur (a flower, a door, an eye…)
```

Default palette: risograph inks on warm paper. If the song's mood calls for something else (cold synth-pop, warm folk), change the inks and keep the rules: 4–6 spot colours, paper, grain.

## 2. The style anchor

Write one sentence and never vary it. The default:

> risograph-print anime illustration, limited spot-ink palette of tangerine orange, slate navy, hot pink and mustard on warm cream paper, bold clean navy linework, flat ink fills slightly misregistered from the lines, halftone dot shading, visible paper grain, no gradients, no photorealism

Don't name living artists, studios or franchises. Describe the look.

## 3. Character sheets (one generation per character, approved before anything else)

Prompt pattern:

```
Character model sheet of <name>: <age/vibe>, <silhouette hook>, <hair>, <eyes>, <outfit with colours from the inks>, <one accessory>.
Front view, three-quarter view, side view, and four expression heads (smile, wink, shock, determined), arranged on a plain cream background with small handwritten labels.
<STYLE ANCHOR>
```

Settings:
- landscape (16:9 or 3:2)
- the image model with the highest quality tier you've priced
- one take; regenerate only on approval

Check before approving:
- the silhouette reads at thumbnail size
- the hair and accessory are distinctive
- the inks are only the bible's inks
- the face is the same in every view

## 4. Shot stills

Every shot prompt is: **character sheet as reference** + **pose and action** + **framing** + **space for type** + **background** + **anchor**.

```
<name> from the reference sheet, <pose/action tied to the lyric>, <framing: extreme close-up of the eyes | bust | three-quarter body | full body>,
<placement: positioned in the right two thirds, the left third left empty | centred with space above the head>,
<background: transparent background | plain flat cream background>,
<STYLE ANCHOR>
```

- **Model.** `list_generation_models` with `mode: "image"`. Prefer a model that edits from references: images in `inputs.refs` switch an image model into edit mode. Prefer one that can drop the background: the `transparent` setting, offered by GPT Image 2.6 Flare/Sunburst and Seedream 5.5. Price the batch with `estimate_generation`.
- **Background.** Transparent is best. If the model can't, ask for a plain flat cream background and put `set_effect` `type: "removebg"` on the clip. It works on stills, and the server makes the cutout once.
- **Space for type.** The poster word needs a clear zone. Say where in the prompt ("left third left empty"). For a word the character should overlap, place the character over the lower or middle band where the word will sit.
- **Group shots.** Use all the needed sheets as refs, name each character with their position ("left to right: A, B, C"), and give everyone the same framing ("full body, standing in a row, facing camera").
- **Reuse.** One good pose serves several shots: different crops (`set_transform` scale and position), different poster words, different grounds. Plan reuse in the shot list before generating.
- **Review** every still with `look_at`. Reject:
  - inks outside the bible
  - a face that drifts from the sheet
  - extra fingers or limbs
  - text the model drew (the poster type is ours)
  - gradients or photoreal shading

  Regenerate only with approval.

## 5. Moving shots (optional, 3–6 hero moments)

For the title shot, the first chorus downbeat and the final image, animate an approved still: a video model with `variant: "image"`, the still as the start frame, 5s. Prompt only small motion that keeps the drawing intact:

> subtle hair sway, one slow blink, slight head turn toward camera, the camera pushes in slowly; keep the flat ink illustration style, halftone and paper grain exactly; no new details, no 3D shading

Price and approve these like everything else. Check that the style survives with `look_at` on frames across the clip. If the model repaints it in 3D, drop the shot and use a Ken Burns push on the still instead.

## 6. What stays code

Generated pixels are slow, costly and drift. These are drawn with HyperFrames instead (`lyric-graphics.md`, and the `bana:motion-graphics` recipes):
- sunburst, grid-paper, halftone-sky and flat-ink grounds
- every word of type: poster lyrics, soft lyrics, karaoke, labels
- the HUD: date stamp, counter, FFWD clock
- name cards, citation slips, stamps, odometers, charts, toasts
- confetti, sparkles, speed lines, crowd silhouettes as simple shapes
- simple sets made of shapes (a tunnel of nested rounded rectangles, a road vanishing to a point)
