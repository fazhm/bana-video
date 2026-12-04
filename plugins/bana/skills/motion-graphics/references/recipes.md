# Recipes: HyperFrames code for each signature move

Every snippet here comes from a complete, rendered example in `../examples/`:
- `kinetic-reel.html`: 15s, 128 BPM. §1–§12, §20, §21.
- `ui-morph-loop.html`: 12s seamless loop. §13–§15.
- `data-callouts.html`: 10s, 144 BPM, riso. §16–§19.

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
