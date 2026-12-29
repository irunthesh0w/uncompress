<div align="center">

# Uncompressed

**English** · [简体中文](README.zh-CN.md)

**AI compresses information. Uncompressed restores the reasoning.**<br>
AI 压缩了信息，Uncompressed 还原了推理过程。

[![Download v1.1.1](https://img.shields.io/badge/download-v1.1.1-24579A)](https://github.com/irunthesh0w/uncompressed/releases/latest/download/uncompressed.zip)
[![Uncompressed Writing](https://img.shields.io/badge/Uncompressed-Writing-98466B)](#uncompressed-writing)
[![Uncompressed Learning](https://img.shields.io/badge/Uncompressed-Learning-126070)](#uncompressed-learning)

</div>

**Before**

> When the marginal cost of grazing is shared, individual incentives can lead to overuse of a common pasture.

**After**

> Ten households share a pasture. If one family adds a cow, that family gets all the extra milk. But the cow eats grass that all ten households depend on. Each family has the same reason to add a cow. If the herd eats grass faster than it grows back, everyone ends up with less feed.

<div align="center">

**[Quick start](#quick-start)** · [Research note](#research-note) · [References](#references)

</div>

---

## Quick start

Start with something familiar, then reconstruct each step that connects it to the conclusion. Choose Uncompressed Writing for a finished passage or Uncompressed Learning for an interactive explanation.

[Download the skill ZIP](https://github.com/irunthesh0w/uncompressed/releases/latest/download/uncompressed.zip) and import it in a skill manager, or unpack the `uncompressed` folder into your agent’s skills directory. You can also paste [SKILL.md](SKILL.md) into a chat and try either prompt below.

### Uncompressed Writing

> Use $uncompressed to rewrite the sentence above for a village meeting. Keep the condition that makes overuse possible.

Start with what the audience knows. Return the finished passage directly, keeping the author’s voice and qualifications.

### Uncompressed Learning

> Use $uncompressed to help me understand why a family might add a cow even when the pasture is running out. Test my reasoning one question at a time.

Follow one example from a familiar decision to its consequences. **Concept Boundary Testing** changes one premise, as in the pasture example. **Reverse Reasoning** starts at the other end.

**Change one premise**

> Suppose grass grows back faster than even the larger herd can eat it. Will the pasture still be depleted?

<details>
<summary><b>Check the boundary</b></summary>

The incentive stays the same. With enough grass, the herd can grow without depleting the pasture.

</details>

**Reason backwards**

> The pasture is bare. Does that prove the families added more cows?

<details>
<summary><b>Check the inference</b></summary>

A drought could also explain the bare ground. Adding cows may be unnecessary for that outcome, and abundant grass shows why adding cows alone may be insufficient. In a lesson, the agent waits for each answer before probing the next step.

</details>

Both modes work in English and Chinese.

---

## Research note

**Research question.** When an explanation skips a causal step, does restoring it help readers apply the idea to a new case? In the pasture example, the key step is that the family gets all the extra milk while every household bears part of the cost.

### Related evidence

Readers bring different background knowledge to the same text, which can change how much they benefit from explicit connections (McNamara et al., 1996). Uncompressed starts with a familiar example and fills in the link a particular reader might miss.

Uncompressed Learning then asks the learner to explain the link in their own words (Chi et al., 1994). Changing only the grass growth rate creates a contrast that draws attention to the condition for depletion (Schwartz & Bransford, 1998). Reading comprehension also varies with task demands in ADHD research (Parks et al., 2022), so the proposed test separates recall from application.

### Proposed test

**Status: Study proposal. No data have been collected.**

1. Check prior knowledge, then randomly assign readers to two versions of the same passage. Match length and vocabulary. Only one version spells out who gets the benefit and who shares the cost.
2. Ask both groups to recall the pasture example. Then give them a new case involving households pumping water from a shared well.
3. Score transfer separately from recall. Before seeing group assignments, reviewers award one point each for identifying the private benefit, the shared cost and the condition under which pumping exceeds replenishment.

**Prediction.** Readers who see the missing link will earn higher transfer scores. Similar scores across groups would weaken that prediction.

**Limits.** One short passage cannot establish long-term learning or an ADHD-specific benefit. This comparison isolates the rewrite. The value of interactive questioning would need a separate test.

---

## References

These sources give context for the design. None of the studies evaluated Uncompressed.

### Technical writing standard

Aerospace, Security and Defence Industries Association of Europe. (2025). *Simplified Technical English: Standard for technical documentation* (ASD-STE100, Issue 9). <https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf>

> Uncompressed Writing uses consistent terms for the same actor or action. Uncompressed makes no claim of compliance with ASD-STE100.

### Related research

Chi, M. T. H., De Leeuw, N., Chiu, M.-H., & Lavancher, C. (1994). Eliciting self-explanations improves understanding. *Cognitive Science, 18*(3), 439–477. <https://doi.org/10.1016/0364-0213(94)90016-7>

> Uncompressed Learning invites learners to explain a missing step in their own words.

McNamara, D. S., Kintsch, E., Songer, N. B., & Kintsch, W. (1996). Are good texts always better? Interactions of text coherence, background knowledge, and levels of understanding in learning from text. *Cognition and Instruction, 14*(1), 1–43. <https://doi.org/10.1207/s1532690xci1401_1>

> Both modes use the reader’s prior knowledge to decide which connections to spell out.

Parks, K. M. A., Moreau, C. N., Hannah, K. E., Brainin, L., & Joanisse, M. F. (2022). The task matters: A scoping review on reading comprehension abilities in ADHD. *Journal of Attention Disorders, 26*(10), 1304–1324. <https://doi.org/10.1177/10870547211068047>

> This [review](https://pubmed.ncbi.nlm.nih.gov/34961391/) provides context for how reading tasks differ in their demands on readers with ADHD.

Schwartz, D. L., & Bransford, J. D. (1998). A time for telling. *Cognition and Instruction, 16*(4), 475–522. <https://doi.org/10.1207/s1532690xci1604_4>

> The [paper’s contrasting cases](https://www.wright.edu/sites/www.wright.edu/files/uploads/2017/Feb/event/Schwartz_Bransford_1998_TimeForTelling.pdf) illustrate the idea behind comparing two pastures that differ only in how fast the grass grows.
