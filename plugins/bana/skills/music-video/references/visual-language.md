# Visual language of the reference M/V

`marketing/inspiration/full (1).mp4`: 2:21, 1280×720, 30fps. Frames are in `frames/mv-000s.jpg` … `mv-140s.jpg`, one sheet per 20s, one frame per second. Every system below was read off those frames. Use it as a grammar for the user's own song and characters, never as content to copy.

## Rhythm (measured)

The song is about 144 BPM: beat 0.417s, bar 1.67s. Scene-cut detection found about 80 cuts in 141s:
- **Verse:** a new shot about every bar (1.6–1.7s). Within a shot, lyric words still land on their syllables.
- **Pre-chorus and chorus:** every 2 beats (about 0.83s). For example, cuts at 130.0, 130.8, 131.7, 132.5, 133.3, 134.1, 135.0 and 135.8s.
- **Fills and drops:** stutters on half-beats (about 0.2s) at 41.6–42.3s and 124.6–126.7s: rapid alternating frames and type flashes.
- **Breaths:** 2–4s holds on a single image at emotional turns (the eye at 0:01, the hand-drawn ending).

## The layer stack (nearly every frame)

1. **Ground.** One of:
   - flat paper (#dfded7) with paper grain
   - a full ink field (navy #4d557b, hot pink, mustard, teal) with a cloudy riso texture
   - a **sunburst** (alternating rays in two inks, used on choruses)
   - graph or grid paper (data gags)
   - a simple illustrated set (a tunnel of nested rounded rectangles, a road, a server hall)
2. **Poster lyric.** The hook word or phrase, set huge in a condensed heavy grotesk, in one ink, often with a darker offset shadow:
   - It sits **behind the character**, who overlaps or hides part of it. Hands come over "P(DOOM)"; the body splits "DIS · OBEY", "JU·ST", "SH·OW".
   - It can **stack** down the left third ("I SEE / SPARKS / OF AGI") with the character in the right two thirds.
   - Or it **bleeds** off the frame ("BOSS", "FREE", "MATH IS COOKED").
3. **Character.** A cutout illustration with anime proportions, flat inks, halftone shading, and colour fills slightly misregistered from the line art. Framings rotate: extreme close-up (eye, face), bust, three-quarter body, full-body group line-up.
4. **Overlay prop.** At most one or two per shot:
   - a taped **name card** (mustard, NAME · Korean name · POSITION · ROLE)
   - a **citation slip** (an arXiv-style paper card, rotated)
   - an **odometer device** ("TOTAL COMPUTE · MAX 10^30", digit cells)
   - a **UI toast** ("✲ Claude is working…" / "Done.")
   - a **stamp** ("NONE ON FILE", "SANDBOX ESCAPED")
   - a **chart** (a line on graph paper with a walking character)
   - an **index card** stack
5. **Persistent HUD** (top layer, stays across every cut):
   - **Date stamp**, top-right: a small paper box reading `● LIVE` (pink) over a mono date `2019.02.24`. The date **advances with the story**: 2019 in verse 1, 2026 by the bridge. It becomes `▶▶ FFWD` with a running clock when time jumps.
   - **Counter badge**, top-left (from the first chorus): label `P(DOOM)` with a tiny Korean sub-label, then a big orange value `8.0%`. It escalates over the song (8 → 26 → 30 → 55 → 61 → 81 → 85 → 86 → 99 → 99.9%) and **never goes down**.
   - **Karaoke slip**, bottom-left: a paper strip with the current line. Unsung words are light grey, sung words are navy, and the active word has a pink underline. It switches line on the vocal phrase, not on the cut.

## Type

| role | look |
|---|---|
| poster lyric | condensed heavy grotesk, all caps ("Anton", "Oswald" 700, "Archivo" wdth 62–75 at wght 900); one ink with a 4–6px offset shadow in a darker ink |
| soft lyric | italic serif in navy, sentence case ("Instrument Serif" italic), set small beside the character: "in your eyes", "that's no surprise", "please let me" |
| display serif | a fat display serif for the biggest emotional words ("MATH IS COOKED", "IT'S SO OVER"), cream on navy |
| UI, data | mono ("JetBrains Mono"), with small caps labels |
| script accent | a handwritten script for one word ("with") |
| multilingual texture | Korean, Japanese or Chinese words as graphic elements: name cards, 死神 as poster type, "おめでとう" / "축하해" on chorus cards. Use the user's languages, or none. |

## Texture and finish

- Paper grain everywhere: `finish: "print"` on code layers, plus a grain or paper overlay on generated stills.
- Halftone dots for shading and in large ink fields.
- Riso misregistration: colour fills offset 2–6px from the line art. Ask for it in the image prompts and imitate it in type (an offset shadow).
- Limited inks: everything is built from 4–6 spot colours. No gradients except the halftone.

## Recurring motifs and structure

- **Bookend:**
  - It opens on a simple flower drawing with a data card ("2023 · TIME HORIZON ≈ 4 MIN") and a title card ("I SEE", the eye close-up, Korean and English title, "'UPPING MY P(DOOM)' OFFICIAL M/V").
  - It closes on the same flower, hand-drawn in pencil by a hand, with the data card's earlier value ("2019 · ≈ 6 SEC") and a credit card.
  - The title card's eye shot returns at 2:12.
- **Choruses** escalate the same system. Sunburst ground, the whole cast in formation, the counter jumping, the hook word huge. The final chorus adds confetti and multilingual "congratulations" cards.
- **Data gags** carry the verses. Every abstract lyric becomes a literal prop: a loss curve, a stamp, a chart the character walks along, a server hall with "ONE CLUSTER 100,000 GPUs".
- **Character as narrator.** The lead appears in almost every shot. Supporting cast arrive with a name card the first time, like an idol group's member introductions.

## What to take, what to leave

Take the grammar:
- the layer stack
- the beat density
- the persistent story HUD
- poster type behind the character
- literal data gags
- the bookend
- limited inks with grain

Leave the content: the characters, their designs, names, the lyrics, the AI-safety jokes and the logos. The user's song brings its own story. Map each of its lines to a prop or a pose the same way.
