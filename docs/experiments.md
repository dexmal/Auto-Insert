<p><a href="../README.md">Auto-Insert</a> &nbsp; / &nbsp; Guides &nbsp; / &nbsp; 02</p>

<h1><img src="../assets/sections/results.svg" width="40" alt="">Rollouts and experiments</h1>

Multi-turn coding sessions need clean stage-level diagnostics inside each run and reproducible comparisons across controller revisions, without cluttering `motion.py` or adding extra runtime sensors. [`RolloutLog`](../rollout.py) traces every observation and command within a single execution, while the [`experiments/`](../experiments/) harness snapshots candidate revisions and separates OS process completion from physical seating.

![An iteration produces a frozen controller. Each trial produces an execution record and a separate physical assessment. Both feed the next iteration.](../assets/harness.svg)

<p align="center">
  <a href="#rollout-logs">Rollout logs</a> &ensp;·&ensp;
  <a href="#experiments">Experiments</a> &ensp;·&ensp;
  <a href="#command-line-walkthrough">CLI walkthrough</a> &ensp;·&ensp;
  <a href="#reading-the-report">Reports</a>
</p>

## Rollout logs

Every call to `main.run()` assigns one shared `rollout_id` across `pick` and `place`. Start with `result.json` to see which stage completed or raised an error, then inspect `events.jsonl` to trace the exact stereo residuals, four-axis updates, wrenches, and SDK calls leading up to it:

```text
<phase>/data/
├── calibrations/<id>.json
└── rollouts/<rollout_id>/
    ├── result.json
    ├── events.jsonl
    ├── frames/000001.npz
    ├── calibration.json
    └── source/
```

Each rollout directory archives the active calibration and an exact snapshot of the phase modules, `main.py`, `rollout.py`, and `AGENTS.md`. Camera-backed runs also store compressed synchronized stereo pairs under `frames/` (the bundled kinematic demo synthesizes feature vectors directly, so its rollouts omit image files).

<details>
<summary><strong>Inspect a rollout in Python</strong></summary>

Pass `result` from [the controller example](integration.md#4-run-the-controller) (or substitute the `rollout_id` string printed by `main.py`), and switch `"pick"` to `"place"` to inspect insertion stages:

```python
import json
from pathlib import Path
import numpy as np

run_dir = Path("pick/data/rollouts") / result["rollout_id"]
print(json.loads((run_dir / "result.json").read_text()))
with (run_dir / "events.jsonl").open() as stream:
    for line in stream:
        event = json.loads(line)
        print(event["sequence"], event["stage"], event["event"])

frame = run_dir / "frames" / "000001.npz"
if frame.exists():
    with np.load(frame) as pair:
        print(pair["left"].shape, pair["right"].shape)
```

</details>

<details>
<summary><strong>Record a single stage during tuning</strong></summary>

Because `pick` and `place` stages are self-contained, you can log and tune an individual stage (such as force-mode touch-down after screening free-motion noise) without running the full pipeline:

```python
from rollout import RolloutLog

with RolloutLog(pick, "pick", label="contact-tuning") as log:
    with log.stage("contact"):
        pick.contact(mode="force")
```

`RolloutLog` wraps the robot, camera, perception, and calibration objects in lightweight recording proxies that forward custom adapter attributes without altering arguments, return values, or exceptions, restoring the original objects on exit. While a stage runs, a non-blocking `stage_diagnostic` heartbeat is written every 5 s (`diagnostic_interval_s=None` disables it) without interrupting motion.

</details>

## Experiments

At runtime, frozen candidates execute onboard using only wrist stereo images and arm state with **zero LLM calls**, avoiding the latency and synchronization failures of extra camera streams. At full insertion depth, however, gripper fingers often hide the mating seam from the wrist cameras and an off-angle jam can produce the same motor-current rise as a valid snap-fit, so a zero exit code never proves physical assembly. The harness therefore tracks development across three nested levels and records **execution status** (`running`, `completed`, `failed`, `interrupted`) independently of **physical outcome** (`success`, `failure`, `unknown`, `not_evaluated`), verified out-of-band from unoccluded third-person close-ups or active mechanical checks such as a 20 mm proof lift before opening the gripper:

| Level | Archived artifacts |
| :--- | :--- |
| Experiment | Task name, environment (`kinematic_demo`, `simulation`, or `hardware`), agent, model, and physical acceptance criteria |
| Iteration | Clean starting source tree, prompt, prior feedback, unified diff (`changes.diff`), SHA-256 manifest, and optional token/trace exports |
| Trial | Subprocess command, linked `pick`/`place` rollout IDs, OS execution status, and timestamped independent physical assessments with evidence |

## Command-line walkthrough

Run the commands below from the repository root inside your activated virtual environment. This walkthrough exercises the full freeze-and-evaluate lifecycle on the synthetic demo while leaving physical seating marked `unknown`:

**1. Create the experiment.** For a simulation or hardware study, supply the actual task name, coding agent, model identifier, environment (`kinematic_demo`, `simulation`, or `hardware`), and physical acceptance criteria:

```bash
experiment_dir=$(python -m experiments.run create \
  --task demo-pick-place \
  --agent manual \
  --model none \
  --environment kinematic_demo \
  --criteria "Complete both phases and record both logs.")
```

**2. Open an iteration before editing code.** Recording the prompt, hypothesis, and any prior trial feedback (`--feedback`) snapshots the clean starting tree before changes begin:

```bash
echo "Run the bundled demo unchanged." > "$experiment_dir/prompt.md"
iteration_dir=$(python -m experiments.run start "$experiment_dir" \
  --prompt "$experiment_dir/prompt.md" \
  --hypothesis "The demo writes paired phase logs.")
```

**3. Freeze the candidate after editing.** Freezing writes the agent response, unified diff (`changes.diff`), and `source_sha256.json` manifest (pass `--usage` and `--trace` when exporting agent token accounting and session logs):

```bash
echo "Used the bundled controller." > "$experiment_dir/response.md"
python -m experiments.run finish "$iteration_dir" \
  --response "$experiment_dir/response.md"
```

**4. Launch a hash-verified trial.** The runner verifies every file in the frozen snapshot against `source_sha256.json` before spawning an isolated subprocess, automatically linking both phase rollout folders via `CAP_ROLLOUT_ID` and `CAP_DATA_ROOT`:

```bash
trial_dir=$(python -m experiments.run trial "$iteration_dir" -- python main.py)
cat "$trial_dir/execution.json"
```

**5. Record an independent physical assessment and build the summary report.** On a real or simulated cell, record `success` or `failure` from third-person close-ups or mechanical checks, attaching quantitative metrics via `--measurements` and inspection images via `--evidence`:

```bash
python -m experiments.evaluate "$trial_dir" \
  --outcome unknown \
  --evaluator human \
  --notes "Synthetic observations only; no physical seating measurement."

python -m experiments.report "$experiment_dir"
```

## Reading the report

[`experiments/report.py`](../experiments/report.py) aggregates the latest physical assessment per trial. It computes the empirical success rate $S/(S+F)$ over physically assessed runs (`success` and `failure`) alongside explicit counts of `unknown` and `not_evaluated` runs, keeping evaluation coverage $(S+F)/N$ transparent and leaving the success rate `null` until at least one trial has been physically assessed.

<p align="center">
  <a href="../README.md">Project home</a> &nbsp; · &nbsp;
  <a href="integration.md">Robot integration</a> &nbsp; · &nbsp;
  <a href="experiments.md">Experiments</a> &nbsp; · &nbsp;
  <a href="https://arxiv.org/abs/2612.22108">Paper</a>
</p>
