---
title: 氨基酸代谢（Amino Acid Metabolism）
date: 2026-11-23 00:00:00 +0800
last_modified_at: 2026-11-23 00:01:00 +0800
categories: [科研, 代谢] # 最多两层
tags: [代谢, 笔记]
# toc: false # 关闭目录
math: true
mermaid: true # diagram generation
---

## 一、 课程概述
氨基酸在体内不仅用于蛋白质合成，还可以被代谢并用于**产生能量（ATP）**或**合成葡萄糖（糖异生）**。本节主要追踪氨基酸（以肌肉组织为例）如何通过**转氨基作用**处理氨基，并最终在**肝脏**完成后续代谢与脱毒的过程。

---

## 二、 核心过程一：转氨基作用（Transamination）

**定义**：在转氨酶的催化下，将一种氨基酸的氨基（$-NH_3^+$）转移到一种酮酸（如 $\alpha$-酮戊二酸）的羰基氧（$=O$）位置上，本质上是**氨基与氧原子的互换**，从而生成新的酮酸和新的氨基酸（通常是谷氨酸）。

### 1. 关键辅酶与催化机制
* **必需辅酶**：**磷酸吡哆醛（Pyridoxal phosphate, PLP）**，由**维生素 B6** 衍生而来。
* **连接方式**：PLP 通过**席夫碱连接（Schiff base linkage）**与转氨酶结合。
  * *注：席夫碱在有机化学中即**亚胺（Imine）**结构（碳氮双键，$C=N$）。*
* **反应机制（以丙氨酸为例）**：
  1. 酶口袋中分别结合氨基酸和 $\alpha$-酮戊二酸，中间为 PLP。
  2. 氨基酸将氨基交给 PLP，PLP 再将其转移给 $\alpha$-酮戊二酸。
  3. $\alpha$-酮戊二酸将双键氧交给 PLP，PLP 再将其转移给氨基酸的碳骨架。
* **反应特点**：**高度可逆（Reversible）**。

### 2. 反应实例 1：丙氨酸的转氨基作用
* **底物**：
  * **丙氨酸（Alanine）**：以两性离子（Zwitterion，同时带正负电荷、净电荷为中性）形式存在，侧链为甲基（$-CH_3$）。
  * **$\alpha$-酮戊二酸（$\alpha$-Ketoglutarate, $\alpha$-KG）**：属于酮酸，也是三羧酸循环（Krebs cycle）的中间产物。
* **催化酶**：**丙氨酸氨基转移酶 / 谷丙转氨酶（Alanine Aminotransferase / Transaminase, ALT）**。
* **反应方程式**：
  $$\text{丙氨酸 (Alanine)} + \alpha\text{-酮戊二酸 (}\alpha\text{-KG)} \xrightleftharpoons[\text{PLP}]{\text{ALT}} \text{丙酮酸 (Pyruvate)} + \text{谷氨酸 (Glutamate)}$$

### 3. 反应实例 2：天冬氨酸的转氨基作用
* **底物**：
  * **天冬氨酸（Aspartate）**：结构与谷氨酸相似，但碳链比谷氨酸少一个 $-CH_2-$ 基团。
  * **$\alpha$-酮戊二酸（$\alpha$-KG）**
* **催化酶**：**天冬氨酸氨基转移酶 / 谷草转氨酶（Aspartate Aminotransferase / Transaminase, AST）**。
* **反应方程式**：
  $$\text{天冬氨酸 (Aspartate)} + \alpha\text{-酮戊二酸 (}\alpha\text{-KG)} \xrightleftharpoons[\text{PLP}]{\text{AST}} \text{草酰乙酸 (Oxaloacetate, OAA)} + \text{谷氨酸 (Glutamate)}$$

---

## 三、 转氨基产物的代谢去向

通过上述转氨基反应，体内会大量生成**丙酮酸/草酰乙酸**等碳骨架，以及共同的氨基载体——**谷氨酸**。

### 1. 丙酮酸（Pyruvate）的去向（在肌肉与肝脏中）
1. **有氧氧化产能**：
   $$\text{丙酮酸} \rightarrow \text{乙酰辅酶A (Acetyl-CoA)} \rightarrow \text{三羧酸循环 (Krebs cycle)} \rightarrow \text{电子传递链 (ETC)} \rightarrow \mathbf{ATP}$$
2. **科里循环（Cori Cycle）与糖异生**：
   * 在肌肉中，丙酮酸可转化为**乳酸（Lactic acid）**并进入血液。
   * 乳酸被运送至**肝脏**，在**乳酸脱氢酶（Lactate dehydrogenase, LDH）**催化下（消耗 $NAD^+$ 生成 $NADH$）重新转化为丙酮酸。
   * 丙酮酸经糖异生途径转化为**6-磷酸葡萄糖（Glucose-6-phosphate）**。
   * 仅肝脏特有的酶——**葡萄糖-6-磷酸酶（Glucose-6-phosphatase）**将其水解为**游离葡萄糖（Free glucose）**，释放入血供肌肉使用。

---

### 2. 谷氨酸（Glutamate）的去向 —— 核心过程二：氧化脱氨基作用（Oxidative Deamination）

不同组织的氨基酸通过转氨基作用将氨基集中到谷氨酸上，随后谷氨酸被运送至**肝脏**（主要发生场所，也可在肌肉等其他组织微量发生），脱去氨基。

* **催化酶**：**谷氨酸脱氢酶（Glutamate dehydrogenase, GDH）**。
* **反应过程**（两步机制简化）：
  1. 谷氨酸脱去氨基并氧化，将 **$NADP^+$** 还原为 **$NADPH$**。
     * *注：$NADPH$ 是极强的还原剂，广泛用于**脂肪酸合成**和**自由基反应**。*
  2. 反应引入水分子（$H_2O$），最终将谷氨酸重新转化为 **$\alpha$-酮戊二酸（$\alpha$-KG）**（可循环再利用）。
* **反应方程式**：
  $$\text{谷氨酸 (Glutamate)} + H_2O + NADP^+ \xrightarrow{\text{谷氨酸脱氢酶}} \alpha\text{-酮戊二酸 (}\alpha\text{-KG)} + NH_3 + NADPH + H^+$$
* **有毒副产物的处理（氨的命运）**：
  * 脱氨基释放出的**氨（Ammonia, $NH_3$）**具有**极强的毒性**。
  * 氨会与质子结合生成**铵离子（Ammonium, $NH_4^+$）**，随后进入肝脏细胞的**线粒体**，参与**尿素循环（Urea cycle）**，转化为毒性较低的**尿素（Urea）**排出体外（下节课重点）。

---

## 四、 氨基酸代谢与三羧酸循环、糖异生的整合

不仅丙氨酸、天冬氨酸和谷氨酸，体内多种氨基酸经分解代谢后，其碳骨架都能进入**三羧酸循环（Krebs Cycle）**的不同节点：

| 氨基酸（Amino Acid） | 转化后的代谢中间产物 |
| :--- | :--- |
| **丙氨酸 (Alanine)** | 丙酮酸 (Pyruvate) |
| **亮氨酸 (Leucine)** | 乙酰辅酶A (Acetyl-CoA) |
| **谷氨酸 (Glutamate)** | $\alpha$-酮戊二酸 ($\alpha$-Ketoglutarate) |
| **缬氨酸 (Valine)** | 琥珀酰辅酶A (Succinyl-CoA) |
| **酪氨酸 (Tyrosine)** | 延胡索酸 (Fumarate) |
| **天冬氨酸 (Aspartate)** | 草酰乙酸 (Oxaloacetate, OAA) |

### 氨基酸分解代谢的两大生理意义：
1. **产生能量（ATP）**：碳骨架进入三羧酸循环彻底氧化，通过电子传递链合成 ATP。
2. **糖异生（Gluconeogenesis，由非糖物质合成葡萄糖）**：
   * 代谢生成的**草酰乙酸（OAA）**在线粒体内转化为**苹果酸（Malate）**。
   * 苹果酸通过**苹果酸-天冬氨酸穿梭（Malate-Aspartate shuttle）**被泵出线粒体进入胞质，并重新氧化为草酰乙酸。
   * 草酰乙酸在 **PEPCK**（磷酸烯醇式丙酮酸羧激酶，*注：视频中讲师口语读作 "Pepsi K"*）的催化下转化为**磷酸烯醇式丙酮酸（PEP）**，最终逆行糖酵解路径合成**葡萄糖**。

---

## 五、 临床意义（Clinical Significance）

转氨酶（**AST** 和 **ALT**）广泛存在于**肝脏、骨骼肌和心肌**细胞内。当这些组织发生损伤时，细胞膜通透性增加或细胞破裂，会将酶释放到血液中。因此，血液检测中的酶学指标是重要的临床诊断依据：

* **血液中 AST 和 ALT 显著升高**：提示可能存在**肝脏损伤**（如肝炎等）或**心肌/骨骼肌损伤**。
* **心肌梗死（Heart Attack / Myocardial Infarction）的联合评估**：如果血液检查同时发现 **AST、ALT 升高**，并伴随**肌酸激酶（Creatine Kinase, CK）**和**肌钙蛋白（Troponin）**水平升高，则高度提示患者可能发生了急性心肌梗死。
* **单纯/以转氨酶升高为主**：通常首先怀疑存在某种形式的**肝脏损伤**。

---

## 六、 核心知识脉络速览

```text
[肌肉/外周组织氨基酸] 
   │  (转氨基作用: ALT / AST，需维生素 B6 衍生物 PLP 形成席夫碱)
   ▼
1. 碳骨架 (丙酮酸 / OAA 等) ──► 进入 TCA 循环产生 ATP 或 经糖异生/科里循环生成葡萄糖
2. 共同产物: 谷氨酸 (Glutamate)
   │
   ▼  (运输至肝脏)
[肝脏：氧化脱氨基作用] (酶: 谷氨酸脱氢酶 GDH; 辅酶: NADP+ ➔ NADPH)
   ├──► 再生 α-酮戊二酸 (α-KG) ──► 循环利用 / 参与能量代谢
   └──► 释放 氨 (NH3, 剧毒) + H+ ➔ 铵离子 (NH4+) ──► 进入线粒体【尿素循环】➔ 尿素排出
```