# bench — Specs
> Experimental arms, CLI providers, and honesty notes for the WITH/WITHOUT spatial placement pilot.

Split from [`CONTEXT.md`](CONTEXT.md) on 2026-12-07 to keep `CONTEXT.md` under `CONTEXT_HEAD_BLOCK`.

## Experimental arms

The pilot holds output format constant (JSON pose per object) and toggles the checker feedback loop (`WITH − blind` isolates verifiable feedback; `blind − WITHOUT` isolates retries alone; the checker scores all arms):

| Arm | What the model gets | Isolates |
|---|---|---|
| **SVG** | one shot of raw SVG (2D suites only), parsed back and anchor-aligned (`scoring.align_to_anchors`) | raw target format baseline, no DSL |
| **WITHOUT** | one shot, no feedback | baseline spatial capability (JSON poses) |
| **blind** | *k* attempts retried with "try again" and no detail | value of extra tries alone (control) |
| **WITH** | *k* attempts, each carrying checker per-claim verdicts | value of **verifiable feedback** |

Retries are single-turn (`arms._next_prompt`).

## Providers & run commands

```bash
python -m bench.run --model claude-cli:haiku --tasks tasks_2d.json --k 3
python -m bench.run --model opencode:nvidia/z-ai/glm-5.2 --tasks tasks_2d.json --k 3
GEMINI_API_KEY=... python -m bench.run --k 3
python -m bench.run --limit 2 --k 3
```

Providers: `claude-cli` (`claude -p`), `opencode` (`opencode run`, pinned to the `plan` agent via `cli_transport.OPENCODE_AGENT` — never `build`, which invokes Write/Bash mid-completion), `gemini` (HTTP). CLI transports run from a neutral cwd, ignore temperature, retry on transient failures (`CLI_RETRIES`), and write `results-<model>.json`.

## Honesty notes

- Generous tolerances (5 cm / 10° in 3D, 3 cm in 2D) measure getting relations right, not sub-mm precision.
- 2D suite is weighted toward dense L2/L3 scenes where baseline models fail so lift is observable.
- This is a pilot (8 hand-built tasks/suite, no glTF round-trip), not the full M2 benchmark.
