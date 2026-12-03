# Month 02｜SQL 進階與分析：微任務做中學地圖

> **本關目標**：不背長講義、不寫枯燥題庫。透過 4 個短關卡直接上手 **CTE、Window Functions、日期/字串清理、Index 加速**，最後跑通 **10,000+ 筆銷售分析專案（Project 1）**。

---

## 🗺️ 闖關進度條（每關 3–4 個 15 分鐘小任務）

- [ ] **關卡 1**：[01_Subquery_CTE與進階JOIN.md](./01_Subquery_CTE與進階JOIN.md) — 把巢狀 SQL 拆成樂高積木（CTE）
- [ ] **關卡 2**：[02_Window_Functions全解析.md](./02_Window_Functions全解析.md) — 保留明細直接排名、算月增率（MoM）
- [ ] **關卡 3**：[03_日期字串處理與效能優化入門.md](./03_日期字串處理與效能優化入門.md) — 補齊空白月份 + 親眼看 `CREATE INDEX` 讓查詢變快
- [ ] **關卡 4**：[Project 1 銷售資料分析](./Project_01_銷售資料多維度分析專案/README.md) ＋ [04_實戰驗收任務](./04_Exit_Exam_與面試規格升級指南.md) — 跑通萬筆資料，看到商業數字

---

## ⚡ 1 分鐘環境準備（DBeaver）

1. 在 DBeaver 建立資料庫 **`b2b_m2_learning`**（或沿用練習庫）。
2. 打開 [`data/b2b_m2_window_seed.sql`](./data/b2b_m2_window_seed.sql)，按 **`Alt + X`** 執行匯入測試資料。
3. 看到 `salespeople`、`customers`、`products`、`orders`、`order_items` 出現，即可開始闖關！

> **🔋 低電量提醒**：如果今天精神不好，**只跑通每節的「馬上動手」SQL 並看懂結果**就算完成，不用強迫自己寫進階改寫。

---

## 🔗 學習導航

- **每日節奏**：[00_本月學習計畫與目標.md](./00_本月學習計畫與目標.md)
- **下一關**：[Month 03｜資料庫設計與建模](../03_Month03_資料庫設計與建模/README.md)
