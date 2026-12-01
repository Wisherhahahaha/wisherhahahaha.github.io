---
title: 磷酸戊糖途径（Pentose Phosphate Pathway, PPP）
date: 2026-11-26 00:00:00 +0800
last_modified_at: 2026-11-26 00:01:00 +0800
categories: [科研, 代谢] # 最多两层
tags: [代谢, 笔记]
# toc: false # 关闭目录
math: true
mermaid: true # diagram generation
---

## 一、 概述与核心重要性
磷酸戊糖途径（PPP）是一条极其重要的葡萄糖代谢支路，主要发生在细胞质中。它**不直接产生 ATP**，但其核心价值在于为细胞提供两大关键物质：
1. **还原力（NADPH）**：用于生物合成反应（脂质、胆固醇、神经递质、核苷酸等）以及对抗自由基（抗氧化防御）。
2. **五碳糖前体（5-磷酸核糖）**：用于合成核苷酸、DNA、RNA 及多种重要辅酶。

---

## 二、 前期准备：葡萄糖进入细胞与糖酵解（与 PPP 的关联）

以**肝细胞（Hepatocyte）**为例：
1. **葡萄糖摄取**：葡萄糖（Glucose）通过细胞膜上的**葡萄糖转运蛋白（Glucose Transporter, GLUT）**进入细胞。
2. **葡萄糖磷酸化**：在细胞内，**葡萄糖激酶（Glucokinase）**消耗 1 分子 ATP，将磷酸基团加到葡萄糖的第 6 位碳上，生成 **6-磷酸葡萄糖（Glucose 6-phosphate, G6P）**（6碳分子）。

### G6P 的两条去路（取决于细胞/身体的需求）：
* **去路 A：糖酵解（Glycolysis）—— 获取能量**
  * **简要过程**：G6P $\rightarrow$ 6-磷酸果糖（F6P）$\xrightarrow{\text{消耗ATP}}$ 1,6-二磷酸果糖（F1,6BP）$\xrightarrow{\text{醛缩酶}}$ 磷酸二羟丙酮（DHAP）+ 3-磷酸甘油醛（G3P）$\rightarrow$ 1,3-二磷酸甘油酸（1,3-BPG）$\rightarrow$ 3-磷酸甘油酸 $\rightarrow$ 2-磷酸甘油酸 $\rightarrow$ 磷酸烯醇式丙酮酸（PEP）$\rightarrow$ **丙酮酸（Pyruvate）**。
  * **能量结算**：由于 1 分子六碳糖裂解为 2 分子三碳糖，后半段反应发生两次，共生成 **4 个 ATP**；减去前半段消耗的 **2 个 ATP**，**净赚 2 个 ATP**。
* **去路 B：磷酸戊糖途径（PPP）—— 生物合成与抗氧化**

---

## 三、 磷酸戊糖途径的两大阶段

磷酸戊糖途径分为**氧化阶段**（不可逆）和**非氧化阶段**（可逆的碳原子重排）。

### 第一阶段：氧化阶段（Oxidative Phase）
> **核心目的**：产生大量 **NADPH** 和 **5-磷酸核糖（R5P）**。

1. **第一步（关键限速步骤）：G6P 的氧化**
   * **反应**：6-磷酸葡萄糖（G6P, 6C） $\rightarrow$ **6-磷酸葡萄糖酸内酯（6-Phosphogluconolactone, 6C）**
   * **酶**：**葡萄糖-6-磷酸脱氢酶（Glucose-6-phosphate dehydrogenase, G6PD）** *(极其重要的调节酶)*
   * **辅酶变化**：**$\text{NADP}^+$ $\rightarrow$ $\text{NADPH}$**（吸收氢负离子 $\text{H}^-$，即 1 个质子 + 2 个电子，G6P 被氧化）。

2. **第二步：内酯水解**
   * **反应**：6-磷酸葡萄糖酸内酯（6C）+ $\text{H}_2\text{O}$ $\rightarrow$ **6-磷酸葡萄糖酸（6-Phosphogluconate, 6C）** + $\text{H}^+$
   * **酶**：**内酯酶 / 葡萄糖酸内酯酶（Lactonase / Gluconolactonase）**
   * *⚠️ 易混辨析*：不要将 **内酯酶（Lactonase）** 与消化牛奶乳糖的 **乳糖酶（Lactase）** 混淆。

3. **第三步：氧化脱羧**
   * **反应**：6-磷酸葡萄糖酸（6C） $\rightarrow$ **5-磷酸核酮糖（Ribulose 5-phosphate, Ru5P, 5C）** + **$\text{CO}_2$**
   * **酶**：**6-磷酸葡萄糖酸脱氢酶（6-Phosphogluconate dehydrogenase）**
   * **辅酶变化**：**$\text{NADP}^+$ $\rightarrow$ $\text{NADPH}$**
   * **反应特征**：从 6 碳分子变为 5 碳分子，以二氧化碳的形式脱去 1 个碳，属于**脱羧反应（Decarboxylation）**。

4. **第四步：5-磷酸核酮糖（Ru5P）的异构化（两种命运）**
   * **命运 1（变醛糖）**：Ru5P（酮糖） $\rightleftharpoons$ **5-磷酸核糖（Ribose 5-phosphate, R5P, 5C）**（醛糖）
     * **酶**：**磷酸核糖异构酶（Ribose-5-phosphate isomerase）**
     * **作用**：R5P 可直接流向核苷酸、DNA/RNA 等的合成。
   * **命运 2（变构型）**：Ru5P $\rightleftharpoons$ **5-磷酸木酮糖（Xylulose 5-phosphate, Xu5P, 5C）**
     * **酶**：**磷酸核酮糖 3-差向异构酶（Ribulose-5-phosphate 3-epimerase）**
     * **化学本质**：Ru5P 和 Xu5P 仅在**第 3 号碳原子（C3）**的手性构型（如 R/S 构型）上相反，其他手性中心相同，因此它们互为**非对映异构体 / 差向异构体（Diastereomers / Epimers）**，而非完全反转的对映异构体（Enantiomers）。

---

### 第二阶段：非氧化阶段（Non-oxidative Phase）
> **本质**：一系列**可逆的碳原子重排反应（Carbon rearrangement reactions）**。
> **核心巧合记忆法**：此阶段产物名称中的“磷酸位置数字”刚好等于该分子的“碳原子数”（如：3-磷酸甘油醛=3C，4-磷酸赤藓糖=4C，5-磷酸核糖/木酮糖=5C，6-磷酸果糖=6C，7-磷酸景天庚酮糖=7C）。

5. **第五步：五碳糖重排（5C + 5C $\rightleftharpoons$ 3C + 7C）**
   * **反应**：5-磷酸木酮糖（Xu5P, 5C） + 5-磷酸核糖（R5P, 5C） $\rightleftharpoons$ **3-磷酸甘油醛（Glyceraldehyde 3-phosphate, G3P, 3C）** + **7-磷酸景天庚酮糖（Sedoheptulose 7-phosphate, S7P, 7C）**
   * **酶**：**转酮醇酶（Transketolase）** —— **转移 2 个碳原子**。
   * **重要辅酶**：**焦磷酸硫胺素（Thiamine pyrophosphate, TPP）**，即**维生素 B1（Vitamin B1 / Thiamine）**的活性形式。
   * *💡 记忆技巧*：“酮基（Ketone）”位于两个碳原子之间，因此“转**酮**醇酶”默认转移 **2 个碳**。

6. **第六步：三碳与七碳糖重排（3C + 7C $\rightleftharpoons$ 6C + 4C）**
   * **反应**：3-磷酸甘油醛（G3P, 3C） + 7-磷酸景天庚酮糖（S7P, 7C） $\rightleftharpoons$ **6-磷酸果糖（Fructose 6-phosphate, F6P, 6C）** + **4-磷酸赤藓糖（Erythrose 4-phosphate, E4P, 4C）**
   * **酶**：**转醛醇酶（Transaldolase）** —— **转移 3 个碳原子**（从 S7P 转移 3 个碳到 G3P）。

7. **第七步：四碳与五碳糖重排（4C + 5C $\rightleftharpoons$ 6C + 3C）**
   * **反应**：4-磷酸赤藓糖（E4P, 4C） + 另一分子 5-磷酸木酮糖（Xu5P, 5C） $\rightleftharpoons$ **6-磷酸果糖（F6P, 6C）** + **3-磷酸甘油醛（G3P, 3C）**
   * **酶**：**转酮醇酶（Transketolase）**（同样需要 **TPP / 维生素 B1** 作为辅酶，转移 2 个碳原子）。

### 非氧化阶段可逆性的重要生理意义：
由于非氧化阶段的反应**全部可逆**，它实现了 PPP 与糖酵解/糖异生的双向互通：
1. **当细胞需要能量/葡萄糖，但不需要那么多 R5P 时**：多余的 R5P 可以通过碳重排转化为 **3-磷酸甘油醛（G3P）** 和 **6-磷酸果糖（F6P）**，直接进入**糖酵解（Glycolysis）**产生 ATP，或进入**糖异生（Gluconeogenesis）**生成葡萄糖。
2. **当细胞大量需要 R5P（如快速分裂合成 DNA），但不需要消耗/产生 NADPH 时**：细胞可以直接从糖酵解中获取中间产物（F6P 和 G3P），通过非氧化阶段**逆向合成 R5P**，而无需经过氧化阶段（不产生 NADPH）。

---

## 四、 核心产物的生物学意义

### 1. NADPH（还原力 / Reducing Power）
NADPH 是一种极佳的还原剂，主要参与：
* **生物合成（Biosynthesis）**：
  * **脂肪酸合成（Fatty acid synthesis）**：还原步骤必需。
  * **胆固醇合成（Cholesterol synthesis）**：例如将 HMG-CoA 还原转化为甲羟戊酸（Mevalonate）。
  * **核苷酸合成（Nucleotide synthesis）**。
  * **神经递质合成（Neurotransmitter synthesis）**。
* **抗氧化防御 / 自由基反应（Free radical reactions）**：
  * NADPH 本身不是直接的自由基清除剂，但它作为抗氧化酶系统的核心辅助因子（维持谷胱甘肽的还原态，协助清除活性氧自由基），保护细胞免受氧化损伤。

### 2. 5-磷酸核糖（Ribose 5-phosphate, R5P）
作为构建骨架，用于合成：
* **核酸**：**DNA** 与 **RNA**（构成核苷酸的五碳糖骨架）。
* **高能磷酸化合物**：**ATP**。
* **重要辅酶与电子载体**：**$\text{NAD}^+$**、**$\text{NADP}^+$**、**FAD**（三羧酸循环电子载体）以及 **辅酶 A（Coenzyme A, CoA）**。

---

## 五、 临床关联（Clinical Correlation）

* **葡萄糖-6-磷酸脱氢酶缺乏症（G6PD Deficiency，俗称蚕豆病）**：
  * 如果 **G6PD** 发生缺陷，细胞（尤其是缺乏线粒体的红细胞）无法产生足够的 NADPH 来对抗自由基和氧化应激。
  * 血红蛋白会被氧化变性并沉淀，在红细胞内形成**海因茨小体（Heinz bodies）**，最终导致**溶血性贫血（Hemolytic anemia）**。

---

## 六、 关键产物与酶的中英文对照汇总表

### 1. 关键代谢物/产物（Substrates & Products）
| 中文名称 | 英文名称 | 碳原子数 / 备注 |
| :--- | :--- | :--- |
| 6-磷酸葡萄糖 | Glucose 6-phosphate (G6P) | 6C，糖酵解与 PPP 的分叉口 |
| 6-磷酸葡萄糖酸内酯 | 6-Phosphogluconolactone | 6C |
| 6-磷酸葡萄糖酸 | 6-Phosphogluconate | 6C |
| 5-磷酸核酮糖 | Ribulose 5-phosphate (Ru5P) | 5C（酮糖） |
| 5-磷酸核糖 | Ribose 5-phosphate (R5P) | 5C（醛糖），核酸/ATP/辅酶合成前体 |
| 5-磷酸木酮糖 | Xylulose 5-phosphate (Xu5P) | 5C（Ru5P 的 C3 差向异构体） |
| 3-磷酸甘油醛 | Glyceraldehyde 3-phosphate (G3P) | 3C，糖酵解/糖异生中间产物 |
| 7-磷酸景天庚酮糖 | Sedoheptulose 7-phosphate (S7P) | 7C |
| 4-磷酸赤藓糖 | Erythrose 4-phosphate (E4P) | 4C |
| 6-磷酸果糖 | Fructose 6-phosphate (F6P) | 6C，糖酵解/糖异生中间产物 |
| 还原型辅酶 II | NADPH | 氧化阶段核心产物，提供还原力 |

### 2. 关键酶与辅酶（Enzymes & Cofactors）
| 中文名称 | 英文名称 | 所属阶段 / 作用特点 |
| :--- | :--- | :--- |
| 葡萄糖激酶 | Glucokinase | 准备阶段：肝细胞内催化葡萄糖磷酸化 |
| 葡萄糖-6-磷酸脱氢酶 | Glucose-6-phosphate dehydrogenase (G6PD) | 氧化阶段：**限速酶**，产第 1 个 NADPH |
| 内酯酶（葡萄糖酸内酯酶） | Lactonase (Gluconolactonase) | 氧化阶段：加水打开内酯环（区分于乳糖酶 Lactase） |
| 6-磷酸葡萄糖酸脱氢酶 | 6-Phosphogluconate dehydrogenase | 氧化阶段：氧化脱羧，产 $\text{CO}_2$ 和第 2 个 NADPH |
| 磷酸核糖异构酶 | Ribose-5-phosphate isomerase | 氧化末端：酮糖 $\rightleftharpoons$ 醛糖（Ru5P $\rightleftharpoons$ R5P） |
| 磷酸核酮糖 3-差向异构酶 | Ribulose-5-phosphate 3-epimerase | 氧化末端：改变 C3 立体构型（Ru5P $\rightleftharpoons$ Xu5P） |
| 转酮醇酶 | Transketolase | 非氧化阶段：**转移 2 个碳**，需 **TPP** |
| 转醛醇酶 | Transaldolase | 非氧化阶段：**转移 3 个碳** |
| 焦磷酸硫胺素（维生素 B1） | Thiamine pyrophosphate (TPP / Vitamin B1) | 转酮醇酶必需的辅酶 |
| 海因茨小体 | Heinz bodies | 临床特征：G6PD 缺乏症导致溶血性贫血的病理特征 |