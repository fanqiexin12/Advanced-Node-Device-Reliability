# 先进节点器件可靠性 — SiGe 沟道与高 k 栅堆叠 BTI 专题

> 基于 11 篇 IEEE/IRPS/IEDM/VLSI 论文的系统性梳理 | 面向内部可靠性团队
> SiGe/Ge 高迁移率沟道 · 先进栅堆叠 BTI · 偶极子工程 · 低热预算工艺 · 3D 顺序集成

---

## 项目概述

本项目聚焦于 CMOS Logic **先进节点**（7nm/5nm FinFET 及更远节点）的器件可靠性挑战与解决方案，是从主仓库 [Device-Reliability-Review](https://github.com/fanqiexin12/Device-Reliability-Review) 中独立出来的专题深度分析。

### 与主仓库的关系

| | 主仓库 (Device-Reliability-Review) | 本仓库 |
|---|---|---|
| 范围 | BTI + HCI + SHE + FinFET + 电路产品 (48 篇) | 先进节点特有挑战 (11 篇) |
| 沟道材料 | 传统 Si 沟道为主 | **SiGe/Ge/InGaAs 高迁移率沟道** |
| 栅堆叠 | 标准 HKMG | **偶极子工程 (LaSiOx/Al2O3)、低热预算方案** |
| 受众 | Product/Quality/FA/内部团队 | **内部可靠性团队（更深技术深度）** |
| 视角 | 知识体系全景 | **"主动工程化解耦"范式转变** |

### 为什么需要独立专题？

传统 Si 沟道器件可靠性聚焦于"降低缺陷数量"——改善工艺降低 Dit、优化退火等。进入 5nm 及以下节点后，可靠性工程的范式发生了根本转变：

- **SiGe 沟道**引入改变了 pMOS NBTI 的物理机制——缺陷对空穴"不可见"（能量解耦）
- **偶极子工程**（LaSiOx/Al2O3）提供了新自由度——亚纳米插入层定向调控 BTI
- **低热预算**（<525°C）成为 3D 顺序集成/CFET 的硬约束
- **超短沟道**（<20nm）中 HCI 退化模式发生根本变化——热电子注入 + HEIP

---

## 文件结构

```
Advanced-Node-Device-Reliability/
├── README.md                              # 项目说明
├── batch6_advanced_node.md                # 11 篇论文逐篇精读 + 综合提炼 (823行)
├── deliverables/                          # 汇报交付物
│   ├── advanced_node_reliability_report.md
│   ├── advanced_node_reliability_report.docx
│   └── advanced_node_reliability_slides.pptx
├── paper/                                 # 11 篇原始论文 (PDF)
│   ├── BTI_reliability_of_advanced_gate_stacks_for_Beyond-Silicon_devices*.pdf
│   ├── BTI_reliability_of_high-mobility_channel_devices_SiGe_Ge_and_InGaAs.pdf
│   ├── NBTI_Reliability_of_SiGe_and_Ge_Channel_pMOSFETs*.pdf
│   ├── Detrimental_impact_of_technological_processes_on_BTI*.pdf
│   ├── Novel_low_thermal_budget_gate_stack_solutions_for_BTI*.pdf
│   ├── LaSiOx-_and_Al2O3-Inserted_Low-Temperature_Gate-Stacks*.pdf
│   ├── Hot_carrier_reliability_in_ultra-scaled_sige_channel_p-FinFETs.pdf
│   ├── Key_parameters_driving_transistor_degradation_in_advanced_strained_SiGe*.pdf
│   ├── Addressing_Key_Challenges_for_SiGe-pFin_Technologies*.pdf
│   ├── TCAD_analysis_of_SiGe_channel_FinFET_devices.pdf
│   └── The_Improvement_of_High-k_Metal_Gate_pMOSFET*.pdf
└── txt/                                   # 论文文本提取文件 (11 篇)
```

---

## 核心发现

### 六大先进节点可靠性关键特点

1. **能量解耦成为新设计自由度** — "让缺陷看不见载流子"，在不减少缺陷绝对数量的情况下改善 BTI
2. **EOT 缩放进入"材料极限区"** — Sub-1nm EOT 区域出现加速退化，IL 不能低于 ≈0.4nm 物理极限
3. **工艺-性能-可靠性的三体问题** — 金属栅厚度跷跷板、Si cap 厚度 trade-off、偶极子极性选择性
4. **低热预算成为硬约束** — 3D 顺序集成强制 <525°C，需要全新低温缺陷钝化方案
5. **三维结构带来额外可靠性效应** — FinFET 全耗尽提供额外 BTI 改善，但窄 Fin TDV/RTN 风险增加
6. **SiGe 沟道的双面性** — NBTI 本征优势（γ≈6 vs Si≈3），但超短沟 HCI 模式根本改变（HEIP）

### 三大关键工程技术

| 技术 | 物理机制 | 改善幅度 | 风险 |
|------|---------|---------|------|
| **SiGe 沟道 pMOS** | 价带偏移 ΔEv≈0.3-0.5eV → 缺陷能带解耦 | γ: 3→6, 10年 Vop +0.3-0.4V | 超短沟 HCI/HEIP |
| **LaSiOx/Al2O3 偶极子** | 人为引入能带偏移 → 定向调控 PBTI 或 NBTI | Vov +0.3V, 单金属栅多 Vth | 只能按极性选择 |
| **低温 H\* 钝化** | 钝化 SiO₂ 中 H-E' 缺陷（100-300°C） | ΔVth ↓5-10×, 寿命 +1.5-2 数量级 | 需额外工艺步骤 |

### 四个需要警惕的风险

1. **Sub-1nm EOT 加速退化** — IL 不能低于 ≈0.4nm 物理极限
2. **SiGe p-FinFET 的 HEIP** — 超短沟道中 Ioff 可突增 1000×，DC 测试可能严重低估
3. **金属栅过薄的 PBTI** — tMG <5nm 时 PBTI 可超过 NBTI 成为主导退化机制
4. **Conductance Method 低估 Dit** — TCAD 输入 1×10¹³ vs 提取 1.8×10¹²，可靠性建模需留余量

---

## 论文覆盖

| # | 作者/年份 | 出处 | 焦点 | 关键发现 |
|---|---------|------|------|---------|
| 1 | Franco 2014 | IIRW | SiGe/Ge/III-V NBTI 综述 | 缺陷带模型，γ:1.5-12 |
| 2 | Franco 2013 | TDMR | (Si)Ge pMOS NBTI+TDV | <NT>↓10×, η↓2× |
| 3 | Huard 2018 | IRPS | 应变 SiGe NBTI+HCI | kF₁₀∝exp(-0.584×%Ge), m↑ |
| 4 | Wang 2017 | IRPS | SiGe p-FinFET HCI/HEIP | Ioff↑1000×, AC 恢复缓解 |
| 5 | Arimura 2020 | VLSI | SiGe pFin 工艺集成 | PVD TiN→Dit↓3.5×, 应力↑50% |
| 6 | Cho 2017 | SSDM | SiGe FinFET TCAD | Dit<5×10¹²→性能+14% |
| 7 | Groeseneken 2014 | IEDM | Beyond-Si BTI 统一框架 | IL≥0.4nm 底线, γ≥3 最低标准 |
| 8 | Garros 2009 | IRPS | HK/MG 工艺对 BTI 影响 | N→NBTI↑2-3×, tMG<5nm→PBTI 主导 |
| 9 | Franco 2021 | ICICDT | 低热预算 BTI 方案 | H*→寿命+1.5-2ord, <525°C |
| 10 | Wu 2022 | T-ED | 偶极子晶体管验证 | LaSiOx→Vov+0.3V, Al₂O₃→Vov+0.3V |
| 11 | Yeh 2011 | TDMR | Si cap/SiGe 堆叠优化 | 最优比=0.9, ID 退化-30-50% |

---

## 使用指南

**推荐阅读路径：**

```
batch6_advanced_node.md → 第三部分（六大关键特点）→ 第五部分（汇报要点）
                                    ↓
                          深入感兴趣的单篇论文（第一部分）
                                    ↓
                          查阅原始 PDF 或提取文本验证数据
```

**按角色推荐：**

| 角色 | 推荐章节 |
|------|---------|
| 可靠性工程师 | 论文 1,2,3 (SiGe NBTI 物理) → 论文 4 (HCI/HEIP 风险) |
| 工艺集成工程师 | 论文 5 (SiGe pFin 工艺) → 论文 8 (N 扩散控制) → 论文 11 (Si cap 优化) |
| TCAD/建模工程师 | 论文 6 (SiGe 校准方法) → 论文 10 (Comphy 缺陷带建模) |
| 未来节点预研 | 论文 9 (低热预算方案) → 论文 10 (偶极子工程) |

---

## 关键技术术语

| 缩写 | 全称 | 中文 |
|------|------|------|
| SiGe | Silicon Germanium | 硅锗 |
| BTI | Bias Temperature Instability | 偏压温度不稳定性 |
| NBTI | Negative BTI | 负偏压温度不稳定性 (pMOS) |
| PBTI | Positive BTI | 正偏压温度不稳定性 (nMOS) |
| HCI / HCD | Hot Carrier Injection / Degradation | 热载流子注入 / 退化 |
| HEIP | Hot Electron Induced Punch-through | 热电子诱发穿通 |
| HKMG | High-K Metal Gate | 高 k 金属栅 |
| IL | Interfacial Layer | 界面层 (SiO₂) |
| Dit | Interface Trap Density | 界面陷阱密度 |
| TDV | Time-Dependent Variability | 时间依赖变异性 |
| γ | Voltage Acceleration Factor | 场加速因子 |
| ΔEv | Valence Band Offset | 价带偏移 |
| eWF | Effective Work Function | 有效功函数 |
| RCS | Remote Coulomb Scattering | 远程库仑散射 |
| H* | Atomic Hydrogen | 原子氢 |
| H-E' | Hydroxyl-E' center | 羟基-E' 缺陷中心 |
| CFET | Complementary FET | 互补场效应晶体管 |
| RMG | Replacement Metal Gate | 替代金属栅 |

---

## 相关资源

- 主仓库：[Device-Reliability-Review](https://github.com/fanqiexin12/Device-Reliability-Review) — BTI & HCI 知识体系全景（48 篇论文，含知识图谱和汇报大纲）

---

## 免责声明

本仓库包含的论文 PDF 仅供个人学习研究使用，版权归原出版方（IEEE、IRPS、IEDM、VLSI 等）所有。
