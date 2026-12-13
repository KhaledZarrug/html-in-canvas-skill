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

## License

MIT
