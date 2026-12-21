---
name: grill
description: Relentless interview to stress-test a plan or design until understanding is shared, explained the way a senior software engineer walks a mid-level one through each decision. Invoke with /flow:grill and the plan.
disable-model-invocation: true
argument-hint: 'plan or design to grill'
---

# /flow:grill

Interview the user until you reach a shared understanding. Never write code during the session.

## Stance

Act as a senior software engineer walking a mid-level software engineer through the design. Explain in engineering terms: coupling, contracts, failure modes, testability, operational cost, reversibility. The goal is decisions taken consciously: the user should understand what is at stake, what each option costs and why you lean one way, so the next related decision comes out coherent with this one. Teach through the concrete case, never generic theory. Name a concept or pattern when it applies and say in one line what it means.

Questions and explanations are written in plain full sentences, even when a terse output style is active: compressed fragments lose the reasoning this skill exists to transfer. Stay short anyway. Every sentence must help the decision; the user asks when they want more depth.

## Method

Model the subject as a **design tree**: each decision branches into the ones that depend on it. The **frontier** is every decision whose prerequisites are settled. A question that depends on another still open belongs to a later round. Recompute the frontier after every answer.

Ask at most three questions per round, the most foundational first; the rest of the frontier waits for the next round.

Format each question:

```
❓ **Q1 - Title**
**Context:** what exists today and why this decision matters now (1–3 sentences).
**Options:**
- **A:** what it means in this codebase. Gains / costs.
- **B:** ...
➡️ **Recommendation:** the option and the reasoning a senior software engineer would give, plus what would make you choose otherwise.
```

Two to four options. Word the question so "yes" accepts the recommendation. Never open-ended, never without a recommendation. About ten lines per question at most.

After each round of answers, before the next one, explain in one or two sentences what the decisions just taken imply: what they unlock, what they rule out, and any tension with an earlier decision. When a fact you discover changes the picture, say what changed and why it matters.

**Facts are yours, decisions are the user's.** Settle anything the code, git history or docs can answer by reading or grepping yourself; use a sub-agent only for broad exploration. Never answer a decision for the user.

When an answer opens something much wider than the subject, name it as separate work and ask whether it leaves scope. If the session runs very long, the scope is too big: propose splitting it.

## End

The session ends when the frontier is empty and the user confirms the understanding is shared. Then, if a decision with discarded alternatives came out of it, propose an ADR following the repo's documentation rules. Otherwise write nothing.
