# adapters — Specs
> Recognized-viewer contract, SVG round-trip surface, and current 2D scope limitations.

## Role & Surface

- **Eyeball gate:** texpace owns geometric *truth* via the checker; an adapter turns a scene into something a **human can look at**. Renders are never scored.
- `render_document(document, title)` emits an SVG string with top-down footprints (`box` → `<rect>`, `sphere` → `<circle>`) and checker verdicts drawn on (red shape on violated claim + side panel listing PASS/FAIL). `render_pair(...)` renders two scenes side by side (e.g., raw vs checker-verified).
- CLI: `python -m adapters <scene.json>` prints the SVG to stdout.

## Files

- `svg.py` — scene → SVG: 2D projection, footprints, verdict colouring + panel; invertible (`id` per shape + `data-*` frame metadata).
- `svg_parse.py` — `parse_poses(text)` tolerates prose/fences and returns `{name: {position, orientation}}` for every `<rect>`/`<circle>` carrying an `id` under the metre contract (1 unit = 1 m, y flipped), enabling [`../bench/`](../bench/CONTEXT.md) to score raw-SVG arms.
- `__main__.py` — CLI entrypoint (`python -m adapters <scene.json>`).

## Honest Scope

- **2D top-down only** today: 3D scenes project to XY footprints; real 3D views (isometric / glTF) are later work.
- `parse_poses` recovers **positions, not sizes**: scoring takes extents from the task spec. Full SVG→scene round-trip recovering extents (cross-format consistency test) is still owed.
