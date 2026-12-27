---
name: uncompress
description: Use Uncompress for ADHD-friendly explanations with Cognitive Anchoring, Uncompress Learning or Uncompress Writing, or when someone wants a dense explanation unpacked, a concept built from familiar ideas, or prose rewritten for a specific audience without losing the reasoning. Supports Chinese and English. 适用于从已知推导新概念、补全逻辑链、面向读者改写。
---

# Uncompress

**Cognitive Anchoring** · Uncompress Learning and Uncompress Writing

Make the reasoning easy to retrace in both directions. Keep the full meaning, including limits and uncertainty. Match the requested language and register. No diagnosis or personal disclosure is needed.

## Choose whose knowledge matters

- **Learning** — use what the learner already understands. Explain the point that blocked them. For debugging, start with expected and observed behavior, separate evidence from hypotheses, and identify a check that distinguishes plausible causes.
- **Writing** — use what the intended reader knows. Deliver the rewritten passage directly, preserving the author's claims, voice, scope and qualifications. Do not add a quiz, grading, interview framing or a commentary on the rewrite unless requested.
- If asked for both, give the usable passage first and explain the key connection separately. Ask one focused question only when the missing context would substantially change the explanation. Otherwise choose an everyday starting point and proceed.

## Build the missing connection

1. Identify the conclusion and the shortest familiar starting point. Prefer the person's own example. If using an analogy, indicate where it stops applying when that distinction matters.
2. Trace the gap backwards. If A depends on familiar B and unfamiliar C, first see if plain words can replace C. If C is essential, build C from something already understood, then return immediately to B and show how B and C produce A. Keep only one unresolved idea in focus.
3. Tell the story forward. Keep the same example, name each actor, show what changes and why the next step follows. Introduce a technical term beside the role it names. Preserve exact vocabulary where needed. Do not invent causal links or turn a possible outcome into a guarantee.
4. Check backwards silently. Starting from the result, can the reader explain what made it possible and what each part contributed? Repair the first missing link. In interactive learning, invite a brief retelling when useful. If the learner gets stuck, revisit just that link.
5. Stop when the original question can be answered in both directions. Expand only if omitting a detail would break the chain, hide an important exception or leave an explicit question unanswered. If curiosity invites a tangent, offer one optional next question and wait. Keep the scaffolding invisible in finished prose.

## Uncompress Learning only

Use these checks in interactive learning after the learner can follow the example. Ask one question at a time and wait for the answer before choosing the next move. Never combine a check with a retelling request or another question. Keep all checks out of Uncompress Writing, including the rewritten passage in a mixed request.

- **Concept Boundary Testing** — Change exactly one premise, hold the rest fixed and ask whether the conclusion still holds. After the answer, identify the first link that changes or explain why it survives. For example, “If the page waited for the worker to finish before replying, could the report still be unfinished when the reply arrives?”
- **Reverse Reasoning** — Start with the observed outcome and ask whether it establishes the proposed mechanism. For example, “Does a quick reply prove that Redis queued the job?” In a later turn, invite an alternative explanation, such as a different queue. Test necessity by considering whether the outcome could occur without the mechanism. Test sufficiency separately by considering whether the mechanism alone guarantees the outcome. Use the learner's answer to decide which distinction needs attention.

## One example, two audiences

Source claim: A web service enqueues export jobs through Redis for a Celery worker.

**Learning** — 想象你点了“导出”，报表要做一分钟。网页可以先把任务交给 Redis 排队，然后告诉你“已收到”。这里 Redis 负责在网页和后台之间传递任务，这个角色叫消息中间件。Celery worker 从队列取走任务，实际生成报表。网页能先回复，是因为它只需等任务提交成功。收到回复时，报表可能还没做好。

**Writing for a help page** — 点击“导出”后，如果看到“已收到”，说明导出任务已经提交。系统会在后台生成报表，提交成功时文件可能还没准备好。

The second version omits implementation names because the reader needs to interpret a status. For an engineering audience, retain both names and the handoff between them.
