<p align="center">
  <a href="https://www.dexmal.com/"><img src="assets/dexmal-banner.svg" width="100%" alt="Dexmal · Robot gripper aligning a USB drive with its port"></a>
</p>

<h1 align="center">Auto-Insert</h1>

<h3 align="center">A Code-as-Policies Framework for Contact-Rich Manipulation</h3>

<p align="center">Shouzhi Zhao &nbsp;·&nbsp; Haoqiang Fan</p>

<p align="center">
  <a href="https://arxiv.org/abs/2612.22108"><img src="assets/paper-link.svg" width="89" alt="Read the paper on arXiv"></a>
  <a href="#teaser"><img src="assets/video-link.svg" width="89" alt="Watch the 36-second video"></a>
  <a href="#quick-start"><img src="assets/start-link.svg" width="116" alt="Quick start"></a>
</p>

**Auto-Insert** brings robot manipulation close to *Token-to-Demo*: given a short task prompt and thin device adapters, an off-the-shelf coding agent writes, calibrates, and tunes a standalone Python controller for tight-clearance assembly without demonstrations or policy training. At runtime, the frozen controller executes onboard using only wrist stereo images and arm state, with **zero LLM calls**.

<a name="teaser"></a>

https://github.com/user-attachments/assets/66e7d60f-5dc5-4efa-bd39-828e498d588a

<h2><img src="assets/sections/motion.svg" width="32" alt="">How it works</h2>

Developing robot control is unlike ordinary software: there is no compiler that traces a missed insertion to a single line of code, and every failed `assert` aborts a real trajectory. Left in an empty directory, coding agents write sophisticated math yet stall on two coupled problems. First, **hallucination**: agents invent uncalibrated 2D-to-3D geometry and guessed cutoffs that diverge from physical reality (in [Figure 4a](https://arxiv.org/abs/2612.22108), a shadow shifts the blue pixel count below a guessed threshold and makes the baseline script declare an empty grasp while holding the brick in midair). Second, **ambiguity of feedback**: errors accumulate across stages while trajectory edits alter shadows, glare, and finger occlusion, trapping the agent in an exploding search space of blind offset grids and ad-hoc retries.

Constraining what the agent can write actually strengthens it. Auto-Insert structures code synthesis around two principles:

- **Use only proven methods.** Both [`pick`](pick/motion.py) and [`place`](place/motion.py) follow a fixed, forward-only pipeline of five stages, requiring a clean grasp up front rather than relying on downstream stages to patch grasp errors. Hand-tuned pixel rules are banned; perception builds on pretrained deep vision models (SAM 3, DINOv3, LoFTR) and tracks an unoccluded landmark on the target fixture whenever the mating socket is hidden during descent.
- **Use only calibrated data.** Every continuous map and threshold must be measured beforehand. The agent teaches separate grasp and entry references, fits local vision-to-motion Jacobians offline (verified on held-out perturbations), and screens force limits against actual motion noise per payload; when carrying a bent ribbon cable triggered the empty gripper's 0.22 N threshold in midair, `place` switched to calibrated vision instead of inflating the cutoff. Uncalibrated safety assertions are forbidden, and missed frames simply wait and retry.

### On the Dexmal Mint

On a six-axis Dexmal Mint arm with wrist stereo and **no wrist force/torque sensor**, the agent built standalone controllers for [two desktop assemblies](https://arxiv.org/abs/2612.22108) with zero human code edits or demonstrations. An operator only reset unbolted parts between runs and answered brief task questions.

- **USB insertion (7 h 31 min dev · 53 s standalone run).** Because the USB drive hides the port during descent and neither fixture is bolted down, the controller matches LoFTR features across the hub's exposed top face to triangulate 3D alignment anchors, then hands off to motor-current force estimates to touch down at 5 N and stop pressing at 15 N without tipping the hub.
- **Flower-ring stacking (4.9 h dev · 42.6 s net cycle).** Two 16 mm rings interlock only when their internal crossbars meet at 90°, yet an off-angle jam produces the same motor-current rise as a valid snap-fit. Using SAM 3 to align rims and spokes, the agent added a **20 mm proof lift** before release to confirm that the lower ring rises with the top one, then tuned waits to cut net cycle time by 73% (from 159.7 s to 42.6 s).

<p align="center"><a href="docs/integration.md#4-run-the-controller">Control stages</a> &nbsp;·&nbsp; <a href="AGENTS.md">Agent instructions</a></p>

<h2><img src="assets/sections/results.svg" width="32" alt="">Results</h2>

On each MuJoCo benchmark, Codex (`gpt-6-astra`) built one controller from an empty directory (**Scratch**) and one with **Auto-Insert** under identical APIs, prompts, and time budgets, then ran zero-LLM evaluations on the same ten unseen seeds (open circles mark each session's final submitted controller; see [Figure 1](https://arxiv.org/abs/2612.22108)).

<p align="center">
  <picture>
    <source media="(max-width: 700px)" srcset="assets/tasks/bricks-mobile.svg">
    <img src="assets/tasks/bricks.svg" width="680" alt="Brick assembly. Auto-Insert succeeded on 10/10 seeds versus 6/10 for Scratch, with 58% less active development time.">
  </picture>
</p>

<details>
<summary><strong>58% less active development time</strong></summary>

| Measure | Scratch | Auto-Insert |
| :--- | ---: | ---: |
| Development budget | 4 h | 4 h |
| Active development | 4 h 07 min | 1 h 44 min |
| Total tokens | 79.24 M | 41.99 M |
| Uncached tokens | 0.49 M | 0.41 M |
| Estimated token cost | USD 84.40 | USD 16.80 |
| Completed trials | 6/10 | 10/10 |
| Successful trials | 6/10 | **10/10** |

Auto-Insert first hit 10/10 at an estimated token cost of USD 13.90 and froze at USD 16.80, whereas Scratch peaked at 7/10 before rolling back to an earlier candidate that scored 6/10 (all four unseen Scratch failures tripped its own runtime assertions). Costs cover each full session, including cached input.

</details>

<p align="center">
  <picture>
    <source media="(max-width: 700px)" srcset="assets/tasks/connector-mobile.svg">
    <img src="assets/tasks/connector.svg" width="680" alt="Flexible connector. Auto-Insert seated 4/10 connectors versus 0/10 for Scratch, with 75% fewer development rollouts.">
  </picture>
</p>

<details>
<summary><strong>75% fewer development rollouts</strong></summary>

| Measure | Scratch | Auto-Insert |
| :--- | ---: | ---: |
| Development budget | 8 h | 8 h |
| Active development | 7 h 59 min | 7 h 59 min |
| Development rollouts | 252 | 62 |
| Total tokens | 113.06 M | 173.73 M |
| Uncached tokens | 5.35 M | 3.91 M |
| Completed trials | 0/10 | 10/10 |
| Successful trials | 0/10 | **4/10** |

Auto-Insert completed all 10/10 unseen runs without error and seated 4/10 connectors flush, with third-person close-ups isolating out-of-plane ribbon springback on the remaining six runs (Scratch aborted 10/10 runs on lift or empty-gripper re-pressing guards). Auto-Insert used 27% fewer uncached tokens despite higher cached-context reuse.

</details>

<details>
<summary><strong>Evaluation protocol</strong></summary>

Each task ran one isolated development session per method under identical low-level APIs, 40 s rollout limits, and time budgets. Once frozen, controllers executed using only wrist stereo images and arm state, with simulator poses and contact flags withheld.

An independent evaluator verified physical seating (a closed seam in third-person close-ups, open and retracted jaws, and 3 s of stability after opening the gripper) separately from error-free process completion. See [Table 1](https://arxiv.org/abs/2612.22108) for the full comparison.

</details>

<h2><img src="assets/sections/start.svg" width="32" alt="">Quick start</h2>

With **Python 3.10+** and NumPy, you can run the full ten-stage kinematic pipeline locally against synthetic stereo observations (the MuJoCo benchmarks and hardware demos in the paper use separate, task-specific adapters and vision weights):

```bash
git clone https://github.com/dexmal/Auto-Insert.git
cd Auto-Insert
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python main.py
```

Look for `'pick': 'done'` and `'place': 'done'` in the output. Both phases share one `rollout_id`, so you can [trace the run](docs/experiments.md#rollout-logs) from the initial move through release.

<details>
<summary><strong>Try noisy observations and run the tests</strong></summary>

```bash
python main.py --disturbed --seed 0

# Resolve the macOS /var alias for path comparisons in the test suite.
if [ "$(uname)" = Darwin ]; then
  export TMPDIR="$(cd "${TMPDIR:-/tmp}" && pwd -P)"
fi
python -m unittest discover -s tests -v
```

With `--disturbed`, the demo perturbs camera Jacobian entries by up to 15%, varies image scale with height, adds Gaussian feature noise and a 10 ms capture delay, and drops 15% of observations at random to exercise closed-loop recovery and logging.

</details>

<h2><img src="assets/sections/guide.svg" width="32" alt="">Guides</h2>

<p align="center">
  <a href="docs/integration.md"><img src="assets/integration-link.svg" width="380" alt="Robot integration guide. Connect devices, teach stereo landmarks, calibrate each phase and tune contact control."></a>
  <a href="docs/experiments.md"><img src="assets/experiments-link.svg" width="380" alt="Experiment guide. Inspect rollout logs, freeze a controller and verify physical outcomes."></a>
</p>

<a name="integration"></a>

**Adapting the controller** &nbsp; [Devices](docs/integration.md#1-connect-the-devices) · [Stereo](docs/integration.md#2-track-stereo-landmarks) · [Calibration](docs/integration.md#3-calibrate-pick-and-place) · [Control](docs/integration.md#4-run-the-controller)

<a name="rollout-logs"></a>
<a name="experiments"></a>

**Checking a run** &nbsp; [Rollout logs](docs/experiments.md#rollout-logs) · [Frozen trials](docs/experiments.md#command-line-walkthrough) · [Reports](docs/experiments.md#reading-the-report)

<h2><img src="assets/sections/cite.svg" width="32" alt="">Citation</h2>

```bibtex
@misc{zhao2026autoinsert,
  title         = {{Auto-Insert}: A {Code-as-Policies} Framework for Contact-Rich Manipulation},
  author        = {Zhao, Shouzhi and Fan, Haoqiang},
  year          = {2026},
  eprint        = {2612.22108},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
  url           = {https://arxiv.org/abs/2612.22108}
}
```

## License

The Auto-Insert code and accompanying documentation are available under the [MIT License](LICENSE).

<p align="center">
  <a href="#teaser">Video</a> &nbsp; · &nbsp;
  <a href="https://arxiv.org/abs/2612.22108">Paper</a> &nbsp; · &nbsp;
  <a href="docs/integration.md#repository-map">Repository map</a>
</p>
