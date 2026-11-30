---
{"dg-publish":true,"created":"2026-11-29T13:18:09.335+08:00","categories":["[[Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Obsidian必備skills]]","permalink":"/Notes/tutor-skills/","dgPassFrontmatter":true,"noteIcon":"","updated":"2026-11-29T13:18:09.335+08:00","dg-note-properties":{"created":"2026-11-29","categories":["[[Categories/Notes]]"],"tags":["obsidian","skills"],"status":"🌱","source":"[[Notes/Obsidian必備skills]]"}}
---


## 本質與定位

`tutor-skills` 是一套專為深度學習打造的 **交互式學習閉環 Agent Skill 系統**，把「輸入學習資料 → 自動建構知識庫 → 主動抽考測驗 → 追蹤學習弱點」串成完整循環，解決傳統讀書筆記「只存不看、看過就忘」的痛點。

## 核心模組

- **`tutor-setup`**：初始化並掃描教材目錄（技術文件、PDF 或開源程式碼倉庫），在專屬的 `StudyVault` 中自動拆分原子化概念筆記、建立雙向連結與 MOC（Map of Content）學習地圖。
- **`tutor`**：啟動一對一交互式家教測驗，依學習進度出題檢驗掌握度，自動記錄學習軌跡並針對答錯的薄弱觀念反覆強化。

## 何時使用

- 想**系統性學會**一門新技術框架、吃透一本專業書籍或讀懂整個開源程式碼庫時。
- 希望在 [[References/ex/Obsidian\|Obsidian]] 中建立「邊讀、邊測、邊修補盲點」的主動學習流程，而不只是被動整理摘要時。
- **與 [[Notes/scholar-skill\|scholar-skill]] 的分工**：偏向「學會並內化既有知識／技術」選 `tutor-skills`；偏向「深度批判與研究多篇學術論文」選 [[Notes/scholar-skill\|scholar-skill]]。

## 怎麼使用

1. **準備素材**：將要學習的 PDF、技術文件或程式碼放進指定來源目錄（如 `resources/`）。
2. **階段一（建庫）**：執行 `/tutor-setup` 或在對話中呼叫 `tutor-setup`，讓 AI 建立 `study-vault/` 學習架構、概念筆記與學習路徑。
3. **階段二（互動測驗）**：每次複習時呼叫 `tutor` 進行一問一答抽考，讓系統追蹤你的掌握度並攻克弱點。

## Prompt 寫法與實戰範例

寫作公式：`指定階段（tutor-setup 或 tutor）` ＋ `教材來源路徑或章節` ＋ `產出範圍（原子筆記／MOC／測驗規則）` ＋ `追蹤要求`。

### 範例一：初始化主題學習庫（tutor-setup）
```text
請執行 tutor-setup：我已在 resources/ 目錄放入了最新的技術文件與範例程式碼。
請深度解析這些資料，在 study-vault/ 建立完整的學習知識庫架構：
1. 拆分為原子化概念筆記並補齊雙向連結
2. 生成一份含學習順序的 MOC 總覽頁
3. 產出對應各章節的核心測驗題庫。
```

### 範例二：啟動一對一互動測驗（tutor）
```text
請啟動 tutor 模式，針對 study-vault/ 中的「核心架構與錯誤處理」章節對我進行互動式抽考：
- 一次只出一道情境題或概念辨析題，等我作答後再給予評分與解析
- 若我答錯或回答不完整，請記錄到弱點追蹤清單，並出 1 題變形題協助我立即補強。
```

## 相關連結

- [[Notes/Obsidian必備skills\|Obsidian必備skills]]
- [[Notes/obsidian必備skill prompt 實例\|obsidian必備skill prompt 實例]]
- [[Notes/scholar-skill\|scholar-skill]]
- [[wiki/LLM_Wiki_知識庫架構\|LLM_Wiki_知識庫架構]]
- [[wiki/AI_與學習科技\|AI_與學習科技]]
