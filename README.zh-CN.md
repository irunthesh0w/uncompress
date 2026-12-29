<div align="center">

# Uncompressed

[English](README.md) · **简体中文**

**AI 压缩了信息，Uncompressed 还原了推理过程。**<br>
AI compresses information. Uncompressed restores the reasoning.

[![下载 v1.1.1](https://img.shields.io/badge/download-v1.1.1-24579A)](https://github.com/irunthesh0w/uncompressed/releases/latest/download/uncompressed.zip)
[![Uncompressed Writing](https://img.shields.io/badge/Uncompressed-Writing-98466B)](#uncompressed-writing)
[![Uncompressed Learning](https://img.shields.io/badge/Uncompressed-Learning-126070)](#uncompressed-learning)

</div>

**改写前 · Before**

> 当放牧的边际成本由各户分摊时，个体激励可能导致公共牧场被过度使用。

**改写后 · After**

> 十户人家共用一片牧场。一家多养一头牛，多挤出来的牛奶全归这家。可它每吃掉一口草，十户人家能分的草就少一口。每家一算，都有理由再养一头。等到牛吃草的速度超过草长回来的速度，家家能用来喂牛的草就越来越少了。

<div align="center">

**[快速上手](#快速上手)** · [研究札记](#研究札记) · [参考文献](#参考文献)

</div>

---

## 快速上手

Uncompressed 把你熟悉的事物和结论连起来，补上中间略过的推理。想直接拿到改好的文字，选「Uncompressed Writing」。想弄懂其中的道理，选「Uncompressed Learning」。

[下载技能 ZIP 安装包](https://github.com/irunthesh0w/uncompressed/releases/latest/download/uncompressed.zip)，在技能管理器中导入，或将解压后的 `uncompressed` 文件夹放进智能体的技能目录。也可以把 [SKILL.md](SKILL.md) 的内容粘贴到对话中，再试试下面任意一条指令。

### Uncompressed Writing

> 用 $uncompressed 把上面那句关于公共牧场的话改写成村民开会时能直接讲的话。请保留过度放牧发生的条件。

从听众已经知道的事讲起，直接给出成稿，保留作者的语气和原文对结论的限定。

### Uncompressed Learning

> 用 $uncompressed 帮我弄懂，明明牧草快不够了，为什么一家人还会想多养一头牛？请一次只问一个问题，看看我的推理哪里有遗漏。

沿用同一个例子，从一家人的决定讲到整个牧场的变化。**概念边界测试（Concept Boundary Testing）**只改变一个前提，看看结论是否还成立。**逆向推理（Reverse Reasoning）**则从结果出发，检验能否推断出原因。

**只改变一个前提**

> 假设牛群扩大后，草长回来的速度仍然比牛吃草的速度快。牧草还会被吃光吗？

<details>
<summary><b>展开看结论的适用边界</b></summary>

每家多养牛的理由依然成立。改变的是牧草的再生速度。只要草长得比牛吃得快，牛群扩大也不会耗尽牧草。

</details>

**从结果倒推**

> 牧场已经光秃秃了。单凭这一点，能断定村民多养了牛吗？

<details>
<summary><b>展开看这个推断是否成立</b></summary>

干旱也可能让牧场寸草不生，所以多养牛并非牧草耗尽的必要条件。反过来，如果草长得足够快，多养牛也未必会把草吃光，所以它本身也不是充分条件。

实际练习时，Uncompressed 会等你回答后，再决定下一步追问什么。

</details>

两种模式都支持中文和英文。

---

## 研究札记

**研究问题**　如果一段解释跳过了因果链中的一步，补上这一步，能否帮助读者把原理用到新情境中？在牧场的例子里，关键在于多出来的牛奶归一家，牧草减少的代价却由十家分摊。

### 相关证据

读者的背景知识不同，把文中的逻辑关系说清楚，对他们的帮助也可能不同（McNamara et al., 1996）。因此，Uncompressed 从读者熟悉的例子出发，补上这位读者可能没看出来的联系。

Uncompressed Learning 会请学习者用自己的话解释这层联系（Chi et al., 1994）。把两种情况放在一起，只改变草的生长速度，就更容易看出牧草在什么条件下才会耗尽（Schwartz & Bransford, 1998）。有关 ADHD 的研究也发现，阅读理解表现会随任务要求而变化（Parks et al., 2022）。因此，下面的方案把复述和迁移应用分开考察。

### 拟议检验

**目前仅为研究方案，尚未收集数据。**

1. 先了解读者已有的知识，再随机分组。两组阅读同一段话的两个版本，篇幅和词汇难度相近。只有一个版本明确说明谁获得收益、谁分担成本。
2. 请两组读者先复述牧场的例子，再分析几户人家从同一口井里抽水的新情境。
3. 复述和迁移分开计分。评分者事先不知道读者的分组。读者每指出一项得一分，共三分，分别是单户获得的好处、各户共同承担的代价，以及抽水速度超过井水补充速度的条件。

**预测**　读到完整推理的那组，迁移得分会更高。如果两组得分相近，这一预测得到的支持就会减弱。

**局限**　单凭一段短文，无法判断学习效果能否长期保持，也无法证明 ADHD 读者能从中获得特有的益处。这个比较只考察改写的作用，互动提问的效果还需要另行检验。

---

## 参考文献

以下资料说明设计思路的来源。所列研究均未评估 Uncompressed 的实际效果。

### 技术写作标准

Aerospace, Security and Defence Industries Association of Europe. (2025). *Simplified Technical English: Standard for technical documentation* (ASD-STE100, Issue 9). <https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf>

> Uncompressed Writing 对同一主体或动作使用一致的术语。Uncompressed 不宣称符合 ASD-STE100 标准。

### 相关研究

Chi, M. T. H., De Leeuw, N., Chiu, M.-H., & Lavancher, C. (1994). Eliciting self-explanations improves understanding. *Cognitive Science, 18*(3), 439–477. <https://doi.org/10.1016/0364-0213(94)90016-7>

> Uncompressed Learning 鼓励学习者用自己的话解释省略的步骤。

McNamara, D. S., Kintsch, E., Songer, N. B., & Kintsch, W. (1996). Are good texts always better? Interactions of text coherence, background knowledge, and levels of understanding in learning from text. *Cognition and Instruction, 14*(1), 1–43. <https://doi.org/10.1207/s1532690xci1401_1>

> 两种模式都会根据读者已有的知识，决定哪些联系需要明确写出来。

Parks, K. M. A., Moreau, C. N., Hannah, K. E., Brainin, L., & Joanisse, M. F. (2022). The task matters: A scoping review on reading comprehension abilities in ADHD. *Journal of Attention Disorders, 26*(10), 1304–1324. <https://doi.org/10.1177/10870547211068047>

> 这篇[综述](https://pubmed.ncbi.nlm.nih.gov/34961391/)提供了背景信息，帮助理解不同阅读任务对 ADHD 读者的要求有何差异。

Schwartz, D. L., & Bransford, J. D. (1998). A time for telling. *Cognition and Instruction, 16*(4), 475–522. <https://doi.org/10.1207/s1532690xci1604_4>

> [论文中的对比案例](https://www.wright.edu/sites/www.wright.edu/files/uploads/2017/Feb/event/Schwartz_Bransford_1998_TimeForTelling.pdf)体现了牧场示例的设计思路。比较两个情境时，只改变草的生长速度。
