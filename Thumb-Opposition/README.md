[← DexDojo](../README.md) · [All task guides](../README.md#task-guides)

# Thumb Opposition

**Task 3** · [▶ Demo](opposition.gif)

Thumb Opposition runs offline on a URDF model of an anthropomorphic multi-finger hand. It evaluates physical thumb opposition and static kinematic reachability. It operates at the hardware level of DexDojo’s four-layer benchmark.

[Quick Start](#readme-3-section8) · [Results](#readme-3-baseline) · [Task Description](#readme-3-score) · [Code Usage](#readme-3-code) · [References](#readme-3-refs)

[![Thumb Opposition](https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Thumb-Opposition/opposition.gif?v=20261225)](opposition.gif)

<a id="readme-3-section8"></a>

## Quick Start

<a id="readme-3-section1"></a>

### Model Requirements

- **Hands and meshes.** The main track supports **five-finger hands** and the core track supports **four-finger hands**. Each model needs a complete URDF kinematic chain and 3D meshes that represent the actual geometry (`.stl` / `.obj` / `.dae` / `.glb`).
- **Joints and collision backends.** The evaluator supports independently actuated joints and `<mimic>` couplings. Collision detection uses NVIDIA Newton (Isaac / Warp) by default. MuJoCo is also supported.
- **Offline evaluation.** Check for potential issues during CAD modeling and supplier selection without a physical prototype, robotic arm, tactile sensors, cameras, or teleoperation equipment.

<a id="readme-3-install"></a>

### Install dependencies

Install the numerical and mesh libraries shared by both backends.

```bash
pip install numpy scipy trimesh
```

Choose one collision backend. The evaluator imports the selected backend on demand. Neither backend requires the other.

```bash
# NVIDIA Isaac / Newton backend (default: --backend newton)
pip install newton

# Optional MuJoCo backend (--backend mujoco)
pip install mujoco
```

**Code Usage**　[Command line](#readme-3-cli) · [Python API](#readme-3-api) · [Parameters and outputs](#readme-3-outputs)

<a id="readme-3-baseline"></a>

## Results

Test scope
:   The Newton baseline covers 15 five-finger hands and 2 four-finger hands.

Key metrics
:   Reach 50%, quality-weighted workspace 40%, anthropometric similarity 10%.

How to compare
:   Compare totals within a track. Use Core scores across hand configurations.

**Reproduction settings**　`backend=newton`, `mode=collision_ik`, `K10 (0.06L, R=0.045L)`, distal finger pads for `O1–O4`, `tol=0.010*L_ref`, `ang=30°/60°`, `anthro_w=0.10`, and `anti_gaming=ON`. All **17 hands** (15 five-finger and 2 four-finger hands) were evaluated using NVIDIA Newton for collision detection.

<a id="readme-3-ranking"></a>

### Built-in leaderboard (17 hands, Newton baseline)

Run `python thumb_opposition/audit_and_score.py` to reproduce the leaderboard.

**Five-finger main track (15 hands)**

| Rank | Hand | DOF | Grade | Total | Reach (50%) (K/O) | WSpace (40%) (Tip/Pad) | Anthro (10%) | Core |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Sharpa Wave (W01) | 22 | **S** | **81.69** | 98.6 (98/100) | 62.7 (65/60) | 73.0 | 83.8 |
| 2 | Prima 1 | 22 | **A** | **73.82** | 98.6 (98/100) | 38.5 (30/47) | 91.1 | 79.7 |
| 3 | Wuji Hand 2.2 | 20 | **A** | **70.84** | 95.8 (94/100) | 37.3 (20/54) | 80.0 | 75.2 |
| 4 | BrainCo Revo 3 | 21 | **B** | **65.97** | 89.6 (98/70) | 37.6 (73/2) | 61.2 | 64.8 |
| 5 | Shadow Dexterous Hand | 22 | **B** | **58.78** | 84.8 (90/72) | 23.3 (36/10) | 70.8 | 70.9 |
| 6 | Flex 2 | 21 | **B** | **56.51** | 90.8 (90/92) | 8.4 (3/14) | 77.6 | 62.1 |
| 7 | ORCA Hand (v2) | 16 | **B** | **55.06** | 72.4 (82/50) | 24.8 (50/0) | 89.5 | 56.4 |
| 8 | Unitree Dex5-1 | 20 | **B** | **55.00** | 68.6 (98/0) | 34.0 (68/0) | 71.2 | 57.1 |
| 9 | Linker Hand L20 | 21 | **B** | **53.31** | 79.0 (84/68) | 22.7 (39/6) | 47.0 | 64.0 |
| 10 | ORCA Hand (v1) | 16 | **C** | **37.02** | 45.9 (58/18) | 18.4 (37/0) | 67.2 | 27.3 |
| 11 | XHAND1 Pro-U | 20 | **C** | **27.96** | 43.0 (40/50) | 0.0 (0/0) | 64.6 | 26.8 |
| 12 | AgiBot OmniHand O10 | 16 | **C** | **25.59** | 33.6 (48/0) | 1.0 (2/0) | 83.8 | 30.9 |
| 13 | Inspire RH56 | 12 | **C** | **14.66** | 12.6 (18/0) | 0.2 (0/0) | 82.7 | 21.5 |
| 14 | PSYONIC Ability Hand | 10 | **C** | **14.40** | 12.6 (18/0) | 0.3 (1/0) | 79.6 | 21.3 |
| 15 | BrainCo Revo 2 | 11 | **C** | **12.42** | 8.4 (12/0) | 0.0 (0/0) | 82.2 | 17.0 |

**Four-finger core track (2 hands, `Thumb × FF/MF`)**

| Rank | Hand | DOF | Grade | Total | Reach (50%) | WSpace (40%) | Anthro (10%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | LEAP Hand | 16 | **A** | **77.75** | 100.0 | 55.0 | 57.6 |
| 2 | Allegro Hand | 16 | **A** | **69.71** | 100.0 | 40.7 | 34.3 |

<a id="readme-3-engines"></a>

### NVIDIA Newton and MuJoCo end-to-end comparison (Prima 1, 22-DOF URDF)

Both backends used the same forward kinematics and full-precision `trimesh` convex hulls for Prima 1 (PVT V1.0.0, 22 DOF, `28ea6f8`). Collision decisions agreed on 100% of 200 random poses. Both scored **73.82 (grade A)**, a difference of 0.00.

Both returned Reach 98.6 (K 98 / O 100), WSpace 38.5 (Tip 30 / Pad 47, 517 high-quality voxels), anthropometric similarity 91.1 (rank 1), and Core 79.7. K1–K9 and O1–O4 earned full credit, K10 earned marginal credit, and all 14/14 Tier-P checks passed.

<a id="readme-3-score"></a>

## Task Description

### Pass criteria and scoring

#### Target evaluation (3 levels)

The characteristic hand length is $`L_{\text{ref}} = \text{mxPr} + {m}_{F}`$ (maximum pairwise distance between finger bases plus the median finger chain length).

- **Tangent-plane targets (`K0–K9` and `O1–O4`)**
  - The convex hull collision check must pass, and the normal gap at the nominal target surface must satisfy $`| {g}_{n} | \le 0.010 L_{\text{ref}}`$.
  - **Full (`● = 1.0`).** The normal alignment angle satisfies $`\theta \le 30^\circ`$ and the tangent-plane eccentricity satisfies $`\rho \le 0.65`$.
  - **Marginal (`◐ = 0.5`).** The normal alignment angle satisfies $`\theta \le 60^\circ`$ and the tangent-plane eccentricity satisfies $`\rho \le 1.00`$.
  - **Unreachable (`× = 0.0`).** All other cases, including failure of the Tier-P path check from the zero pose.
- **Palmar crease position target (`K10`, radius $`R = 0.045 L_{\text{ref}}`$)**
  - After the convex hull collision check passes, a Euclidean eccentricity of $`\rho = d / R \le 0.65`$ earns **full credit (●, `1.0`)**, $`\rho \le 1.00`$ earns **marginal credit (◐, `0.5`)**, and all other cases are **unreachable (×, 0.0)**.

#### Overall score

```math
S_{\text{total}} = 0.50 \cdot S_{\text{reach}} + 0.40 \cdot S_{\text{wspace}} + 0.10 \cdot S_{\text{anthro}}
```

1. **Reach score $`S_{\text{reach}}`$ (50% of the total, covering all 14 scored targets and excluding `K0`)**
   - 70% comes from weighted reachability across fingertip-opposition targets `K1–K10`. The weights are `3` each for `K1–K6`, `2` each for `K7–K9`, and `1` for `K10` (total weight `25`).
   - 30% comes from opposition to the four distal finger pads. The weights are `O1` index `0.35`, `O2` middle `0.30`, `O3` ring `0.20`, and `O4` little `0.15`.
   - The four-finger core track scores only 6 groups. K1–K4 share 70% equally. O1 and O2 account for the remaining 30%, with weights of 0.55 and 0.45 within that group.
2. **Quality-weighted workspace score $`S_{\text{wspace}}`$, normalized by $`L_{\text{ref}}^{3}`$ (40% of the total)**
   - The voxel edge length is $`h = 0.01 L_{\text{ref}}`$. Each voxel has normalized volume $`{h}^{3} / L_{\text{ref}}^{3} = {10}^{- 6}`$, reported as `0.01` per voxel at the `1e4` scale.
   - The score covers **8 precision opposition scenarios** across four fingers, using the fingertips `K3–K6` and distal finger pads `O1–O4`. Each strictly collision-free voxel receives a smoothly varying weight based on the angle between the normals and the eccentricity, multiplied by the joint margin factor $`m_f = 0.85 + 0.15 \cdot \min\left(1, \text{margin}/0.25\right)`$.
   - The **fixed, dimensionless half-saturation constants are independent of the set of hands under evaluation**. The values of `FROZEN_KAPPA` are `tip_pos=1.20`, `tip_pose=2.40`, `pad_pos=0.20`, and `pad_pose=0.40`. The concave saturation curve $`u = V / ( V + \kappa )`$ maps the result to `[0, 100]` (70% position voxels and 30% pose voxels). Finger weights are FF 0.35, MF 0.30, RF 0.20, and LF 0.15 on the five-finger track, and FF 0.55 and MF 0.45 on the four-finger track. The fingertip and finger pad each contribute 50% within each finger.
3. **Anthropometric similarity $`S_{\text{anthro}}`$ (10% of the total)**. Isolate the hand from the arm and wrist using the LCA `palm`. Exclude wrist stems and connectors narrower than 65% of the maximum palm width by slicing along the palm base. Average the following four components (25% each) against the DIN 33402-2 adult 50th percentile.
   1. **Finger ratios**. `FF/MF=0.92`, `RF/MF=0.94`, `LF/MF=0.78`. Skip `LF` for four-finger hands. Score $`\max\left(0, 100 - 3\bar{e}_{\text{ff}}\%\right)`$.
   2. **Palm and finger ratios**. `MF/PalmL=1.06`, `MF/PalmW=1.13`, `PalmW/PalmL=0.94`. Score $`\max\left(0, 100 - 3\bar{e}_{\text{pf}}\%\right)`$.
   3. **Palm dimensions**. Palm length 82–98 mm and palm width 78–90 mm earn full credit. Outside each range, deduct 3.5 times the percentage deviation.
   4. **Finger and hand lengths**. The same rule applies to middle finger length (89–101 mm) and total hand length (`PalmL + MF`, 174–196 mm).

<a id="readme-3-audit"></a>

#### Four-part anti-gaming audit and penalties

Each audit check and penalty corresponds to its implementation in `audit_and_score.py`.

| # | Audit check (field) | Condition | Penalty or rejection |
| --- | --- | --- | --- |
| 1 | **Visual and collision geometry consistency** (`geom`) | The collision hull volume of a moving finger segment is substantially smaller than its visual mesh volume (to detect artificially thin hands). | Report `PASS / WARN / FAIL` for diagnosis only. No additional score multiplier applies. |
| 2 | **Physiological joint limits** (`joints` / `clamped`) | FAIL if any joint has ROM > 180° or a non-thumb PIP/DIP joint has hyperextension > 45°. Otherwise, ROM > 155° or hyperextension > 22° triggers WARN without clamping. | On FAIL, clamp ROM to ≤ 155° and PIP/DIP hyperextension to ≤ 15°, then resample. For each target, retain the lower of the original and recomputed scores. |
| 3 | **Path connectivity from the zero pose** (`path` / Tier-P) | For any of the 14 scored targets, no continuous collision-free path leads from the zero pose $`q_0`$ to the representative solution. | Set the reachability score and workspace volume for that target to zero. |
| 4 | **Margin to hard joint limits** (`margin`) | The representative solution lies at the mechanical limits (mean `margin < 0.25`). | Smoothly reduce the effective volume used in the workspace score by the margin factor $`m_f \in [ 0.85 , 1.0 ]`$. |

> Geometry consistency is diagnostic only. The other checks apply as listed above. A `FAIL` does not automatically disqualify a hand. Wuji Hand 2.2 and LEAP Hand were rescored and graded after clamping joints to physiological limits.
>
> **Verification**　The JSON fields `urdf_sha256` and `targets_hash` are used only to verify results and detect tampering. They do not trigger penalties or audit failures.

#### Euro NCAP grading thresholds

A target **meets the criteria** with full or marginal credit (● or ◐, score ≥ 0.5). **Full credit for all** means every target scores 1.0 (●). An unreachable target scores 0.0 (×).

- **Five-finger main track**
  - **Grade S.** $`S_{\text{total}} \ge 80`$, the number of qualifying targets in `K1–K10` is $`\ge 9`$, all `K1–K6` earn full credit, all `O1–O3` meet the criteria, and Tier-P connectivity is $`\ge 90\%`$.
  - **Grade A.** $`S_{\text{total}} \ge 65`$, the number of qualifying targets in `K1–K10` is $`\ge 7`$, all `K1–K6` meet the criteria, and both `O1–O2` meet the criteria.
  - **Grade B.** $`S_{\text{total}} \ge 45`$ and the core targets `K1–K4` meet the criteria.
  - **Grade C.** The requirements for grade B are unmet (basic or limited opposition).
- **Four-finger core track** (automatically assigned, focusing on `K1–K4` and `O1–O2` for `Thumb × FF/MF`) — `S (≥80 + full credit for all K1–4 + O1–2 meet the criteria)` / `A (≥65 + K1–4 & O1–2 meet the criteria)` / `B (≥45 + K1–4 meet the criteria)` / `C`. Five-finger hands also receive a Core score under the four-finger rules for comparison across configurations ([built-in leaderboard](#readme-3-ranking)).

### Methods and Configuration

<a id="readme-3-section2"></a>

**Opposition tests and scope**

**Evaluation scope**

- Geometric reachability, coordinated opposition involving all five digits and the palmar arch (`K1–K10` plus diagnostic target `K0`), and opposition between the thumb pad and the four distal finger pads (`O1–O4`).
- The dimensionless shared workspace envelope normalized by $`L_{\text{ref}}^{3}`$.
- A four-part anti-gaming audit, including Tier-P collision-free path connectivity from the zero pose, and similarity to human hand proportions under DIN 33402-2.

#### Opposition tests

Thumb Opposition adapts the **Kapandji (1986) clinical thumb opposition test** used in hand surgery into a reproducible, quantitative robotics benchmark with safeguards against gaming. It covers 4 types of movement.

1. **Lateral pinch (`K1–K2`).** The thumb tip touches the radial sides of the middle and distal phalanges of the index finger, as in a key pinch. The additional target `K0` on the radial side of the proximal phalanx of the index finger serves as a diagnostic reference for clinical grade 0.
2. **Precision opposition to the four fingertips (`K3–K6`).** The thumb tip contacts the tips of the index, middle, ring, and little fingers in sequence, with the contact normals aligned.
3. **Opposition along the little finger to the palmar crease (`K7–K10`).** The thumb slides along the palmar side of the little finger from the distal to the middle and then the proximal phalanx, reaching the distal palmar crease at the base of the little finger (`K10`). This directly tests **the configuration of the thumb CMC joint base and the degrees of freedom of the ulnar palmar arch**.
4. **Opposition to the four distal finger pads (`O1–O4`).** These tests evaluate precise surface contact and the effective shared workspace between the thumb pad and the distal pads of the index (`O1`), middle (`O2`), ring (`O3`), and little (`O4`) fingers.

#### Excluded measurements

- **Electromechanical bench measurements are excluded.** Positioning repeatability, gearbox backlash, maximum fingertip force, and linearity belong to hardware bench testing in the hand hardware layer.
- **S0 closed-loop control and dynamics are excluded.** Mass, inertia, motor torque, force-control bandwidth, trajectory tracking latency, and frictional slip belong to the S0 control algorithm layer (see the Integrated level in NIST SP 1227).
- **Continuous rolling of a held object and long-horizon policies are excluded.** The task does not evaluate continuous in-hand translation or rotation while maintaining a pinch grasp (complementary to `KaRMA`) or physical closed-loop task throughput (complementary to `POMDAR`).

<a id="readme-3-section4"></a>

**Test setup and targets**

- **Coordinate system and initial state**
  - The evaluator automatically selects the lowest common ancestor (LCA) of the fingertip links in the URDF kinematic tree as the base link `palm` and fixes it at the world origin. This **eliminates compensation from the arm, wrist, and external supports**.
  - The initial zero pose $`q_0`$ is the natural extended pose obtained by clamping zero to the valid limits of each independent joint (`clip(0, lo, hi)`).
- **Object and workspace setup**
  - The hand performs opposition without an external object. The scene has no gravity, tabletop, or fixture interference.
  - All geometric calibration uses the actual URDF meshes and runs automatically. This includes merging rigidly attached tactile covers and applying a fallback for outlying CAD visual meshes (`>1.5×`).
- **Target states for a five-finger hand (exactly 15 test pairs = 14 scored targets + 1 diagnostic target `K0`)**
  - **Fingertip opposition `K` series (thumb tip `TH_tip` as the primary contact, 11 pairs comprising 10 scored pairs and 1 diagnostic pair)**
    - `K0` (radial side of the proximal phalanx of the index finger) is a reference for clinical grade 0. **It is displayed for diagnosis only and does not contribute to the score.**
    - `K1` and `K2` are tangent-plane targets for lateral pinch on the radial side of the middle and distal phalanges of the index finger, respectively.
    - `K3` (index), `K4` (middle), `K5` (ring), and `K6` (little) are tangent-plane targets at the four fingertips.
    - `K7`, `K8`, and `K9` are tangent-plane targets on the distal, middle, and proximal pads of the little finger, respectively, for sliding along its palmar surface.
    - **`K10` (distal palmar crease).** From the base of the little finger’s MCP joint, move $`0.06 L_{\text{ref}}`$ proximally along the palm and $`0.015 L_{\text{ref}}`$ toward the palmar surface. Project the point onto the palm mesh, then offset it outward by $`0.005 L_{\text{ref}}`$. The spherical position target has radius $`R = 0.045 L_{\text{ref}}`$.
  - **Distal pad opposition `O` series (thumb pad `TH_pad` as the primary contact, 4 pairs, all scored)**
    - `O1`, `O2`, `O3`, and `O4` correspond to the distal pads of the index, middle, ring, and little fingers, respectively.
    - Note that `O4` reuses the target surface of `K7` on the mesh. The primary contact changes from `TH_tip` to `TH_pad`, so this is a separate opposition test pair. A five-finger hand therefore has `11 (K0–K10) + 4 (O1–O4) = 15` test pairs, of which **14** contribute to the score (`K1–K10` and `O1–O4`).
- **Physical and environmental constraints**
  - **Per-link convex hull self-collision detection.** The evaluator extracts the convex hull of each link with a mesh. Convex hull penetration for the intended contact pair must be $`\le 0.00125 L_{\text{ref}}`$. Penetration for all other pairs must be $`\le 0.00025 L_{\text{ref}}`$. The evaluator automatically exempts link pairs separated by 1–2 hops in the kinematic chain and pairs with inherent minor overlap at the zero pose.
  - **Path connectivity from the zero pose (Tier-P).** For all 14 scored targets, the evaluator must verify a continuous collision-free path from the zero pose $`q_0`$ to the representative target pose $`{q}^{*}`$ (`Direct → Waypoint → RRT-Connect`). This rejects solutions that pass through geometry or jump between poses.

<a id="readme-3-section5"></a>

**Action space and observations**

The evaluator runs **offline kinematic calculations** without an online time-stepped control loop or camera rendering. The table maps CLI options to Python API parameters.

| Interface | Required | Definition and rules |
| --- | --- | --- |
| **`--urdf` / `urdf_path`** | **Required** | Path to the `.urdf` file for the hand under evaluation. |
| **`--mesh-dir` / `mesh_dir`** | Optional (automatically inferred) | Mesh search root. If the directory containing the URDF is named `urdf` / `urdfs` / `robots`, the default is its parent directory. Otherwise, the default is the URDF directory. Mesh resolution proceeds in order. ① For `package://` paths, search `[urdf_dir.parent, urdf_dir, mesh_dir.parent, mesh_dir]`. ② For relative paths, search `[urdf_dir, mesh_dir]`. ③ As a fallback, search globally by file name or stem. **You must supply this parameter explicitly when the meshes are in a separate directory outside the URDF directory.** |
| **`--tips` / `tips`** | Optional (automatically inferred) | Fingertip link mapping `{TH, FF, MF, [RF], [LF]}`. By default, the evaluator extracts all leaf links from the URDF kinematic tree and matches them against regular expressions for the 5 digits (`TH: th|thumb`, `FF: ff|index|ind`, `MF: mf|mid|middle`, `RF: rf|ring`, `LF: lf|pinky|little`). It favors names containing `tip/dist/top`, then shorter names. If it cannot identify `TH/FF/MF`, it raises an error prompting you to provide the mapping. **You must supply the mapping explicitly for numbered link names such as `Link_14R` or for non-English names.** |
| **Other optional parameters** | Optional | `extra_couplings` (additional affine couplings, Python API only), `backend ∈ {mujoco, newton}`, `device ∈ {cpu, cuda:0}`, `mode ∈ {pure_pc, collision_pc, collision_ik}`. |
| **Action / configuration space** | — | The independent actuated joints span the continuous space $`q \in {\prod}_{j = 1}^{{n}_{\text{ind}}} [ {q}_{j}^{min} , {q}_{j}^{max} ] \subset {\mathbb{R}}^{{n}_{\text{ind}}}`$ (`rad`). All dependent URDF `<mimic>` joints remain synchronized according to the exact affine relation $`{q}_{i} = {a}_{i} {q}_{r ( i )} + {b}_{i}`$. |
| **Control frequency and solver** | — | The geometric solver runs entirely offline, with no control frequency. It combines deterministic **Halton quasi-random sampling** (`50,000` points for the thumb, up to 6 per voxel, and `20,000` points for each of the four fingers, up to 4 per voxel) with collision-free nonlinear least-squares inverse kinematics (IK) for continuous tangent-plane contact (`scipy.optimize.least_squares` with `diff_step=1e-4` set explicitly). |
| **Output** | — | A structured Python `dict` or JSON file containing `urdf_sha256`, `targets_hash`, `L_ref_mm`, `score`, `anthro`, `audit_summary`, `k_targets`, `o_targets`, and elapsed time. |

<a id="readme-3-section9"></a>

**Design choices**

1. **Pluggable MuJoCo and NVIDIA Newton backends with shared forward kinematics (FK)**
   - The collision layer exposes a single stateless interface, `query_contacts(ind_values)`. Lazy imports keep the MuJoCo and Isaac/Newton environments independent.
   - Both backends share `BenchmarkHand.fk_all_links()` (with full support for URDF `<mimic>` couplings) and the same `trimesh` convex hulls, eliminating discrepancies caused by differences between the engines’ URDF parsers.
   - Collision-aware IK sets `diff_step=1e-4` to prevent vanishing gradients when the default `scipy.optimize.least_squares` step of `1.49e-8` falls below Newton’s `float32` precision. See the [backend comparison](#readme-3-engines).
2. **Target definitions (K1–K10 and O1–O4)**
   - The full hand has 14 scored targets (K1–K10 and O1–O4) and one diagnostic point, K0, for clinical grade 0. K10 lies on the distal palmar crease at the base of the little finger (offset 0.06 $`L_{\text{ref}}`$, sphere radius 0.045 $`L_{\text{ref}}`$). The O series tests opposition to the distal pads of the four fingers to support clinical interpretation and reproducibility.
3. **Strict normalization by $`L_{\text{ref}}^{3}`$ and fixed `FROZEN_KAPPA` values**
   - All voxel edge lengths and tolerances scale with $`L_{\text{ref}}`$, ensuring that the physical score remains invariant under uniform scaling. Fixing the global half-saturation constants prevents new hand models from changing past leaderboard results.
4. **Direct weighting of reach, workspace, and similarity (50%, 40%, 10%)**
   - Excluding the wrist and limiting anthropometry to 10% reduces the advantage of equal-length fingers or oversized palms without overvaluing appearance in low-DOF underactuated hands.
5. **Four-part anti-gaming audit and separate tracks for five- and four-finger hands**
   - The audit checks **visual and collision geometry consistency, clamping to physiological joint limits, Tier-P path connectivity from the zero pose, and attenuation based on the margin to hard joint limits**. Assigning four-finger hands to a separate Core Track ensures fair comparisons across hand configurations.

<a id="readme-3-section11"></a>

### Known limitations

1. **Scope of static kinematics.** This task evaluates only static opposition reachability and shared workspace. It excludes continuous in-hand rolling of a grasped object (a future version may integrate `KaRMA`) and closed-loop force control and slip metrics (part of the DexDojo S0 control algorithm layer).
2. **Size constraints.** Palm length and width, middle finger length, and hand length constrain oversized models. The anthropometric weight defaults to 10% and can be adjusted with `--anthro-w`. Grade thresholds also apply.
3. **Newton backend runtime and opportunities for GPU batching.** `NewtonCollisionBackend` currently processes one pose per synchronous query (approximately `0.65 ms/query` on the CPU). The first run triggers a one-time compilation and caching of Warp kernels (approximately 15–30 s). Future work on large parameter sweeps could use batched parallel collision queries on the Warp GPU backend.
4. **Nonstandard URDF naming and the single convex hull approximation.** Automatic `--tips` detection covers only common English naming conventions. Numbered link names such as `Link_14R` require an explicit `--tips` mapping. The collision model currently approximates each link with a single convex hull, which can be slightly conservative for deeply concave palms. Future versions could support CoACD convex decomposition as needed.

<a id="readme-3-code"></a>

## Code Usage

<a id="readme-3-cli"></a>

### Evaluate a URDF offline from the CLI

```bash
# 1) Use the default NVIDIA Newton (Isaac) backend on the CPU. You can also specify --device cuda:0.
python thumb_opposition/evaluate_urdf.py --urdf path/to/hand.urdf --backend newton --device cpu --out result_nw.json

# 2) Switch to MuJoCo with automatic fingertip link detection.
python thumb_opposition/evaluate_urdf.py --urdf path/to/hand.urdf --backend mujoco --out result_mj.json

# 3) Recommended configuration. Specify the mesh root and the fingertip link names for all five digits
python thumb_opposition/evaluate_urdf.py \
  --urdf path/to/hand.urdf \
  --mesh-dir path/to/hand_package \
  --tips TH=TH1_tip FF=FF1_tip MF=MF1_tip RF=RF1_tip LF=LF1_tip \
  --backend newton \
  --anthro-w 0.10 \
  --out result.json
```

<a id="readme-3-api"></a>

### Use the Python API

```python
import sys
sys.path.insert(0, "thumb_opposition")
from evaluate_urdf import evaluate_urdf

res = evaluate_urdf(
    urdf_path="path/to/hand.urdf",
    mesh_dir="path/to/hand_package",
    tips={"TH": "TH1_tip", "FF": "FF1_tip", "MF": "MF1_tip", "RF": "RF1_tip", "LF": "LF1_tip"},
    backend="newton",   # "mujoco" or "newton"
    device="cpu",       # The Newton backend supports "cpu" or "cuda:0"
    anthro_w=0.10,      # Default 10% weight for DIN 33402-2 anthropometric similarity
)
print(res["score"]["grade"], res["score"]["total"], res["score"]["reach"], res["score"]["wspace"], res["score"]["anthro_score"])
```

<a id="readme-3-outputs"></a>

### Parameters and outputs

| CLI option | API field | Default | Description |
| --- | --- | --- | --- |
| `--urdf` | `urdf_path` | **Required** | Path to the `.urdf` file for the hand under evaluation |
| `--mesh-dir` | `mesh_dir` | Automatically inferred | Mesh search root |
| `--tips` | `tips` | Automatically inferred | Fingertip link mapping, e.g., `TH=TH1_tip FF=FF1_tip ...` |
| — | `extra_couplings` | `None` | Optional affine joint couplings in addition to those in the URDF (Python API only) |
| `--backend` | `backend` | `newton` | Collision backend, either `newton` (default) or `mujoco` |
| `--device` | `device` | `cpu` | Device for the Newton backend, either `cpu` or `cuda:0` |
| `--mode` | `mode` | `collision_ik` | Evaluation mode, `pure_pc` / `collision_pc` / `collision_ik` (recommended) |
| `--anthro-w` | `anthro_w` | `0.10` | Weight of the four-component anthropometric score. Split the remainder 5:4 between reach and workspace (50% and 40% at the default). |
| `--no-anti-gaming` | `anti_gaming` | `True` | Disable anti-gaming penalties (enabled by default) |
| `--cache-dir` | `work_dir` | Temporary directory | Optionally specify a directory to retain `meta.json`, `matches.npz`, and `audit_v1.json` |
| `--out` | — | None | Optional path for the full structured JSON evaluation report |

**Reproduce the built-in leaderboard for 17 hands without external URDFs (< 0.2 seconds)**

```bash
python thumb_opposition/audit_and_score.py
python thumb_opposition/report.py --mode collision_ik --with-score
```

### Run with Code Runner in VS Code

Use Code Runner to start an evaluation without the command line.

1. Open `run_eval.py` in the repository root and set `URDF_PATH` at the top of the file. The default `BACKEND` is `"newton"`. To use MuJoCo, set it to `"mujoco"`. Set `MESH_DIR` and `TIPS` as needed.
2. Save the file and click ▶. The evaluator writes the results to `eval_results/result.json`.

**Automatic checks.** For each single-URDF evaluation, `frame_check` checks the handedness of the geometry, the natural palm coordinate frame, the end-effector definitions, and the signs of the flexion and extension joints of the four fingers.

**Self-test.** Leave `URDF_PATH` blank to run the self-test and print the built-in leaderboard for 17 hands. See `QUICKSTART_VSCODE.md`.

<a id="readme-3-section7"></a>

### Code, assets, and configuration

#### Core files

Offline scoring requires only the following 7 `.py` files.

```text
.
├── README.md                          # Task guide with CLI and VS Code instructions
├── QUICKSTART_VSCODE.md               # Illustrated VS Code and Code Runner guide with troubleshooting tips
├── run_eval.py                        # Set URDF_PATH at the top of the file and click ▶ in VS Code
├── requirements.txt                   # Dependencies (choose either MuJoCo or Newton)
└── thumb_opposition/
    ├── evaluate_urdf.py               # Main entry point for single-command offline evaluation of any URDF (CLI + Python API)
    ├── collision_backend.py           # Collision layer with lazily imported MuJoCo MjSpec and NVIDIA Newton (Warp) convex hull backends
    ├── hand_model.py                  # URDF parsing, actual meshes, L_ref, 15 standard targets (K0–K10 + O1–O4), FK, and collision-free IK
    ├── precompute.py                  # Halton quasi-random sampling and dual-track collision voxel matching
    ├── audit_and_score.py             # Four audit checks, four DIN 33402-2 components, v1.1 scoring and grading
    ├── report.py                      # Cache loading, voxel statistics, and CLI matrix reports
    ├── registry.py                    # Registry of 17 baseline hands and path environment variable handling
    └── cache/<HandName>/              # Scoring cache for 17 hands (meta.json, matches.npz, audit_v1.json)
```

- Use `run_eval.py` and `QUICKSTART_VSCODE.md` in the repository root to run the evaluation in VS Code without the command line. The `cache/` directory contains only the scoring files `meta.json`, `matches.npz`, and `audit_v1.json`.

#### Assets, randomization, and environment variables

- **Randomization.** The task uses no physics domain randomization. The Halton sampling sequence and the seed for the initial IK perturbations (`np.random.default_rng(61009)`) are fixed and deterministic to ensure reproducibility on the same platform.
- **Environment variables for robot asset paths.** Only batch runs using the built-in registry require these variables. For a single URDF, pass `--urdf` directly.
  - `THUMB_OPP_URDF_ROOT` is the local URDF asset root (default `./benchmark_urdfs`).
  - `THUMB_OPP_CACHE_ROOT` is the cache directory (default `./thumb_opposition/cache`).

<a id="readme-3-refs"></a>

## References

<a id="readme-3-section3"></a>

**Methods and references**

Select a title to read its citation and role in this task offline, open a source, or copy a link.

The target definitions, nondimensionalization methods, scoring system, and anti-gaming checks draw on the following publications and anthropometric standards.

| No. | Publication or standard (title, authors, venue, year) | Application to this task |
| --- | --- | --- |
| **01** | [Cotation clinique de l'opposition et de la contre-opposition du pouce](https://doi.org/10.1016/s0753-9053(86)80053-9), A. Kapandji, Ann. Chir. Main 5(1), 67–73, 1986 | Defines the opposition grading system (labeled `K0–K10` in this task) and the full range of opposition on the ulnar side. The **exclusion of thumb crawling across the palm** motivated the Tier-P audit of path connectivity from the zero pose. |
| **02** | [KITECH-Hand: A Highly Dexterous and Modularized Robotic Hand](https://doi.org/10.1109/TMECH.2016.2634602), D.-H. Lee et al., IEEE/ASME T-MECH 22(2), 876–887, 2017 | Informs the dimensionless opposition index based on the volume of intersection between the thumb and finger workspaces, normalized by the cube of a characteristic length using $`1 / {d}^{3}`$. |
| **03** | [A Metric for Comparing the Anthropomorphic Motion Capability of Artificial Hands](https://doi.org/10.1109/TRO.2012.2217675), T. Feix et al., IEEE T-RO 29(1), 82–93, 2013 | Informs hand-length normalization for scale invariance and the framework for measuring voxel occupancy on a grid. |
| **04** | [The GRASP Taxonomy of Human Grasp Types](https://doi.org/10.1109/THMS.2015.2470657), T. Feix et al., IEEE THMS 46(1), 66–77, 2016 | The Pad, Palm, and Side opposition types correspond to the finger pads (`O1–O4`), palmar crease (`K10`), and lateral pinch (`K1–K2`), respectively. |
| **05** | [The Anthropomorphic Hand Assessment Protocol (AHAP)](https://doi.org/10.1016/j.robot.2019.103259), I. Llop-Harillo et al., Robotics and Autonomous Systems 121, 103259, 2019 | Informs the three discrete scores (`0 / 0.5 / 1`) and normalization against a healthy human hand baseline. |
| **06** | [RBO Hand 3: A Platform for Soft Dexterous Manipulation](https://doi.org/10.1109/TRO.2022.3156806), S. Puhlmann, J. Harris & O. Brock, IEEE T-RO 38(6), 3434–3449, 2022 | Supports the importance of palmar arch flexion as a degree of freedom for reaching `K5–K10` and opposing the ring and little fingers. |
| **07** | [KaRMA: A Kinematic Metric for Fine Manipulation Ability in Robotic Hands](https://doi.org/10.1109/iros61738.2026.11776350), M. Peticco & P. Agrawal, IEEE/RSJ IROS, 2026 | Supplies the characteristic hand length formula $`L_{\text{ref}} = \text{mxPr} + {m}_{F}`$ for nondimensionalizing URDF models and the approach to testing invariance under translation, rotation, and scaling. |
| **08** | [A Benchmark of Dexterity for Anthropomorphic Robotic Hands (POMDAR)](https://doi.org/10.1109/LRA.2026.3735899), D. Liconti et al., IEEE RA-L 11(11), 13287–13294, 2026 | Informs the principle of **isolating finger motion by excluding compensation from the arm, wrist, and palm support**. |
| **09** | [Performance Metrics and Test Methods for Robotic Hands](https://www.nist.gov/publications/performance-metrics-and-test-methods-robotic-hands-draft), J. Falco, K. Van Wyk & E. Messina, NIST SP 1227 (Draft), 2018 | Places the task at the **Unit level of standardized kinematic evaluation** and defines its scope, dependencies, and reproducibility procedures. |
| **10** | [50 Benchmarks for Anthropomorphic Hand Function-based Dexterity Classification and Kinematics-based Hand Design](https://doi.org/10.1109/IROS45743.2020.9340982), J. Zhou et al., IEEE/RSJ IROS, 9159–9165, 2020 | Includes the 11 Kapandji positions (scores 0–10) in the 50 HD-marks benchmarks and shows that palm folding is critical for reaching K5–K10. |
| **11** | [RUKA: Rethinking the Design of Humanoid Hands with Learning](https://roboticsproceedings.org/rss21/p131.html), A. Zorin et al., RSS, 2025 | Evaluates Kapandji opposition alongside the workspace shared by the thumb and the other fingertips using 250,000 samples. It identifies an inherent disadvantage for four-finger hands on the traditional 10-point scale, supporting the use of both targets and workspace intersections with separate five- and four-finger tracks. |
| **12** | [Embedding High-Resolution Touch Across Robotic Hands Enables Adaptive Human-Like Grasping (F-TAC Hand)](https://www.nature.com/articles/s42256-025-01053-3), Z. Zhao et al., Nature Machine Intelligence 7, 889–900, 2025 | Uses all 10 Kapandji targets and 33 grasp types to show that high-density tactile sensing preserves mechanical dexterity. It supports the use of Kapandji as a baseline measure of opposition. |
| **13** | [A Lightweight Prosthetic Hand With 19-DOF Dexterity and Human-Level Functions](https://www.nature.com/articles/s41467-025-56352-5), H. Yang et al., Nature Communications 16, 955, 2025 | Uses the Kapandji opposition test and GRASP grasp types to assess the kinematic capabilities of anthropomorphic hands with many degrees of freedom. |
| **14** | [Design and Implementation of an Anthropomorphic Robotic Hand With Key Kinematic Properties of the Human Hand (SX-Hand)](https://doi.org/10.1109/TRO.2026.3663977), D. Chu et al., IEEE T-RO 42, 1254–1274, 2026 | Compares the Kapandji test and controllable fingertip workspaces in a dedicated section of a 2026 robotics journal article, supporting the choice of metrics for this task. |
| **Standard** | [DIN 33402-2](https://www.dinmedia.de/en/standard/din-33402-2/324499732) (50th-percentile adult hand measurements) | Provides reference ratios for finger-to-finger proportions, palm-to-finger proportions, absolute palm dimensions, and true finger and hand lengths (`FF/MF=0.92`, `RF/MF=0.94`, `LF/MF=0.78`). These form the four-component, wrist-excluded anthropometric similarity score $`S_{\text{anthro}}`$, worth 10% of the total. |

<a id="readme-3-section12"></a>

**References and appendix**

- **Core algorithm source files**
  - Run in VS Code with `run_eval.py`. See `QUICKSTART_VSCODE.md` for instructions.
  - Single-command evaluation of a URDF `thumb_opposition/evaluate_urdf.py`
  - Pluggable collision layer for both engines `thumb_opposition/collision_backend.py`
  - Four-part anti-gaming audit and scoring `thumb_opposition/audit_and_score.py`
  - Mesh model and target calibration `thumb_opposition/hand_model.py`

[← DexDojo](../README.md) · [All task guides](../README.md#task-guides)
