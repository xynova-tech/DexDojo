[← DexDojo](../README.md) · [全部任务指南](../README.md#task-guides)

# 拇指对合 · Thumb Opposition

**Task 3** · [▶ 演示 GIF](opposition.gif)

Thumb Opposition 基于 URDF 离线评测多指拟人灵巧手的物理对掌能力和静态运动学可达性。这项评测属于 DexDojo 四层评测体系的本体层。

[快速开始](#readme-3-section8) · [数据结果](#readme-3-baseline) · [任务说明](#readme-3-score) · [代码使用说明](#readme-3-code) · [参考文献](#readme-3-refs)

[![拇指对合](https://raw.githubusercontent.com/xynova-tech/DexDojo/main/Thumb-Opposition/opposition.gif?v=20261225)](opposition.gif)

<a id="readme-3-section8"></a>

## 快速开始

<a id="readme-3-section1"></a>

### 模型要求

- **手型与网格**　五指手参加主赛道，四指手参加核心赛道。模型需包含完整的 URDF 运动学链和反映实际几何的 3D 网格（`.stl` / `.obj` / `.dae` / `.glb`）。
- **关节与碰撞后端**　支持独立驱动关节和 `<mimic>` 耦合关节。碰撞检测默认使用 NVIDIA Newton（Isaac / Warp 生态），也可选用 MuJoCo。
- **离线评测**　无需真机样机、机械臂、触觉传感器、视觉相机或遥操作设备，可在 CAD 建模和外采选型阶段识别潜在问题。

<a id="readme-3-install"></a>

### 安装依赖

先安装两个后端共用的数值计算和网格处理库。

```bash
pip install numpy scipy trimesh
```

再选择一个碰撞后端。评测器按需导入所选后端，两者互不依赖。

```bash
# NVIDIA Isaac / Newton 后端（默认 --backend newton）
pip install newton

# MuJoCo 后端（可选 --backend mujoco）
pip install mujoco
```

**代码使用说明**　[命令行评测](#readme-3-cli) · [Python API](#readme-3-api) · [参数与输出](#readme-3-outputs)

<a id="readme-3-baseline"></a>

## 数据结果

评测对象
:   Newton 基线含 15 款五指手与 2 款四指手。

主要指标
:   可达 50%、质量加权工作空间 40%、人手仿生 10%。

比较方式
:   同赛道比较总分，跨构型参考 Core 分。

**统一复现口径**：`backend=newton`、`mode=collision_ik`、`K10 (0.06L, R=0.045L)`、`O1–O4` 四指远节指腹、`tol=0.010*L_ref`、`ang=30°/60°`、`anthro_w=0.10`、`anti_gaming=ON`；样本量共 **17 款灵巧手**（15 款五指手 + 2 款四指手，全部统一采用 NVIDIA Newton 碰撞后端计算）。

<a id="readme-3-ranking"></a>

### 内置榜单（17 款灵巧手，Newton 基线）

运行 `python thumb_opposition/audit_and_score.py` 即可复现榜单。

**五指主赛道（15 款）**：

| 排名 | 手型 | DOF | 等级 | 总分 | 可达 Reach (50%) (K/O) | 质量 WSpace (40%) (Tip/Pad) | 仿生 Anthro (10%) | Core |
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

**四指核心赛道（2 款，`Thumb × FF/MF`）**：

| 排名 | 手型 | DOF | 等级 | 总分 | 可达 Reach (50%) | 质量 WSpace (40%) | 仿生 Anthro (10%) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | LEAP Hand | 16 | **A** | **77.75** | 100.0 | 55.0 | 57.6 |
| 2 | Allegro Hand | 16 | **A** | **69.71** | 100.0 | 40.7 | 34.3 |

<a id="readme-3-engines"></a>

### NVIDIA Newton 与 MuJoCo 端到端对比（Prima 1，22-DOF URDF）

Prima 1（PVT V1.0.0，22 自由度，`28ea6f8`）使用同一套正向运动学与全精度 `trimesh` 凸包。200 组随机姿态的碰撞判定一致率为 100%，两套后端总分均为 **73.82（A 级）**，分差 0.00。

两套后端的 Reach 均为 98.6（K 98 / O 100），WSpace 为 38.5（Tip 30 / Pad 47，517 个优质体素），人手仿生分为 91.1（第 1），Core 为 79.7。K1–K9 全优，K10 为边，O1–O4 全优，Tier-P 通过 14/14。

<a id="readme-3-score"></a>

## 任务说明

### 通过条件与评分

#### 单靶标判定（3 档）

记特征手长 $`L_{\text{ref}} = \text{mxPr} + m_F`$（指根最大两两间距 + 各指链长中位数）：

- **切面靶标（`K0–K9`、`O1–O4`）**：
  - 必须通过凸包碰撞检查且名义靶面法向间隙 $`|g_n| \le 0.010 L_{\text{ref}}`$；
  - **优（●，1.0）**：法向对正夹角 $`\theta \le 30^\circ`$ 且切面偏心率 $`\rho \le 0.65`$；
  - **边（◐，0.5）**：法向对正夹角 $`\theta \le 60^\circ`$ 且切面偏心率 $`\rho \le 1.00`$；
  - **不可达（×，0.0）**：其余情况或未通过 Tier-P 零位路径检查。
- **掌横纹位置靶标（`K10`，半径 $`R = 0.045 L_{\text{ref}}`$）**：
  - 通过凸包碰撞检查后，欧氏偏心率 $`\rho = d / R \le 0.65`$ 为**优（●，`1.0`）**，$`\rho \le 1.00`$ 为**边（◐，`0.5`）**，否则 **不可达（×，0.0）**。

#### 综合评分

```math
S_{\text{total}} = 0.50 \cdot S_{\text{reach}} + 0.40 \cdot S_{\text{wspace}} + 0.10 \cdot S_{\text{anthro}}
```

1. **可达覆盖分 $`S_{\text{reach}}`$（总分 50%，覆盖全部 14 组计分靶标，`K0` 不计分）**：
   - 70% 为指尖对掌 `K1–K10` 加权可达分：`K1–K6` 各权 `3`、`K7–K9` 各权 `2`、`K10` 权 `1`（总权 `25`）；
   - 30% 为核心四指远节指腹对指分：`O1` 食指 `0.35`、`O2` 中指 `0.30`、`O3` 无名指 `0.20`、`O4` 小指 `0.15`。
   - 四指核心赛道仅计 6 组。K1–K4 等权，共占 70%。O1、O2 合计占 30%，组内权重分别为 0.55 和 0.45。
2. **质量加权 $`L_{\text{ref}}^3`$ 空间分 $`S_{\text{wspace}}`$（总分 40%）**：
   - 体素边长 $`h = 0.01 L_{\text{ref}}`$，单体素归一化体积 $`h^3 / L_{\text{ref}}^3 = 10^{-6}`$（报告中以 `1e4` 单位记为 `0.01`/体素）；
   - 覆盖 **8 个四指远节精细对指场景**（四指 × 远节指尖 `K3–K6` / 远节指腹 `O1–O4`），对每个严格无碰撞体素按法向夹角与偏心率平滑加权，并乘以关节余量系数 $`m_f = 0.85 + 0.15 \cdot \min\left(1, \text{margin}/0.25\right)`$；
   - 采用**独立于参评手池的冻结无量纲半饱和常数** `FROZEN_KAPPA`（`tip_pos=1.20`, `tip_pose=2.40`, `pad_pos=0.20`, `pad_pose=0.40`），按凹饱和曲线 $`u = V / (V + \kappa)`$ 映射至 `[0, 100]`（位置体素 70% + 姿态体素 30%），再按手指权重（五指赛道 FF 0.35 / MF 0.30 / RF 0.20 / LF 0.15，四指赛道 FF 0.55 / MF 0.45）加权汇总，每根手指内部指尖与指腹各占 50%。
3. **去腕部四维人手仿生分 $`S_{\text{anthro}}`$（总分 10%，四项各占 25%）**：
   - 自动隔离机械臂与腕关节（基于 LCA `palm` 并在掌底纵向切片自动剔除宽度 `< 65%` 最大掌宽的窄腕柄/连接叉），纯对手部本体按 **DIN 33402-2** 成人 50 百分位基准计算四项子分均值：
     1. **指指比例（25%）**：`FF/MF=0.92`、`RF/MF=0.94`、`LF/MF=0.78`（四指手跳过 `LF`），按 $`\max\left(0, 100 - 3\bar{e}_{\text{ff}}\%\right)`$ 计分；
     2. **掌指比例（25%）**：中指/真掌长 `MF/PalmL=1.06`、中指/掌宽 `MF/PalmW=1.13`、掌宽/掌长 `PalmW/PalmL=0.94`，按 $`\max\left(0, 100 - 3\bar{e}_{\text{pf}}\%\right)`$ 计分；
     3. **掌长与掌宽绝对尺寸（25%）**：真掌长 `PalmL ∈ [82, 98] mm`、掌宽 `PalmW ∈ [78, 90] mm`（成人带内满分，带外按偏离百分比 × `3.5` 线性衰减）；
     4. **真实指长与整手全长（25%）**：中指解剖长 `MF ∈ [89, 101] mm`、整手全长 `HandL = PalmL + MF ∈ [174, 196] mm`（成人带内满分，带外按偏离百分比 × `3.5` 线性衰减）。

<a id="readme-3-audit"></a>

#### 四维防刷分审计与扣分规则

各项审计和扣分规则与 `audit_and_score.py` 中的实现逐项对应。

| # | 审计维度（字段） | 判定规则 | 扣分 / 拦截动作 |
| --- | --- | --- | --- |
| 1 | **视觉-碰撞一致性**（`geom`） | 移动指节碰撞凸包体积相对视觉网格严重缩水（防“纸片手”） | 仅标注 `PASS / WARN / FAIL`，不再额外扣分 |
| 2 | **关节生理限位**（`joints` / `clamped`） | 任意关节行程 ROM > 180° 或非拇指 PIP/DIP 指间关节背伸 > 45° 判 FAIL（ROM > 155° 或背伸 > 22° 判 WARN 预警，不截断） | `FAIL` 时自动截断至生理限位内（ROM ≤ 155°、PIP/DIP 背伸 ≤ 15°）重新采样，逐靶标与原始结果取较低值 |
| 3 | **零位路径连通性**（`path` / Tier-P） | 14 组计分靶标的代表解无法从零位 $`q_0`$ 经无碰撞连续路径到达 | 该靶标可达档位与工作空间体积直接清零 |
| 4 | **关节硬限位余量**（`margin`） | 代表解贴死机械硬限位（平均余量 `margin < 0.25`） | 空间分有效体积按余量系数 $`m_f \in [0.85, 1.0]`$ 平滑衰减 |

> 几何一致性仅作诊断。其他审计项按上表处理。`FAIL` 不直接取消参评资格。Wuji Hand 2.2 和 LEAP Hand 按生理限位截断后重新计算并定级。
>
> **结果核验**　输出 JSON 中的 `urdf_sha256` 和 `targets_hash` 仅用于核验结果和检查版本是否被篡改，不参与扣分或审计拦截。

#### Euro NCAP 底线定级规则

下述门控中，**达标**指单靶标达到优或边（● / ◐，档位 ≥ 0.5），**全优**指全部达到优（●，档位 = 1.0），不可达记为 ×（0.0）：

- **五指主赛道**：
  - **S 级**：$`S_{\text{total}} \ge 80`$ 且 `K1–K10` 达标 $`\ge 9`$ 项、`K1–K6` 全优、`O1–O3` 全达标、Tier-P 连通率 $`\ge 90\%`$；
  - **A 级**：$`S_{\text{total}} \ge 65`$ 且 `K1–K10` 达标 $`\ge 7`$ 项、`K1–K6` 全达标、`O1–O2` 全达标；
  - **B 级**：$`S_{\text{total}} \ge 45`$ 且核心 `K1–K4` 达标；
  - **C 级**：未满足 B 级条件（基础或受限对掌）。
- **四指核心赛道**（自动分轨，聚焦 `Thumb × FF/MF` 的 `K1–K4` 与 `O1–O2`）：`S (≥80 + K1–4 全优 + O1–2 达标)` / `A (≥65 + K1–4 & O1–2 达标)` / `B (≥45 + K1–4 达标)` / `C`。五指手同时按四指核心赛道口径额外输出 Core 子分（见[内置榜单](#readme-3-ranking)），用于跨五指/四指构型的横向对比。

### 评测方法与配置

<a id="readme-3-section2"></a>

**对掌动作与评测边界**

**评测内容**

- 机构几何可达性、五指与掌弓协同对掌（`K1–K10`，另含 `K0` 诊断）及拇指与其余四指的远节指腹对指（`O1–O4`）。
- 以 $`{L}_{\text{ref}}^{3}`$ 归一化的无量纲公共工作空间包络。
- 四维防刷分审计（含零位无碰撞路径连通性 Tier-P）及基于 DIN 33402-2 的人手比例仿生度。

#### 对掌动作

Thumb Opposition 将手外科临床使用的 **Kapandji（1986）拇指对掌分级测试**转化为可复现、具备防作弊机制的机器人定量评测，覆盖 4 类运动学动作。

1. **拇指侧捏（`K1–K2`）**　拇指尖触及食指中节与远节桡侧，对应钥匙捏等侧向捏持。食指近节桡侧的 `K0` 另作临床 0 级诊断参考。
2. **四指指尖精密对掌（`K3–K6`）**　拇指尖依次与食指、中指、无名指、小指远节指尖完成法向对正接触。
3. **小指掌侧滑行与掌横纹对掌（`K7–K10`）**　拇指沿小指掌侧从远节经中节滑至近节，最终触及小指根部的远端掌横纹（`K10`）。全行程用于检验拇指 CMC 基座构型与尺侧掌弓自由度。
4. **拇指-四指远节指腹对指（`O1–O4`）**　检验拇指指腹与食指（`O1`）、中指（`O2`）、无名指（`O3`）、小指（`O4`）远节掌侧指腹的精密面接触能力与有效公共工作空间。

#### 评测范围之外的项目

- **不测机电硬件台架指标**：不含重复定位精度、减速器背隙、指尖最大出力与线性度（归属本体层硬件台架）；
- **不测 S0 闭环控制与动力学**：不含质量/惯量、电机力矩、力控带宽、轨迹跟踪时延与摩擦滑移（归属 S0 控制算法层，参考 NIST SP 1227 Integrated 层）；
- **不测持物连续滚动与长程策略**：不评估持续捏持物体后的连续手内平移/旋转轨迹（与 `KaRMA` 互补）及物理闭环任务吞吐量（与 `POMDAR` 互补）。

<a id="readme-3-section4"></a>

**测试场景与靶点**

- **坐标系与初始状态**：
  - 自动以各手指尖连杆在 URDF 运动学树中的最近公共祖先（LCA）作为固定基座 `palm` 并固连于世界原点，**完全屏蔽机械臂、手腕及外物支撑代偿**；
  - 初始零位 $`{q}_{0}`$ 为所有独立关节在合法限位内裁剪后的自然伸展位姿（`clip(0, lo, hi)`）。
- **操作对象与工位布置**：
  - 无外部被操作物体（空手自对掌）、无重力场、无桌面/夹具干涉；
  - 所有几何标定完全基于 URDF 真实网格自动完成（含固定连接触觉盖融合及 `>1.5×` 视觉离群 CAD 异常网格自动回退保护）。
- **目标状态定义（全手五指精确 15 组测试对 = 14 组计分核心靶标 + 1 组 `K0` 诊断点）**：
  - **指尖对掌 `K` 序列（主端为拇指尖 `TH_tip`，共 11 组：10 组计分 + 1 组诊断）**：
    - `K0`（食指近节桡侧）：临床 0 级参考点，**仅作诊断展示，不参与计分**；
    - `K1`（食指中节桡侧）、`K2`（食指远节桡侧）：侧捏切面靶标；
    - `K3`（食指指尖）、`K4`（中指指尖）、`K5`（无名指指尖）、`K6`（小指指尖）：四指远节指尖切面靶标；
    - `K7`（小指远节指腹）、`K8`（小指中节指腹）、`K9`（小指近节指腹）：小指掌侧滑行切面靶标；
    - **`K10`（远端掌横纹）**：小指 MCP 基部沿手掌近端偏移 $`0.06 {L}_{\text{ref}}`$、向掌面偏移 $`0.015 {L}_{\text{ref}}`$ 后投影至掌面网格再外抬 $`0.005 {L}_{\text{ref}}`$，球形位置靶标半径 $`R = 0.045 {L}_{\text{ref}}`$。
  - **远节指腹对指 `O` 序列（主端为拇指指腹 `TH_pad`，共 4 组，全部计分）**：
    - `O1`（食指远节指腹）、`O2`（中指远节指腹）、`O3`（无名指远节指腹）、`O4`（小指远节指腹）；
    - 注：`O4` 在几何网格位置上复用 `K7` 靶面，但接触主端由 `TH_tip` 切换为 `TH_pad`，属于独立对指测试对，因此五指手总测试对为 `11 (K0–K10) + 4 (O1–O4) = 15` 组（其中 `K1–K10` + `O1–O4` 共 **14 组**参与评分）。
- **物理与环境约束**：
  - **逐连杆凸包自碰撞检测**：每个带网格连杆提取真实凸包；当前靶标允许的接触对，其物理凸包穿透深度须 $`\le 0.00125 {L}_{\text{ref}}`$，其余非目标连杆穿透必须 $`\le 0.00025 {L}_{\text{ref}}`$；自动豁免 1–2 跳相邻运动学链连杆及零位固有微碰连杆对；
  - **零位路径连通约束（Tier-P）**：14 组计分靶标均需验证从零位 $`{q}_{0}`$ 到目标代表位姿 $`{q}^{*}`$ 的连续无碰撞路径（`Direct → Waypoint → RRT-Connect`），阻断“穿模/瞬移解”。

<a id="readme-3-section5"></a>

**动作空间与观测量**

评测仅执行**离线运动学计算**，无需在线时间步进控制循环或相机渲染。下表列出 CLI 参数与 Python API 字段的对应关系。

| 接口项 | 必填性 | 定义与规则 |
| --- | --- | --- |
| **`--urdf` / `urdf_path`** | **必填** | 待测灵巧手 `.urdf` 文件路径。 |
| **`--mesh-dir` / `mesh_dir`** | 可选（自动推断） | 网格搜索根目录。缺省规则：若 URDF 所在目录名为 `urdf` / `urdfs` / `robots`，取其上一级目录，否则取 URDF 所在目录。网格解析顺序：① `package://` 依次查 `[urdf_dir.parent, urdf_dir, mesh_dir.parent, mesh_dir]`；② 相对路径依次查 `[urdf_dir, mesh_dir]`；③ 按文件名 / 词干全局兜底匹配。**网格位于 URDF 外部独立目录时须显式传入**。 |
| **`--tips` / `tips`** | 可选（自动推断） | 手指尖连杆映射 `{TH, FF, MF, [RF], [LF]}`。缺省规则：提取 URDF 运动学树全部叶子连杆，按 5 指正则（`TH: th|thumb`、`FF: ff|index|ind`、`MF: mf|mid|middle`、`RF: rf|ring`、`LF: lf|pinky|little`）匹配，含 `tip/dist/top` 优先、短名优先；若未匹配出 `TH/FF/MF` 则报错提示显式传入。**纯编号命名（如 `Link_14R`）或非英文命名须显式传入**。 |
| **其余可选参数** | 可选 | `extra_couplings`（额外仿射耦合，仅 Python API）、`backend ∈ {mujoco, newton}`、`device ∈ {cpu, cuda:0}`、`mode ∈ {pure_pc, collision_pc, collision_ik}`。 |
| **动作 / 配置空间** | — | 独立主动关节连续空间 $`q \in \prod_{j=1}^{n_{\text{ind}}} [q_j^{\min}, q_j^{\max}] \subset \mathbb{R}^{n_{\text{ind}}}`$（`rad`）；所有 URDF `<mimic>` 从动关节按精确仿射关系 $`q_i = a_i q_{r(i)} + b_i`$ 严格同步。 |
| **控制频率与求解方式** | — | 纯离线几何求解（无控制频率）；采用确定性 **Halton 准随机采样**（拇指 `50,000` 点 / 体素上限 6，四指各 `20,000` 点 / 体素上限 4）+ 连续切面无碰撞非线性最小二乘 IK（`scipy.optimize.least_squares`，显式 `diff_step=1e-4`）。 |
| **输出接口** | — | 结构化 Python `dict` / JSON 文件（含 `urdf_sha256`、`targets_hash`、`L_ref_mm`、`score`、`anthro`、`audit_summary`、`k_targets`、`o_targets` 与耗时）。 |

<a id="readme-3-section9"></a>

**设计取舍**

1. **MuJoCo 与 NVIDIA Newton 双后端插件化 + 共享 FK**：
   - 将碰撞层抽离为单一无状态接口 `query_contacts(ind_values)` 并采用惰性导入，使 MuJoCo 和 Isaac/Newton 用户可以分别配置运行环境；
   - 两套后端共享 `BenchmarkHand.fk_all_links()`（完整兼容 URDF `<mimic>` 耦合）与同一份 `trimesh` 凸包，从根源消除不同引擎 URDF 解析器差异；
   - 碰撞 IK 显式设置 `diff_step=1e-4`，避免 `scipy.optimize.least_squares` 的默认步长 `1.49e-8` 低于 Newton 的 `float32` 机器精度导致梯度归零。见[双后端对比](#readme-3-engines)。
2. **精简无歧义的靶标体系（K1–K10 + O1–O4）**：
   - 全手严格定义 14 组计分靶标（K1–K10 + O1–O4）+ 1 组 K0 临床 0 级诊断点：K10 固定锚定于小指根部远端掌横纹（偏移 0.06 $`L_{\text{ref}}`$、球半径 0.045 $`L_{\text{ref}}`$），O 序列聚焦四指远节指腹对指，兼顾临床可解释性与外部复现一致性。
3. **严格 $`{L}_{\text{ref}}^{3}`$ 无量纲化 + 冻结 `FROZEN_KAPPA`**：
   - 所有体素边长与容差按 $`{L}_{\text{ref}}`$ 缩放，保证等比放缩物理分严格不变；冻结全局半饱和常数，确保新增手型不会导致历史榜单漂移。
4. **单层直加 50% 可达 + 40% 质量空间 + 10% 人手仿生**：
   - 取消两层嵌套权重，直接按三大核心维度线性加权；10% DIN 33402-2 去腕部四维仿生分既能有效约束“四指等长/巨型掌盒”对掌红利，又避免静态外观权重过高而过度抬高低自由度欠驱手底分。
5. **四维防刷分审计 + 五指/四指双轨制**：
   - 完整落地**视觉-碰撞一致性、关节生理限位截断、Tier-P 零位路径连通性、关节硬限位余量衰减**四维审计；四指手独立归入 Core Track，保证跨构型比较公平。

<a id="readme-3-section11"></a>

### 已知限制

1. **纯静态运动学边界**：本子任务仅评估静态对掌可达与公共工作空间，不覆盖持物连续手内滚动（拟在后续版本与 `KaRMA` 联合）及闭环力控/滑移指标（归属 DexDojo S0 控制算法层）。
2. **仿生分绝对尺寸权重边界**：四维 $`S_{\text{anthro}}`$ 已通过掌长/掌宽/中指/整手长成人带有效约束“巨人手”与“宽大掌盒”，其总分权重默认为 `10%`（配合 Euro NCAP 底线定级门控，避免静态外观权重过高而抬高低自由度欠驱手底分），可通过 `--anthro-w` 按需调整。
3. **Newton 后端耗时与 GPU 批处理空间**：当前 `NewtonCollisionBackend` 为单姿态同步查询接口（CPU 约 `0.65 ms/次`）；首轮运行会触发一次性 Warp 内核编译缓存（约 15–30 s）。后续若面向大规模参数扫描，可进一步实现 Warp GPU 批量并发碰撞查询。
4. **非典型 URDF 命名与单凸包近似**：自动推断 `--tips` 仅覆盖常见英文命名，纯编号连杆（如 `Link_14R`）需显式传入 `--tips`；连杆碰撞体当前采用单凸包近似，对强内凹掌心构型略偏保守，未来可按需扩展 CoACD 凸分解支持。

<a id="readme-3-code"></a>

## 代码使用说明

<a id="readme-3-cli"></a>

### 通过 CLI 离线评测 URDF

```bash
# 1) 使用默认 NVIDIA Newton (Isaac) 碰撞后端（CPU 即开即用，亦支持 --device cuda:0）
python thumb_opposition/evaluate_urdf.py --urdf path/to/hand.urdf --backend newton --device cpu --out result_nw.json

# 2) 可选切换 MuJoCo 碰撞后端（自动推断指尖连杆）
python thumb_opposition/evaluate_urdf.py --urdf path/to/hand.urdf --backend mujoco --out result_mj.json

# 3) 推荐：显式指定网格根目录与五指指尖连杆名
python thumb_opposition/evaluate_urdf.py \
  --urdf path/to/hand.urdf \
  --mesh-dir path/to/hand_package \
  --tips TH=TH1_tip FF=FF1_tip MF=MF1_tip RF=RF1_tip LF=LF1_tip \
  --backend newton \
  --anthro-w 0.10 \
  --out result.json
```

<a id="readme-3-api"></a>

### 调用 Python API

```python
import sys
sys.path.insert(0, "thumb_opposition")
from evaluate_urdf import evaluate_urdf

res = evaluate_urdf(
    urdf_path="path/to/hand.urdf",
    mesh_dir="path/to/hand_package",
    tips={"TH": "TH1_tip", "FF": "FF1_tip", "MF": "MF1_tip", "RF": "RF1_tip", "LF": "LF1_tip"},
    backend="newton",   # "mujoco" 或 "newton"
    device="cpu",       # Newton 后端支持 "cpu" 或 "cuda:0"
    anthro_w=0.10,      # 默认 10% DIN 33402-2 人手仿生权重
)
print(res["score"]["grade"], res["score"]["total"], res["score"]["reach"], res["score"]["wspace"], res["score"]["anthro_score"])
```

<a id="readme-3-outputs"></a>

### 参数与输出文件

| CLI 参数 | API 字段 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `--urdf` | `urdf_path` | **必填** | 待测灵巧手 `.urdf` 文件路径 |
| `--mesh-dir` | `mesh_dir` | 自动推断 | 网格文件搜索根目录 |
| `--tips` | `tips` | 自动推断 | 手指尖连杆映射，如 `TH=TH1_tip FF=FF1_tip ...` |
| — | `extra_couplings` | `None` | 可选（仅 Python API），补充 URDF 之外的仿射关节耦合映射 |
| `--backend` | `backend` | `newton` | 碰撞检测后端，可选 `newton`（默认）或 `mujoco` |
| `--device` | `device` | `cpu` | Newton 后端运行设备：`cpu` 或 `cuda:0` |
| `--mode` | `mode` | `collision_ik` | 口径：`pure_pc` / `collision_pc` / `collision_ik`（推荐） |
| `--anthro-w` | `anthro_w` | `0.10` | 四维人手仿生权重（默认 `10%`，余下 `90%` 按 `5:4` 分配为 `50%` 可达 + `40%` 质量空间） |
| `--no-anti-gaming` | `anti_gaming` | `True` | 关闭反作弊扣分（默认开启） |
| `--cache-dir` | `work_dir` | 临时目录 | 可选，指定目录以保留 `meta.json`、`matches.npz`、`audit_v1.json` |
| `--out` | — | 无 | 可选，保存完整结构化评测 JSON 报告路径 |

**复现内置 17 款基线榜单（无需外部 URDF，< 0.2 秒）**：

```bash
python thumb_opposition/audit_and_score.py
python thumb_opposition/report.py --mode collision_ik --with-score
```

### 在 VS Code 中使用 Code Runner

通过 Code Runner 即可启动评测，无需使用命令行。

1. 打开仓库根目录下的 `run_eval.py`，在文件顶部设置 `URDF_PATH`。`BACKEND` 默认为 `"newton"`，可改为 `"mujoco"`。如有需要，设置 `MESH_DIR` 和 `TIPS`。
2. 保存文件并点击 ▶。评测结果将导出至 `eval_results/result.json`。

**自动检查**　评测单个 URDF 时，`frame_check` 自动检查模型几何的左右手属性、手掌自然坐标系、末端定义和四指屈伸关节的正负方向。

**自检**　将 `URDF_PATH` 留空，程序会执行自检并打印内置的 17 款灵巧手基线榜单。详见 `QUICKSTART_VSCODE.md`。

<a id="readme-3-section7"></a>

### 代码、资源与配置

#### 核心代码

离线算分只需以下 7 个 `.py` 文件。

```text
.
├── README.md                          # 本任务标准文档（含命令行与 VS Code 操作指南）
├── QUICKSTART_VSCODE.md               # VS Code + Code Runner 图文/排错速查指南
├── run_eval.py                        # 【VS Code 一键入口】修改顶部 URDF_PATH 后点击 ▶ 直接评测
├── requirements.txt                   # 依赖清单（MuJoCo / Newton 按需二选一）
└── thumb_opposition/
    ├── evaluate_urdf.py               # 【主入口】导入任意 URDF 离线一键评测（CLI + Python API）
    ├── collision_backend.py           # 【碰撞层】MuJoCo MjSpec 与 NVIDIA Newton (Warp) 凸包碰撞后端（惰性导入）
    ├── hand_model.py                  # URDF 解析、真实网格、L_ref、15 组规范靶标（K0–K10 + O1–O4）、FK 与无碰撞 IK
    ├── precompute.py                  # Halton 准随机采样 + 双轨碰撞体素匹配
    ├── audit_and_score.py             # 四维防刷分审计 + DIN 33402-2 四维仿生分 + v1.1 评分与定级
    ├── report.py                      # 缓存读取、体素统计与 CLI 矩阵报告
    ├── registry.py                    # 17 款灵巧手基线注册表与路径环境变量解析
    └── cache/<HandName>/              # 已内置 17 款灵巧手纯算分精简基线缓存（meta.json / matches.npz / audit_v1.json）
```

- 仓库根目录下的 `run_eval.py` 和 `QUICKSTART_VSCODE.md` 支持在 VS Code 中直接运行评测。`cache/` 仅保留算分所需的 `meta.json`、`matches.npz` 和 `audit_v1.json`。

#### 资源、随机化与环境变量

- **随机化项**：无物理域随机化；Halton 采样序列与 IK 初始扰动种子（`np.random.default_rng(61009)`）完全确定性固定，保障同平台可重复复现；
- **机器人资产路径环境变量**（仅批量运行内置注册表时需要，单 URDF 评测直接传 `--urdf` 即可）：
  - `THUMB_OPP_URDF_ROOT`：本地 URDF 资产根目录（默认 `./benchmark_urdfs`）；
  - `THUMB_OPP_CACHE_ROOT`：缓存目录（默认 `./thumb_opposition/cache`）。

<a id="readme-3-refs"></a>

## 参考文献

<a id="readme-3-section3"></a>

**方法与文献依据**

点击题名可离线查看题录和使用说明，也可打开在线来源或复制链接。

本任务的靶标定义、无量纲化方法、评分体系和反作弊机制参考了以下文献与人体测量标准。

| 编号 | 文献 / 标准（题目 + 作者 + 期刊/会议 + 年份） | 本任务采纳的设计依据与出处 |
| --- | --- | --- |
| **01** | [Cotation clinique de l'opposition et de la contre-opposition du pouce](https://doi.org/10.1016/s0753-9053(86)80053-9), A. Kapandji, Ann. Chir. Main 5(1), 67–73, 1986 | 定义对掌分级（本任务标记为 `K0–K10`）、尺侧全行程标准，以及“禁止掌内爬行（crawling thumb）”的原意（催生本任务 Tier-P 零位路径连通审计）。 |
| **02** | [KITECH-Hand: A Highly Dexterous and Modularized Robotic Hand](https://doi.org/10.1109/TMECH.2016.2634602), D.-H. Lee et al., IEEE/ASME T-MECH 22(2), 876–887, 2017 | 借鉴拇指-四指公共工作空间交集体积与特征尺度三次方 $`1 / {d}^{3}`$ 无量纲对掌指数思想。 |
| **03** | [A Metric for Comparing the Anthropomorphic Motion Capability of Artificial Hands](https://doi.org/10.1109/TRO.2012.2217675), T. Feix et al., IEEE T-RO 29(1), 82–93, 2013 | 借鉴手长归一化实现尺寸不变性，以及网格体素占据统计框架。 |
| **04** | [The GRASP Taxonomy of Human Grasp Types](https://doi.org/10.1109/THMS.2015.2470657), T. Feix et al., IEEE THMS 46(1), 66–77, 2016 | 对应 Pad / Palm / Side 三类对掌模式（映射本任务的 `O1–O4` 指腹、`K10` 掌横纹与 `K1–K2` 侧捏）。 |
| **05** | [The Anthropomorphic Hand Assessment Protocol (AHAP)](https://doi.org/10.1016/j.robot.2019.103259), I. Llop-Harillo et al., Robotics and Autonomous Systems 121, 103259, 2019 | 借鉴清晰离散三档评分（`0 / 0.5 / 1`）与健康人手基线归一化思想。 |
| **06** | [RBO Hand 3: A Platform for Soft Dexterous Manipulation](https://doi.org/10.1109/TRO.2022.3156806), S. Puhlmann, J. Harris & O. Brock, IEEE T-RO 38(6), 3434–3449, 2022 | 佐证掌弓屈曲自由度是达成 `K5–K10` 与无名指/小指对掌的关键结构要素。 |
| **07** | [KaRMA: A Kinematic Metric for Fine Manipulation Ability in Robotic Hands](https://doi.org/10.1109/iros61738.2026.11776350), M. Peticco & P. Agrawal, IEEE/RSJ IROS, 2026 | 直接沿用特征手长 $`{L}_{\text{ref}} = \text{mxPr} + {m}_{F}`$ 的 URDF 无量纲化公式与平移/旋转/缩放不变性校验思路。 |
| **08** | [A Benchmark of Dexterity for Anthropomorphic Robotic Hands (POMDAR)](https://doi.org/10.1109/LRA.2026.3735899), D. Liconti et al., IEEE RA-L 11(11), 13287–13294, 2026 | 借鉴**屏蔽手臂/手腕/掌托代偿、纯评手指运动能力**的隔离原则。 |
| **09** | [Performance Metrics and Test Methods for Robotic Hands](https://www.nist.gov/publications/performance-metrics-and-test-methods-robotic-hands-draft), J. Falco, K. Van Wyk & E. Messina, NIST SP 1227 (Draft), 2018 | 界定本任务属于 **Unit 单元级纯运动学标准评测**，明确定义边界、依赖项与复现流程。 |
| **10** | [50 Benchmarks for Anthropomorphic Hand Function-based Dexterity Classification and Kinematics-based Hand Design](https://doi.org/10.1109/IROS45743.2020.9340982), J. Zhou et al., IEEE/RSJ IROS, 9159–9165, 2020 | 将 11 项 Kapandji（0–10 分）正式编入国际 50 项灵巧手基准（HD-marks），并验证掌部折叠对达成 K5–K10 至关重要。 |
| **11** | [RUKA: Rethinking the Design of Humanoid Hands with Learning](https://roboticsproceedings.org/rss21/p131.html), A. Zorin et al., RSS, 2025 | 并列评测 Kapandji 与 25 万组采样拇指-四指指尖交集工作空间，并指出四指手在传统 10 分制下的天然失分问题，直接佐证本任务“靶点+交集空间+五指/四指分轨”架构。 |
| **12** | [Embedding High-Resolution Touch Across Robotic Hands Enables Adaptive Human-Like Grasping (F-TAC Hand)](https://www.nature.com/articles/s42256-025-01053-3), Z. Zhao et al., Nature Machine Intelligence 7, 889–900, 2025 | 以全 10 点 Kapandji 与 33 种抓握验证高密度触觉集成不牺牲本体灵巧度，支持将 Kapandji 作为本体对掌能力的基准指标。 |
| **13** | [A Lightweight Prosthetic Hand With 19-DOF Dexterity and Human-Level Functions](https://www.nature.com/articles/s41467-025-56352-5), H. Yang et al., Nature Communications 16, 955, 2025 | 将 Kapandji 对掌测试与 GRASP 抓握共同作为高自由度仿生灵巧手本体运动能力的标准验证项。 |
| **14** | [Design and Implementation of an Anthropomorphic Robotic Hand With Key Kinematic Properties of the Human Hand (SX-Hand)](https://doi.org/10.1109/TRO.2026.3663977), D. Chu et al., IEEE T-RO 42, 1254–1274, 2026 | 该文于 2026 年发表于机器人领域期刊，专节比较 Kapandji 测试与可控指尖可达工作空间，为本任务的指标选择提供依据。 |
| **标准** | [DIN 33402-2](https://www.dinmedia.de/en/standard/din-33402-2/324499732)（成人 50 百分位手部人体测量） | 提供指指比例、掌指比例、手掌绝对尺寸与真实指掌长度基准（`FF/MF=0.92`、`RF/MF=0.94`、`LF/MF=0.78`），构成去腕部四维 10% 人手仿生分 $`S_{\text{anthro}}`$。 |

<a id="readme-3-section12"></a>

**参考资料与附录**

- **核心算法源码入口**：
  - VS Code 入口　`run_eval.py`（操作指南见 `QUICKSTART_VSCODE.md`）
  - 单个 URDF 评测　`thumb_opposition/evaluate_urdf.py`
  - 双引擎可插拔碰撞层：`thumb_opposition/collision_backend.py`
  - 四维防刷分审计与评分器：`thumb_opposition/audit_and_score.py`
  - 网格模型与靶标标定：`thumb_opposition/hand_model.py`

[← DexDojo](../README.md) · [全部任务指南](../README.md#task-guides)
