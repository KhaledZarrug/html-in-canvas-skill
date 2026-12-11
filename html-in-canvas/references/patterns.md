# Scene Patterns & Long-Page Engine

Recipes distilled from the reference explainer (Felix Rieseberg's HTML-in-Canvas explainer artifact in Claude). Each scene: same discipline — draw from the live DOM texture, keep ONE deformation model shared between rendering and `unproject()`.

## Universal scene contract

```js
__X.scene({
  pin: 0.8,        // fraction of a page this stage stays pinned while scrolling
  pages: 1,        // scroll pages occupied
  bleed: 0,        // px the effect may spill into the next scene
  draw(g, state) { /* render stage from DOM texture */ },
  unproject(x, y) { /* screen px -> element-local px, or null */ },
  onResize(w, h) {},
  dispose() {},
});
```

Engine responsibilities (scene-agnostic):
- One fixed `<canvas content="drawable" layoutsubtree>` covering the viewport.
- Native scroll over a tall spacer; stage position derived from scrollY.
- Per frame: `requestPaint()` → draw visible scenes → `updateElementGeometry()` for every drawn drawable.
- Pointer pipeline: screen point → scene `unproject()` → canvas coordinate → browser hit-tests the real DOM element (selection, caret, links, focus).
- Perf: pixel budgets (still vs moving), pause on `document.hidden`, `prefers-reduced-motion` freezes deformation.

## Recipe 1 — Silk / cloth (displaced)

CPU position-based cloth sim (64x40 cells) → cubic B-spline smooth to 128x80 → fine mesh is BOTH drawn and searched by `unproject()`.
- Draw mesh into own target with silk shader (DOM texture = print on cloth).
- Draw flat-white copy into small target → blur → wall shadow.
- Final pass: wall/card/rod, then cloth on top.
- Gust interaction: wind force on sim points near pointer.

## Recipe 2 — Melt (SDF drip)

- Coverage text → signed distance to glyph outlines (once per layout).
- Per pose (scroll-driven eased input): sag downward + drip tongues growing from real glyph bottoms.
- Film thickness via screened Poisson solve; light = studio reflection + thin-film glow + colored wall shadow.
- Selection stays on real letters: `unproject` inverts sag approximately; copied text comes out straight (DOM is untouched).

## Recipe 3 — Pool / water (refractive)

- Damped wave equation on coarse grid @120Hz → slopes (analytic swell + ripples) → B-spline smooth.
- Caustics: sunlight sheet refracted to floor, brightness = area ratio.
- Screen pass: mosaic floor + letters seen through refraction.
- `unproject` repeats refraction on CPU (same wave table + local height-field window around pointer).
- Typing: real `<input>`/contenteditable — each keystroke injects a ripple at caret position.

## Recipe 4 — Lit room (non-displaced, no unproject)

Each letter = hole in a plaster plate; lamp behind. One emission map drives glow blur-pyramid, value slope, air shafts, floor light pools, floor mirror. Selection knocks a larger opening + colored glass. Text drawn exactly where DOM puts it → no unproject needed.

## Recipe 5 — Paper / letterpress (non-displaced)

DOM coverage → 3 blurs → height field → relief (slope/sun/occlusion baked; tree light-map from sun POV). Per frame: full shader while changing, else relight of baked buffers. Language/size controls are real DOM — paper follows because snapshot updates.

## Recipe 6 — Title screen / paint (non-displaced)

Prime canvas once into color + thickness textures via hundreds of brush strokes following letterforms. Per frame only re-light with raking lamp. Selection = wet orange stroke + letters repainted dark on top (second texture pair regenerated on selection change).

## Recipe 7 — Stamp gallery (developable curl)

Static ground/sheet/holes baked once per size into one texture. Lifted stamp curls from far corner: profile along diagonal integrated on CPU into arc-length table; same table draws, shades, shadows, and `unproject`s.

## Recipe 8 — "How it works" studio (flat vs bent, same paragraph twice)

Same paragraph taped flat on board (only scaled/shifted on screen) + photographic print standing on edge, bending. Print = vertical ruled surface over ground-plane curve (arc-length polyline → bent without stretching). Pointer ray maps back segment-by-segment exactly. Scroll walks 4 steps: layout boxes → camera pulls back → print bends → cord ties point-on-print to same point-on-board.

## Choosing displaced vs non-displaced

- If pixels move away from DOM layout (cloth, melt, water, curl, 3D): implement `unproject` with shared model. Budget extra QA.
- If effect only shades/colorizes where DOM already is (lit room, paper, paint): no unproject — geometry sync via `updateElementGeometry` suffices. Prefer this when possible.

## The 15 reference demos (names for inspiration)

Hotel Hypertext, Time Machine, Lit Room, Ink, Jelly, Sheet City, Event Horizon, Shatter, Cube, Liquid Glass, Paper Desk, Knitted Page, Exploded View, Swarm, Droste.

Prompt pattern for Claude:
> Make an artifact that uses HTML-in-Canvas. Put the following design on a sheet that flows in the wind: [idea]
