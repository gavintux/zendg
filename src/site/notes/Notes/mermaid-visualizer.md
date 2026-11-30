---
{"dg-publish":true,"created":"2026-11-29T13:17:30.531+08:00","categories":["[[Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/mermaid-visualizer/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:17:30.531+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`mermaid-visualizer` 是 Axton 視覺化技能組中的 **Mermaid 專業架構圖生成 Agent Skill**。它能將文字邏輯轉成結構嚴謹的 Mermaid 程式碼區塊，並**內建針對 [[References/ex/Obsidian\|Obsidian]] 的語法排障與防呆機制**（如自動處理特殊字元引號、清單語法衝突與子圖命名問題），讓生成的圖表幾乎無需手動除錯即可正確渲染。

## 何時使用

- 需要在 Markdown 筆記內**直接內嵌圖表**，且希望日後能用純文字快速修改節點與連線時。
- 適合繪製結構明確的圖表類型：流程圖（Flowchart）、系統架構圖、時序圖（Sequence Diagram）、狀態轉移圖、方案對比圖與心智圖。
- **與其他畫圖 Skill 的區別**：追求純文字可版本控制與邏輯嚴謹選 `mermaid-visualizer`；追求手繪美感選 [[Notes/excalidraw-diagram\|excalidraw-diagram]]；需要可自由縮放拖曳的卡片白板選 [[Notes/obsidian-canvas-creator\|obsidian-canvas-creator]]。

## 怎麼使用

1. **無需額外外掛**：Obsidian 原生內建 Mermaid 渲染引擎，直接將生成的 ```` ```mermaid ```` 區塊貼入或插入筆記即可預覽。
2. **明確指定圖表規格**：在對話中告訴 AI 想呈現的圖表類型、排版方向（`LR` 由左到右、`TD` 由上到下）與分組結構（`subgraph`）。

## Prompt 寫法與實戰範例

寫作公式：`指名 mermaid-visualizer` ＋ `圖表類型與方向（LR／TD）` ＋ `來源主題與分組邏輯` ＋ `強調／配色／插入位置`。

### 範例一：繪製知識管理橫向流程圖
```text
請呼叫 mermaid-visualizer，為「個人知識管理 CODE 模型（Capture, Organize, Distill, Express）」
繪製一張橫向流程圖（flowchart LR）：
- 用 subgraph 分出四個階段，並列出各階段對應的 Obsidian Skill 與輸入／輸出產物
- 避免語法衝突並確保可在 Obsidian 直接正常渲染，插入到這篇筆記的最上方。
```

### 範例二：繪製 AI Agent 協作時序圖
```text
請使用 mermaid-visualizer 繪製一張時序圖（sequenceDiagram），
說明使用者在 Obsidian 透過 obsidian-agent-client 下達指令後，
Agent 如何依序呼叫 defuddle、obsidian-markdown 與 obsidian-cli 完成資料擷取與建檔的完整互動流程。
```

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian必備skill prompt 實例\|obsidian必備skill prompt 實例]]
- [[Notes/excalidraw-diagram\|excalidraw-diagram]]
- [[Notes/obsidian-canvas-creator\|obsidian-canvas-creator]]
