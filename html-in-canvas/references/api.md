# HTML-in-Canvas API Reference

Sources: Chrome for Developers — HTML-in-Canvas concepts / 2D / WebGL guides; WICG html-in-canvas explainer. Verify against the live docs before shipping: API changed during origin-trial (drawable settings, drawing-call return values).

## 1. Markup

### Canvas opt-in

```html
<canvas id="main" width="600" height="400" content="drawable" layoutsubtree aria-label="Article">
  ... DOM ...
</canvas>
```

- `content="drawable"` — canvas lays out its descendant DOM as paint roots instead of treating children as hidden fallback content. Required for all contexts (2D, WebGL, WebGPU).
- `layoutsubtree` — the canvas's subtree participates in layout like normal DOM (used by long-page/fixed-canvas engines).

### Drawable elements

```html
<div id="card" drawable>
  <h2>Heading</h2>
  <p>Body text</p>
  <button id="cta" drawable>Action</button>  <!-- nested drawable -->
</div>
```

Each `drawable` = independent paint root + its subtree, **excluding** nested `drawable` descendants. Nested drawable = drawn separately, layerable/animatable independently, while semantic nesting is preserved.

| Element | Paint boundary |
|---|---|
| `#card` | background panel, heading, paragraph |
| `#cta` | button surface + text only (not in `#card` snapshot) |

## 2. The `paint` event

Browser dispatches `paint` (a `CanvasPaintEvent`) on the `<canvas>` whenever layout, text, or CSS styles change on any `drawable` descendant.

```js
canvas.addEventListener('paint', (event) => {
  for (const el of event.changedElements) {
    console.log(el.id, 'changed — repaint / re-upload texture');
  }
  ctx.reset();
  ctx.drawElementImage(card, 20, 20);
  ctx.drawElementImage(cta, 40, 90);
});
```

- `event.changedElements`: only elements whose rendering changed (style, layout, text edit, focus state) since last paint.
- Draw only after the browser has painted a snapshot. Initial paint: call `canvas.requestPaint()`.
- Animation: call `canvas.requestPaint()` inside your `requestAnimationFrame` loop (analogous to rAF) to force a paint next frame even when DOM is static.

## 3. 2D rendering — `drawElementImage`

On `CanvasRenderingContext2D`. Draws the last snapshot of the element's drawable subtree, starting at its border box, before CSS transforms.

```js
// (element, dx, dy, options?)
ctx.drawElementImage(el, 100, 150);
// scaled: (element, dx, dy, dWidth, dHeight, options?)
ctx.drawElementImage(el, 100, 150, 180, 60);
// cropped: (element, sx, sy, sWidth, sHeight, dx, dy, options?)
ctx.drawElementImage(el, 0, 0, 90, 30, 100, 150);
// cropped + scaled: 9-arg form
ctx.drawElementImage(el, 0, 0, 90, 30, 100, 150, 180, 60);
```

Options: `{ preserveElementGeometry: true }` — do not auto-update hit-test bounds (manual mode; see §5).

Throws if: element lacks `drawable`, no snapshot recorded yet, or element has another canvas ancestor.

## 4. WebGL / WebGPU rendering (current API, Chromium 157+)

- WebGL: copy element image into a texture — `texElementSubImage2D` (older origin-trial builds: `texElementImage2D`). Helper flow: `getElementImageSize()` → allocate texture → upload → draw textured quad/mesh in your shader.
- WebGPU: `drawElementImageToTexture` / `copyElementImageToTexture` on the queue.

`captureElementImage(el)` returns an `ElementImage` snapshot handle that can be transferred to a worker and drawn to an `OffscreenCanvas`.

## 5. Geometry synchronization

The browser needs the drawn location for hit-testing, `getBoundingClientRect()`, and accessibility bounds.

- **2D default:** automatic — `drawElementImage()` aligns DOM hit-test bounds, focus rings, and a11y bounds with drawn coordinates. No `style.transform` needed.
- **2D manual:** pass `{preserveElementGeometry:true}` to `drawElementImage`, then:

```js
const m = new DOMMatrix();
m.a = scaleX; m.e = x / scaleX; m.f = y / scaleY;
canvas.updateElementGeometry(el, { canvasTransform: m });
```

- **WebGL/WebGPU (required every frame):**

```js
canvas.updateElementGeometry(el, {
  canvasTransform: computeCanvasTransform(canvas, el, mvpMatrix),
  preserveHitTestOrder: true, // optional: background elements
});
```

### `computeCanvasTransform` recipe (WebGL)

```js
function computeCanvasTransform(canvas, element, mvp) {
  const width = element.offsetWidth, height = element.offsetHeight;
  // 1. Normalize: CSS px -> GL model space (unit square), flip Y
  const toGLModel = new DOMMatrix()
    .scale(1 / width, -1 / height, 1 / height)
    .translate(-width / 2, -height / 2);
  // 2. MVP (column-major array) -> DOMMatrix
  const mvpDOM = new DOMMatrix(Array.from(mvp));
  // 3. Clip space -> canvas CSS px viewport
  const clipToViewport = new DOMMatrix()
    .translate(canvas.clientWidth / 2, canvas.clientHeight / 2)
    .scale(canvas.clientWidth / 2, -canvas.clientHeight / 2, canvas.clientHeight / 2);
  // 4. Viewport * MVP * Normalization
  return clipToViewport.multiply(mvpDOM).multiply(toGLModel);
}
```

### Options

| Option | Effect |
|---|---|
| `preserveHitTestOrder:false` (default) | Each update moves element to top of hit-test stack (last drawn = topmost) |
| `preserveHitTestOrder:true` | Keeps current stack priority — for backgrounds drawn late |
| `canvas.clearElementGeometry(el)` | Un-draw: resets transform, removes from hit-testing, marks offscreen in a11y tree |

## 6. Feature detection (probe, both generations)

```js
function proto(name){ const c = window[name]; return (c && c.prototype) || null; }
function firstIn(protos, names){
  for (const p of protos){ if(!p) continue;
    for (const n of names){ if (typeof p[n] === 'function') return n; } }
  return null;
}
const support = {
  canvas2d: !!firstIn([proto('CanvasRenderingContext2D')], ['drawElementImage','drawElement']),
  webgl:    !!firstIn([proto('WebGL2RenderingContext'), proto('WebGLRenderingContext')], ['texElementSubImage2D','texElementImage2D']),
  webgpu:   !!firstIn([proto('GPUQueue')], ['drawElementImageToTexture','copyElementImageToTexture']),
};
const FALLBACK = !support.canvas2d && !support.webgl && !support.webgpu;
```

Never detect by UA string or version number alone.

## 7. Sizing the backing store

Canvas rendering is imperative (grid px); DOM layout is CSS px. Match backing store to device pixels:

```js
const observer = new ResizeObserver(([entry]) => {
  const dpc = entry.devicePixelContentBoxSize;
  canvas.width  = dpc ? dpc[0].inlineSize : Math.round(entry.contentRect.width * devicePixelRatio);
  canvas.height = dpc ? dpc[0].blockSize  : Math.round(entry.contentRect.height * devicePixelRatio);
  canvas.requestPaint();
});
const opts = 'devicePixelContentBoxSize' in ResizeObserverEntry.prototype
  ? { box: 'device-pixel-content-box' } : {};
observer.observe(canvas, opts);
```

## 8. Library support (as of Chrome 157 announcement)

PlayCanvas, Babylon.js, PixiJS, CanvasUI; Three.js integration experimental. Fallback renderers (not identical behavior): `html2canvas`, `dom-to-image`, manual HTML-over-canvas overlay (drifts on scroll/zoom/camera moves; cannot sit behind 3D objects).
