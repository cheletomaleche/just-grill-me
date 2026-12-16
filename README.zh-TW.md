# grill-me

[English](./README.md) | **繁體中文**

一個開源的 [Agent Skill](https://agentskills.io/)，讓你的 AI 編碼代理化身為嚴謹的資深架構面試官——在寫下任何一行程式碼之前，透過聚焦且有系統的決策樹追問，反覆壓力測試你的計畫、規格或系統架構，直到雙方達成完全共識。

## 為什麼需要這個 Skill？

大多數 AI 寫錯程式碼的問題，早在開始實作之前就埋下了：需求含糊、漏掉邊界條件、以及未明講的隱含假設。**`grill-me`** 反轉了這個流程，讓 Agent 先問清楚再動手：

- **先讀程式碼再發問** — 凡是能從專案檔案、設定或 Git 歷史確認的事實，由 Agent 自行查證，不浪費你的時間。
- **由上游到下游拆解決策樹** — 先鎖定會影響整體方向的核心決策，避免過早陷入細節。
- **每輪聚焦 1–3 個關鍵問題** — 絕不一次丟出十幾題的長篇問卷，保持討論節奏俐落。
- **每題必附推薦方案** — 主動提供具體的推薦選項與理由，讓你快速點頭確認或精準反駁。
- **以「設計共識摘要」收尾** — 訪談結束後整理目標、非目標、關鍵決策、邊界狀況與驗證方式，等你拍板後才進入規劃或開發。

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

當你有一個初步想法、RFC、重構計畫或功能規格想先壓力測試時，直接呼叫此 Skill（Agent 會自動依你的語言進行訪談）：

> 「請用 `grill-me` skill 針對我幫這個服務加上多租戶 Webhook 的計畫進行拷問。」

> 「我想重構目前的驗證 Middleware，讓它同時支援 API Key 與 JWT。在開始寫程式前，先用 `grill-me` 幫我把設計漏洞問出來。」

### 實際運作流程

1. Agent 先閱讀程式碼庫中相關的檔案與文件，掌握現況。
2. 簡短重述目前明確的目標，並針對最關鍵的未決策分支提出 1–3 個聚焦問題，每題皆附上 **推薦選項（Recommended）**。
3. 你只需回覆選擇或補充條件（例如：「採用推薦方案，但重試改用指數退避」），Agent 會持續沿著決策樹往下追問，直到沒有阻塞性的模糊空間。
4. 最後產出結構化的 **設計共識摘要（Design Consensus Summary）**，等你確認後再往下進行計畫拆解或實作。

## 客製化調整

- 修改 [skills/grill-me/SKILL.md](./skills/grill-me/SKILL.md) 可依團隊需求調整訪談檢查維度（例如加上法規合規、離線同步或雲端成本評估）。
- 修改 [skills/grill-me/references/decision-summary.md](./skills/grill-me/references/decision-summary.md) 可讓最終產出的摘要貼合團隊的 RFC、ADR 或工單格式。

## 授權條款

採用 MIT 授權 — 詳見 [LICENSE](./LICENSE)。
