# Recipes: HyperFrames code for each signature move

Every snippet here comes from a complete, rendered example in `../examples/`:
- `kinetic-reel.html`: 15s, 128 BPM. §1–§12, §20, §21.
- `ui-morph-loop.html`: 12s seamless loop. §13–§15.
- `data-callouts.html`: 10s, 144 BPM, riso. §16–§19.
- `device-flythrough.html`: 15s, 9:16, 140 BPM, a 3D device and lyric type. §22–§30.

Start from the example closest to the job, not a blank page. The examples follow Bana's HyperFrames rules, the same ones the in-app writer is held to:
- one paused `tl`, every tween at an explicit time
- `.clip` layers are full-frame
- no Math.random or clocks
- type moves only by transform
- libraries and `hf-kit.js` load by file name

## Gotchas learned from rendering these

- **`fromTo` renders its from-state immediately** (`immediateRender: true` by default). For an element that is visible earlier, or that gets several fromTo tweens, pass `immediateRender: false`, or frame 0 shows the wrong state. For an element that should be hidden until its entrance, keep it true.
- **Measured positions:** fonts load after your script runs. Measure inside function-based values (`x: () => …`), which are read when the tween first renders, after fonts are ready. Use them with `immediateRender: false`. See §12.
- **Never give an element a CSS `transform` that GSAP also moves.** Bana's linter rejects the page (`gsap_css_transform_conflict`). Centre a tooltip with `gsap.set(el, { xPercent: -50, yPercent: -150 })`, not with `translate(-50%, …)` in CSS. A `fromTo` that sets both ends is exempt.
- **`tl.call` and `onComplete` don't fire when the renderer seeks.** Anything that changes text or state over time goes in an `onUpdate` of a tween on a plain object (a "clock") that covers the window. See §2.
- **Warnings** like "Invalid property force3D … Missing plugin?" come from tweening plain clock objects under `gsap.defaults({ force3D: true })`. They're harmless.
- **Seamless loops:** an element that a tween has touched sits on its own GPU layer, so its text anti-aliases a hair differently from frame 0. `gsap.set` the looping elements to their resting transform with `force3D: true` at build time, then check the seam (qa.md, "Loop").
- **Render time** with `motion_blur: true` (8 sub-frames) is about 17s per second of 1080p on this machine. 15s takes about 4 minutes. Without blur it's about 5× faster. Draft without blur, then do the final with it.
- Clips that start on a bar line must have `data-start` equal to `beat(n)` written as a decimal (1.875, not 1.88). Round only at the 4th decimal.

### 3D gotchas (from `device-flythrough.html`)

- **`overflow: hidden` flattens `preserve-3d`.** Only a leaf may clip, such as the phone's `#screen`. Anything that must stand off the glass (lifted cards, rings, the hologram tile) is a sibling of the screen inside the `preserve-3d` phone, positioned in phone coordinates (screen coordinates plus the bezel inset).
- **GSAP writes `translate3d → rotate → scale`,** so a translate on a rotated element moves in the parent's frame. Nest the rig to get the moves you mean: `#cam` (rotationX/Y/Z, z) > `#pan` (x, y). Moving `#pan` slides along the tilted screen, the way a camera skims a surface. To centre a point P of the phone (relative to its centre), set `#pan` to −P.
- **Keep everything in front of the lens.** For every element, `#cam` z plus the element's own z plus its offset from rotation must stay under the perspective (1500px), or it flips and vanishes. A whip-zoom ends at about 0.8 × perspective.
- **Billboards counter-rotate.** A tile that must face the lens while the camera is tilted by θ gets `rotationX: -θ`, with `transform-origin: 50% 100%` so it stands up from the surface. Tween it with the camera's tilt.
- **`HFKit.maskReveal` doesn't clip an absolutely positioned element:** its containing block is the positioned ancestor, not the inline mask. Give it a mask box of your own (`overflow: hidden`, the word's size) and tween `yPercent` inside it (§28).
- **Off-frame starts under a 3D tilt** must be farther off than flat maths suggests. Perspective pulls them into view, as with bars at `y: -2100` peeking in at the top. Check frame 0 of each chapter.
- **8 sub-frames step on very fast 3D whips.** When the camera is close (cam z ≈ 0.5 × perspective), a `#pan` whip of 400px in 0.38s moves the picture ~200px a frame at its peak, and the blur shows as stacked copies (`device-flythrough` at 2.5s). For one continuous smear, keep the peak under ~120px a frame: a shorter `#pan` distance, a 0.45–0.5s whip, or a bigger `rotationZ` roll doing part of the move.
- **Don't fake defocus by tweening `filter`.** Use two copies, one with a static CSS `filter: blur()`, and crossfade them (§30).

## §1 Page skeleton and beat grid

```html
<!doctype html><html><head><meta charset="UTF-8">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,100..900">
<script src="gsap.min.js"></script><script src="MorphSVGPlugin.min.js"></script><script src="hf-kit.js"></script>
<style>html,body{margin:0}#root{position:relative;width:100%;height:100%;overflow:hidden}</style></head><body>
<div id="root" data-composition-id="main" data-start="0" data-width="1920" data-height="1080" data-duration="15"> … </div>
<script>
gsap.registerPlugin(MorphSVGPlugin)
gsap.defaults({ force3D: true })
const S = 15, BPM = 128, B = 60 / BPM, beat = (n) => n * B
const tl = gsap.timeline({ paused: true })
// … every tween at beat(n), or beat(n) - d for a move of length d that must LAND on beat n
window.__timelines['main'] = tl
</script></body></html>
```

## §2 Beat HUD (timecode, BPM, beat squares, bar, chapter, colour that flips with the ground)

One clock drives every readout. That keeps them deterministic and correct on any seek. (`kinetic-reel.html` › HUD)

```js
const hudClock = { t: 0 }
const paintHud = () => {
  const t = hudClock.t, f = Math.floor(t * 30), b = Math.floor(t / B + 1e-6), bar = Math.floor(b / 4)
  tc.textContent = `00:${pad(Math.floor(f / 1800))}:${pad(Math.floor(f / 30) % 60)}:${pad(f % 30)}`
  sqs.forEach((s, i) => s.classList.toggle('on', i === b % 4))          // ■□□□ steps on every beat
  barEl.textContent = `BAR ${bar + 1}/8`; chapter.textContent = CHAPTERS[bar]
  hud.style.color = HUD_INK[bar]                                         // light on dark grounds, ink on light
}
paintHud()
tl.to(hudClock, { t: S, duration: S, ease: 'none', onUpdate: paintHud }, 0)
tl.fromTo('#prog', { scaleX: 0 }, { scaleX: 1, duration: S, ease: 'none' }, 0)   // progress hairline
```

Ticks are 22px L-shapes with `border-color: currentColor`, inset 48px. Labels are mono at 15px with 0.14em tracking, the bold part at full opacity and the rest at 0.55.

## §3 Colour-card cuts

Back-to-back clips. The swap *is* the cut, exactly on the bar.

```html
<div class="clip" data-start="1.875" data-duration="1.875"><div class="fill" style="background:#f04b3a"></div> … </div>
<div class="clip" data-start="3.75"  data-duration="1.875"><div class="fill" style="background:#0f0f11"></div> … </div>
```

A canvas that spans two chapters goes in its own clip over the two ground clips (`kinetic-reel.html` § FIELD/DEPTH).

## §4 Word slam (with motion blur on)

```js
tl.fromTo('#wMake', { x: -900, scaleX: 1.7 }, { x: 0, scaleX: 1, duration: 0.22, ease: 'expo.out' }, beat(4))
```

With `motion_blur: true` this gives 3 frames of streak, then the settle, like the reference.

## §5 Letters on an arc, a squeeze, a mask rise

```js
HFKit.chars(tl, wordSpan, beat(5) - 0.02, { duration: 0.34, stagger: 0.035, from: { y: -150, x: 70, rotate: -28, opacity: 0 }, ease: 'back.out(1.7)' }) // arc
HFKit.chars(tl, wordSpan, beat(7) - 0.04, { duration: 0.24, stagger: 0.03, from: { x: 220, scaleX: 2.2, opacity: 0 } })                      // squeeze in from the right
HFKit.chars(tl, wordSpan, at, { duration: 0.42, stagger: 0.045, mask: true, from: { y: 260 } })                                                 // rise out of a mask
HFKit.maskReveal(tl, el, at, { duration: 0.26, from: 'bottom' })                                                                               // the whole line rises
```

If a word holds child elements (corner brackets, a coloured period), first wrap only its text node in a span and split that (`wrapText()` in the reel). Otherwise `chars()` flattens the children.

## §6 Camera re-frame (a whip that makes room for the next word)

Put the lines in a `#cam` wrapper (`display:inline-block; transform-origin:0 0`) and move it in percentages, so it doesn't depend on font metrics:

```js
tl.set('#cam', { scale: 1.55, xPercent: 20, yPercent: 26 }, beat(4))                             // tight on the first word
tl.to('#cam', { scale: 1.15, xPercent: 4, yPercent: 14, duration: 0.18, ease: 'power3.inOut' }, beat(5) - 0.14)
tl.to('#cam', { scale: 1, xPercent: 0, yPercent: 0, duration: 0.18, ease: 'power3.inOut' }, beat(6) - 0.14)
tl.to('#cam', { scale: 1.025, duration: rest, ease: 'none' }, beat(7) + 0.3)                       // breathe on the hold
```

Size the final layout to keep 8% margins: 176px Archivo wdth 118 for two lines of about 10 characters at 1920 wide.

## §7 Corner brackets snapping round a word

Four `<i class="corner">` inside the word (`position:relative`), each an L made of two 6px borders:

```js
tl.fromTo('#wEvery .corner', { scale: 0, x: (i) => [-30, 30, -30, 30][i], y: (i) => [-30, -30, 30, 30][i] },
  { scale: 1, x: 0, y: 0, duration: 0.2, ease: 'expo.out', stagger: 0.02 }, beat(5.5))
```

## §8 Shape morph in a transform gizmo, a live readout, satellites

```js
tl.to('#morph', { morphSVG: SQUARE_D, fill: '#302ff7', duration: 0.34, ease: 'expo.inOut' }, beat(9) - 0.17)   // centred on the beat
tl.to('#rotor', { rotation: 75, duration: 0.42, ease: 'expo.inOut' }, beat(9) - 0.21)                          // gizmo + shape rotate together
tl.to(sats, { scale: 1.45, duration: 0.14, ease: 'power2.out', stagger: 0.012, yoyo: true, repeat: 1 }, beat(9) - 0.07)
// readout through a clock: `Rot ${gsap.getProperty('#rotor','rotation').toFixed(1)}°`, shape name from the clock's time
```

The gizmo is a div with a 1.5px border at 55% opacity and 8 square handles at the corners and edge midpoints, inside the rotating `#rotor` with the SVG. Build the flower from a polar function (`r = 86 + 20·cos 6θ`, 96 points), and use rounded paths for the square and triangle. MorphSVG blends any of them.

## §9 Dot field → ripple → tilt → sphere → torus → cube (canvas, one pure draw(t))

`kinetic-reel.html` § FIELD → DEPTH. The pattern:
- N points (32×18 = 576) with a position in every shape: `grid[k]`, `sphere[k]` (Fibonacci), `torus[k]` (u, v grid), `cube[k]` (48 per edge × 12).
- `draw(t)` computes each shape's blend from t with an eased `span(t, start, dur)`. It staggers the blend by column for an organic flow, rotates (tilt about X, spin about Y), projects with `f = 1100 / (1100 + z)`, sorts by z, then draws.
- Ripples are a function of t: a ring at radius `(t - at) × 1100`. Points within ~70px of it grow and turn the accent.
- Keep the tilt continuous across the cut. The blue chapter starts at the tilt the paper chapter ended at, then eases to its own.
- Drive it with `const clock = { t: T }; tl.to(clock, { t: END, duration: END - T, ease: 'none', onUpdate: () => draw(clock.t) }, T)`.

## §10 Rings of words (text on circles, alternate spin, collapse to the dot)

```js
// each ring: <path id="rpN" d="M cx-r,cy a r,r 0 1,1 2r,0 a r,r 0 1,1 -2r,0"/> + <text><textPath href="#rpN" textLength="2πr - fs/2" lengthAdjust="spacing">…</textPath></text>
tl.fromTo(g, { scale: 0.55, opacity: 0, rotation: i % 2 ? 40 : -40, svgOrigin: '960 540' }, { scale: 1, opacity: 1, rotation: 0, duration: 0.4, ease: 'expo.out' }, T + beat(i * 0.5))
tl.to(g, { rotation: (i % 2 ? -1 : 1) * 70, duration: …, ease: 'none', svgOrigin: '960 540' }, …)                   // constant counter-rotation
tl.to('#rings g', { scale: 0, rotation: '+=220', opacity: 0, duration: 0.36, ease: 'expo.in', stagger: 0.03, svgOrigin: '960 540' }, beat(27))
```

`textLength` set once (not animated) spaces the words evenly round the whole circle.

## §11 Striped ribbon that ties a knot

Five copies of one path, stroked from widest to narrowest: ink 74, red 60, paper 42, blue 26, paper 9. All take the same DrawSVG window:

```js
tl.fromTo(paths, { drawSVG: '0% 0%' }, { drawSVG: '0% 62%', duration: beat(2), ease: 'power2.inOut' }, T)
tl.to(paths, { drawSVG: '100% 100%', duration: beat(1.6), ease: 'power3.in' }, T + beat(2.2))     // the tail chases off
```

Impact ticks: 8 thin bars at the crossing point fly outward over 0.22s on the beat the loop closes.

## §12 Lockup where the through-line dot becomes the period (a match cut)

```js
const atCentre = { x: () => 960 - centreOf(dot).x, y: () => 540 - centreOf(dot).y, scale: 34 / (0.17 * 250) }
tl.fromTo(dot, atCentre, { ...atCentre, duration: 0.3, ease: 'none', immediateRender: false }, T8)  // holds where the last scene left it
tl.to(dot, { x: 0, y: 0, scale: 1, duration: 0.5, ease: 'back.out(1.3)' }, T8 + 0.3)                // drops into its place
// centreOf: walk offsetLeft/offsetTop up to #root (ignores transforms, so it is the resting place)
```

Then the tagline (tracked caps, opacity and y) on the next beat, a metadata line by ScrambleText on the one after, and a 2.5% scale drift on the whole lockup to the end.

## §13 Cursor, click, ripple

```js
function move(at, x, y, d = 0.5) { tl.to('#cursor', { x, y, duration: d, ease: 'power2.inOut' }, at) }
function click(at, x, y, squash = '#box') {
  tl.to('#cursor', { scale: 0.82, duration: 0.07, ease: 'power2.out' }, at)
  tl.to('#cursor', { scale: 1, duration: 0.16, ease: 'back.out(3)' }, at + 0.07)
  if (squash) { tl.to(squash, { scale: 0.965, duration: 0.07 }, at); tl.to(squash, { scale: 1, duration: 0.22, ease: 'back.out(2.5)' }, at + 0.07) }
  // a new .ripple per click: fromTo { x, y, scale: .2, opacity: .9 } → { scale: 1, opacity: 0 }, 0.45s expo.out, immediateRender: false
}
```

The cursor is an SVG arrow with `transform-origin` at its tip, `left:0; top:0`, moved in frame pixels. Arrive 2–3 frames before the click. A drag is `scale: 0.86` held while the cursor and the dragged value tween together.

## §14 One container, many states

```js
function morph(at, s, d = 0.45) { tl.to('#box', { width: s.w, height: s.h, borderRadius: s.r, backgroundColor: s.bg, duration: d, ease: 'power3.inOut' }, at) }
function swap(at, from, to, d = 0.45) {
  if (from) tl.to(from, { opacity: 0, scale: 0.94, duration: d * 0.35, ease: 'power2.in' }, at)
  if (to) tl.fromTo(to, { opacity: 0, scale: 0.96, y: 10 }, { opacity: 1, scale: 1, y: 0, duration: d * 0.55, ease: 'power3.out', immediateRender: false }, at + d * 0.45)
}
```

`#box` is `position:absolute; inset:0; margin:auto`, so it stays centred while its size tweens. Width and height tweens are fine on a box, never on text. Each state's contents is a `.layer` (absolute, inset 0, flex-centred) holding a fixed-size inner block, so nothing reflows as the box grows.

## §15 Live UI values

- **Scrubber:** a clock `{ p }` whose onUpdate sets the fill's scaleX, the thumb's x and both time labels. The cursor tweens the same distance on the same ease.
- **Equaliser:** bars' scaleY from `0.25 + 0.75·|sin(t·(7 + 2.3i) + 1.7i)|` in a clock.
- **Chart hover:** sample the chart's points, `at(u)` → [x, y]. A clock on u moves the dot, tooltip and cursor together. The tooltip value is a function of u.
- **Play → pause:** two icons stacked. The old one scales to 0.6 and fades in 0.12s, then the new one scales in from 0.6 with back.out.

## §16 Counters, odometer, date stamp, percent badge

```js
HFKit.counter(tl, el, at, { from: 61200, to: 84320, duration: 1.1 })                    // big number (tabular figures)
// odometer: each digit cell holds a strip of 0–9 twice (150px per digit); roll forward
tl.to(strip, { y: -150 * (a + ((b - a + 10) % 10 || 10)), duration: 0.9 + (n - i) * 0.12, ease: 'power3.inOut' }, at)  // leftmost settles last
// date stamp: a clock counting days, `2026.09.${pad(Math.floor(day.n))}`, plus a blinking dot (steps(1), yoyo, finite repeat)
// badge escalation on bar lines: value roll (expo.out 0.5) + scale pop 1.12 → 1 + colour flash pink → orange
```

## §17 Slap-on label, taped card, stamp with screen shake

```js
function slap(target, at, o = {}) {
  tl.fromTo(target, { scale: o.from || 1.25, rotation: (o.rot || 0) - 7, opacity: 0 },
    { scale: 1, rotation: o.rot || 0, opacity: 1, duration: 0.26, ease: 'back.out(1.8)' }, at - 0.08)   // lands on the beat
}
tl.fromTo('#stamp', { scale: 1.9, rotation: -14, opacity: 0 }, { scale: 1, rotation: -8, opacity: 1, duration: 0.11, ease: 'power4.in' }, beat(10) - 0.11)
function shake(at, px = 7) { [[px, -px * .6], [-px * .7, px * .5], [px * .4, px * .3], [0, 0]].forEach(([x, y], i) => tl.to('#stage', { x, y, duration: 1 / 30, ease: 'none' }, at + i / 30)) }
```

Tape is a translucent paper strip (`rgba(244,240,230,.62)`, rotated −4°) whose scaleX draws on 0.1s after the card lands. Hard offset shadows (`6px 8px 0 rgba(…,.22)`) give the printed, collaged feel.

## §18 Chart that draws, with a riding tip and milestones

```js
tl.fromTo('#line', { drawSVG: '0%' }, { drawSVG: '100%', duration: D, ease: 'power1.in' }, T)
tl.to(draw, { u: 1, duration: D, ease: 'power1.in', onUpdate: () => { const [x, y] = along(draw.u); gsap.set('#tipDot', { x, y }) } }, T)
// a milestone at u pops when the tip reaches it: with power1.in that is T + sqrt(u) × D
```

Draw the line from 40–50 sampled points (`along(u)` interpolates them) so the tip, the milestones and the stroke agree.

## §19 Karaoke strip

```js
// words as <span class="w">word<u></u></span>, dim (opacity .38) until sung
LYRIC.forEach(([, b], i) => {
  tl.to(words[i], { opacity: 1, duration: 0.08, ease: 'none' }, beat(b))                                    // or the transcript's word start
  tl.fromTo(words[i].querySelector('u'), { scaleX: 0 }, { scaleX: 1, duration: 0.18, ease: 'expo.out' }, beat(b))  // accent underline draws in
  tl.to(words[i].querySelector('u'), { backgroundColor: 'rgba(61,70,117,.35)', duration: 0.15 }, nextWordTime)       // then goes quiet
})
```

For a real song, the times come from `read_transcript` after `transcribe`. Subtract the scene's start on the timeline.

## §20 Echo marquee rows behind a hero word

```js
HFKit.marquee(tl, $('echo'), { text: 'NEVER', rows: 7, size: 150, speed: 240, stroke: '#0f0f11', strokeWidth: 2, fill: 'transparent', font: '"Archivo", sans-serif', start: T, end: T + B * 2 })
// the hero (solid) sits on the middle row; the echo container fades in from 0.4 → 1 over a beat
```

## §21 Half-beat type run (the accelerating climax)

One clip per word, each `B/2` long, each with its own ground and its own entrance. Never the same entrance twice in a row:

```html
<div class="clip" data-start="11.25"    data-duration="0.234375"> red,  "EASE" squeezed from scaleX 2.2 </div>
<div class="clip" data-start="11.484375" data-duration="0.234375"> ink,  "IN." streaks in from x +600 </div>
<div class="clip" data-start="11.71875"  data-duration="0.234375"> paper,"EASE" letters fall from y -200, stagger .02 </div>
<div class="clip" data-start="11.953125" data-duration="0.234375"> blue, "OUT." slides out to x -400 as it lands </div>
<div class="clip" data-start="12.1875"   data-duration="0.46875">  lime, "NEVER" + echo rows (§20) </div>
<div class="clip" data-start="12.65625"  data-duration="0.46875">  ink,  "LINEAR." with a ruler line drawn at constant speed </div>
```

Each entrance must finish within about 0.15s, so the word is readable for the rest of its half-beat.

## §22 The device rig (lens, camera, pan, phone with thickness)

```html
<div id="view">                                   <!-- perspective: 1500px; perspective-origin: 50% 46% -->
  <div id="cam" class="p3"><div id="pan" class="p3"> <!-- both: absolute, left/top 50%, 0×0 -->
    <div id="phone" class="p3">                     <!-- 500×1020, left -250, top -510 -->
      <div id="slabs" class="p3"></div>             <!-- 7 rounded planes at z -2…-14: the metal edge -->
      <div id="back">…</div>                        <!-- backface-visibility: hidden, rotated to face behind -->
      <div id="front"><div id="screen">…UI or <img> capture…</div></div>  <!-- only #screen clips -->
      <div id="lifts" class="p3">…</div>            <!-- cards that lift off the glass, phone coordinates -->
      <div id="holo" class="p3">…rings + tile…</div>
    </div>
  </div></div>
</div>
```

```js
for (let k = 0; k < 7; k++) { const d = document.createElement('div'); d.className = 'slab'; $('slabs').appendChild(d); gsap.set(d, { z: -2 * (k + 1) }) }
gsap.set('#front', { z: 0.5 }); gsap.set('#back', { z: -16, rotationY: 180 })
```

The slabs carry a metal gradient (`linear-gradient(90deg, #4b5058, #b9bec6 45%, #6b7078 70%, #3a3e45)`), so the edge reads as a bevel when the phone turns. Give the back a camera bump and a small mark: it flashes past during the spin.

## §23 Tumble in, then dive and skim

```js
// one spin, fast first, so the back smears past; then a small overshoot, then a push (never a still hold)
tl.fromTo('#phone', { rotationY: -400, rotationZ: -38, rotationX: 24, scale: 0.28, y: 160 },
  { rotationY: 0, rotationZ: 0, rotationX: 0, scale: 1, y: 0, duration: beat(3), ease: 'power3.out' }, 0)
tl.to('#cam', { z: 160, duration: beat(2.6), ease: 'power1.inOut' }, beat(1.4))
// dive: tilt back, dolly close (z ≈ 0.43 × perspective) and slide to the first area
const GRID = { x: 0, y: -235 }, HLROW = { x: 140, y: 110 }, AVATAR = { x: 154, y: 376 }   // −(point relative to phone centre)
tl.to('#cam', { rotationX: 50, z: 640, y: 60, duration: beat(1.6), ease: 'power3.inOut' }, beat(4))
tl.to('#pan', { ...GRID, duration: beat(1.6), ease: 'power3.inOut' }, beat(4))
// whip (0.38s expo.inOut + a dutch roll) → skim (power1.inOut) → whip → slow orbit
tl.to('#pan', { ...HLROW, duration: 0.38, ease: 'expo.inOut' }, beat(6) - 0.2)
tl.to('#cam', { z: 760, rotationZ: -9, duration: 0.38, ease: 'expo.inOut' }, beat(6) - 0.2)
tl.to('#pan', { x: -40, duration: beat(1.9), ease: 'power1.inOut' }, beat(6) + 0.18)
tl.to('#pan', { ...AVATAR, duration: 0.36, ease: 'expo.inOut' }, beat(8) - 0.18)
tl.to('#cam', { rotationY: -16, z: 740, rotationZ: 0, duration: beat(4) - 0.18, ease: 'power1.inOut' }, beat(8) + 0.18)
```

A light sheen (a 260px white-to-transparent band inside `#screen`) sweeps across the glass during the spin.

## §24 Cards lift off the screen

A lifted card is a copy of a tile placed exactly over it in phone coordinates (screen position + 12px bezel), hidden until it lifts:

```js
;['#lift0', '#lift1', '#lift2', '#badge'].forEach((id, k) => {
  tl.set(id, { opacity: 1 }, beat(4.6) + k * 0.07)
  tl.fromTo(id, { z: 0, rotationX: 0 }, { z: [40, 70, 55, 110][k], rotationX: -[14, 20, 16, 26][k],
    duration: 0.5, ease: 'back.out(1.5)', immediateRender: false }, beat(4.6) + k * 0.07)
})
```

`.lift { transform-origin: 50% 100%; backface-visibility: hidden; box-shadow: 0 30px 50px rgba(0,0,0,.55) }`. The negative rotationX stands each card up toward a camera tilted back. Different heights give parallax as the camera skims. With a real capture, the card is an `<img>` of the same screenshot with `object-fit: none; object-position: -{x}px -{y}px`.

## §25 Hologram rise (rings stack, the tile materialises and stands up)

```js
gsap.utils.toArray('#holo .ring').forEach((r, k) => tl.fromTo(r, { z: 0, scale: 0.7, opacity: 0 },
  { z: [16, 40, 68, 100][k], scale: 1, opacity: [0.95, 0.75, 0.55, 0.35][k], duration: 0.5, ease: 'expo.out' }, beat(12 + k * 0.25)))
tl.fromTo('#holoTile', { z: 0, scale: 0.55, rotationX: -56 }, { z: 150, scale: 1, rotationX: -56, duration: beat(1.5), ease: 'back.out(1.3)' }, beat(13))
;[[0, 0.35], [2, 0.08], [4, 0.7], [6, 0.3], [8, 1]].forEach(([f, o]) => tl.set('#holoTile', { opacity: o }, beat(13) + f / 30))  // flicker on
tl.to('#cam', { rotationX: 20, rotationY: -6, z: 700, duration: beat(2.2), ease: 'power2.inOut' }, beat(13.4))   // tilt up to meet it…
tl.to('#holoTile', { rotationX: -20, duration: beat(2.2), ease: 'power2.inOut' }, beat(13.4))                     // …while it keeps facing the lens
tl.to('#cam', { z: 1220, duration: beat(0.6), ease: 'expo.in' }, beat(15.4))                                      // whip-zoom; hard cut on b16
```

`#holo` sits on the badge's centre in phone coordinates. Rings are bordered circles with an outer and an inset glow. The tile is the `.glass` style (a translucent gradient, a 2px light rim, inner and outer glow) with the mark inside. Before the rings, fade up a radial glow behind the badge on the screen itself.

## §26 Glass cube with an orbiting letter ring (match cut from the tile)

```js
;[[0, 0], [90, 0], [180, 0], [-90, 0], [0, 90], [0, -90]].forEach(([ry, rx], i) => gsap.set(faces[i], { rotationY: ry, rotationX: rx, z: 150 }))
tl.fromTo('#cubeWrap', { scale: 2.3 }, { scale: 1, duration: beat(1.2), ease: 'expo.out' }, beat(16))   // starts at the size the tile was cut at
// the ring: one clock paints every letter (fly in from far, spin, depth fade, collapse) as a pure function of t
const paintRing = (t) => {
  const u = t - T4, c = clamp((t - TC) / beat(0.8)), ec = c * c * c
  rls.forEach((l, i) => {
    const d = clamp((u - i * 0.014) / 0.55), R = (980 - 640 * out4(d)) * (1 - ec)
    const th = i * (360 / rls.length) + u * 100 + ec * 240, rad = th * Math.PI / 180
    gsap.set(l, { x: R * Math.sin(rad), z: R * Math.cos(rad), rotationY: th, opacity: d * (0.22 + 0.78 * (Math.cos(rad) + 1) / 2) * (1 - ec) })
  })
}
tl.to(ringClock, { t: beat(20), duration: beat(4), ease: 'none', onUpdate: () => paintRing(ringClock.t) }, T4)
```

The ring lives inside `#cubeWrap` (tilted `rotationX: 12`), so 3D sorting passes the back letters behind the cube. Add a giant outlined ghost word (`-webkit-text-stroke: 2px rgba(accent, .12)`, transparent fill) drifting on x behind it.

## §27 Neon letter swap, the stacked line, props that act out the word

```js
const A = HFKit.chars(tl, $('nA'), beat(20) - 0.04, { duration: 0.32, stagger: 0.04, from: { y: -120, x: 60, rotate: -24, opacity: 0 }, ease: 'back.out(1.7)' })
const NB = HFKit.split($('nB'), false); gsap.set(NB, { opacity: 0 })
tl.to(A, { rotationX: 90, y: -50, opacity: 0, duration: 0.16, stagger: 0.035, ease: 'power3.in' }, beat(21) - 0.1)       // old letters flip away…
tl.fromTo(NB, { rotationX: -90, y: 50, opacity: 0 }, { rotationX: 0, y: 0, opacity: 1, duration: 0.24, stagger: 0.035,
  ease: 'back.out(1.6)', immediateRender: false }, beat(21) - 0.02)                                                     // …as the new ones flip in
tl.fromTo('#nC', { x: 700, scaleX: 1.7, opacity: 0 }, { x: 0, scaleX: 1, opacity: 1, duration: 0.24, ease: 'expo.out' }, beat(21.75) - 0.06)
// bars fall in front, staggered by a seeded amount, each with a small bounce
tl.fromTo(c, { y: -2700, z: 120 }, { y: 0, z: 120, duration: 0.3, ease: 'power3.in' }, at)
tl.to(c, { y: -26, duration: 0.09, ease: 'power2.out' }, at + 0.3); tl.to(c, { y: 0, duration: 0.12, ease: 'power2.in' }, at + 0.39)
```

Both words sit in the same place (`.nline`, absolute, centred, `perspective: 700px` so a letter's rotationX reads). The neon glow is two static text-shadows in the word's colour. The second line overlaps the first (top 170px under a 190px line): tight stacking is the look. The whole plane (`#tilt5`) turns slowly on X and Y for the chapter.

## §28 Camera that follows the write head, and caret → block → label

```js
const frame = (cx, cy, s) => ({ x: 540 - cx * s, y: 960 - cy * s, scale: s })   // #write: 1080×1920, transform-origin 0 0
gsap.set('#write', frame(300, 730, 1.55))                                         // tight on the first word
HFKit.chars(tl, $('lMake'), beat(24), { duration: 0.34, stagger: 0.05, from: { y: 110, x: 50, rotate: -30, opacity: 0 }, ease: 'back.out(1.7)' })
tl.fromTo('#lBox', { scaleX: 0.016, opacity: 0 }, { scaleX: 0.016, opacity: 1, duration: 0.01 }, beat(25) - 0.14)  // a caret-thin bar
tl.to('#write', { ...frame(520, 860, 1.25), duration: 0.2, ease: 'power3.inOut' }, beat(25) - 0.14)               // the camera follows
tl.to('#lBox', { scaleX: 0.28, duration: 0.12, ease: 'expo.out' }, beat(25))                                      // → a square
tl.to('#lBox', { scaleX: 1, duration: 0.24, ease: 'expo.out' }, beat(25.5))                                       // → the label
tl.fromTo('#lAny', { yPercent: 110 }, { yPercent: 0, duration: 0.3, ease: 'expo.out' }, beat(25.5))               // rises inside #anyMask
tl.fromTo('#lYou', { x: 760, scaleX: 1.8 }, { x: 0, scaleX: 1, duration: 0.22, ease: 'expo.out' }, beat(26.5) - 0.04)
```

The words are absolute in `#write` at staggered indents, placed where the eye goes next. The plane `#tilt6` is tilted (`rotationX: 9, rotationY: -16`) and drifts flatter over the chapter. The ground is a lit radial (`#eef0f2` → `#2b2e33`), and the type is grey with a soft drop shadow, with one accent word. For a song, replace the beats with word start times from the transcript.

## §29 Drum pull-back with an ellipse spotlight, then an iris close

```js
tl.to('#write', { x: '-=1500', duration: 0.24, ease: 'expo.in' }, beat(28.25) - 0.24)                        // the stack whips off
tl.fromTo('#gLight', { clipPath: 'ellipse(110% 110% at 50% 50%)' }, { clipPath: 'ellipse(56% 13% at 50% 50%)', duration: 0.36, ease: 'expo.out' }, beat(28.25) - 0.1)
dls.forEach((l, i) => { const th = i * STEP, rad = th * Math.PI / 180; gsap.set(l, { x: RD * Math.sin(rad), z: RD * Math.cos(rad), rotationY: th }) })
gsap.set('#drum', { z: -RD })                                                                               // front of the drum at z 0
tl.fromTo('#drum', { rotationY: 40 }, { rotationY: -(dls.length * STEP) + 10, duration: beat(2.6), ease: 'power1.inOut' }, beat(28.25) - 0.15)
tl.to('#gLight', { clipPath: 'ellipse(0% 0% at 50% 50%)', duration: beat(1.4), ease: 'expo.in' }, beat(29.6))   // iris close to black
```

The drum letters (`.dl`, `backface-visibility: hidden`) sit on a cylinder of radius 760 at 7.2° each and read left to right as it turns. A black fill under the lit ground makes the area outside the ellipse true black.

## §30 Rack-focus logo and the silent hold

```js
tl.fromTo('#logoSoft', { opacity: 0, scale: 1.14 }, { opacity: 1, scale: 1.0, duration: 0.5, ease: 'power2.out' }, beat(31))           // static filter: blur(26px)
tl.fromTo('#logoSharp', { opacity: 0, scale: 1.06 }, { opacity: 1, scale: 1.0, duration: 0.55, ease: 'power2.inOut' }, beat(31) + 0.35)
tl.to('#logoSoft', { opacity: 0.25, duration: 0.55, ease: 'power2.inOut' }, beat(31) + 0.35)                                            // keep a halo
tl.to(['#logoSharp', '#logoSoft'], { scale: 1.03, duration: S - beat(31) - 0.9, ease: 'none' }, beat(31) + 0.9)                          // hold drift
```

The two lockups are identical; only one has a CSS blur. Add a radial bloom behind them that grows over the hold. Hold for at least 1.5s, and end the music before the logo if you control it.
