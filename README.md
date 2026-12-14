# HTML-in-Canvas Skill

A portable coding Agents skill for building pages where real HTML text, links, and forms stay selectable, clickable, and accessible while Canvas 2D / WebGL / WebGPU warps, melts, ripples, or places them on 3D shapes.

## What it covers

- `content="drawable"` + `drawable` attribute markup
- `paint` event with `changedElements` for selective redraw
- `drawElementImage()` (2D), `texElementSubImage2D` (WebGL), `drawElementImageToTexture` (WebGPU)
- `updateElementGeometry()` for hit-test / a11y sync
- Feature probing (never UA sniffing)
- Fallback strategy (flat HTML, poster+video)
- Accessibility & SEO checklist
- 8 scene recipes (silk, melt, pool, lit room, paper, paint, stamps, how-it-works)
- 2 runnable templates (2D starter, WebGL quad)

## Quick start

1. Copy the `html-in-canvas/` folder to your agent's skills directory:

```bash
# Claude Code
cp -r html-in-canvas ~/.claude/skills/

# Codex / Gemini CLI
cp -r html-in-canvas ~/.agents/skills/

# Hermes Agent (local)
cp -r html-in-canvas ~/.hermes/skills/creative/
```

2. Trigger with: `HTML-in-Canvas`, `drawable`, `drawElementImage`, `texElementSubImage2D`, `updateElementGeometry`, `requestPaint`

## Browser support

| Runtime | Support |
|---|---|
| Chrome / Edge | 157+ (Nov 2026) |
| Claude desktop app | 5.11492+ |
| Safari / Firefox | not yet — ship fallback |

# HTML5 Canvas & HTML-in-Canvas Features Help

## Overview
Here are 100+ HTML5 Canvas & HTML-in-Canvas features that make webpages feel interactive, modern, and memorable for visitors. Native `drawElementImage()` is supported in Chromium/Chrome (157+) with growing rollout, while standard HTML5 2D/WebGL Canvas works across all modern browsers. Always test fallbacks or feature flags for live DOM-in-canvas rendering.

## Compatibility Note
- **Native HTML-in-Canvas** (`drawElementImage()`): Supported in Chromium/Chrome (157+) with growing rollout
- **Standard HTML5 2D/WebGL Canvas**: Works across all modern browsers
- **Always test fallbacks** or feature flags for live DOM-in-canvas rendering

---

## 1. Live HTML-in-Canvas UI & Shaders (1–15)

| # | Feature | Description |
|---|---|---|
| 1 | Liquid Glass Refraction Cards | Render real HTML cards inside a WebGL canvas with mouse-driven glass distortion while keeping text and buttons clickable |
| 2 | CRT & Retro Monitor Filters | Apply scanlines, curvature, and phosphor glow over live DOM sections |
| 3 | Halftone & Newspaper Print Shader | Turn standard HTML layouts into halftone dot patterns on hover or scroll |
| 4 | ASCII Art Live Overlay | Convert live webpage regions into dynamic ASCII characters while preserving keyboard focus and tabbing |
| 5 | Chromatic Aberration on Scroll/Hover | Split RGB channels subtly on interactive DOM panels |
| 6 | Water Ripple & Pond Distortion | Make live forms or hero banners ripple like water when clicked or hovered |
| 7 | 3D Room & Monitor Surfaces | Map live HTML dashboards and posters onto 3D walls or screens in Three.js |
| 8 | Page-Curl & Book Flip | Turn two HTML pages into interactive 3D curling sheets with a mirrored back side |
| 9 | Pixel Disintegration & Reassembly | Break an HTML profile or product card into thousands of color-sampled particles on click |
| 10 | Morphing DOM Layout Transitions | Animate between two different HTML text layouts using pixel dissolves, waves, or pixel sorting |
| 11 | Live HTML-to-Video Recorder | Capture animated HTML/CSS scenes via canvas `captureStream()` and `MediaRecorder` for instant WebM exports |
| 12 | Rich Text Neon & Glow Canvas | Render contenteditable HTML text with multi-layer glows, outlines, and shadows beyond standard CSS |
| 13 | Draggable Multi-Element Canvas Board | Let users drag, reorder, and transform live HTML blocks on a canvas surface |
| 14 | OffscreenCanvas Worker Rendering | Send captured HTML element images to a Web Worker so heavy animations never block main-thread UI |
| 15 | Interactive Forms Inside Canvas | Keep inputs, checkboxes, sliders, and buttons working natively inside a custom-rendered canvas scene |

## 2. Interactive Backgrounds & Ambient Motion (16–32)

| # | Feature | Description |
|---|---|---|
| 16 | Constellation & Starfield Networks | Connect nearby particles with dynamic lines that react to cursor movement |
| 17 | Magnetic Particle Swarms | Guide hundreds of particles along invisible magnetic fields around the pointer |
| 18 | Soft Bokeh & Ambient Orbs | Slow-drifting blurred light circles for calm SaaS or editorial headers |
| 19 | Neon Hexagon & Circuit Grids | Glowing geometric paths that pulse across dark-mode landing pages |
| 20 | Flowing Ribbons & Silk Waves | Smooth, multi-colored curved bands sweeping across hero sections |
| 21 | Perlin / Simplex Noise Landscapes | Organic, ever-shifting procedural abstract backgrounds |
| 22 | Parallax City Skylines & Hills | Multi-layer depth scrolling tied to mouse position or page scroll |
| 23 | Dynamic Weather Overlays | Toggleable rain, snow, fog, or falling petals over page content |
| 24 | Night Sky Time-Lapse Stars | Rotating star trails and shooting stars for space or travel sites |
| 25 | Metaballs & Gooey Blobs | Merging fluid circles using compositing and blur filters |
| 26 | 8-Bit Color Cycling | Classic palette-shifting backgrounds for retro or gaming brands |
| 27 | Fibrous & Paper Grain Textures | Subtle procedural paper or linen grain to warm up flat digital surfaces |
| 28 | Breezy Procedural Trees | Swaying branches that respond to simulated wind gusts |
| 29 | Flocking Birds / Boids Simulation | Lifelike bird or fish schools steering smoothly around obstacles |
| 30 | Crowd & Pedestrian Flow | Top-down or isometric movement simulations for urban or event pages |
| 31 | Nightclub / Concert Liquid Lights | Pulsing, color-blending light beams for music or entertainment launches |
| 32 | Orbital Particle Trails | Glowing satellites orbiting focal points with fading motion trails |

## 3. Cursor, Click & Micro-Interactions (33–46)

| # | Feature | Description |
|---|---|---|
| 38 | Click-Triggered Fireworks | Celebratory bursts on form submit, purchase completion, or milestones |
| 39 | Confetti Cannons | Directional or full-screen confetti showers for sign-ups and achievements |
| 40 | Spark & Ember Trails | Tiny glowing sparks flying off fast cursor movements |
| 41 | Growing Mechanical Grass / Vines | Blades or stems that sprout and bend along the user's pointer path |
| 42 | Interactive Lightning Arcs | Jagged electric bolts jumping between click points or UI elements |
| 43 | Dynamic Long Shadows | Cast realistic directional shadows from UI shapes toward a moving light source |
| 44 | Spotlight & Flashlight Reveal | Dim a section and illuminate content under the user's cursor |
| 45 | Click Ripple & Shockwave Rings | Expanding waves on button clicks or map pins |
| 46 | Heart or Emoji Burst Particles | Playful reaction bursts on "Like" or "Favorite" actions |
| 47 | Brush-Stroke Paint Reveal | Let visitors "scratch" or paint away a cover layer to reveal a promo or image |
| 48 | Elastic Spring Physics | Snap cards, badges, or pointers back into place with realistic spring damping |
| 49 | Hover Magnifier Lens | Zoom into high-detail photography or blueprints inside a circular canvas lens |
| 50 | Direction-Aware Tilt & Glare | Shift highlights and perspective based on where the cursor enters a card |
| 51 | Ink Blot & Watercolor Spread | Organic ink expansion when switching tabs or themes |

## 4. Typography & Kinetic Text (47–58)

| # | Feature | Description |
|---|---|---|
| 53 | Particle-Formed Headlines | Build brand names or numbers out of interactive particles that scatter on hover |
| 54 | Draw-With-Words Brush | Let users paint across a canvas using words from a custom vocabulary list |
| 55 | Kinetic Wave & Elastic Text | Undulating letter baselines triggered by scroll speed or audio |
| 56 | Liquid & Melted Letterforms | Distort headlines with fluid displacement on mouseover |
| 57 | Typewriter with Cursor Spark | Enhanced typing animations with glowing caret particles |
| 58 | 3D Rotating Spiral Text/Lines | Perspective-projected spirals that spin with drag input |
| 59 | Glitch & Scanline Titles | Brief digital distortion bursts for tech or cyberpunk themes |
| 60 | Hand-Drawn Sketchy Borders | Render rough, hand-inked underlines and boxes around key copy |
| 61 | Countdown Flip & Particle Numbers | Animated launch timers with particle transitions between digits |
| 62 | Word Cloud Physics | Floating tags that bump into one another and highlight when clicked |
| 63 | Circular Badge & Seal Text | Curved text spinning gently around logos or stamps |
| 64 | Scramble-to-Reveal Headings | Characters cycle before locking into the final headline |

## 5. E-Commerce, Product & Media Tools (59–74)

| # | Feature | Description |
|---|---|---|
| 66 | 360-Degree Product Turntable | Scrub or drag to spin a product through sequential angles |
| 67 | Interactive Color & Finish Swapper | Preview colorways, fabrics, or finishes cleanly over product visuals |
| 68 | Before / After Image Slider | Drag a split line across photos for renovations, edits, or treatments |
| 69 | Custom Stamp & Watermark Composer | Let users place logos, text, or stickers onto an image and download it |
| 70 | Avatar & Profile Pic Cropper/Frame | Pan, zoom, and frame profile photos with live circular/square previews |
| 71 | Meme & Promo Card Generator | Combine templates, captions, and stickers with one-click export |
| 72 | Signature Pad | Smooth pressure-sensitive or velocity-smoothed signing for waivers, contracts, or guestbooks |
| 73 | Digital Whiteboard / Sketchpad | Quick brainstorming or feedback drawing area with undo/clear and color picker |
| 74 | Color Palette Extractor | Sample dominant colors from an uploaded image into clickable swatches |
| 75 | Image Filter & LUT Playground | Adjust brightness, contrast, vignette, or duotone live on canvas |
| 76 | Collage & Moodboard Maker | Arrange photos freely and export a single combined image |
| 77 | Interactive Floorplan / Seating Picker | Clickable or zoomable venue/room layouts with hover tooltips |
| 78 | Size & Fit Visual Comparator | Compare dimensions side-by-side (e.g., bags, screens, furniture) to scale |
| 79 | QR / Barcode Stylized Renderer | Custom-styled codes with embedded logos and smooth visual polish |
| 80 | Gift Card / Ticket Live Preview | Real-time tilt, shimmer, and text updates as the customer types a message |
| 81 | Audio Waveform & Equalizer Bars | Live frequency bars synced to podcasts, music previews, or voice notes |

## 6. Data Visualization, Dashboards & Maps (75–88)

| # | Feature | Description |
|---|---|---|
| 83 | High-Density Real-Time Line/Area Charts | Smoothly stream thousands of data points at 60fps without DOM lag |
| 84 | Animated Donut, Gauge & Progress Rings | Crisp anti-aliased metrics with smooth value interpolation |
| 85 | Heatmap & Density Grids | Visualize activity, traffic, or ratings across time or space |
| 86 | Node-Link & Org / Dependency Graphs | Interactive force or tree diagrams with pan, zoom, and click selection |
| 87 | Radar / Spider Comparison Charts | Compare plans, skills, or product specs across multiple axes |
| 88 | Sparklines Inside Tables | Tiny inline trend lines next to metrics or prices |
| 89 | Interactive Scatter & Bubble Plots | Zoomable data clusters with hover inspection |
| 90 | Voronoi / Territory Diagrams | Partition points into dynamic regions for coverage or market visuals |
| 91 | Isometric Diagrams & Dioramas | Clean 2.5D architectural or system views |
| 92 | Timeline Scrubber | Horizontal or vertical history scrubber with smooth momentum scrolling |
| 93 | Budget & Savings Simulator Graph | Real-time curve updates as sliders change monthly contribution or rate |
| 94 | Live Battery / Quota / Capacity Meter | Visual tank or bar that fills with animated liquid/wave motion |
| 95 | Network Latency / Routing Visualizer | Animated packets moving between nodes to show speed or architecture |
| 96 | Custom Minimap / Overview Bar | Show viewport position inside a large canvas or board |

## 7. Gamification, Quizzes & Engagement (89–100)

| # | Feature | Description |
|---|---|---|
| 98 | Spin-the-Wheel Promo / Prize Wheel | Physics-based wheel spin with pointer tick feedback for discounts or giveaways |
| 99 | Scratch-Off Coupon Card | Rub off a metallic or foil overlay to reveal a promo code |
| 100 | Mini-Games for Downtime / 404 Pages | Simple arcade, runner, or puzzle games that keep users on-site during outages or waits |
| 101 | Interactive Trivia & Reaction Tests | Aim trainers, reflex timers, or visual quizzes rendered on canvas |
| 102 | Drag-and-Drop Match / Puzzle | Snap pieces or cards into target zones with visual feedback |
| 103 | Maze or Pathfinding Playground | Let visitors draw walls and watch shortest-path algorithms animate |
| 104 | Physics Sandbox / Slingshot | Launch objects with gravity, bounce, and friction for educational or playful pages |
| 105 | Sound Synth / Toy Piano | Playable notes or drum pads with visual ripples on each hit |
| 106 | Easter Egg Konami / Secret Mode | Unlock a special canvas theme or mini-effect via a hidden sequence |
| 107 | Achievement & Progress Badges | Unlockable badges with celebratory canvas bursts as users explore |
| 108 | Interactive Onboarding Tour | Highlight target UI elements with a smooth cutout spotlight and arrow guide |
| 109 | Live Poll / Vote Visualizer | Watch votes animate into dynamic bars, bubbles, or colliding tokens in real time |

## How to Pick the Right Ones for Customers

| # | Guideline | Description |
|---|---|---|
| 111 | Keep it fast | Use `requestAnimationFrame`, cap particle counts on mobile, and pause off-screen canvases with `IntersectionObserver` |
| 112 | Respect motion preferences | Check `window.matchMedia('(prefers-reduced-motion: reduce)')` so visitors who prefer calm interfaces aren't overwhelmed |
| 113 | Give clear fallbacks | Ensure essential buttons, text, and navigation remain accessible and readable even if canvas effects are disabled or unsupported |

---

## Browser Support Summary

| Feature Type | Chrome/Edge | Safari | Firefox |
|---|---|---|---|
| `drawElementImage()` (HTML-in-Canvas) | 157+ (growing rollout) | Not yet | Not yet |
| Standard 2D Canvas | All modern browsers | Yes | Yes |
| WebGL | All modern browsers | Yes | Yes |
| WebGPU | Chrome 113+ | Partial | Experimental |

**Always provide fallbacks**: Essential buttons, text, and navigation must remain accessible and readable even if canvas effects are disabled or unsupported.



## License

MIT
