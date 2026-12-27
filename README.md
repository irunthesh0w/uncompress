<h1 align="center">Uncompress</h1>
<p align="center"><strong>AI compresses information. Uncompress restores the reasoning.</strong><br>
AI 压缩了信息，Uncompress 还原了推理过程。</p>

**Before**

> When the marginal cost of grazing is shared, individual incentives can lead to overuse of a common pasture.

**After**

> Ten households share a pasture. If one family adds a cow, that family gets all the extra milk. But the cow eats grass that all ten households depend on. Each family has the same reason to add a cow. If the herd eats grass faster than it grows back, everyone ends up with less feed.

**Change one premise**

> Suppose grass grows back faster than even the larger herd can eat it. Will the pasture still be depleted?

The incentive stays the same. With enough grass, the herd can grow without depleting the pasture.

## Quick start

Uncompress uses **Cognitive Anchoring**. Start with something familiar, then reconstruct each step that connects it to the conclusion. Choose Anchored Writing for a finished passage or Anchored Learning for an interactive explanation.

[Download the skill ZIP](https://github.com/ninthmoon19/uncompress/releases/latest/download/uncompress.zip) and import it in a skill manager, or unpack the `uncompress` folder into your agent’s skills directory. You can also paste [SKILL.md](SKILL.md) into a chat and try either prompt below.

### Anchored Writing

> Use $uncompress to rewrite the sentence above for a village meeting. Keep the condition that makes overuse possible.

Start with what the audience knows. Return the finished passage directly, keeping the author’s voice and qualifications.

### Anchored Learning

> Use $uncompress to help me understand why a family might add a cow even when the pasture is running out. Test my reasoning one question at a time.

Follow one example from a familiar decision to its consequences. **Concept Boundary Testing** changes one premise, as in the grass example above. **Reverse Reasoning** starts at the other end.

> The pasture is bare. Does that prove the families added more cows?

A drought could also explain the bare ground. Adding cows may be unnecessary for that outcome, and abundant grass shows why adding cows alone may be insufficient. In a lesson, the agent waits for each answer before probing the next step.

Both modes work in English and Chinese.

## References

These sources give context for the design. None of the studies evaluated Uncompress.

### Technical writing standard

Aerospace, Security and Defence Industries Association of Europe. (2025). *Simplified Technical English: Standard for technical documentation* (ASD-STE100, Issue 9). <https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf>

> Anchored Writing uses consistent terms for the same actor or action. Uncompress makes no claim of compliance with ASD-STE100.

### Related research

Chi, M. T. H., De Leeuw, N., Chiu, M.-H., & Lavancher, C. (1994). Eliciting self-explanations improves understanding. *Cognitive Science, 18*(3), 439–477. <https://doi.org/10.1016/0364-0213(94)90016-7>

> Anchored Learning invites learners to explain a missing step in their own words.

McNamara, D. S., Kintsch, E., Songer, N. B., & Kintsch, W. (1996). Are good texts always better? Interactions of text coherence, background knowledge, and levels of understanding in learning from text. *Cognition and Instruction, 14*(1), 1–43. <https://doi.org/10.1207/s1532690xci1401_1>

> Both modes use the reader’s prior knowledge to decide which connections to spell out.

Parks, K. M. A., Moreau, C. N., Hannah, K. E., Brainin, L., & Joanisse, M. F. (2022). The task matters: A scoping review on reading comprehension abilities in ADHD. *Journal of Attention Disorders, 26*(10), 1304–1324. <https://doi.org/10.1177/10870547211068047>

> This [review](https://pubmed.ncbi.nlm.nih.gov/34961391/) provides context for how reading tasks differ in their demands on readers with ADHD.

Schwartz, D. L., & Bransford, J. D. (1998). A time for telling. *Cognition and Instruction, 16*(4), 475–522. <https://doi.org/10.1207/s1532690xci1604_4>

> The [paper’s contrasting cases](https://www.wright.edu/sites/www.wright.edu/files/uploads/2017/Feb/event/Schwartz_Bransford_1998_TimeForTelling.pdf) illustrate the idea behind comparing two pastures that differ only in how fast the grass grows.
