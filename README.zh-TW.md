# just-grill-me (`grill-me`)

[English](./README.md) | **繁體中文**

一個開源的 [Agent Skill](https://agentskills.io/)：在 AI 寫下任何一行程式碼之前，先用**白話、一問一答**把你的想法問清楚——不用猜、不掉書袋，讓雙方真的對齊意思。

## 為什麼需要這個 Skill？

AI 寫錯程式，多半不是寫扣能力不夠，而是動手前就沒講清楚：需求模糊、少想了例外狀況、或雙方各自腦補。

但反過來，如果 AI 提問時滿嘴專有名詞，更慘——**只要有一題聽不懂，人就會隨便亂選，最後做出完全不是你要的東西。**

**`grill-me`** 就是為了把這件事做好：

- **講白話、舉具體情境** — 問「如果使用者手滑連點兩次送出怎麼辦？」，而不是問「請問你的冪等性策略為何？」。
- **先看程式碼再發問** — 能從專案檔案查出來的事自己先看，不浪費你的時間。
- **一次只問 1–3 個短問題** — 先敲定影響最大的大方向，絕不一次丟十幾題轟炸你。
- **每個選項框都內建「白話解說」按鈕** — 每次出題除了提供推薦選項，最後一定多放一個「白話解說」。只要有一點看不懂就直接點它，AI 會改用生活例子重新講一遍，再讓你安心重選，再也不用被迫亂猜。
- **收尾給你一份白話總結** — 條列要做什麼、先不做什麼、講好的做法與例外處理，你點頭後才動手寫程式。

## 實際差別長這樣

> ❌ **愛掉書袋的問法**：「請問 Webhook 接收端的冪等性與重試機制要怎麼設計？」
>
> ✅ **`grill-me` 的問法**：「如果同一筆付款通知不小心寄來兩次，系統應該怎麼處理？
> 1. **（推薦）直接忽略第二次** — 避免重複扣款或產生重複訂單。
> 2. **再處理一次並覆蓋** — 實作較簡單，但如果通知順序亂掉會有風險。
> 3. **直接回傳錯誤拒收** — 讓發送方自己發現並處理重複通知。
> 4. **白話解說** — 先用生活例子講清楚這題跟三個選項的差別，再讓我選。」

## 專案結構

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

## 安裝方式

### 方式一：透過 `skills` CLI 安裝（推薦）

透過以下指令即可一鍵安裝到 Antigravity、Claude Code、Cursor、Codex、Gemini CLI 等支援 Agent Skills 的工具：

```bash
npx skills add cheletomaleche/just-grill-me
```

### 方式二：手動安裝

將 `skills/grill-me/` 資料夾複製到對應 Agent 的 skills 目錄中：

| Agent / 作用範圍 | 目標路徑 |
| :--- | :--- |
| **Antigravity（專案層級）** | `<repo>/.agents/skills/grill-me/` |
| **Antigravity（全域）** | `~/.gemini/config/skills/grill-me/` |
| **Claude Code（專案層級）** | `<repo>/.claude/skills/grill-me/` |
| **Claude Code（全域）** | `~/.claude/skills/grill-me/` |
| **Cursor / Codex / 跨 Agent 共用** | `<repo>/.agents/skills/grill-me/` |

## 使用方式

當你有一個初步想法、新功能或重構計畫，想先釐清再寫程式時，直接呼叫（Agent 會自動用你的語言對話）：

> 「請用 `grill-me` skill，先幫我把加上 Webhook 功能的想法問清楚再寫程式。」

> 「我想讓使用者除了密碼登入外也能用 API Key，先用 `grill-me` 幫我把沒想到的地方問出來。」

## 客製化調整

- 修改 [skills/grill-me/SKILL.md](./skills/grill-me/SKILL.md) 可加入你團隊特別在意的檢查項目（例如離線使用、金流規則或權限控管）。
- 修改 [skills/grill-me/references/decision-summary.md](./skills/grill-me/references/decision-summary.md) 可把最後總結調整成團隊習慣的規格書或工單格式。

## 授權條款

採用 MIT 授權 — 詳見 [LICENSE](./LICENSE)。
