[← DexDojo](../README.md) · [All task guides](../README.md#task-guides)

# Spatial Reachability

**Task 2** · [▶ Demo](reach.gif)

Spatial Reachability uses KaRMA and Isaac Sim to assess kinematic reachability, static support and tactile coverage as different finger combinations roll a sphere within the hand.

[Quick Start](#readme-2-run) · [Results](#readme-2-baseline) · [Task Description](#readme-2-score) · [Code Usage](#readme-2-code) · [References](#readme-2-refs)

[![Spatial Reachability](https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Spatial-Reachability/reach.gif?v=20261225)](reach.gif)

<a id="readme-2-run"></a>

## Quick Start

Run a short thumb–index rolling test with the Prima 1 right hand to check model loading, kinematics and collision detection. This CPU-only test runs without Isaac Sim and does not contribute to the official score.

<a id="readme-2-section1"></a>

### 1. Prepare the environment

Open a Bash terminal on Linux and change to the project root. Use `environment.yml` and `pyproject.toml` to check dependencies. Run kinematics, quasi-static force calculations and tactile coverage tests in the project’s Python environment. Use the Python interpreter bundled with Isaac Sim for static support simulations.

### 2. Install and verify the project

Conda is recommended.

```bash
conda env create -f environment.yml
conda activate karma-hand-metric
python -m pip install -e .
```

Alternative installation with a Python virtual environment

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e .
```

After installing with either method, check the dependencies and command-line tools. Set the thread limits in the same terminal to avoid CPU oversubscription during parallel searches.

```bash
python -m pip check
python -m karma.hand_metrics --help
karma-hand-metrics score --help
export PYTHONPATH=.
export OPENBLAS_NUM_THREADS=1
export OMP_NUM_THREADS=1
```

### 3. Prepare the model and configuration

Obtain the manufacturer’s URDF and meshes separately. This example uses `robots/metric_profiles/prima1.yaml` and expects the model directory alongside the project root. Check the paths below. See `robots/metric_profiles/README.md` for asset requirements.

```bash
ls robots/metric_profiles/prima1.yaml
ls ../xynova_hand_prima1_description/urdf/xynova_prima1_right.urdf
ls ../xynova_hand_prima1_description/meshes/
```

### 4. Run the thumb–index rolling test

Use one initial state and search up to 50 sphere-center cells. Skip gravity and tactile calculations for this test.

```bash
python -m karma.hand_metrics \
  --model-config robots/metric_profiles/prima1.yaml \
  --grasp thumb-index \
  --global-seeds 1 \
  --guided-seeds 0 \
  --max-voxels 50 \
  --no-gravity \
  --no-tactile \
  --out workspace/prima1-smoke/metrics.json
```

### 5. Check the output

```bash
python -m json.tool workspace/prima1-smoke/metrics.json
```

Inspect `model`, `protocol` and `grasps`. With a single initial state, the search may find no feasible grasp or reach the cell limit. After checking the output, proceed to the [full kinematic evaluation](#readme-2-kinematics).

<a id="readme-2-baseline"></a>

## Results

### Spatial Reachability Baselines

The table shows right-hand model results as of December 23, 2026. The Task 2 score measures spatial reachability on a 100-point scale. See [Task Description](#readme-2-score) for weights and formulas.

| Right-hand model | Reachability A | Reachability quality Q | Simulated statics G | Thumb–index tactile coverage H | Task 2 score |
| --- | --- | --- | --- | --- | --- |
| Wuji Hand 2.2 (Cover) | 100.00 | 94.26 | 100.00 | 81.42 | **96.31** |
| Prima 1 Plus | 81.50 | 87.55 | 88.45 | 92.17 | **85.20** |
| LEAP Hand (V1) | 93.24 | 100.00 | 52.17‡ | 0† | **81.97‡** |
| Prima 1 | 79.53 | 86.02 | 68.04 | 94.24 | **81.93** |
| Sharpa Wave (W01) | 74.29 | 83.45 | 65.26 | 85.64 | **77.45** |
| Allegro Hand (Drake) | 80.67 | 89.92 | 57.32 | 0† | **73.23** |
| Allegro Hand (ROS) | 80.60 | 90.46 | 0† | 0† | **67.64** |
| BrainCo Revo 3 | 50.64 | 91.90 | 53.95 | 0† | **59.11** |
| Shadow Dexterous Hand (E Motor) | 56.65 | 74.62 | 0† | 0† | **51.07** |
| XHAND1 (12-axis) | 50.31 | 55.49 | 54.47 | 0† | **47.35** |
| Flex 2 | 45.49 | 64.73 | 30.22 | 0† | **45.57** |
| LinkerHand O20 | 46.37 | 55.89 | 42.99‡ | 0† | **44.44‡** |
| ORCA Hand (v1) | 42.05 | 66.73 | 14.40‡ | 0† | **42.98‡** |
| Unitree Dex5-1 | 20.17 | 78.19 | 3.85‡ | 0† | **35.08‡** |
| XHANDLite (11-axis) | 39.26 | 36.60 | 40.25 | 0† | **34.58** |
| AgiBot OmniHand O10 | 34.94 | 31.35 | 28.94 | 0† | **29.70** |
| PSYONIC Ability Hand | 32.66 | 27.15 | 19.36 | 22.51 | **28.55** |
| BrainCo Revo 2 | 29.14 | 27.15 | 15.58 | 0† | **24.24** |

† Missing measurements count as zero. ‡ Some static support cells are pending verification. The table shows verified lower bounds. See the static support results below for score ranges.

Kinematic results by finger combination

Values are J × 10³. J measures orientation coverage across reachable positions. Higher values indicate a larger joint position–orientation workspace. Full grasp uses all fingers on the model. A dash (—) marks an inapplicable combination.

The default search uses 160 initial states per applicable combination. The five-finger grasp uses 2,944 initial states for Prima 1 and Prima 1 Plus and 416 for Unitree Dex5-1. BrainCo Revo 3 uses the 160-state results.

| Right-hand model | Thumb–index | Thumb–middle | Thumb–ring | Thumb–little | Thumb–index–middle | Full grasp |
| --- | --- | --- | --- | --- | --- | --- |
| Wuji Hand 2.2 (Cover) | 8.0283 | 6.2142 | 5.8507 | 3.4174 | 2.5911 | 0.0950 |
| Prima 1 Plus | 4.5084 | 2.1679 | 2.1913 | 4.5485 | 1.2445 | 0.2216 |
| LEAP Hand (V1) | 7.8916 | 6.6652 | 5.6152 | — | 1.1984 | 0.0005 |
| Prima 1 | 3.9759 | 2.0661 | 1.8181 | 4.0481 | 1.2309 | 0.3199 |
| Sharpa Wave (W01) | 3.9195 | 1.6655 | 1.9583 | 2.8816 | 0.9791 | 0.0242 |
| Allegro Hand (Drake) | 3.1726 | 4.1837 | 2.8773 | — | 1.7595 | 0.2117 |
| Allegro Hand (ROS) | 3.3291 | 3.9620 | 3.0828 | — | 1.7066 | 0.2502 |
| BrainCo Revo 3 | 2.5902 | 0.1221 | 0.2268 | 2.8105 | 0.5689 | 0.0533 |
| Shadow Dexterous Hand (E Motor) | 1.3475 | 0.9684 | 0.5251 | 2.5804 | 0.0755 | 0.0097 |
| XHAND1 (12-axis) | 1.0976 | 0.5496 | 0.4312 | 0.2322 | 0.0697 | 0.0034 |
| Flex 2 | 0.9436 | 0.3942 | 0.2556 | 0.9571 | 0.0842 | 0.0079 |
| LinkerHand O20 | 1.0362 | 0.0347 | 0.3733 | 0.4487 | 0.1047 | 0.0157 |
| ORCA Hand (v1) | 0.4224 | 0.4768 | 0.8774 | 0.6030 | 0.0439 | 0.0013 |
| Unitree Dex5-1 | 0.3999 | 0.0952 | 0.1107 | 0.0619 | 0.0645 | 0.0035 |
| XHANDLite (11-axis) | 0.1950 | 0.2105 | 0.1398 | 0.0614 | 0.0201 | 0.0022 |
| AgiBot OmniHand O10 | 0.1641 | 0.0803 | 0.0551 | 0.0723 | 0.0006 | 0.0002 |
| PSYONIC Ability Hand | 0.0928 | 0.0702 | 0.0544 | 0.0264 | 0.0002 | 0.0002 |
| BrainCo Revo 2 | 0.0656 | 0.0638 | 0.0426 | 0.0202 | 0.0012 | 0.0003 |


Static support results in Isaac Sim

The thumb and index finger hold a 30 mm, 15 g sphere. A cell passes only if all three initial offsets pass. The lower bound on coverage is the fraction of cells reachable from the best initial state that have passed verification. Only scored models with static support results are shown.

| Right-hand model | Passed / reachable cells | Pending cells | Coverage lower bound | $`T_{g,\text{sim}}`$ | Statics G |
| --- | --- | --- | --- | --- | --- |
| Wuji Hand 2.2 (Cover) | 1,681 / 3,565 | 0 | 47.15% | 0.06916067 | 100.00 |
| Prima 1 Plus | 1,364 / 2,785 | 0 | 48.98% | 0.05411213 | 88.45 |
| LEAP Hand (V1) | 1,351 / 9,127 | 2,658 | 14.80% | 0.01882044 | 52.17‡ |
| Prima 1 | 807 / 2,298 | 0 | 35.12% | 0.03201500 | 68.04 |
| Sharpa Wave (W01) | 911 / 2,806 | 0 | 32.47% | 0.02945458 | 65.26 |
| Allegro Hand (Drake) | 1,159 / 3,701 | 0 | 31.32% | 0.02272726 | 57.32 |
| BrainCo Revo 3 | 540 / 1,267 | 0 | 42.62% | 0.02013046 | 53.95 |
| XHAND1 (12-axis) | 660 / 1,316 | 0 | 50.15% | 0.02051629 | 54.47 |
| Flex 2 | 118 / 803 | 0 | 14.69% | 0.00631816 | 30.22 |
| LinkerHand O20 | 339 / 1,280 | 46 | 26.48% | 0.01278052 | 42.99‡ |
| ORCA Hand (v1) | 32 / 454 | 200 | 7.05% | 0.00143373 | 14.40‡ |
| Unitree Dex5-1 | 3 / 346 | 68 | 0.87% | 0.00010249 | 3.85‡ |
| XHANDLite (11-axis) | 255 / 552 | 0 | 46.20% | 0.01120450 | 40.25 |
| AgiBot OmniHand O10 | 110 / 438 | 0 | 25.11% | 0.00579259 | 28.94 |
| PSYONIC Ability Hand | 50 / 412 | 0 | 12.14% | 0.00259282 | 19.36 |
| BrainCo Revo 2 | 25 / 225 | 0 | 11.11% | 0.00167927 | 15.58 |

The lower bound counts only verified passes. The upper bound assumes that every pending cell passes.

| Right-hand model | Task 2 score range |
| --- | --- |
| LEAP Hand (V1) | 81.97–85.74 |
| LinkerHand O20 | 44.44–44.72 |
| ORCA Hand (v1) | 42.98–45.41 |
| Unitree Dex5-1 | 35.08–36.57 |


Thumb–index tactile coverage results

$`T_{\text{touch}}`$ measures the normalized volume of sphere-center positions with tactile coverage. $`U_2`$ measures tactile surface utilization across the two fingers. Only scored models with thumb–index tactile results are shown.

| Right-hand model | $`T_{\text{touch}}`$ | $`U_2`$ | Thumb–index tactile coverage H |
| --- | --- | --- | --- |
| Wuji Hand 2.2 (Cover) | 0.049124 | 52.52% | 81.42 |
| Prima 1 Plus | 0.087555 | 76.21% | 92.17 |
| Prima 1 | 0.063038 | 82.06% | 94.24 |
| Sharpa Wave (W01) | 0.048207 | 64.96% | 85.64 |
| PSYONIC Ability Hand | 0.009697 | 31.87% | 22.51 |

<a id="readme-2-score"></a>

## Task Description

### Reachability criteria and scoring

#### Criteria for a valid rolling step

A rolling extension must maintain valid contacts, satisfy the rolling residual threshold, joint limits and couplings, and avoid prohibited sphere contacts and self-collisions. A continuous sequence of valid substeps must connect the same start to the target cell.

A static support trial must maintain contact and sphere stability under the prescribed gravity, friction and actuation. All three placements must pass. For quasi-static feasibility, every saved substep must satisfy force and torque balance, soft-finger friction and joint torque limits.

Exclude invalid extensions. Distinguish no feasible starts, insufficient samples, truncated searches, missing assets and pending static verification.

#### Kinematic metrics

**Variable definitions**

- $`\Delta`$ is the edge length of a sphere-center grid cell, currently 6 mm.
- $`L_{\text{ref}}`$ is the reference hand length. It equals the maximum distance between finger bases plus the median kinematic chain length across fingers.
- $`N_s`$ is the number of connected sphere-center cells reachable from valid initial state `s`.
- `K` contains the three valid, untruncated starts with the most reachable cells.
- $`B_{sv}`$ is the number of orientation bins reachable in sphere-center cell `v` from initial state `s`. The current configuration allows up to 228 bins.
- $`N_{\text{champ}}`$ is the largest reachable cell count across all valid initial states, given by $`\max(N_s)`$.

For each model version, finger combination and batch, the valid start reaching the most cells is the translational champion. Isaac Sim tests the first grasp reaching each cell of this workspace. Quasi-static and tactile evaluations use their own batch’s champion workspace and saved trajectories. Record each batch separately.

| Metric | Definition | Interpretation |
| --- | --- | --- |
| $`V_{\max}`$ | $`\max(N_s)\times\Delta^3`$ | Maximum absolute translational workspace volume |
| `T` | $`\mathrm{mean}_{K}\left[N_s\left(\Delta/L_{\text{ref}}\right)^3\right]`$ | Normalized translation |
| `R` | `mean_K[mean orientation bin count for up to 5 cells with the highest bin counts per initial state / 228]` | Reorientation at the best local positions |
| `S` | $`\mathrm{median}(N_s)/\max(N_s)`$ | Stability of workspace size across valid initial states |
| `J` | $`\mathrm{mean}_{K}\left[\left(\Delta/L_{\text{ref}}\right)^3\sum_v\left(B_{sv}/228\right)\right]`$ | Joint coverage of positions and orientations |

J differs from T × R. S measures how workspace size varies across valid initial states. It does not measure the success rate of initial grasps. The definition of orientation bins for multi-finger grasps and the comparability of results across finger combinations still require verification.

**Valid initial states and reporting rules**

Each required combination needs at least 3 valid, untruncated initial states. Compute T, R and J from the three with the largest cell counts, and S from all valid starts.

- With 1–2 valid starts, report the count and mark the metrics as reference only.
- With none, mark the metrics missing and record that the budget yielded no feasible start.
- A search that hits the cell limit gives a lower bound. Exclude that start from the top three.

If any required combination lacks qualifying results, leave both whole-hand kinematic and composite scores blank and exclude that hand from the ranking.

#### Static support in Isaac Sim

Use the first grasp reaching each cell of the thumb–index champion workspace, with fixed clearance targets for the other fingers. Test a 30 mm, 15 g sphere at the nominal center and at offsets of ±0.1 mm along the gravity axis in three independent trials.

Close for 1 s and hold for 1 s at zero gravity. Ramp gravity up linearly over 0.5 s and hold at full gravity for 6 s.

- A drop of more than 30 mm below nominal from the start of the ramp counts as a failure.
- At full gravity, each of the thumb and index finger must supply at least 0.01 N of normal force at every step. No other finger or palm may support the sphere. Center deviation must stay within 3 mm.
- During the last 0.75 s, center drift must stay within 0.5 mm and rotation within 5°. The 95th percentiles of linear and angular speed must not exceed 5 mm/s and 1 rad/s.

Count a cell only if all three trials pass. The composite score uses the relaxed rest criteria.

`N_pass` counts cells passing all three trials. `V_sim = N_pass × Δ³` · `C_sim = N_pass / N_champ` · `T_g,sim = V_sim / L_ref³`

> Rank partially verified hands by the lower bound from confirmed passes. Counting all pending cells as passes gives the upper bound. Report the interval.

#### Quasi-static physical metrics

The quasi-static evaluation uses the kinematic workspace of the Translational Champion and the paths by which the search first reached each cell. It checks force feasibility at each saved substep under gravity, friction, and joint actuation torque constraints.

**Variable definitions**

- `m` is the mass of the standard sphere.
- $`N_{\text{champ}}`$ is the number of sphere-center cells reachable from the Translational Champion.
- $`N_g(m)`$ counts the cells in that workspace that pass the quasi-static force checks for a sphere of mass `m`. Every saved substep on the first path from the initial grasp to a given cell must pass for that cell to count.
- $`V_g(m)`$ is the absolute volume of the workspace that satisfies the quasi-static constraints, given by $`N_g(m)\times\Delta^3`$.

| Metric | Definition | Interpretation |
| --- | --- | --- |
| $`V_g(m)`$ | $`N_g(m)\times\Delta^3`$ | Absolute quasi-static workspace volume at the specified sphere mass |
| $`T_g(m)`$ | $`N_g(m)\left(\Delta/L_{\text{ref}}\right)^3`$ | Normalized quasi-static workspace volume at the specified sphere mass |
| $`C_g(m)`$ | $`N_g(m)/N_{\text{champ}}`$ | Fraction of the workspace retained under quasi-static constraints |
| $`m_{90}`$ | Largest tested sphere mass for which $`C_g(m)\geq 90\%`$ | Quasi-static load capacity while retaining at least 90% of the kinematic workspace |

The quasi-static test uses a 15 g baseline and a mass scan from 0 to 250 g. The static score uses normalized support space $`T_{g,\text{sim}}`$ from Isaac Sim.

If the hand retains at least 90% of its workspace at 250 g, report m90 as `≥250 g`. This indicates that the hand reached the upper limit of the current mass sweep. Its actual maximum load remains unknown.

Reaching the mass limit does not truncate the kinematic search or exclude other eligible metrics from formal aggregation.

The current Tg calculation checks forces at every saved substep along the first path to each cell from the kinematic Translational Champion. It does not independently search all potentially feasible paths. Tg describes quasi-static feasibility along these paths. It does not measure the success rate of dynamic trials with a freely moving sphere.

#### Tactile metrics

For tactile workspace, use the first grasp reaching each cell of the champion workspace. For surface utilization, project valid contacts from verified rolling substeps onto the registered regions in each finger link’s local frame.

**Variable definitions**

- $`N_{\text{champ}}`$ is the number of sphere-center cells reachable from the Translational Champion.
- $`N_{\text{touch}}`$ counts cells in that workspace where at least one participating finger contacts the sphere within a registered tactile region in the first pose to reach the cell.
- $`A_{\text{ref}}`$ is the reference surface area of the registered tactile regions on the participating fingers.
- $`d(x)`$ is the distance along the tactile surface from point `x` to the nearest valid contact projection.
- `r` is the geometric distance threshold for measuring tactile surface coverage, currently 2 mm.

| Metric | Definition | Interpretation |
| --- | --- | --- |
| $`V_{\text{touch}}`$ | $`N_{\text{touch}}\times\Delta^3`$ | Absolute volume of the sphere-center workspace with tactile coverage |
| $`T_{\text{touch}}`$ | $`N_{\text{touch}}\left(\Delta/L_{\text{ref}}\right)^3`$ | Normalized tactile workspace volume |
| $`C_{\text{touch}}`$ | $`N_{\text{touch}}/N_{\text{champ}}`$ | Tactile coverage of the sphere-center workspace |
| $`C(r)`$ | Tactile surface area within distance r of the nearest valid contact projection / $`A_{\text{ref}}`$ | Tactile surface coverage |
| $`U_2`$ | Area-weighted mean of $`\max\left(1-d(x)/(2\,\text{mm}),0\right)`$ over the tactile surface | Tactile surface utilization |

For multiple fingers, compute $`U_2`$ by dividing the sum of the equivalent covered areas by the sum of the reference tactile surface areas across all participating fingers. Do not take the arithmetic mean of individual finger utilization values.

Contact projection uses a distance threshold of 0.40 mm and a surface-normal cosine threshold of 0.50. $`U_2`$ weights each surface point by its distance to the nearest valid contact projection. The 2 mm parameter sets the geometric weighting scale and does not specify a physical sensor’s sensing radius.

The thumb–index tactile score uses normalized tactile workspace $`T_{\text{touch}}`$ and surface utilization $`U_2`$. Prima 1 uses a registered surface template, Wuji Hand 2.2 (Cover) a fingertip pad proxy, Sharpa Wave (W01) a registered subset of the manufacturer’s tactile point cloud, and PSYONIC Ability Hand the original FSR detection boxes.

These metrics describe how well the sensing regions align with the in-hand manipulation workspace. They do not measure tactile pressure, sensitivity, accuracy, or slip detection performance.

#### Aggregation and scoring

Weight each thumb–finger pair by 0.4, the thumb–index–middle combination by 0.6 and the full grasp by the number of participating fingers divided by 5. Compute weighted means over applicable combinations.

`T_w = Σ(wᵢTᵢ) / Σwᵢ` · `J_w = Σ(wᵢJᵢ) / Σwᵢ` · `Q_w = J_w / T_w`

$`Q_w`$ measures orientation coverage across the reachable workspace. A, Q and G use fixed reference values and a square-root transform capped at 100.

| Component | Weight | Calculation | Reference |
| --- | --- | --- | --- |
| Reachability A | 48% | `100 × √min(1, T_w / 0.06536012074719082)` | Wuji Hand 2.2 (Cover) |
| Reach quality Q | 32% | `100 × √min(1, Q_w / 0.05948311208863727)` | LEAP Hand (V1) |
| Static support G | 10% | `100 × √min(1, T_g,sim / 0.06916066596964529)` | Wuji Hand 2.2 (Cover), thumb–index, 15 g |
| Thumb–index tactile H | 10% | Weighted geometric product of $`T_{\text{touch}}`$ and $`U_2`$ | $`T_{\text{touch}}`$ = 0.05 |

Kinematic score `K = 0.60A + 0.40Q`  
Composite score `Score = 0.48A + 0.32Q + 0.10G + 0.10H`

- Omit the total if required kinematic results are missing. Missing static or tactile components contribute zero. Record the missing flag and reason.
- Rank by the verified lower bound if static checks remain pending. Report the possible interval. A truncated kinematic search gives only a lower bound.
- Report m90 as ≥250 g at the scan limit. This does not invalidate other eligible metrics. Retain actual zeros from complete, valid tests.

### Methods and Configuration

<a id="readme-2-section2"></a>

**In-hand rolling and reachable workspace**

Starting from an initial grasp, the search finds the positions and orientations the sphere can reach along continuous paths. The palm base stays fixed, required contacts are maintained, and prohibited collisions are excluded. The resulting workspace characterizes the manipulation potential of the hand hardware.

**Reachability measures**

- **Kinematic reachability** assesses in-hand translation, reorientation, and sensitivity to the initial grasp.
- **Static support** measures the stable workspace under gravity, friction and torque constraints in Isaac Sim. Quasi-static analysis checks path feasibility and load capacity.
- **Tactile reachability** assesses the spatial overlap between rolling contact trajectories and tactile sensing regions.

**Applications.** Precision pinching, in-hand position adjustment, object reorientation, and coordinated multi-finger manipulation.

**Scope.** The evaluation minimizes the influence of high-level control policies, visual recognition, and learning algorithms where possible. It excludes the full sequence from an open hand to a grasp, dynamic manipulation success rates, and physical sensor performance.

<a id="readme-2-section4"></a>

**Initial grasps and test conditions**

#### Initial and target states

- Fix the palm base and prevent wrist and arm motion. For quasi-static tests, orient the fingers upward.
- The participating fingers form an initial grasp on the standard sphere that satisfies contact and grasp geometry constraints.
- Nonparticipating fingers remain in a neutral pose or assume a fixed avoidance pose selected before the search. Their pose stays constant along each path.
- Starting from the same initial grasp, maintain the required contacts and search for the largest possible connected workspace of the sphere center and the largest possible set of reachable orientations. Do not combine workspaces from different initial states or avoidance poses.

#### Finger combinations and sphere diameters

| Type | Finger combinations | Sphere diameter |
| --- | --- | --- |
| Two fingers | Thumb–index, thumb–middle, thumb–ring, thumb–little | 30 mm |
| Three fingers | Thumb + index + middle | 30 mm |
| All fingers | All available fingers (e.g., four or five) | 50 mm |

#### Evaluation environment and constraints

| Parameter | Current configuration |
| --- | --- |
| Contact geometry | Triangular collision meshes from the URDF |
| Sphere-center grid spacing / translation substep | 6 mm / 1 mm |
| Absolute contact gap | ≤ 0.30 mm |
| Clearance between the sphere and noncontacting parts, and between checked self-collision pairs | ≥ 0.30 mm |
| Tangential rolling residual threshold | 0.45 mm |
| Starts per combination | 128 Sobol + 32 guided |
| Clearance poses | Up to 4 per start |
| Cell limit | 10,000 per search |
| Collisions | Whole hand, except explicit assembly exclusions |
| Quasi-static mass | 15 g, scan range 0–250 g |
| Torque budget | 70% of the URDF limit |
| Soft-finger torsional resistance length | 0.60 mm |

**Isaac Sim static support settings**

| Parameter | Setting |
| --- | --- |
| Fingers | Thumb and index |
| Sphere | 30 mm diameter, 15 g |
| Gravity | World −Z, 9.81 m/s² |
| Static / dynamic friction | 0.70 / 0.50 |
| Restitution | 0 |
| Normal compliance stiffness / damping | 500 N/m / 1 N·s/m |
| Torsional patch radius and minimum radius | 2 mm |
| Contact / rest offset | 0.20 mm / 0 mm |
| Actuation torque limit | 70% of the URDF effort limit |
| Solver | CPU PhysX, TGS baseline |
| Simulation rate | 480 Hz |
| Minimum position / velocity iterations | 32 / 12 |
| Initial offsets | Nominal and ±0.1 mm along the gravity axis |

Follow model rules for adjacent links and explicit assembly exclusions. Include known mechanical couplings in kinematics and force constraints. Record targeted tests, increased budgets and special solver checks separately.

<a id="readme-2-section5"></a>

**Search variables and observations**

The constrained search requires no policy network, camera input, fixed control frequency, or fixed-dimensional policy action interface.

**Action space.** Candidate increments in sphere translation and rotation, together with the joint increments of the participating fingers obtained by solving the constraints. The number of joint variables depends on the hand model and transmission relationships. The joint increments must satisfy joint limits, mechanical coupling constraints, and rolling contact constraints.

**State**. Log joint positions, sphere center and orientation, contact points, normals, links, clearance and rolling residuals. Also log displacement, rotation, linear and angular velocities, normal forces and support status in simulation. Record force feasibility, torque constraints, tactile hits and projections in the respective evaluations.

**Coordinates and interface conventions.** Sphere positions are expressed relative to the fixed palm. Tactile projections are computed in the local frame of the corresponding link. The repository implementation determines internal units for joint variables and lengths, API fields, and exact call signatures.

<a id="readme-2-section9"></a>

**Design choices**

| Design | Rationale |
| --- | --- |
| KaRMA search with Isaac Sim | Test support under gravity and contact constraints after kinematic search. |
| Static and quasi-static tests | Distinguish isolated grasp stability from path feasibility. |
| Common budget | Reduce differences in starting samples, clearance poses and search limits. |
| Combination weights | Account for each hand’s supported finger combinations. |
| Fixed normalization | Keep reference values stable across batches and models. |
| Component and composite scores | Show individual strengths alongside the overall result. |

Finger combinations describe manipulation modes. Stricter full-hand contact constraints do not imply equal difficulty across models.

<a id="readme-2-limits"></a>

### Known limitations

- **Search budget.** Report the actual budget and purpose of supplemental runs. Sensitivity and convergence tests can help quantify the effects of finite budgets.
- **Valid starts.** At least 3 untruncated valid starts are required per combination. Report smaller samples as reference only. A limited search can miss feasible grasps.
- **Geometry.** Check capsule versus mesh contacts, collision assets and rolling residuals. Test grid and residual threshold sensitivity as needed.
- **Orientation bins.** Verify the definition of the 228 bins for three-finger and full grasps before comparing R and J across combinations.
- **Static support.** Only the thumb–index combination has been validated at this scale in Isaac Sim. Quasi-static checks use saved paths. Inertia, dynamic slip and control errors during continuous rolling are not fully represented.
- **Tactile coverage.** Templates, point clouds and proxies vary in fidelity. Coverage measures geometry. Simultaneous coverage, path continuity, blind spots and actual sensor responses require additional tests.
- **Mass limit.** A result at 250 g is a lower bound on capacity within the scan.
- **Model completeness.** Some models lack collision, transmission or dynamics data.
- **Ranking.** Missing static or tactile components count as zero. For pending cells, the ranking uses the verified lower bound and may change after verification. Compare raw metrics, component scores and missing-data flags together.

<a id="readme-2-code"></a>

## Code Usage

[Kinematics](#readme-2-kinematics) · [Static support](#readme-2-static) · [Tactile coverage](#readme-2-tactile) · [Scoring](#readme-2-composite) · [Outputs and visualization](#readme-2-outputs) · [Custom hands](#readme-2-custom)

<a id="readme-2-section7"></a>

### Model assets and configuration

Use a valid URDF with joint limits, transmission constraints and collision geometry. Fully actuated, underactuated and mechanically coupled hands are supported. Select finger combinations that match the hand’s design and finger count.

- **Hand model.** Supply collision and visual meshes. Quasi-static evaluation also requires mass, mounting orientation and torque parameters.
- **Test sphere.** Choose a 30 mm or 50 mm sphere and set its mass and friction for the test case.
- **Tactile assets.** Provide sensing-region geometry, local registration templates or manufacturer point clouds. Identify any geometric proxies.

<a id="readme-2-kinematics"></a>

### Full kinematic evaluation

<a id="readme-2-samples"></a>

The search checks collisions across the entire hand. Use 128 Sobol and 32 guided initial states per applicable finger combination, up to 4 clearance poses per state and up to 10,000 sphere-center cells per search. Record initial state IDs, random seeds, clearance poses, valid state counts and truncation flags. Log the actual budget for supplemental tests separately.

**Single combination.** Select the fingers with `--grasp`. This example evaluates the thumb and index finger of Prima 1.

```bash
python experiments/multi_hand_urdf/benchmark.py \
  robots/metric_profiles/prima1.yaml \
  workspace/prima1-thumb-index \
  --grasp thumb-index \
  --sobol 128 \
  --guided 32 \
  --parks 4 \
  --cap 10000 \
  --workers 8
```

**Whole hand.** Omit `--grasp` to test all combinations supported by the model. The program also computes quasi-static forces when dynamics parameters and gravity direction are available. The static support example below uses this run’s output.

```bash
python experiments/multi_hand_urdf/benchmark.py \
  robots/metric_profiles/prima1.yaml \
  workspace/prima1-full \
  --sobol 128 \
  --guided 32 \
  --parks 4 \
  --cap 10000 \
  --workers 8
```

**Batch evaluation.** Prepare the configuration and assets for each hand. Adjust `--workers` to available resources and use a separate output directory for each batch to avoid overwriting results.

```bash
for hand in prima1 wuji-cover sharpa-w01
do
  python experiments/multi_hand_urdf/benchmark.py \
    "robots/metric_profiles/${hand}.yaml" \
    "workspace/benchmark/${hand}" \
    --sobol 128 \
    --guided 32 \
    --parks 4 \
    --cap 10000 \
    --workers 8
done
```

<a id="readme-2-static"></a>

### Static support in Isaac Sim

Use the thumb–index workspace with the greatest translational coverage. Run 3 independent loading trials per sphere-center cell with a 30 mm, 15 g sphere.

**Prepare the data.** In the project’s Python environment, check that the whole-hand summary is complete and the winning trajectory is untruncated. The gravity vector below applies to the current Prima 1 configuration. For other hands, adjust it to the URDF base frame and mounting orientation.

```bash
ls workspace/prima1-full/summary.json
ls workspace/prima1-full/thumb-index.winner.pkl
python simulation/static_support/prepare.py \
  workspace/prima1-full \
  workspace/prima1-static \
  --gravity 0 0 -9.81
```

**Run the simulation.** Set the local installation path and use Isaac Sim’s bundled Python. This example uses Isaac Sim 6.1. Resume from recorded trials or partition the run with `--shard-count` and `--shard-index`.

```bash
export ISAAC_SIM_PATH="$HOME/isaacsim-6.1"
"$ISAAC_SIM_PATH/python.sh" \
  simulation/static_support/run_physics.py \
  workspace/prima1-static \
  --output workspace/prima1-static/trials.jsonl
```

**Summarize the trials.** Once all trials finish, return to the project’s Python environment to generate cell-level records and the static support summary.

```bash
python simulation/static_support/summarize.py \
  workspace/prima1-static \
  workspace/prima1-static/trials.jsonl \
  --cells-out workspace/prima1-static/cells.csv \
  > workspace/prima1-static/summary.json
```

<a id="readme-2-tactile"></a>

### Tactile coverage

Register the sensing regions to their finger links. Prima 1 uses `robots/touch/xn_thumb.npz` and `robots/touch/xn_index.npz` by default.

```bash
python -m karma.hand_metrics \
  --model-config robots/metric_profiles/prima1.yaml \
  --grasp thumb-index \
  --global-seeds 128 \
  --guided-seeds 32 \
  --max-voxels 10000 \
  --workers 8 \
  --no-gravity \
  --tactile-root robots/touch \
  --progress \
  --out workspace/prima1-tactile/metrics.json
```

This command runs its own kinematic search and tactile postprocessing with a separate collision configuration. Check the model version, collision scope and trajectory source before combining these outputs with the full kinematic results.

<a id="readme-2-composite"></a>

### Composite scoring

After the evaluations, use `score_composite()` or `karma-hand-metrics score` to combine whole-hand kinematics, simulated statics and thumb–index tactile metrics. The following command only displays the scoring options.

```bash
karma-hand-metrics score --help
```

The scoring output is a JSON object containing four component scores out of 100, the composite score, weights and missing-data flags. See [Task Description](#readme-2-score) for the formulas.

<a id="readme-2-outputs"></a>

### Output files and visualization

All paths below are relative to `workspace/`.

| File | Contents |
| --- | --- |
| `prima1-smoke/metrics.json` | Model, protocol and grasps from the initial test |
| `prima1-full/summary.json` | Whole-hand kinematic summary |
| `prima1-full/thumb-index.json` | Thumb–index results |
| `prima1-full/thumb-index.winner.pkl` | Winning thumb–index trajectory |
| `prima1-static/trials.jsonl` | Static support trials |
| `prima1-static/cells.csv` | Verification status by cell |
| `prima1-static/summary.json` | Static support coverage, normalized workspace and score |
| `prima1-tactile/metrics.json` | Tactile coverage results |

For results in the original KaRMA format, launch the Viser 3D viewer. Replace the example path with your result file and open the URL printed in the terminal. The `*.winner.pkl` files from whole-hand collision tests require a player compatible with their format.

```bash
python run_viser_app.py \
  --result results/16_hand_batch/robot_allegro/current.pkl
```

<a id="readme-2-custom"></a>

### Add a custom hand

Copy an existing profile as a template. The command below assumes the destination file does not yet exist.

```bash
cp robots/metric_profiles/prima1.yaml \
   robots/metric_profiles/my-hand.yaml
```

Resolve relative paths from the directory containing the YAML file. Update the following fields for your model.

| Field | Description |
| --- | --- |
| `robot_name`, `urdf_path`, `base_link` | Model name, URDF path and palm base link |
| `fingers`, `active_joints` | Finger-to-joint mapping and joints used by the solver |
| `contact_links`, `tip_link`, `seed` | Permitted contact links, fingertip link, initial grasp and contact settings |
| `hand_metrics.mesh_roots` | Mesh search directories |
| `hand_metrics.gravity_m_s2` | Gravity vector in the model base frame |
| `hand_metrics.tactile` | Sensing regions and registration parameters |

Run the whole-hand evaluation with the new profile.

```bash
python experiments/multi_hand_urdf/benchmark.py \
  robots/metric_profiles/my-hand.yaml \
  workspace/my-hand \
  --sobol 128 \
  --guided 32 \
  --parks 4 \
  --cap 10000 \
  --workers 8
```

<a id="readme-2-refs"></a>

## References

<a id="readme-2-section3"></a>

**Methods and references**

This task builds primarily on [KaRMA: A Kinematic Metric for Fine Manipulation Ability in Robotic Hands](https://arxiv.org/abs/2605.15548) by Martin Peticco and Pulkit Agrawal (2026). KaRMA quantifies in-hand translation, reorientation, and the influence of the initial grasp by rolling a sphere while maintaining a thumb–index pinch.

**Extensions to KaRMA**

- It replaces the simplified capsule contact model with triangular collision meshes from the URDF and adds a validation layer in Isaac Sim.
- It expands the thumb–index pinch to other two-finger combinations, three-finger grasps, and all-finger grasps. It also adds whole-hand collision checking and optimizes the poses of nonparticipating fingers to avoid interference.
- It adds joint position–orientation coverage J, simulated static support, quasi-static force analysis, tactile geometry and a four-component score.

The original implementation is available at [karma-hand-metric](https://github.com/mfpeticco/karma-hand-metric).

<a id="readme-2-section12"></a>

**References and appendices**

- [KaRMA: A Kinematic Metric for Fine Manipulation Ability in Robotic Hands](https://arxiv.org/abs/2605.15548) — Martin Peticco and Pulkit Agrawal, 2026.
- [Original KaRMA code repository](https://github.com/mfpeticco/karma-hand-metric).
- [NVIDIA Isaac Sim documentation](https://docs.isaacsim.omniverse.nvidia.com/).

[← DexDojo](../README.md) · [All task guides](../README.md#task-guides)
