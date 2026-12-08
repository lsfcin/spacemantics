# texpace DSL — Specs
> Reading order, quick-lookup map, dual-surface AST contract, and foundations grounding.

## Reading Order

1. [`EXAMPLES.md`](EXAMPLES.md) — **Start here.** Six worked examples, kernel-only → fully extended.
2. [`LEXICON.md`](LEXICON.md) — Closed controlled-English lexicon: every legal phrasing → predicate.
3. [`SPEC.md`](SPEC.md) — Language contract: two surfaces, one AST; kernel · modules · profiles · adapters.
4. [`INVENTORY.md`](INVENTORY.md) — `core` / `module` concepts and the predicate checking each.
5. [`INVENTORY-ADVISORY.md`](INVENTORY-ADVISORY.md) — Rejected concepts (physics, rigging, appearance, aesthetics) and why.
6. [`CONFLICTS.md`](CONFLICTS.md) — Six convention conflicts (frames, units, time, rotation, repetition, depth) and canonical choices.
7. [`GRAMMAR-PROSE.ebnf`](GRAMMAR-PROSE.ebnf) · [`GRAMMAR-JSON.md`](GRAMMAR-JSON.md) — Formal syntax for both surfaces.
8. [`CONFORMANCE.md`](CONFORMANCE.md) — Adapter contract, conformance levels, acceptance test, per-format capability matrix.

## Quick Lookup

- *What does it look like?* → [`EXAMPLES.md`](EXAMPLES.md)
- *What may I write?* → [`LEXICON.md`](LEXICON.md) (closed; anything else is a parse error)
- *Why is it shaped this way?* → [`CONFLICTS.md`](CONFLICTS.md) (reconciliation is the contribution)
- *Can texpace express X?* → [`INVENTORY.md`](INVENTORY.md), then [`CONFORMANCE.md`](CONFORMANCE.md) §6

## Dual Surface & Grounding

- **Two surfaces, one AST:** controlled-English prose and JSON are bijective; the checker sees only the AST, so surface choice is an experimental variable, not a bet.
- **Grounding:** `academy/papers/spacemantics/outputs/texpace-foundations.md` (research verdict + v0 principles; M0.5 checkability insight).
