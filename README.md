<p align="center">
<img alt="DexDojo" src="assets/dexdojo/dexdojo-logo.svg" width="240"/>
</p>
<h2 align="center">Quantifying Dexterity in Robotic Hands</h2>
<nav class="badges"><a href="https://dexdojo.ai/" referrerpolicy="no-referrer" rel="noopener noreferrer" target="_blank"><svg fill="none" height="15" stroke="currentColor" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="15"><path d="M2 11L12 2L22 11M5 9V21H19V9M10 21V14H14V21"></path></svg>Official Website</a><a href="#task-guides"><svg fill="none" height="15" stroke="currentColor" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="15"><path d="M12 6Q7 3 2 5V20Q7 18 12 21Q17 18 22 20V5Q17 3 12 6V21"></path></svg>Task Documentation</a><a href="#quick-start"><svg fill="none" height="15" stroke="currentColor" stroke-linejoin="round" stroke-width="2" viewbox="0 0 24 24" width="15"><path d="M3 4H21V20H3ZM7 9L10 12L7 15M13 15H18"></path></svg>Quick Start</a></nav>

**DexDojo is a public benchmark for dexterous hand developers.** With standardized tasks, quantitative metrics, and reproducible evaluation procedures, DexDojo helps developers compare the manipulation capabilities of different hands and identify their strengths and limitations. These insights help developers select the right hand, refine its design, and develop algorithms.

<table>
<tr>
<td align="left" valign="top" width="25%">
<a aria-label="Enveloping Grasp" href="Enveloping-Grasp/grasp.gif"><img alt="Enveloping Grasp" src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Enveloping-Grasp/grasp.gif" width="100%"/></a><br/>
<strong><a href="https://github.com/xynova-tech/DexDojo/tree/main/Enveloping-Grasp">Enveloping Grasp</a></strong><br/>
<sub><a aria-label="Enveloping Grasp" href="Enveloping-Grasp/grasp.gif">▶ Enveloping Grasp</a></sub>
</td>
<td align="left" valign="top" width="25%">
<a aria-label="In-Hand Rolling (Thumb–index)" href="Spatial-Reachability/reach.gif"><img alt="In-Hand Rolling" src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Spatial-Reachability/reach.gif" width="100%"/></a><br/>
<strong><a href="https://github.com/xynova-tech/DexDojo/tree/main/Spatial-Reachability">Spatial Reachability</a></strong><br/>
<sub><a aria-label="In-Hand Rolling (Thumb–index)" href="Spatial-Reachability/reach.gif">▶ In-Hand Rolling</a></sub>
</td>
<td align="left" valign="top" width="25%">
<a aria-label="Thumb Opposition" href="Thumb-Opposition/opposition.gif"><img alt="Thumb Opposition" src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Thumb-Opposition/opposition.gif" width="100%"/></a><br/>
<strong><a href="https://github.com/xynova-tech/DexDojo/tree/main/Thumb-Opposition">Thumb Opposition</a></strong><br/>
<sub><a aria-label="Thumb Opposition" href="Thumb-Opposition/opposition.gif">▶ Thumb Opposition</a></sub>
</td>
<td align="left" valign="top" width="25%">
<a aria-label="Index Flexion" href="Fingertip-Active-Force/force.gif"><img alt="Index Flexion" src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Fingertip-Active-Force/force.gif" width="100%"/></a><br/>
<strong><a href="https://github.com/xynova-tech/DexDojo/tree/main/Fingertip-Active-Force">Fingertip Active Force</a></strong><br/>
<sub><a aria-label="Index Flexion" href="Fingertip-Active-Force/force.gif">▶ Index Flexion</a></sub>
</td>
</tr>
</table>

<a id="updates"></a>

## News

- **2026-12-28 — Spatial Reachability guide updated.** Added [Spatial Reachability baselines](Spatial-Reachability/README.md#readme-2-baseline), detailed kinematic, static support and tactile results, installation commands and a thumb–index rolling example.
- **2026-12-18 — Enveloping Grasp 2.5.0 scoring update.** We rescored 420 past trials across 12 hands. Primary trials covered 52/60 hand–diameter combinations. Supplementary S65 trials brought coverage to 60/60 without affecting official scores.
- **2026-12-16 — Fingertip Active Force guide update.** The guide now covers native Linux workstations, Linux containers, and Windows 11 separately and explains how to distinguish zero force from missing data.
- **2026-12-03 — Spatial Reachability.** Documented how to evaluate kinematic reachability, quasi-static forces and tactile coverage.

<a id="task-guides"></a>

## Documentation

**3 core tasks** measure Enveloping Grasp, Spatial Reachability, and Thumb Opposition. **Fingertip Active Force** is reported separately in newtons (N) and does not contribute to the weighted score.

| Guide | What it measures | Key metrics |
| --- | --- | --- |
| [Enveloping Grasp](https://github.com/xynova-tech/DexDojo/tree/main/Enveloping-Grasp) | Have different dexterous hands grasp spheres of various sizes under the same rules. Assess how well each hand envelops the sphere and how effectively its tactile sensors cover the contact area. | Grasp stability, contact coverage on the sphere’s surface, and the ratio of the effective tactile sensing area to the total tactile sensor area. |
| [Spatial Reachability](https://github.com/xynova-tech/DexDojo/tree/main/Spatial-Reachability) | Roll a sphere with different finger combinations under whole-hand collision constraints. Assess the hand’s ability to translate and reorient the sphere and measure the workspace the sphere can reach. | Reachability (A), reachability quality (Q), simulated statics (G) and thumb–index tactile coverage (H). |
| [Thumb Opposition](https://github.com/xynova-tech/DexDojo/tree/main/Thumb-Opposition) | Measure the collision-free range and workspace of thumb opposition to the fingertips and finger pads of the other four fingers and to the palm. | Reach coverage (50%), quality-weighted workspace (40%) and human likeness (10%). |
| [Fingertip Active Force](https://github.com/xynova-tech/DexDojo/tree/main/Fingertip-Active-Force) | Measure the contact force a fingertip applies to a sphere in a specified direction. | Mean normal contact force (N) during the full-load hold for completed test cases |

[Requirements](#environment) · [Code and data](#entry-points) · [Citation](#citation) · [License](#license)

<a id="quick-start"></a>

## Quick Start

> The package includes guides, videos, and images. Each example runs independently. Get the code, models, and data from the corresponding task project first.

<a id="recalculate"></a>

### Recalculate grasp scores from existing data

This example requires only the Python 3 standard library. From the `Grasp_Coverage` root, check that `examples/` contains both `score_inputs.csv` and `score_status.csv`. Then run the command below.

```bash
python -B scripts/score_palm.py --inputs examples/score_inputs.csv --out ../score_check
```

**Output**　Read the composite score across five diameters in `../score_check/hands.csv`. Use `diameters.csv` for the breakdown by diameter and `trials.csv` for individual grasps. Recalculation uses existing records and requires no physics simulation.

<a id="simulate"></a>

**Simulate a single grasp**

Use the bundled Arc Four model. Set up Isaac Lab using the [simulation setup instructions](Enveloping-Grasp/README.md#readme-1-setup). Run both command blocks in the same Bash session from the `Grasp_Coverage` root.

```bash
hand=examples/arc_four/hand.yaml
work="$PWD/../my_first_run"
python -B -m grasp_coverage inspect --hand "$hand"
python -B -m grasp_coverage --root "$work" prepare --hand "$hand"
```

Open `calibration.html` in the output directory from `prepare`. Check the palm center, finger direction, and placement points. In the same terminal, run a C0 grasp with a 6 cm sphere and verify the trial evidence.

```bash
python -B -m grasp_coverage --root "$work" run --hand "$hand" --batch first --diameter 6 --seat C0
python -B -m grasp_coverage --root "$work" verify --batch first
```

**Output**　Find the results in `../my_first_run/outputs/first/`. A single trial covers one starting point and one sphere diameter. The composite score requires all five diameters.

<a id="thumb-test"></a>

**Evaluate thumb opposition with your URDF**

Prepare the URDF and meshes for a four- or five-finger hand. Open the directory containing `thumb_opposition/` and substitute your URDF path in the command below. This example runs on the CPU with Newton, the backend used for the baseline leaderboard.

```bash
pip install numpy scipy trimesh
pip install newton
python thumb_opposition/evaluate_urdf.py --urdf path/to/hand.urdf --backend newton --device cpu --out result_nw.json
```

**Output**　In `result_nw.json`, check `audit_summary` before reading `score`. Use `k_targets` and `o_targets` to locate missed targets. The total score applies only to Thumb Opposition.

[Spatial Reachability setup and first run](Spatial-Reachability/README.md#readme-2-run) · [Fingertip Active Force setup and commands](Fingertip-Active-Force/README.md#readme-4-setup) · [Fingertip Active Force outputs](Fingertip-Active-Force/README.md#readme-4-outputs)

<a id="environment"></a>

## Requirements

Check joint limits, transmission relationships, and mesh paths in the URDF. For tactile metrics, also check how sensing points or regions are registered to each link.

| Task | Environment and dependencies |
| --- | --- |
| Enveloping Grasp | Offline scoring needs only the Python 3 standard library and bundled CSV files. Simulation requires Isaac Lab, Isaac Sim, PhysX, and a compatible NVIDIA GPU. See [simulation setup](Enveloping-Grasp/README.md#readme-1-setup). |
| Spatial Reachability | Use Bash on Linux and the project’s Python environment. The initial test runs on the CPU. Static support simulation uses Isaac Sim’s bundled Python. See [installation and first run](Spatial-Reachability/README.md#readme-2-run). |
| Thumb Opposition | Run offline with a four- or five-finger hand URDF and its meshes. Install NumPy, SciPy, and Trimesh. Collision detection uses NVIDIA Newton by default. MuJoCo is optional. |
| Fingertip Active Force | Isaac Sim 6.1, an NVIDIA GPU, Python 3.12, and Bash. The current whole-hand scripts run on Linux. On Windows 11, you can inspect models, process reports, or connect to a Linux host via SSH. |

<a id="entry-points"></a>

## Project Structure

The tree shows the DexDojo repository and its four task projects. Demo assets are stored in the corresponding task directories, and source code will be added there as it is released. Code and data paths in the table are relative to each task project root.

```text
.
├── README.md
├── LICENSE
├── assets/dexdojo/
│   ├── dexdojo-logo.svg
│   ├── nav-home.svg
│   ├── nav-quick-start.svg
│   └── nav-task-guides.svg
├── Enveloping-Grasp/
│   ├── README.md
│   └── grasp.gif
├── Spatial-Reachability/
│   ├── README.md
│   └── reach.gif
├── Thumb-Opposition/
│   ├── README.md
│   └── opposition.gif
└── Fingertip-Active-Force/
    ├── README.md
    └── force.gif
```

| Task | Code and data entry points |
| --- | --- |
| Enveloping Grasp | Use `scripts/score_palm.py` for offline recalculation, `python -B -m grasp_coverage` for a single simulation, and `scripts/run420.py` for a full batch. |
| Spatial Reachability | Model profiles are in `robots/metric_profiles/`. Run `experiments/multi_hand_urdf/benchmark.py` for the full kinematic evaluation. See [commands](Spatial-Reachability/README.md#readme-2-kinematics). |
| Thumb Opposition | Use `thumb_opposition/evaluate_urdf.py` to evaluate one hand model and `thumb_opposition/report.py` to generate reports. |
| Fingertip Active Force | Source models are in `assets/source/`, hand-specific launchers in `scripts/`, and batch results in `results/`. |

<a id="citation"></a>

## Citation

If you find DexDojo useful in your research, please consider citing our work.

```bibtex
% Example only. Official citation details are pending.
@misc{dexdojo2026,
  title  = {DexDojo: [Official Title]},
  author = {[Author List]},
  year   = {2026},
  url    = {[Official Project URL]}
}
```

<a id="license"></a>

## License

Released under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
