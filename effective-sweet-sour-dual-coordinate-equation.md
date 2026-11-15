
# 果品有效甜酸双坐标框架

### Fruit Effective Sweet-Sour Dual-Coordinate Framework

**——关于糖酸比、固酸比定义更新与双坐标报告的开源参考框架**
*(— An Open Reference Framework for Updating the Definitions of Sugar-Acid and SSC-Acid Ratios and Dual-Coordinate Reporting)*

*   **版本 (Version)：** 果实有度·有效甜酸双坐标框架 V1.0
*   **文献类型 (Document Type)：** 开源参考框架（Open Reference Framework）
*   **发布日期 (Release Date)：** 2026-11-16 
*   **核心突破 (Core Contribution)：** 提出全新的果品有效甜酸双坐标计算公式 *(Proposes a novel dual-coordinate formula for effective sweet-sour perception in fruit)*
*   **关联文档 (Related Documents)：** 
    *   [《糖酸比测量与评价》](sugar-acid-ratio-guide.md)
    *   [《果品有效酸感建模与评价》](fruit-effective-sourness-model-review.md)
    *   [《果品有效甜感建模与评价》](fruit-effective-sweetness-model-review.md)

---


**体例约定：** 全文 log 均指常用对数 log₁₀；下标 i 指糖组分，下标 j 指酸种；凡未另行标注者，S₁、A 均取汁基、25 ℃、I→0。

## 摘要

糖酸比与固酸比沿用数十年。两式的分子各有缺陷，分母则有共同的问题：以总量代替有效量。

本文为方法审视与思想实验，以已发表的化学与感官数据作反事实推演：若以形态加权酸替代 TA、以糖组分加权替代 SSC，哪些结论会改变、改变多少、在何种条件下不变。本文不报告新测数据，也不以作者自行验证为终点，而是提供一条候选式、一组判据和若干可供他人直接检验的预言。

本文提出平衡指数 B：分子为糖组分加权指数，分母为质子化物种加权的酸，并以可标定的指数（a、b）取代旧式的固定比值。B 刻画感知甜酸比的对数，而非感知净差；故另设强度项 T，与 B 并列报告。

分母端的修正随酸种和 pH 而变（25 ℃、I→0）：一元酸为零；苹果酸在 pH 4.0–5.2 为 1.02–1.22 倍，pH 3.2 时约 1.64 倍；柠檬酸在 pH 3.2–5.2 由 2.44 降至 1.27。但偏离最大不等于收益最大，方向须由模拟汁实验判定。

本文只提出结构，不提供标定值；rᵢ、k 比值、a/b 未给定时，B 连批内排序也无法进行。

## 第一章 旧式的问题，不止两处

1. **糖酸比的分子是糖。** 其问题不在“用了折光”，而在总糖对各糖种等权。
2. **固酸比的分子是可溶性固形物。** 其问题在于把酸、酚、矿物质一并计入。折光读数与糖、甜度的分析方法及其边界，见 Magwaza 与 Opara（2015）的综述。
3. **两者共有的问题在分母。** 可滴定酸（TA）是可中和的质子总量。“总量不等于有效量”是待检验的假设；而以 f 度量有效量的做法，在近中性高 pH 下已知失效（见限定四）。

## 第二章 候选式：平衡指数与强度项

### 2.1 定义

B ＝ a · log S₁ － b · log A

T ＝ a · log S₁ ＋ b · log A

其中：

S₁ ＝ Σᵢ rᵢ · c_s,i（汁基，mg/mL）

A ＝ k₁ · a(H⁺) ＋ Σⱼ k₂,ⱼ · fⱼ(pH) · c_a,j（a(H⁺) 取 mmol/L，与 c_a,j 同尺度）

- fⱼ ＝ 1 － α_{n,j}，即第 j 种酸中“至少含一个质子化羧基”的各物种（含完全质子化的 H_nA）的摩尔分数之和；
- k₁、k₂,ⱼ：把氢离子与各酸折算为酸度当量的感官比例尺，非化学常数；
- a、b：甜、酸两个心理物理指数，只有比值 a/b 可由数据识别（见 4.2）。

### 2.2 B 与 T 的解释与限制

**（1）两个指标，不是一个。**
B 是感知甜酸比的对数：a·log S₁ － b·log A ＝ log(ΨS／ΨA) ＋ 常数。它保持“比例”，不保持“净差”。
T 不是“感知总强度”：T ＝ log(S₁^a·A^b) ＝ log(ΨS·ΨA) ＋ 常数，是甜、酸两个感知强度乘积的对数（与几何平均的对数仅差常数倍），与 B 构成一对正交的对数坐标。
因此，报告 B 时必须并列 T，且 T 只作几何水平坐标，不解释为总强度。

**（2）T 的失效条件。**
一方趋近于零时 T→−∞，极甜而几乎无酸的样品会在 T 上被判为“强度极低”。故 T 只在甜、酸同量级的中等平衡带内可作水平坐标。若确需“总强度”（ΨS＋ΨA），须写成 log(αS·S₁^a ＋ αA·A^b)，其中 αS／αA 即标度零点，超出本文可识别的范围（见 4.2）。

**（3）坐标变换与不可识别性。**
B 与 T 是对（log S₁, log A）作各向异性缩放后再作 45° 旋转，仅当 a＝b 时才是纯粹的 45° 旋转。任何同时放入 B、T 的线性回归，都等价于直接放入 log S₁ 与 log A，此时 a/b 与回归系数合并，不可识别。（B, T）的价值在于可解释性，而非增加预测力；要做预测，直接拟合 log S₁ 与 log A 即可。

**（4）B 的含义边界。**
B 是“单独呈味等当强度”之比的对数，ΨS、ΨA 指单一组分在各自浓度下的幂律强度。甜酸共存时的双向混合抑制，本式不表达（Green 等 2010），故 B 不等于混合物中实测甜／酸强度比的对数。

### 2.3 糖项 S₁ 与权重

**S₁ 的线性加和本身是一条假设：** 糖间无协同，rᵢ 不随浓度漂移。外借权重时，须声明所用权重组、计量基准及是否含山梨醇。

**① 三组常见权重。**
三组权重互不一致，故不以“TSI／SI”作标签，改称权重组 A、B、C，并统一折为蔗糖基准：

| 权重组 | 蔗糖 | 葡萄糖 | 果糖 | 山梨醇 | 出处 |
| :-- | --: | --: | --: | --: | :-- |
| A | 1.00 | 0.74 | 1.70 | 未列 | Keutgen 与 Pawelzik 2007；Crespo 等 2010（原为葡萄糖基准：蔗糖 1.35／葡萄糖 1.00／果糖 2.30） |
| B | 1.00 | 0.76 | 1.50 | 未列 | Baldwin 等 1998；Beckles 2012 |
| C | 1.00 | 0.75 | 1.70 | 0.60 | Jia 等 2024（该文注为 Keutgen 与 Pawelzik 2007 的甜度评级） |

三组的差别集中在果糖（1.50 与 1.70）和山梨醇（0.60）；蔗糖恒为 1.00，葡萄糖恒在 0.74–0.76。山梨醇权重另有 0.37 一说，0.60 比其高约 62%。

**② 同名不同式。**
He 等（2022）所称 TSI 用三糖，即蔗糖 1.35／葡萄糖 1.00／果糖 2.30（葡萄糖基准，不含山梨醇），实与组 A 同式。Jia 等（2024）所称 sweetness index 用四组分，即蔗糖 1.0／山梨醇 0.6／葡萄糖 0.75／果糖 1.7。两者同称“甜度指数”，算式不同，且都注为 Keutgen 与 Pawelzik（2007），这正是本框架不以 TSI／SI 作标签的原因。

**③ 梨汁中的山梨醇。**
梨汁中山梨醇占总糖的比例可观：文献报告 15 个品种梨汁为 15.0%–43.1%（Li 等 2020，占总糖）；《果品有效甜感建模与评价》复算的 10 个梨品种为 8.3%–28.7%（同为占总糖）。因此外借权重时，“是否含山梨醇”不可忽略。

**④ 浓度依赖性。**
Moskowitz（1970）记录到糖间幂指数不等，相对甜度随浓度变化、函数交叉，故固定 rᵢ 只在声明的浓度区间内成立。

### 2.4 指数 a 与 b 的文献来源

| 量 | 数值 | 出处与条件 |
| :-- | :-- | :-- |
| 糖的幂指数 a | 约 1.3 | Moskowitz 1970，16 种糖，水溶液 |
| 酸对摩尔／百分浓度的指数 b | 均值约 0.85；24 种酸实测 0.55–1.59 | Moskowitz 1971，表 2 |
| 酸对 pH 的斜率 | 约 −1.70 | 同上，正文 |
| 该文固定代表值 | 0.7（浓度）／−1.4（pH） | 同上，系柠檬酸参比均值（实测 0.72／−1.39） |

**关于 −1.70：** 它不是独立的氢离子幂指数。该实验用无缓冲纯酸水溶液，弱酸自解离使 [H⁺]≈√(Ka·C)，浓度跨一个数量级时 pH 只变半个，斜率因此近似翻倍（0.85×2≈1.70，与 −1.70 同量级；柠檬酸 0.72×2≈1.44，与 −1.39 亦同量级。单酸层实测比值散布较大，此处仅作均值层说明）。该实验无法拆出已缓冲果汁中游离 a(H⁺) 的独立指数。

**据此，本式的真实限制只有一条：** A 把 a(H⁺) 与 Σf·c 相加却共用一个 b，属于近似。误差取决于 k₁ 与样品 pH，未标定前无法判断，由 F1 检验。

### 2.5 对照：感官耦合形式

同一套变量还可写成耦合形式：S\*＝S₁·φ(A\*)·η，A\*＝A·ψ(S\*)。其中 η 为香气与质地调制项，φ 与 ψ 分别表示酸对甜、糖对酸的抑制。由于 S\* 与 A\* 互含，该形式需解不动点，参数也比 B、T 多。

两种形式分工如下：

| 形式 | 变量 | 何时适用 |
| :-- | :-- | :-- |
| 本文的 (B, T) | 仅化学输入的 S₁ 与 A | 只需报告与排序；不假定抑制项的形式 |
| 耦合形式 | S\*、A\*，含 φ、ψ、η | 需要预测混合物中的实际强度时 |

- 二者是分工而非取舍。本文取化学输入形式，是因为在 φ、ψ、η 未定形之前，耦合形式无法计算，也无法与旧指标同台比较；一旦 φ、ψ 有了实验形式，耦合形式即可作为 (B, T) 的竞争模型进入 F3′ 检验。
- η 仅挂在甜侧是沿用文献惯例，质地与黏度对酸感的抑制同样存在，而 A 未表达，列为局限。
- 甜酸共存的双向抑制（Green 等 2010）在 (B, T) 中未表达，在耦合形式中以 φ、ψ 出现，这是两种形式的实质差别。

## 第三章 分母端的修正：偏离最大，不等于收益最大

### 3.1 TA 与 f 的比较

要替换的旧分母是 TA。TA 是“从样品 pH 滴定至 8.2 的质子当量”，即 n̄ 乘浓度。故须比较 f 与 n̄，即看比值 TA／(f·c) ＝ n̄／f 偏离 1 的程度。

25 ℃、I→0：

| 酸 | f(4.0) | n̄(4.0) | f(5.0) | n̄(5.0) | TA／(f·c) |
| :-- | --: | --: | --: | --: | --: |
| 奎宁酸（一元，pKa 3.58；文献值 3.4–3.58，此处取 3.58） | 0.275 | 0.275 | 0.037 | 0.037 | 1.00（零） |
| 苹果酸（二元） | 0.942 | 1.151 | 0.563 | 0.578 | 1.22 → 1.03 |
| 柠檬酸（三元） | 0.999 | 1.969 | 0.975 | 1.340 | 1.97 → 1.37（pH 3.2 时约 2.44） |

**表注：** n̄ 为按滴定至完全脱质子（全部质子释放）计的每摩尔酸可滴定质子数；若按滴定至 pH 8.2 的终点口径，数值约低 1%（柠檬酸 1.954／1.324），不改变结论。pKa 取 25 ℃、I→0 的热力学值：苹果酸 3.459／5.097，柠檬酸 3.128／4.761／6.396（Goldberg 等 2002）；奎宁酸 3.58。高 pH 端的取值对 pKa 选择敏感（见限定四）。

**符号补充：** α₀,j 指第 j 种酸完全质子化物种（H_nA）的摩尔分数，与 fⱼ＝1－α_{n,j} 不同；二者之比在 pH 4.5–5.2 间变化最快，是区分“穿膜弱酸机制”与“质子化物种缓冲库机制”的判别窗。

以上只说明“偏离多大”，不说明“偏离对不对”。

### 3.2 离子强度的影响

离子强度的影响不可忽略。按 Davies 方程取 I＝0.10 M，表观 pKa 下移（苹果酸 3.35／4.78，柠檬酸 3.02／4.44／5.86）：苹果酸 f(5.0) 由 0.563 降至 0.379（−33%），柠檬酸 f(5.0) 由 0.975 降至 0.903。以 I→0 的 pKa 配活度 pH 并不自洽。

但精确计算 I 需测全套无机离子（ICP-OES／离子色谱），成本高于糖谱本身；且测得 K⁺ 后，将其直接作为抗衡离子项放入模型，比仅用于微调表观 pKa 信息量更大。故本框架仅要求以常规汁液 I≈0.05–0.15 M（或由电导率估算）给出表观 pKa 的敏感性区间，不强制逐样测定 I。

### 3.3 适用域内的判定困难与抗衡离子

**（1）适用域内 f 与 TA 的差异。**
在适用域 pH 3.2–5.2 内，柠檬酸的 f 仅从 1.000 降至 0.955，而 TA 从 121.7 降至 59.9 meq/L，即 A 几乎不反映半数质子被中和。这究竟是修正了 TA 的高估，还是暴露了 f 把 HCit²⁻ 也计作有效酸的失效，现有资料无法判定。

**（2）抗衡离子与本式相冲突，且已有直接实验。**
Da Conceicao Neta 等（2009）在质子化酸物种浓度相同的条件下，用 NaOH 升高 pH，乙酸、乳酸、苹果酸、柠檬酸的酸感强度均显著下降（P＜0.05）；有机阴离子总量不能解释这一下降，钠离子被列为候选原因。这意味着 f 之外还有一个本式未表达的抑制项。

**（3）判定方式。**
在人工模拟汁中正交改变柠檬酸、pH 与 K⁺，让 TA、α₀、Σf·c 与加 K⁺ 项同台比较，看谁预测酸感更准。

### 3.4 氢离子项的量级

TA 3 g/L（苹果酸当量）＝44.7 meq/L；pH 3.8 时 a(H⁺)≈0.16 mmol/L，约占 TA 的 0.36%。按等摩尔等酸感处理（k₁≈k₂），该项对 A 的贡献仅约 0.47%（c 由 TA 除以 n̄ 得，而非除以质子数 2）。在果实汁液 pH 区间内，A 由 Σf·c 主导。

这一处理有直接实验依据：Da Conceicao Neta 等（2007b）报告，酸感随氢离子浓度线性上升（R²＝0.995），随质子化酸浓度亦线性上升（pH 3.5／4.0／4.5 的 R² 分别为 0.884／0.929／0.975），并得出“各质子化酸在摩尔基础上等酸，氢离子与质子化酸在摩尔基础上大致等酸”的结论。该假设首见于 Johanningsmeier 等（2005），2007b 文为其检验。故 H⁺ 项之小，源于浓度之小，而非权重之小。酸感化学与生理学的整体背景，见 Da Conceicao Neta 等（2007a）综述。

### 3.5 逐酸权重 k₂,ⱼ 的检验

若“各质子化酸等摩尔等酸”成立，则 k₂,ⱼ 应相等。本式保留逐酸权重，正是为了检验这一点在梨汁中是否成立；若不成立，逐酸权重才有必要。

该结论仍有争议：Sowalsky 与 Noble（1998）在等 pH、等 TA 配对的二元酸液中观察到，乳酸显著比柠檬酸更酸（P＜0.05），其余酸种间未检出差异。可见差异确实存在，但并非对所有酸种普遍成立。故“各酸等摩尔等酸”应作为待检验假设，而非既成事实。

## 第四章 单位、标度与可识别性

### 4.1 单位统一

全部取汁基：S₁ 用 mg/mL，c_a,j 与 a(H⁺) 均用 mmol/L。若原始数据为鲜重基，须报汁液率并换算。

### 4.2 只有 a/b 可识别，尺度须先约定

**（1）可识别量。**
对 (a, b) 同乘常数 c，B 变为 cB，排序不变；故数据只能定出 a/b，可等价写作 B′＝(a/b)·log S₁ － log A。同理，k₁ 与 k₂,ⱼ 只能定出相对比例，不能定出整体尺度。

**（2）尺度约定，只能二选一：**

- **甲：** 固定 A 为苹果酸当量，由实验估计平衡点对应的 B 阈值；
- **乙：** 固定“感官平衡点处 B＝0”，让 A 的标度浮动。

两者不可同时约定，否则 A 被过约束。第八章所称“标度零点”，即此处的甲或乙。

**（3）配对报告与坐标平移。**
若统一写成以 10 为底的对数式，B 与 T 须成对给出：B′＝(a/b)·log₁₀S₁ － log₁₀A；T′＝(a/b)·log₁₀S₁ ＋ log₁₀A。换自然对数只需同乘 ln10，排序不变。

方案乙下，k→λk 且固定 B＝0 时，两套坐标的平移量不同：未归一化坐标 (B, T) 中，B 平移 －b·log₁₀λ，T 平移 ＋b·log₁₀λ；配对坐标 (B′, T′) 因已除以 b，二者各平移 ∓log₁₀λ。两套符号不可混用；未定出 b 时，只能报 (B′, T′)。

### 4.3 排序的前提

未给定 rᵢ、k 比值与 a/b 时，B 的批内排序可被翻转。例：样品甲 (S₁=100, A=10)、乙 (S₁=150, A=18)：

- 取 a＝b＝1：B甲＝1.000，B乙＝0.921，甲在前；
- 取 a＝1.3、b＝0.85：B甲＝1.750，B乙＝1.762，乙在前。

故“未标定也能排序”不成立，只能在外借或给定上述参数后排序。

## 第五章 五条限定

**限定一：B 是比例指标，不是净差指标。** B 保“感知甜酸比”，不保“感知净差”。要防御“固定 B、改变绝对水平”的证伪，必须并列 T，或改用幂差形式 ΔΨ＝αS·S₁^a － αA·A^b 作为竞争候选。

**限定二：标定缺失。** rᵢ、k 比值、a/b 均未定。B 不能跨研究比较，未给参数时也不能批内排序。

**限定三：数据缺失。** 现有样品有 TA 与四糖，缺 pH 与单酸浓度。以 TA 代入时，得到的是 a·log S₁ － b·log TA 的近似，而非 B。

**限定四：形态项的上界。** pH 6.0 的柠檬酸盐按 f 仍得约 0.72 的“有效酸”，而实际几乎不酸；且 pH 4.8–5.2 时 HCit²⁻ 已成第一大物种。故 A 的适用范围暂限于 pH 3.2–5.2 的果实汁液，越界须另行验证。该判断的前提是柠檬酸 pKa₃＝6.396：若取文献另一常用值 5.40，f(6.0) 由 0.725 降至 0.210，f(5.0) 由 0.975 降至 0.799；但第三章表中的 TA／(f·c) 对 pKa₃ 几乎不敏感（pH 5.0 与 6.0 下两套取值的差＜0.001）。即边界论证依赖 pKa₃，第三章的主结论不依赖。

**限定五：共线性与估计病态。** 天然果品中各酸浓度与 pH 自然共线，a(H⁺) 项与各酸项相互吸收；在十余个品种的样本上直接拟合 7–10 个内部参数，条件数可达数十至百余，参数方差按 κ² 放大。且 k、r 受非负约束，触边时渐近正态置信区间失效。故内部参数只能在模拟汁中正交标定（见 6.2 阶段 I），天然样本只用于外推检验。

## 第六章 判定“更优”的条件

### 6.1 比较设计

**（1）2×2 消融。** 分子（SSC／S₁）× 分母（TA／A）。

**（2）基线须同形，并逐层剥离。**

- **差式族（不可缺）：** BrimA ＝ SSC − k·TA（k 常取 2–10；柑橘多用 3；Jordan 等 2001；Obenland 等 2009 报告其对风味可接受度的解释力优于 SSC／TA）。其对数版定义为 logBrimA ＝ c·log SSC － log TA（c 为待定权重，作用相当于 BrimA 的 k）；取对数的是 SSC 与 TA，而非 BrimA 本身，因为 BrimA 可为负值，不能取对数。BrimA 是专为替代固酸比而提出的加权差指标，与 B 同属“两项加权之差”，差别只在尺度（线性／对数）、酸端（TA／A）与糖端（SSC／S₁）；其 k 即 a/b 的经验对应物。剥离顺序为 TA → BrimA → log 版 BrimA → B。只有 B 同时优于 BrimA 与其对数版，增益才能归于“有效酸”与“糖组分”两项，而非“差式”本身。
- **对数族：** log SSC ＋ log TA ＋ pH；log(HPLC 总酸) ＋ pH；log 总糖 ＋ log TA ＋ pH。
- **同构分母：** A_no-f（fⱼ≡1），只有 A 优于它，才证明质子化形态带来净增益；A_n̄（以 n̄ 替换 f），用以判定“质子化物种数”与“可释放质子当量”孰优。

**（3）等参数量，且须承认旧指标的强度。** B 含 a/b、k 比值、rᵢ 等多个待定参数，不可与零参数对照直接比较。尤须先承认，TA 本身就是酸感的强预测子（苹果中位评价员 r≈0.86，Harker 等 2002），Brix 对甜度亦有稳定但有限的预测力（r≈0.41）。本文要问的不是“旧指标是否无用”，而是“在旧指标已经很强的基线上，还能否多解释一点”。

**（4）目标量定义。** “酸甜平衡感”须先定义为评价员直接评分，还是甜度强度与酸度强度之差。若属单峰“协调度”评分，B 的单调形式必然误配，检验须用 |B－B₀| 或二次项 －(B－B₀)²。

### 6.2 验证流程

**（1）两阶段执行。**

- **阶段 I（模拟汁正交标定）：** 人工果汁体系正交改变糖组成、酸组成、pH 与 K⁺（N≥40–60，I 固定已知），标定 rᵢ、k₁、k₂,ⱼ、a/b，并完成 F1、F2。
- **阶段 II（冻结外推）：** 冻结阶段 I 的参数，在天然品种上只允许拟合截距或总强度映射，再做 2×2 消融与留一品种交叉验证。“十余个天然品种”只有在阶段 II 才具检验功效；在天然样本上直接拟合 7–10 个内部参数必然过拟合。

**（2）分组交叉验证。** 阶段 II 按品种／年份留一组，训练折内只拟合截距、平衡零点 B₀ 与总强度映射（指 T 轴的映射，不作感知总强度解释），内部权重（rᵢ、k、a/b）保持冻结。在天然样本上重拟合内部参数，即退回限定五所述的病态。

**（3）可识别性检查。** 某酸缺失时，其 k₂,ⱼ 不可识别，不得报区间比较；k、a/b 与 rᵢ 的组间稳定性由 F4 分两层检验（阶段 I 重拟合检验，阶段 II 冻结后的交互斜率检验）。

**（4）样本量与功效。** 严格可比数据仅 2 篇，十余品种不足以支撑组间判定；须预先声明样本量与“不塌”的阈值，并区分“证据不足”与“机制被推翻”。

**（5）多重比较校正。** 须作多重比较校正。

### 6.3 证伪判据

**通则：** 均须预先设定最小效应量与等效界（Lakens 2017）。低功效下“CI 含 0”不等于支持原假设，故“未检出差异”应报为证据不足，不得报为机制被推翻。

**判据归属：** F1、F2 主要在阶段 I 判决；F3′、F5 与 F4 的外推层主要在阶段 II 判决。

- **F1：** A 相对下列任一基线的净增益，按三态判定（设等效界 ±Δ）：CI 完全落在 ±Δ 内，判与基线等效；CI 跨出 ±Δ 且点估计优于 Δ，判优于基线；其余判证据不足。基线为：TA、log TA ＋ pH、A_no-f（fⱼ≡1）、A_n̄（以 n̄ 替换 f）。若增益仅由 pH 贡献、f 项贡献为 0，同样判为“未达机制成立”。
- **F2：** S₁ 相对 SSC 与总糖的增益，同样按三态判定（等效界 ±Δ）；“CI 含 0”只是证据不足，不是推翻条件。须注意，甜感的可解释上限由非化学因素设定：质地、香气与酸掩蔽均不在 S₁ 之内。故 F2 通过与否不应读作“糖谱是否重要”，只能读作“在化学侧内部，糖谱是否优于总量”。
- **F3（诊断，非证伪）：** 固定 B、改变绝对水平，评分显著变化。这证明 B 单独不足、须并入 T，并不推翻 (B, T)。
- **F3′（证伪）：** (B, T)（与 log S₁＋log A 等价）进入模型后，误差仍显著高于幂差形式 αS·S₁^a－αA·A^b 或含交互项的模型。
- **F4：** 分两层。阶段 I 在不同评价员子群或不同基础酸体系批次间，以联合模型 LRT／分层随机效应检验 k、a/b、rᵢ 的可迁移性；阶段 II 在权重冻结后，以低自由度 LRT 检验 log S₁／log A（或 (B, T)）与品种组虚拟变量的交互斜率是否显著，即“一套冻结权重是否跨品种群崩塌”。不以两组 CI 是否重叠判定：两个 95% 区间不重叠约对应 p≈0.006，过于保守；单组区间偏宽时又会出现假性重叠。
- **F5：** (B, T) 平面（或单峰形式 |B－B₀|、－(B－B₀)²）相对旧指标族的误差差值，按同一三态判定。旧指标族含 TA、BrimA、logBrimA、log SSC＋log TA（＋pH）、log 总糖＋log TA＋pH。不得以 log S₁＋log A 作对照：它与 (B, T) 只差一次 45° 旋转，误差差恒为 0，置信区间必为 [0, 0]，按三态判定恒落入“等效”，该判据将失去判别力。单峰形式须同样为旧指标加单峰化，否则形态不对等。

### 6.4 一条先验可判的预言

由第三章的机制可推出一条可直接判真伪、且常被误述的预言：修正收益不随“偏离的大小”增大，而随“偏离在样品间的离散度”增大。

**（1）推导。**
记单样品比值 R ＝ TA／(f·c) ＝ n̄／f，则 A ＝ k·TA／R。当 R 在样本间近似为常数时（同一酸型、同一 pH 窄段），A 与 TA 只差一个固定比例系数，以 A 为自变量的模型必可被 TA 精确复现，此时修正收益恒为零，与 R 的绝对值是 1.0 还是 2.5 无关。只有 R 在样本间被拉开（跨酸型，或 pH 跨度足够大），A 才可能提供 TA 无法提供的信息。

**（2）以本文 pKa 计：**

| 情形 | R 的取值 | 样本间离散 | 预期收益 |
| :-- | :-- | --: | :-- |
| 柠檬酸 pH 4.0 对 4.2 | 1.970 对 1.860 | 5.9% | 约零 |
| 苹果酸 pH 4.0 对 5.0 | 1.223 对 1.028 | 19% | 小 |
| 柠檬酸 pH 4.0 与苹果酸 pH 5.2 | 1.970 对 1.018 | 94% | 大 |
| 一元酸为主 | 恒为 1.000 | — | 趋近于零 |

**（3）可判的预言。**
一组样品中，A 相对 TA 的增益应随 R 的极差（或标准差）单调增大；当 R 的极差小于预先设定的阈值时，A 相对 TA 的增益应落在等效界内，即判“与 TA 等效”。若出现“R 极差很大而增益为零”或“R 极差近零而增益显著”，则分母端的主机制被推翻：前者说明酸感并不随质子化物种变化，后者说明增益另有来源（例如仅仅多了一个自由度）。

**（4）该预言所需的数据。**
检验“收益”需要同一批样品上同时具备感官酸感评分、pH 与单酸谱；限定三已说明本文现有样品缺后两者。此类配对在文献中不多，但并非没有，关键是找到同时报告感官与 pH／单酸谱的梨种质研究，并与已有的酸型分化群体（苹果酸主导型／柠檬酸主导型，Lu 等 2011）对齐。

## 第七章 本框架的主张边界

**本文的假设：** 分子宜用糖组分加权；分母宜用质子化物种加权；糖间无协同。（B, T）为（log S₁, log A）的旋转坐标，不提供额外预测力。

**可以主张：**

- 分子端的改进可独立计算，不依赖 pH 与 k，但仍待 F2 检验；且须声明所用 rᵢ 组、基准及是否含山梨醇。权重组 B（蔗糖基准，果糖 1.50）与权重组 A（葡萄糖基准，果糖 2.30；折蔗糖基准 1.70）均不含山梨醇，梨文献另有含山梨醇的变体；
- 分母端的偏离因酸种而异：一元酸为零，三元酸最大；
- B 只是比例指标，须与 T 并列；数据只能识别比值 a/b。

**不可主张：**

- B 比糖酸比更准；
- k、a、b 有定值；
- “柠檬酸样品收益最大”：偏离大与收益大是两件事；
- 未给参数时可以排序。

## 第八章 结论

改进糖酸比，所缺的不止两个数：至少还缺 pH、各单酸浓度、各酸相对酸感权重、a/b 的标定值，以及平衡指数的标度零点。

分子端的改进可独立计算，尚待检验；分母端方向明确，但幅度依酸种与 pH 而定（苹果酸 1.0–1.6 倍，柠檬酸 1.3–2.4 倍），且“偏离”与“收益”之间还隔着一项实验。

## 附：与三份既有框架的关系

本框架不替代下列三份，只在其上增加一层“如何报告”。

| 关联框架 | 与果品有效甜酸双坐标框架的一致性修订 |
| :-- | :-- |
| 《糖酸比测量与评价》V1.0 | 分母由 TA 改为形态加权 A，分子由 SSC／总糖改为 S₁；新增 (B, T) 双坐标报告。最小披露集、三档可核验度、折算规则不变 |
| 《果品有效酸感建模与评价》V1.0 | 沿用其 f 定义与 A 的形式，接入 B 的分母；其高 pH 边界（pH 3.2–5.2）在本框架限定四中同步记录。A\*、pKa 表、测定规范不作改动 |
| 《果品有效甜感建模与评价》V1.0 | 沿用其 S₁ 与四组分口径，接入 B 的分子；本框架不启用 φ、ψ、η。其中介接口定位与五项操作标准不作改动 |

三份框架各覆盖一段，本框架只负责衔接，以及衔接之后的报告规范。

## 参考文献

1. 果实有度. 果品有效酸感建模与评价：一项基于化学形态与文献核查的方法学审视——梨果实有效酸感的定义、pH 测定规范与模型证伪（果实有度·有效酸感 V1.0）. 开源参考框架, 2026-11-11.
2. 果实有度. 果品有效甜感建模与评价：一项基于糖谱形态与基质调制的方法学审视——关于梨果实有效甜感定义、糖组分折算与模型证伪的开源参考框架（果实有度·有效甜感 V1.0）. 开源参考框架, 2026-11-14.
3. Moskowitz H R. Ratio scales of sugar sweetness. Perception & Psychophysics, 1970, 7(5): 315-320. DOI: 10.3758/BF03210175.
4. Moskowitz H R. Ratio scales of acid sourness. Perception & Psychophysics, 1971, 9(3): 371-374. DOI: 10.3758/BF03212670.
5. Harker F R, Marsh K B, Young H, et al. Sensory interpretation of instrumental measurements 2: sweet and acid taste of apple fruit. Postharvest Biology and Technology, 2002, 24(3): 241-250. DOI: 10.1016/S0925-5214(01)00157-0.
6. Magwaza L S, Opara U L. Analytical methods for determination of sugars and sweetness of horticultural products—A review. Scientia Horticulturae, 2015, 184: 179-192. DOI: 10.1016/j.scienta.2015.01.001.
7. Li J, Zhang C, Liu H, et al. Profiles of sugar and organic acid of fruit juices: a comparative study and implication for authentication. Journal of Food Quality, 2020, 2020: 7236534. DOI: 10.1155/2020/7236534.
8. Johanningsmeier S D, McFeeters R F, Drake M. A hypothesis for the chemical basis for perception of sour taste. Journal of Food Science, 2005, 70(2): R44-R48. DOI: 10.1111/j.1365-2621.2005.tb07111.x.
9. Da Conceicao Neta E R, Johanningsmeier S D, McFeeters R F. The chemistry and physiology of sour taste—a review. Journal of Food Science, 2007a, 72(2): R33-R38. DOI: 10.1111/j.1750-3841.2007.00282.x.
10. Da Conceicao Neta E R, Johanningsmeier S D, Drake M A, McFeeters R F. A chemical basis for sour taste perception of acid solutions and fresh-pack dill pickles. Journal of Food Science, 2007b, 72(6): S352-S359. DOI: 10.1111/j.1750-3841.2007.00400.x.
11. Da Conceicao Neta E R, Johanningsmeier S D, Drake M A, McFeeters R F. Effects of pH adjustment and sodium ions on sour taste intensity of organic acids. Journal of Food Science, 2009, 74(4): S165-S169. DOI: 10.1111/j.1750-3841.2009.01127.x.
12. Jordan R B, Seelye R J, McGlone V A. A sensory-based alternative to Brix/acid ratio. Food Technology, 2001, 55(6): 36-44.
13. Obenland D, Collin S, Mackey B, et al. Determinants of flavor acceptability during the maturation of navel oranges. Postharvest Biology and Technology, 2009, 52(2): 156-163. DOI: 10.1016/j.postharvbio.2009.01.005.
14. Sowalsky R A, Noble A C. Comparison of the effects of concentration, pH and anion species on astringency and sourness of organic acids. Chemical Senses, 1998, 23(3): 343-349. DOI: 10.1093/chemse/23.3.343.
15. Green B G, Lim J, Osterhoff F, et al. Taste mixture interactions: suppression, additivity, and the predominance of sweetness. Physiology & Behavior, 2010, 101(5): 731-737. DOI: 10.1016/j.physbeh.2010.08.013.
16. Goldberg R N, Kishore N, Lennen R M. Thermodynamic quantities for the ionization reactions of buffers. Journal of Physical and Chemical Reference Data, 2002, 31(2): 231-370. DOI: 10.1063/1.1416902.
17. Lakens D. Equivalence tests: a practical primer for t tests, correlations, and meta-analyses. Social Psychological and Personality Science, 2017, 8(4): 355-362. DOI: 10.1177/1948550617697177.
18. Keutgen A, Pawelzik E. Modifications of taste-relevant compounds in strawberry fruit under NaCl salinity. Food Chemistry, 2007, 105(4): 1487-1494. DOI: 10.1016/j.foodchem.2007.05.033.
19. Crespo P, Giné Bordonaba J, Terry L A, Carlen C. Characterisation of major taste and health-related compounds of four strawberry genotypes grown at different Swiss production sites. Food Chemistry, 2010, 122(1): 16-24. DOI: 10.1016/j.foodchem.2010.02.010.
20. Baldwin E A, Scott J W, Einstein M A, et al. Relationship between sensory and instrumental analysis for tomato flavor. Journal of the American Society for Horticultural Science, 1998, 123(5): 906-915. DOI: 10.21273/JASHS.123.5.906.
21. Beckles D M. Factors affecting the postharvest soluble solids and sugar content of tomato (Solanum lycopersicum L.) fruit. Postharvest Biology and Technology, 2012, 63(1): 129-140. DOI: 10.1016/j.postharvbio.2011.05.016.
22. He W, Laaksonen O, Tian Y, Haikonen T, Yang B. Chemical composition of juices made from cultivars and breeding selections of European pear (Pyrus communis L.). Journal of Agricultural and Food Chemistry, 2022, 70(16): 5137-5150. DOI: 10.1021/acs.jafc.2c00071.
23. Jia L T, Zhang X, Zhang Z, et al. PbrbZIP15 promotes sugar accumulation in pear via activating the transcription of the glucose isomerase gene PbrXylA1. The Plant Journal, 2024, 117(5): 1392-1412. DOI: 10.1111/tpj.16569.
24. Lu X P, Liu Y Z, Zhou G F, et al. Identification of organic acid-related genes and their expression profiles in two pear (Pyrus pyrifolia) cultivars with difference in predominant acid type at fruit ripening stage. Scientia Horticulturae, 2011, 129(4): 680-687. DOI: 10.1016/j.scienta.2011.05.014.
