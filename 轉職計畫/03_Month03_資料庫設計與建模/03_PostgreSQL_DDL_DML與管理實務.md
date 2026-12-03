# 03 PostgreSQL DDL、DML 與防呆實務（做中學版）

> **本關目標**：學會設計資料表時最實用的 3 個防呆武器：`CHECK` 約束、`ON DELETE` 保護，以及重跑不會炸掉的 `UPSERT`。

---

## Quest 1：用 `CHECK` 與 `NUMERIC` 擋住不合理數值（10 分鐘）

- **💡 1 分鐘常識**：
  - 金額永遠用 **`NUMERIC(12, 2)`**，不要用 `FLOAT`（`FLOAT` 會有 `0.1 + 0.2 != 0.3` 的小數誤差）。
  - 數量、價格加上 **`CHECK (quantity > 0)`**，讓負數連寫進資料庫的機會都沒有。
- **⚡ 馬上動手**（試著對 `m3_order_items` 塞入數量 `-5`）：
```sql
INSERT INTO m3_order_items (order_id, product_id, quantity, unit_price, subtotal)
VALUES (1, 1, -5, 100.00, -500.00);
```
- **👀 立即回饋**：PostgreSQL 立刻跳出 `violates check constraint` 擋住負數訂單，這就是你在保護財務數字的第一道防線。
- [ ] **Quest 1 過關**

---

## Quest 2：用 `UPSERT` 做到「有就更新、沒有就新增」（15 分鐘）

- **💡 1 分鐘常識**：後面 Month 05 寫 Python ETL 重複匯入資料時，最怕遇到「主鍵重複報錯」。PostgreSQL 的 **`ON CONFLICT ... DO UPDATE`** 可以讓同一段 SQL 連跑 10 次都不會炸掉（這叫**冪等性**）。
- **⚡ 馬上動手**：
```sql
INSERT INTO m3_products (product_code, product_name, category, unit_price, cost_price)
VALUES ('SKU-TEST-99', '測試雲端授權', 'Software', 1200.00, 600.00)
ON CONFLICT (product_code)
DO UPDATE SET
    unit_price = EXCLUDED.unit_price,
    updated_at = CURRENT_TIMESTAMP;

SELECT product_code, product_name, unit_price FROM m3_products WHERE product_code = 'SKU-TEST-99';
```
- **👀 立即回饋**：把上面的 `INSERT` **連續執行兩次**（甚至把 `1200.00` 改成 `1500.00` 再跑一次），不會報錯，而且價格會自動更新成最新的 `1500.00`！
- [ ] **Quest 2 過關**（前往 👉 [Milestone 關聯式架構](./Milestone_B2B關聯式資料庫設計/README.md) 與 [04_Schema防呆挑戰](./04_Exit_Exam_Schema_Review_Challenge.md)）
