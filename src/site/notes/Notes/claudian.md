---
{"dg-publish":true,"created":"2026-11-29T13:16:48.250+08:00","categories":["[[Notes]]"],"tags":["obsidian"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/claudian/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:16:48.250+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`claudian` 是一款專為 [[References/ex/Obsidian\|Obsidian]] 打造的 **AI Agent 內嵌外掛**（屬於編輯器外掛，而非 Agent Skill），定位為在 Obsidian 內直接使用 Claude Code 的高整合入口，讓使用者不必切回終端機，即可在筆記旁直接與具備讀寫庫權限的 AI Agent 協作。

## 核心特點與運作原理

- **安裝方式**：可透過社群測試插件 BRAT 安裝，或下載後手動放進 `.obsidian/plugins/` 載入。
- **模型生態相容性**：相容 Anthropic API 接口協議，除了官方 Claude 模型外，也可替換接入支援 Anthropic 接口的第三方模型（如智譜 GLM、DeepSeek 等）。
- **驗證方式**：啟用外掛後，在 Obsidian 命令面板執行 `Open chat view` 開啟對話側邊欄，發送測試訊息即可確認連通性。

## 適用場景與選型邊界

- **適合選擇 `claudian`**：主力工作流圍繞 Claude Code 或 Anthropic 相容模型，重視與 Claude Code 高度貼合的互動體驗。
- **建議改選 [[Notes/obsidian-agent-client\|obsidian-agent-client]]**：需要在同一筆記庫內自由切換多種不同生態的 CLI Agent（如 Gemini CLI、Codex、OpenCode）。

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian-agent-client\|obsidian-agent-client]]
- [[wiki/Obsidian_高效工作流\|Obsidian_高效工作流]]
