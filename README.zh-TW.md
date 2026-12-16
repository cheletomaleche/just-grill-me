# just-grill-me (`grill-me`)

[English](./README.md) | **繁體中文**

一個開源的 [Agent Skill](https://agentskills.io/)：在 AI 寫下任何一行程式碼前，用精準的一問一答幫你把計畫問清楚——平時維持專業俐落，**每個選項框都內建「白話解說」按鈕**，聽不懂就切換白話講到你懂再選，選完再回到專業節奏，完全不用亂猜。

## 為什麼需要這個 Skill？

AI 寫錯程式，多半不是寫扣能力不夠，而是動手前就沒講清楚：需求模糊、少想了例外狀況、或雙方各自腦補。

但反過來，如果 AI 提問時滿嘴專有名詞，更慘——**只要有一題聽不懂，人就會隨便亂選，最後做出完全不是你要的東西。**

**`grill-me`** 就是為了把這件事做好：

- **平時專業俐落** — 懂的地方快速推進，不會每題都囉嗦解釋你本來就知道的概念。
- **每個選項框內建「白話解說」按鈕** — 只要有一題看不懂，點最後一項「白話解說」，AI 會立刻切換說話方式，用生活比喻與實際例子講清楚後，**再重新出示原本的選項**；等你選完，再切回專業模式繼續下一題。
- **先看程式碼再發問** — 能從專案檔案查出來的事自己先看，不浪費你的時間。
- **一次只問 1–3 個短問題** — 先敲定影響最大的大方向，絕不一次丟十幾題轟炸你。
- **收尾給你一份白話總結** — 條列要做什麼、先不做什麼、講好的做法與例外處理，你點頭後才動手寫程式。

## 「白話解說」實際互動範例

> **AI（專業模式）**：「Webhook 接收端遇到重複送達的事件時，要採用哪種策略？」
> 1. **（推薦）以 Event ID 做冪等去重** — 避免重複扣款或重複建立紀錄。
> 2. **重送時直接 Upsert 覆蓋** — 實作較簡單，但亂序送達時有資料蓋舊的風險。
> 3. **回傳 409 拒收重複事件** — 把重試與去重責任交回給發送端。
> 4. **白話解說**
>
> **使用者點選**：`4. 白話解說`
>
> **AI（切換白話模式）**：「想像刷卡機不小心把同一張付款收據寄來你的店兩次：選 1 就是看到重複收據直接忽略，最保險不會重複扣款；選 2 是每次都覆蓋舊紀錄，但如果較早的訊息比較晚才送到，可能會把最新狀態蓋掉；選 3 是直接回對方『我收過了不要再寄』。了解差別後，你會想選哪一個？」*（接著重新出示原本的選項，選完後再自然轉回專業模式繼續下一題！）*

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

透過以下指令即可一鍵安裝到 Antigravity、Claude Code、Cursor、Codex、Gemini CLI、Muse 等支援 Agent Skills 的工具：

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
| **Muse（全域）** | `~/.config/muse/skills/grill-me/` |
| **Cursor / Codex / Muse / 跨 Agent（專案層級）** | `<repo>/.agents/skills/grill-me/` |

## 使用方式

當你有一個初步想法、新功能或重構計畫，想先釐清再寫程式時，直接呼叫（Agent 會自動用你的語言對話）：

> 「請用 `grill-me` skill，先幫我把加上 Webhook 功能的想法問清楚再寫程式。」

> 「我想讓使用者除了密碼登入外也能用 API Key，先用 `grill-me` 幫我把沒想到的地方問出來。」

## 客製化調整

- 修改 [skills/grill-me/SKILL.md](./skills/grill-me/SKILL.md) 可加入你團隊特別在意的檢查項目（例如離線使用、金流規則或權限控管）。
- 修改 [skills/grill-me/references/decision-summary.md](./skills/grill-me/references/decision-summary.md) 可把最後總結調整成團隊習慣的規格書或工單格式。

## 更新紀錄（Changelog）

### `v1.3.0`
- **依需求切換語氣（專業 ↔ 白話）**：平時維持專業俐落的提問節奏；點選「白話解說」時立刻切換成生活比喻與具體例子講解，重新出示原本選項，待使用者選完後再自然轉回專業模式繼續下一題。

### `v1.2.0`
- **內建「白話解說」逃生選項**：所有選項框與編號選擇題最後固定加上「白話解說」（英文為 `Explain in plain words`），讓聽不懂的人不用被迫亂猜，點選後先聽懂再重選同一題。

### `v1.1.0`
- **全面白話與具體情境化**：改寫過於生硬的術語規則，改用實際影響（使用者體驗、速度、成本、風險）呈現選項差異，並同步精簡結尾的決策總結範本（`decision-summary.md`）。

### `v1.0.0`
- **初始開源版本**：發布符合 Agent Skills 規範的 `grill-me` Skill（包含 `SKILL.md`、`decision-summary.md`、雙語 README 與 MIT 授權）。

## 授權條款

採用 MIT 授權 — 詳見 [LICENSE](./LICENSE)。
