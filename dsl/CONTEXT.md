# texpace DSL
> The texpace language: concept inventory, conventions reconciliation, spec, grammar, adapter conformance
> spec: SPEC.md

**Governing principle:** capability lift comes from the **checker**, not the grammar surface — nothing enters the kernel without a checker predicate ([`INVENTORY.md`](INVENTORY.md)).
Two bijective surfaces (controlled-English prose and JSON) over one AST; the prose [`LEXICON.md`](LEXICON.md) is closed (anything outside is a parse error).
Reading order (1–8), quick-lookup index, and foundations link: [`SPECS.md`](SPECS.md) · [`SPEC.md`](SPEC.md).

<!-- routing:start -->
## Routing

| File | Description |
|------|-------------|
| `CHECKABILITY.md` | Every INVENTORY concept × {has a working predicate? which one?}. Concepts without one are demoted here, not in a claim table. |
| `CONFLICTS.md` | The six convention conflicts found across real backends, and texpace's canonical choice for each |
| `CONFORMANCE.md` | What an adapter must declare and support to carry canonical texpace scenes losslessly |
| `EXAMPLES.md` | Six examples, kernel-only → fully extended. Every line is a phrasing from the closed LEXICON v2. These are the parser's acceptance suite. |
| `GRAMMAR-JSON.md` | The JSON AST the checker actually consumes, bijective with GRAMMAR-PROSE.ebnf. This is the real schema — `examples/office.json` is a live instance. |
| `INVENTORY-ADVISORY.md` | Continuation of INVENTORY.md — the concepts the checkability filter did NOT admit to the kernel |
| `INVENTORY.md` | One row per spatial/temporal concept: source, dimensions, format support, checkability, and core|module|advisory|out verdict, governed by the checkability filter |
| `LEXICON.md` | The closed set of phrasings and what each one means. Anything not listed is a parse error, never a guess. |
| `SPEC.md` | texpace DSL |
| `TYPES.md` | The closed base-type lattice carrying the intrinsic-front flag that gates the `locale` anchor (LEXICON §6). |
<!-- routing:end -->
