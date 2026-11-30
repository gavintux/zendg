---
{"dg-publish":true,"created":"2026-11-29T13:17:24.756+08:00","categories":["[[Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/obsidian-bases/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:17:24.756+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`obsidian-bases` 是專門用來撰寫與維護 **[[References/ex/Obsidian\|Obsidian]] 原生資料庫檔案（`.base`）** 的核心 Agent Skill。它教導 AI 依照嚴謹的 YAML 結構建立類似 Notion 的動態資料庫視圖（表格、卡片、清單、看板與地圖），並支援多層篩選條件、動態公式（Formulas）與彙總統計（Summaries）。

## 何時使用

- 想幫閱讀書單、專案追蹤、學習進度、靈感卡片建立**可自動更新的總覽儀表板**時。
- 需要跨資料夾或依 YAML 屬性（如 `status`、`rating`、`created`）動態過濾與排序筆記，又不想手寫易出錯的 `.base` YAML 與公式語法時。
- 想將含經緯度座標的旅遊／地點筆記視覺化呈現在地圖視圖（需搭配 Maps 外掛）時。

## 怎麼使用

1. **釐清資料結構**：確認目標筆記皆具備一致的 Frontmatter 屬性（例如 `categories`、`status`、`rating`）。
2. **描述需求給 AI**：明確說出篩選條件（`filters`）、要顯示的欄位順序（`order`）、視圖類型（`table`、`cards`、`list`、`map`）、分組規則（`groupBy`）與公式邏輯（`formulas`）。
3. **驗證與開啟**：由 AI 生成 `.base` 檔並檢查 YAML 引號與公式語法後，直接於 Obsidian 開啟確認渲染效果。

## Prompt 寫法與實戰範例

寫作公式：`指名 obsidian-bases` ＋ `目標筆記篩選範圍` ＋ `視圖類型與欄位清單` ＋ `排序／分組／公式需求` ＋ `輸出檔名`。

### 範例一：建立書單管理與進度看板
```text
請使用 obsidian-bases 建立一個名為 ReadingList.base 的資料庫檔案：
- 全局篩選：categories 包含 "[[Books]]" 或帶有 #reading 標籤的筆記
- 顯示欄位：檔名、author、status、rating、finished_date
- 視圖 1（表格，名稱「待讀書單」）：篩選 status != "已完成"，依 created 降冪排列
- 視圖 2（卡片，名稱「閱讀狀態總覽」）：依 status 分組顯示，並計算每本書從 started_date 到 finished_date 花了幾天
```

### 範例二：整理未完成的專案與筆記儀表板
```text
請用 obsidian-bases 幫我寫一個 SkillsDashboard.base：
篩選 Notes/ 目錄下帶有 #skills 標籤的筆記，建立表格視圖顯示檔名、status、created、source，依建立日期由新到舊排序。
```

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian必備skill prompt 實例\|obsidian必備skill prompt 實例]]
- [[Notes/obsidian-cli\|obsidian-cli]]
- [[Notes/obsidian-markdown\|obsidian-markdown]]
