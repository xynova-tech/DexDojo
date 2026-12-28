[← DexDojo](../README.md) · [All task guides](../README.md#task-guides)

# Enveloping Grasp

**Task 1** · [▶ Demo](grasp.gif)

Enveloping Grasp measures grasp stability, contact area, and tactile coverage for hands with a palm and actuated finger chains. The simulation fixes the wrist and varies the diameter and starting position of a membrane-coated sphere.

[Quick Start](#readme-1-run) · [Results](#baseline) · [Task Description](#readme-1-score) · [Code Usage](#readme-1-code) · [References](#readme-1-refs)

[![Enveloping Grasp](https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Enveloping-Grasp/grasp.gif?v=20261225)](grasp.gif)

<a id="readme-1-run"></a>

## Quick Start

Run the commands from the root of the extracted `Grasp_Coverage` project. The simulation examples use Bash on Linux. To check historical scores only, use [offline recalculation](#offline).

<a id="offline"></a>

### Recalculate scores offline

```bash
python -B scripts/score_palm.py --inputs examples/score_inputs.csv --out ../score_check
```

Only the Python 3 standard library is required. On Windows, substitute `py -3` for `python` if needed. The script reads `score_status.csv` from the input directory and checks successful records by hand, diameter, and point. Recalculation runs without physics simulation.

**Output**　In `../score_check`, start with `hands.csv`. Use `diameters.csv` and `trials.csv` for details.

<a id="readme-1-section1"></a>

### Run Options

| Goal | Run | Requirements |
| --- | --- | --- |
| Check scores for 12 hands using the bundled data | [Offline recalculation](#offline) | Python standard library and the two bundled CSV files |
| Run a single grasp with one hand | [Single simulation](#single) | Isaac Lab environment and the bundled Arc Four model |
| Compare all 12 hands | [Full benchmark of 420 trials](#benchmark) | Isaac Lab, the companion asset package, and three sets of authorized inputs |
| Replay 60 selected cases | [Selected-point demo](#demo) | Same as above, plus RTX and FFmpeg for video |

Each hand completes **35 trials**. The 30 primary trials determine the official score. The 5 supplementary S65 trials are reported separately.

The [baseline results](#baseline) report coverage of hand–diameter combinations both with and without supplementary trials. The historical primary trials covered **52/60** combinations. Including supplementary trials brought coverage to **60/60**.

**Code Usage**　[Single grasp](#single) · [Batch evaluation](#benchmark) · [Output files](#readme-1-outputs)

<a id="baseline"></a>

## Results

Test scope
:   420 historical trials across 12 hands and five sphere diameters.

Key metrics
:   Six-point success rate, mean palm-normalized contact ratio C, and mean tactile coverage P.

How to compare
:   Compare composite scores for the seven hands with tactile layouts. Use mean C across all 12 hands.

### Primary and supplementary trials

The results below cover 420 historical simulations rescored under the 2.5.0 rules.

- **Default `auto` mode.** Of these trials, 405 used GMC-2.0 and 15 matched previously calibrated configurations. The tables report the entire automatic mode.
- **`uniform` comparison.** Run this separately to evaluate GMC-2.0 alone.

| Scope | Trials passed | Point pass rate | Combinations covered |
| --- | --- | --- | --- |
| Six primary points | 114 / 360 | 31.67% | 52 / 60 |
| Supplementary S65 | 35 / 60 | 58.33% | 35 / 60 |
| All points | 149 / 420 | 35.48% | 60 / 60 |

Only S65 covered the remaining 8 combinations. These were PSYONIC Ability Hand at 7 cm, Allegro Hand at 4 and 6 cm, BrainCo Revo 2 at 8 cm, and ORCA Hand and XHAND1 Pro-U each at 7 and 8 cm. Primary coverage was 86.67%.

Both rankings use only the six primary points. Mean C and P give equal weight to each successful primary trial for a hand, without multiplying by the success rate.

### Composite ranking for hands with tactile layouts (7 hands)

Hands are ranked by descending composite score across five diameters. The [scoring formula](#readme-1-formula) incorporates the primary success rate at each diameter.

| Rank | Hand | Primary trials passed | Diameters covered in primary trials | Mean C | Mean P | Composite score across five diameters |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Prima 1 | 18 / 30 | 5 / 5 | 11.4385% | 24.6523% | **10.0344** |
| 2 | Sharpa Wave | 14 / 30 | 5 / 5 | 9.1659% | 33.5140% | **8.8224** |
| 3 | Allegro Hand | 8 / 30 | 3 / 5 | 8.9589% | 46.0941% | **6.3501** |
| 4 | Shadow Dexterous Hand | 8 / 30 | 5 / 5 | 10.2572% | 31.6193% | **5.0139** |
| 5 | Flex 2 | 7 / 30 | 5 / 5 | 8.3081% | 26.3659% | **3.6239** |
| 6 | PSYONIC Ability Hand | 7 / 30 | 4 / 5 | 6.2423% | 16.5372% | **2.4174** |
| 7 | ORCA Hand | 4 / 30 | 3 / 5 | 11.9664% | 23.2989% | **2.1999** |

### Ranking by C for all 12 hands

Hands are ranked by descending mean palm-normalized contact fraction C for successful grasps, including hands without a tactile layout.

| Rank | Hand | Primary trials passed | Primary success rate | Diameters covered in primary trials | Mean C |
| --- | --- | --- | --- | --- | --- |
| 1 | Wuji Hand 2.2 | 9 / 30 | 30.00% | 5 / 5 | **15.1772%** |
| 2 | ORCA Hand | 4 / 30 | 13.33% | 3 / 5 | **11.9664%** |
| 3 | Prima 1 | 18 / 30 | 60.00% | 5 / 5 | **11.4385%** |
| 4 | Shadow Dexterous Hand | 8 / 30 | 26.67% | 5 / 5 | **10.2572%** |
| 5 | BrainCo Revo 2 | 8 / 30 | 26.67% | 4 / 5 | **9.1801%** |
| 6 | Sharpa Wave | 14 / 30 | 46.67% | 5 / 5 | **9.1659%** |
| 7 | Allegro Hand | 8 / 30 | 26.67% | 3 / 5 | **8.9589%** |
| 8 | Flex 2 | 7 / 30 | 23.33% | 5 / 5 | **8.3081%** |
| 9 | Unitree Dex5-1 | 19 / 30 | 63.33% | 5 / 5 | **8.0794%** |
| 10 | PSYONIC Ability Hand | 7 / 30 | 23.33% | 4 / 5 | **6.2423%** |
| 11 | XHAND1 Pro-U | 7 / 30 | 23.33% | 3 / 5 | **4.5221%** |
| 12 | Linker Hand L20 | 5 / 30 | 16.67% | 5 / 5 | **2.4985%** |

After [offline recalculation](#offline), check composite scores in `hands.csv`. In `trials.csv`, filter for primary trials (`主测`) and average the contact score (`计分接触项`) and geometric P (`几何P`) by hand to verify mean C and P in both rankings.

<a id="readme-1-score"></a>

## Task Description

### Pass criteria and scoring

#### Pass criteria for one trial

Each point gets one physics trial. All of the following conditions must hold.

| Criterion | Requirement |
| --- | --- |
| Time and stability | Complete the grasp and hold within 30 s of simulation time (at most 3,600 steps at 120 Hz, including 60 hold steps). Record continuously for 0.5 s (60 frames) after support removal. Maximum 3D displacement of the sphere center from its position at removal must be **strictly less than 5 mm**. |
| Force and contact safety | Peak fingertip normal force ≤ 5 N, membrane compression between 0 and 3 mm, and minimum separation between rigid geometries ≥ 0. |
| Joints and collisions | Respect joint position and velocity limits and pass self-collision and rigid-core safety checks. |
| Fingertip posture | From closure through the hold, no fingertip may retract radially by more than 6 mm relative to the sphere center at placement. Non-opposing fingers may rise at most 6 mm along the finger axis. Measure both changes from their respective prior minima. |

Physics failures and posture rejections both count as failures. Unscheduled and incomplete trials are reported separately. Displacement, peak force, and step counts support verification and troubleshooting. Once the criteria are met, these values do not change the score.

#### Contact metrics C and P for passing trials

During the hold, count only contacts with an absolute normal force **greater than 0.1 N**. Approximate contacts as spherical caps and merge overlapping patches on 32,768 approximately equal-area samples per frame. Count a cell once per frame. A cell in two frames contributes two cell-frames.

| Metric | Definition | Use |
| --- | --- | --- |
| Raw sphere coverage C3 | Total contact cell-frames over 60 frames ÷ (60 × 32,768) | `c` or `C` in `results.csv`, the mean fraction of the sphere covered |
| Contact score C | $`C=\min(1,4\pi r^2 C_3/A_{\rm palm})`$ | `c_score`, the mean contact area of the entire hand divided by the projected union area of the palm collision geometry in the neutral pose, capped per trial |
| Geometric tactile coverage P | Contact cell-frames within the corresponding link’s sensing region divided by all contact cell-frames in the same patch | `p`, with contacts on links without sensing regions included in the denominator |

Here $`r`$ is the outer radius. C and P are dimensionless fractions from 0 to 1. A successful trial earns a quality score of $`100(0.6C+0.4P)`$.

<a id="readme-1-formula"></a>

#### Official score across five diameters

For each diameter $`i`$, use only **C0, P1, P2, P3, P4, and P5**. Let $`R_i=n_i/6`$, where $`n_i`$ is the number of primary points that pass. Average the contact scores and geometric tactile coverage separately over successful points to obtain $`\overline C_i`$ and $`\overline P_i`$.

```math
S_{\mathrm{final}}=\frac{100}{5}\sum_{i=1}^{5}
R_i\left(0.6\overline C_i+0.4\overline P_i\right)
```

- **All trials fail at a diameter.** Leave the successful-trial means blank and count zero toward the total.
- **Example with partial success.** When 2 points pass with mean C of 0.30 and mean P of 0.50, the diameter score is 12.6667 and contributes 2.5333 points to the total.
- **Missing data.** A diameter needs all six primary trials for a score. All five diameters must be complete for a final score. If the hand has no tactile layout, retain its success rate and effective C and leave P and the composite score blank.
- **Score files.** In `hands.csv` and `all_points_five_sizes.csv`, effective C is the mean of $`R_i\overline C_i`$ over the five diameters. Effective P follows the same rule. Check the composite score with $`60\times\text{effective C}+40\times\text{effective P}`$. Both terms already include the success rate.
- **Combination coverage.** Count each hand–diameter pair once. A combination is covered if at least one of the six primary points passes. Report the union with S65 separately. S65 never changes the official score, whether it passes, fails, or is missing.

### Methods and Configuration

<a id="readme-1-section2"></a>

**What the benchmark measures**

An external support holds the sphere against the upright palm. The fingers close and make contact. Once the hand takes the load, the support is removed.

- **Grasp stability.** Check whether the hand holds the sphere against gravity across diameters and starting positions in the palm.
- **Contact area.** Measure how much of the sphere the palm and fingers cover during the hold, both as a fraction of the sphere’s surface and relative to the palm area.
- **Tactile coverage.** Calculate the fraction of each contact patch that falls within the sensing geometry of the corresponding finger segment or palm.

The benchmark covers enveloping grasps and short static holds. Hands without tactile layouts can still be evaluated for stability and contact area. The benchmark excludes tabletop pickup, arm approach, wrist compensation, active rolling, and recovery from disturbances.

<a id="readme-1-section4"></a>

**Grasp setup and starting points**

#### Setup, object, and motion

| Stage | Scene and constraints |
| --- | --- |
| Initialization | Fix the base and wrist with the palm normal perpendicular to gravity and the fingers pointing up. Check the fingers, joints, and sphere approach path in the model’s neutral pose. |
| Placement | Move the sphere along the selected ray to the palm and support it temporarily. The point defines the approach path. The center remains one radius from the palm. |
| Closure | Each finger advances from base to pad to tip according to contact and joint travel, building preload. The controller records a failure if the load-bearing conditions are unmet at timeout. |
| Hold | Remove the support and use the sphere center at that instant as the displacement reference. The sphere moves freely under gravity. Record contact and pose for 60 frames. |

The standard outer diameters are **4, 5, 6, 7, and 8 cm**. The equivalent membrane is 3 mm thick with stiffness 1,500 N/m and damping 40 N·s/m. The rigid core radius equals the outer radius minus membrane thickness. Density is 1,000 kg/m³, the friction coefficient is 0.5, and the coefficient of restitution is 0.05. Gravity acts along the world −Z axis at 9.81 m/s². Mass scales with volume as diameter changes.

#### Palm center and starting points

X points along the outward normal of the grasping surface, Z points up along the fingers, and Y is the cross product of Z and X. In the YZ projection, M is the mean position of the non-opposing finger bases and W is the midpoint of a stable cross section at the palm base. Their midpoint locates the palm center in the plane. The outermost intersection of a −X ray with the palm collision surface defines **C0**. Set $`L=\lVert M-W\rVert/2`$. Scale the other starting points by L relative to C0.

| Point | Y/L | Z/L | Location |
| --- | --- | --- | --- |
| C0 | 0 | 0 | Palm center |
| P1 | 0 | +0.35 | Toward the finger bases |
| P2 | +0.35 | 0 | Right |
| P3 | −0.35 | 0 | Left |
| P4 | 0 | −0.35 | Toward the palm base |
| P5 | +0.35 | +0.35 | Upper right, forming a square with C0, P1, and P2 |
| S65 | 0 | +0.65 | Separate supplementary point near the finger bases |

Check that each ray hits the actual surface. When adding a model, inspect the palm center, axes, and points in `calibration.html`. For cross-section extraction, see Model integration and calibration `docs/模型接入与标定.md`.

<a id="readme-1-section5"></a>

**Control inputs and observations**

The simulation and grasp controller update at **120 Hz**, with a step size of 1/120 s. The model defines the action space through `hand.yaml` and the URDF. The built-in controller calls the interface at each step. Use the CLI to select the hand, diameter, and starting point.

| Interface | Data and conventions |
| --- | --- |
| Joint observations | Read actual positions and velocities by joint name in rad and rad/s. The model specifies travel, velocity and torque limits, inertia, and transmission relationships. |
| Object and contact observations | Use sphere pose and velocity, link poses, contact points, normal forces, and geometric gaps. Positions are in m and forces in N. The logs use `xyzw` quaternion order. |
| Actions | The controller outputs position targets `q_cmd` (rad) and torque terms `tau` (N·m) by joint name. The independent action dimension varies with the number of actuated joints. Fixed axes are excluded and dependent axes follow mimic relationships. Arc Four has 4 finger chains with 3 revolute joints each, giving 12 joint position targets. |
| End-effectors | The controller computes targets from the sphere center and radius, finger reach, and joint limits. Posture checks track the tip frame when available and otherwise use the distal link origin. |
| Images and tactile sensing | Cameras support offline replay. The tactile layout determines geometric coverage. The controller uses simulation state and contact feedback. It does not read replay images, past successful trajectories, or final scores. |

**Control mode.** The default `auto` mode matches calibrated configurations by hand, model fingerprint, sphere diameter, and point. It falls back to the GMC-2.0 baseline if no match exists. The configuration affects initial opening, closure, preload, and support removal timing. All trials use the same final pass criteria. To evaluate only the frozen baseline, pass `--policy uniform` to `run` or `batch` and use a separate batch name.

<a id="readme-1-section7"></a>

**Configuration and assets**

| File or directory | Purpose |
| --- | --- |
| scene.yaml `grasp_coverage/runtime/config/scene.yaml` | Gravity, friction, sphere and membrane parameters, hold thresholds, and single-trial scoring weights |
| control.yaml `grasp_coverage/runtime/config/control.yaml` and protocol.yaml `grasp_coverage/runtime/config/protocol.yaml` | Controller tuning, time limits, sampling seeds, trials per cell, and hold frames |
| primary.py `grasp_coverage/reporting/primary.py` | Five official diameters, primary points, handling of supplementary and missing trials, and aggregation across diameters |
| policies.py `grasp_coverage/policies.py` and catalog.json `grasp_coverage/profiles/catalog.json` | Configuration matching in automatic mode and calibrated cases |
| Arc Four `examples/arc_four/hand.yaml` and Integration template `inputs/hands/hand.yaml` | URDF and tactile elements for the bundled four-finger model and an example description for a custom model |
| `score_status.csv` `examples/score_status.csv` and `score_inputs.csv` `examples/score_inputs.csv` | Outcomes for 420 trials and areas, cell-frame counts, and evidence hashes for 149 successful trials, for offline recalculation only |
| `Grasp_Coverage_Assets` 2.4 | Model descriptions, meshes, and tactile assets for 12 hands. `suite.json` defines the evaluation set. `physical.json` and `required.json` support input verification. |

**Asset preparation.** A standard batch requires separate inputs whose redistribution is restricted or unconfirmed. These include BrainCo’s `brainco-description`, Prima 1’s `surface_reference.json`, and the Sharpa Wave (W01) array directory. The asset package’s `README.md` lists sources and versions. The bundled example and offline recalculation require no external models.

**Randomization and repetition.** Standard trials fix sphere diameters, points, and physics parameters. Baseline workspace sampling uses a Sobol sequence with seed 281 and a Python hash seed of 0. Each cell has one trial and zero physics retries. Geometric replanning within a trial does not increase the sample size. The CLI has no separate `--seed` or `--steps` options.

<a id="readme-1-section9"></a>

**Design choices**

| Decision | Rationale and trade-offs |
| --- | --- |
| Fix the wrist and remove sphere support in PhysX | This excludes wrist assistance and reveals short-term slip under gravity. Results depend on collision geometry and contact parameters. |
| Fix five diameters and scale starting points by palm length | Every hand encounters the same objects, while placement scales with the palm. Larger spheres are heavier, and the space available for enclosure varies by hand. Results are reported separately by diameter. |
| Retain both raw C3 and palm-normalized C | The former measures the fraction of the sphere covered. C measures contact relative to palm size. Capping each trial prevents contact exceeding the palm area from increasing the score without limit. |
| Score six points and observe S65 separately | This keeps the primary denominator fixed and records performance near the finger bases. The success rate limits the score when only a few points perform well. |
| Fix the configuration and run each cell once | This prevents selecting the best of several attempts. To estimate repeatability, run separate batches and retain every result. |

<a id="readme-1-limits"></a>

### Known limitations

- **Version differences.** Compared with Sections 4.1–4.2 (pages 4–5) of the DexDojo Public Benchmark for Dexterous Hands v5.1, this implementation uses a rigid core with a compliant coating, a union of spherical caps, palm normalization, and six-point success-rate weighting. It excludes the endpoint diameter score.
- **Tactile qualification.** P uses sensing geometry and link mappings. Some layouts approximate boundaries with samples. Original collision geometry identifiers were not independently archived for every record. Sampling at ≥ 100 Hz and a range of ≥ 20 N have yet to be verified for each sensing element. A simulation rate of 120 Hz cannot establish these sensor specifications.
- **Contact model.** A compliant outer layer and a rigid core approximate contact without solving for actual membrane deformation. Passing does not require continuous simultaneous loading of every fingertip and finger pad.
- **Generalization and repeatability.** Some test cases were previously used for calibration. One trial per cell measures coverage of a fixed set of starting points. It cannot estimate success probabilities for random starts or repeated physical grasps. For a new model, check the palm, joint semantics, inertia, and tactile coordinates before independent evaluation.
- **Reproducibility.** The bundled counts suffice to recalculate scores. A full dynamics rerun requires the models, authorized inputs, and a supported simulation environment. Frame-by-frame agreement across drivers, solvers, and hardware remains unverified. Check decisions near thresholds carefully.

<a id="readme-1-code"></a>

## Code Usage

<a id="readme-1-setup"></a>

### Simulation and Batch Evaluation

#### Prepare the simulation environment

- **Tested environment.** Ubuntu 24.04.3, Python 3.12.13, Isaac Sim 6.1.0-rc.26, Isaac Lab 35.2.0, and isaaclab-physx 7.4.4.
- **Hardware.** The physics solver runs on the CPU. Kit, Warp, and RTX still require a compatible NVIDIA GPU.
- **Video encoding.** Use FFmpeg with libx264.

Obtain and activate the matching Isaac Lab environment. Check the license and launcher settings. See Environment and architecture `docs/环境与架构.md` for build numbers and installation steps.

```bash
export PYTHONDONTWRITEBYTECODE=1 PYTHONHASHSEED=0
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 MKL_NUM_THREADS=1
python -m pip install -r requirements.txt
python -B -m grasp_coverage doctor
python -B -m unittest discover -s tests -v
```

<a id="single"></a>

#### Test a single grasp with the bundled Arc Four model

```bash
hand=examples/arc_four/hand.yaml
work="$PWD/../my_first_run"
python -B -m grasp_coverage inspect --hand "$hand"
python -B -m grasp_coverage --root "$work" prepare --hand "$hand"
```

Open `calibration.html` in the `prepare` output directory. Check the palm center, finger direction, and points. In the same terminal, run a C0 grasp with a 6 cm sphere and verify the trial evidence.

```bash
python -B -m grasp_coverage --root "$work" run --hand "$hand" --batch first --diameter 6 --seat C0
python -B -m grasp_coverage --root "$work" verify --batch first
```

**Output**　Find the results in `../my_first_run/outputs/first/`. One trial checks the environment and model interface. Computing the composite score requires all five diameters.

<a id="benchmark"></a>

#### Run the full benchmark of 420 trials on 12 hands

Place `Grasp_Coverage_Assets` and the project under the same parent directory. Replace the three `/data/` paths with your authorized local inputs. Choose a target directory that does not yet exist.

If you already have a verified 2.4 asset directory, start with the second command.

```bash
python -B ../Grasp_Coverage_Assets/assemble.py --target ../local_assets \
  --brainco /data/brainco-description \
  --prima /data/surface_reference.json \
  --sharpa /data/W01
python -B ../local_assets/suite.py --release "$PWD" --root ../full_run --check
python -B scripts/run420.py --assets ../local_assets --root ../full_run --batch benchmark --workers 1
```

- Each hand runs six primary points and one S65 point at each of five diameters. The scheduler orders trials by point, diameter, then hand. It runs every point even after a success. Use `--workers 1` for serial execution.
- **Resume and render.** Append `--resume` to the original command after an interruption. Completed failures are retained. Append `--render` to generate videos for passing trials only. For a completed batch, use `--resume --render`.
- `run420.py` checks that all 420 trials are complete and that the union with supplementary trials covers all 60 combinations. If any combination is missing from coverage, it returns a nonzero exit code and keeps the results. A combination that passes only at S65 still counts as an all-failed primary set for scoring.

**Verification and frame-by-frame recalculation**

After the run, verify the evidence in the same environment and rebuild the score tables from contact records during the hold.

```bash
python -B -m grasp_coverage --root ../full_run verify --batch benchmark
python -B scripts/score_palm.py --batch ../full_run/outputs/benchmark --out ../frame_check
```

For historical C3 batches from 2.2 or 2.3, add `--assets ../local_assets` during frame-by-frame recalculation to reconstruct the sensing geometry. The `verify` command retains the original verification method for those batches.

<a id="demo"></a>

#### Replay selected points (optional)

```bash
python -B scripts/run60.py --assets ../local_assets --root ../check60
```

The demo manifest `examples/acceptance60.json` selects one previously successful starting point per hand–diameter combination, with 43 primary points and 17 S65 points. `../check60/outputs/accept/five_sizes.csv` describes only the quality of those selected grasps. It cannot estimate the six-point success rate or yield an official total.

<a id="readme-1-outputs"></a>

#### Output files

The full benchmark writes results to `../full_run/outputs/benchmark/`.

| File | Contents |
| --- | --- |
| `coverage.html`, `report.html` | Interactive point matrix, replay links, and full experimental report |
| `all_points_five_sizes.csv` | Official summary by hand. Compare it with `hands.csv` from frame-by-frame recalculation of the same batch. |
| `coverage.csv`, `coverage.json` | Six primary outcomes per diameter, S65 outcomes, diameter scores, and primary and combined coverage |
| `results.csv`, `successes.csv` | All scheduled trials and all passing trials, including controller configurations and decisions |
| `plan.json`, `summary.json` | Plan, input fingerprints, controller configurations, scoring version, and grouped statistics |
| `手型/直径cm球/点位/` | Trial evidence such as `result.json`, trajectories, and hold contacts varies by execution stage. After a successful trial is rendered, the video is available as `回放.mp4`. |

<a id="readme-1-refs"></a>

## References

<a id="references"></a>

**Methods and references**

Select a title to read its citation and role in this task offline, open a source, or copy a link.

| No. | Publication or standard (title, authors, venue, year) | Application to this task |
| --- | --- | --- |
| **01** | [*A Kinematic Metric for Fine Manipulation Ability in Robotic Hands*](https://doi.org/10.1109/iros61738.2026.11776350), M. Peticco and P. Agrawal, *IROS*, pp. 1428–1435, 2026 | Both tasks use a sphere. KaRMA examines two-finger motion reachability. This task fixes the wrist and tests whether a multi-finger enveloping grasp holds after support removal. |
| **02** | [*The GRASP Taxonomy of Human Grasp Types*](https://doi.org/10.1109/THMS.2015.2470657), T. Feix et al., *IEEE Transactions on Human-Machine Systems*, 46(1):66–77, 2016 | Following the GRASP distinction between grasp types and contact locations, this task focuses on enveloping grasps and measures the union of palm and finger contacts on the sphere. |
| **03** | [*The Anthropomorphic Hand Assessment Protocol (AHAP)*](https://doi.org/10.1016/j.robot.2019.103259), I. Llop-Harillo et al., *Robotics and Autonomous Systems*, 121:103259, 2019 | Following AHAP’s approach to comparing hands, the task standardizes the object, procedure, and pass criteria and records both successes and failures at each point. |
| **04** | [*Mechanisms for Robotic Grasping and Manipulation*](https://doi.org/10.1146/annurev-control-061520-010405), V. Babin and C. Gosselin, *Annual Review of Control, Robotics, and Autonomous Systems*, 4:573–593, 2021 | To accommodate different actuators and transmissions, the evaluator reads joint limits and couplings from the URDF and maps closure to each hand’s actuated joints. |
| **05** | [*Grasp quality measures: review and performance*](https://doi.org/10.1007/s10514-014-9402-3), M. A. Roa and R. Suárez, *Autonomous Robots*, 38(1):65–88, 2015 | Grasp stability and contact quality are measured separately. Displacement, force, and posture determine eligibility. The success rate at each diameter then weights the contact and tactile scores. |
| **06** | [*A multi-modal tactile fingertip design for robotic hands to enhance dexterous manipulation*](https://doi.org/10.1109/iros61738.2026.11776487), Z. Xu et al., *IROS*, pp. 3894–3901, 2026 | As in fingertip sensing, each sensing region is attached to its finger segment. Contact cells are checked in that segment’s local frame. |
| **07** | [*VTAP Gripper: Synergizing Fingertip Sensing and a Visuo-Tactile Active Palm for Dexterous In-Hand Manipulation*](https://doi.org/10.1109/iros61738.2026.11777498), Y. Zhou et al., *IROS*, pp. 835–842, 2026 | Following designs that combine fingertip and palm sensing, both regions contribute to one measure. Each sphere cell counts only once per frame, even with multiple hits. |
| **08** | [*Tactile-reactive gripper with an active palm for dexterous manipulation*](https://doi.org/10.1038/s44182-026-00079-y), Y. Zhou et al., *npj Robotics*, 4(1):13, 2026 | The task distinguishes tactile feedback control from tactile coverage. The sensing layout determines geometric coverage P, while the controller uses simulated contact feedback. |
| **09** | [*The Kinematics of Contact and Grasp*](https://doi.org/10.1177/027836498800700302), D. J. Montana, *The International Journal of Robotics Research*, 7(3):17–32, 1988 | Using relative poses from contact kinematics, the evaluator transforms contact points into the sphere frame at each step and projects contact patches onto the corresponding links. |
| **10** | [*On the Closure Properties of Robotic Grasping*](https://doi.org/10.1177/027836499501400402), A. Bicchi, *The International Journal of Robotics Research*, 14(4):319–334, 1995 | Closure theory limits the stability claim. Passing the 0.5 s hold after support removal demonstrates resistance to gravity under that condition alone. It does not establish force closure in arbitrary directions. |
| **11** | [*Modeling of Contact Mechanics and Friction Limit Surfaces for Soft Fingers in Robotics, with Experimental Results*](https://doi.org/10.1177/02783649922066673), N. Xydas and I. Kao, *The International Journal of Robotics Research*, 18(9):941–950, 1999 | Based on the relationship between load and soft contact area, contact force and geometric indentation determine the spherical cap. The project specifies membrane stiffness and maximum compression. |
| **12** | [*Planning optimal grasps*](https://doi.org/10.1109/ROBOT.1992.219918), C. Ferrari and J. Canny, *ICRA*, pp. 2290–2295, 1992 | Grasp disturbance resistance defines the scope of scoring. The test measures sphere-center displacement under gravity and does not compute a disturbance radius in grasp wrench space. |
| **13** | [*On grasp choice, grasp models, and the design of hands for manufacturing tasks*](https://doi.org/10.1109/70.34763), M. R. Cutkosky, *IEEE Transactions on Robotics and Automation*, 5(3):269–279, 1989 | Object and task constraints define the grasp. The sphere starts at a specified position in the palm, excluding tabletop pickup and lifting with the wrist. |
| **14** | [*Benchmarking in Manipulation Research: Using the Yale-CMU-Berkeley Object and Model Set*](https://doi.org/10.1109/MRA.2015.2448951), B. Calli et al., *IEEE Robotics & Automation Magazine*, 22(3):36–52, 2015 | Following YCB’s standardized object and model parameters, all hands use the same five sphere diameters, density, and friction coefficient. |
| **15** | [*Soft Auxetic Fingertip (SAF) for Shape-Adaptive and Stable Grasping*](https://doi.org/10.1109/LRA.2026.3665077), P. Ma et al., *IEEE Robotics and Automation Letters*, 11(4):4219–4226, 2026 | The comparison with compliant fingertips distinguishes deformation of the finger material from compression of the sphere coating. Here the compliant layer is on the sphere. |
| **16** | [*Exploring the Role of Palm Concavity and Adaptability in Soft Synergistic Robotic Hands*](https://doi.org/10.1109/LRA.2020.3003257), P. Capsi-Morales et al., *IEEE Robotics and Automation Letters*, 5(3):4703–4710, 2020 | To account for palm concavity, the evaluator uses palm length to locate each point in the plane and casts a ray along the palm normal to find the actual surface depth. |

<a id="readme-1-section12"></a>

**References and appendix**

| Topic | Resources |
| --- | --- |
| Installation, versions, and system dependencies | Environment and architecture `docs/环境与架构.md` · Python dependencies `requirements.txt` · Environment lock file `environment-isaac.lock` |
| New hands, palm center, and tactile calibration | Model integration and calibration `docs/模型接入与标定.md` · Example URDF `examples/arc_four/arc.urdf` · Example tactile elements `examples/arc_four/tactile.csv` |
| Control flow and scoring | Control and evaluation `docs/控制与评测.md` · Sphere contact patches `grasp_coverage/runtime/sim_engine/patch_score.py` · Geometric hit testing `grasp_coverage/runtime/sim_engine/contact_geometry.py` |
| Reproducing batches and troubleshooting | Running and reproducing results `docs/运行与复现.md` · Full benchmark script `scripts/run420.py` · Recalculation script `scripts/score_palm.py` · Summary tests `tests/test_primary_score.py` |
| Versions and licensing | Change log `CHANGELOG.md` · License `LICENSE` |

When reporting results, include the release version, control mode, model input fingerprint, number of primary trials passed, number of combinations covered by primary trials, and supplementary S65 results. The single-trial algorithm ID is `c3_palm_geometry_v1`. The official aggregation ID is `primary6_rate_v1`.

[← DexDojo](../README.md) · [All task guides](../README.md#task-guides)
