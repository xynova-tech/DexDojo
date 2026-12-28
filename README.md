<p align="center">
  <img src="assets/dexdojo/dexdojo-logo.svg" width="304" alt="DexDojo">
</p>

<h2 align="center">灵巧手操作能力评测基准</h2>

<p align="center">
  <a href="https://dexdojo.ai/"><img src="assets/dexdojo/nav-home.svg" width="116" height="30" alt="官网主页"></a>
  <a href="#task-guides"><img src="assets/dexdojo/nav-task-guides.svg" width="116" height="30" alt="任务文档"></a>
  <a href="#quick-start"><img src="assets/dexdojo/nav-quick-start.svg" width="116" height="30" alt="快速开始"></a>
</p>

**DexDojo 是面向灵巧手开发者的公共评测基准。** 通过统一的评测任务、量化指标和可复现的评测流程，帮助开发者直观比较不同灵巧手的操作能力，了解各自的性能优势与局限，为灵巧手选型、设计优化和算法开发提供参考。

<table width="100%">
<tr>
<td width="25%" align="center" valign="top">
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Enveloping-Grasp"><img src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Enveloping-Grasp/grasp.gif?v=20261225" width="170" alt="包络抓握"></a><br>
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Enveloping-Grasp"><strong>包络抓握</strong></a><br>
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Enveloping-Grasp">▶ 包络抓握</a>
</td>
<td width="25%" align="center" valign="top">
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Spatial-Reachability"><img src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Spatial-Reachability/reach.gif?v=20261225" width="170" alt="空间可达"></a><br>
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Spatial-Reachability"><strong>空间可达</strong></a><br>
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Spatial-Reachability">▶ 掌内滚球</a>
</td>
<td width="25%" align="center" valign="top">
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Thumb-Opposition"><img src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Thumb-Opposition/opposition.gif?v=20261225" width="170" alt="拇指对合"></a><br>
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Thumb-Opposition"><strong>拇指对合</strong></a><br>
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Thumb-Opposition">▶ 拇指对合</a>
</td>
<td width="25%" align="center" valign="top">
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Fingertip-Active-Force"><img src="https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Fingertip-Active-Force/force.gif?v=20261225" width="170" alt="指尖主动力"></a><br>
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Fingertip-Active-Force"><strong>指尖主动力</strong></a><br>
  <a href="https://github.com/xynova-tech/DexDojo/tree/main/Fingertip-Active-Force">▶ 食指屈曲</a>
</td>
</tr>
</table>

<a id="updates"></a>

## 更新动态

- **2026-12-28 — 空间可达指南更新。** 新增[空间可达基线](Spatial-Reachability/README.md#readme-2-baseline)及运动学、静态支撑与触觉覆盖明细，补充安装命令和拇食滚球示例。
- **2026-12-18 — 包络抓握 2.5.0 评分更新。** 按新规则复算了 12 款灵巧手的 420 次历史试验。主测覆盖 52/60 个手型与球径组合，加入 S65 补测后覆盖 60/60。补测不计入正式得分。
- **2026-12-16 — 指尖主动力指南更新。** 分别说明 Linux 原生工作站、Linux 容器和 Windows 11 的使用方法，并说明如何区分零力值与缺失数据。
- **2026-12-03 — 空间可达评测。** 记录了运动学可达性、准静态受力与触觉覆盖的评测方法。

<a id="task-guides"></a>

## 任务文档

**3 项核心任务**分别评测包络抓握、空间可达和拇指对合。**指尖主动力**是独立参考指标，以牛顿（N）计，不计入加权总分。

| 任务指南 | 评测内容 | 主要指标 |
| --- | --- | --- |
| [包络抓握 · Enveloping Grasp](https://github.com/xynova-tech/DexDojo/tree/main/Enveloping-Grasp) | 控制不同灵巧手在相同规则下抓取不同尺寸的球，评估灵巧手对球体的包络效果与触觉传感器覆盖的效果。 | 抓取稳定性、球面接触范围、触觉有效区域与触觉传感器面积的占比。 |
| [空间可达 · Spatial Reachability](https://github.com/xynova-tech/DexDojo/tree/main/Spatial-Reachability) | 在全手碰撞约束下，采用不同手指组合滚动球体，评估灵巧手对球体的平移与姿态重定向能力及其空间可达范围。 | 可达性 A、可达质量 Q、仿真静力学 G 和拇食触觉 H。 |
| [拇指对合 · Thumb Opposition](https://github.com/xynova-tech/DexDojo/tree/main/Thumb-Opposition) | 评测拇指与其余四指的指尖、指腹及掌部之间的无碰撞对掌可达范围与操作空间。 | 可达覆盖（50%）、质量加权工作空间（40%）和人手仿生（10%）。 |
| [指尖主动力 · Fingertip Active Force](https://github.com/xynova-tech/DexDojo/tree/main/Fingertip-Active-Force) | 测量指尖沿指定方向主动施力时传递给球体的接触力。 | 已完成工况在满载保持阶段的平均法向接触力（N） |

[环境与依赖](#environment) · [代码与数据](#entry-points) · [引用](#citation) · [许可证](#license)

<a id="quick-start"></a>

## 快速开始

> 本仓库包含中文指南和演示 GIF。各任务源码、模型和数据将在后续上传到对应任务项目目录。

<a id="recalculate"></a>

### 用已有数据复算包络抓握得分

只需 Python 3 标准库。在 `Grasp_Coverage` 根目录下，确认 `examples/` 中有 `score_inputs.csv` 和 `score_status.csv`，然后运行以下命令。

```bash
python -B scripts/score_palm.py --inputs examples/score_inputs.csv --out ../score_check
```

**输出**　`../score_check/hands.csv` 包含五档综合分。按球径和试次追溯结果时，分别查看 `diameters.csv` 和 `trials.csv`。复算使用已有记录，无需启动物理仿真。

<a id="simulate"></a>

**在仿真中运行一次抓握**

使用随附的 Arc Four 模型。按[仿真环境说明](Enveloping-Grasp/README.md#readme-1-setup)配置 Isaac Lab。在 `Grasp_Coverage` 根目录打开 Bash，在同一会话中执行两组命令。

```bash
hand=examples/arc_four/hand.yaml
work="$PWD/../my_first_run"
python -B -m grasp_coverage inspect --hand "$hand"
python -B -m grasp_coverage --root "$work" prepare --hand "$hand"
```

打开 `prepare` 输出目录中的 `calibration.html`，核对掌心、指向和点位。在同一终端用 6 cm 球执行 C0 抓取，再核验试次证据。

```bash
python -B -m grasp_coverage --root "$work" run --hand "$hand" --batch first --diameter 6 --seat C0
python -B -m grasp_coverage --root "$work" verify --batch first
```

**输出**　结果保存在 `../my_first_run/outputs/first/`。单次仿真只覆盖一个起点和一种球径，无法据此计算五档综合分。

<a id="thumb-test"></a>

**用自己的 URDF 评测拇指对合**

准备四指手或五指手的 URDF 和配套网格。进入包含 `thumb_opposition/` 的目录，将命令中的示例路径替换为实际路径。示例在 CPU 上运行，使用与基线榜单相同的 Newton 后端。

```bash
pip install numpy scipy trimesh
pip install newton
python thumb_opposition/evaluate_urdf.py --urdf path/to/hand.urdf --backend newton --device cpu --out result_nw.json
```

**输出**　打开 `result_nw.json`，先检查 `audit_summary`，再读取 `score`。通过 `k_targets` 和 `o_targets` 定位未达标的靶点。总分仅适用于拇指对合。

[空间可达安装与首次运行](Spatial-Reachability/README.md#readme-2-run) · [指尖主动力运行环境与命令](Fingertip-Active-Force/README.md#readme-4-setup) · [指尖主动力输出文件](Fingertip-Active-Force/README.md#readme-4-outputs)

<a id="environment"></a>

## 环境与依赖

检查 URDF 中的关节限位、传动关系和网格路径。计算触觉指标时，还需核对感应点或感应区域与连杆的配准关系。

| 任务 | 环境与依赖 |
| --- | --- |
| 包络抓握 · Enveloping Grasp | 离线复算只需 Python 3 标准库和随包 CSV。仿真需要 Isaac Lab、Isaac Sim、PhysX 和兼容的 NVIDIA GPU。见[仿真环境说明](Enveloping-Grasp/README.md#readme-1-setup)。 |
| 空间可达 · Spatial Reachability | 在 Linux 下使用 Bash 和项目 Python 环境。首次试跑仅需 CPU，静态支撑仿真使用 Isaac Sim 自带的 Python。参见[安装与首次运行](Spatial-Reachability/README.md#readme-2-run)。 |
| 拇指对合 · Thumb Opposition | 使用带网格的四指或五指手 URDF 离线计算。安装 NumPy、SciPy、Trimesh，碰撞后端默认为 NVIDIA Newton，也可用 MuJoCo。 |
| 指尖主动力 · Fingertip Active Force | Isaac Sim 6.1、NVIDIA GPU、Python 3.12 和 Bash。现有整手脚本在 Linux 下执行。Windows 11 可用于模型检查和报告处理，也可通过 SSH 连接 Linux 主机。 |

<a id="entry-points"></a>

## 项目结构与代码入口

目录树展示中文总览与四个任务项目的结构。各任务的演示资源位于对应项目目录中，后续源码也上传到对应项目目录。下表中的代码和数据路径均相对于各任务项目目录。

```text
.
├── README.md
├── LICENSE
├── assets/dexdojo/
│   ├── dexdojo-logo.svg
│   ├── leaderboard-preview.svg
│   ├── nav-home.svg
│   ├── nav-leaderboard.svg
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

| 任务 | 代码与数据入口 |
| --- | --- |
| 包络抓握 · Enveloping Grasp | `scripts/score_palm.py` 用于离线复算，`python -B -m grasp_coverage` 用于单次仿真，`scripts/run420.py` 用于正式批次。 |
| 空间可达 · Spatial Reachability | `robots/metric_profiles/` 存放模型配置。`experiments/multi_hand_urdf/benchmark.py` 用于正式运动学评测。参见[运行命令](Spatial-Reachability/README.md#readme-2-kinematics)。 |
| 拇指对合 · Thumb Opposition | `thumb_opposition/evaluate_urdf.py` 用于评测单个手部模型，`thumb_opposition/report.py` 用于生成报告。 |
| 指尖主动力 · Fingertip Active Force | `assets/source/` 存放源模型，`scripts/` 包含各手型的启动脚本，`results/` 保存分批次的运行结果。 |

<a id="citation"></a>

## 引用

如果 DexDojo 对你的研究有所帮助，欢迎引用本项目。

正式引用信息将在后续发布。

<a id="license"></a>

## 许可证

基于 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) 开源。
