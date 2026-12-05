# Style: device fly-through (3D app promo + lyric type)

Reference: `full (5).mp4`, 15.5s, 9:16, 30fps. Frames:
- `slate-device.jpg` (0–2s)
- `slate-flyover.jpg` (2–4.3s)
- `slate-holo-cube.jpg` (3.3–6.5s)
- `slate-type-light.jpg` (6.5–9.2s)
- `slate-type-dark.jpg` (9.3–13.6s)

Each sheet is 10 frames a second, read left to right.

A phone tumbles out of the dark. The camera dives onto its screen and **flies across the live UI** while cards lift off the glass. The brand mark **rises out of the UI as a hologram**, becomes a glass object orbited by letters, then hands over to rap-lyric kinetic type, first on a lit, tilted plane and then as neon in the dark. It ends on a rack-focus logo held in silence.

Use it for:
- app and product promos: a profile, dashboard, editor or store, shown "inside" the device
- launch teasers
- any piece where a real interface should feel like a place the camera travels through, not a screenshot

Working example: `../examples/device-flythrough.html`, with the verified render in `../examples/renders/device-flythrough.mp4`. Its code is recipes §22–§30.

## What it does (measured, frame by frame)

| t (s) | what | the move |
|---|---|---|
| 0.0–0.9 | Phone far away, tumbling | One full Y-spin, fast first, the back flashing past with blur. Scale ~0.25 → 1, a Z-roll unwinding. It lands square to camera at 0.9s. |
| 0.9–1.2 | Phone, face on | A slow push. Lit by a cobalt radial glow behind it, nothing else in frame. |
| 1.2–1.6 | The screen tilts back | The camera drops to a low, grazing angle. **UI cards lift off the screen** (reel thumbnails, a blue badge card), each to its own height and standing up toward the lens. |
| 1.6–1.9 | Fly-through | The camera skims over the lifted cards so fast they smear: 2–3 frames of full motion blur. |
| 2.0–2.4 | Skim along a row | The highlights row and the "Share profile" button pass right to left at a grazing angle, with heavy depth of field. |
| 2.4–2.5 | Whip | ~0.12s, the frame is a smear. |
| 2.5–3.2 | Header | It lands on the profile header (logo badge, bio) and drifts, then orbits so the phone's metal edge sweeps through the frame. |
| 3.3–4.2 | **Hologram rise** | Glowing concentric rings stack up out of the profile badge, then the app icon materialises (translucent, then solid) and rises above them. |
| 4.3 | Hard cut (on a vocal hit) | A blue void. A tiny glass cube, logo on one face. |
| 4.3–6.4 | **Letters orbit the cube** | The sung "Ahh" letters spiral in from scattered points into a ring and orbit it. The front letters are bright, the back ones dim and pass behind the cube. Giant outlined ghost type drifts in the background. The cube spins away at the end. |
| 6.47 | Hard cut to a lit plane | Light grey with a heavy vignette. |
| 6.5–8.0 | **Camera-tracked lyrics** | Each word appears where the last ended, and the camera follows that "write head": tight, then a whip to the next word. The text plane is tilted in 3D and keeps turning. Every word has its own entrance (below). |
| 8.1–8.6 | **Drum pull-back** | The camera pulls back and the lit plane becomes an ellipse in black. The words were on a cylinder all along and scroll round it ("Dragon Balls"). Then it pushes back in. |
| 8.6–9.2 | Letters assemble | "Bitch / I feel / like" letters fly together from scattered positions. The next word's first letter rises in red from the bottom edge as a teaser. |
| 9.27 | Hard cut to black | Neon type with bloom. |
| 9.3–9.6 | "cell" in red | Letters type on. The 3D plane drifts and rotates. |
| 9.7–10.3 | **Letter swap** | "cell" turns into "And", letter by letter, in yellow. "I'm" follows, then "schizophrenic" in blue slides in under it, tightly stacked (negative leading). |
| 11.0–11.9 | Camera move | The camera pans down; "might do" (white) slides in. "DAMAGE" in red rises letter by letter with dripping (horror) styling. |
| 11.9–12.4 | "life is cell" | Red, with a size change on "is". |
| 12.4–13.0 | **The props act out the word** | Metal prison bars drop in front of "cell", staggered, from the top. |
| 13.0–13.4 | Defocus → logo | Everything goes soft and dark, and the logo **racks into focus** from a blur. |
| 13.4–15.5 | Hold | The logo with a soft bloom. **The music has stopped**: a silent 2s hold. |

**Pace:**
- There are only **3 hard cuts in 15.5s** (4.3, 6.47, 9.27). Everything else is one continuous camera.
- The cuts and word entrances follow **the vocal**, not a bar grid. A word lands every 0.25–0.45s, each one on its syllable.

## The ideas worth stealing

1. **The UI is a place.**
   - The screen is a plane in 3D, and the camera dives low over it, skims along it, whips across it and orbits it.
   - It never presents the screen flat for more than ~0.3s after the intro.
   - Nothing cuts between parts of the UI: the camera *travels*.
2. **Depth from the UI itself.**
   - The layers are cards lifted off the glass at different heights (parallax), rings stacking in z, the phone's edge passing by, and depth of field.
   - There's no HUD. The quiet layers are depth layers.
3. **The brand comes out of the product.**
   - The logo isn't stamped on. It *rises out of* the profile badge as a hologram.
   - Then it becomes a 3D object (the cube), and at the end a wordmark.
   - That's the through-line: badge → hologram → cube → logo.
4. **A camera that writes.** In the lyric section, each new word is placed where the reading eye goes next, and the camera moves to keep the newest word near centre. Old words drift off the edge. It reads like the camera is following a pen.
5. **No word enters the same way twice in a row.** The entrances used:
   - letters on an arc, one by one ("yeah")
   - **caret → block → label**: a thin black bar grows into a square, then into a box the word rises inside ("she")
   - a horizontal slam with blur ("suck", "them")
   - a rise from below ("Dragon")
   - letters assembling from scattered points ("Bitch")
   - a letter swap from the previous word ("cell" → "And")
   - a stacked slide under the line above ("schizophrenic")
   - letter-by-letter dripping rises ("DAMAGE")
6. **Colour means something.** On the lit plane the type is grey, with one accent word in purple. In the dark section each word gets a colour (red, yellow, blue, white, red), with bloom. The colour changes on the word, never mid-word.
7. **The props act out the lyric.** "cell" gets prison bars. Use this once per piece, on the strongest word.
8. **The lens is part of the look:** a heavy radial vignette, depth-of-field blur on far planes, a thin chromatic fringe on bright edges, and motion blur on every fast move.
9. **Ending:** the rack focus from blur to sharp, then a silent hold of about 2s. The silence makes the logo land.

## Building one

1. **Rig** (recipe §22): `#view` (perspective about 1500px) > `#cam` (tilt, orbit, dolly) > `#pan` (slides along the screen's own plane) > `#phone` (spin) > slabs, back, front > `#screen`. Lifted cards and holograms are **siblings of the screen inside `#phone`**, not children of it (see the gotchas).
2. **The screen content:**
   - **Real captures** (best, for a real product): one `<img>` of a 2× screenshot filling `#screen`. A lifted card is a second `<img>` of the same capture inside a box the size of the card, with `object-fit: none; object-position: -x -y` so it shows exactly that region, placed over it.
   - **Drawn UI:** divs, as in the example (status bar, header, highlights, grid with view counts, tab bar).
3. **Camera beats** (all on the beat helper):
   - Tumble in: ~2–3 beats.
   - Push while it settles: never a still hold.
   - Dive: about 1.5 beats.
   - Lift the cards: staggered about 0.07s.
   - Whip to a second area: 0.3–0.4s, expo.inOut.
   - Skim: about 2 beats, power1.inOut.
   - Whip to the brand spot, then a slow orbit and push.
   - Hologram: about 4 beats.
   - Whip-zoom into the hologram, then a hard cut on the beat.
4. **Framing:**
   - Keep `#cam` z at about 0.4–0.5 × perspective during the fly-over, so the screen fills the frame. When the phone is visible whole, the camera is too far.
   - Tilt 45–58°.
   - Add a Z-roll of 5–9° on whips for energy.
5. **The brand object** (§25): a hard cut on the beat into a glass cube or tile at the size the hologram was at the cut, then a letter ring orbiting it (§26), with ghost outlined type drifting behind.
6. **The lyric section** (§27–§29). Take the word times from the transcript (`transcribe` → `read_transcript`), subtract the scene's start, and land each word on its own start time. Keep a list of entrances and rotate through it. One accent colour on the lit plane; a colour per word in the dark.
7. **The end** (§30): an iris close or defocus, then the rack-focus logo and a hold of at least 1.5s. If you control the music, end it before the logo.
8. **Render:** 9:16 for social (the reference's own format), `motion_blur: true` (the fly-through depends on it), and `finish: "film"` for grain and vignette, or "clean" with your own vignette layer.

## Palette and type (reference → Bana's version)

| role | reference (approximate, read from the frames) | Bana Carbon version (the example) |
|---|---|---|
| void | navy `#020818` → electric blue glow `#1236ff` | deep `#07090c` → mint glow `#0f3a39` |
| hologram and glass | `#2f6bff` edges, white glow | mint `#69d1bf` edges, `rgba(160,255,235,.3)` glass |
| lit plane | `#eef0f2` centre → `#2b2e33` vignette, grey type `#444a52` | the same |
| accent words | purple `#8b3fa8`; neon red `#e0262f`, yellow `#e8d72a`, blue `#2a8cff` | pink `#ed69a0`, amber `#e6a338`, mint `#69d1bf` |

Type is a tight, heavy grotesk (SF-like, 700–900, tracking −0.03 to −0.045em) with a soft drop shadow on the lit plane (`0 10px 18px rgba(0,0,0,.28)`) so the words float above it. Neon uses a two-layer text-shadow glow. Set it once in CSS and never tween it.

## Prompting Bana's writer instead (route B)

Look `kinetic`, writer `opus`, `motion_blur: true`, `inputs.styleVideo` = this reference (with the user's agreement). Write the beat sheet with these items:
- the camera's path over the UI: dive, lift, whip, skim, whip, orbit
- which UI element the brand rises from
- the brand object and its letter ring
- each lyric word with its time, entrance and colour
- the prop pun
- the rack-focus end and the silent hold

Name "one continuous camera, only N hard cuts". Without that the writer tends to cut between flat screenshots.
