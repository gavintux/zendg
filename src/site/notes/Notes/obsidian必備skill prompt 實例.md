---
{"created":"2026-11-20T22:05:14.014+08:00","categories":["[[Apps]]"],"tags":["obsidian","skills","Prompt"],"dg-publish":true,"permalink":"/Notes/obsidian必備skill prompt 實例/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-28T10:52:49.032+08:00","dg-note-properties":{"created":"2026-11-20","categories":["[[Notes/Apps]]"],"tags":["obsidian","skills","Prompt"]}}
---

根據影片《[如何為 Obsidian 配置 AI Agent？9 個必備 Skill 詳解與安裝指南](http://www.youtube.com/watch?v=ivApMNUlmWg)》中介紹的核心工具與應用場景，以下為這 9 個 Skill 的具體 Prompt 呼叫與指令實例：

### 一、 採集與底層操作類（Kepano 官方生態）

- **1. Defuddle Skill（網頁與 YouTube 轉 Markdown）** [[01:58在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=118)]
    
    - **用途**：透過命令列工具 `defuddle` 抓取網頁文章或解析 YouTube 官方字幕，保留代碼塊與圖片並轉為筆記。
        
    - **Prompt 實例**：
        
        > 「請使用 `defuddle` 抓取這篇文章：`[https://example.com/ai-agents-guide](https://example.com/ai-agents-guide)`，將其重點翻譯為繁體中文，保留原文的核心代碼塊與圖片連結，並在最上方生成包含標題、來源 URL 與摘要的 YAML Frontmatter。」
        > 
        > _（YouTube 範例）_：「呼叫 `defuddle` 解析 YouTube 影片 `[https://youtube.com/watch?v=xxx](https://youtube.com/watch?v=xxx)`，提取字幕並按核心論點分段總結成 Markdown 筆記。」
        
        > 幫我把這個網頁整理成乾淨的Markdown文字。
        
- **2. Obsidian CLI Skill（官方 CLI 命令操作）** [[03:57在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=237)]
    
    - **用途**：直接調用官方命令列工具與內部 API 進行庫操作，避免單純檔案系統 IO 的 Token 浪費。
        
    - **Prompt 實例**：
        
        > 「請調用 `obsidian-cli`，在我的筆記庫中搜尋標籤包含 `#AI` 且修改時間在最近 7 天內的所有筆記，列出標題清單並統一在這些筆記末尾追加雙向連結 `[[2026-AI-Agent-總結]]`。」
        
- **3. Bases Skill（Obsidian 資料庫視圖構建）** [[05:51在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=351)]
    
    - **用途**：編寫規範的 YAML/資料庫配置，生成看板、屬性過濾視圖以管理知識庫元數據。
        
    - **Prompt 實例**：
        
        > 「使用 `obsidian-bases` skill，針對我目錄下所有的書摘筆記（標籤為 `#reading`），建立一個包含『閱讀進度（狀態/評分/完成日期）』的 Bases 資料庫看板視圖，依照完成日期降冪排列。」
        
        >幫我寫一個.base檔案，把未讀書籍筆記依新增日期排序顯示為表格。
        >
        
- **4. Markdown Skill（標準化寫作與 SOP 約束）** [[06:32在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=392)]
    
    - **用途**：強制 AI 遵循特定的 Markdown 格式與雙鏈規範，避免語法混亂與排版錯誤。
        
    - **Prompt 實例**：
        
        > 「按照 `markdown-skill` 的排版規範：**不要使用一級標題（從 `##` 開始）**、**禁止出現多層嵌套清單**。請將以下這段粗糙文字重新整理成結構化知識筆記，並對核心概念自動加上 `[[概念名稱]]` 雙向連結：\n\n【貼上草稿內容】」
        

### 二、 視覺化圖表類（Axton 重構版本）

- **5. JSON-Canvas Skill（Axton 優化版）** [[08:45在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=525)]
    
    - **用途**：自動計算節點尺寸與座標，生成美觀且文字不溢出的 Obsidian 白板導圖。
        
    - **Prompt 實例**：
        
        > 「使用 `json-canvas` skill，將我的筆記 `[[系統思維架構.md]]` 中的核心邏輯轉成一個 Obsidian Canvas 白板檔（`.canvas`）。請以『核心概念』為中心展開思維導圖佈局，節點尺寸請自動依字數適配，卡片顏色按層級區分。」
        
- **6. Mermaid Skill** [[10:09在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=609)]
    
    - **用途**：產出結構嚴謹、渲染容錯率高且符合 Mermaid 規範的流程圖或架構圖代碼。
        
    - **Prompt 實例**：
        
        > 「請呼叫 `mermaid-skill`，為『個人知識管理 CODE 模型（Capture, Organize, Distill, Express）』繪製一個清晰的橫向資料流向圖（Flowchart LR），包含子圖分組與各階段的輸入/輸出產物。」
        
- **7. Excalidraw Skill** [[10:09在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=609)]
    
    - **用途**：生成支援 Obsidian Excalidraw 外掛的手繪風白板結構圖，適合發散式思考與頭腦風暴。
        
    - **Prompt 實例**：
        
        > 「使用 `excalidraw-skill`，為『大語言模型如何與個人筆記庫協同運作』設計一份視覺化架構草圖，包含本地客戶端、CLI Agent 與雲端模型三個區塊，以手繪風格區分模組關係。」
        

### 三、 深度學習與全自動建庫類

- **8. Tutor Skill（文檔/代碼庫全自動建庫）** [[11:00在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=660)]
    
    - **用途**：掃描 `resources` 目錄中的 PDF 或 GitHub 倉庫，在 `study-vault` 自動建立原子化筆記、雙鏈、MOC 與測驗題。
        
    - **Prompt 實例**：
        
        > `/tutor-setup`
        > 
        > _（在 OpenCode 或終端執行上述初始化後，搭配以下指令）_：
        > 
        > 「已在 `resources/` 放置了最新論文 PDF。請執行 Tutor 流程：深度解析該文件，在 `study-vault/` 建立完整的知識庫架構、生成對應概念的雙鏈筆記與 MOC 內容地圖，並產出一份用來檢驗掌握度的 `ground-tutor` 測試題。」
        
- **9. Scholar Skill（長週期科研與論文深度研讀）** [[11:00在新視窗中開啟](https://www.youtube.com/watch?v=ivApMNUlmWg&t=660)]
    
    - **用途**：搭配 OpenClaw / Agent 執行多步驟非同步文獻研讀（支援 L3 深度精讀與科研模擬迴圈）。
        
    - **Prompt 實例**：
        
        > 「使用 `scholar-skill` 啟動 L3 級別文獻研讀任務：深度精讀目錄下的這 3 篇學術論文。請進行文獻脈絡對比、提煉研究方法與侷限性，並在知識庫中生成完整的跨論文研究網絡與論證分析筆記。」