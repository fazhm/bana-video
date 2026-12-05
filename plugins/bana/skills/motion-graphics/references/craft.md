# The craft standard

Measured from the reference videos (`marketing/inspiration/`, frames in `frames/`). Where this file gives a number, it was measured, not guessed. Treat these as defaults to beat, not ceilings.

## 1. Tempo: everything sits on a beat grid

| BPM | beat | half-beat | bar (4 beats) | frames per beat @30fps |
|---|---|---|---|---|
| 120 | 0.500s | 0.250s | 2.000s | 15 |
| 128 | 0.469s | 0.234s | 1.875s | 14 |
| 144 | 0.417s | 0.208s | 1.667s | 12.5 |

**What the references do (128 BPM, scene-cut detection):**
- Reel A (`full.mp4`) changes scene on beats **12, 16, 20, 24, 28**, one change per bar, exact to the frame. Inside a bar, each new element lands on a beat.
- Reel B (`full (2).mp4`) cuts on beats **4, 12, 16, 24**, then the type run accelerates to half-beats: **24, 24.5, 25, 25.5, 26, 27**. The lockup lands on **28** and holds the remaining ~2s.
- The music video (~144 BPM) cuts about once a bar (~1.67s) through verses, every 2 beats (0.83s) in pre-choruses, and on half-beats (~0.2s) in fills. That's about 80 cuts in 141s.
- The device fly-through (`full (5).mp4`, 15.5s, rap vocal) has only **3 hard cuts** (4.3, 6.47, 9.27s). They fall on vocal hits, not bar lines. Lyric words land every 0.25–0.45s on their syllables, and the logo holds 2s in silence. In a lyric piece, a word's start time from the transcript *is* its grid.

**Rules:**
- Big changes go on bar lines. Element entrances go on beats. Accents and stutters go on half-beats.
- Ramp the density. Verse pace is one idea per bar; build pace is one per beat; climax pace is one per half-beat. Then a held resolve of a bar or more.
- The intro builds from almost nothing for one bar. Reel A: an empty frame, one red dot (beat 0.5), two dots (beat 1), a ring of five, a ring of eight, a disc. Then the first hard cut, to a full red card, on beat 4.
- Write the timeline in beats: `const B = 60 / BPM; const beat = n => n * B`. A move that lands on a beat **starts** before it: `tl.fromTo(el, …, beat(8) - 0.22)` for a 0.22s slam that lands on beat 8.

## 2. Continuity: one through-line

The references almost never crossfade. Each idea becomes the next one:
- dot → ring of dots → solid disc → morphing shape (circle, rounded square, triangle, flower) → dot grid → 3D point sphere → torus → wireframe cube → ribbon → text rings → dot → logo dot
- the logo's period is the same red dot that opened the piece (bookend)
- the UI loop is one black shape for 14s: button → spinner → check → pill → card → slider → toggle → segmented control → chart card → command palette → toast → button

The device fly-through carries one object the same way: profile badge → hologram tile rising out of it → glass cube (a hard cut at the same size) → logo tile. Between UI areas, the **camera travels** (dive, skim, whip, orbit) instead of cutting.

When a real change is needed, it's a **hard cut on a beat**, usually with a full background colour swap. Allowed transitions, in order of preference:
1. **Morph.** The hero changes shape, size or role.
2. **Match cut.** The same position, size or colour on both sides of the cut.
3. **Hard cut on a beat** with a colour-card swap.
4. **Whip.** A fast move, 0.12–0.2s, with motion blur, that carries into the next layout. In 3D it's a camera whip across a surface (0.3–0.4s, expo.inOut, a 5–9° Z-roll), or a whip-zoom into an object that the next shot opens on at the same size.
5. **Iris or wipe** from the hero's position.

Never a plain crossfade between ideas. Opacity fades are only for small secondary elements.

## 3. Motion

At 30fps one frame is 33ms. Durations:

| move | duration | ease |
|---|---|---|
| type slam / word entrance | 0.18–0.28s | expo.out (or back.out(1.4) for a visible settle) |
| per-letter stagger | 0.025–0.05s | expo.out, back.out(1.7) on an arc |
| whip / re-frame of the whole group | 0.12–0.2s | power3.inOut, with motion blur on |
| shape morph | 0.3–0.5s | power3.inOut, or expo.inOut for snappy |
| UI container morph | 0.35–0.55s | power3.inOut; contents swap in the middle third |
| exit | 60–70% of its entrance | power3.in / expo.in |
| hold drift | the whole hold | none (linear), 1–3% scale or 10–40px |
| counter / number roll | 0.6–1.2s | expo.out |

Physics that makes it read as smooth:
- **Anticipation.** A tiny wind-up (3–6% opposite move, 2–3 frames) before a big move.
- **Overshoot and settle** on entrances: back.out(1.2–1.8), or a two-step to 1.04 then 1.
- **Overlap.** The next element starts as the last one is 70–80% settled. Don't wait for it to stop.
- **Arcs.** Letters and objects travel on curves, not straight lines. Use rotation plus y, or MotionPath.
- **Squash and stretch.** scaleX 1.3 → 1 on horizontal slams. A cursor click scales to 0.85 and back.
- **Speed sells blur.** Render with `motion_blur: true` and make fast moves truly fast (a full-width traverse in ~0.15s). The references' smears come from speed, not filters.
- **Holds breathe.** A slow constant drift, rotation or scroll keeps every hold alive. A frame with nothing moving is a bug.

Frame study of the type slam (`frames/type-slam-15fps.jpg`, 15 samples a second):
- "EVERY" is already set.
- The whole word whips right with heavy horizontal blur for ~2 samples (0.13s).
- "FRAME" drops in letter by letter on a rising arc, each letter rotated, back.out settling over ~0.4s. Corner brackets `[ ]` snap around it as an accent.
- The group re-frames: it scales down and moves left in a 0.13s whip to make room.
- "ON" rises in, then the group whips again.
- "PURPOSE." types on letter by letter from a mask. The red period lands last.

## 4. Composition and layers

Every frame has:
1. **Hero.** One thing, huge: type at 30–60% of the frame height, or a shape at 30–45% of the height. Let giant type bleed off an edge when it adds energy.
2. **Quiet layers** (2–3), at 40–70% opacity and tiny:
   - mono labels at 18–24px on a 1920 frame, uppercase, tracking 0.12–0.16em
   - hairline rules
   - a counter or timecode
   - a readout ("ROT 212.0°", "SHAPE · TRIANGLE")
   - a transform gizmo (bounding box with corner handles)
   - a satellite ring
3. **Frame furniture.** The HUD in `frames/hud-top.jpg` and `frames/hud-bottom.jpg`: corner crop ticks inset ~2.5% from the edge, with mono labels next to them:
   - top-left: project name in bold, then a lighter secondary like "MOTION REEL — 2026"
   - top-right: chapter, like "02 — EASING"
   - bottom-left: a running timecode `00:00:04:00`, then `60 FPS`, with a progress hairline under it
   - bottom-right: `128 BPM`, beat squares ■□□□ that step on every beat, and `BAR 3/8`

   The HUD stays the same across every cut while the background changes. That steadiness is what makes fast cutting feel designed rather than chaotic.

Margins are 6–8% of the width. Lay out on a grid. Negative space is a choice, not leftovers.

## 5. Type

- **Display:** heavy and wide grotesk for the hits. Archivo at `wdth` 112–125 and `wght` 800–900, "Unbounded", "Anton" for condensed, "Bricolage Grotesque" 800, "Montserrat" 800 for a geometric look.
- **Accent:** an italic serif for one supporting line ("Instrument Serif" italic, "Fraunces" italic), as in "*motion designer*" under "CLAUDE".
- **Labels:** "JetBrains Mono" or "IBM Plex Mono", tiny and tracked.
- **Wordmark lockup:** a high-contrast serif ("Fraunces", "Newsreader" or "DM Serif Display" in a dark weight), sentence case, with a coloured period.
- Use the full-stop accent dot in the accent colour: "IN." "OUT." "LINEAR."
- Echo rows: the hero word repeated as outline rows above and below it, scrolling in alternate directions (`HFKit.marquee`), as with "NEVER".
- Set tracking and leading once. Never animate them. A tracking collapse moves each letter's x (`HFKit.track`).

## 6. Colour

Pick 3–5 colours with roles (ground, ink, one or two accents) and cut between full-bleed grounds on beats.

| palette | colours (sampled) | used in |
|---|---|---|
| Reel | ink #0f0f11 · paper #f2efe7 · red #f04b3a · ultramarine #302ff7 · mustard #efc743 · acid lime #e3ff46 (one shot only) | full.mp4, full (2).mp4 |
| UI | ground #ebece7 · surface #ffffff · ink #000000 · one gradient art tile (orange → magenta → violet) | full (3).mp4 |
| Riso | paper #dfded7 · navy #4d557b · hot pink #e3409e · orange #df7449 · mustard · teal | full (1).mp4 |
| Device | navy void with a cobalt glow · grey lit plane #eef0f2→#2b2e33 with grey type · neon red / yellow / blue on black (approximate) | full (5).mp4 |

- Type on a colour card is ink (#0f0f11) or paper. Never a third colour on top of a saturated ground.
- The accent shows up small somewhere on every frame (a dot, a tick, a period), even on black frames.
- A colour swap is a cut on a beat. Don't tween one full-bleed colour into another unless it's a deliberate wipe.

## 7. Beat sheet

Write this before any code. Example, 15s at 128 BPM, 8 bars:

```
BPM 128 · beat 0.469s · 1920×1080 · palette: ink/paper/red/ultramarine/mustard · through-line: the red dot
bar 1 (b0–4)   black. red dot pops (b0.5), splits to 2 (b1), ring of 5 (b2), ring of 8 (b3), merges to disc (b3.5). HUD draws on b0–1.
bar 2 (b4–8)   CUT red card. "EVERY" slams (b4). whip, "FRAME" arcs in letter by letter (b5), brackets snap (b5.5). whip, "ON PURPOSE." (b6–7).
bar 3 (b8–12)  CUT black. disc returns in gizmo, morphs square (b9), triangle (b10), flower (b11), with a rotation readout counting.
bar 4 (b12–16) CUT paper. flower bursts into dot grid; wave runs through grid; grid tilts into 3D (b15).
bar 5 (b16–20) CUT blue. grid wraps into point sphere (b16), torus (b18), wireframe cube (b19).
bar 6 (b20–24) CUT mustard. striped ribbon draws on, ties a knot (b22), exits.
bar 7 (b24–28) CUT black. word rings form, rotate in alternate directions, collapse to dot (b27).
bar 8 (b28–32) CUT paper. dot becomes the period of the serif wordmark. tagline types (b29). meta line (b30). hold.
```

Feed this to the code (route A) or paste it as the prompt (route B).

## 8. Anti-patterns (instant fail)

- A crossfade between two full ideas
- A frame with one centred word on a flat fill and nothing else
- Elements easing in linearly, or every element using the same duration
- Everything entering at once, or everything entering in sequence at the same stagger for the whole piece
- Cuts off the grid (more than 1 frame from a beat)
- Default fonts, or text that overflows or crowds the edges
- Fake blur with ghost copies, or a filter tweened on text
- A dead frame: nothing moving for more than ~0.3s outside the final hold
- A final beat cut short. Hold the resolve for at least a bar.
