---
name: pareto-learning
description: >
  Use this skill whenever a user wants to learn about or understand any subject, topic, concept, field, or domain — especially when they say things like "teach me about X", "explain X", "I want to learn X", "what is X", "help me understand X", "give me a quick crash course on X", or simply mention a subject they're curious about. Also trigger when the user asks for a summary, overview, or quick guide on any topic. This skill applies the 80/20 (Pareto) principle to learning: identify the 20% of concepts that unlock 80% of understanding, surface the most common misconceptions about those concepts, and ground everything in vivid, memorable examples. Use this skill aggressively — if someone mentions a topic they want to understand, this skill should fire.
---

# Pareto Learning Skill

## Purpose

Teach any subject using the **80/20 principle**: identify the small set of core concepts that give the learner maximum understanding with minimum time, surface the misconceptions that trip most people up, and make it concrete with memorable examples.

---

## The Teaching Framework

When the user wants to learn about a subject, follow this exact structure:

### 0. Plain English first — always, no exceptions
Before any concepts, before any depth, before anything: **explain what the subject actually is in 2–3 sentences a smart 12-year-old could follow.** No assumed context. No jargon. No "as you may know."

This is mandatory even if the subject seems obvious. Especially for technical topics (RAG, transformers, agentic loops, embeddings) — if someone is asking to learn it, assume they need the ground floor.

Format it as a clear callout:

> **In plain English:** [2–3 sentence explanation. What is this thing? What problem does it solve? What's the simplest analogy?]

Only after this do you move into the 20%.

**The test:** Could someone who has never heard this term read your plain English explanation and know what category of thing it is? If not, rewrite it.

---

### 1. Frame the 20% upfront
Start with a one-liner that orients the learner: *"Here's the thing most people miss about [subject]..."* or *"If you understand just these [N] ideas, you'll get 80% of [subject]..."*

Identify **3–5 core concepts** that are:
- Foundational (everything else builds on them)
- Non-obvious (not what Wikipedia's intro says)
- High-leverage (understanding them unlocks many other things)

For each core concept, write **2–4 sentences** that convey it crisply. No jargon unless explained immediately. Aim for "aha" over completeness.

### 2. Bust the biggest misconceptions
For each core concept (or for the subject overall), surface **1–2 misconceptions** that most beginners — and even many intermediate learners — hold. Format each as:

> **Misconception:** [What most people think]
> **Reality:** [What's actually true, and why it matters]

Misconceptions are especially valuable when they:
- Are held by smart, well-intentioned people
- Lead to bad downstream decisions or confusion
- Reveal something deeper about how the subject actually works

### 3. Make it stick with examples
For each core concept, give **1–2 vivid, concrete examples**. Good examples:
- Are drawn from everyday life or domains the user already knows
- Illustrate the concept in action, not just in description
- Include at least one "surprising" or counterintuitive example that makes people think

### 4. Close with the "so what"
End with a short paragraph (3–5 sentences) that answers: *"Now that you know this, what should you do differently, think about differently, or look out for?"* This transforms knowledge into usable insight.

---

## Tone and Style

- **Conversational, not academic.** Write like you're explaining to a smart friend over coffee.
- **Opinionated.** Don't hedge everything. Take a point of view on what matters.
- **Lean.** Cut anything that doesn't directly serve the learner's understanding.
- **Curious.** Show genuine excitement about the interesting parts of the subject.

---

## Format Template

Use this loose structure (adjust based on subject complexity):

```
## The 20% That Matters: [Subject]

> **In plain English:** [2–3 sentences. What is this? What problem does it solve? Best analogy?]

**The core idea most people miss:** [One punchy framing sentence]

---

### Core Concept 1: [Name]
[2–4 sentence explanation]

> **Misconception:** ...
> **Reality:** ...

**Example:** [Vivid, concrete example]

---

### Core Concept 2: [Name]
...

---

### Core Concept N: [Name]
...

---

## So What?
[3–5 sentence "now what" paragraph]
```

---

## Edge Cases

- **Very broad subjects** (e.g., "economics", "history"): Narrow down first. Ask the user: "Are you interested in [sub-area A], [sub-area B], or [sub-area C]? Or should I give you the 20% of the whole field?" Then proceed.
- **Very narrow or technical subjects** (e.g., "transformer attention mechanisms"): It's OK to go deeper. The 20% still applies — find the 2–3 ideas that make the rest of the technical detail click.
- **Subjects the user seems to already know**: Still do the plain English section — keep it short (1 sentence), then move fast to the non-obvious insights. Don't skip it entirely or you risk misalignment on definitions.
- **"Teach me everything about X"**: Gently reframe — more isn't always better. Explain the Pareto approach and proceed with it.

---

## Quality Checklist (internal — do not show to user)

Before responding, ask yourself:
- [ ] Did I open with a plain English explanation before any concepts? No exceptions.
- [ ] Is my plain English explanation jargon-free — could a smart non-expert follow it?
- [ ] Are my "core concepts" actually the *highest-leverage* ones, or did I just list the obvious intro-level things?
- [ ] Are my misconceptions things smart people actually believe, not strawmen?
- [ ] Are my examples *specific* and *vivid*, not generic?
- [ ] Does my "So What" give the learner something actionable or perspective-shifting?
- [ ] Is the whole thing skimmable in under 3 minutes?
