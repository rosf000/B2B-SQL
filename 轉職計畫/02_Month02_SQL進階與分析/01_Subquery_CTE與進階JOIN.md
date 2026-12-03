# 01 Subquery、CTE 與進階 JOIN（微任務版）

> **本關目標**：學會把寫在一起會頭暈的長 SQL，用 `WITH ... AS` 拆成一塊一塊的小積木。

---

## Quest 1：子查詢（先算出一個門檻，再拿來篩選）

- **💡 1 分鐘常識**：想知道「哪些訂單高於平均客單價」，你必須先算出平均數，再拿這個數字去過濾。把這兩步合在一起寫就是 **純量子查詢（Scalar Subquery）**。
- **⚡ 馬上動手**（在 `b2b_m2_learning` 執行）：
```sql
SELECT order_number, total_amount
FROM orders
WHERE status = 'COMPLETED'
  AND total_amount > (SELECT AVG(total_amount) FROM orders WHERE status = 'COMPLETED')
ORDER BY total_amount DESC
LIMIT 10;
```
- **👀 立即回饋**：畫面會列出金額高於平均值的訂單；如果把 `>` 改成 `<`，就會看到低於平均的訂單。
- [ ] **Quest 1 過關**

---

## Quest 2：用 CTE（`WITH ... AS`）把 SQL 拆成兩步

- **💡 1 分鐘常識**：子查詢包超過兩層就會像括號地獄。**CTE（Common Table Expression）** 讓你先幫中繼結果取名字，像寫筆記一樣由上往下讀。
- **⚡ 馬上動手**：
```sql
WITH customer_totals AS (
    -- 第一步：先算出每位客戶的總消費
    SELECT customer_id, SUM(total_amount) AS total_spent
    FROM orders
    WHERE status = 'COMPLETED'
    GROUP BY customer_id
)
-- 第二步：直接拿上面的結果來關聯公司名稱
SELECT c.company_name, c.industry, ct.total_spent
FROM customer_totals ct
JOIN customers c ON ct.customer_id = c.customer_id
ORDER BY ct.total_spent DESC
LIMIT 10;
```
- **👀 立即回饋**：前 10 名消費最高客戶一目了然。
- **✏️ 改一行試試**：在第二步加上 `WHERE c.industry = '半導體'`（或你資料裡有的產業），看看單一產業的排名。
- [ ] **Quest 2 過關**

---

## Quest 3：兩段式 CTE（算完個別數字，再跟全體平均比）

- **💡 1 分鐘常識**：CTE 可以用逗號 `,` 連續寫好幾段，後面的 CTE 可以直接用前面算出來的表。
- **⚡ 馬上動手**：
```sql
WITH customer_totals AS (
    SELECT customer_id, SUM(total_amount) AS total_spent
    FROM orders
    WHERE status = 'COMPLETED'
    GROUP BY customer_id
),
avg_benchmark AS (
    SELECT AVG(total_spent) AS avg_spent FROM customer_totals
)
SELECT c.company_name,
       ct.total_spent,
       ROUND(ab.avg_spent, 0) AS 全體平均,
       ROUND(ct.total_spent - ab.avg_spent, 0) AS 差額
FROM customer_totals ct
CROSS JOIN avg_benchmark ab
JOIN customers c ON ct.customer_id = c.customer_id
ORDER BY 差額 DESC
LIMIT 10;
```
- **👀 立即回饋**：你會看到每位客戶跟全體平均比起來「多買了多少錢」或「少了多少錢」。
- [ ] **Quest 3 過關**（前往 👉 [02_Window_Functions全解析.md](./02_Window_Functions全解析.md)）
