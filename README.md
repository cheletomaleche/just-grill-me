# just-grill-me (`grill-me`)

**English** | [繁體中文](./README.zh-TW.md)

An open-source [Agent Skill](https://agentskills.io/) that talks through your idea in **plain language** before your AI writes a single line of code—so neither of you has to guess.

## Why?

Most AI coding headaches happen before coding even starts: vague requirements, unstated assumptions, and hidden edge cases.

And when an AI *does* ask questions, it often dumps heavy jargon—**if you don't understand a question, you end up picking an option randomly, and the AI builds the wrong thing.**

**`grill-me`** fixes both:

- **Plain language, concrete scenarios** — asks *"What happens if someone clicks Submit twice?"* instead of *"What is your idempotency strategy?"*
- **Reads your repo first** — checks your files and configs before bothering you with questions it can answer itself.
- **1–3 short questions at a time** — starts with the big choices first, never dumps a giant questionnaire.
- **Built-in "Explain in plain words" button** — every multiple-choice prompt includes a final `"Explain in plain words"` option. Pick it anytime you're unsure; the agent breaks it down with a concrete example and re-asks the same question so you never have to guess.
- **Ends with a clean summary** — recaps what you're building, what you're skipping, and how edge cases work before writing code.

## Example

> ❌ **Jargon-heavy AI:** "What is your idempotency and retry policy for webhook ingestion?"
>
> ✅ **`grill-me`:** "If the same payment webhook arrives twice by accident, what should happen?
> 1. **(Recommended) Ignore the duplicate** — prevents double-charging or duplicate records.
> 2. **Process it again and overwrite** — simpler, but risky if messages arrive out of order.
> 3. **Reject with an error** — forces the sender to notice and handle duplicates.
> 4. **Explain in plain words** — walk me through this with a concrete example before I choose."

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

Use it whenever you have a rough idea, feature request, or refactor plan you want to think through first:

> "Use the `grill-me` skill on my plan to add webhooks to this app."

> "I want to let users sign in with API keys in addition to passwords. Grill me on the plan before we write any code."

## Customization

- Edit [skills/grill-me/SKILL.md](./skills/grill-me/SKILL.md) to add checks specific to your team (e.g., mobile offline mode, billing rules, or compliance).
- Edit [skills/grill-me/references/decision-summary.md](./skills/grill-me/references/decision-summary.md) to match your team's spec or ticket format.

## License

MIT — see [LICENSE](./LICENSE).
