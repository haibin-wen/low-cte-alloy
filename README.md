# low-cte-alloy

## 合金设计目标

共格析出强化型高强度高塑性低膨胀合金。

## 核心思路

共格 Ni₃Al 型 L1₂ 析出相强化奥氏体（FCC）合金。

- **奥氏体基体**：具备极低的热膨胀系数，用以获得最终的低膨胀性能。
- **共格 Ni₃Al 型 L1₂ 析出相**：用于获得高的拉伸屈服强度和均匀延伸率。

## 主要元素组成

Fe, Co, Ni, Cr, Ti, Al, Nb, Ta, Mo, W, V, Si, B 等元素。

## 主要相组成

奥氏体（FCC）基体 + 共格 Ni₃Al 型 L1₂ 析出相。

## 已有合金成分及性能

| 成分 (at.%) | 线性热膨胀系数 | 居里温度 Tc | 室温拉伸屈服强度 | 拉伸均匀延伸率 |
|---|---|---|---|---|
| Fe₅₃Ni₃₇Co₆Ti₃Al₁ | 2.6 × 10⁻⁶/K (298 K – 473 K) | 473 K | 1000 MPa | 15% |
| Fe₅₅Ni₃₅Co₆Ta₂Al₂ | 2.8 × 10⁻⁶/K (113 K – 473 K) | 500 K | 1040 MPa | 10% |
| Fe₅₄Ni₃₄Co₆Ti₃Al₃ | 5.8 × 10⁻⁶/K (223 K – 423 K) | 373 K | 1036 MPa | 18% |

## 设计目标

能否设计出膨胀系数更低的共格析出强化型合金？

- 线性热膨胀系数 ≤ 1.5 × 10⁻⁶/K
- 居里温度 Tc ≥ 450 K
- 室温拉伸屈服强度 ≥ 1000 MPa
- 拉伸均匀延伸率 ≥ 10%

## 关于求解路径

这是一个材料学的科学问题。可选择的方式方法很多——本文档不指定具体方法。机器学习是其中一个最具可能性的方向。

---

## 论文拆解

把这个问题视为带周期性的大分子（晶体结构）设计问题，自然落到 1 篇方法 + 1 篇应用。

### 方法论文（一篇）

**Compositional GFlowNet for low-CTE coherent precipitate alloy design**

- alloy-specific MDP：state = 当前合金成分；action = 加入下一个 element 或停止 token。
- Reward：4 个性能目标（CTE / Tc / σy / εu）+ 微观结构与相形成约束。
- 对现有 GFlowNet 训练算法的耦合 / 改动以处理多目标和稀疏 reward。

**接的研究线**：Bengio et al. NeurIPS 2021（原始 GFlowNet）；Multi-Objective GFlowNets (Jain et al. ICML 2023)；GFlowNet for biological sequences (Jain et al. ICML 2022)；Better Training of GFlowNets (Pan et al. NeurIPS 2023)；晶体生成方向的 CDVAE (Xie 2022) / DiffCSP (Jiao 2023) / MatterGen (Microsoft 2024) / GNoME (DeepMind 2023)。

### 应用 / 发现（一篇）

由方法论文跑出的具体合金 + 实验验证，作为材料学应用 letter（共格析出强化合金 / 低膨胀合金期刊）。

**接的研究线**：共格析出强化合金 / Invar 系；近期 Fe-Ni-Co 基低膨胀合金的工作。
