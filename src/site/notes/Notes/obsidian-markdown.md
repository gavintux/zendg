---
{"dg-publish":true,"created":"2026-11-29T13:17:28.607+08:00","categories":["[[Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/obsidian-markdown/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:17:28.608+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`obsidian-markdown` 是專門規範 **Obsidian Flavored Markdown（增強版 Markdown）** 寫作語法的 Agent Skill。它涵蓋標準 Markdown 之外的 Obsidian 專屬擴展——包括雙向連結（`[[Wikilinks]]`）、內容嵌入（`![[Embeds]]`）、折疊提示框（`> [!callout]`）與結構化屬性（YAML Properties），是讓 AI 穩定寫出高品質、無渲染錯誤筆記的核心入口。

> [!tip] 建議客製化擴展
> 實務上強烈建議在此 Skill 基礎上補充個人 Vault 的專屬規範（如預設 Frontmatter 欄位、禁止一級標題、常用標籤清單），讓 AI 每次產出的筆記風格高度一致。

## 何時使用

- **每次請 AI 撰寫、潤飾、重構或歸檔 Obsidian 筆記時**，作為底層排版約束。
- 需要將口語逐字稿、外部網頁草稿轉化成具備雙向連結、區塊引用（`^block-id`）與 Callout 視覺層次的結構化知識卡片時。

## 怎麼使用

1. **了解支援的專屬語法**：
   - **內部連結**：`[[筆記名]]`、`[[筆記名|顯示別名]]`、`[[筆記名#標題]]`、`[[筆記名#^區塊ID]]`（外部網址則維持 `[文字](URL)`）。
   - **內容嵌入**：`![[圖片.png|400]]`、`![[筆記名#章節]]`、`![[文件.pdf#page=3]]`。
   - **提示框（Callouts）**：`> [!note]`、`> [!tip]`、`> [!warning]`，加上 `-` 或 `+` 可設定預設折疊或展開。
2. **在 Prompt 中明確要求遵循**：告知 AI 套用 `obsidian-markdown` 並補充本次任務的特殊版面要求。

## Prompt 寫法與實戰範例

寫作公式：`指名 obsidian-markdown` ＋ `格式約束規則（標題層級／Callout／Frontmatter）` ＋ `連結策略` ＋ `待整理素材`。

### 範例一：草稿重構為標準 Obsidian 筆記
```text
請遵循 obsidian-markdown 規範，將以下粗糙草稿重構成結構化知識筆記：
1. 頂部補上包含 created、categories、tags 的 YAML Frontmatter
2. 不使用一級標題，章節一律從 ## 開始，避免超過兩層的深層巢狀清單
3. 核心結論改用 > [!important] 提示框強調，補充細節用預設折疊的 > [!tip]- 呈現
4. 遇到核心概念時自動標上 [[雙向連結]]

【貼上草稿內容】
```

### 範例二：跨筆記嵌入與重點卡片整理
```text
依照 obsidian-markdown 語法，幫我整理一份專案總覽頁：
使用 ![[子筆記#關鍵結論]] 嵌入這 3 篇筆記的結論段落，並在文末加上可追蹤的區塊 ID（^summary-2026）。
```

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian必備skill prompt 實例\|obsidian必備skill prompt 實例]]
- [[Notes/defuddle\|defuddle]]
- [[Notes/obsidian-bases\|obsidian-bases]]
- [[wiki/Obsidian_高效工作流\|Obsidian_高效工作流]]
