---
{"dg-publish":true,"created":"2026-11-29T13:16:51.197+08:00","categories":["[[Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/obsidian-cli/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:16:51.197+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`obsidian-cli` 是搭配 **[[References/ex/Obsidian\|Obsidian]] 1.12+ 官方命令列工具** 的核心 Agent Skill。它讓 AI Agent 能直接透過官方 CLI 與執行中的 Obsidian 實例互動，精準執行筆記、待辦任務（Tasks）、屬性（Properties）、標籤與反向連結的增刪改查，取代過去暴力掃描整個檔案系統的舊做法，是目前操作知識庫最高效、最省 Token 的方式。

## 何時使用

- **批次查詢與維護**：跨多篇筆記搜尋關鍵字、盤點標籤分佈、查詢反向連結或批次修改 Frontmatter 屬性。
- **每日與任務管理**：快速讀取／追加每日筆記（Daily Note），或彙整全庫尚未完成的待辦清單。
- **外掛與主題開發除錯**：重載外掛、擷取錯誤日誌、畫面截圖與檢查 DOM 結構。

## 怎麼使用

1. **前置條件**：Obsidian 版本需升級至 **1.12 以上**，已開啟官方 CLI 支援，且 **Obsidian 應用程式必須處於開啟狀態**。
2. **底層常用指令**（由 Agent 自動呼叫）：
   - `obsidian read file="筆記名稱"`：以雙向連結邏輯讀取筆記。
   - `obsidian search query="關鍵字" limit=10`：全庫精準檢索。
   - `obsidian property:set name="status" value="done" file="筆記名稱"`：修改 YAML 屬性。
   - `obsidian tasks daily todo`：查詢當日未完成任務。
   - `obsidian tags sort=count counts`：統計全庫標籤使用次數。
   - `obsidian backlinks file="筆記名稱"`：列出所有連向該筆記的反向連結。
3. **進階參數**：`silent` 可避免在介面彈開檔案、`vault="庫名"` 可指定目標 Vault。

## Prompt 寫法與實戰範例

寫作公式：`指名 obsidian-cli` ＋ `篩選條件（標籤／路徑／時間／狀態）` ＋ `具體動作（查詢／彙整／修改屬性／追加連結）` ＋ `確認機制`。

### 範例一：批次搜尋並補齊雙向連結
```text
請透過 obsidian-cli 在我的筆記庫中搜尋帶有 #skills 標籤、且最近 7 天內修改過的筆記，
先列出檔名清單給我確認；確認後，統一在這些筆記末尾加上 [[Obsidian必備skills]] 的相關連結。
```

### 範例二：彙整未完成任務並更新屬性
```text
呼叫 obsidian-cli 找出今日與本週所有尚未完成的任務（todo），依來源筆記分類整理成清單；
另外幫我檢查哪些筆記的 status 屬性為「進行中」，一併列出進度摘要。
```

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian必備skill prompt 實例\|obsidian必備skill prompt 實例]]
- [[Notes/obsidian-bases\|obsidian-bases]]
- [[wiki/Obsidian_高效工作流\|Obsidian_高效工作流]]
