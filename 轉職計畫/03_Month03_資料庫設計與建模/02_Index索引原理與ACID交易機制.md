# 02 Index 索引原理與 ACID 交易機制（做中學版）

> **本關目標**：體驗兩件資料庫最核心的保護機制——用交易（Transaction）反悔撤回操作，以及搞懂複合索引的欄位順序。

---

## Quest 1：用 `BEGIN / ROLLBACK` 體驗資料庫的「Ctrl + Z」（10 分鐘）

- **💡 1 分鐘常識**：在關聯式資料庫裡，交易（Transaction）保證一組動作 **「要嘛全部成功，要嘛全部取消（ACID 原子性）」**。在測試危險的 `UPDATE` 或 `DELETE` 前，先寫 `BEGIN;` 就能隨時反悔。
- **⚡ 馬上動手**（在 `b2b_m3_design` 執行）：
```sql
-- 1. 先看看原本有幾筆產品
SELECT COUNT(*) FROM m3_products;

-- 2. 開啟交易並故意刪光產品（別怕！）
BEGIN;
DELETE FROM m3_order_items;
DELETE FROM m3_products;
SELECT COUNT(*) AS 刪除後數量 FROM m3_products;
```
- **👀 第一步回饋**：你會看到 `刪除後數量` 變成 `0`！
- **⚡ 步驟 2：按下 Ctrl + Z（執行 `ROLLBACK;`）**：
```sql
ROLLBACK;
SELECT COUNT(*) AS 撤回後數量 FROM m3_products;
```
- **👀 第二步回饋**：資料全部回來了！只有執行 `COMMIT;` 才會真正存檔。
- [ ] **Quest 1 過關**

---

## Quest 2：複合索引的「最左前綴原則」（10 分鐘）

- **💡 1 分鐘常識**：如果你建了一個複合索引 `ON m3_orders (customer_id, order_date)`，就像一本電話簿「先按姓氏排，再按名字排」：
  - 只查 `customer_id` ✅ **用得到索引**
  - 查 `customer_id` + `order_date` ✅ **用得到索引**
  - **只查 `order_date`** ❌ **用不到這個索引**（就像不知道姓氏只查名字，只能整本翻完！）
- **⚡ 馬上動手**：
```sql
EXPLAIN ANALYZE
SELECT * FROM m3_orders WHERE customer_id = 1 AND order_date >= '2024-01-01';
```
- **👀 立即回饋**：觀察執行計畫的掃描方式與耗時；未來建複合索引時，永遠把「最常單獨出現在 `WHERE` 的欄位」放最左邊。
- [ ] **Quest 2 過關**（前往 👉 [03_PostgreSQL_DDL_DML與管理實務.md](./03_PostgreSQL_DDL_DML與管理實務.md)）
