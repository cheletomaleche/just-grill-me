# just-grill-me (`grill-me`)

**English** | [繁體中文](./README.zh-TW.md)

An open-source [Agent Skill](https://agentskills.io/) that stress-tests your plan before your AI writes a single line of code—staying crisp and professional by default, with a built-in **"Explain in plain words"** button on every choice so you never have to guess.

## Why?

Most AI coding headaches happen before coding even starts: vague requirements, unstated assumptions, and hidden edge cases.

And when an AI *does* ask questions, it often dumps heavy jargon—**if you don't understand a question, you end up picking an option randomly, and the AI builds the wrong thing.**

**`grill-me`** fixes both:

- **Crisp & professional by default** — moves fast without over-explaining concepts you already know.
- **Built-in "Explain in plain words" button** — every choice box ends with `"Explain in plain words"`. Click it whenever a question feels unfamiliar: the agent switches into plain, everyday language with a concrete example, re-shows the original options, and switches right back to professional mode once you pick.
- **Reads your repo first** — checks your files and configs before bothering you with questions it can answer itself.
- **1–3 short questions at a time** — starts with the big choices first, never dumps a giant questionnaire.
- **Ends with a clean summary** — recaps what you're building, what you're skipping, and how edge cases work before writing code.

## How "Explain in plain words" Works

> **AI (professional mode):** "How should we handle duplicate webhook deliveries?"
> 1. **(Recommended) Idempotent deduplication by event ID** — prevents duplicate charges/records.
> 2. **Upsert / overwrite on replay** — simpler, but vulnerable to out-of-order delivery.
> 3. **Reject duplicates with 409** — shifts retry handling to the sender.
> 4. **Explain in plain words**
>
> **User selects:** `4. Explain in plain words`
>
> **AI (switches to plain mode):** "Imagine a customer's payment receipt accidentally gets sent to your store twice. Option 1 ignores the second copy so you don't double-charge. Option 2 overwrites the order each time, which can get messy if an older message arrives late. Option 3 refuses the second copy and tells the payment service 'already got it.' Which one fits best?" *(re-shows the same options — and returns to crisp professional mode once you pick!)*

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

Install the skill into Antigravity, Claude Code, Cursor, Codex, Gemini CLI, Muse, and other compatible agents with:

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
| **Muse (Global)** | `~/.config/muse/skills/grill-me/` |
| **Cursor / Codex / Muse / Cross-agent (Project)** | `<repo>/.agents/skills/grill-me/` |

## Usage

Use it whenever you have a rough idea, feature request, or refactor plan you want to think through first:

> "Use the `grill-me` skill on my plan to add webhooks to this app."

> "I want to let users sign in with API keys in addition to passwords. Grill me on the plan before we write any code."

## Customization

- Edit [skills/grill-me/SKILL.md](./skills/grill-me/SKILL.md) to add checks specific to your team (e.g., mobile offline mode, billing rules, or compliance).
- Edit [skills/grill-me/references/decision-summary.md](./skills/grill-me/references/decision-summary.md) to match your team's spec or ticket format.

## Changelog

### `v1.3.0`
- **On-demand tone switching**: Stays crisp and professional by default; switches to plain everyday language with concrete examples only when `"Explain in plain words"` is selected, re-shows the original options, and switches back to professional tone once answered.

### `v1.2.0`
- **Built-in `"Explain in plain words"` escape hatch**: Added `"Explain in plain words"` (localized to the user's language) as the final option on every multiple-choice prompt so users never have to guess when a question is unclear.

### `v1.1.0`
- **Concrete, jargon-free guidance**: Rewrote the skill and closing summary template (`decision-summary.md`) to focus on real-world impact (UX, speed, cost, risk) instead of abstract jargon.

### `v1.0.0`
- **Initial open-source release**: Published the Agent Skills-compatible `grill-me` skill (`SKILL.md`, `decision-summary.md`, English & Traditional Chinese READMEs, and MIT license).

## License

MIT — see [LICENSE](./LICENSE).
