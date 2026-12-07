# texpace checker
> Deterministic verifier: it owns geometric truth so a model's eyes never assert geometry. Scores claims on definite scenes, O(n²).

Consumes JSON scene IR (`loader.py` → `scene.py` → `evaluate.py` → predicate families `rcc8`/`direction`/`metrics`/`allen` → `report.py`); every predicate compares against an explicit tolerance.

- **Surface:** `from checker import load_scene, check_scene` ([`__init__.py`](__init__.py)) · CLI: `python -m checker <scene.json>` (exit 0 iff all scored claims PASS) · Tests: `python -m pytest tests`.
- **Verdicts (`PASS`/`FAIL`/`ERROR`/`SKIPPED`), checkability filter, and known approximations:** [`SPECS.md`](SPECS.md) · [`../dsl/CHECKABILITY.md`](../dsl/CHECKABILITY.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `__init__.py` | — | **facade** — texpace checker facade: the only import surface. Load a scene, score its claims, read the report. |
| `SPECS.md` | — | Verdict semantics, checkability coverage, and geometric approximations for the deterministic spatial checker. |
| `__main__.py` | — | Module entrypoint so the checker runs as `python -m checker <scene.json>`. |
| `allen.py` | `relation`, `holds` | Allen's 13 interval relations, with an explicit epsilon. Used twice: over time (tau) and per axis (Rectangle Algebra). |
| `cli.py` | `main` | `python -m checker <scene.json>` -> the report, exit 0 iff every scored claim passes. |
| `direction.py` | `AnchorError`, `axis_for`, `holds` | DIR: projective direction under the three anchors (world / locale / group), decided by Rectangle Algebra on the anchor axis. |
| `evaluate.py` | `check_scene` | Claim evaluation: dispatch one claim to its predicate, with the quantifiers and the temporal wrapper around it. |
| `geometry.py` | `Aabb`, `box_region`, `sphere_region`, `point_region`, `interval_along` | Regions: the only geometric primitive the checker owns. Shape + pose -> an axis-aligned box, plus its support interval along any axis. |
| `loader.py` | `load_scene`, `scene_from` | JSON scene -> Scene IR. Declarations are mandatory: no frame, no units, no tolerance means no parse (SPEC §0). |
| `metrics.py` | `PredicateError`, `distance`, `distance_holds`, `compare`, `faces` | Numeric predicates: DIST (point-to-region), and the orientation family (faces / aligned / parallel / perpendicular). |
| `rcc8.py` | `relation`, `holds` | RCC-8 topology, evaluated numerically on definite scenes (regions, not constraint networks) -> O(1) per pair. |
| `report.py` | `Verdict`, `CheckReport`, `add`, `scored`, `failures` | The verdict record and the report. The checker's whole output surface: one line per claim, plus the scene's free DOFs. |
| `scene.py` | `SceneError`, `Keyframe`, `Entity`, `Viewpoint`, `Tolerance` | The scene IR the checker actually consumes: entities with pose (possibly keyframed), viewpoints, declarations, claims. |
| `types.py` | `TypeDef`, `TypeError_`, `Ontology`, `base_ontology`, `add` | The type ontology and the intrinsic-front flag: the one bit that gates locale-anchored direction (LEXICON §6, dsl/TYPES.md). |
| `units.py` | `UnitTypeError`, `UnitContext`, `kind_of`, `Quantity`, `parse` | Unit-tagged quantities: five unit kinds, canonicalization to metres/seconds, and the ordinal type error (C2, C3). |
| `vecmath.py` | `add`, `sub`, `scaled`, `dot`, `cross` | Vector and unit-quaternion math in the canonical frame (right-handed, +Z up, +Y forward, +X right). |
<!-- routing:end -->
