# Style: UI micro-interaction morph loop

Reference: `full (3).mp4`, 14s, square, seamless loop (frames: `ui-loop-*.jpg`). One black shape never leaves the screen. It morphs through a sequence of interface states, each "used" by a cursor, and ends exactly where it began.

## The sequence (measured, about 1–1.5s per state)

| t | state | the interaction |
|---|---|---|
| 0.0 | **"Generate" pill button** (black, white label) | cursor glides in and clicks; the button squashes to 0.95 |
| 0.5 | label blurs out, pill shrinks to a **circle with a spinner** | spinner arc rotates |
| 1.0 | spinner → **check** | check strokes on, circle pops |
| 1.25 | circle stretches to a **now-playing pill** (art tile left, equaliser bars right) | bars bounce |
| 1.75 | pill grows to a **player card** (art, title, subtitle, scrubber, prev/play/next) | cursor clicks play, play → pause morph |
| 2.75 | cursor drags the **scrubber**; time labels count | thumb follows cursor |
| 3.75 | card collapses to a **volume slider** pill | cursor drags the fill left, then right |
| 5.0 | slider → **toggle switch**; knob slides, track goes grey → dark | knob stretches while moving |
| 6.25 | toggle widens to a **segmented control** (Day/Week/Month) | the black selection pill slides with stretch |
| 7.25 | control grows into an **analytics card** | big number rolls (68,388 → 83,868 → 84,320); line chart draws; cursor hovers points with a tooltip |
| 9.25 | Week tapped: number re-rolls (24,886 → 19,204), chart re-shapes | |
| 9.75 | card shrinks to a **blank sheet** | |
| 10.25 | sheet becomes a **command palette** | "frame" types letter by letter, list filters, a row highlights and inverts on Enter |
| 11.75 | palette → **toast** ("✓ Every frame is code") | |
| 12.5 | toast → **"Generate" button**, exactly as at 0.0 | loop point |

## What makes it feel expensive

- **One container.** The black (or white) surface is a single element whose width, height, border-radius and colour tween between states. Nothing cuts. The eye is never asked to find a new object.
- **Contents swap in the middle.** Old contents fade and scale to 0.96 with a slight blur-out (with motion blur on, speed does the blur) in the first 30% of the morph. New contents fade and rise in during the last 40%. Never at the same time as the container's fastest moment.
- **The cursor is the cause.** Every change follows a cursor action:
  - an eased glide (power2.inOut, 0.4–0.6s), arriving 2–3 frames before the click
  - the click: cursor to 0.85 and back over 0.15s, the target squashing to 0.96
  - the state change starts on the click frame
- **Motion blur on.** The container and cursor moves are fast enough to smear.
- **Soft, believable depth.** The ground is #ebece7 with a faint radial vignette. Surfaces carry a large, soft, low-opacity shadow (`0 24px 60px rgba(0,0,0,.18)`) that grows with the surface's size.
- **Numbers roll, never jump.** Use per-digit odometer columns or `HFKit.counter`, with tabular numbers. Charts redraw by morphing the path (MorphSVG) rather than replacing it.
- **Type is product UI.** "Inter" or "Inter Tight" 500–600 for labels, mono for timestamps, 15–18px equivalents scaled to the frame.
- **Perfect loop.** The last state and its exact position, size and cursor location equal frame 0. Build the timeline so that `t = duration` renders the same frame as `t = 0`.

## Building one

1. List 8–12 states that tell a story (the product's flow, not random widgets). Give each a size `{w, h, r, bg}`.
2. One container element, absolutely centred with inset and margin auto (never translate(-50%)). For each state: tween `width`, `height` and `borderRadius` with power3.inOut over 0.4–0.5s. Layout tweens are fine on a box, never on text.
3. Each state's contents is a child layer with its own fade/scale in and out, timed in the middle of the morph.
4. The cursor is an SVG arrow on top. Plan its path through each target with MotionPath, and add a click helper (recipe §13).
5. Ground: a light warm grey with vignette. Or invert: a black ground with white surfaces.
6. Render 1:1 or 4:5 for social, `motion_blur: true`, 12–16s. Check the loop in QA: frame 0 and the last frame side by side.

## Variants

- **Feature walkthrough.** The same grammar with the user's real UI states. Use their brand colour for the container and the screenshots' layout as the sizes.
- **Dark mode.** Ground #0f0f11, surfaces #1b1b1f, white text, one accent.
- **Overlay.** `transparent: true`, the container only, laid over a screen recording.
