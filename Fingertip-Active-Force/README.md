# Fingertip Active Force

**Task 4** · [▶ Demo](force.gif)

Fingertip Active Force measures the contact force a robotic fingertip applies to a sphere in Isaac Sim / PhysX. Active joint torques drive the selected finger in the specified direction.

[Quick Start](#readme-4-setup) · [Results](#readme-4-outputs) · [Task Description](#readme-4-metrics) · [Code Usage](#readme-4-code) · [References](#readme-4-refs)

<a href="force.gif"><img alt="Play Prima 1 · Index flexion" src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Fingertip-Active-Force/force.gif" width="232"/></a>

<a id="readme-4-setup"></a>

## Quick Start

**Runtime environment**　Isaac Sim 6.1, an NVIDIA GPU, and Python 3.12.

Follow the instructions for your platform. The Bash runners launch Isaac Sim Kit, run direction audits and contact force tests, and write configurations, time series, logs, and results to `results/`.

> After changing the Isaac Sim version, driver, or installation path, run one test case first to verify model import, joint states, and contact behavior.

<a id="readme-4-linux"></a>

### Native Linux workstation

On a Linux x86\_64 host with an NVIDIA GPU, install a compatible driver and follow the [NVIDIA Isaac Sim 6.1 workstation installation guide](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/installation/install_workstation.html) to install Isaac Sim. A native installation typically resides in `~/isaacsim` and uses `isaac-sim.sh` to launch the GUI. The current runners use a headless launcher under `/isaac-sim`. Before starting the tests, configure the runners’ Isaac Sim path and Kit process checks to match your local installation.

```bash
# Extract the downloaded standalone Isaac Sim package and complete the installation setup
mkdir -p "$HOME/isaacsim"
unzip "$HOME/Downloads/isaac-sim-standalone-6.1.0-linux-x86_64.zip" -d "$HOME/isaacsim"
cd "$HOME/isaacsim"
./post_install.sh
```

Run `./isaac-sim.sh` to inspect models in the local GUI. Close the GUI before starting a batch. Then clone the repository and install the runner dependencies.

```bash
mkdir -p "$HOME/work"
cd "$HOME/work"
# Once the project URL is available, replace GITLAB_REPO_URL with the SSH or HTTPS clone URL
git clone GITLAB_REPO_URL DexDojo
cd DexDojo
python3 -m pip install -r requirements-isaac-host.txt
export ACCEPT_EULA=Y
chmod +x scripts/run_*_isaac.sh
```

Once the project URL is available, replace `GITLAB_REPO_URL` with an SSH or HTTPS clone URL accessible to your account.

Configure the launch path and Kit process checks. From the repository root, start a runner with a command such as `./scripts/run_flex2_isaac.sh --max-parallel 5`. The runner saves summary plots and simulation data in `results/`.

<a id="readme-4-container"></a>

### Linux container

On a Linux x86\_64 host with an NVIDIA GPU, install a compatible driver and the NVIDIA Container Toolkit. See the [NVIDIA Isaac Sim 6.1 container installation guide](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/installation/install_container.html). Inside the container, the Isaac Sim root directory is `/isaac-sim`. The NVIDIA Isaac Sim image provides `runheadless.sh` and `python.sh`. First, clone the repository on the Linux host.

```bash
mkdir -p "$HOME/work"
cd "$HOME/work"
# Once the project URL is available, replace GITLAB_REPO_URL with the SSH or HTTPS clone URL
git clone GITLAB_REPO_URL DexDojo
cd DexDojo
```

From the repository root, start the container and mount the project directory. The command opens an interactive shell inside the container.

```bash
docker run --rm -it --entrypoint bash --gpus all --network host \
  -e ACCEPT_EULA=Y -e PRIVACY_CONSENT=Y \
  -v "$PWD:/workspace/DexDojo" \
  nvcr.io/nvidia/isaac-sim:6.1.0
```

In the container shell, go to the repository root, install the dependencies, and start the runner.

```bash
cd /workspace/DexDojo
test -x /isaac-sim/runheadless.sh
test -x /isaac-sim/python.sh
python3 -m pip install -r requirements-isaac-host.txt
chmod +x scripts/run_*_isaac.sh
export ACCEPT_EULA=Y
./scripts/run_flex2_isaac.sh --max-parallel 5
```

Files written to `results/` in the container persist in the mounted repository directory on the host. Before running a batch, check for and close any remaining Isaac Sim GUI or Kit processes in the same environment. Adapt the runner’s pre-launch checks for Kit to the current container as well. On the first run or after a version or driver change, validate one test case before increasing parallelism.

<a id="readme-4-windows"></a>

### Windows 11

You can install the workstation version of Isaac Sim on Windows to open the GUI locally, inspect models, and view the Stage. NVIDIA’s [Isaac Sim 6.1 system requirements](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/installation/requirements.html) list an RTX 4080 with 16 GB of VRAM, 32 GB of RAM, and a 50 GB SSD as the minimum reference configuration. This version does not support Windows 10. For installation instructions, see the [NVIDIA workstation installation guide](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/installation/install_workstation.html).

```powershell
# After extracting the standalone Isaac Sim package to C:\isaacsim
cd C:\isaacsim
.\post_install.bat
```

Run `.\isaac-sim.bat` to inspect models in the local GUI. Close Isaac Sim when you finish. Then clone the repository and set up the local reporting environment.

```powershell
New-Item -ItemType Directory -Force D:\work | Out-Null
# Once the project URL is available, replace GITLAB_REPO_URL with the SSH or HTTPS clone URL
git clone GITLAB_REPO_URL D:\work\DexDojo
cd D:\work\DexDojo
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-isaac-host.txt
```

Replace the `GITLAB_REPO_URL` placeholder once the project URL is available. The current `.sh` runners use Bash and Linux paths, so Windows PowerShell cannot run them directly.

- **Run locally.** The repository does not yet include Windows runners. Port the launch procedure to PowerShell `.ps1` files or other Windows scripts. Adapt the Isaac Sim paths, environment variables, process checks, and Python calls. You can then run direction audits and contact force tests in your local Isaac Sim installation.
- **Run remotely.** Connect to a Linux host over SSH and use the existing `.sh` runners.

```powershell
ssh <user>@<Linux-host>
```

**Code Usage**　[Run whole-hand tests](#readme-4-run)

<a id="readme-4-outputs"></a>

## Results

Test scope
:   Each case tests one hand model, one finger, and one direction of motion.

Key metrics
:   Mean normal contact force during the full-load hold, in newtons (N).

How to compare
:   Match fingers and directions across completed cases. Never fill missing data with zeros. Force is excluded from the overall score.

This task reports force by test case and does not contribute to the overall leaderboard. Some URDFs lack `effort` data, so the hands differ from those in the three core tasks. Compare completed cases for the same finger and direction. There is no cross-hand baseline ranking.

### Read the results

The [model configuration table](#readme-4-section6) lists the results root for each hand. Under `force_tests/parallel/`, each run creates a new `run_<UTC-timestamp>/` batch directory and preserves previous runs.

Start with the suite summary in Markdown. Check the audit results, case statuses, and file paths, then open the JSON and CSV files for the relevant case.

| File | Purpose |
| --- | --- |
| `suite_summary.json` | Machine-readable summary of the entire suite run, including the direction audit, case statuses, and paths to individual case files |
| `*_detailed_summary.md` | Human-readable summary of test cases with statuses, normal forces at full load, maximum resultant forces, contact rates, and links to related files |
| `cases/.../json/summary.json` | Primary results for one test case, including force metrics, status, stop reason, effort settings, and simulation information |
| `cases/.../csv/time_series.csv` | Per-step contact forces, contact flags, joint positions and velocities, and actuation data. Columns vary slightly across hand-specific runners. |
| `cases/.../csv/contact_reports.jsonl` | Raw PhysX contact reports, generated when the runner enables Contact Report |
| Configuration snapshot, report, GIF, and log for each case | Document the configuration and execution of the case. The path fields in the summary JSON specify the exact file names and paths. |

- **Primary fields.** Read `full_hold_force_mean_N` and `full_hold_force_max_N` first.
- **Supporting fields.** Use `max_force_resultant_N` and `contact_rate_full_hold` for context.
- **Comparing hands.** Some suite summaries use hand-specific field names. Check `json/summary.json` for each case. Complete data may include a recorded force of 0 N. Do not assign 0 N to incomplete or missing data.

Generated results are stored in `results/`, which is excluded by `.gitignore`. For sharing or long-term retention, archive the summary JSON and Markdown files, individual case JSON and CSV files, and corresponding configuration snapshots by batch directory.

<a id="readme-4-metrics"></a>

## Task Description

### Completion criteria and force metrics

Completion depends on data integrity. Contact rate describes how often contact occurs. There is no minimum contact rate for completion.

- **Complete.** Core outputs, including `json/summary.json` and `csv/time_series.csv`, are complete, and the time series covers all configured physics steps. Record `0 N` if no contact occurs in a complete case.
- **Incomplete.** Data are missing or truncated, the step count falls short, or the runner reports an error. Keep the incomplete status and leave missing values unfilled.

The primary measurement is the normal contact force on the sphere in newtons (**N**). Joint effort commands cannot substitute for fingertip force measurements. There is no unified score across hand models.

| Metric | Definition | Result field |
| --- | --- | --- |
| Mean normal force during the full-load hold | Average normal contact force reported during the full-load hold, used as the primary value for comparing test cases | `full_hold_force_mean_N` |
| Maximum normal force during the full-load hold | Highest normal contact force sampled during the same hold phase | `full_hold_force_max_N` |
| Maximum resultant contact force | Highest resultant contact force recorded over the test case, used to assess peak load | `max_force_resultant_N` |
| Full-load contact rate | Proportion of samples classified as valid contact during the full-load hold | `contact_rate_full_hold` |

Use `json/summary.json` and `csv/time_series.csv` for each test case as the authoritative data sources. The whole-hand Markdown summary lists the results for each case in a table. Some runners use hand-specific field names in their suite summaries. Refer to the individual case JSON file for the original metric fields listed above when needed.

### Methods and Configuration

<a id="readme-4-section1"></a>

**What the test measures**

Test each combination of finger and direction supported by the hand. Record the **fingertip contact force** under active loading to compare force output across hand models and simulation configurations.

<a id="readme-4-section2"></a>

**Test procedure and outputs**

All official test cases run in Isaac Sim / PhysX.

- **Direction audit.** Check how positive and negative joint effort map to flexion, extension, and lateral motion. Run contact force tests only after the audit passes.
- **Primary output.** Read the normal force measurements during the full-load hold for each case. Use joint torque, joint motion, contact rate, and run status to interpret and verify the measurements.

<a id="readme-4-section3"></a>

**Test cases and initial conditions**

- **Test case.** Each case specifies a hand, a target finger, and a direction, such as `index_flexion` or `thumb_abduction`. Test only directions for which the hand has an independent degree of freedom.
- The contact object is a sphere. The current common configuration sets an **initial surface gap of 1 mm** and isolates non-target collisions. The configuration snapshot for each case records the sphere dimensions, contact geometry, and initial pose.
- Initial joint positions follow the hand configuration and URDF limits. Non-target fingers remain in their prescribed initial poses, and joints without active loading remain at their configured positions. The corresponding runner determines how to handle mechanical limits on the target joints.
- If the direction audit fails, the runner blocks force tests for the affected finger. This prevents the system from attributing force generated by reverse motion to the target direction.

<a id="readme-4-section4"></a>

**Control inputs and observations**

- **Action inputs.** The runner applies Direct Effort to the active joints for the selected finger and direction. The torque limits come from the URDF or hand-specific data or conversions. The direction audit determines the sign. See the configuration snapshot for the loading schedule and physics time step.
- **Primary observations.** The simulation records PhysX contact data between the sphere and the target finger, along with the positions, velocities, effort commands, and effort readings of the target joints. The per-step time series is always saved. When the runner enables Contact Report, it also saves the raw contact reports.
- **External interfaces.** This offline simulation benchmark requires no connection between the hand under test and a real-time teleoperation device, camera, or external control policy.

<a id="readme-4-section8"></a>

**Design choices and comparison criteria**

- The measured quantity is the PhysX contact force between the sphere and the target fingertip. Joint effort provides the runner’s actuation input and torque constraint information. It cannot serve as a direct substitute for measured fingertip force.
- The mean normal force during the full-load hold is the primary result for each test case. The maximum normal force, maximum resultant contact force, and contact rate provide additional context.
- Each hand runs only the finger and direction combinations supported by its model and runner. Joint mappings, effort limits, initial poses, loading schedules, and physics time steps are recorded per hand configuration so that an assumption of uniform parameters does not obscure differences between models.
- The direction audit is a prerequisite for force testing. Results include the status, stop reason, and configuration snapshot to help distinguish valid measurements, cases without contact, and failed runs.

<a id="readme-4-section10"></a>

### Known limitations

- The results reflect simulated contact forces for the current Isaac Sim / PhysX environment, assets, collision geometry, solver parameters, and runner configuration. They do not certify the force output of a physical hand.
- Sources for URDF effort values and runner torque limits vary by hand. An effort setting does not necessarily represent a motor’s continuous rated torque.
- The number of testable cases depends on the independent joint degrees of freedom exposed by each model. Unsupported directions produce no force values and are never filled in with zeros.
- The repository README specifies no single fixed baseline dataset or composite score across hands. The raw results and timestamped summary directory for each run serve as the basis for that run’s results.

<a id="readme-4-code"></a>

## Code Usage

<a id="readme-4-run"></a>

### Run whole-hand tests

The default parallelism is 5. Use `--max-parallel` to reduce it based on available GPU memory and concurrent workloads.

```bash
./scripts/run_ability_hand_isaac.sh --max-parallel 5
./scripts/run_agibot_omnihand_o10_isaac.sh --max-parallel 5
./scripts/run_dclaw_isaac.sh --max-parallel 5
./scripts/run_dex5_isaac.sh --max-parallel 5
./scripts/run_flex2_isaac.sh --max-parallel 5
./scripts/run_leap_hand_isaac.sh --max-parallel 5
./scripts/run_linkerhand_l20_isaac.sh --max-parallel 5
./scripts/run_linkerhand_o20_isaac.sh --max-parallel 5
./scripts/run_orcahand_isaac.sh --max-parallel 5
./scripts/run_prima1_isaac.sh --max-parallel 5
./scripts/run_shadowhand_isaac.sh --max-parallel 5
./scripts/run_sharpa_isaac.sh --max-parallel 5
./scripts/run_wuji_isaac.sh --max-parallel 5
./scripts/run_xhand1_pro_isaac.sh --max-parallel 5
```

Each runner lists its parameters through its help option. The command below shows one example.

```bash
./scripts/run_flex2_isaac.sh --help
```

- **Execution order.** The launcher runs the direction audit first. If it fails, the launcher skips force tests for the affected finger. Each Kit instance runs one audit or one force test case and then shuts down.
- **Progress and logs.** The main console shows progress, active Kit instances, and elapsed time approximately every 5 seconds. Each case log records status and error details.

<a id="readme-4-section6"></a>

### Model configuration and assets

The repository currently provides the following whole-hand `.sh` runners. The number of supported test cases depends on each hand’s actual independent degrees of freedom. By default, each runner writes results to its own timestamped batch directory.

| Hand model | Supported test cases | Launcher | Default results directory |
| --- | --- | --- | --- |
| PSYONIC Ability Hand | 11 | `run_ability_hand_isaac.sh` | `results/ability_hand/force_tests/parallel/` |
| AgiBot OmniHand O10 | 14 | `run_agibot_omnihand_o10_isaac.sh` | `results/agibot_omnihand_o10/force_tests/parallel/` |
| D'Claw | 9 | `run_dclaw_isaac.sh` | `results/dclaw/force_tests/parallel/` |
| Unitree Dex5-1 | 15 | `run_dex5_isaac.sh` | `results/dex5/force_tests/parallel/` |
| Flex 2 | 10 | `run_flex2_isaac.sh` | `results/flex2/force_tests/parallel/` |
| LEAP Hand (V1) | 12 | `run_leap_hand_isaac.sh` | `results/leap_hand/force_tests/parallel/` |
| Linker Hand L20 | 15 | `run_linkerhand_l20_isaac.sh` | `results/linkerhand_l20/force_tests/parallel/` |
| LinkerHand O20 | 15 | `run_linkerhand_o20_isaac.sh` | `results/linkerhand_o20/force_tests/parallel/` |
| ORCA Hand | 15 | `run_orcahand_isaac.sh` | `results/orcahand/force_tests/parallel/` |
| Prima 1 | 15 | `run_prima1_isaac.sh` | `results/prima1/force_tests/parallel/` |
| Shadow Dexterous Hand | 15 | `run_shadowhand_isaac.sh` | `results/shadowhand/force_tests/parallel/` |
| SHARPA | 15 | `run_sharpa_isaac.sh` | `results/sharpa/force_tests/parallel/` |
| Wuji Hand 2.1 | 15 | `run_wuji_isaac.sh` | `results/wuji/force_tests/parallel/` |
| XHAND 1 Pro | 15 | `run_xhand1_pro_isaac.sh` | `results/xhand1_pro/force_tests/parallel/` |

Each hand’s `assets/source/` package contains the upstream model, meshes, and source information. The corresponding suite in `scripts/` includes the hand configuration, joint mappings, and runner. Simulation import artifacts are saved in `results/<hand>/isaac_assets/` without overwriting the source URDF or meshes.

<a id="readme-4-refs"></a>

## References

<a id="readme-4-section11"></a>

**References and appendices**

- Adapting a URDF model to an Isaac Sim whole-hand runner `docs/urdf_to_isaac_runner_skill.md`
- Launching whole-hand runners `scripts/ISAAC_SUITE_LAUNCHERS.md`
- For the upstream sources, licenses, and version history of each hand’s assets, see `assets/source/<hand>/README.md` and the corresponding source manifest in the repository.
