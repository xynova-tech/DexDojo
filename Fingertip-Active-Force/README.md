[← DexDojo](../README.md) · [全部任务指南](../README.md#task-guides)

# 指尖主动力 · Fingertip Active Force

**Task 4** · [▶ 演示 GIF](force.gif)

在 Isaac Sim / PhysX 中，对指定手指沿目标运动方向施加主动关节力矩，测量指尖接触球体时传递给球体的力。

[快速开始](#readme-4-setup) · [数据结果](#readme-4-outputs) · [任务说明](#readme-4-metrics) · [代码使用说明](#readme-4-code) · [参考文献](#readme-4-refs)

[![指尖主动力](https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Fingertip-Active-Force/force.gif?v=20261225)](force.gif)

<a id="readme-4-setup"></a>

## 快速开始

**运行环境**　Isaac Sim 6.1、NVIDIA GPU 和 Python 3.12。

按平台选择下方的配置步骤。Bash runner 启动 Isaac Sim Kit，执行方向审计和接触力测试，并将配置、时序、日志和结果写入 `results/`。

> 更换 Isaac Sim 版本、驱动或安装路径后，先运行一个工况，检查模型导入、关节状态和接触行为。

<a id="readme-4-linux"></a>

### Linux 原生工作站

在 Linux x86_64、带 NVIDIA GPU 的主机安装兼容驱动，并按 [NVIDIA Isaac Sim 6.1 工作站安装指南](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/installation/install_workstation.html)安装 Isaac Sim。原生安装通常位于 `~/isaacsim`，GUI 入口为 `isaac-sim.sh`；当前 runner 使用 `/isaac-sim` 下的 headless 入口。因此，启动测试前需将 runner 的 Isaac Sim 路径和 Kit 进程预检配置为本机实际安装方式。

```bash
# 解压已下载的 Isaac Sim standalone 包并完成安装配置
mkdir -p "$HOME/isaacsim"
unzip "$HOME/Downloads/isaac-sim-standalone-6.1.0-linux-x86_64.zip" -d "$HOME/isaacsim"
cd "$HOME/isaacsim"
./post_install.sh
```

运行 `./isaac-sim.sh` 可在本机 GUI 中检查模型。批量运行前请关闭 GUI。接下来克隆仓库并安装 runner 依赖。

```bash
mkdir -p "$HOME/work"
cd "$HOME/work"
git clone https://github.com/xynova-tech/DexDojo.git DexDojo
cd DexDojo/Fingertip-Active-Force
python3 -m pip install -r requirements-isaac-host.txt
export ACCEPT_EULA=Y
chmod +x scripts/run_*_isaac.sh
```

配置启动路径和 Kit 进程检查后，从本任务项目目录启动 runner，例如 `./scripts/run_flex2_isaac.sh --max-parallel 5`。汇总图表和仿真数据保存在 `results/`。

<a id="readme-4-container"></a>

### Linux 容器

在 Linux x86_64、带 NVIDIA GPU 的主机安装兼容驱动和 NVIDIA Container Toolkit，参考 [NVIDIA Isaac Sim 6.1 容器安装指南](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/installation/install_container.html)。容器内的 Isaac Sim 根目录为 `/isaac-sim`，`runheadless.sh` 和 `python.sh` 由 NVIDIA Isaac Sim 镜像提供。先在 Linux 主机克隆仓库：

```bash
mkdir -p "$HOME/work"
cd "$HOME/work"
git clone https://github.com/xynova-tech/DexDojo.git DexDojo
cd DexDojo
```

从 DexDojo 仓库根目录启动容器并挂载仓库目录。命令会打开容器内的交互式 shell。

```bash
docker run --rm -it --entrypoint bash --gpus all --network host \
  -e ACCEPT_EULA=Y -e PRIVACY_CONSENT=Y \
  -v "$PWD:/workspace/DexDojo" \
  nvcr.io/nvidia/isaac-sim:6.1.0
```

在容器的 shell 中，进入本任务项目目录，安装依赖并启动 runner。

```bash
cd /workspace/DexDojo/Fingertip-Active-Force
test -x /isaac-sim/runheadless.sh
test -x /isaac-sim/python.sh
python3 -m pip install -r requirements-isaac-host.txt
chmod +x scripts/run_*_isaac.sh
export ACCEPT_EULA=Y
./scripts/run_flex2_isaac.sh --max-parallel 5
```

容器内写入的 `results/` 会保存在挂载的主机仓库目录中。批量运行前检查并关闭同一环境中遗留的 Isaac Sim GUI 或 Kit 进程；runner 的 Kit 启动前检查也应适配当前容器。首次运行或更换版本、驱动时，先用一个工况验证，再提高并行度。

<a id="readme-4-windows"></a>

### Windows 11

Windows 可安装 Isaac Sim 工作站版，用于本地打开 GUI、检查模型和查看 Stage。NVIDIA 的 [Isaac Sim 6.1 系统要求](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/installation/requirements.html)列出 RTX 4080 / 16 GB 显存、32 GB 内存和 50 GB SSD 作为最低参考配置；Windows 10 不在该版本支持范围内。安装步骤见 [NVIDIA 工作站安装指南](https://docs.isaacsim.omniverse.nvidia.com/6.1.0/installation/install_workstation.html)。

```powershell
# 解压 Isaac Sim standalone 到 C:\isaacsim 后
cd C:\isaacsim
.\post_install.bat
```

运行 `.\isaac-sim.bat` 可在本机 GUI 中检查模型。检查后关闭 Isaac Sim，再克隆仓库并配置本地报告环境。

```powershell
New-Item -ItemType Directory -Force D:\work | Out-Null
git clone https://github.com/xynova-tech/DexDojo.git D:\work\DexDojo
cd D:\work\DexDojo\Fingertip-Active-Force
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-isaac-host.txt
```

- **本机运行**　仓库尚未提供 Windows runner。可将启动流程移植到 PowerShell `.ps1` 或其他 Windows 脚本，并调整 Isaac Sim 路径、环境变量、进程检查和 Python 调用。适配后可在本机 Isaac Sim 环境中执行方向审计和接触力测试。
- **远程运行**　通过 SSH 登录 Linux 环境，执行现有的 `.sh` runner。

```powershell
ssh <用户>@<Linux主机>
```

**代码使用说明**　[运行整手工况](#readme-4-run)

<a id="readme-4-outputs"></a>

## 数据结果

评测对象
:   每个工况对应一个手型、一根手指和一个运动方向。

主要指标
:   读取满载保持阶段的平均法向接触力，单位为牛顿（N）。

比较方式
:   按相同手指和方向比较已完成工况。缺失数据不补零，不计入综合榜。

本任务独立报告各工况的指尖力，不计入综合榜。部分模型的 URDF 缺少 `effort` 信息，手型范围与三个核心任务不同。按同一手指和方向比较已完成工况，不设跨手型基线榜单。

### 读取结果

各手型的结果根目录见[模型配置与资源](#readme-4-section6)。每次运行都会在 `force_tests/parallel/` 下新建 `run_<UTC时间>/` 批次目录，保留之前的运行结果。

先查看套件汇总 Markdown 中的审计结果、工况状态和文件路径，再打开相应工况的 JSON 和 CSV。

| 文件 | 用途 |
| --- | --- |
| `suite_summary.json` | 整套运行的机器可读汇总，包含方向审计、工况状态及单工况文件路径 |
| `*_detailed_summary.md` | 人工查看的工况汇总，列出状态、满载法向力、最大合力、接触率及相关文件链接 |
| `cases/.../json/summary.json` | 单工况主要结果：力指标、状态、停止原因、effort 配置和仿真信息 |
| `cases/.../csv/time_series.csv` | 逐步接触力、接触标记、关节位置/速度及驱动数据；具体列随手型 runner 略有差异 |
| `cases/.../csv/contact_reports.jsonl` | PhysX 原始接触报告；runner 启用 Contact Report 时生成 |
| 单工况配置快照、报告、GIF 和日志 | 记录该工况的配置与运行过程，具体文件名和路径由汇总 JSON 中的路径字段给出 |

- **主要字段**　先读取 `full_hold_force_mean_N` 和 `full_hold_force_max_N`。
- **辅助字段**　结合 `max_force_resultant_N` 和 `contact_rate_full_hold` 解释结果。
- **跨手型比较**　部分 suite 汇总使用手型专属字段名，请回到各工况的 `json/summary.json` 核对。完整数据可以记录为 0 N，未完成或缺失的数据不能补作 0 N。

生成的运行结果位于 `.gitignore` 排除的 `results/` 下。需要共享或长期留档时，请按批次目录归档汇总 JSON/Markdown、单工况 JSON/CSV 及相应配置快照。

<a id="readme-4-metrics"></a>

## 任务说明

### 完成条件与力指标

按数据完整性判断工况是否完成。接触率描述接触情况，不设完成门槛。

- **已完成**　`json/summary.json`、`csv/time_series.csv` 等核心文件完整，且时序覆盖配置要求的全部物理步数。数据完整但未发生接触时，记录 `0 N`。
- **未完成**　数据缺失、截断、物理步数不足或 runner 报错。保留未完成状态，不补零。

主要报告值为球体接触法向力，单位为牛顿（**N**）。关节 effort 命令不能代替指尖力测量值。各手型之间没有统一的积分分数。

| 指标 | 含义 | 结果字段 |
| --- | --- | --- |
| 满载保持法向力均值 | 满载保持阶段报告的平均法向接触力；作为各工况的主要比较值 | `full_hold_force_mean_N` |
| 满载保持法向力最大值 | 同一保持阶段采样到的最大法向接触力 | `full_hold_force_max_N` |
| 最大接触合力 | 工况记录到的接触合力最大值，用于查看峰值载荷 | `max_force_resultant_N` |
| 满载接触率 | 满载保持阶段被判定为有效接触的采样比例 | `contact_rate_full_hold` |

具体数据以每工况 `json/summary.json` 和 `csv/time_series.csv` 为准。整手汇总 Markdown 用表格列出各工况结果；部分 runner 的 suite 汇总会使用手型专属字段名，必要时回到单工况 JSON 查看上述原始指标字段。

### 评测方法与配置

<a id="readme-4-section1"></a>

**测量对象**

逐一测试手型支持的手指和运动方向组合，记录主动加载时的**指尖接触力**，用于比较不同手部模型和仿真配置的力输出。

<a id="readme-4-section2"></a>

**测试流程与输出**

所有正式工况都在 Isaac Sim / PhysX 中运行。

- **方向审计**　核对关节正负 effort 与屈曲、伸展、侧摆方向的对应关系。审计通过后才运行接触力工况。
- **主要结果**　读取每个工况在满载保持阶段的法向力数据。结合关节力矩、关节运动、接触率和运行状态解释并核验结果。

<a id="readme-4-section3"></a>

**工况与初始状态**

- **工况定义**　每个工况对应一只手、一个目标手指和一个运动方向，例如 `index_flexion` 或 `thumb_abduction`。仅测试该手型具备独立自由度的方向。
- 场景中以球体作为接触对象。当前通用配置采用 **1 mm 初始表面间隙**，并隔离非目标碰撞；具体球体尺寸、接触几何和初始姿态记录在该工况的配置快照中。
- 初始关节姿态按手型配置和 URDF 限位设置。非目标手指保持其规定初始姿态，未主动加载的关节保持在配置姿态；目标关节的机械限位处理遵循对应 runner 的规则。
- 方向审计失败时，runner 会阻止相应手指的力测试，避免把反向运动误记为目标方向的力输出。

<a id="readme-4-section4"></a>

**控制输入与观测量**

- **动作输入**：runner 选择目标手指、运动方向和主动关节集合，并对这些关节施加 Direct Effort。加载幅值取自该手型 runner 配置的关节力矩上限，来源可能是 URDF 或手型专用数据/换算；加载符号由方向审计确认。加载时间表和物理步长以该 runner 的配置快照为准。
- **主要观测**：球体与目标手指的 PhysX 接触数据，以及目标关节的位置、速度和 effort 命令/读数。逐步时序始终保存；runner 启用 Contact Report 时，还会保存原始接触报告。
- **外部接口**：这是离线仿真评测任务，没有要求被测手接入实时遥操作器、相机或外部控制策略。

<a id="readme-4-section8"></a>

**设计取舍与比较条件**

- 本项目的被测量是球体与目标指尖之间的 PhysX 接触力。关节 effort 是 runner 的驱动输入和力矩约束信息，不能直接替代指尖力结果。
- 满载保持阶段的法向力均值作为主要工况结果；法向力最大值、最大接触合力和接触率保留为辅助解释项。
- 每个手型只运行其模型与 runner 支持的手指/方向组合。关节映射、effort 限值、初始姿态、加载时间表和物理步长按手型配置记录，避免把不同模型差异隐藏在一个假定一致的参数中。
- 方向审计作为力测试前置条件；结果中同时保留状态、停止原因和配置快照，便于区分有效测量、无接触和运行失败。

<a id="readme-4-section10"></a>

### 已知限制

- 结果反映当前 Isaac Sim / PhysX、资产、碰撞几何、求解参数和 runner 配置下的仿真接触力；它们不构成实物手的测力认证。
- 各手型的 URDF effort 值及其 runner 采用的力矩上限来源并不完全相同；报告中的 effort 设定不能一概解释为电机连续额定力矩。
- 可测工况数取决于每个模型暴露的独立关节自由度。模型不支持的方向不生成力值，也不以零值补齐。
- 仓库 README 不固定单一基线数据集或跨手综合分数；每次运行的原始结果和时间戳汇总目录是结果依据。

<a id="readme-4-code"></a>

## 代码使用说明

<a id="readme-4-run"></a>

### 运行整手工况

默认并行度为 5。可用 `--max-parallel` 降低并行度，实际设置应结合 GPU 显存和同机负载。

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

每个 runner 都支持查看参数。以下命令以其中一个 runner 为例。

```bash
./scripts/run_flex2_isaac.sh --help
```

- **执行顺序**　启动器先执行方向审计。审计失败时，跳过对应手指的力工况。每个 Kit 实例只执行一次方向审计或一个力工况，完成后关闭。
- **进度与日志**　总控台约每 5 秒显示进度、活动 Kit 和累计用时。单工况日志记录运行状态和错误详情。

<a id="readme-4-section6"></a>

### 模型配置与资源

当前仓库提供以下整手 `.sh` runner。支持工况数按各手型实际独立自由度计算；结果默认写入各自独立的时间戳批次目录。

| 手型 | 支持工况数 | 启动器 | 默认结果目录 |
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

每只手的上游模型、网格和来源说明位于相应 `assets/source/` 资产包；手型配置、关节映射和 runner 随对应套件保存在 `scripts/`。仿真导入产物保存在 `results/<hand>/isaac_assets/`，不覆盖源 URDF 或网格。

<a id="readme-4-refs"></a>

## 参考文献

<a id="readme-4-section11"></a>

**参考资料与附录**

- 从 URDF 到 Isaac Sim 整手 runner 的适配说明 `docs/urdf_to_isaac_runner_skill.md`
- 整手 runner 启动说明 `scripts/ISAAC_SUITE_LAUNCHERS.md`
- 各手型资产的上游来源、许可证与版本记录：见 `assets/source/<hand>/README.md` 及仓库中的对应来源清单。

[← DexDojo](../README.md) · [全部任务指南](../README.md#task-guides)
