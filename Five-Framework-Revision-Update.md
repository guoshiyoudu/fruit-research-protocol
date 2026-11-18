# 果品研究方法学五框架版本修订汇总
## Five-Framework Revision Summary for Fruit Research Methodology

> 本次修订汇总涵盖仓库 README 中列出的五个方法学框架，顺序与 README 一致。

---

### 01｜公母梨因果推断与测量

**中文全称**  
《公母梨因果推断与测量：一项基于文献核查的方法学审视》

**中文副标题**  
关于宿萼、脱萼差异研究的开源参考框架

**English title**  
*Causal Inference and Measurement in Pear Calyx (Persistent vs. Deciduous) Research: A Methodological Review Based on Literature Verification*

**English subtitle**  
*An Open Reference Framework for Persistent vs. Deciduous Calyx Research*

---

### 02｜糖酸比测量与评价

**中文全称**  
《糖酸比测量与评价：一项基于文献核查的方法学审视》

**中文副标题**  
关于糖酸比、固酸比定义与可比性的开源参考框架

**English title**  
*Measurement and Evaluation of Sugar–Acid Ratios: A Methodological Review Based on Literature Verification*

**English subtitle**  
*An Open Reference Framework for the Definition and Comparability of Sugar–Acid and SSC–Acid Ratios*

---

### 03｜果品有效酸感建模与评价

**中文全称**  
《果品有效酸感建模与评价：一项基于化学形态与文献核查的方法学审视》

**中文副标题**  
梨果实有效酸感的定义、pH 测定规范与模型证伪

**English title**  
*Modeling and Evaluation of Effective Sourness in Fruit: A Methodological Review Based on Chemical Speciation and Literature Verification*

**English subtitle**  
*Definition of Effective Sourness in Pear Fruit, pH Measurement Protocol, and Model Falsification*

---

### 04｜果品有效甜感建模与评价

**中文全称**  
《果品有效甜感建模与评价：一项基于糖谱形态与基质调制的方法学审视》

**中文副标题**  
关于梨果实有效甜感定义、糖组分折算与模型证伪的开源参考框架

**English title**  
*Modeling and Evaluation of Effective Sweetness in Fruit: A Methodological Review Based on Sugar Profile and Matrix Modulation*

**English subtitle**  
*An Open Reference Framework for Defining Effective Sweetness in Pear Fruit, Sugar-Component Conversion, and Model Falsification*

---

### 05｜果品有效甜酸双坐标框架

**中文全称**  
《果品有效甜酸双坐标框架》

**中文副标题**  
关于糖酸比、固酸比定义更新与双坐标报告的开源参考框架

**English title**  
*Fruit Effective Sweet-Sour Dual-Coordinate Framework*

**English subtitle**  
*An Open Reference Framework for Updating Sugar–Acid and SSC–Acid Ratio Definitions and Dual-Coordinate Reporting*


# 果品有效甜酸双坐标框架

# ——关于糖酸比、固酸比定义更新与双坐标报告的开源参考框架（01 修订）

## 

**适用版本：** 果实有度·有效甜酸双坐标框架 V1.0（2026-11-15）
**修订日期：** 2026-11-18
**性质：** 增补一节，不改动原条文；引用时注明“V1.0＋01 修订”。

---

## 一、修订内容（插入第六章，作为 6.5）

### 6.5 已有的外部检验：一项葡萄研究

**在本框架之外，已有一项研究对“组分加权是否优于总量”做了同批检验。** Cai 等（2026）在 42 个鲜食葡萄品种上，以训练评价员的 7 点强度评分，同时测定 SSC、可滴定酸（TAC）及其比值（RTT），并用色谱测定单体糖与单体酸：

| 预测变量                                           |  对感知甜度 |  对感知酸度 |
| :------------------------------------------------- | ----------: | ----------: |
| SSC                                                |     r＝0.74 |    r＝−0.55 |
| 可滴定酸 TAC                                       |           — |     r＝0.76 |
| 比值 RTT                                           |      弱相关 |    r＝−0.71 |
| 组分加权甜度（果糖×1.7＋葡萄糖×0.75）              | **r＝0.88** |           — |
| 组分加权酸度（柠檬酸×1＋苹果酸×0.74＋酒石酸×1.21） |           — | **r＝0.68** |

**该结果对本框架是双向的：**

- **分子端得到了支持。** 组分加权甜度对感知甜度的相关（0.88）高于 SSC（0.74），这是“S₁ 优于 SSC”在梨之外的第一份同批实证。
- **分母端遇到了反例。** 组分加权酸度（0.68）反而低于 TAC（0.76）。**但这不足以检验本框架的 A**：该研究未测 pH，其“理论酸度”只按酸种乘系数，不含质子化形态项 f，检验的只是 k₂ⱼ 加权，不是 A。
- **比值最弱。** RTT 对甜度仅弱相关、对酸度 −0.71，均不及对应的单一分量——与本框架“单一比值会丢失信息”的判断一致。

**另有一项梨研究可作为排除示例。** Boghean 等（2025）在 25 个西洋梨品种上测定了 TSS、pH（3.48–4.70）与按苹果酸／柠檬酸／酒石酸折算的滴定酸，并以 20 人、9 点喜好度评分评价风味；但未测单体糖，感官终点为喜好度而非强度。**按验证数据集所需的五项操作标准（见《果品有效甜感建模与评价》V1.0 第 5.7 节），它不构成可用于标定的数据集**，也说明“有感官”与“可用于验证”之间尚有距离。

---

## 二、新增文献

25. Cai Y, Hu L, Huang L, et al. Identification of key determinants for perceived sweetness and sourness in fresh grapes. Food Science & Nutrition, 2026, 14: e71824. DOI: 10.1002/fsn3.71824.
26. Boghean S-O, Militaru M, Gherghina E, et al. The effect of the ripening period on the quality attributes of pear fruit. Horticulturae, 2025, 11(4): 468. DOI: 10.3390/horticulturae11050468.

---

## 三、对原条文的影响

**不改动：** 五条限定、判据 F1–F5、6.4 的先验预言、附录的框架关系。
**需并读：** 6.5 给出了一项支持（糖侧加权优于 SSC）与一项反例（酸侧加权未胜 TA）；后者不构成对 A 的检验，因该研究未测 pH、不含 f 项。

