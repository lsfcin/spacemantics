# adapters
> Render a texpace scene to a viewable open format. SVG first — 2D, needs no engine, opens in any browser.
> spec: none
> goal: [spacemantics](../../../brain/goals/spacemantics.md)

Recognized-viewer half: `render_document` / `render_pair` emit top-down XY SVG footprints with checker verdicts drawn on (renders are never scored — human eyeball gate only).
`parse_poses` extracts `{name: {position, orientation}}` (1 unit = 1 m, y flipped) for [`../bench/`](../bench/CONTEXT.md) raw-SVG scoring; CLI, file roles, and 2D/extent limitations in [`SPECS.md`](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `__init__.py` | — | **facade** — adapters facade: render a texpace scene to a viewable open format, and parse one back for scoring. |
| `__main__.py` | `main` | CLI: `python -m adapters <scene.json>` -> an SVG (footprints + checker verdicts) on stdout. |
| `svg.py` | `render_document`, `render_pair` | texpace scene -> SVG. Top-down footprints (x,y) with the checker's verdicts drawn on: red = a claim this object breaks. |
| `svg_parse.py` | `parse_poses` | SVG -> poses: read per-object placements back out of an SVG so the checker can score raw-SVG output. |
<!-- routing:end -->
