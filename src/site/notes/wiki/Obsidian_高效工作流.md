---
{"categories":["[[Wiki]]"],"tags":["wiki","wiki/obsidian","wiki/ai"],"status":"🌲","source_type":"📥/✨","created":"2026-07-15T19:59:38.352+08:00","updated":"2026-12-02T16:02:16.536+08:00","sources":["[[Clippings/How I use Obsidian.md]]","[[Clippings/Obs＃50 QuickAdd全攻略(一)：改變工作流程的超強外掛 – 簡睿隨筆.md]]","[[Clippings/【解答合集】批量添加删除修改查找替换 - 经验分享.md]]","[[Clippings/Mindomo API.md]]","[[Clippings/Antigravity + 微軟 Markitdown Skill + Karpaty LLM Wiki 測試知識管理.md]]","[[Clippings/用 LLM wiki 將本地知識導入Agent系統，以提升其專業性與實務可用性.md]]","[[Clippings/國外瘋傳的 AI 筆記工作流！LLM Wiki 讓你的 Obsidian 筆記升級成能自我進化的第二大腦！.md]]"],"dg-publish":true,"permalink":"/wiki/Obsidian_高效工作流/","dgPassFrontmatter":true,"noteIcon":"","dg-note-properties":{"categories":["[[Categories/Wiki]]"],"tags":["wiki","wiki/obsidian","wiki/ai"],"status":"🌲","source_type":"📥/✨","created":"2026-07-15","updated":"2026-11-29","sources":["[[Clippings/How I use Obsidian]]","[[Clippings/Obs＃50 QuickAdd全攻略(一)：改變工作流程的超強外掛 – 簡睿隨筆]]","[[Clippings/【解答合集】批量添加删除修改查找替换 - 经验分享]]","[[Clippings/Mindomo API.md]]","[[Clippings/Antigravity + 微軟 Markitdown Skill + Karpaty LLM Wiki 測試知識管理]]","[[Clippings/用 LLM wiki 將本地知識導入Agent系統，以提升其專業性與實務可用性]]","[[Clippings/國外瘋傳的 AI 筆記工作流！LLM Wiki 讓你的 Obsidian 筆記升級成能自我進化的第二大腦！]]"]}}
---


# Obsidian 高效工作流

本頁面彙整並解析如何運用 Obsidian 外掛、API 與批次處理技巧，打造無縫、流暢的個人生活操作系統（Life OS）。

## 1. QuickAdd 外掛全攻略
QuickAdd 是改變 Obsidian 工作流的靈魂外掛，主要包含四大核心功能：
* **Template (模板模式)**：一鍵調用指定模板在特定資料夾中生成筆記，並可自動填寫日期與 Frontmatter。
* **Capture (捕捉模式)**：無需打開筆記，直接將想法、任務或當下心情 append 到指定筆記（如日誌、Inbox）的特定位置。
* **Macro (巨集模式)**：組合多個指令與 Javascript 腳本，實現高度自動化工作流。
* **Multi (多重指令)**：將多個 Capture、Template 組合成一個下拉選單供快速點選。

## 2. 批量添加、刪除與修改 (正則與工具)
處理知識庫（Vault）中海量檔案時，有時需要全局修改格式：
* **正則表達式 (RegEx)**：利用 VS Code 等編輯器，使用 `^(.*)$` 等正則查找語法進行全 Vault 的批次取代。
* **Frontmatter 批次修改**：在全域替換 YAML 屬性（如增刪 `categories` 或 `tags`）時的格式替換範例。

## 3. 個人工作流實踐：How I use Obsidian
結合 Obsidian 執行長 Steph Ango（kepano）的個人筆記庫架構（[[Clippings/How I use Obsidian\|How I use Obsidian]]）與站內實踐，核心原則在於「自下而上（Bottom-up）」讓結構自然湧現：
* **檔案優先於應用程式 (File over app)**：儲存庫本質上就是本地資料夾與純文字 Markdown 檔案，確保數位作品長期可讀、可檢索且完全受個人掌控。
* **極簡資料夾與「基礎」(Bases) 屬性分類**：盡量避免繁瑣的巢狀資料夾；主要透過快速切換器、反向連結與 Obsidian Bases 的 `categories` 屬性呈現各類總覽，僅保留少數參考區（如 `References`、`Clippings`）與管理資料夾（附件、每日筆記 `YYYY-MM-DD.md`、模板）。
* **可組合屬性與一致風格**：屬性名稱追求簡短且跨類別重用（如 `start` 取代 `start-date`）；可能包含多值的欄位預設採用 `list` 類型，類別與標籤統一採複數形式，日期一律使用 `YYYY-MM-DD`，並將常用模板（如「人物」、「作者」）設計為可自由組合套用，減少日常決策消耗。
* **密集雙向連結與未解析麵包屑**：在筆記首次提及對象時大量建立 `[[雙向連結]]`；即使目標頁面尚未建立，未解析連結（Unresolved Links）仍如同麵包屑，為未來跨主題的湧現關聯留下線索。
* **分形日記 (Fractal Journaling) 與隨機重訪**：利用帶有時間戳前綴（`YYYY-MM-DD HHmm`）的快捷鍵捕捉日常靈感，每隔數日、每月（並搭配年度/十年回顧問題）逐層彙整成人生分形圖；同時透過「隨機筆記」快捷鍵與淺層本地圖表重溫舊思維、修補連結並維護格式。
* **7 分制評分系統**：針對書籍、電影、地點等參考筆記採用 1–7 分整數評分（1 邪惡、4 勉強及格、7 完美必試），在細緻度與決策速度之間取得平衡（並強調自行手動維護結構、不將理解力完全外包給自動化）。
* **多管道發布工作流**：可依需求選擇官方 Obsidian Publish，或透過 `obsidian-git` 外掛將筆記庫推送至 GitHub，再由 Jekyll（或 Quartz、Astro、Eleventy、Hugo）於 Netlify 自動編譯發布。
* **Inbox 緩衝區與心智圖整合 (Mindomo API)**：在本地實務上，所有 Clippings 或雜亂想法可先落地緩衝區（如 `00inbox/`）定期歸納；需要視覺化發想時，可透過 Mindomo API 將 Obsidian 大綱結構與心智圖工具聯動切換。

## 4. AI 賦能的第二大腦：LLM-Wiki 自動化編譯工作流
傳統 Obsidian 工作流仰賴手動建立雙向連結與整理標籤，維護負擔龐大。導入 [[wiki/LLM_Wiki_知識庫架構\|LLM_Wiki_知識庫架構]] 與 AI Agent 後，Obsidian 升級為兼具視覺化介面與 AI 自主編譯的第二大腦：
* **Web Clipper 快速擷取**：透過瀏覽器擴充功能，將高品質網路文章一鍵剪藏至 `Clippings/` 或 `raw/` 原始資料庫。
* **AI 代理自動編譯 (Ingest)**：AI 讀取剪藏原始文件，提取概念與實體並寫入 `wiki/`，同時自動維護全庫索引 `index.md` 與時間軸日誌 `log.md`。
* **自動排程與維護 (Schedule & Linting)**：透過排程定時檢查新進資料，並由 Agent 自動進行死連結排查、孤立頁面診斷與內容矛盾警告，維持全庫極致整潔與高連通度。
* **視覺化延伸**：利用 Agent 將 Markdown 筆記一鍵轉為互動式 HTML 時間軸與資訊圖表，提升知識探索體驗。

---

## 相關頁面
* [[wiki/LLM_Wiki_知識庫架構\|LLM_Wiki_知識庫架構]]
* [[wiki/復盤方法與年度回顧實務\|復盤方法與年度回顧實務]]：結合分形日記與多尺度回顧，將日常記錄從「情緒快照」轉化為可遷移能力的方法論。
* [[wiki/Google_Antigravity_CLI_設定指南\|Google_Antigravity_CLI_設定指南]]
* [[wiki/系統部署與_Windows_精簡\|系統部署與_Windows_精簡]]
* [[Notes/PAPAYA 電腦教室\|PAPAYA 電腦教室]]
