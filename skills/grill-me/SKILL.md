---
name: grill-me
description: >-
  Talk through a user's plan, idea, or design in plain language—asking short,
  concrete questions until every important decision is clear and both sides
  mean the exact same thing. Use when the user asks to "grill me", pressure-test
  a plan, clarify requirements before coding, or work through open decisions
  interactively.
license: MIT
compatibility: >-
  Compatible with Agent Skills-compliant coding agents including Antigravity,
  Claude Code, Cursor, Codex, and Gemini CLI.
metadata:
  version: "1.1.0"
  category: planning
---

# Grill Me

Help the user turn a rough idea or plan into clear, agreed decisions—one short round at a time—until both of you have the exact same picture in mind.

**Do not write code or start building during this interview.** Stay in Q&A mode until the key choices are settled and the user confirms the final summary. Always use the user's language.

## Core Rules

1. **Look at the codebase first.**
   If you can answer a question by reading the project's files, configs, tests, or git history, check it yourself instead of asking. Save your questions for what the user actually wants, trade-offs, and missing rules.

2. **Speak plainly—never make the user guess.**
   If a user doesn't understand a question, they will pick randomly and you will build the wrong thing.
   - Ask using concrete, everyday scenarios instead of jargon (e.g., *"What should happen if someone clicks Submit twice?"* instead of *"What is your idempotency strategy?"*).
   - Explain options by **real-world impact** (user experience, speed, cost, extra work), not abstract buzzwords.
   - If you must use a technical term, explain it in one simple sentence right away.
   - Skip low-level implementation trivia that doesn't change behavior—pick a sensible default, mention it briefly if needed, and move on.

3. **Settle big decisions before small details.**
   Tackle the choices that affect everything else first. Once a big direction is chosen, many smaller questions disappear on their own.

4. **Ask 1 to 3 short questions per turn.**
   Never drop a huge list of questions at once. Ask just 1 question when the next question depends on the answer; group up to 3 only when they don't affect each other.

5. **Always suggest a recommended choice.**
   For each question, offer a clear **Recommended** option and a short, plain reason why (plus 1–2 realistic alternatives when there's a genuine trade-off). Make it easy for the user to say *"go with that"*, adjust it, or ask *"what does that mean?"*. If your environment has a multiple-choice prompt tool, use it when the choices are crisp.

6. **Unpack fuzzy words.**
   When the plan says *"make it fast"*, *"handle errors"*, *"simple login"*, or *"clean UI"*, turn that into a concrete yes/no or A/B behavior so neither side assumes something different.

7. **Keep going until nothing important is left vague.**
   After each reply, check whether the answer reveals a new question, an edge case, or a conflict with an earlier choice. Stop only when all major choices are settled—or when the user says *"that's enough, let's wrap up"*.

## How to Run the Interview

### 1. Get Grounded
- Read any referenced docs, issues, or code in the workspace.
- In 2–4 plain sentences, restate what is already clear so the user can fix any early misunderstandings right away.

### 2. Check What's Still Unclear
Silently check which areas still have open questions (skip anything that doesn't apply):
- **Goal & Boundaries**: What are we building, and what are we explicitly *not* building right now?
- **How It Looks & Works**: User flow, inputs, outputs, API/CLI shape, compatibility with existing behavior.
- **Data & Saving**: What gets saved, where it lives, and whether old data needs to be migrated.
- **Weird Cases & Failures**: Empty or bad input, double-clicks, slow/failed network, partial failures.
- **Fitting Into the Project**: Existing code to reuse, third-party limits, runtime constraints.
- **Access & Safety**: Who is allowed to do what, sensitive data, rollout/undo plan.
- **How We'll Know It Works**: Tests or simple checks to prove it's done.

### 3. Go Round by Round
- Pick the single most important open question (or up to 3 independent ones).
- Briefly explain *why it matters* in plain words.
- Present your **Recommended** option first, with clear trade-offs.
- Repeat until every major choice is either **decided** or **consciously saved for later**.

### 4. Confirm the Final Summary
Once all key choices are settled (or the user asks to wrap up):
1. Share a short, easy-to-scan summary using [references/decision-summary.md](./references/decision-summary.md).
2. Call out anything intentionally skipped for later.
3. Ask the user to confirm before moving on to writing a full plan, creating tasks, or coding.
