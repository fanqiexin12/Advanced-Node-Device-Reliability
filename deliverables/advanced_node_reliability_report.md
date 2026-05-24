# 先进节点器件可靠性论文精读翻译与汇报报告

生成日期：2026-05-23

说明：本文按正文逻辑对论文进行逐段精读翻译，剔除了 IEEE 下载声明、参考文献列表、作者简介等非正文噪声。图表部分保留为关键图表解释，方便汇报时回到原 PDF 查图。

## 一、汇报总论：先进节点器件可靠性的特点
### 可靠性瓶颈从“单个氧化层质量”转向“沟道-栅堆叠-工艺耦合”
先进节点中，EOT、Si cap、Ge 含量、QW 厚度、金属栅厚度、氮/氧扩散、低热预算和应变都会改变同一个 ΔVth 或 Ioff 结果。可靠性不能在性能设计之后补测，而要进入结构和流程共同优化。

### sub-1 nm EOT 的 Si pMOS 遇到 BTI 硬墙
界面层过薄会增强空穴向 high-k bulk 缺陷的直接隧穿，导致 NBTI 寿命快速下降。论文给出的经验是至少约 0.4 nm IL 仍有必要，否则 bulk charge trapping 会成为规格风险。

### SiGe/Ge pMOS 的机会来自载流子-缺陷能量解耦
Si cap + SiO2/HfO2 栈中，(Si)Ge 沟道 Fermi level 与缺陷带错位，使低工作电压下可访问空穴陷阱减少。高 Ge、厚 QW、薄 Si cap 是主要优化方向。

### 高迁移率材料不天然可靠
GeOx 和 InGaAs/Al2O3 可能因为缺陷能级分布宽、γ 低、载流子-缺陷耦合强而出现严重 BTI/迟滞。筛选 Beyond-Si 栈时必须看 γ、ΔNeff(Eox)、陷阱能级和随机单陷阱统计。

### Dit 是性能收益兑现的门槛
SiGe FinFET 的迁移率优势可能被高 Dit 吞噬。TCAD 文章给出工程阈值：Dit 控制在约 5e12 cm^-2 eV^-1 以下，才可能实现约 14% 的 SiGe 性能 boost。

### 氧和氮扩散是 HK/MG 可靠性的暗线
SiGe pFin 中氧扩散/GeO 反应决定 Dit；HK/MG 中氮到达 Si 界面会同时恶化 NBTI 和迁移率；金属栅厚度又通过氧空位和 N 钝化改变 PBTI。

### 低热预算节点要用缺陷能带工程替代高温退火
Sequential 3D、stacked nanosheet、CFET 限制传统 high-temperature reliability anneal。LaSiOx/Al2O3 界面偶极和低温原子氢处理代表新的可靠性修复路线。

### HCI 机理在超缩放 SiGe pFinFET 中发生变化
低/中 Vg 下热电子俘获主导，可能引起 HEIP 和 Ioff 增加；真实 AC 条件下 NBTI 阶段又会恢复/补偿部分电子俘获，因此 DC HCI 不能直接代表电路可靠性。

### 应变是双刃剑
压应变和 Ge 含量可降低 NBTI，但应变提升驱动电流后可能增强 HCI。NBTI/HCI 需要 BAT 和 energy-driven model 联合建模，不能用单一经验因子覆盖。

### 可靠性评估正在从平均值走向分布尾部
纳米器件中每个器件只有少量活跃陷阱，单陷阱步高和陷阱数的统计分布决定芯片高百分位失效。SiGe 优化的收益会在尾部分布中被放大。

## 二、工程检查清单
| 维度 | 汇报/评审时要问的问题 |
|---|---|
| 沟道材料 | 明确 Ge 含量、QW 厚度、Si cap 厚度或 Si cap/SiGe 比值；避免只报告迁移率。 |
| 界面质量 | 测 Dit/Nit、C-V hysteresis、frequency dispersion，并区分界面态与 bulk trap。 |
| 栅堆叠 | 记录 IL 厚度、HfO2/Al2O3/LaSiOx/HfON、金属沉积方式、金属栅厚度、封帽和 PDA。 |
| 热预算 | 说明是否省略 reliability anneal；对 top-tier/stacked nanosheet 采用低温修复方案。 |
| BTI 指标 | 同时给 ΔVth(t)、Vop@10 years、γ、R/P 分解、Not/Nit、工作电压外推。 |
| HCI 指标 | 覆盖低/中 Vg、Ioff/Idsat 关联、AC 恢复、off-state HCI，而非只做传统 DC worst-case。 |
| 建模 | 使用 defect-band/BAT/energy-driven/TCAD 将工艺旋钮映射到物理机制。 |
| 量产风险 | 看分布高百分位、单陷阱统计和布局应变效应，而不只看大面积器件平均值。 |

## 三、论文清单
| 编号 | 论文 | 主题 | 文件名 |
|---|---|---|---|
| P01 | Addressing Key Challenges for SiGe-pFin Technologies: Fin Integrity, Low-DIT Si-cap-free Gate Stack and Optimizing the Channel Strain | SiGe pFinFET 集成、氧控制、低 Dit 栅堆叠与沟道应变 | Addressing_Key_Challenges_for_SiGe-pFin_Technologies_Fin_Integrity_Low-DIT_Si-Cap-Free_Gate_Stack_and_Optimizing_the_Channel_Strain.pdf |
| P02 | BTI reliability of advanced gate stacks for Beyond-Silicon devices: challenges and opportunities | Beyond-Si 栅堆叠 BTI 框架、carrier-defect decoupling、随机变异 | BTI_reliability_of_advanced_gate_stacks_for_Beyond-Silicon_devices_Challenges_and_opportunities.pdf |
| P03 | BTI Reliability of high-mobility channel devices: SiGe, Ge and InGaAs | SiGe/Ge/InGaAs 高迁移率沟道 BTI 机会与风险 | BTI_reliability_of_high-mobility_channel_devices_SiGe_Ge_and_InGaAs.pdf |
| P04 | Detrimental impact of technological processes on BTI reliability of advanced high-k/metal gate stacks | HK/MG 工艺对 NBTI/PBTI/迁移率的耦合影响 | Detrimental_impact_of_technological_processes_on_BTI_reliability_of_advanced_high-K_metal_gate_stacks.pdf |
| P05 | Hot Carrier Reliability in Ultra-Scaled SiGe Channel p-FinFETs | SiGe pFinFET 热载流子退化、HEIP、AC 恢复 | Hot_carrier_reliability_in_ultra-scaled_sige_channel_p-FinFETs.pdf |
| P06 | Key parameters driving transistor degradation in advanced strained SiGe channels | 应变、Ge 含量、N 含量对 NBTI/HCI 的物理建模 | Key_parameters_driving_transistor_degradation_in_advanced_strained_SiGe_channels.pdf |
| P07 | LaSiOx- and Al2O3-Inserted Low-Temperature Gate-Stacks for Improved BTI Reliability in 3-D Sequential Integration | 3D 顺序集成低热预算栅堆叠、LaSiOx/Al2O3 缺陷能级解耦 | LaSiOx-_and_Al2O3-Inserted_Low-Temperature_Gate-Stacks_for_Improved_BTI_Reliability_in_3-D_Sequential_Integration.pdf |
| P08 | NBTI Reliability of SiGe and Ge Channel pMOSFETs With SiO2/HfO2 Dielectric Stack | (Si)Ge pMOS NBTI 机制、Si cap/QW/Ge 优化、随机变异 | NBTI_Reliability_of_SiGe_and_Ge_Channel_pMOSFETs_With__hboxSiO_2_hboxHfO_2_Dielectric_Stack.pdf |
| P09 | Novel low thermal budget gate stack solutions for BTI reliability in future Logic Device technologies | 未来逻辑器件低热预算 BTI、nMOS 偶极、pMOS 原子氢 | Novel_low_thermal_budget_gate_stack_solutions_for_BTI_reliability_in_future_Logic_Device_technologies__Invited_paper.pdf |
| P10 | TCAD analysis of SiGe channel FinFET devices | SiGe FinFET TCAD 校准、Dit、应力和性能投影 | TCAD_analysis_of_SiGe_channel_FinFET_devices.pdf |
| P11 | The Improvement of High-k/Metal Gate pMOSFET Performance and Reliability Using Optimized Si Cap/SiGe Channel Structure | Si cap/SiGe 厚度比优化、性能/NBTI/HCI 共同改善 | The_Improvement_of_High-k_Metal_Gate_pMOSFET_Performance_and_Reliability_Using_Optimized_Si_Cap_SiGe_Channel_Structure.pdf |

## 四、逐篇精读翻译
### P01 Addressing Key Challenges for SiGe-pFin Technologies: Fin Integrity, Low-DIT Si-cap-free Gate Stack and Optimizing the Channel Strain

- 文件：`Addressing_Key_Challenges_for_SiGe-pFin_Technologies_Fin_Integrity_Low-DIT_Si-Cap-Free_Gate_Stack_and_Optimizing_the_Channel_Strain.pdf`
- 主题：SiGe pFinFET 集成、氧控制、低 Dit 栅堆叠与沟道应变
- 工程一句话：SiGe pFin 的可靠性窗口不是单纯的 high-k 配方问题，而是 STI liner、氧扩散、金属电极、GeO 化学和源漏应变的一体化问题。

#### 摘要精翻
本文指出，SiGe pFin 技术的可靠性首先取决于氧在鳍表面和栅堆叠中的可控性。优化 SiN liner 可以保护 SiGe 鳍在 FCVD STI 致密化退火中不被氧化；在无 Si cap 的 SiGe 栅堆叠中，需要抑制氧扩散，或利用金属电极对 GeO 的清除，才能获得低界面态密度 Dit。通过替换 HfO2 为低氧扩散介质，作者证明金属沉积方式和 HfO2 氮化对 Dit 的影响本质上与氧扩散相关。最后，使用 B 掺杂 Si0.4Ge0.6 源漏时，Si0.7Ge0.3 pFin 比 Si pFin 获得更高沟道应变，与 TCAD 预测一致。

#### 引言精翻
1. 高迁移率沟道是继续提升强缩放 CMOS 性能的重要手段之一。低 Ge 含量 SiGe 对 pFET 很有吸引力，但嵌入式源漏形成时的鳍凹槽会带来衬底诱导应变损失，SiGe 沟道与 SiGe 源漏之间的晶格失配也比 Si 沟道情形更小，因此必须重新确认 SiGe 鳍在应变收益上的优势。
2. 在缩小 pitch 的器件中，FCVD 用于改善 STI 填充，但它需要氧化气氛下的较高热预算致密化退火。SiGe 比 Si 更容易氧化，因此鳍完整性面临风险；栅形成过程中 SiGe 表面的额外氧化也会推高 Dit。本文把 SiN liner、GeO 清除、氧扩散控制和沟道应变放在同一个集成问题中讨论。

#### 实验与结果精翻
1. SiN liner 在鳍刻蚀后、FCVD SiO2 沉积前引入，并在 dummy gate oxide 之前移除。未优化 liner 时，SiGe 鳍中部发生严重变窄，原因是 SiGe 被氧化后又以 SiGeO 形式被移除；优化 liner 后，鳍氧化被抑制，STEM 显示鳍形貌得以保持。
2. 电容实验模拟 FinFET 流程后，100 kHz 下提取的 Dit 表明 SiN 沉积、FCVD 致密化退火和 SiN 移除对 SiGe 表面影响很小。这说明 liner 本身不是可靠性风险点，真正风险来自后续氧进入 SiGe/栅介质界面。
3. 无 Si cap SiGe 栅堆叠中，PVD TiN/W 相比 ALD TiN/W 显著降低 Dit；ALD TiN/W 的较高 Dit 可由 NH3 high-k PDA 缓解。作者将其解释为：PVD TiN 诱导额外 GeO 清除，而 NH3 PDA 降低 ALD 金属释放氧并穿过 HfO2 扩散的能力。
4. 当 HfO2 被 HfON 或 5 nm SiO2 取代时，PVD 与 ALD 金属沉积带来的 Dit 差异明显减弱，说明 PVD-TiN/W 的低 Dit 收益来自对 GeO 的氧清除；当介质本身氧扩散率较低时，这条路径被抑制。
5. NBD 测量显示，采用相同版图和 Si0.4Ge0.6:B 源漏时，Si0.7Ge0.3 FinFET 的水平晶格失配约为 -1.2%，高于 Si FinFET 的约 -1%。应力仿真进一步说明，虽然 SiGe 鳍凹槽会引起应力松弛，但嵌入式源漏产生的应力可以补偿并最终带来更高沟道压应力。

#### 结论精翻
1. SiGe FinFET 集成的关键是控制 SiGe 表面氧化。FCVD STI 模块中的鳍氧化可由 SiN liner 抑制，而栅堆叠模块中的 SiGe 沟道表面额外氧化会导致 Dit 升高。只要 SiGe 鳍被完整集成，SiGe 鳍相对 Si 鳍可获得更高沟道应变，从而进一步增强迁移率收益。

#### 关键图表解释
- Fig. 1-3：展示 SiN liner 在 STI 模块中的集成位置、未优化/优化 liner 的 STEM 对比，以及流程模拟电容实验中的 Dit。工程含义是：liner 是保护 SiGe 鳍的必要工艺窗口，不应只看电学结果，还要看鳍几何完整性。
- Fig. 4-7：把 GeO 清除、ALD/PVD TiN/W、NH3 PDA、HfON/Al2O3/SiO2 替换放在同一氧扩散框架下。核心信息是 Dit 不是单个材料参数，而是氧释放、氧扩散和 GeO 反应共同决定。
- Fig. 8-9：NBD 与 Sentaurus Process 显示 SiGe pFin 的应变优势。对汇报很有价值，因为它把可靠性控制和性能收益连接起来：保护鳍完整性不是保守动作，而是释放 SiGe 迁移率收益的前提。

### P02 BTI reliability of advanced gate stacks for Beyond-Silicon devices: challenges and opportunities

- 文件：`BTI_reliability_of_advanced_gate_stacks_for_Beyond-Silicon_devices_Challenges_and_opportunities.pdf`
- 主题：Beyond-Si 栅堆叠 BTI 框架、carrier-defect decoupling、随机变异
- 工程一句话：先进节点可靠性评估要从单一 ΔVth 指标升级为“缺陷能级、γ、单陷阱统计和工作电压外推”的组合。

#### 摘要精翻
本文综述 Si 与 (Si)Ge 基 sub-1 nm EOT MOSFET 的 BTI 理解，并扩展为筛选 Beyond-Si 器件的可靠性框架。Si pMOS 在 EOT 低于 1 nm 后 NBTI 可能成为继续缩放的阻断点；SiGe MOSFET 则因为载流子与介质缺陷能级解耦表现出显著改善的 BTI。作者还讨论纳米器件中随机缺陷导致的时间相关变异，并提出用场加速因子 γ 等指标筛选可接受的 Beyond-Si 栈。

#### 引言精翻
1. BTI 是 sub-1 nm EOT Si MOSFET 的关键可靠性限制。高迁移率沟道虽然能提升性能，但在进入量产考虑前，必须同时证明可靠性达标。本文把 Si、SiGe、Ge 和 III-V 栅堆叠放入统一的载流子-缺陷能量耦合框架进行比较。

#### 实验与结果精翻
1. 对 70 种 Hf 基 high-k/metal gate Si pMOSFET 的统计显示，10 年寿命允许的 Vov 随 EOT 缩小而下降，EOT 低于 1 nm 后下降加速，预测寿命远低于规格。机制是界面层变薄增强了空穴直接隧穿到 high-k bulk 缺陷的概率，至少约 0.4 nm 的 IL 对抑制大量直接隧穿仍然必要。
2. SiGe 量子阱器件使用 Si passivation layer 以兼容标准 SiO2/HfO2 栈，同时获得 1.5-2.4 倍迁移率提升。Ge 含量更高、QW 更厚、Si cap 更薄都会增强 NBTI 鲁棒性；尤其 Si cap 厚度是关键参数，薄 Si cap 同时改善可靠性并降低 Tinv。
3. SiGe 的低 NBTI 不是因为经典 NBTI 反应完全换了机制，而是因为沟道空穴与介质缺陷能级发生有利错位。在低工作电压下，更多缺陷能级对空穴捕获不再能量有利，因此表现出更低 ΔVth 和更强场加速系数 γ。
4. 在纳米器件中，每个器件只包含少量活跃陷阱，单个陷阱的阈值电压步进影响明显。优化 SiGe 栈不仅降低平均充电陷阱数，也降低单陷阱平均步高；因此在高百分位失效预测中，SiGe 的收益比大面积器件中看到的中位数收益更大。
5. 同一框架可用于筛选 Beyond-Si 栈。Ge/GeOx/Al2O3 和 InGaAs/Al2O3 的缺陷能级分布较宽、γ 较低，载流子-缺陷耦合强，因此 BTI 风险高；(Si)Ge/Si-cap/HfO2 则具有较好的能量解耦。

#### 结论精翻
1. 开发 Beyond-Si 高迁移率沟道时，不能只比较迁移率和驱动电流，BTI 必须作为核心性能指标。基于载流子-缺陷耦合的框架可以分析、基准化并筛选新栅堆叠；γ 越高，表示缺陷能量解耦越好，通常预示更好的低电压 BTI 可靠性。

#### 关键图表解释
- Fig. 1-3：sub-1 nm Si pMOS 的 Vov/EOT、Nit/Not 与 IL 厚度关系，是“传统 Si 缩放遇到 BTI 硬墙”的证据。
- Fig. 4-11：SiGe 参数优化与 defect-band 模型，说明高 Ge、厚 QW、薄 Si cap 如何把沟道 Fermi level 推离缺陷带。
- Fig. 12-14：纳米器件随机 BTI，从单陷阱数量和步高解释时间相关变异。
- Fig. 15-19：用 γ 因子比较 Beyond-Si 栈，是汇报中可作为筛选方法论的一组图。

### P03 BTI Reliability of high-mobility channel devices: SiGe, Ge and InGaAs

- 文件：`BTI_reliability_of_high-mobility_channel_devices_SiGe_Ge_and_InGaAs.pdf`
- 主题：SiGe/Ge/InGaAs 高迁移率沟道 BTI 机会与风险
- 工程一句话：材料替换必须和介质缺陷能级一起设计；迁移率收益如果伴随强 BTI/迟滞，不能直接转化为产品性能。

#### 摘要精翻
本文综述不同材料体系 FET 的 BTI。Si cap passivated SiGe/Ge pMOS 可使用标准 SiO2/HfO2 栈，并因 (Si)Ge Fermi level 与介质缺陷有利错位而表现出更低 NBTI。作者进一步用该模型解释 Ge/GeOx/high-k 和 InGaAs/high-k 中过高 BTI 的来源，并讨论降低替代材料体系电荷俘获的策略。

#### 引言精翻
1. 随着电场增强，可靠性逐渐成为先进节点继续缩放的阻断因素。高迁移率沟道是性能提升的候选路线，但其栅介质界面和缺陷能级可能让 BTI 风险被放大。本文比较 Si-passivated (Si)Ge、GeOx-based Ge 和 InGaAs/Al2O3 三类栈。

#### 实验与结果精翻
1. SiGe pMOS 早期就显示出更好的 NBTI 寿命。提高沟道 Ge 含量、增加量子阱厚度、减小 Si cap 厚度都能提升寿命；三者组合后，超薄 EOT 器件在 Gate First 和 Gate Last 集成中都可以达到足够 NBTI 可靠性。
2. SiGe 的 NBTI 时间和温度依赖与 Si 类似，但电压依赖更强。这意味着工作电压处的 ΔVth 显著降低。作者把这一点归因于 SiGe 价带与 SiO2/HfO2 缺陷能级的错位：低电压下可被空穴占据的缺陷比例降低。
3. 厚 Si cap 会削弱该优势。原因是空穴溢出到 Si cap，并且在恒定电场基准下，cap 上额外电压降会把沟道 Fermi level 向下推，使更多氧化物缺陷对空穴俘获变得能量有利。
4. 随机 BTI 方面，优化 SiGe 纳米器件不仅平均充电陷阱数更少，单个缺陷的 ΔVth 步高也更小。原因是靠近沟道、静电影响最大的缺陷反而最不容易从 SiGe 沟道俘获空穴。
5. GeOx-based Ge 和 InGaAs/Al2O3 则是反例：它们往往显示大的迟滞、PBTI/NBTI shift 和较弱电压加速，说明载流子与宽分布的氧化物缺陷能级耦合强。解决方向不是只追求高 k，而是进行缺陷能级工程、界面层选择和热预算优化。

#### 结论精翻
1. 高迁移率沟道的可靠性不能用材料迁移率直觉判断。SiGe/Ge pMOS 的优势来自 Si cap + SiO2/HfO2 栈带来的能量解耦；GeOx 和 InGaAs/Al2O3 的风险来自强缺陷耦合。筛选材料体系时，应优先看 carrier-defect alignment 和 γ，而不只看初始 Id-Vg。

#### 关键图表解释
- Fig. 1：三类栅堆叠结构并列，适合在 PPT 中作为材料体系地图。
- Fig. 2-5：SiGe 参数优化与随机单陷阱统计，说明薄 Si cap 同时降低 Tinv、陷阱数和单陷阱步高。
- Fig. 8-12：GeOx 和 InGaAs 的迟滞与 PBTI 证据，支撑“高迁移率材料不必然高可靠”的结论。

### P04 Detrimental impact of technological processes on BTI reliability of advanced high-k/metal gate stacks

- 文件：`Detrimental_impact_of_technological_processes_on_BTI_reliability_of_advanced_high-K_metal_gate_stacks.pdf`
- 主题：HK/MG 工艺对 NBTI/PBTI/迁移率的耦合影响
- 工程一句话：HK/MG 栈的可靠性不是 NBTI 或 PBTI 单目标优化，而是 N 扩散、O 空位、金属厚度、迁移率和 Vt 的多目标折中。

#### 摘要精翻
本文系统研究多种先进介质栈的迁移率和 BTI。作者证明迁移率和 NBTI 强相关，并受氮物种扩散到 Si 界面的影响。减薄金属栅可降低迁移率退化和 NBTI，但会强烈增强 PBTI，原因是栅氧化物内发生复杂反应。因此必须寻找金属栅厚度的折中，以同时满足性能和可靠性。

#### 引言精翻
1. HK/MG 栈的 BTI 机制比传统 SiON/Poly-Si 更依赖工艺。不同 high-k、金属电极、氮化、封帽和热处理组合会形成各自独特的栅堆叠可靠性，因此需要把可靠性退化追溯到具体工艺反应，而非只按材料名称分类。

#### 实验与结果精翻
1. 实验覆盖 HfSiO(N)、HfZrO、HfO2 等 high-k 与 TaN、TiN、WN、TaC 等金属栅组合。high-k 厚度约 1.5-3 nm，底部 SiO2 约 0.7-1 nm，金属栅厚度 3-15 nm，并经过 1050°C spike anneal。
2. NBTI 对 Si/SiO2 底界面退化高度敏感。氮进入底部氧化层或从 HfSiON 氮化步骤扩散到 pedestal oxide 后，会显著增加 NBTI shift；同时氮通过库仑散射降低电子和空穴迁移率。Nit、NBTI 与迁移率退化之间呈强相关，说明氮到达底界面后同时成为性能和可靠性的杀手。
3. 不同 HK/MG 组合可分出可靠性族群：非氮化氧化物配合 TaN/TaC 等栅可得到较好结果；SiO2/HfSiON 等氮到达底界面的栈表现较差。这一规律说明 NBTI 主要由底界面化学状态控制。
4. PBTI 呈现相反趋势。厚 TiN PVD 栅下薄 high-k 的 PBTI 通常较低；但当 TaN 或 TiN ALD 金属栅厚度低于约 5 nm 时，PBTI 急剧增强，甚至可能比 NBTI 更关键。
5. SIMS 显示薄 TaN 栈中氧可以贯穿整个 TaN 膜，Si 也可能从 Poly-Si 向 HK/TaN 界面扩散。作者提出：薄金属栅促进 high-k 中氧向金属扩散并形成氧空位，导致 PBTI；厚金属栅则阻止 Si 扩散，并可能让氮钝化 high-k bulk 氧空位，从而降低 PBTI。
6. 因此，减薄金属栅会改善 NBTI 和迁移率，但恶化 PBTI；增厚金属栅可抑制 PBTI，却可能通过氮扩散加重 NBTI/迁移率退化。这是 HK/MG 栈的典型工艺折中。

#### 结论精翻
1. 大范围栅堆叠实验表明，迁移率和 NBTI 由扩散至 Si 界面的氮物种共同控制。减薄金属栅有利于降低迁移率退化和 NBTI，却会因氧空位/界面反应显著增强 PBTI。因此必须优化金属栅厚度，而不能单独追求某一类 BTI 指标。

#### 关键图表解释
- Fig. 3-7：N 含量、Nit、NBTI 和迁移率之间的相关性，是“氮到界面即性能/可靠性双杀”的证据。
- Fig. 12-15：金属栅厚度与 PBTI 的关系，说明薄金属栅下 oxygen scavenging/氧空位生成会成为主导风险。
- Fig. 16-18：Vt、EOT、迁移率、NBTI、PBTI 的综合折中，是做工艺窗口决策最直接的一组图。

### P05 Hot Carrier Reliability in Ultra-Scaled SiGe Channel p-FinFETs

- 文件：`Hot_carrier_reliability_in_ultra-scaled_sige_channel_p-FinFETs.pdf`
- 主题：SiGe pFinFET 热载流子退化、HEIP、AC 恢复
- 工程一句话：SiGe pFinFET 的 HCI 需要用动态工况评估；只看连续 DC HCI 会高估或误判真实电路退化形态。

#### 摘要精翻
本文研究 RMG Si1-xGex(x=20%) p-FinFET 在 DC/AC 应力下的热载流子退化。作者发现，对典型 CMOS 逻辑更相关的低到中等 Vg 偏置，热电子注入成为主导退化机制。强缩放 SiGe p-FinFET 中过量电子俘获会缩短有效沟道长度并显著增加 Ioff。作者还提出包含 HCI/NBTI/off-state HCI 的 AC 测试流程，以更接近电路工作条件评估退化，并发现 HCI 中俘获电子的影响可在后续 NBTI 阶段恢复或被空穴补偿。

#### 引言精翻
1. SiGe pMOS 具有高空穴迁移率、Vt 调节灵活性和改善的 NBTI，但要成为先进节点方案，必须完整评估所有可靠性项。本文重点关注 Ldesign=20 nm 的超缩放 SiGe pFinFET 在低到中等 Vg 区域的 HCI 可靠性。

#### 实验与结果精翻
1. 测试对象为 x=20% 的 p 型 SiGe bulk FinFET。低/中 Vg DC 与 AC 热载流子应力在室温下进行，AC pulse-on-time 可低至 100 ns。周期性中断应力测量 Idlin、Ioff、Idsat 和反向饱和电流 Issat。
2. 与相同栅堆叠的 Si 参考相比，SiGe pFinFET 在低/中 Vg HCS 下表现出更强热电子注入和俘获、较少空穴俘获。Si 器件中 HCS 使多个电流分量下降，说明 Nit 生成和空穴俘获占主导；SiGe 中 Idsat 反而随应力时间单调增加，显示热电子俘获占主导。
3. 中等 Vg 且较高 Vd 的 HCS 会导致 HEIP。热电子注入栅氧或 STI 区域后，近漏端或器件角落表面被反型，有效沟道长度缩短，从而 Ioff 急剧增加。Ioff/Ioff0 与 |ΔIdsat%| 在不同 stress 条件下呈一一对应，可用 ΔIdsat 模型外推 Ioff 限制寿命。
4. 电子去俘获在 HCI 移除后即发生；负 Vg 恢复，即 NBTI 偏置阶段，会加速去俘获。off-state HCI 只能重新填充小部分已释放缺陷，并很快饱和，说明实际 CMOS 切换中 HCI 俘获的大部分电子会在后续周期恢复。
5. AC HCD 在 10^2-10^5 Hz 范围内频率依赖较弱，但 pulse-off 期间的栅电压会影响恢复。作者提出一个 AC 周期内包含 HCI、NBTI 和 off-state HCI 的测试方法；当 HCI 时间只占总周期约 2% 时，HCI 导致的电子俘获大部分被后续 NBTI 补偿。

#### 结论精翻
1. 超缩放 SiGe pFinFET 的 HCI 可靠性不能套用传统 pFET 热空穴/Nit 主导图像。低/中 Vg 下热电子注入是主导机制，可引起 Ioff 增加和 HEIP；但在真实 AC 电路条件中，NBTI 阶段会恢复或掩蔽相当一部分电子俘获，因此可靠性测试应包含 HCI/NBTI/off-state HCI 的序列。

#### 关键图表解释
- Fig. 1-2：Si 与 SiGe 的 HCS 电流演化对比和 HEIP 后 Id-Vg 变化，说明 SiGe 的 HCI 机理换成热电子俘获。
- Fig. 3-5：Idsat 增强与 Ioff 增加的相关性，可作为 Ioff-limited lifetime 外推入口。
- Fig. 6-10：恢复、AC 频率、pulse-off Vg 与三阶段 AC 测试，强调电路相关应力必须考虑恢复/补偿。

### P06 Key parameters driving transistor degradation in advanced strained SiGe channels

- 文件：`Key_parameters_driving_transistor_degradation_in_advanced_strained_SiGe_channels.pdf`
- 主题：应变、Ge 含量、N 含量对 NBTI/HCI 的物理建模
- 工程一句话：应变既是性能增益源，也是可靠性调制源；NBTI 与 HCI 对应变的响应方向不同，必须做联合建模。

#### 摘要精翻
本文对压应变、沟道 Ge 含量和栅堆叠 N 含量如何共同影响 pMOS 退化给出物理解释。作者认为压应变和 Ge 含量对 NBTI 的影响都与沟道能带结构改变有关；理论与实验符合良好。HCI 的工艺依赖则可由 energy-driven model 解释。

#### 引言精翻
1. 先进 FDSOI 节点通过应变 SiGe 沟道提升 pMOS 速度。Ge 带隙降低、单轴压应变引起的有效质量变化会提高迁移率并改变 Vth，但这些变化也会调制 NBTI/HCI。本文试图把 Ge、应变和栅堆叠氮含量放入统一物理模型。

#### 实验与结果精翻
1. 器件为 14 nm UTB-FDSOI pMOS，6 nm SOI/cSiGe 薄膜、20 nm BOX、dual work-function gate-first HKMG，并改变沟道 Ge 含量 25%-35% 和栅堆叠 N 含量。这样可以分离沟道贡献和栅堆叠贡献。
2. NBD 显示 STI 后应变在 active 边缘松弛，远离 STI 时单轴压应变增强。Vth 与压应变呈线性关系，模型用带隙收窄、价带态密度变化和 body coefficient 描述。实验显示低应变处 NBTI Vth 漂移更大，高应变可减小 NBTI 漂移；作者解释为 NBTI 后 body coefficient 增加，使应变调制更明显。
3. BAT 模型把 Vth 漂移拆为界面陷阱生成 Vit、预存缺陷空穴俘获 Vht 和氧化物陷阱生成 Vot。对不同 Ge/N split 的 stress/recovery 和电压加速均能拟合。拟合结果显示 Vot generation 与 N 含量相关，N 越高氧化物陷阱生成越强；Nit generation 对给定 Ge 含量下的 N 不敏感，但随 Ge 含量增加而降低。
4. 作者进一步用界面陷阱生成物理解释 kF10 随 Ge 含量变化：应变 SiGe 中价带分裂、out-of-plane hole mass 和势垒 φB 共同决定 Si-H bond breaking 相关速率。理论与实验 kF10 趋势吻合。
5. HCI 方面，应变提升驱动电流，因此更大压应变会增强 HCI 退化，与 NBTI 的趋势相反。energy-driven model 能用一组参数复现不同 Vg/Vd 和布局 SA 下的 Idlin degradation；BTI-HCI 耦合因子约 0.45，并对 Vg/Vd 与 SA 变化保持相近。

#### 结论精翻
1. 本文首次定量解释了先进 CMOS 中压应变和 Ge 含量对 NBTI 的影响。BAT 模型能捕获沟道和栅工艺依赖；energy-driven model 能解释 HCI 的应变依赖。结果可从 14 nm FDSOI 扩展到 bulk 或 FinFET，并为布局相关 NBTI/HCI 建模提供物理依据。

#### 关键图表解释
- Fig. 2-6：从 NBD 应变分布到 Vth-应变模型，是连接版图/STI 与可靠性的关键证据。
- Fig. 12-18：BAT 模型分解 Ge/N 对 Vit、Vot 的影响，适合作为“先进节点要模型驱动可靠性”的证明。
- Fig. 19-23：HCI energy-driven model 与 SA 依赖，说明 NBTI 与 HCI 对应变的方向可能相反。

### P07 LaSiOx- and Al2O3-Inserted Low-Temperature Gate-Stacks for Improved BTI Reliability in 3-D Sequential Integration

- 文件：`LaSiOx-_and_Al2O3-Inserted_Low-Temperature_Gate-Stacks_for_Improved_BTI_Reliability_in_3-D_Sequential_Integration.pdf`
- 主题：3D 顺序集成低热预算栅堆叠、LaSiOx/Al2O3 缺陷能级解耦
- 工程一句话：低热预算节点要从“高温退火修缺陷”转向“界面偶极移动缺陷能级”；但 n/p MOS 的偶极方向和残留层容忍度必须分开设计。

#### 摘要精翻
3D 顺序集成要求在低热预算（<525°C）下形成可靠 HKMG 栈。省略传统高温 gate-stack anneal 会导致过高介质缺陷密度。作者在平面晶体管和 FinFET 中验证：在 SiO2/HfO2 界面插入 LaSiOx（面向 nMOS）或 Al2O3（面向 pMOS）可以调控 high-k band lineup，减少电荷俘获并改善 BTI，同时评估其对载流子迁移率的影响。

#### 引言精翻
1. 3D sequential integration 通过在已完成底层器件上继续制造上层器件提高密度和功能。但上层制程热预算必须低，以免破坏底层器件和 BEOL。因此，受热预算影响很强的 gate-stack BTI 可靠性需要新的低温方案。

#### 实验与结果精翻
1. 作者先在 MOS 电容中验证 LaSiOx/Al2O3 插入，再进入平面晶体管以评估迁移率，最后延伸到 FinFET。LaSiOx 和 Al2O3 的核心作用是产生界面偶极，移动 high-k 缺陷能带相对沟道 Fermi level 的位置，从而降低电子或空穴俘获。
2. nMOS PBTI 与 pMOS NBTI 需要不同方向的缺陷能级工程。LaSiOx 有利于 nMOS PBTI，Al2O3 有利于 pMOS NBTI。改善幅度超过普通 EOT constant-Eox scaling trend，因此不能仅归因于 EOT 变化，而是缺陷能量解耦的结果。
3. 迁移率方面，LaSiOx 插入样品可得到改善的电子迁移率；Al2O3 虽有材料缺陷顾虑，但在 pMOS 中只带来有限或无明显空穴迁移率惩罚。可靠性改善和迁移率保持共同支持该方案。
4. 简化 dual gate-stack 集成时，如果 Al2O3（为空穴陷阱解耦）残留在 nMOS 栈中，即使位于有利的 LaSiOx 之上，也会产生严重 PBTI 惩罚。相反，pMOS 栈对有残留 LaSiOx 位于 Al2O3 之上的情况更容忍。因此作者提出 pMOS 使用 LaSiOx-on-Al2O3、nMOS 使用 LaSiOx 的简化方案。
5. 该可靠性收益也在 FinFET 平台得到验证，说明界面偶极/缺陷解耦不仅是电容结构效果，具备三维器件架构兼容性。

#### 结论精翻
1. LaSiOx 与 Al2O3 插入可作为低热预算器件（如 3D sequential top-tier）中改善 BTI 的有效方案。它们通过缺陷能级解耦改善可靠性，同时保持或改善迁移率。简化集成方案中，LaSiOx-on-Al2O3 for pMOS 与 LaSiOx for nMOS 更有前景。

#### 关键图表解释
- Fig. 1：3D sequential 结构和 stacked FinFET 截面，提供应用背景。
- Fig. 4-7：Comphy 与十年 Vov/EOT benchmark，证明插入层收益超过 EOT 缩放趋势。
- Fig. 10-16：相同插入层对 nMOS/pMOS 的相反影响和迁移率结果，揭示偶极方向不能一刀切。

### P08 NBTI Reliability of SiGe and Ge Channel pMOSFETs With SiO2/HfO2 Dielectric Stack

- 文件：`NBTI_Reliability_of_SiGe_and_Ge_Channel_pMOSFETs_With__hboxSiO_2_hboxHfO_2_Dielectric_Stack.pdf`
- 主题：(Si)Ge pMOS NBTI 机制、Si cap/QW/Ge 优化、随机变异
- 工程一句话：SiGe pMOS 的 NBTI 优化有清晰旋钮：Ge fraction、QW 厚度、Si cap 厚度、IL/HfO2 缺陷能带；其中 Si cap 是性能/可靠性/界面质量的核心折中。

#### 摘要精翻
由于 NBTI 显著降低，(Si)Ge 沟道 pMOSFET 在超薄 EOT 下仍可提供足够可靠性。作者将 SiO2/HfO2 栈中 Ge-based channel 的优越 NBTI 归因于界面前驱缺陷可用性降低，以及由于能量解耦导致沟道载流子与栅介质缺陷相互作用显著减弱。该优势在不同工艺和架构中均可复现，并降低纳米器件时间相关变异。

#### 引言精翻
1. 缩放 CMOS 中电场不断升高，可靠性成为后续节点的核心限制。SiGe/Ge channel quantum well 技术可提升 pMOS 迁移率和 Vt 调节，但复杂栅堆叠的可靠性此前存在疑问。本文回顾一系列 SiGe/Ge pMOS NBTI 实验并提出模型。

#### 实验与结果精翻
1. 器件采用压应变 Si1-xGex 或 Ge channel，上方外延薄 Si cap 用于表面钝化并形成常规 SiO2/HfO2 栈。Si cap 厚度 0.65-2 nm，SiGe 厚度 3-7 nm，Ge 含量最高 55%，也包括 relaxed/strained Ge。
2. NBTI 寿命随 Ge fraction 提高、QW 厚度增加、Si cap 厚度降低而改善。最强影响来自 Si cap：从 2 nm 降到 0.65 nm 时，Vop 上升且 Tinv 降低，这与 Si 中 EOT 降低通常牺牲可靠性的趋势相反。
3. 高 Ge fraction、6.5 nm 左右 QW 和约 0.8 nm thin Si cap 的组合，可在超薄 EOT 下把 10 年寿命 Vop 提升到目标 VDD 附近。作者还指出，对该 NBTI 优化 SiGe 栈，HCI 和 TDDB 并非主要顾虑。
4. NBTI kinetics 与 Si 类似：时间指数和表观温度激活能接近。但 SiGe 的 power-law prefactor 显著降低，并且 Eox 加速更强。ΔVth 分解显示，可恢复组分 R（预存氧化物陷阱空穴俘获）和永久组分 P（界面态生成）均降低，其中 R 的降低对总 ΔVth 更重要。
5. 模型认为，SiGe channel 的 Fermi level 相对 SiO2/HfO2 缺陷带发生有利偏移，使较少缺陷能级可以俘获沟道空穴。Si cap 越厚，其电压降越大，沟道 Fermi level 被推低，更多缺陷可访问，因此 NBTI 变差。
6. 界面态生成方面，薄 Si cap 可能伴随 Ge segregation，减少 Pb0/Si-H 前驱缺陷，从而降低 ΔNit；但也可能在初始界面质量上带来权衡。因此，性能和可靠性之间仍需平衡。
7. 在纳米器件随机变异中，优化 SiGe 栈降低平均陷阱数和单陷阱影响，显著改善高百分位工作器件比例。该优势对实际芯片更重要，因为芯片关注的是大规模器件群体尾部，而非单个大面积器件中位数。

#### 结论精翻
1. (Si)Ge/SiO2/HfO2 pMOS 的优越 NBTI 是工艺和架构相对独立的趋势，来自载流子-缺陷能量解耦和界面前驱缺陷降低。优化方向是高 Ge、足够厚 QW、薄但可控的 Si cap；这种优化同时降低时间相关变异，为超薄 EOT pMOS 提供可靠性路线。

#### 关键图表解释
- Fig. 2-4：Ge fraction、QW、Si cap 对寿命和 Vop 的影响，是 SiGe NBTI 优化的核心证据。
- Fig. 5-8：NBTI kinetics、R/P 分解和 defect-band 模型，解释为什么薄 Si cap 反而改善可靠性。
- Fig. 12-14：跨工艺/架构 benchmark 和随机变异预测，适合支撑“不是个别工艺偶然现象”的结论。

### P09 Novel low thermal budget gate stack solutions for BTI reliability in future Logic Device technologies

- 文件：`Novel_low_thermal_budget_gate_stack_solutions_for_BTI_reliability_in_future_Logic_Device_technologies__Invited_paper.pdf`
- 主题：未来逻辑器件低热预算 BTI、nMOS 偶极、pMOS 原子氢
- 工程一句话：未来低热预算节点会把可靠性修复从高温退火转移到低温缺陷钝化和能带调控；nMOS 与 pMOS 的最佳处理路径不同。

#### 摘要精翻
本文讨论兼容 sequential 3D、stacked nanosheets 和 CFET 的低热预算栅堆叠方案。nMOS 中，在 SiO2 IL 和 high-k 之间形成界面偶极可改善 PBTI 并用单一金属实现有效功函数调节，而几乎不影响 EOT 和物理厚度。pMOS 中，在 HKMG 前对 SiO2 IL 做低温原子氢处理可大幅改善 NBTI，超过传统高温 reliability anneal 或 high-k first 方案。

#### 引言精翻
1. Sequential 3D 和 stacked nanosheet/CFET 对热预算和垂直 pitch 提出新限制。传统 RMG 的高温 reliability anneal 约 900°C，可降低介质缺陷，但会破坏底层器件和互连，也可能不适用于紧凑 nanosheet 垂直间距。省略该退火会显著恶化 nMOS PBTI 和 pMOS NBTI。

#### 实验与结果精翻
1. 低热预算 as-deposited RMG HKMG 栈中，HfO2 近 Si conduction band 的浅缺陷限制 nMOS PBTI，SiO2 IL 近 Si valence band 的深缺陷和界面稳定性限制 pMOS NBTI。因此 nMOS 和 pMOS 需要不同方案。
2. nMOS 方案是在 SiO2 上沉积 La-based 薄层形成负偶极，使 HfO2 bandgap 上移，降低有效功函数 eWF，并减少 Si 导带电子与 HfO2 浅缺陷的相互作用。Comphy 和实验均显示 PBTI Vth shift 随偶极工程降低，同时该方案可作为单一 gate metal 的 multi-Vth 调节方法。
3. pMOS 方案是 HKMG 前用 remote plasma 让 SiO2 IL 暴露于原子氢 H*。ab-initio 指出 H-E' 等空穴陷阱可被原子氢低温钝化。实验表明 100°C 即可显著改善 NBTI；300°C 可缩短处理时间或改善较厚 IL。对 0.6 nm 超薄 IL，需要后续 H2 sintering 重新钝化 Pb 界面缺陷以控制 EOT。
4. H* 处理后，NBTI 改善与 eWF 增加呈明确相关，说明固定正电荷和空穴陷阱密度被降低。三种 IL 厚度（0.6/1.2/1.8 nm）中，低温 H* 方案都在 Vov/EOT benchmark 上超过传统 RMG high-temperature reliability anneal 或 high-k first。

#### 结论精翻
1. 未来逻辑节点由于 sequential 3D 和 stacked nanosheet 的热预算/间距限制，需要新型 BTI 与功函数调节方案。nMOS 可通过 SiO2/high-k 界面偶极改善 PBTI 并降低 eWF；pMOS 可通过低温原子氢钝化 SiO2 IL 空穴陷阱，显著改善 NBTI 并增加 eWF。

#### 关键图表解释
- Fig. 1-3：从架构限制到低热预算缺陷带，明确为什么传统 anneal 不再可用。
- Fig. 4-6：La-based interface dipole 对 nMOS PBTI 和 eWF 的双重作用。
- Fig. 8-10：H-E' 缺陷、H* 处理和 Vov/EOT benchmark，是 pMOS 低温 NBTI 方案的主证据。

### P10 TCAD analysis of SiGe channel FinFET devices

- 文件：`TCAD_analysis_of_SiGe_channel_FinFET_devices.pdf`
- 主题：SiGe FinFET TCAD 校准、Dit、应力和性能投影
- 工程一句话：先进节点 SiGe 可靠性需要 TCAD 与实验互校；Dit 不是报告上的一个数，而是决定性能 boost 能否兑现的门槛。

#### 摘要精翻
SiGe FinFET 具有不同于传统 Si FinFET 的器件元素，包括 Vth 敏感性、应力分布、长沟道迁移率和栅氧界面陷阱。作者通过实验数据校准 TCAD deck：引入复杂鳍形、应力边界条件、Dit 提取方法和材料参数，并重点处理界面陷阱，因为实验 conductance method 读出的 trap density 不等于真实陷阱分布。

#### 引言精翻
1. SiGe channel FinFET 因高空穴迁移率和工艺兼容性被视为下一代晶体管候选。但 SiGe/oxide 界面陷阱密度较高，必须用经实验校准的 TCAD deck 才能正确预测性能与可靠性。

#### 实验与结果精翻
1. 工艺仿真首先处理 SiGe 特有鳍形。SiGe 对低温退火和特殊刻蚀更敏感，湿法清洗/刻蚀中更易侵蚀，导致非传统鳍形。作者用 Bezier 曲线描述鳍截面，使 TCAD 鳍形与 TEM 匹配。
2. 应力仿真中需要改变边界条件。传统 pinned channel 无法复现实验；free channel 条件更接近短沟道应力剖面。Vth 对 Ge 含量和 fin width 很敏感，校准材料参数后 TCAD 与硬件数据吻合。
3. 长沟道迁移率显示 SiGe 相比 Si 有约 20% boost，陷阱对 mobility 的影响较小。但 CV 曲线存在频率色散，说明界面陷阱影响电容读出。作者用 TCAD 模拟 conductance method，并通过频率色散校准 trap capture cross section。
4. 陷阱不仅影响 Vth，也影响亚阈值斜率。随着 trap density 增加，Vth 升高、subthreshold slope 变差。表面中性陷阱被空穴填充后改变器件电荷状态，从而改变氧化层和表面势之间的关系。
5. 短沟道仿真综合鳍形、应力松弛、量子限制和界面陷阱。若 Dit 控制在 5e12 cm^-2 eV^-1 以下，SiGe FinFET 相对 Si FinFET 可实现约 14% 性能提升；Dit 过高则会吞噬迁移率收益。

#### 结论精翻
1. 校准后的 TCAD deck 必须包含复杂鳍形、Vth 对 fin thickness/Ge 的敏感性、free channel 应力边界、conductance method Dit 提取和 trap capture cross section。预测表明，只有 Dit 控制在约 5e12 cm^-2 eV^-1 以下，SiGe FinFET 才能获得约 14% 性能提升。

#### 关键图表解释
- Fig. 1-2：TEM/TCAD 鳍形和应力边界条件，说明几何和力学是仿真可信度前提。
- Fig. 5-8：CV 频率色散和 conductance method，强调实验 Dit 读数需经模型解释。
- Fig. 11-12：短沟道性能和 Dit 阈值，是工程决策最直接的输出。

### P11 The Improvement of High-k/Metal Gate pMOSFET Performance and Reliability Using Optimized Si Cap/SiGe Channel Structure

- 文件：`The_Improvement_of_High-k_Metal_Gate_pMOSFET_Performance_and_Reliability_Using_Optimized_Si_Cap_SiGe_Channel_Structure.pdf`
- 主题：Si cap/SiGe 厚度比优化、性能/NBTI/HCI 共同改善
- 工程一句话：Si cap/SiGe 厚度比是早期 SiGe pMOS 的关键设计旋钮；最佳点不是 cap 越厚越好，而是能兼顾界面质量、Ge 扩散、寄生沟道和载流子限制。

#### 摘要精翻
本文研究 Si cap/SiGe 层对 Hf-based high-k/metal gate SiGe pMOSFET 性能和可靠性的影响。作者提出优化 Si cap/SiGe 栈，以克服 Ge 扩散并把沟道载流子限制在应变 SiGe 层内，同时避免界面寄生沟道。优化结构可获得合适 Vth、低 C-V hysteresis、较好 Ion-Ioff、Vth rolloff、Vth 稳定性、较低界面陷阱密度，并改善 NBTI 与 HCI 退化。

#### 引言精翻
1. Hf-based high-k 与金属栅是 45 nm 之后的关键方案，SiGe 应变沟道可提高 pMOS 驱动能力。但直接在应变 SiGe 上热氧化会导致高界面态和电学退化，因此采用薄 Si cap 既提供良好界面，又抑制后续热过程中的 Ge 扩散。
2. Si cap 厚度必须优化。太厚会形成埋沟道并降低表面散射，但也可能形成低迁移率寄生 Si 沟道；太薄则界面质量和 Ge 扩散风险上升。本文通过调整 Si cap 与 SiGe 厚度比寻找性能和可靠性折中。

#### 实验与结果精翻
1. 器件基于 65 nm high-k/metal gate-first CMOS 流程，Si0.75Ge0.25 厚度 5-8 nm，Si cap 厚度 4-7 nm，Hf-based oxide 由 ALD 沉积，TiN 金属电极，S/D 用激光 spike anneal 激活以避免 high-k/metal gate 性能退化。
2. Si cap/SiGe 厚度比约 0.9（4.6/5 nm）时，在固定 off-leakage 下获得最佳驱动能力，同时 Vth 合适、Vth rolloff 和 Vth 稳定性更好。比值过低如 0.6 时 Vth 稳定性变差，可能来自 Ge out-diffusion；比值过高如 1.3 时寄生界面沟道降低压应变和驱动能力。
3. 优化比值可提高空穴迁移率，并通过 charge pumping 降低 Nit 或 border defects。C-V hysteresis 小于 5 mV，说明 high-k/IL 与 Si/SiGe substrate 间的充放电不稳定性被减轻。
4. NBTI 应力下，长沟道和短沟道器件均显示优化 Si/SiGe 比值可降低 Id degradation。其物理原因是空穴主要位于 SiGe channel，Si 表面沟道空穴浓度降低，而 NBTI 与 Si/SiO2 界面热空穴相关。
5. HCI 方面，优化 SiGe 埋沟道让载流子到达 Si/SiO2 界面前经历更多能量损失，减少有足够能量越过势垒的载流子，从而降低热载流子效应。TCAD 也确认 0.9 比值能有效将载流子和电流限制在应变 SiGe 层内。

#### 结论精翻
1. Si cap/SiGe 栈存在界面质量与沟道载流子限制之间的折中，可通过厚度比优化。约 0.9 的 Si/SiGe 比值实现合适 Vth、低 C-V hysteresis、较好 Ion-Ioff、Vth rolloff、Vth 稳定性和较低陷阱密度，并改善 NBTI 与 HCI，可作为未来 high-k/metal gate SiGe pMOS 设计方案。

#### 关键图表解释
- Fig. 2-6：厚度比 0.9 对 Ion-Ioff、Vth rolloff、Vth 稳定性和迁移率的改善，说明结构优化可同时带来性能和可靠性。
- Fig. 8-10：charge pumping 与 C-V hysteresis，支撑陷阱密度降低。
- Fig. 11-13：NBTI/HCI degradation 和 TCAD carrier/current distribution，说明埋沟道限制机制。
