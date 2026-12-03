# 01 12 個月學習 Roadmap 與階段目標

本文件說明整套 12 個月課程的技術演進脈絡、各月之間的依賴關係，以及不同目標職位對應的學習路徑。

---

## 一、全景學習路線圖 (12-Month Roadmap)

```mermaid
flowchart TD
    subgraph Phase1 ["Phase 1：資料查詢與資料庫設計 (M01–M03)"]
        M1["M01：SQL 基礎查詢\nSELECT / JOIN / GROUP BY / Git 起步"] --> M2["M02：SQL 進階分析與效能\nCTE / Window Functions / EXPLAIN ANALYZE / Index"]
        M2 --> P1["Project 1：銷售資料多維度分析"]
        P1 --> M3["M03：資料庫設計與建模\nER 圖 / 3NF 正規化 / Index 原理 / ACID / DDL 約束"]
    end

    subgraph Phase2 ["Phase 2：Python 自動化與資料管線 (M04–M06)"]
        M3 --> M4["M04：Python 基礎與除錯\n資料結構 / 檔案處理 / 例外處理 / Debug"]
        M4 --> M5["M05：Python × Database ETL\n冪等性 / Data Quality / Audit Log / Pytest"]
        M5 --> P2["Project 2：自動化 ETL 管線"]
        P2 --> M6["M06：Pandas 與 API 整合\n資料清洗 / REST API / Retry 防禦機制"]
    end

    subgraph Phase3 ["Phase 3：工程素養與容器環境 (M07)"]
        M6 --> M7["M07：Git / Linux / Docker\n分支協作 / 伺服器操作 / Docker Compose"]
    end

    subgraph Phase4 ["Phase 4：系統整合與後端開發 (M08–M09)"]
        M7 --> M8["M08：旗艦系統整合\n3NF Schema + 去重邏輯 + 整合測試"]
        M8 --> P3["Project 3：B2B 客戶數據系統（旗艦專案）"]
        P3 --> M9["M09：FastAPI 後端開發\nRESTful API / Pydantic 驗證 / TestClient 測試"]
    end

    subgraph Phase5 ["Phase 5：部署上線、調度與 AI 整合 (M10–M12)"]
        M9 --> M10["M10：Docker 進階與雲端部署\n多階段建置 / Secrets 管理 / Healthcheck / 部署"]
        M10 --> M11["M11：自動化調度與 AI 助理\nTrack A: Airflow 排程 / Track B: Text-to-SQL Guardrails"]
        M11 --> P4["Project 4：Production Pipeline / AI SQL Assistant"]
        P4 --> M12["M12：履歷、技術題庫與投遞追蹤\n作品集收斂 / 技術問答 / Funnel 追蹤"]
    end

    style P1 fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style P2 fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style P3 fill:#fff3e0,stroke:#f57c00,stroke-width:3px
    style P4 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
```

---

## 二、五大階段拆解：為什麼學、學完能做什麼

### Phase 1：資料查詢與資料庫設計（Month 01 – Month 03）

| 月份 | 核心主題 | 學習意義與承上啟下關係 | 主要產出 |
| :--- | :--- | :--- | :--- |
| **M01** | **SQL 基礎與環境建置** | 建立關聯式資料庫操作環境（PostgreSQL + DBeaver），掌握「從單表與多表取出正確資料」的能力，並以 `COUNT` / `GROUP BY` 驗證資料筆數不失真。 | 30 題 SQL 實戰、M01 Exit Exam |
| **M02** | **SQL 進階分析與效能入門** | 從「查出資料」進階到「用 SQL 做商業分析與效能排查」。CTE 與 Window Functions 解決分組排名、MoM 成長率、累計計算與 RFM 分群；`EXPLAIN ANALYZE` 與 Index 入門讓你開始看見查詢成本。 | **Project 1**（萬筆銷售分析專案 + 商業報告）、M02 Exit Exam |
| **M03** | **資料庫設計與建模** | M01–M02 都是在使用「別人設計好的表」；M03 轉為「自己設計表結構」。學會 1NF–3NF 正規化、主外鍵與 `CHECK` 約束、B-Tree 索引底層與 ACID 交易，才能看懂 M02 為什麼會走 Seq Scan、並為 M05/M08 的資料入庫打好地基。 | B2B 關聯式 ER 圖與 DDL 腳本、M03 Exit Exam（Schema Review） |

---

### Phase 2：Python 自動化與資料管線（Month 04 – Month 06）

| 月份 | 核心主題 | 學習意義與承上啟下關係 | 主要產出 |
| :--- | :--- | :--- | :--- |
| **M04** | **Python 基礎與實用工具** | 補足程式語言基礎（型別、迴圈、函式、檔案 I/O、例外處理與除錯），能寫出處理本機檔案與表格的自動化腳本。 | 實用自動化腳本、M04 Debug Lab |
| **M05** | **Python × Database ETL** | 將 M03 的資料庫與 M04 的 Python 串接，建立自動化 ETL 管線，並導入工程必備的 **冪等性（Idempotency）、Data Quality 檢查與 Audit Log**。 | **Project 2**（含 Pytest 測試的 ETL 管線）、M05 Exit Exam |
| **M06** | **Pandas 與 API 資料處理** | 處理結構更複雜的髒資料（Pandas）與外部資料源（REST API），練習針對 404 / 429 / 500 / Timeout 設計重試與退避機制。 | API 資料擷取管線、M06 API Failure Lab |

---

### Phase 3：工程素養與容器環境（Month 07）

| 月份 | 核心主題 | 學習意義與承上啟下關係 | 主要產出 |
| :--- | :--- | :--- | :--- |
| **M07** | **Git / Linux / Docker** | 從「本機寫腳本」跨入「團隊協作與可重現環境」。掌握 Git 分支工作流、Linux 基礎指令與 Docker Compose，解決「在我的電腦可以跑、換台電腦就壞掉」的問題。 | 規範化 GitHub Repo、M07 Docker Lab |

---

### Phase 4：系統整合與後端開發（Month 08 – Month 09）

| 月份 | 核心主題 | 學習意義與承上啟下關係 | 主要產出 |
| :--- | :--- | :--- | :--- |
| **M08** | **旗艦主力專案整合** | 將 M01–M07 的 SQL、3NF Schema、去重演算法、ETL 清洗與整合測試組裝為完整的端到端系統。 | **Project 3**（B2B 客戶數據系統） |
| **M09** | **FastAPI 後端開發** | 為 M08 的資料系統加上標準 HTTP API 介面，使用 Pydantic 做輸入輸出契約驗證，並以 `TestClient` 完成自動化 API 測試。 | FastAPI 服務與 Swagger 文件、M09 Exit Exam |

---

### Phase 5：部署上線、調度與 AI 整合（Month 10 – Month 12）

| 月份 | 核心主題 | 學習意義與承上啟下關係 | 主要產出 |
| :--- | :--- | :--- | :--- |
| **M10** | **Docker 進階與雲端部署** | 完成多階段建置、環境變數與 Secrets 隔離、Healthcheck 與雲端上線，讓專案成為可公開存取的服務。 | 可運作的線上服務與部署檢核表 |
| **M11** | **自動化調度與 AI 應用** | **Track A**：使用調度排程思維管理資料管線；**Track B**：建立具備 AST 語法校驗與唯讀權限防護的 Text-to-SQL 智慧查詢助理。 | **Project 4**（Pipeline / AI SQL Assistant） |
| **M12** | **履歷整理與技術複盤** | 將 M01–M11 的成果收斂為履歷、系統架構講解與 50 題技術問答覆盤，建立投遞與面試追蹤表。 | 中英文履歷、技術問答筆記、投遞追蹤表 |

---

## 三、四大主力專案總覽

| 專案 | 所屬月份 | 核心技術組合 | 解決的問題 |
| :--- | :---: | :--- | :--- |
| **Project 1：銷售資料多維度分析** | M02 | PostgreSQL、CTE、Window Functions、Index | 從萬筆銷售明細產出 MoM、Top N 與 RFM 客戶分群分析報告 |
| **Project 2：企業級自動化 ETL 管線** | M05 | Python、PostgreSQL、Pytest、Logging | 將重複手動整理資料轉為可重跑（冪等）、有品質閘門的自動入庫流程 |
| **Project 3：B2B 客戶數據系統（旗艦）** | M08–M10 | 3NF Schema、去重演算法、FastAPI、Docker | 整合資料清洗、關聯式儲存、API 服務與容器化部署的完整系統 |
| **Project 4：Production Pipeline / AI 助理** | M11 | 排程調度 / LLM + SQL Guardrails | 自動化定時執行管線，或提供受安全護欄保護的自然語言查數介面 |

---

## 四、目標職位與模組權重對照

不需要全部 12 個月都完成才能對應特定職缺；可依目標職位調整學習重心與投遞時機：

| 目標職位 | 核心模組路徑 | 最早可啟動投遞節點 |
| :--- | :--- | :--- |
| **Data Analyst (資料分析師)** | M01 ➜ M02 (Project 1) ➜ M03 ➜ M06 ➜ M12 | 完成 M03–M06 後 |
| **Data Automation Engineer** | M01 ➜ M02 ➜ M04 ➜ M05 (Project 2) ➜ M06 ➜ M07 ➜ M12 | 完成 M06–M07 後 |
| **Junior Data Engineer（主線）** | M01 ➜ M02 ➜ M03 ➜ M04 ➜ M05 ➜ M06 ➜ M07 ➜ M08 (Project 3) ➜ M10 ➜ M11 ➜ M12 | 完成 M08 旗艦專案後 |
| **Junior Backend Engineer** | M01 ➜ M03 ➜ M04 ➜ M07 ➜ M08 ➜ M09 ➜ M10 ➜ M12 | 完成 M09 FastAPI 後 |

---

## 🔗 章節導航

- **下一篇**：[02_學習節奏與實作方法論.md](./02_學習節奏與實作方法論.md)
- **能力驗收**：[03_能力評測與通關檢核制度.md](./03_能力評測與通關檢核制度.md)
- **回到導讀目錄**：[00 課程規劃與學習導讀](./README.md)
