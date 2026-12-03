# 04 Month 03 做中學驗收：Schema 抓漏挑戰

> **說明**：這不是背誦考試。你只要能從問題設計中一眼看出「哪裡會讓髒資料漏進來」，並跑通 Milestone 的標準資料庫就算過關！

---

## 驗收任務 1：跑通 6 張表的生產級架構
1. 在 DBeaver 開啟 [`Milestone_B2B關聯式資料庫設計/ddl_schema.sql`](./Milestone_B2B關聯式資料庫設計/ddl_schema.sql)，按 `Alt + X` 建表。
2. 再執行 [`Milestone_B2B關聯式資料庫設計/seed_data.sql`](./Milestone_B2B關聯式資料庫設計/seed_data.sql) 灌入測試資料。
3. 打開 [`Milestone_B2B關聯式資料庫設計/er_diagram.mermaid`](./Milestone_B2B關聯式資料庫設計/er_diagram.mermaid) 看一眼 6 張表的關聯圖。
- [ ] **任務 1 完成**

---

## 驗收任務 2：抓出這段問題 SQL 的 4 個漏洞（不用寫程式，用看的就行）

假設有人交給你下面這張建表語法，請指出 **至少 4 個地雷**：

```sql
CREATE TABLE bad_orders (
    order_id INT,
    order_date VARCHAR(20),
    customer_name VARCHAR(100),
    customer_phone VARCHAR(20),
    total_amount FLOAT,
    status VARCHAR(20)
);
```

<details>
<summary>👀 點此展開核對答案（即時回饋）</summary>

1. **缺少 `PRIMARY KEY`**：`order_id` 可能重複或為 `NULL`。
2. **日期用 `VARCHAR(20)`**：無法正確做時間排序與 `DATE_TRUNC` 計算，應改用 `DATE`。
3. **金額用 `FLOAT`**：會有浮點數精度誤差，應改用 `NUMERIC(12, 2)`。
4. **客戶資訊混進訂單表（違反 2NF）**：`customer_name`、`customer_phone` 應拆到獨立的 `customers` 表，訂單表只留 `customer_id` 外鍵。
5. **缺少 `CHECK` 與 `NOT NULL` 約束**：`status` 可以隨便填亂碼，且 `total_amount` 可以存負數。

</details>

- [ ] **任務 2 完成**

---

## 🎉 Month 03 通關！

到這裡，你已經打通了 SQL 查詢、商業分析、效能索引與資料庫設計的完整地基。  
👉 下一站，換換口味進入 **寫程式自動處理檔案** 的世界：[Month 04｜Python 基礎與實用工具](../04_Month04_Python基礎與實用工具/README.md)
