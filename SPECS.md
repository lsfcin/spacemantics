# Spacemantics — Specs
> Thesis, scope, start-here links, and module map for texpace, checker, adapters, and benchmark.

## Thesis & Scope

- **Thesis:** LLMs fail spatial tasks because they lack the right *interface*, not the capability. Spacemantics supplies **texpace** (spatial+temporal DSL), a **checker** owning geometric truth (the model's eyes never assert geometry), and a **benchmark** measuring the lift across dimensions and models.
- **Scope:** Validate **content** — model files in open standards (SVG, PPTX, Tiled TMX, glTF, IFC, Lottie) — not rendering and not tool automation. Recognized viewers render for human inspection only and are never scored.
- **Checkability filter:** Capability lift comes from the checker, not the grammar surface; a concept that cannot be deterministically checked does not enter the kernel.

## Start Here

| Need | Go to |
|---|---|
| Understand the language | [`dsl/CONTEXT.md`](dsl/CONTEXT.md) (reading order in [`dsl/SPECS.md`](dsl/SPECS.md)) |
| Planned / in-flight work | [`ROADMAP.md`](ROADMAP.md) (M1 design · M2 benchmark · M3 transfer) |
| Benchmark design | [`tasks/CONTEXT.md`](tasks/CONTEXT.md) (13 families × 3 levels) |
| Foundations & research verdict | `academy/papers/spacemantics/outputs/texpace-foundations.md` |
| Human-facing hub | `brain/goals/spacemantics.md` |

## Module Map

| Module | State | Purpose |
|---|---|---|
| [`dsl/`](dsl/CONTEXT.md) | designed (M1) | texpace: inventory, conventions, spec, grammar, conformance |
| [`tasks/`](tasks/CONTEXT.md) | designed (M1) | benchmark taxonomy — 13 families × 3 levels, literature-anchored |
| [`checker/`](checker/CONTEXT.md) | active (M1) | deterministic verifier: RCC-8 topology · Rectangle-Algebra direction · Allen temporal · numeric distance/orientation; definite scenes, O(n²) |
| [`adapters/`](adapters/CONTEXT.md) | active (M2) | format emitters/parsers (SVG first; PPTX, TMX, glTF, IFC, Lottie planned); conformance + conventions |
| [`bench/`](bench/CONTEXT.md) | active (M2) | harness + provider-agnostic cross-model runner; conditions C0–C3 |
| `perception/` | investigate/prune (M2) | CV visuals→semantics bridge. `code/corpora` depth is **ordinal-only** — it can never satisfy a metric predicate |

Paper twin: `academy/papers/spacemantics/`. Coordinating goal: `brain/goals/spacemantics.md`.
