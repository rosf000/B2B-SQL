# 02 Window Functions 視窗函數（微任務版）

> **本關目標**：學會「不把資料壓縮成一列，就能直接做排名、分群、算月增率」的 SQL 神器。

---

## Quest 1：看懂 `OVER()` 跟 `GROUP BY` 哪裡不同

- **💡 1 分鐘常識**：`GROUP BY` 會把 10 筆訂單壓成 1 列；**`OVER()` 會保留原本的每一筆訂單，只在旁邊多貼一欄統計數字**。
- **⚡ 馬上動手**：
```sql
SELECT order_number,
       customer_id,
       total_amount,
       SUM(total_amount) OVER (PARTITION BY customer_id) AS 該客戶累積總消費
FROM orders
WHERE status = 'COMPLETED'
LIMIT 15;
```
- **👀 立即回饋**：同一位 `customer_id` 的每一筆訂單都還在，但右邊多出了他的「總消費」可以對照。
- [ ] **Quest 1 過關**

---

## Quest 2：面試最愛考的分組 Top 3（`ROW_NUMBER()`）

- **💡 1 分鐘常識**：`ROW_NUMBER() OVER (PARTITION BY 產業 ORDER BY 金額 DESC)` 會幫每個產業獨立從 1 開始編號；外面包一層篩 `WHERE rn <= 3` 就拿到各組前三名。
- **⚡ 馬上動手**：
```sql
WITH ranked_customers AS (
    SELECT c.industry,
           c.company_name,
           SUM(o.total_amount) AS total_spent,
           ROW_NUMBER() OVER (
               PARTITION BY c.industry
               ORDER BY SUM(o.total_amount) DESC
           ) AS rn
    FROM customers c
    JOIN orders o ON c.customer_id = o.customer_id
    WHERE o.status = 'COMPLETED'
    GROUP BY c.industry, c.customer_id, c.company_name
)
SELECT industry, rn AS 排名, company_name, total_spent
FROM ranked_customers
WHERE rn <= 3
ORDER BY industry, rn;
```
- **👀 立即回饋**：每個產業都會整齊列出第 1、2、3 名。
- **✏️ 改一行試試**：把 `ROW_NUMBER()` 換成 `DENSE_RANK()`，理解「同分時排名會不會跳號」。
- [ ] **Quest 2 過關**

---

## Quest 3：一秒把客戶切成 4 個等級（`NTILE(4)`）

- **💡 1 分鐘常識**：做 RFM 分析時，常要把客戶依消費金額均分成 4 群（1=低價值 ～ 4=VIP）。`NTILE(4)` 一行就幫你分好。
- **⚡ 馬上動手**：
```sql
WITH customer_spend AS (
    SELECT customer_id, SUM(total_amount) AS total_spent
    FROM orders
    WHERE status = 'COMPLETED'
    GROUP BY customer_id
)
SELECT customer_id,
       total_spent,
       NTILE(4) OVER (ORDER BY total_spent ASC) AS 消費等級
FROM customer_spend
ORDER BY total_spent DESC;
```
- **👀 立即回饋**：金額最高的約前 25% 客戶會被標為 `4`，最低的 25% 為 `1`。
- [ ] **Quest 3 過關**

---

## Quest 4：算月增率 MoM（`LAG()` 抓上個月的數字）

- **💡 1 分鐘常識**：以前算「本月比上月成長多少 %」要自己 JOIN 上個月；用 `LAG(欄位, 1) OVER (ORDER BY 月份)` 可以直接把上一列的數字拉到同一列相減。
- **⚡ 馬上動手**：
```sql
WITH monthly_rev AS (
    SELECT DATE_TRUNC('month', order_date)::date AS month_start,
           SUM(total_amount) AS revenue
    FROM orders
    WHERE status = 'COMPLETED'
    GROUP BY 1
)
SELECT month_start,
       revenue AS 本月營收,
       LAG(revenue) OVER (ORDER BY month_start) AS 上月營收,
       ROUND(
           (revenue - LAG(revenue) OVER (ORDER BY month_start))
           / NULLIF(LAG(revenue) OVER (ORDER BY month_start), 0) * 100,
           2
       ) AS 月增率_百分比
FROM monthly_rev
ORDER BY month_start;
```
- **👀 立即回饋**：第一個月的「上月營收」會是 `NULL`，第二個月開始會直接算出正負成長百分比。
- [ ] **Quest 4 過關**（前往 👉 [03_日期字串處理與效能優化入門.md](./03_日期字串處理與效能優化入門.md)）
