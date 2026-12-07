# bench
> The WITH/WITHOUT pilot: does the checker-in-the-loop lift a model's spatial placement? Same tasks, same scorer, three arms.
> spec: none
> goal: [spacemantics](../../../brain/goals/spacemantics.md)

Holds JSON pose output constant and toggles checker feedback (`SVG`, `WITHOUT`, `blind`, `WITH`), scoring all arms with the same geometric checker (`WITH − blind` = verifiable feedback lift; [CHECKABILITY.md](../dsl/CHECKABILITY.md)). Entrypoint: `python -m bench.run --model <provider:id> --tasks tasks_2d.json --k 3` (`opencode` stays pinned to the `plan` agent).

Arm definitions, CLI transport rules, and pilot honesty notes: [`SPECS.md`](SPECS.md).

<!-- routing:start -->
## Routing

| File | API | Description |
|------|-----|-------------|
| `__init__.py` | — | **facade** — bench facade: the pilot WITH/WITHOUT harness. Load tasks, run arms against a model, score via the checker. |
| `SPECS.md` | — | Experimental arms, CLI providers, and honesty notes for the WITH/WITHOUT spatial placement pilot. |
| `arms.py` | `ArmResult`, `run_without`, `run_without_svg`, `run_blind`, `run_with` | The three experimental arms: WITHOUT (one-shot), blind-retry (control), WITH (checker feedback loop). |
| `cli_transport.py` | `CliError`, `run_claude_cli`, `run_opencode` | Transports that shell out to local agent CLIs (claude -p, opencode run). Keeps model_client HTTP-only. |
| `model_client.py` | `Model`, `ModelError`, `complete`, `label` | Provider-agnostic text-completion client. Provider is data (a string), never baked into a file/verb name. |
| `prompts.py` | `build_task_prompt`, `build_svg_task_prompt`, `build_blind_retry`, `build_feedback`, `extract_poses` | The three message builders (task prompt, blind-retry nudge, checker feedback) and the pose extractor. |
| `report.py` | `main` | Aggregate results-<model>.json files into one cross-model table, with the honest lift (WITH - blind). |
| `results-claude-cli-haiku.json` | — | ← add first-line comment |
| `results-claude-cli-sonnet.json` | — | ← add first-line comment |
| `results.json` | — | ← add first-line comment |
| `run.py` | `main` | Pilot runner: run WITHOUT / blind / WITH across the task set, print the results table, write results.json. |
| `scoring.py` | `ScoreResult`, `build_document`, `align_to_anchors`, `score_poses`, `fraction` | Score a model's placement: build a texpace document from the task + the model's poses, then run the checker. |
| `tasks.json` | — | ← add first-line comment |
| `tasks_2d.json` | — | ← add first-line comment |
| `tasks_hard.json` | — | ← add first-line comment |
<!-- routing:end -->
