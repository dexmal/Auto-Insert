<p><a href="../README.md">Auto-Insert</a> &nbsp; / &nbsp; Guides &nbsp; / &nbsp; 01</p>

<h1><img src="../assets/sections/guide.svg" width="40" alt="">Robot integration</h1>

After running the [kinematic demo](../README.md#quick-start), bringing a physical robot or simulator cell online follows a fixed order: implement two thin device adapters, build stereo landmark detectors on pretrained vision models, calibrate `pick` and `place` offline around taught references, and tune each phase's five forward-only stages before chaining them together.

![Five actions in each phase, from initial alignment to release](../assets/template.svg)

<p align="center">
  <a href="#1-connect-the-devices">Devices</a> &ensp;·&ensp;
  <a href="#2-track-stereo-landmarks">Stereo</a> &ensp;·&ensp;
  <a href="#3-calibrate-pick-and-place">Calibration</a> &ensp;·&ensp;
  <a href="#4-run-the-controller">Control</a> &ensp;·&ensp;
  <a href="#repository-map">Repository map</a>
</p>

## 1. Connect the devices

Start by defining the tool center point (TCP), nominal phase start poses, working range, and physical acceptance criteria for your task. All poses use [`Pose`](../pick/motion.py) in consistent base-frame coordinates (`+Z` pointing upward, positions in **millimeters**, and ZYX Euler angles in **radians**). Visual alignment acts on `[x, y, z, yaw]` at a nominal phase roll and pitch, while orientation adjustments in roll, pitch, or yaw remain available during `place.press()`.

| Adapter call | Contract |
| :--- | :--- |
| `robot.pose()` | Return the measured base-frame TCP `Pose`. |
| `robot.move(target, speed_mm_s, wait=True)` | Move to `target` at translational speed `speed_mm_s`; `wait=True` blocks until arrival, whereas `wait=False` updates the active target smoothly in flight and returns immediately. |
| `robot.gripper(closed)` | Synchronously close (`True`) or open (`False`) the gripper and return once complete. |
| `camera.capture()` | Return synchronized `(left_image, right_image)` arrays from the wrist stereo pair. |
| `robot.wrench()` | Required for force contact: return base-frame TCP `[Fx, Fy, Fz, Tx, Ty, Tz]` in N and N·m, with `+Fz` denoting upward reaction force from the environment on the tool. |

<details>
<summary><strong>Optional workspace bounds</strong></summary>

Both `PickMotion` and `PlaceMotion` accept `workspace_mm=((x_min, y_min, z_min), (x_max, y_max, z_max))` in base-frame millimeters (using `-np.inf` or `np.inf` for unconstrained sides). By default (`workspace_mm=None`), the template imposes no bounds of its own.

Set workspace bounds when the robot cell or task specifies physical limits such as tabletop clearance. Any target outside the declared box raises `pick.motion.WorkspaceLimit` before reaching the SDK; if a violation occurs during active force descent, the controller commands a blocking hold at the measured pose first.

</details>

## 2. Track stereo landmarks

From each synchronized stereo view, a task-specific `detect(image)` callable extracts named oriented landmarks `[u_px, v_px, theta_rad]` (pixel coordinates and a directed $2\pi$-periodic angle in radians, where identical keys in the left and right views denote the same physical structure):

```python
# Pick: resting part relative to the gripper
{"tool": [u_px, v_px, theta_rad], "object": [u_px, v_px, theta_rad]}

# Place: receiving socket (or visible fixture anchor) relative to the held part
{"object": [u_px, v_px, theta_rad], "socket": [u_px, v_px, theta_rad]}
```

Because the held part or gripper fingers usually hide the mating socket right before touch-down, `place` should track an unoccluded landmark fixed on the same rigid fixture (such as adjacent dual camera lenses on a phone housing or the exposed top face of a USB hub). Teaching the reference residual at the true insertion-entry pose absorbs that rigid spatial offset automatically without CAD models or hand-eye calibration, so the target image residual is nonzero in general:

```python
from pick.perception import PickPerception
from place.perception import PlacePerception

pick_perception = PickPerception(camera, detect_pick)
place_perception = PlacePerception(
    camera, detect_place, target_key="fixture_landmark"
)
```

Here `detect_place` returns `"object"` and `"fixture_landmark"`; keep that exact landmark definition unchanged between offline teaching and runtime execution.

<details>
<summary><strong>Detector selection, feature order, and missing frames</strong></summary>

Build core detectors on GPU-appropriate pretrained deep vision models (such as SAM 3, DINOv3, or LoFTR) that keep landmarks identifiable across lighting shifts, specular glare, viewpoint changes, and partial occlusion. Compare candidate models on representative stereo pairs and actual end-to-end latency on your target hardware, reserving OpenCV for camera geometry, preprocessing, and post-processing of model outputs; standalone color masks, Otsu thresholds, and contour heuristics do not satisfy the [execution contract](../AGENTS.md).

Both [`PickPerception`](../pick/perception.py) and [`PlacePerception`](../place/perception.py) stack **target minus tool** offsets in each eye (in `place`, the held part serves as the tool), wrapping angular differences to $[-\pi, \pi)$:

```text
[du_left, dv_left, dtheta_left, du_right, dv_right, dtheta_right]
```

Calibrated stereo pipelines may equivalently output metric 3D anchor residuals paired with a matching correction model, provided calibration and runtime share the same feature vector.

When a frame drops, blurs, or misses a landmark transiently, return `None` (or raise `pick.perception.ObservationUnavailable` on recoverable capture/inference timeouts) rather than inventing runtime `assert` or `raise` cutoffs. Visual loops hold pose, reset their consecutive-alignment counter, and acquire a fresh stereo pair, while genuine SDK or programming faults propagate immediately.

</details>

## 3. Calibrate pick and place

Calibrate each phase offline before running end-to-end trials. Position the open gripper at a known-working grasp alignment right before closing (for `pick`), and position the arm at the true insertion-entry pose while holding the actual part right before pressing (for `place`):

1. Record the taught pose `q_ref = robot.pose().q()` and stereo observation `f_ref = perception.observe()`.
2. Collect at least eight signed exploratory perturbations along `±x`, `±y`, `±z`, and `±yaw` around `q_ref`, plus additional poses across the approach and entry working range, recording `poses` and `features`.
3. Fit a scaled local Jacobian for each phase, verify full four-axis observability (`jacobian_rank() == 4`) and step direction/accuracy on held-out perturbations, and save both calibration files.

<details>
<summary><strong>Fit, validate, and save the two Jacobians</strong></summary>

Supply the four-element reference pose, six-element reference observation, `N × 4` absolute sample poses, and matching `N × 6` sample features for each phase:

```python
from pick.calibration import PickCalibration
from place.calibration import PlaceCalibration

pick_cal = PickCalibration.fit(
    pick_q_ref, pick_f_ref, pick_poses, pick_features
)
place_cal = PlaceCalibration.fit(
    place_q_ref, place_f_ref, place_poses, place_features
)
assert pick_cal.jacobian_rank() == 4
assert place_cal.jacobian_rank() == 4

# Verify correction sign and magnitude against known held-out displacements.
print(pick_cal.correction(pick_held_out_features))
print(place_cal.correction(place_held_out_features))

pick_cal_path = pick_cal.save()
place_cal_path = place_cal.save()
```

Diagonal scaling brings pixels, millimeters, and radians onto comparable numerical scales before fitting $\Delta f \approx J\Delta q$ (optionally regularized toward a finite-difference geometric prior from `from_projection(q_ref, project)` via `prior` and `prior_weight`; when part geometry is known, an offline-fitted stereo silhouette or projection model can also implement the same four-axis correction interface). At runtime, `correction(features)` returns `[dx_mm, dy_mm, dz_mm, dyaw_rad]` toward $(q_\star, f_\star)$.

Saved JSON files under `pick/data/calibrations/` and `place/data/calibrations/` persist the taught reference, raw perturbation samples, normalization scales, optional prior, fitted Jacobian, normalized training RMSE (`fit_rmse`), and numerical rank (`jacobian_rank`).

</details>

## 4. Run the controller

Load both saved calibrations, set `pick_begin` and `place_begin` to your nominal phase start `Pose` values, and execute the full ten-stage sequence through [`main.run()`](../main.py) (which defaults to vision-mode contact unless force mode has been validated for that phase):

```python
from main import run
from pick.calibration import PickCalibration
from pick.motion import PickMotion
from place.calibration import PlaceCalibration
from place.motion import PlaceMotion

pick = PickMotion(
    robot, pick_perception, PickCalibration.load(pick_cal_path), pick_begin
)
place = PlaceMotion(
    robot, place_perception, PlaceCalibration.load(place_cal_path), place_begin
)
result = run(pick, place, label="task-name")
```

Both phases share the `rollout_id` in `result`, letting you [trace every observation, correction, and SDK call](experiments.md#rollout-logs) across the complete run.

<details>
<summary><strong>Stage defaults and completion criteria</strong></summary>

The values below are task-tunable defaults in [`pick/motion.py`](../pick/motion.py) and [`place/motion.py`](../place/motion.py); adjust clearances, speeds, damping gains, tolerances, and force cutoffs to match your hardware and part chamfers:

| Stage | Action and completion condition |
| :--- | :--- |
| `begin()` | Move to `begin_pose` at 20 mm/s, opening the gripper in `pick` and keeping it closed in `place`. |
| `approach()` | Transit safely to 25 mm above the predicted target and servo `(x, y, yaw)` at constant height until three consecutive valid frames stay within 0.3 mm planar and 0.01 rad yaw error. |
| `contact(mode="vision")` | Apply synchronous damped four-axis steps (`0.5 * error`) until three consecutive frames hold 0.3 mm planar, 0.25 mm vertical, and 0.01 rad yaw tolerances (checking feature-residual consistency on rank-deficient fits). |
| `contact(mode="force")` | Stream non-blocking lookahead targets 0.5 mm below measured `Z` at 1 mm/s while polling `robot.wrench()` every 20 ms; an asynchronous background thread updates `(x, y, yaw)` at most once per completed stereo pair without stalling descent, commanding an immediate hold when `Fz >= 5.0` N. |
| `close()` and `lift()` | Close the gripper synchronously, then lift 30 mm along `+Z`. |
| `press()` | Advance 3 mm along `-Z` in 0.25 mm steps at 1 mm/s, alternating `±0.04` rad yaw twists before restoring entry orientation (task subclasses may apply roll/pitch compliance, force stops, or an early `inserted()` check). |
| `release()` | Open the gripper and retreat 30 mm along `+Z`. |

</details>

<details>
<summary><strong>Choose and validate force feedback</strong></summary>

Screen `pick` (empty gripper) and `place` (held part) **separately** at actual stage poses, payloads, and motion speeds before enabling `mode="force"`. Measure stationary noise, drift, free-motion transients, and repeated contact/release response to confirm that contact stands clearly above free-air motion:

- **Wrist F/T sensor.** Zero and calibrate the sensor, then transform readings to the base-frame TCP.
- **Model-based joint torques.** Subtract modeled gravity, dynamics, friction, and bias from joint torques, then pass external torques (N·m) and the base-frame geometric TCP Jacobian $J \in \mathbb{R}^{6 \times n_j}$ (m/rad) to [`wrench_from_torques()`](../pick/motion.py), which solves the damped least-squares system

$$
(J J^\top + \lambda^2 I_6)\hat{w} = J\tau_{\mathrm{ext}}.
$$

- **Measured baseline.** Subtract free-motion baseline profiles recorded under matched tool, grip, payload, and posture conditions.

Enable force mode only in phases where contact is cleanly separable from free motion; if payload or cable motion transients overlap contact forces, keep that phase on calibrated vision rather than inflating the force cutoff. Remember that a jam can produce the same force rise as a valid snap-fit, so physical seating must be verified independently.

</details>

<details>
<summary><strong>Recovery, stopping, and error reporting</strong></summary>

| Condition | Required controller behavior |
| :--- | :--- |
| Missing observation during visual alignment | Hold pose, reset the consecutive-alignment count, and capture a fresh stereo pair without imposing an arbitrary retry cap. |
| Slow or missing vision during force contact | Continue descending and polling force along the last `(x, y, yaw)` setpoint; apply each completed frame once, stop immediately on the force threshold without waiting for vision, and discard late frames on exit. |
| Diagnostic post-move SDK residual | Log the residual and leave correction to the phase's feedback loop; add no extra arrival assertion. |
| Missed timing target or physical seating check | Record as an experiment outcome for the next iteration; wire in a runtime deadline only when required by the task or device contract. |
| Hardware fault, SDK fault, or user interrupt | Command a blocking hold if descending in force mode, preserve rollout logs, and propagate the exception immediately. |

Follow [`AGENTS.md`](../AGENTS.md) whenever subclassing or extending the template, and keep uncalibrated pixel, contour, distance, retry, and arrival assertions out of runtime paths.

</details>

## Repository map

| Path | Responsibility |
| :--- | :--- |
| [`main.py`](../main.py) | Connect devices, configure stage parameters, and sequence `pick` and `place` via `run()`. |
| [`pick/`](../pick/) · [`place/`](../place/) | Extract stereo landmarks in `perception.py`, fit and apply four-axis Jacobians in `calibration.py`, and execute five inline stage methods in `motion.py`. |
| [`rollout.py`](../rollout.py) | Wrap adapters transparently in `RolloutLog` to archive events, stereo frames, calibrations, and source snapshots. |
| [`experiments/`](../experiments/) | Snapshot iterations, run SHA-256 verified frozen trials, and record independent physical assessments. |
| [`tests/`](../tests/) | Verify the execution contract, visual retries, concurrent force descent, rollout logging, and frozen-trial workflows. |

<p align="center">
  <a href="../README.md">Project home</a> &nbsp; · &nbsp;
  <a href="integration.md">Robot integration</a> &nbsp; · &nbsp;
  <a href="experiments.md">Experiments</a> &nbsp; · &nbsp;
  <a href="https://arxiv.org/abs/2612.22108">Paper</a>
</p>
