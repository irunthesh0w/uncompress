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
