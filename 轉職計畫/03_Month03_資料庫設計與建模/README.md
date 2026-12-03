# Month 03｜資料庫設計與建模：破壞與重建做中學

> **本關目標**：先親手對一張「沒設防的爛表」塞進各種髒資料看它怎麼壞掉，再用 **正規化 + 約束 + 索引 + 交易** 親眼看到 PostgreSQL 自動幫你擋下所有錯誤。

---

## 🗺️ 闖關進度條（每關 15–20 分鐘）

- [ ] **關卡 1**：[01_關聯式資料庫設計規範與正規化.md](./01_關聯式資料庫設計規範與正規化.md) — 親手塞髒資料搞壞爛表，再看懂 1NF/2NF/3NF 怎麼拆表
- [ ] **關卡 2**：[02_Index索引原理與ACID交易機制.md](./02_Index索引原理與ACID交易機制.md) — 用 `BEGIN / ROLLBACK` 體驗「反悔撤回資料」，與複合索引順序實驗
- [ ] **關卡 3**：[03_PostgreSQL_DDL_DML與管理實務.md](./03_PostgreSQL_DDL_DML與管理實務.md) — 親手加上 `CHECK` / `FOREIGN KEY` 防線與 `ON CONFLICT` 更新
- [ ] **關卡 4**：[Milestone 關聯式架構](./Milestone_B2B關聯式資料庫設計/README.md) ＋ [04_Schema防呆挑戰](./04_Exit_Exam_Schema_Review_Challenge.md) — 跑通完整 6 張表並測試防呆機制

---

## ⚡ 1 分鐘環境準備（DBeaver）

1. 在 DBeaver 建立資料庫 **`b2b_m3_design`**。
2. 連線到 `b2b_m3_design`，準備好 [`database/`](./database/) 資料夾裡的兩份 SQL：
   - `01_b2b_m3_bad_schema.sql`（故意寫爛的大寬表）
   - `02_b2b_m3_refactored_schema.sql`（拆好並加滿防呆的標準版）

> **🔋 低電量提醒**：這關最爽的部分就是「故意輸入錯的資料看 PostgreSQL 報錯攔截你」。精神累的時候，只跑通關卡 1 的「塞髒資料對比實驗」就很有收穫。

---

## 🔗 學習導航

- **路線總覽**：[00_本月學習計畫與目標.md](./00_本月學習計畫與目標.md)
- **下一站**：[Month 04｜Python 基礎與實用工具](../04_Month04_Python基礎與實用工具/README.md)
