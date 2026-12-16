# grill-me

**English** | [繁體中文](./README.zh-TW.md)

An open-source [Agent Skill](https://agentskills.io/) that turns your AI coding agent into a rigorous staff-engineer interviewer—stress-testing your plan, spec, or architecture through focused, decision-tree questioning until both sides reach shared consensus before a single line of code is written.

## Why?

Most AI coding mistakes happen before implementation even begins: vague requirements, unexamined edge cases, and silent assumptions. Instead of letting your agent guess and start editing files, **`grill-me`** flips the workflow:

- **Explores the codebase first** — answers factual questions by reading your repo instead of wasting your time.
- **Walks the decision tree top-down** — resolves upstream blocking decisions before drilling into details.
- **Asks 1–3 high-leverage questions per round** — never dumps an overwhelming wall of questions.
- **Always suggests a recommended default** — includes a concrete recommendation and rationale so you can confirm fast or push back sharply.
- **Ends with a Design Consensus Summary** — locks in goals, non-goals, key decisions, edge cases, and verification criteria before implementation starts.

## Repository Structure

```text
just-grill-me/
├── LICENSE
├── README.md
├── README.zh-TW.md
└── skills/
    └── grill-me/
        ├── SKILL.md
        └── references/
            └── decision-summary.md
```

## Installation

### Option 1: Install via `skills` CLI (Recommended)

Install the skill into Antigravity, Claude Code, Cursor, Codex, Gemini CLI, and other compatible agents with:

```bash
npx skills add cheletomaleche/just-grill-me
```

### Option 2: Manual Installation

Copy `skills/grill-me/` into your agent's skills directory:

| Agent / Scope | Destination Path |
| :--- | :--- |
| **Antigravity (Project)** | `<repo>/.agents/skills/grill-me/` |
| **Antigravity (Global)** | `~/.gemini/config/skills/grill-me/` |
| **Claude Code (Project)** | `<repo>/.claude/skills/grill-me/` |
| **Claude Code (Global)** | `~/.claude/skills/grill-me/` |
| **Cursor / Codex / Cross-agent** | `<repo>/.agents/skills/grill-me/` |

## Usage

Trigger the skill whenever you have a rough idea, RFC, migration plan, or feature spec you want pressure-tested:

> "Use the `grill-me` skill on my plan to add multi-tenant webhooks to this service."

> "I want to refactor our auth middleware to support API keys alongside JWTs. Grill me on the design before we write any code."

### What to Expect

1. The agent reads relevant files in your codebase to ground itself.
2. It restates what is already clear and asks 1–3 focused questions on the highest-leverage unresolved branch—each with a **Recommended** option.
3. You answer (e.g., *"Go with the recommended option, except make retries exponential"*), and the agent follows the next branch until no blocking ambiguities remain.
4. It produces a structured **Design Consensus Summary** and waits for your sign-off before planning or coding.

## Customization

- Edit [skills/grill-me/SKILL.md](./skills/grill-me/SKILL.md) to tailor the interview dimensions (e.g., adding compliance, mobile offline sync, or cost-budget checks for your team).
- Edit [skills/grill-me/references/decision-summary.md](./skills/grill-me/references/decision-summary.md) to match your team's RFC, ADR, or ticket format.

## License

MIT — see [LICENSE](./LICENSE).
