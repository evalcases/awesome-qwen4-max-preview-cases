# Gummy Worms Physics Simulation

> ▶ **See it on EvalCases:** https://www.evalcases.com/cases/gummy-worms-physics

Soft-body gummy worms with real physics, reached by iterating from a first prompt that produced 'minecraft spaghetti'.

| | |
|---|---|
| Model | [Qwen 4 Max (Preview)](../README.md) |
| Category | [Simulations & effects](https://www.evalcases.com/categories/simulation) |
| Tags | Minecraft |
| Author | [@semichenkko](https://x.com/semichenkko) |
| Original post | 25k views · 146 likes · 4 reposts · 7 replies (as of 2026-12-07) |

## Prompt

```text
Build a single-file interactive 3D web toy (HTML + Three.js via CDN, no build step) called "Gummy Worms."

SCENE
- Full-viewport canvas with a soft warm beige/peach radial gradient background: lighter cream in the center, darker sand toward the edges. Subtle vignette.
- Top-left corner: the title "Gummy Worms." in an elegant italic serif (e.g. Instrument Serif or Playfair Display Italic), dark brown, with a tiny faint subtitle line under it.
- Camera slightly elevated (about 25–30°), looking at a loose pile of ~14 gummy worms lying on an invisible floor in the center of the screen.
- Soft studio lighting: warm key light, gentle fill, and soft contact shadows under the worms on the floor.

WORMS
- Each worm is a smooth, thick tube with rounded caps, about 8–10x longer than its width, built as a TubeGeometry along a chain of points that is updated every frame.
- Two-tone pastel gradients along the length, like real sour gummy worms: pink→white, blue→yellow, green→orange, yellow→green, red→cream.
- Sugar-coated look: matte, slightly translucent candy body (MeshPhysicalMaterial with transmission/sheen or subsurface-like softness), covered in fine sparkly sugar crystals (a noise-based bump map plus tiny glints). It should read as "sour sugar-dusted candy", not plastic.

PHYSICS
- Each worm is a soft-body rope: a Verlet chain of ~20 particles with distance constraints, slight bending stiffness so it curls naturally, gravity, and floor collision with friction.
- Worms collide with each other (sphere-sphere checks between particles), so they pile up, drape over one another, and settle realistically.
- Damping tuned so motion feels squishy and bouncy but settles within ~1–2 seconds.

INTERACTION
- Click/touch and drag any worm to pick it up by the exact point you grabbed. Show a small white dot with a subtle shadow at the grab point.
- While dragging, the worm hangs, swings and stretches elastically from that point (allow up to ~1.5x stretch, then it springs back).
- On release it falls, bounces softly, and settles into the pile, pushing other worms aside.
- The cursor turns into a grab hand on hover and a grabbing hand while dragging.
- Works on mouse and touch, at 60fps on a laptop.

POLISH
- Gentle idle micro-wiggle on resting worms so the scene feels alive.
- No UI besides the title. No visible debug helpers.
```

## Output

[![Gummy Worms Physics Simulation — watch on EvalCases](https://files.evalcases.com/cases/gummy-worms-physics/video-1-poster-322b5ac5e0e8.jpg)](https://www.evalcases.com/cases/gummy-worms-physics)

▶ [Watch the video on EvalCases](https://www.evalcases.com/cases/gummy-worms-physics)

**Note:** Via @semichenkko on X. Video shows the first-prompt result and the final iteration.

---
[Original post](https://x.com/semichenkko/status/2122726818335871041) by @semichenkko · added to EvalCases on 2026-11-17 · [View on evalcases.com](https://www.evalcases.com/cases/gummy-worms-physics)

_The prompt and output belong to the original author. Want it removed? [Open an issue](https://github.com/evalcases/awesome-qwen4-max-preview-cases/issues/new)._
