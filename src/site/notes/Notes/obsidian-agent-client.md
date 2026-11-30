---
{"dg-publish":true,"created":"2026-11-29T12:13:15.432+08:00","categories":["[[Notes]]"],"tags":["obsidian"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/obsidian-agent-client/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:16:49.039+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`obsidian-agent-client` 是一款面向 [[References/ex/Obsidian\|Obsidian]] 的 **多智能體（Multi-Agent）適配外掛**（屬於編輯器外掛，而非 Agent Skill），負責在 Obsidian 介面中橋接本機已安裝的各種 CLI AI Agent，打造統一的筆記協作對話入口。

## 核心特點與設定步驟

- **廣泛的 Agent 支援**：可同時適配 Claude Code、Codex、Gemini CLI、OpenCode 等主流命令行智能體。
- **基礎配置流程**：
  1. 在外掛設定中填入對應的 **Agent IDE / CLI 執行路徑（Path）**。
  2. 指定當前 Obsidian **Vault 根目錄路徑參數**，確保 Agent 讀寫範圍正確。
  3. 於對話框發送簡單測試指令（例如讀取當前筆記標題）驗證連通性。

## 適用場景與選型邊界

- **適合選擇 `obsidian-agent-client`**：日常同時使用多款 AI 模型與終端代理（例如搭配 [[wiki/Google_Antigravity_CLI_設定指南\|Google_Antigravity_CLI_設定指南]] 中的終端環境），希望依任務特性隨時切換不同 Agent 來操作 Vault。
- **建議改選 [[Notes/claudian\|claudian]]**：若僅專注於 Claude Code 與 Anthropic 相容接口生態，追求單一工具的極致整合。

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/claudian\|claudian]]
- [[wiki/Obsidian_高效工作流\|Obsidian_高效工作流]]
