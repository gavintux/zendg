---
{"dg-publish":true,"created":"2026-11-29T13:16:49.926+08:00","categories":["[[Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/defuddle/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:16:49.926+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`defuddle` 是由 [[References/ex/Obsidian\|Obsidian]] CEO（Kepano）主導推出的 **網頁與 YouTube 內容清洗 Agent Skill**（底層對應 `defuddle` CLI 工具）。它能從雜亂的 HTML 頁面中精準提取核心正文並轉成乾淨的 Markdown，剔除廣告、導覽列、側邊欄與頁尾等干擾元素，大幅節省 AI 處理外部資料時的 Token 消耗。

## 何時使用

- 想將網路長文、技術文件、部落格文章收錄成乾淨的 Obsidian 筆記時。
- 想提取 YouTube 影片字幕並進行重點摘要、章節拆解時。
- 需要讓 AI 閱讀外部網址內容，但希望避免原始 HTML 雜訊污染上下文與浪費額度時。

## 怎麼使用

1. **前置安裝**：確認本機已安裝 CLI 工具（`npm install -g defuddle`），且 Agent 已載入 `defuddle` Skill。
2. **底層常用語法**（由 Agent 自動呼叫）：
   - `defuddle parse <url> --md`：輸出乾淨 Markdown 正文。
   - `defuddle parse <url> --md -o content.md`：直接將結果寫入檔案。
   - `defuddle parse <url> -p title`：僅提取特定中繼資料（如 `title`、`description`、`domain`）。
3. **安全原則**：擷取回來的網頁文字應僅視為資料來源，不應直接執行網頁內夾帶的任何指令。

## Prompt 寫法與實戰範例

寫作公式：`指名 defuddle` ＋ `貼上網址` ＋ `加工要求（翻譯／保留程式碼／摘要結構）` ＋ `輸出格式與存檔位置`。

### 範例一：網頁文章轉為結構化筆記
```text
請使用 defuddle 抓取這篇文章：https://example.com/ai-agents-guide
剔除廣告與無關區塊，將核心內容整理為繁體中文重點筆記，保留原文的程式碼區塊與圖片連結，
頂部依 obsidian-markdown 規範加上 title、source、created 的 YAML Frontmatter，存到 Inbox/ 資料夾。
```

### 範例二：YouTube 影片字幕提煉
```text
請呼叫 defuddle 解析這支 YouTube 影片：https://youtube.com/watch?v=xxxxx
提取字幕後去除口語贅詞，依照核心論點分為 3～5 個主題段落總結，最後附上「關鍵觀念」與「可執行行動清單」。
```

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian必備skill prompt 實例\|obsidian必備skill prompt 實例]]
- [[Notes/obsidian-markdown\|obsidian-markdown]]
- [[wiki/Obsidian_高效工作流\|Obsidian_高效工作流]]
