---
name: html-in-canvas
description: Use when HTML must stay clickable in Canvas effects.
---

# HTML-in-Canvas

## Overview

Real DOM elements are laid out by the browser; the browser hands Canvas a live snapshot (`drawable` subtree). Canvas distorts the snapshot, but the DOM element underneath still receives selection, clicks, typing, focus, and accessibility events. **Rule: never redraw text with `fillText` when the text must be selectable, searchable, translatable, screen-reader readable, or indexed — mark it `drawable` instead.**

Triggers: "HTML-in-Canvas", `content="drawable"`, `drawElementImage`, `texElementSubImage2D`, `updateElementGeometry`, `requestPaint`. When NOT to use: purely decorative pixels with no text semantics (plain Canvas/WebGL), or Safari/Firefox-only audiences with no fallback budget.

## Support — probe, never sniff UA

| Runtime | Support |
|---|---|
| Chrome / Edge | 157+ (Nov 2026) |
| Claude desktop app | 5.11492+ |
| Safari / Firefox | not yet — ship fallback |

Detect by probing the API surface (both generations): `CanvasRenderingContext2D.prototype.drawElementImage` (current) or `texElementImage2D` on WebGL (pre-157 origin-trial builds / older Claude). See `references/api.md` §6 for probe code.

If unsupported: render the **same semantic HTML flat** (preferred), or poster/video. Never leave a blank canvas.

## Core Pattern

```html
<canvas id="c" width="600" height="400" content="drawable" layoutsubtree aria-label="Article">
  <section drawable id="card">
    <h2>Real headline</h2>
    <p>Real, selectable, indexable text.</p>
    <a href="/book">Book now</a>
    <button id="cta" drawable>Nested CTA — drawn independently</button>
  </section>
</canvas>
<script>
  const canvas = document.getElementById('c');
  const ctx = canvas.getContext('2d');
  const card = document.getElementById('card');
  const cta = document.getElementById('cta');
  canvas.onpaint = () => {
    ctx.reset();
    ctx.drawElementImage(card, 20, 20);
    ctx.drawElementImage(cta, 40, 90);
  };
  canvas.requestPaint();
</script>
```

Key mechanics:
- `content="drawable"` on `<canvas>` opts descendant DOM into layout-for-canvas instead of hidden fallback.
- `drawable` = independent paint root. Nested `drawable` is **excluded** from parent snapshot, drawn separately.
- `paint` event: `event.changedElements` = only what changed since last paint. Redraw/re-upload only those in 3D loops.
- `canvas.requestPaint()`: schedule one `paint` next frame even if DOM unchanged. Pair with `requestAnimationFrame` for animation.
- Sizing: `ResizeObserver` (`devicePixelContentBoxSize` if available, else `contentRect × devicePixelRatio`), then `requestPaint()`.

## Geometry Sync — the part everyone gets wrong

Browser must know where pixels are for hit-testing, `getBoundingClientRect()`, accessibility bounds.
- **2D:** `drawElementImage()` syncs automatically. `{preserveElementGeometry:true}` only when drawing same element multiple places.
- **WebGL/WebGPU:** shader may map texture anywhere. MUST call every frame:
  `canvas.updateElementGeometry(el, { canvasTransform })` — DOMMatrix: border-box CSS px → canvas CSS px, composed as `Viewport × MVP × Normalization`. See `references/api.md` §5.
- `preserveHitTestOrder:true` stops stealing top-of-stack click priority (backgrounds).
- `canvas.clearElementGeometry(el)` when no longer drawn (marks offscreen in a11y tree).
- **`unproject(screenPoint)`:** for displaced scenes (cloth, melt, pool, curl), invert mapping on CPU with the *same* deformation model used for drawing. One model, never two.

## Long-Page Architecture (proven pattern)

1. One fixed `<canvas content="drawable" layoutsubtree>` over viewport; each section is real `<section drawable>`, one viewport-high stage each.
2. Native scroll over tall spacer; stage position from scrollY.
3. Each scene draws its stage from live DOM texture with own WebGL shader.
4. Continuously `updateElementGeometry` so hover/click/caret/selection land on visible words.
5. Scenes register (`__X.scene({...})`): `draw`, `unproject`, resize/dispose. Engine stays scene-agnostic.
6. Perf: pixel budgets still vs moving (e.g. 4.6M / 3.3M), pause rAF when hidden, honor `prefers-reduced-motion`.

See `references/patterns.md` and `templates/`.

## Fallback (always ship one)

1. Flat HTML version — same sections, zero loss, best SEO/a11y. Probe to choose.
2. Poster + video loop with real text beneath/beside.
3. `html2canvas`/`dom-to-image` — last resort, loses interaction.

Gate demo script behind probe; unsupported browsers never see blank canvas.

## Accessibility & SEO Checklist

- [ ] DOM text real (searchable, translatable, copyable; copied text straight even when warped)
- [ ] Canvas `aria-label`; each `drawable` in a11y tree with synced geometry
- [ ] Canvas-drawn decoration has text alt/table — stays pixels otherwise
- [ ] Keyboard focus visible, DOM order despite visual reorder
- [ ] `prefers-reduced-motion`: no deformation, still readable
- [ ] Selection contrast survives effect; test forced-colors

## Common Mistakes

| Symptom | Cause | Fix |
|---|---|---|
| Blank canvas Chrome 157 | draw before first snapshot | `requestPaint()`; draw only in `onpaint` |
| Clicks on old position | stopped `updateElementGeometry` in 3D | call every frame per drawn element |
| Blurry text | backing store ≠ device px | ResizeObserver + devicePixelContentBoxSize |
| Nested button missing/doubled | excluded from parent snapshot | own `drawElementImage` call |
| Full repaint every frame | ignore `changedElements` | re-upload selectively |
| Safari/Firefox blank | no support, no fallback | probe + flat HTML |
| Selection misplaced | geometry ≠ pixels | fix geometry/unproject first |

## Verification

1. Chrome/Edge 157+ or Claude desktop: type, select warped text, click bent links, Tab focus.
2. Ctrl+F finds text; copy-paste clean straight.
3. A11y tree bounds match visuals.
4. Resize/scroll-fast/zoom: no drift pixels vs hit targets.
5. Firefox / feature disabled: fallback shows full content.
6. Reduced-motion emulation: static readable.

## References & Templates

- `references/api.md` — attributes, paint/requestPaint, 2D overloads, WebGL/WebGPU, geometry, captureElementImage, probe, sizing.
- `references/patterns.md` — scene recipes + engine.
- `templates/minimal-2d.html` — runnable 2D starter + fallback gate.
- `templates/webgl-quad.html` — WebGL quad + geometry sync.

## Portability

Plain Markdown + templates, no Hermes tooling. Copy folder to `~/.claude/skills/html-in-canvas/`, `~/.agents/skills/html-in-canvas/`, or repo `.claude/skills/` / `.agents/skills/`. Trigger words for other agents: HTML-in-Canvas, drawable, drawElementImage, texElementSubImage2D, updateElementGeometry, requestPaint.
