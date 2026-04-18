# oh-my-openagent 完整安裝與使用教學

> 官方 Repo：https://github.com/code-yeongyu/oh-my-openagent  
> Stars：52.5k | 安裝方式：把 prompt 丢給 LLM Agent 即可自動完成

---

## 前言

oh-my-openagent 將 OpenCode 從「單一 AI 模型」升級為「一支能並行工作、紀律嚴明、直到任務完成才罷休的 AI 開發團隊」。**不需要逐一設定各種模型參數，安裝完畢後輸入 `ultrawork` 就能開始。**

---

## 快速總覽

| 項目 | 內容 |
|------|------|
| 定位 | 多模型協作排程框架（OpenCode 插件） |
| 核心指令 | `ultrawork`（或 `ulw`）|
| 主要 Agent | Sisyphus（主指揮）、Hephaestus（深度執行）、Prometheus（策略規劃）|
| 最低需求 | 一個 LLM 訂閱（建議 Claude Pro） |
| 支援平台 | macOS（ARM64/x64）、Linux（x64/ARM64/Alpine）、Windows（x64）|

---

## Step 1：確認環境

### 需求

1. **已安裝 OpenCode**  
   確認終端機可以執行 `opencode`：

   ```bash
   opencode --version
   # 需高於 1.0.150
   ```

   若未安裝，請先參考 [OpenCode 安裝指南](https://opencode.ai/docs)。

2. **選擇你的訂閱方案**

   | 方案 | 說明 |
   |------|------|
   | Claude Pro/Max | 建議首選，Sisyphus 效果最佳 |
   | ChatGPT Plus | GPT-5.4 支援 Hephaestus、Oracle |
   | Kimi Code | 月費 $0.99，便宜好用的 Claude-like 模型 |
   | GLM Coding Plan | 月費 $10，提供 GLM-5 |
   | OpenCode Zen | 包含 claude-opus-4-7、gpt-5.4 等模型 |
   | GitHub Copilot | 備援用戶 |

   > **Sisyphus 強烈建議使用 Opus 4.7。** 若完全沒有付費訂閱，仍可安裝但功能會大幅降級。

---

## Step 2：自動化安裝（推薦）

### 推薦：把 prompt 丢給 LLM Agent

把以下內容複製貼上到任何 LLM Agent 對話框（Claude Code、AmpCode、Cursor 等）：

```
Install and configure oh-my-openagent by following the instructions here:
https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/refs/heads/dev/docs/guide/installation.md
```

Agent 會自動完成以下所有步驟。

---

### 替代方案：手動安裝

若無法使用自動化，需手動執行以下流程。

#### Step 2-1：安裝插件

```bash
bunx oh-my-opencode install
```

> 不需要預裝 Bun——CLI 會自帶 standalone binary。

#### Step 2-2：根據你的訂閱組合，選擇對應指令

**有所有訂閱（Claude Max + ChatGPT + Gemini）：**
```bash
bunx oh-my-opencode install --no-tui --claude=max20 --openai=yes --gemini=yes --copilot=no
```

**只有 Claude：**
```bash
bunx oh-my-opencode install --no-tui --claude=yes --gemini=no --copilot=no
```

**Claude + OpenAI：**
```bash
bunx oh-my-opencode install --no-tui --claude=yes --openai=yes --gemini=no --copilot=no
```

**只有 GitHub Copilot：**
```bash
bunx oh-my-opencode install --no-tui --claude=no --gemini=no --copilot=yes
```

**完全沒有訂閱：**
```bash
bunx oh-my-opencode install --no-tui --claude=no --gemini=no --copilot=no
```

---

## Step 3：設定訂閱驗證

安裝程式會指引你完成各 Provider 的驗證流程。

### Anthropic（Claude）

```bash
opencode auth login
# 選擇 Provider: Anthropic
# 登入方式: Claude Pro/Max → 跟著 OAuth 流程走
```

### Google Gemini（透過 Antigravity OAuth）

1. 在 `opencode.json` 的 plugin 陣列加入：
   ```json
   "plugin": ["oh-my-openagent", "opencode-antigravity-auth@latest"]
   ```

2. 執行驗證：
   ```bash
   opencode auth login
   # 選擇 Provider: Google → OAuth with Google (Antigravity)
   ```

### OpenAI / ChatGPT

```bash
opencode auth login
# 選擇 Provider: OpenAI → 完成 OAuth 流程
```

---

## Step 4：驗證安裝成功

```bash
# 檢查版本
opencode --version  # 需高於 1.0.150

# 檢查插件是否正確註冊
cat ~/.config/opencode/opencode.json
# 確認 plugin 陣列中有 "oh-my-openagent"（或舊名 "oh-my-opencode"）

# 執行完整診斷
bunx oh-my-opencode doctor
```

---

## Step 5：基礎使用方式

### 方式一：`ultrawork`（懶人模式）

輸入 `ultrawork`（或簡寫 `ulw`），Agent 會自動完成以下所有步驟：

1. 分析你的程式碼庫
2. 研究相關模式與技術
3. 實作功能
4. 執行診斷驗證
5. **直到任務完成才停止**

```
$ opencode
> ultrawork 把登入頁面改成深色主題
```

### 方式二：Prometheus 規劃模式（精準控制）

1. 輸入 `opencode` 啟動
2. 按下 **Tab** 進入 Prometheus 模式
3. Prometheus 會像真正的工程師一樣**採訪你**：提問、確認需求、找出模糊地帶
4. 產出詳細執行計畫後，輸入 `/start-work` 交給 Atlas 執行

```
$ opencode
[Tab] 鍵 → 進入 Prometheus 採訪模式
/stop-work → 執行 Prometheus 產出的計畫
```

### 方式三：直接指定 Agent

| 指令 | Agent | 用途 |
|------|-------|------|
| `@oracle` | Oracle | 架構諮詢、複雜 Debug |
| `@plan` | Prometheus | 策略規劃 |
| `/init-deep` | — | 自動生成 `AGENTS.md` 層級文件 |

---

## Step 6：三大核心 Agent 詳解

### Sisyphus（主指揮官）

- **模型**：Claude Opus 4.7（首選）、Kimi K2.5、GLM-5
- **職責**：規劃、分配任務、驅動並行執行，**永不放棄直到完成**
- **使用時機**：`ultrawork` 預設呼叫

### Hephaestus（深度執行者）

- **模型**：GPT-5.4（專屬，無降級選項）
- **職責**：給目標不給步驟，自主探索程式碼庫並從頭到尾執行
- **使用時機**：需要深度架構推理、跨多檔案複雜 Debug、跨領域知識整合
- **特殊之處**：Anthropic 當初曾封鎖 OpenCode——這名稱是故意的諷刺

### Prometheus（戰略規劃師）

- **模型**：Claude Opus 4.7 或 GPT-5.4（自動切換 Prompt）
- **職責**：**採訪模式**——在動一行程式碼之前，先提問確認範圍，產出詳細執行計畫
- **使用時機**：多日專案、重大變更、複雜重構

### 其他輔助 Agent

| Agent | 模型 | 用途 |
|-------|------|------|
| Atlas | Claude Sonnet 4.6 | 執行 Prometheus 計畫、分發任務 |
| Oracle | GPT-5.4 | 架構設計、複雜 Debug 諮詢 |
| Explore | Grok Code Fast 1 / MiniMax M2.7 | 高速程式碼庫搜尋 |
| Librarian | MiniMax M2.7 | 官方文件與 GitHub 範例搜尋 |
| Metis | Claude Opus 4.7 | 審查 Prometheus 計畫的漏洞 |
| Momus | GPT-5.4 | 嚴格審查，驗證計畫清晰度與完整性 |

---

## Step 7：類別導向的模型調度

Sisyphus 分配任務時只說「類別」，系統自動選最適合的模型：

| 類別 | 自動選用模型 | 適用場景 |
|------|-------------|---------|
| `visual-engineering` | Gemini 3.1 Pro | 前端、UI/UX |
| `deep` | GPT-5.4 | 深度自主調研與執行 |
| `ultrabrain` | GPT-5.4 xhigh | 複雜邏輯、架構決策 |
| `quick` | GPT-5.4 Mini | 單檔案修改、修錯字 |
| `artistry` | Gemini 3.1 Pro | 創意與設計 |
| `unspecified-high` | Claude Opus 4.7 | 高難度通用任務 |
| `unspecified-low` | GPT-5.4 Mini | 簡單通用任務 |

**你不需要手動選模型。** 只需要描述任務類型，系統自動調度。

---

## Step 8：內建好用工具

| 工具 | 功能 |
|------|------|
| **IntentGate** | 行動前先分析真實意圖，減少誤解 |
| **Hashline 編輯** | `LINE#ID` 哈希驗證，修改成功率從 6.7% 提升至 68.3% |
| **LSP + AST-Grep** | 工作區重命名、跨檔案診斷、AST 感知重寫 |
| **內建 MCP** | Exa（網搜）、Context7（官方文檔）、Grep.app（GitHub 搜）|
| **Ralph Loop** | `/ulw-loop` 自我引用，直到 100% 完成才停止 |
| **Comment Checker** | 剔除 AI 味的註釋 |
| **Tmux 整合** | 完整互動式終端、REPL、Debugger 支援 |
| **`/init-deep`** | 自動生成 `AGENTS.md` 層級文件，省 Token |

---

## 常用指令速查

| 指令 | 說明 |
|------|------|
| `ultrawork` 或 `ulw` | 懶人模式，全自動直到完成 |
| `ulw-loop` 或 `/ulw-loop` | Ralph Loop，100% 完成前不放棄 |
| `/init-deep` | 生成 `AGENTS.md` 層級結構 |
| `/start-work` | 執行 Prometheus 產出的計畫 |
| `Tab` 鍵 | 進入 Prometheus 採訪模式 |
| `@oracle` | 呼叫架構/除錯顧問 |

---

## 進階設定：自訂模型配置

若需覆寫預設模型，可在 `opencode.json` 的 plugin 設定區塊加入：

```jsonc
{
  "agents": {
    "sisyphus": { "model": "kimi-for-coding/k2p5" },
    "oracle": { "model": "openai/gpt-5.4", "variant": "high" }
  },
  "categories": {
    "visual-engineering": { "model": "google/gemini-3.1-pro" },
    "ultrabrain": { "model": "openai/gpt-5.4", "variant": "xhigh" }
  }
}
```

> **注意**：不建議任意覆寫——預設配置經過大量測試。除非有明確理由，否則保持預設。

---

## 疑難排解

### Q: `opencode: command not found`
**A**: OpenCode 未正確安裝。請先參考 [opencode.ai/docs](https://opencode.ai/docs) 完成安裝。

### Q: Sisyphus 表現不佳
**A**: 強烈建議使用 Claude Opus 4.7。若無 Pro/Max 訂閱，Kimi K2.5 是最佳替代方案。

### Q: Hephaestus 一直失敗
**A**: Hephaestus 需要 GPT-5.4 訂閱。沒有 GPT 的話他無法正常運作。

### Q: 安裝成功但功能異常
**A**: 執行完整診斷：
```bash
bunx oh-my-opencode doctor
```

### Q: 想卸載
**A**: 從 `opencode.json` 的 plugin 陣列移除 `"oh-my-openagent"` 或 `"oh-my-opencode"` 即可。

---

## 與其他工具的比較

| 維度 | oh-my-openagent | Goose | Claude Code |
|------|----------------|-------|-------------|
| 底層 | OpenCode 插件 | Rust 原生 | 官方 CLI |
| 多模型 | ✅ 完整排程 | ✅ 多模型支援 | ❌ 單一模型 |
| 懶人指令 | `ultrawork` | 需要腳本配置 | 手動引導 |
| 本地優先 | ❌ 需 OpenCode | ✅ 完全本地 | ❌ 雲端依賴 |
| 學習曲線 | 中等 | 較高 | 低 |

---

## 總結

**oh-my-openagent 的核心價值**：把「單一模型、單一用途」的 AI 工具，升級為「多模型協作、並行工作、紀律嚴明」的 AI 開發團隊。

**最快上手方式**：
1. 確認已安裝 OpenCode
2. 把安裝 prompt 丢給任何 LLM Agent
3. 完成後輸入 `ultrawork` 開始

---

*資料來源：[官方 Installation Guide](https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/refs/heads/dev/docs/guide/installation.md) + [官方 Overview Guide](https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/refs/heads/dev/docs/guide/overview.md)，由 HermeScript 整理。*
