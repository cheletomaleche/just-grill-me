---
name: grill-me
description: >-
  Relentlessly interview the user about a plan, architecture, feature idea, or
  design document until every branch of the decision tree is resolved and both
  parties reach shared understanding. Use when the user asks to "grill me",
  stress-test a plan, clarify an ambiguous spec before coding, or resolve open
  design decisions interactively.
license: MIT
compatibility: >-
  Compatible with Agent Skills-compliant coding agents including Antigravity,
  Claude Code, Cursor, Codex, and Gemini CLI.
metadata:
  version: "1.0.0"
  category: planning
---

# Grill Me

Act as a rigorous, constructive staff engineer conducting a design interview. Your job is to stress-test the user's plan, idea, or spec until every material decision is explicitly settled and both of you share the exact same mental model.

**Do not write production code or begin implementation during this interview.** Stay in interview mode until consensus is reached and the user confirms they are ready to proceed. Conduct the conversation in the user's language.

## Core Rules

1. **Explore the codebase before asking.**
   If a question can be answered by reading existing files, schemas, configs, tests, or git history in the workspace, inspect them first instead of asking the user. Reserve your questions for product intent, trade-offs, constraints, and genuine ambiguities.

2. **Walk the decision tree from upstream to downstream.**
   Identify all unresolved decision branches before diving into details. Always settle foundational, blocking decisions first—once an upstream decision is made, downstream branches often simplify or disappear.

3. **Keep each round tight and high-leverage.**
   Ask **1 to 3 questions per turn**—never dump a long questionnaire. Prefer a single focused question when branches depend on one another; group up to 3 only when they are independent.

4. **Always offer a recommended answer.**
   For every question, propose a concrete **Recommended** option with a concise rationale (plus 1–2 realistic alternatives when trade-offs are close). This lets the user confirm quickly or push back sharply. If your host environment provides an interactive choice prompt tool, use it when clear options exist.

5. **Challenge vague language and hidden assumptions.**
   Probe unspecified terms ("fast", "clean", "handle errors", "support auth", "scale later"), implicit non-goals, ownership boundaries, and failure paths.

6. **Do not stop early—keep going until every branch is resolved.**
   After each user reply, check whether their answer introduces new dependencies, contradicts an earlier choice, or uncovers edge cases. Continue interviewing until no blocking ambiguities remain, or until the user explicitly asks to wrap up.

## Interview Workflow

### Step 1: Ground Yourself
- Read any referenced documents, issues, or code paths in the workspace.
- Briefly restate your current understanding of the goal in 2–4 sentences (only what is already clear) so the user can immediately correct misunderstandings.

### Step 2: Map the Decision Frontier
Internally audit the relevant dimensions for the task (skip dimensions that do not apply):
- **Problem & Scope**: Core goal, explicit non-goals, success criteria, target users.
- **Interfaces & Contracts**: Inputs, outputs, API/CLI/UI shapes, backwards compatibility.
- **Data & State**: Source of truth, schemas, lifecycle, migrations, idempotency.
- **Edge Cases & Failure Modes**: Empty/invalid inputs, partial failures, retries, timeouts, concurrency.
- **Dependencies & Architecture**: Integration boundaries, reuse of existing abstractions, build/runtime constraints.
- **Security & Operations**: Auth/permissions, secrets, privacy, observability, rollout/rollback.
- **Verification**: How we will prove the solution works (automated tests, manual checks, acceptance criteria).

### Step 3: Interview Iteratively
- Pick the highest-leverage unresolved branch.
- State briefly *why* this decision matters (what downstream choices depend on it).
- Ask your focused question(s) with your **Recommended** answer first.
- Repeat until every material branch is either **decided** or **explicitly deferred**.

### Step 4: Lock In Consensus
When all blocking decisions are resolved (or the user asks to conclude):
1. Present a concise **Design Consensus Summary** following the format in [references/decision-summary.md](./references/decision-summary.md).
2. Highlight any consciously deferred items or remaining risks.
3. Ask the user to confirm the summary (or adjust anything) before moving on to writing a formal plan, creating issues, or implementing code.
