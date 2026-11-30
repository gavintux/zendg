---
{"dg-publish":true,"created":"2026-11-29T13:18:08.430+08:00","categories":["[[Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/obsidian-canvas-creator/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:18:08.430+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`obsidian-canvas-creator` 是 Axton 視覺化技能組中的 **Obsidian 原生白板（`.canvas`）生成 Agent Skill**，用來取代容易爆版的舊版 `json-canvas`。它的核心優勢在於內建空間佈局演算法，能依據文字長度與層級深度**自動計算卡片寬高與精準座標**，徹底解決傳統 AI 畫 Canvas 常見的節點重疊、間距紊亂與文字溢出問題。

## 何時使用

- 想將長篇筆記、課程大綱或多篇相關文章拆解成**可自由拖曳、縮放的無限畫布卡片**來鳥瞰全局時。
- 需要視覺化呈現具明顯層級的**心智圖（MindMap）**，或是以空間分群呈現關聯的**自由佈局（Freeform）**系統架構時。
- **避雷提醒**：不要再使用僅關注語法正確、機械擺放節點的 `json-canvas`，一律優先使用 `obsidian-canvas-creator`。

## 怎麼使用

1. **無需額外外掛**：[[References/ex/Obsidian\|Obsidian]] 內建原生 Canvas 核心外掛，AI 產出 `.canvas` 檔案後即可直接點擊開啟。
2. **選擇佈局模式**：
   - **MindMap（心智圖佈局）**：由中心主題向外放射展開各層分支，適合知識拆解與讀書筆記。
   - **Freeform（自由空間佈局）**：以區塊（Group）與分欄排列模組，適合系統架構、專案看板或跨概念對照。
3. **指定視覺細節**：可要求依層級自動配色（Color Coding）與保留足夠卡片間距。

## Prompt 寫法與實戰範例

寫作公式：`指名 obsidian-canvas-creator` ＋ `來源筆記或文本` ＋ `佈局類型（MindMap／Freeform）` ＋ `配色與分組規則` ＋ `輸出 .canvas 檔名`。

### 範例一：單篇長筆記轉成心智圖白板
```text
請使用 obsidian-canvas-creator，將 [[Obsidian必備skills]] 的內容轉成一張 Obsidian 白板（Notes/Obsidian必備skills.canvas）：
- 採用 MindMap 佈局，中心節點為「Obsidian 必備 Skills 知識架構」
- 依筆記五大章節展開主分支與子卡片，並用不同顏色區分推薦等級
- 依每張卡片的字數自動計算寬高與座標，確保文字完整顯示且節點絕不重疊。
```

### 範例二：跨概念自由分群白板
```text
請呼叫 obsidian-canvas-creator，以 Freeform 佈局建立一張 Notes/AI工作流全景.canvas：
將「資料採集（defuddle）」、「知識整理（obsidian-markdown / obsidian-cli）」、「視覺輸出（excalidraw / mermaid / canvas）」分成 3 個群組（Group），並用帶文字標籤的箭頭串連資料流向。
```

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian必備skill prompt 實例\|obsidian必備skill prompt 實例]]
- [[Notes/excalidraw-diagram\|excalidraw-diagram]]
- [[Notes/mermaid-visualizer\|mermaid-visualizer]]
