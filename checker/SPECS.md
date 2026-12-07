# texpace checker — Specs
> Verdict semantics, checkability coverage, and geometric approximations for the deterministic spatial checker.

Split from [`CONTEXT.md`](CONTEXT.md) on 2026-12-07 to keep `CONTEXT.md` under `CONTEXT_HEAD_BLOCK`.

## Non-PASS verdicts

- **FAIL** — well-formed and false (geometric disagreement against explicit tolerance).
- **ERROR** — not evaluable as written: ordinal quantity in a metric predicate (C2), projective term with no readable frame (SPEC §1.2), or duration on an ordinal timebase (C3). Never silently downgraded to FAIL.
- **SKIPPED** — DOF declared `free` (reported, never scored; LEXICON §1).

## Checkability & approximations

- Concept-by-concept filter (including the 4 demoted concepts): [`../dsl/CHECKABILITY.md`](../dsl/CHECKABILITY.md).
- **Regions are AABBs:** rotated boxes are bounded by the AABB of rotated half-extents (`geometry.box_region`); oriented-box overlap is future work.
- **`faces`/`DIST` use object centroids** (foundations §3): tall objects carry centroid height offset absorbed by angle tolerance.
- **Group orientation interpolation is nearest-keyframe** (positions lerp; orientation snaps at midpoint; slerp needed before scoring smooth rotation).
