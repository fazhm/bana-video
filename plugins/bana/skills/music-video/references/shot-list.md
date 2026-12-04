# From song to shot list

## 1. Song map (from `transcribe` + `read_transcript` + `find_beats`)

```
BPM 144 · beat 0.417s · bar 1.667s · first downbeat 0.21s (timeline)
| section | bars  | time          | energy | lines (hook words in CAPS)                 |
| intro   | 1–4   | 0.21–6.88     | low    | (instrumental)                             |
| verse 1 | 5–12  | 6.88–20.21    | mid    | i see SPARKS … / there was a sudden LOSS … |
| pre     | 13–14 | 20.21–23.54   | rising | i'm UPPING my …                            |
| chorus  | 15–22 | 23.54–36.88   | peak   | P(DOOM) … ROOM … LIES                      |
```

Snap every boundary to a bar line, and every hook word to its sung onset from the transcript, not to the beat.

## 2. Density by section

| energy | shot length | cuts in a 8-bar section | layers per shot |
|---|---|---|---|
| intro / breath | 2–4 bars | 2–4 | ground + one image + HUD |
| verse | 1 bar | 8 | ground · poster or soft lyric · character · karaoke · HUD |
| pre-chorus | 2 beats, accelerating to 1 | 16+ | type-led, the counter starts moving |
| chorus | 2 beats | 16 | sunburst · huge hook · cast · counter jump · karaoke |
| fill / drop | half-beats for 1–2 bars | 8–16 flashes | type flashes and frame stutters (reuse stills) |
| outro | 2–4 bars | 2–4 | bookend image, credit card |

## 3. Shot list template

One row per shot. Times are timeline seconds on the grid.

```
| # | start  | end    | beats | lyric (sung)          | idea / gag                    | ground        | poster word (layer)   | character still (crop)        | overlay prop          | HUD change        | transition |
| 1 | 0.21   | 3.54   | 8     | —                     | bookend: drawing of the motif | paper         | —                     | —  (code drawing)             | data card "2019"      | date 2019.01.01   | cut        |
| 2 | 3.54   | 6.88   | 8     | —                     | title card                    | paper         | "I SEE" pink (v2)     | eye close-up S01 (full)       | title block           | —                 | cut        |
| 3 | 6.88   | 8.54   | 4     | i see sparks          | stacked lyric left            | paper         | I SEE/SPARKS (v2)     | bust S02 (right ⅔)            | citation slip         | date +1 month     | cut        |
| 4 | 8.54   | 10.21  | 4     | of agi in your eyes   | soft lyric                    | paper         | "in your eyes" serif  | S02 crop eyes (scale 1.6)     | —                     | —                 | cut        |
| … |        |        |       |                       |                               |               |                       |                               |                       |                   |            |
| 15| 23.54  | 24.38  | 2     | P(DOOM)               | chorus downbeat               | sunburst pink | P(DOOM) orange (v2)   | hands-up S07 (over the word)  | —                     | counter 8.0%      | whip       |
```

Then a **stills table**: every unique still, with its prompt pattern and which shots reuse it. This is the generation batch, and its total price is the number the user approves.

```
| still | character(s) | pose / framing                        | used in shots | model / settings          |
| S01   | lead         | extreme close-up, one eye, star pupil | 2, 58         | <model>, transparent      |
| S02   | lead         | bust, ¾ view, slight smile, right ⅔   | 3, 4, 9       | <model>, transparent      |
```

## 4. Turning a lyric into a shot

For each line, ask in this order:
1. **Is there a hook word?** It becomes the poster word, sitting behind the character, landing on its syllable.
2. **Can the line be a literal prop?** Something abstract becomes a chart, stamp, card, device or UI toast (the reference's data gags).
3. **What does the lead feel?** That's the pose and framing. Use a close-up for emotion, full body for statements, the group for choruses.
4. **What moves the story HUD?** Does the date advance, or the counter climb?
5. **How does it connect to the next shot?**
   - match on position (the same face size and place)
   - match on colour (a ground that continues)
   - a hard cut on the beat

## 5. Sanity checks before you price it

- The opening and closing shots answer each other.
- Every chorus is bigger than the one before: more cast, a higher counter, more confetti.
- No two neighbouring shots share both the ground colour and the framing.
- Each still is used at least twice, unless it's a hero moment.
- The lyric words the user cares about most get poster type. The rest stay in the karaoke slip.
