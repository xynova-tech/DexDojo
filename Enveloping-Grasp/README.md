[← DexDojo](../README.md) · [全部任务指南](../README.md#task-guides)

# 包络抓握 · Enveloping Grasp

**Task 1** · `Grasp_Coverage` · **工程版 2.5.0** · [▶ 演示 GIF](grasp.gif)

包络抓握评测适用于具有掌面和可驱动指链的灵巧手。仿真中固定手腕，改变覆膜球的直径和起始位置，测量抓握稳定性、接触面积和触觉区域覆盖程度。

[快速开始](#readme-1-run) · [数据结果](#baseline) · [任务说明](#readme-1-score) · [代码使用说明](#readme-1-code) · [参考文献](#readme-1-refs)

[![包络抓握](https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Enveloping-Grasp/grasp.gif?v=20261225)](grasp.gif)

<a id="readme-1-run"></a>

## 🚀 快速开始

在解压后的 `Grasp_Coverage` 根目录运行命令。仿真示例使用 Linux Bash。只需核对历史得分时，执行[离线复算](#offline)即可。

<a id="offline"></a>

### 离线复算历史得分

```bash
python -B scripts/score_palm.py --inputs examples/score_inputs.csv --out ../score_check
```

运行此命令只需 Python 3 标准库。Windows 下可将 `python` 替换为 `py -3`。脚本从输入文件所在目录读取 `score_status.csv`，按手型、球径和点位核对成功记录。复算不启动物理仿真。

**输出**　结果写入 `../score_check`。先查看 `hands.csv`，再按需查看 `diameters.csv` 和 `trials.csv`。

<a id="readme-1-section1"></a>

### 运行方式

| 操作 | 运行入口 | 依赖项 |
| --- | --- | --- |
| 用随包数据核对 12 款手的得分 | [离线复算](#offline) | Python 标准库和随包两张 CSV |
| 验证单次抓取 | [单次仿真](#single) | Isaac Lab 环境和随包 Arc Four 样机 |
| 比较 12 款手的完整表现 | [420 次正式评测](#benchmark) | Isaac Lab、配套资源包及三组授权输入 |
| 回放指定的 60 个工况 | [指定点演示](#demo) | 同上，生成视频另需 RTX 和 FFmpeg |

每款手共执行 **35 次试验**。其中 30 次主测决定正式得分，5 次 S65 补测单独报告。

[基线结果](#baseline)分别列出两种口径的手型与球径组合覆盖数。历史主测覆盖 **52/60** 个组合，计入补测后覆盖 **60/60** 个组合。

**代码使用说明**　[单次仿真](#single) · [批量评测](#benchmark) · [输出文件](#readme-1-outputs)

<a id="baseline"></a>

## 📊 数据结果

评测对象
:   12 款灵巧手，5 档球径，420 次历史仿真。

主要指标
:   六点主测成功率、平均掌面归一化接触占比 C、平均触觉覆盖 P。

比较方式
:   有触觉布局的 7 款手看五档综合分。全部 12 款手可比较平均 C。

### 主测与补测概览

以下结果来自 420 次历史仿真，按 2.5.0 规则复算。

- **默认 `auto` 模式**　405 次使用 GMC-2.0，15 次匹配预先标定的配置。下表报告整个自动模式的表现。
- **`uniform` 对照**　只使用 GMC-2.0，需单独运行。

| 范围 | 通过次数 | 点位通过率 | 覆盖组合 |
| --- | --- | --- | --- |
| 六点主测 | 114 / 360 | 31.67% | 52 / 60 |
| S65 补测 | 35 / 60 | 58.33% | 35 / 60 |
| 全部点位 | 149 / 420 | 35.48% | 60 / 60 |

仅靠 S65 补齐的 8 个组合为 PSYONIC Ability Hand 的 7 cm、Allegro Hand 的 4 和 6 cm、BrainCo Revo 2 的 8 cm，以及 ORCA Hand 和 XHAND1 Pro-U 各自的 7 和 8 cm。主测覆盖率为 86.67%。

两张榜单均只统计六点主测。平均 C 和平均 P 按各手型所有成功主测逐次等权计算，不乘成功率。

### 带触觉布局的手型综合排名（7 款）

按五档综合分从高到低排列。综合分按[五档评分公式](#readme-1-formula)计入各档主测成功率。

| 排名 | 手型 | 主测通过次数 | 主测覆盖球径 | 平均 C | 平均 P | 五档综合分 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Prima 1 | 18 / 30 | 5 / 5 | 11.4385% | 24.6523% | **10.0344** |
| 2 | Sharpa Wave | 14 / 30 | 5 / 5 | 9.1659% | 33.5140% | **8.8224** |
| 3 | Allegro Hand | 8 / 30 | 3 / 5 | 8.9589% | 46.0941% | **6.3501** |
| 4 | Shadow Dexterous Hand | 8 / 30 | 5 / 5 | 10.2572% | 31.6193% | **5.0139** |
| 5 | Flex 2 | 7 / 30 | 5 / 5 | 8.3081% | 26.3659% | **3.6239** |
| 6 | PSYONIC Ability Hand | 7 / 30 | 4 / 5 | 6.2423% | 16.5372% | **2.4174** |
| 7 | ORCA Hand | 4 / 30 | 3 / 5 | 11.9664% | 23.2989% | **2.1999** |

### 全部手型的 C 单项排名（12 款）

按成功抓取时的平均掌面归一化接触占比 C 从高到低排列，包含未提供触觉布局的手型。

| 排名 | 手型 | 主测通过次数 | 主测成功率 | 主测覆盖球径 | 平均 C |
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

按 [离线复算步骤](#offline) 复算后，可在 `hands.csv` 中核对五档综合分。在 `trials.csv` 中筛选“主测”，按手型分别对“计分接触项”和“几何P”求平均，即可核对两张榜单中的平均 C 和平均 P。

<a id="readme-1-score"></a>

## 📐 任务说明

### 通过条件与评分

#### 单次通过条件

每个点位只执行一次物理试验。以下条件必须同时满足。

| 判据 | 通过条件 |
| --- | --- |
| 时间与稳定性 | 30 s 仿真预算内完成抓握和持稳（120 Hz 下最多 3,600 步，含持稳的 60 步）。撤支撑后连续记录 0.5 s（60 帧），球心相对撤支撑时的最大三维位移 **严格小于 5 mm**。 |
| 力与接触安全 | 指端峰值法向力 ≤ 5 N，膜压缩量在 0 至 3 mm 之间，刚性几何最小分离距离 ≥ 0。 |
| 关节与碰撞 | 满足模型关节位置和速度限制，通过自碰撞与刚核安全检查。 |
| 指端姿态 | 闭合至持稳期间，任一指端相对贴掌球心的径向回撤不得超过 6 mm，非对掌指沿指向轴的上抬也不得超过 6 mm。两项均相对此前最小值计算。 |

物理失败与姿态拦截均计为失败。未计划和未完成的试次分别列出。位移、峰值力、仿真步数等记录用于验收和排查，通过门槛后不再额外加减分。

#### 通过试次的接触指标 C 和 P

持稳时只计绝对法向力 **大于 0.1 N** 的接触。每帧将接触估计为球冠，在 32,768 个近似等面积球面采样点上合并、去重。同一网格单元在每帧中最多计一次，跨帧分别计数，计数单位为“格次”。

| 量 | 定义 | 用途 |
| --- | --- | --- |
| 原始球面覆盖 C3 | 60 帧接触格次总数 ÷ (60 × 32,768) | `c` 或 `results.csv` 的 `C`，表示平均球面占比 |
| 计分接触项 C | $`C=\min(1,4\pi r^2 C_3/A_{\rm palm})`$ | `c_score`，用全手平均接触面积除以中性位掌部碰撞几何的投影并集面积，逐次限幅 |
| 几何触觉覆盖 P | 同一接触斑中命中对应连杆感应区域的格次 ÷ 全部接触格次 | `p`，接触无感应区的连杆也计入分母 |

$`r`$ 为球外半径。C 和 P 均为 0 至 1 的无量纲比例。成功点的单次质量分为 $`100(0.6C+0.4P)`$。

<a id="readme-1-formula"></a>

#### 五档正式评分

每个球径 $`i`$ 只看 **C0、P1、P2、P3、P4、P5**。令 $`R_i=n_i/6`$，其中 $`n_i`$ 为主测通过点数。对该档通过点分别取计分接触项和几何触觉覆盖的算术平均，得到 $`\overline C_i`$ 和 $`\overline P_i`$。

```math
S_{\mathrm{final}}=\frac{100}{5}\sum_{i=1}^{5}
R_i\left(0.6\overline C_i+0.4\overline P_i\right)
```

- **整档失败**时，成功点均值留空，该档贡献为零。
- **部分通过示例**。若 2 个点通过、平均 C 为 0.30、平均 P 为 0.50 时，该档得分为 12.6667，对五档总分贡献 2.5333 分。
- **缺测**时，某档六个主测点的结果不完整，则该档不评分。五档主测结果不完整，则不计算最终分。若整只手未提供触觉布局，保留成功率和有效 C，P 与综合分留空。
- **评分文件** `hands.csv` 和 `all_points_five_sizes.csv` 中的有效 C 为五档 $`R_i\overline C_i`$ 的均值，有效 P 同理。综合分可直接用 $`60\times\text{有效 C}+40\times\text{有效 P}`$ 核对。两项已经包含成功率。
- **组合覆盖**按手型和球径去重。六点中任一点通过即算主测覆盖。加入 S65 后另算并集覆盖。S65 的通过、失败或缺测均不改变正式评分。

### 评测方法与配置

<a id="readme-1-section2"></a>

**评测范围**

外部支撑先将球贴在竖直的手掌上。手指闭合并接触球体，开始承重后撤去支撑。

- **抓握稳定性**　改变球径和掌内起始位置，检查灵巧手能否在重力下独立托住球。
- **接触面积**　测量持稳时掌部和手指覆盖的球面面积，并与该手的掌面面积比较。
- **触觉覆盖**　计算每个接触斑中落在对应指节或掌部感应区域内的比例。

评测范围为掌内包覆和短时静态持稳。没有触觉布局的手仍可评测抓握稳定性和接触面积。桌面拾取、机械臂接近、腕部补偿、主动转球和受扰恢复均不在评测范围内。

<a id="readme-1-section4"></a>

**抓握场景与起点**

#### 工位、对象和动作

| 阶段 | 场景与约束 |
| --- | --- |
| 初始 | 固定基座与手腕，掌面法向垂直于重力方向，手指朝上。按模型中性位检查手指、关节和进球通道。 |
| 贴掌 | 将球沿所选点位对应的射线送至掌面，提供临时支撑。点位定义接近路径，球心与掌面的距离为一个球半径。 |
| 闭合 | 各指按接触和关节行程依次推进指根、指腹、指尖，建立预载。控制器检查承重条件，超时仍未满足则记录失败。 |
| 持稳 | 撤去支撑，以这一刻的球心为位移参考。球在重力下自由运动，记录 60 帧接触与位姿。 |

标准球外径为 **4、5、6、7、8 cm**。外层等效膜厚 3 mm，刚度 1,500 N/m，阻尼 40 N·s/m，刚核半径为外半径减膜厚。密度 1,000 kg/m³，摩擦系数 0.5，恢复系数 0.05，重力沿世界 −Z 轴，大小 9.81 m/s²。球径变化时质量随体积变化。

#### 掌心和起点

以抓取面外法向为 X 轴，手指向上为 Z 轴，Y 轴由 Z 与 X 的叉积确定。在掌面 YZ 投影中，取非对掌指根的平均位置 M 和掌根稳定截面的中点 W。两点的中点确定掌心平面位置，沿 −X 射线与掌部碰撞表面的最外侧交点确定 **C0**。令 $`L=\lVert M-W\rVert/2`$，其他起点以 C0 为原点按 L 缩放。

| 点位 | Y/L | Z/L | 含义 |
| --- | --- | --- | --- |
| C0 | 0 | 0 | 掌心 |
| P1 | 0 | +0.35 | 向指根 |
| P2 | +0.35 | 0 | 右侧 |
| P3 | −0.35 | 0 | 左侧 |
| P4 | 0 | −0.35 | 向掌根 |
| P5 | +0.35 | +0.35 | 右上，与 C0、P1、P2 构成正方形 |
| S65 | 0 | +0.65 | 靠近指根的独立补测点 |

每个点都要检查实际表面命中情况。模型接入时用 `calibration.html` 查看掌心、轴向与点位，截面提取细节见模型接入与标定 `docs/模型接入与标定.md`。

<a id="readme-1-section5"></a>

**控制输入与观测量**

仿真和抓握控制以 **120 Hz** 更新，每步为 1/120 s。模型通过 `hand.yaml` 和 URDF 定义动作空间。当前接口由工程内控制器逐步调用，外部使用命令行选择手型、球径和初始点位。

| 接口 | 数据与约定 |
| --- | --- |
| 关节观测 | 按关节名读取实际位置与速度，单位 rad、rad/s。模型给出行程、速度、力矩限制、惯量和传动关系。 |
| 物体与接触观测 | 使用球位姿、速度、连杆位姿、接触点、法向力及几何间隙。位置单位 m，力单位 N。记录中的 `xyzw` 表示四元数分量顺序。 |
| 动作 | 控制器以关节名输出位置目标 `q_cmd`（rad）及力矩项 `tau`（N·m）。独立动作维数取决于可驱动关节数。固定轴不参与控制，从动轴按 mimic 关系展开。随包 Arc Four 有 4 条指链，每条 3 个转动关节，共 12 个关节位置目标。 |
| 末端约定 | 控制器根据球心、半径、指链可达范围和关节限制求目标。姿态检查优先跟踪末端 tip 坐标系，缺少时回退到远端连杆原点。 |
| 图像与触觉 | 相机用于离线回放。触觉布局用于几何覆盖统计。控制器使用仿真状态和接触反馈，不读取回放图像、历史成功轨迹或最终评分。 |

**控制模式**。默认 `auto` 按手型、模型指纹、球径及点位匹配已标定配置，未命中时使用 GMC-2.0 基线。配置会影响预张开、闭合、预载及撤支撑时机。各试次使用相同的最终资格判定。只评估冻结基线时，给 `run` 或 `batch` 指定 `--policy uniform`，并使用单独的批次名。

<a id="readme-1-section7"></a>

**配置文件与模型资源**

| 文件或目录 | 用途 |
| --- | --- |
| scene.yaml `grasp_coverage/runtime/config/scene.yaml` | 重力、摩擦、球体、膜参数、持稳门槛和单次评分权重 |
| control.yaml `grasp_coverage/runtime/config/control.yaml` 与 protocol.yaml `grasp_coverage/runtime/config/protocol.yaml` | 控制整定、超时预算、采样种子、单格试验次数和持稳帧数 |
| primary.py `grasp_coverage/reporting/primary.py` | 正式五档球径、主测点位、补测与缺测处理、五档汇总 |
| policies.py `grasp_coverage/policies.py` 与 catalog.json `grasp_coverage/profiles/catalog.json` | 自动模式的配置匹配和已标定工况 |
| Arc Four `examples/arc_four/hand.yaml` 与 接入模板 `inputs/hands/hand.yaml` | 随包四指样机的 URDF、触觉单元和自备模型描述示例 |
| `score_status.csv` `examples/score_status.csv` 与 `score_inputs.csv` `examples/score_inputs.csv` | 420 条判定和 149 条成功动作的面积、格次与证据哈希，仅供离线复算 |
| `Grasp_Coverage_Assets` 2.4 | 12 款手的模型描述、网格和触觉资源，`suite.json` 指定评测集合，`physical.json` 与 `required.json` 用于输入核验 |

**资产准备**。标准批次需另行准备受限或未确认分发权限的输入，包括 BrainCo 的 `brainco-description`、Prima 1 的 `surface_reference.json` 和 Sharpa Wave（W01） 点阵目录。配套资源包的 `README.md` 列出来源与版本。仅运行随包样机或离线复算时无需这些外部模型。

**随机化与重复**。标准试验固定球径、点位和物理参数。基线工作空间使用 Sobol 采样，种子为 281，Python 哈希种子为 0。每个工况执行一次，不进行物理重试。试验内部的几何重规划不增加样本量。命令行没有独立的 `--seed` 或 `--steps` 参数。

<a id="readme-1-section9"></a>

**设计取舍**

| 决策 | 理由与取舍 |
| --- | --- |
| 固定手腕，在 PhysX 中撤去球支撑 | 排除腕部托举，并直接观察重力下的短时滑移。结果依赖碰撞几何与接触参数。 |
| 固定五档球径，用掌长确定起点 | 让各手面对同一组物体，同时让起点随掌面尺度变化。球越大，质量越高，可供手指包覆的空间也随手型变化，因此逐档报告结果。 |
| 同时保留原始 C3 和掌面归一化 C | 前者回答覆盖多少球面，后者衡量相对于手掌尺寸的接触规模。采用逐次限幅，避免超过掌面面积的接触无限增加得分。 |
| 六点计分，S65 补充观察 | 固定主测分母，保留偏向指根时的抓取表现。只在少数点抓得好会受到成功率约束。 |
| 固定配置后执行，每格只跑一次 | 避免从多次重试中挑选最高分。需要估计重复性时应另建多批试验并保留所有结果。 |

<a id="readme-1-limits"></a>

### 已知限制

- **版本差异**。与《DexDojo 灵巧手公共评测基准 v5.1》第 4.1–4.2 节（第 4–5 页）相比，本工程采用刚核覆膜球、球冠并集、掌面归一化及六点成功率加权，未计入端点直径分。
- **触觉资格**。P 使用感应几何和连杆映射。部分布局按采样点近似感应边界，原始碰撞几何标识未逐条独立存证。尚未逐单元核验 ≥ 100 Hz 的采样频率与 ≥ 20 N 的量程。120 Hz 的仿真频率不能证明传感器达到此规格。
- **接触模型**。顺应外层与刚核近似覆膜接触，未求解真实薄膜形变。通过判据不要求所有手指的指尖和指腹同时持续受力。
- **泛化与重复性**。样本包含先前用于配置标定的工况。每个工况只执行一次，结果反映固定起点集合的覆盖，不能据此估计随机起点或实机重复抓取的成功概率。新模型应复核掌面、关节语义、惯量与触觉坐标，再独立评测。
- **复现范围**。随包计数足以复算分数。重新运行完整的动力学仿真需要模型、授权输入及支持的仿真环境。跨驱动、求解器和硬件的逐帧一致性尚未验证，需重点核对阈值附近的判定。

<a id="readme-1-code"></a>

## 💻 代码使用说明

<a id="readme-1-setup"></a>

### 仿真与批量评测

#### 准备仿真环境

- **已验证环境**　Ubuntu 24.04.3、Python 3.12.13、Isaac Sim 6.1.0-rc.26、Isaac Lab 35.2.0 和 isaaclab-physx 7.4.4。
- **硬件**　物理求解使用 CPU。Kit、Warp 和 RTX 仍需兼容的 NVIDIA GPU。
- **视频编码**　使用支持 libx264 的 FFmpeg。

先获取并激活配套的 Isaac Lab 环境，确认许可和启动器设置。详细构建号与安装步骤见环境与架构 `docs/环境与架构.md`。

```bash
export PYTHONDONTWRITEBYTECODE=1 PYTHONHASHSEED=0
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 MKL_NUM_THREADS=1
python -m pip install -r requirements.txt
python -B -m grasp_coverage doctor
python -B -m unittest discover -s tests -v
```

<a id="single"></a>

#### 用随附的 Arc Four 模型验证单次抓取

```bash
hand=examples/arc_four/hand.yaml
work="$PWD/../my_first_run"
python -B -m grasp_coverage inspect --hand "$hand"
python -B -m grasp_coverage --root "$work" prepare --hand "$hand"
```

打开 `prepare` 输出目录中的 `calibration.html`，确认掌心、指向和点位。随后在同一终端执行 6 cm 球的 C0 抓取，并核验试次证据。

```bash
python -B -m grasp_coverage --root "$work" run --hand "$hand" --batch first --diameter 6 --seat C0
python -B -m grasp_coverage --root "$work" verify --batch first
```

**输出**　`../my_first_run/outputs/first/`。单次抓取用于检查环境和模型接口，无法据此计算五档总分。

<a id="benchmark"></a>

#### 运行 12 款手的 420 次正式评测

将 `Grasp_Coverage_Assets` 放在工程目录的同级位置。把以下三个 `/data/` 路径替换为已获授权的本地输入路径，组装目标应为尚未创建的目录。

已有通过核验的 2.4 资源目录时，可从第二条命令开始。

```bash
python -B ../Grasp_Coverage_Assets/assemble.py --target ../local_assets \
  --brainco /data/brainco-description \
  --prima /data/surface_reference.json \
  --sharpa /data/W01
python -B ../local_assets/suite.py --release "$PWD" --root ../full_run --check
python -B scripts/run420.py --assets ../local_assets --root ../full_run --batch benchmark --workers 1
```

- 每只手在每档球径下均测试六个主测点和一个 S65 补测点。程序按点位、球径、手型的顺序安排任务。即使已有点通过，仍执行其余点。`--workers 1` 表示串行运行。
- **续跑与渲染**　中断后，在原命令末尾添加 `--resume`。已完成的失败试次也会保留。添加 `--render` 可为合格试次生成视频。批次已完成时，使用 `--resume --render`。
- `run420.py` 检查 420 次是否齐全，以及加入补测后是否覆盖 60 个组合。若有组合未覆盖，程序返回非零退出码并保留结果。仅 S65 通过的组合在正式评分中仍按主测全失败处理。

**验收与逐帧复算**

运行结束后可在同一环境中核验证据，并用持稳期接触记录重建评分表。

```bash
python -B -m grasp_coverage --root ../full_run verify --batch benchmark
python -B scripts/score_palm.py --batch ../full_run/outputs/benchmark --out ../frame_check
```

对 2.2 或 2.3 的历史 C3 批次逐帧复算时，另加 `--assets ../local_assets` 重建感应几何。旧批次的 `verify` 仍按原方法核验。

<a id="demo"></a>

#### 回放指定点位（可选）

```bash
python -B scripts/run60.py --assets ../local_assets --root ../check60
```

演示清单 `examples/acceptance60.json`为每个手型与球径选取一个历史通过起点，含 43 个主测点和 17 个 S65 点。`../check60/outputs/accept/five_sizes.csv` 只描述指定动作的质量，不能用于估计六点成功率或计算正式总分。

<a id="readme-1-outputs"></a>

#### 输出文件

正式批次的输出目录为 `../full_run/outputs/benchmark/`。

| 文件 | 阅读方式 |
| --- | --- |
| `coverage.html`、`report.html` | 交互点位矩阵、回放入口和完整实验报告 |
| `all_points_five_sizes.csv` | 正式手型总表，与同批逐帧复算的 `hands.csv` 对照 |
| `coverage.csv`、`coverage.json` | 每档六点判定、S65、球径分数、主测及合并覆盖统计 |
| `results.csv`、`successes.csv` | 所有计划试次及全部合格试次，含控制配置和判定信息 |
| `plan.json`、`summary.json` | 计划、输入指纹、控制配置、评分版本及分组统计 |
| `手型/直径cm球/点位/` | `result.json`、轨迹和持稳接触等证据，具体文件取决于执行阶段。成功且完成渲染后可见 `回放.mp4`。 |

<a id="readme-1-refs"></a>

## 📖 参考文献

<a id="references"></a>

**方法与文献依据**

点击题名可离线查看题录和使用说明，也可打开在线来源或复制链接。

| 编号 | 文献 / 标准（题目 + 作者 + 期刊/会议 + 年份） | 本任务采纳的设计依据与出处 |
| --- | --- | --- |
| **01** | [*A Kinematic Metric for Fine Manipulation Ability in Robotic Hands*](https://doi.org/10.1109/iros61738.2026.11776350), M. Peticco and P. Agrawal, *IROS*, pp. 1428–1435, 2026 | 以球体为共同操作对象，对照 KaRMA 的双指运动可达性。本任务固定手腕，测量多指包覆后撤去支撑的持稳能力。 |
| **02** | [*The GRASP Taxonomy of Human Grasp Types*](https://doi.org/10.1109/THMS.2015.2470657), T. Feix et al., *IEEE Transactions on Human-Machine Systems*, 46(1):66–77, 2016 | 借鉴 GRASP 对抓握类型和接触部位的区分，将场景限定为掌内包覆，统计掌部与手指在球面上的接触并集。 |
| **03** | [*The Anthropomorphic Hand Assessment Protocol (AHAP)*](https://doi.org/10.1016/j.robot.2019.103259), I. Llop-Harillo et al., *Robotics and Autonomous Systems*, 121:103259, 2019 | 参考 AHAP 的跨手型抓握评测方式，统一测试对象、操作步骤和成功判据，逐点保留成功与失败记录。 |
| **04** | [*Mechanisms for Robotic Grasping and Manipulation*](https://doi.org/10.1146/annurev-control-061520-010405), V. Babin and C. Gosselin, *Annual Review of Control, Robotics, and Autonomous Systems*, 4:573–593, 2021 | 针对不同驱动与传动机构，从 URDF 读取关节限位和耦合关系，将闭合动作映射到各手的可驱动关节。 |
| **05** | [*Grasp quality measures: review and performance*](https://doi.org/10.1007/s10514-014-9402-3), M. A. Roa and R. Suárez, *Autonomous Robots*, 38(1):65–88, 2015 | 将抓稳能力与接触质量分开测量。先按位移、力和姿态判定资格，再用每档成功率加权接触与触觉得分。 |
| **06** | [*A multi-modal tactile fingertip design for robotic hands to enhance dexterous manipulation*](https://doi.org/10.1109/iros61738.2026.11776487), Z. Xu et al., *IROS*, pp. 3894–3901, 2026 | 以指端触觉单元为例，将感应区域绑定到对应指节，在该指节局部坐标系内判断接触格是否命中。 |
| **07** | [*VTAP Gripper: Synergizing Fingertip Sensing and a Visuo-Tactile Active Palm for Dexterous In-Hand Manipulation*](https://doi.org/10.1109/iros61738.2026.11777498), Y. Zhou et al., *IROS*, pp. 835–842, 2026 | 参考指尖与掌部协同感知的设计，将两类感应区域纳入同一统计范围。同帧重复命中的球面格只计一次。 |
| **08** | [*Tactile-reactive gripper with an active palm for dexterous manipulation*](https://doi.org/10.1038/s44182-026-00079-y), Y. Zhou et al., *npj Robotics*, 4(1):13, 2026 | 区分触觉反馈控制与触觉覆盖评测。本任务用感应布局计算几何 P，控制器使用仿真接触反馈。 |
| **09** | [*The Kinematics of Contact and Grasp*](https://doi.org/10.1177/027836498800700302), D. J. Montana, *The International Journal of Robotics Research*, 7(3):17–32, 1988 | 依据接触运动学中的相对位姿关系，逐帧将接触点变换至球体坐标系，再将接触斑投影至对应连杆。 |
| **10** | [*On the Closure Properties of Robotic Grasping*](https://doi.org/10.1177/027836499501400402), A. Bicchi, *The International Journal of Robotics Research*, 14(4):319–334, 1995 | 用闭合性理论界定稳定性结论。撤支撑后通过 0.5 s 持稳检验，仅表明该工况下能抵抗重力，不能据此推断任意方向的力闭合。 |
| **11** | [*Modeling of Contact Mechanics and Friction Limit Surfaces for Soft Fingers in Robotics, with Experimental Results*](https://doi.org/10.1177/02783649922066673), N. Xydas and I. Kao, *The International Journal of Robotics Research*, 18(9):941–950, 1999 | 参考软接触中载荷与接触面积的关系，结合接触力和几何压入量估算球冠范围。膜刚度与压缩上限由本工程设定。 |
| **12** | [*Planning optimal grasps*](https://doi.org/10.1109/ROBOT.1992.219918), C. Ferrari and J. Canny, *ICRA*, pp. 2290–2295, 1992 | 以抓握抗扰能力为对照，明确计分边界。当前试验检查重力下的球心位移，未计算抓握扳手空间的抗扰半径。 |
| **13** | [*On grasp choice, grasp models, and the design of hands for manufacturing tasks*](https://doi.org/10.1109/70.34763), M. R. Cutkosky, *IEEE Transactions on Robotics and Automation*, 5(3):269–279, 1989 | 依据操作对象和任务约束限定抓握方式。球体从掌内指定位置开始，排除桌面拾取和腕部托举。 |
| **14** | [*Benchmarking in Manipulation Research: Using the Yale-CMU-Berkeley Object and Model Set*](https://doi.org/10.1109/MRA.2015.2448951), B. Calli et al., *IEEE Robotics & Automation Magazine*, 22(3):36–52, 2015 | 借鉴 YCB 对测试对象和模型参数的标准化做法，固定五档球径、密度与摩擦系数，使不同手型面对相同物体条件。 |
| **15** | [*Soft Auxetic Fingertip (SAF) for Shape-Adaptive and Stable Grasping*](https://doi.org/10.1109/LRA.2026.3665077), P. Ma et al., *IEEE Robotics and Automation Letters*, 11(4):4219–4226, 2026 | 以柔顺指尖的形状适应性为对照，区分手指材料形变和球体覆膜压缩。当前模型将顺应层设在球体外表面。 |
| **16** | [*Exploring the Role of Palm Concavity and Adaptability in Soft Synergistic Robotic Hands*](https://doi.org/10.1109/LRA.2020.3003257), P. Capsi-Morales et al., *IEEE Robotics and Automation Letters*, 5(3):4703–4710, 2020 | 考虑掌面凹度对贴合位置的影响，先按掌长确定各点的平面位置，再沿掌面法向发射射线，确定实际表面深度。 |

<a id="readme-1-section12"></a>

**参考资料与附录**

| 查阅目的 | 资料 |
| --- | --- |
| 安装、版本和系统依赖 | 环境与架构 `docs/环境与架构.md` · Python 依赖 `requirements.txt` · 环境版本记录 `environment-isaac.lock` |
| 新手型、掌心和触觉标定 | 模型接入与标定 `docs/模型接入与标定.md` · 样机 URDF `examples/arc_four/arc.urdf` · 触觉单元示例 `examples/arc_four/tactile.csv` |
| 控制流程和评分细节 | 控制与评测 `docs/控制与评测.md` · 球面接触斑 `grasp_coverage/runtime/sim_engine/patch_score.py` · 几何命中判定 `grasp_coverage/runtime/sim_engine/contact_geometry.py` |
| 批次复现和问题排查 | 运行与复现 `docs/运行与复现.md` · 正式评测脚本 `scripts/run420.py` · 复算脚本 `scripts/score_palm.py` · 汇总测试 `tests/test_primary_score.py` |
| 版本与许可 | 更新记录 `CHANGELOG.md` · 许可说明 `LICENSE` |

报告结果时请同时注明工程版本、控制模式、模型输入指纹、主测通过数、主测覆盖组合数及 S65 补测结果。单次算法标识为 `c3_palm_geometry_v1`，正式汇总标识为 `primary6_rate_v1`。

[← DexDojo](../README.md) · [全部任务指南](../README.md#task-guides)
