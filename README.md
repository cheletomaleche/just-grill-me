# just-grill-me (`grill-me`)

**English** | [繁體中文](./README.zh-TW.md)

A universal open-source [Agent Skill](https://agentskills.io/) for **any question and any decision**: crisp, focused Q&A that helps you find the best answer—work, business, money, products, technology, career, family, travel, and more. Not just for engineers, and not just for coding. It stays crisp and professional by default, with a built-in **"Explain in plain words"** button on every choice so you never have to guess.

## Why?

Bad decisions rarely come from lack of ability. They come from deciding before things are clear: fuzzy goals, incomplete options, uncounted costs, and both sides quietly assuming different things. That is true for writing code—and equally true for buying a home, changing jobs, pricing a product, choosing a supplier, or planning a trip.

And when an AI *does* ask questions, it often dumps heavy jargon—**if you don't understand a question, you end up picking an option randomly, and the decision isn't really yours.**

**`grill-me`** fixes both:

- **Checks facts before asking** — looks up what files, documents, data, or reliable sources can answer, and saves its questions for what only you can decide: your goals, budget, risk tolerance, and values. It never asks you to guess a fact, and never decides your values for you.
- **Crisp & professional by default** — moves fast without over-explaining concepts you already know.
- **Built-in "Explain in plain words" button** — every choice box ends with `"Explain in plain words"`. Click it whenever a question feels unfamiliar: the agent switches into plain, everyday language with a concrete example, re-shows the original options, and switches right back to professional mode once you pick.
- **1–3 short questions at a time** — starts with the big choices first, never dumps a giant questionnaire. Every question comes with a recommended option and the reason behind it—including what that recommendation optimizes for, so you can push back precisely.
- **Turns fuzzy words into concrete numbers** — "worth it", "too expensive", "safe", "good for me" are not answers. It asks: how much, what's the worst case, and how hard is it to undo?
- **Ends with a clean summary** — what you decided, what you're skipping, why, how edge cases work, and the next step. Nothing gets bought, sent, booked, built, or coded until you confirm.

## How "Explain in plain words" Works

> **AI (professional mode):** "Should we order this inventory all at once, or in two batches?"
> 1. **(Recommended) Two batches, 60% first** — keeps room to adjust; limited loss if it doesn't sell.
> 2. **All at once** — lowest unit price, but you carry all the inventory risk.
> 3. **Wait until before peak season** — preserves cash, but may miss the delivery window.
> 4. **Explain in plain words**
>
> **User selects:** `4. Explain in plain words`
>
> **AI (switches to plain mode):** "Imagine booking tables for a banquet before you know how many guests are coming. Option 1 reserves 60% of the tables first—you can add more later and lose little if people don't show. Option 2 books everything at the best price, but you pay in full even if nobody comes. Option 3 waits until the guest count is sure, but the good venue may be gone. Which one fits best?" *(re-shows the same options — and returns to crisp professional mode once you pick!)*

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

Tip: adding `-y` installs into every detected agent directory; use `-a <agent>` to scope it to one agent.

### Option 2: Manual Installation

Copy `skills/grill-me/` into your agent's skills directory:

| Agent / Scope | Destination Path |
| :--- | :--- |
| **Antigravity (Project)** | `<repo>/.agents/skills/grill-me/` |
| **Antigravity (Global)** | `~/.gemini/config/skills/grill-me/` |
| **Claude Code (Project)** | `<repo>/.claude/skills/grill-me/` |
| **Claude Code (Global)** | `~/.claude/skills/grill-me/` |
| **Muse** | `~/workspace/custom-skills/grill_me/` |
| **Cursor / Codex / Cross-agent (Project)** | `<repo>/.agents/skills/grill-me/` |

## Usage

Use it for anything you want to think through before deciding (the agent interviews in your language):

> "Use the `grill-me` skill on this: should I change jobs?"

> "I want to open a small shop. Grill me on what I haven't thought of yet."

> "Is this car worth buying? Ask me one question at a time with `grill-me`—I'll click 'Explain in plain words' when I need it."

> "I want to add subscriptions to my product. Grill me on pricing and risk before we build anything."

## Customization

- Edit [skills/grill-me/SKILL.md](./skills/grill-me/SKILL.md) to add checks you care about (e.g., budget caps, family input, regulations, health limits).
- Edit [skills/grill-me/references/decision-summary.md](./skills/grill-me/references/decision-summary.md) to match your preferred summary format.

## Changelog

### `v2.0.0`
- **Universal by design**: No longer aimed only at engineers or coding. Any question or decision—work, business, money, products, technology, career, family, travel—uses the same method to find the best answer: check facts first, ask only what the user must decide, turn fuzzy words into concrete numbers, weigh reversibility and regret, and confirm a plain-language summary before acting. Examples and the summary template are now domain-neutral.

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
