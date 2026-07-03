# Gold Terrain 3D — Subsurface Intelligence animation

Interactive 3D "digital twin" of a layered gold-exploration terrain block for
the Atlas website. Self-contained WebGL — no dependencies, no build step.
Drag to rotate; auto-rotates when idle; respects `prefers-reduced-motion`.

## Live

- **`/hybrid/` — digital twin (use this one):** realistic terrain digitizes
  into a glowing holographic point cloud as an AI scan plane sweeps across it.
- `/` — realistic version (earthy strata, gold veins)
- `/scan/` — full holographic scan version

Served by GitHub Pages via the workflow in `.github/workflows/pages.yml`.

## Embedding in Framer

Add an **Embed** component, set it to **URL**, and paste the `/hybrid/` Pages
URL. The scene fills and fits whatever frame it's given.

Options via query string: `?hud=1` (corner readouts), `?labels=1` (layer
callouts + target cards), `?transparent=0` (built-in dark background instead
of transparent), `?speed=1.5` (animation speed).

## Tuning

- Layer colors/thickness: the `SLABS` array in each file.
- Gold anomaly positions: the `ANOMALIES` array.
- HUD/callout copy: the markup at the top of each file.

<!-- deploy retrigger -->
