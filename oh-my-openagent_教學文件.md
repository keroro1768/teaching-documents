# oh-my-openagent（omo）教學文件

> 官網：https://github.com/code-yeongyu/oh-my-openagent  
> Stars：52.5k | Forks：4.2k  
> 安裝命令：將 prompt 丢給任何 LLM Agent 即可自動完成

---

## 前言

作者燒了 $24,000 API Token 實測所有程式碼 Agent，最終結論：**OpenCode 才是本體**。而 oh-my-openagent 就是 OpenCode 的「開箱即用配置層」——把別人踩過的坑、做過的優化全部硬編碼進來，讓你 `ultrawork` 就能啟動完整的 AI 開發團隊。

> *如果把 OpenCode 比喻為底層的 Debian/Arch，那麼 OmO 就是開箱即用的 Ubuntu/Omarchy。*

---

## 核心定位

將單一 LLM 從「單兵作戰工具」升級為一支「永不放棄的 AI 開發團隊」。

---

## 安裝方式

### 人類安裝法

將以下 prompt 丢給任何 LLM Agent（Claude Code、AmpCode、Cursor 等）：

```
Install and configure oh-my-opencode by following the instructions here:
https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/refs/heads/dev/docs/guide/installation.md
```

### LLM Agent 安裝法

```bash
curl -s https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/refs/heads/dev/docs/guide/installation.md
```

---

## 核心指令：`ultrawork`

輸入 `ultrawork`（或簡寫 `ulw`）即可啟動所有進階功能，直到任務完成為止。

### 最低配備（作者個人推薦）

| 服務 | 費用 |
|------|------|
| ChatGPT 訂閱 | $20/月 |
| Kimi Code 訂閱 | $0.99/月 |
| GLM Coding 方案 | $10/月 |

---

## 自律軍團（Discipline Agents）

| Agent | 模型 | 角色 |
|-------|------|------|
| **Sisyphus** | claude-opus-4-7 / kimi-k2.5 / glm-5 | 主指揮官，負責規劃、分配任務、永不放棄直到完成 |
| **Hephaestus** | gpt-5.4 | 自主深度工作者，給目標不給步驟，自動探索程式碼庫並執行到底 |
| **Prometheus** | claude-opus-4-7 / kimi-k2.5 / glm-5 | 戰略規劃師，採訪模式——先提問確認範圍，再輸出詳細執行計畫 |
| **Oracle** | — | 架構設計專家 |
| **Librarian** | — | 研究官方文件與 GitHub 開源範例 |
| **Explore** | — | 程式碼庫探索 |

### 調度邏輯

Sisyphus 分配任務時只說「類別」，系統自動映射到最適合的模型：

| 類別 | 用途 |
|------|------|
| `visual-engineering` | 前端、UI/UX |
| `deep` | 深度自主調研與執行 |
| `quick` | 單一檔案修改、修錯字 |
| `ultrabrain` | 複雜邏輯、架構決策 |

---

## 核心功能一覽

| 功能 | 說明 |
|------|------|
| **IntentGate** | 行動前先分析用戶真實意圖，告別被字面意思誤導 |
| **Hash-Anchored Edit Tool** | 每次修改透過 `LINE#ID` 內容哈希驗證，錯誤修改率從 6.7% 降至 68.3% |
| **LSP + AST-Grep** | 工作區重命名、建構前診斷、AST 感知重寫 |
| **Background Agents** | 同時發射 5+ 專家並行工作 |
| **內建 MCP** | Exa（網路搜尋）、Context7（官方文檔）、Grep.app（GitHub 搜尋） |
| **Ralph Loop / `/ulw-loop`** | 自我引用閉環，100% 完成前絕不停止 |
| **Todo Enforcer** | Agent 想摸魚時直接揪回來，任務必須完成 |
| **Comment Checker** | 剔除 AI 味的註釋，程式碼如資深工程師所寫 |
| **Tmux 整合** | 完整互動式終端機、REPL、Debugger、TUI 工具 |
| **Claude Code 兼容** | 所有 Hook、命令、Skill、MCP、插件完全相容 |
| **Skill-Embedded MCPs** | 每個 Skill 自帶所需 MCP 伺服器，不撐爆 Context |
| **Prometheus Planner** | `/start-work` 召喚採訪模式，動手前先做策略規劃 |
| **`/init-deep`** | 自動生成樹狀 `AGENTS.md` 檔案，省 Token 並提升 Agent 理解力 |

---

## Hashline 技術（編輯工具）

傳統 Agent 失敗的原因，90% 是編輯工具太爛，而非模型太笨。

oh-my-openagent 為每一行程式碼附加內容哈希：

```
11#VK| function hello() {
22#XJ|   return "world";
33#MB| }
```

Agent 發起修改時須透過這些標籤引用目標行。期間若有變化，哈希驗證失敗則直接駁回，徹底解決改錯行的問題。

---

## `/init-deep` 深度上下文初始化

執行一次 `/init-deep`，自動生成樹狀 `AGENTS.md`：

```
project/
├── AGENTS.md              ← 全域架構與約定
├── src/
│   ├── AGENTS.md          ← src 級規範
│   └── components/
│       └── AGENTS.md      ← 組件級詳細說明
```

Agent 自動順藤摸瓜載入對應 Context，無需手動餵資料。

---

## Skills 系統

內建 Skills（非無腦 Prompt 模板，而是包含）：
- 領域專屬系統指令
- 按需加載的獨立 MCP 伺服器
- 對 Agent 能力邊界的強制約束

預設內建：
- `playwright` — 穩健的瀏覽器自動化
- `git-master` — 全自動原子提交與 rebase
- `frontend-ui-ux` — 設計感十足的 UI 實作

---

## 實際成效

| 案例 | 成果 |
|------|------|
| 量化研究人員 | 1 小時完成原本需要 7 天的任務 |
| 開發者 Jacob Ferrari | 一天內清除 8,000 個 eslint 警告 |
| 開發者 James Hargis | 一個晚上將 45k 行 Tauri 桌面應用轉為 SaaS 網頁應用 |
| 開發者 Arthur Guiot | 取消 Cursor 訂閱 |

---

## 多模型協作哲學

> *「Claude 做編排，GPT 做推理，Kimi 提速度，Gemini 處理視覺。模型每個月都在變便宜，沒有一個提供商能壟斷。我們在為那個開放的市場而構建。」*

不綁定單一模型，各模型各司其職、並行運作。

---

## 已知限制

1. **高度依賴 OpenCode 底層**：OpenCode 若停滯，oh-my-openagent 價值大減
2. **安全疑慮**：賦予 AI 高系統操作權限（讀寫檔案、執行指令），錯誤指令可能導致災難
3. ** Anthropic 第三方 OAuth 限制**：與 Claude Code 整合存在服務條款灰色地帶

---

## 總結

開發者角色從「程式碼撰寫者」→ **「AI 團隊管理者」**。

oh-my-openagent 把 OpenCode 從一個強大但設定複雜的底層框架，變成一個開箱即用的 AI 開發團隊系統。**`ultrawork` 一鍵啟動，直到任務完成為止。**

---

*資料來源：[GitHub README](https://github.com/code-yeongyu/oh-my-openagent) + [YouTube 影片字幕](https://youtu.be/Z4EXc5T1bBM)，由 HermeScript 整理。*
