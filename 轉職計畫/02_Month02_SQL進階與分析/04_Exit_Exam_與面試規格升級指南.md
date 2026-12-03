# 04 Month 02 做中學驗收（3 個實戰小任務）

> **說明**：這不是閉卷考試，也不用背誦八股。只要能針對 [Project 1](./Project_01_銷售資料多維度分析專案/README.md) 的 `proj1_*` 資料表（或 `b2b_m2_learning`），在 DBeaver 跑出這 3 個成果就算過關！

---

## 驗收任務 1：跑通萬筆資料專案
1. 在 DBeaver 開啟 [`Project_01_銷售資料多維度分析專案/schema.sql`](./Project_01_銷售資料多維度分析專案/schema.sql)，按 `Alt + X` 建表並生成 10,000+ 筆銷售資料。
2. 執行 `SELECT COUNT(*) FROM proj1_orders;` 確認筆數大於 10,000。
- [ ] **任務 1 完成**

---

## 驗收任務 2：跑出每月營收與 MoM 成長率
使用 `DATE_TRUNC('month', order_date)` + `LAG()`，算出 `proj1_orders` 每月的總營收與月增率（%）。
- **卡關提示**：參考 [`02_Window_Functions全解析.md`](./02_Window_Functions全解析.md) 的 Quest 4，或直接對照 [`analysis_queries.sql`](./Project_01_銷售資料多維度分析專案/analysis_queries.sql) 跑跑看並看懂每一行在做什麼。
- [ ] **任務 2 完成**

---

## 驗收任務 3：做一次 Index 加速前後對照
對 `proj1_orders` 的某個常用篩選欄位（如 `order_date` 或 `status`）執行：
1. 加索引前跑一次 `EXPLAIN ANALYZE` 記下 `Execution Time`。
2. 建索引後再跑一次 `EXPLAIN ANALYZE` 觀察差異。
- [ ] **任務 3 完成**

---

## 🎉 Month 02 通關！

完成以上 3 步，你已經具備「看懂商業指標 + 排查慢查詢」的實戰手感。  
👉 下一站：去 Month 03 玩「故意把爛資料庫搞壞，再親手救回來」的實驗：[Month 03｜資料庫設計與建模](../03_Month03_資料庫設計與建模/README.md)
