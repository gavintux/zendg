---
{"categories":["[[Wiki]]"],"tags":["wiki","wiki/ai","wiki/dev","wiki/cli"],"status":"🌱","source_type":"📥/✨","created":"2026-11-27T16:02:40.124+08:00","updated":"2026-11-28T10:15:08.120+08:00","sources":["[[Clippings/Google Antigravity CLI (agy) 完全設定指南：提升 AI 開發效率的終端機配置詳解.md]]"],"dg-publish":true,"permalink":"/wiki/Google_Antigravity_CLI_設定指南/","dgPassFrontmatter":true,"noteIcon":"","dg-note-properties":{"categories":["[[Categories/Wiki]]"],"tags":["wiki","wiki/ai","wiki/dev","wiki/cli"],"status":"🌱","source_type":"📥/✨","created":"2026-11-27","updated":"2026-11-27","sources":["[[Clippings/Google Antigravity CLI (agy) 完全設定指南：提升 AI 開發效率的終端機配置詳解]]"]}}
---


# Google Antigravity CLI (`agy`) 設定指南

**Google Antigravity CLI**（命令列指令為 `agy`）是結合終端機操作與 AI 代理（AI Agent）能力的開發工具。透過配置其互動式設定面板，開發者可在「自動化效率」與「本機系統安全邊界」之間取得精準平衡，並客製化介面渲染、編輯器熱鍵、背景任務追蹤與語音互動體驗。

---

## 1. 核心代理模式與安全權限設定

這組參數決定 AI Agent 在工作區內外的自主程度與風險防護邊界：

| 設定項目 | 可用選項與建議配置 | 功能說明與適用情境 |
| :--- | :--- | :--- |
| **Agent Mode (代理執行模式)** | `default` / `auto` / `accept-edits` / `plan` | • `default`：修改檔案前要求 Diff 審查，執行指令前詢問。<br>• `auto`：自動核准工作區編輯，並在沙箱內自動評估執行安全指令。<br>• `accept-edits`：自動核准檔案編輯，但執行終端機指令前強制詢問。<br>• `plan`：寫碼前強制透過 `/plan` 先擬定草案，適合**規格驅動開發 (SDD)**。 |
| **Artifact Review (產出物審查)** | `asks-for-review` / `agent-decides` / `always-proceed` | 控制大量修改產出物時的審查節奏：一律等待手動審查、由 Agent 依幅度判斷，或跳過審查自動執行。 |
| **Tool Permission (工具權限)** | 建議設為 `request-review` | 確保 Agent 執行讀寫檔案或終端機指令等高風險工具呼叫前，必須獲得人工確認。 |
| **Sandbox Mode (沙箱模式)** | 開啟（建議） | 讓終端機指令在隔離的安全容器中執行，避免自動化操作意外損壞本機環境。 |
| **Non-Workspace Access (非工作區存取)** | 建議設為 `off` | 限制 Agent 不可越界讀寫目前專案工作區以外的本機檔案，降低越權風險。 |

---

## 2. 終端機介面與視覺體驗

* **Color Scheme (色彩主題)**：可選擇 `terminal`（跟隨終端機既有配色）或特定主題如 `tokyo night`。
* **Animation Speed (動畫速度)**：控制打字機輸出效果速度，支援 `slow`、`medium`、`fast` 或 `off`（關閉動畫以加快閱讀）。
* **Rendering Mode (渲染模式)**：預設為 `native terminal (inline)`，直接在終端機行內原生渲染輸出。
* **Conversation Picker Grouping (對話選擇器分組)**：決定使用 `/resume` 搜尋歷史對話時的分類方式，可設為 `none`（不分組），或依時間、專案分組管理。

---

## 3. 編輯器整合與工作流優化

* **Editor (外部編輯器)**：設定執行 `/open` 等指令開啟檔案時呼叫的編輯器。設為 `auto ($EDITOR)` 可自動讀取系統或 WSL 環境變數，亦可明確指定 `code`（VS Code）或 `vim`。
* **Editor Mode (按鍵模式)**：支援 `default` 標準輸入框與 `vim` 快捷鍵綁定模式。
* **Copy on Select (選取即複製)**：開啟後，滑鼠在終端機內反白選取文字時即自動寫入系統剪貼簿。
* **Queued Messages (訊息佇列)**：設為 `Queue` 時，使用者可在 Agent 忙碌期間繼續輸入後續指令並依序排隊執行，不中斷當前推論。
* **Show Active Tasks (顯示活動任務)**：於終端機畫面上方即時顯示背景運作中的 Subagent 任務與進度狀態。
* **Verbosity (回覆詳細程度)**：提供簡潔、`medium`（適中）或詳盡模式，調整步驟說明長度。

---

## 4. 語音互動、模型額度與隱私設定

* **Voice Mode (語音互動系列)**：
  * **Voice Mode**：設為 `auto` 時依硬體環境自動啟用語音對話。
  * **Full Duplex (全雙工)**：開啟後可隨時語音打斷 Agent 發言；關閉則需等待 Agent 說完。
  * **Playback Speed & Volume / Voice**：自訂語音播報倍速、音量及聲線。
* **Use AI Credits (使用 AI 點數)**：決定是否消耗內建 API 額度進行推論；若已在本機部署大語言模型或自備 API Key，可關閉此選項。
* **Enable Telemetry & Show Feedback Survey**：若重視隱私與介面純淨度，可將遙測回傳與問卷提示皆設為 `off`。
* **Notifications & Show Tips**：自訂背景任務完成時是否推送系統桌面通知，以及是否在介面中隨機顯示操作小提示。

---

## 相關頁面
* [[wiki/LLM_Wiki_知識庫架構\|LLM_Wiki_知識庫架構]]：探討如何運用 Antigravity 落地自演化知識庫的六大實作步驟。
* [[wiki/AI_與學習科技\|AI_與學習科技]]：解析 AI Agent 四大組件（Model、Workspace、Skills、Orchestration）與代理素養。
* [[wiki/Obsidian_高效工作流\|Obsidian_高效工作流]]：結合 AI Agent 與 Obsidian 自動化編譯的個人知識工作流。
* [[wiki/系統部署與_Windows_精簡\|系統部署與_Windows_精簡]]：作業系統環境優化、隱私遙測關閉與本地工具部署實踐。
