---
{"dg-publish":true,"created":"2026-11-29T13:18:10.314+08:00","categories":["[[Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/scholar-skill/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:18:10.314+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`scholar-skill` 是一套專為學術研究與文獻精讀設計的 **深度解構 Agent Skill 系統**。它模擬科研人員的閱讀與論證流程，將文獻研讀劃分為 **L1～L3 三個深度層級**，支援長週期深度分析、跨論文網絡建構與批判性反思報告，並內建「人類確認關鍵機制（Human-in-the-loop）」防止長任務跑偏。

> [!warning] 高 Token 與時間消耗提醒
> `scholar-skill` 屬於科研專用重型技能，尤其是 **L3 級別**任務可能持續執行長達 2.5 小時並消耗極高 Token。日常一般文章閱讀建議改用 [[Notes/defuddle\|defuddle]] 搭配 [[Notes/obsidian-markdown\|obsidian-markdown]]，切勿輕易對一般讀物開啟 L3。

## 三級閱讀深度

- **L1（速覽篩選）**：快速掌握研究問題、核心貢獻與結論，判斷該篇論文是否值得精讀。
- **L2（結構精讀）**：深入拆解方法論、實驗設計、消融實驗與圖表證據，整理完整研究筆記。
- **L3（科研深讀與跨文獻論證）**：長週期多步驟研讀，針對多篇論文進行脈絡對比、方法侷限性分析、假設推演與跨文獻反思報告。

## 何時使用

- 撰寫學術論文、進行文獻回顧（Literature Review）或系統性對比多篇頂會論文時。
- 需要針對艱深論文進行嚴謹的方法論拆解與侷限性批判，並將成果沉澱為 [[References/ex/Obsidian\|Obsidian]] 跨文獻研究網絡時。
- **與 [[Notes/tutor-skills\|tutor-skills]] 的分工**：目標是科研文獻批判與論證選 `scholar-skill`；目標是互動測驗與攻克個人知識盲點選 [[Notes/tutor-skills\|tutor-skills]]。

## 怎麼使用

1. **備齊文獻**：將待讀論文 PDF 或文字整理至指定目錄（如 `papers/`）。
2. **明確指定深度等級**：在 Prompt 中指明本次只需 L1、L2 或 L3，避免無謂消耗額度。
3. **善用人類確認檢查點**：要求 AI 在「擬定分析框架」或「進入深度撰寫」前暫停，經你審閱方向正確後再放行繼續。

## Prompt 寫法與實戰範例

寫作公式：`指名 scholar-skill` ＋ `指定深度等級（L1／L2／L3）` ＋ `論文清單與分析維度` ＋ `人類確認節點` ＋ `輸出筆記結構`。

### 範例一：單篇論文 L2 結構精讀
```text
請使用 scholar-skill 啟動 L2 級別論文精讀，對象是 papers/ 目錄下的目標論文 PDF：
1. 第一階段先提煉研究動機、核心假設與整體架構大綱，暫停等待我確認重點方向
2. 經我確認後，再深度拆解模型方法論、實驗數據與研究侷限性
3. 最後於知識庫產出結構化研究筆記，並列出值得延伸追蹤的關鍵參考文獻。
```

### 範例二：多篇論文 L3 跨文獻深度對比
```text
請使用 scholar-skill 啟動 L3 深度研讀任務，對比 papers/ 目錄下這 3 篇同主題論文：
請比較它們在問題定義、核心演算法、評測基準與失效案例上的異同，在知識庫中建立跨論文雙鏈研究網絡與批判性反思報告。
在進入最終論證報告撰寫前，請先輸出分析矩陣向我確認。
```

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian必備skill prompt 實例\|obsidian必備skill prompt 實例]]
- [[Notes/tutor-skills\|tutor-skills]]
- [[wiki/LLM_Wiki_知識庫架構\|LLM_Wiki_知識庫架構]]
