# Obsidian 看板範本：一個資料夾，管好一件長期的事

用 Obsidian 內建的 **Bases 看板**，搭配一份給 AI agent（Claude Code、Codex）讀的工作手冊，把「長期要推進的事」整理成：

- **看板**：一張卡＝一件做得完的事，拖到哪一欄，狀態就跟著改
- **長期分類**：系列、方向、客戶、課程……這些不上看板，放在旁邊當脈絡
- **資料庫**：做完的成果、聯絡人、公司、書單……一則一筆記，用總表看
- **AI 工作手冊**：`AGENTS.md` 寫好規則，AI 開工就會照著盤點、拆任務、做週整理

不需要安裝任何社群外掛。

## 畫面預覽

以下截圖來自 `00_通用空白版`，其他版本的結構相同，只是資料夾和欄位名稱不同。

**看板**：每一欄是一個狀態，卡片上顯示類型、所屬專案、截止日。點專案名稱會跳到那個專案的筆記。

![看板](images/kanban.png)

**資料夾**：打開 vault 就是這個樣子。`看板`、`清單總表` 是 Bases 檔，點開就是看板和表格。

![資料夾結構](images/folders.png)

**長期專案**：不上看板，用來記目標、進度和相關資料。底下的「反向連結」會列出屬於這個專案的所有卡片。

![專案筆記](images/project-note.png)

**週整理**：每週花 15 分鐘回顧，也可以交給 AI 的 `board-keeper` 幫你擬好。

![週整理](images/weekly-review.png)

**使用說明**：每個版本都附一份，第一次設定照著做就好。

![使用說明](images/guide.png)

## 選一個最接近你用途的版本

不同用途，資料夾名稱和看板的欄位都不一樣。每個資料夾都是一個**獨立的 vault**，挑一個複製出去就能用。

| 資料夾 | 適合誰 | 看板卡片 | 長期分類 | 資料庫 | 看板的欄 |
|---|---|---|---|---|---|
| [00_通用空白版](00_通用空白版/) | 還沒決定用途、想自己改 | 卡片 | 專案 | 清單 | 待辦池 → 本週要做 → 進行中 → 等待中 → 完成 |
| [01_內容創作](01_內容創作/) | 部落格、Podcast、電子報、自媒體 | 卡片 | 系列 | 文章、Podcast | 靈感池 → 本月要做 → 製作中 → 已排程 → 已發布 |
| [02_求職轉職](02_求職轉職/) | 找工作、準備轉職 | 應徵 | 方向 | 公司、人脈 | 想投 → 準備中 → 已投遞 → 面試中 → 等結果 → 已結束 |
| [03_自由接案](03_自由接案/) | 接案工作者 | 案子 | 客戶 | 收款 | 洽談中 → 已報價 → 進行中 → 交付驗收 → 待收款 → 已結案 |
| [04_學習進修](04_學習進修/) | 學生、自學、考證照 | 任務 | 課程 | 書單 | 待辦 → 本週要做 → 進行中 → 待複習 → 完成 |
| [05_活動籌備](05_活動籌備/) | 辦工作坊、講座、讀書會 | 活動 | 活動系列 | 講者、場地 | 構想 → 確定舉辦 → 籌備中 → 報名中 → 已結束 |
| [06_個人目標](06_個人目標/) | 生活與個人目標 | 行動 | 目標 | 習慣 | 想做 → 這個月 → 進行中 → 完成 → 放下 |
| [07_軟體開發](07_軟體開發/) | Side project、個人產品、小團隊開發 | 任務 | 里程碑 | 決策紀錄、除錯筆記 | 待辦池 → 本週要做 → 開發中 → 審查中 → 完成 |

沒有剛好適合的？從 `00_通用空白版` 開始，照 [自訂你的架構.md](自訂你的架構.md) 改名就好。

## 開始使用

1. 下載這個 repo（綠色 **Code** 按鈕 → Download ZIP），或 `git clone`
2. 把你選的資料夾（例如 `02_求職轉職`）複製到你想放的位置，可以改名
3. Obsidian 更新到 **1.14 以上** →「開啟資料夾作為儲存庫（vault）」→ 選那個資料夾
4. 打開資料夾裡的 `○○看板.base`，就會看到看板和範例卡
5. 讀資料夾裡的 `使用說明.md`；看懂後，搜尋「範例－」把範例檔刪掉

## 每個版本裡有什麼

```
02_求職轉職/
├── 求職看板.base          ← 看板（只顯示「應徵」資料夾裡的卡）
├── 公司總表.base、人脈總表.base   ← 資料庫的表格檢視
├── 應徵/                  ← 看板上的卡
├── 方向/                  ← 長期分類，不上看板
├── 資料庫/公司、資料庫/人脈
├── 範本/                  ← 新增卡片時「插入模板」用
├── 履歷/                  ← 素材
├── 週整理/  封存/
├── 使用說明.md            ← 給人看的
├── AGENTS.md              ← 給 AI 看的工作手冊（規則只寫這裡）
├── CLAUDE.md              ← 讓 Claude Code 讀到 AGENTS.md
├── 工作紀錄.md、常用資料.md
├── .claude/agents/        ← Claude Code 小幫手：board-keeper + 一個規劃角色
├── .codex/agents/         ← 同樣兩個小幫手的 Codex 版
└── .obsidian/             ← 已啟用 Bases、模板，附便利貼風格 CSS
```

## 搭配 AI agent（選用）

不用 AI 也能用，看板本身就是完整的系統。如果你用 Claude Code 或 Codex：

1. 在 vault 資料夾開啟它
2. 說「開工」：AI 會讀 `工作紀錄.md`、掃看板，告訴你現況
3. 說「週整理」：`board-keeper` 會列出卡住的、快到期的、建議下週做的 3 件事
4. 規則想改就改 `AGENTS.md`（例如哪些事一定要你同意才能做）

## 外觀

`.obsidian/snippets/` 附了便利貼風格的 CSS（預設開啟淺色版），在「設定 → 外觀 → CSS 片段」可以關掉或換成深色版。不喜歡的話全部關掉，看板照樣能用。

## 授權

[MIT](LICENSE)：可以自由使用、修改、再分享，商用也可以。

---

## English summary

Ready-to-use **Obsidian Bases kanban** vault templates (Traditional Chinese), one standalone vault per use case: generic, content creation, job search, freelancing, studying, event planning, personal goals, and software development. Each vault has a kanban `.base`, table bases for its "database" folders, card templates, examples (files prefixed `範例－`), an `AGENTS.md` handbook for AI agents (Claude Code / Codex) with two sub-agents, and optional sticky-note CSS snippets. Requires Obsidian 1.14+ with the core Bases plugin; no community plugins.
