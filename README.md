# Customer Support SQL Analytics

![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Window_Functions_%7C_CTEs-00758F?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Customer_Support_Operations-2EA44F?style=flat-square)

An end-to-end **MySQL** analytics project modeling customer chat support operations across **15 agents**, **100 customers**, and **1,200 interactions**. Designed to translate real-world contact center KPIs—queue wait time, handle duration, First Contact Resolution (FCR), SLA compliance, CSAT, and 24-hour repeat contacts—into structured operational reporting.

---

## Table of Contents
- [Business Objectives](#business-objectives)
- [Database Schema & ER Diagram](#database-schema--er-diagram)
- [Analytical Tasks & SQL Techniques](#analytical-tasks--sql-techniques)
- [Project Scope & Limitations](#project-scope--limitations)
- [Quick Start](#quick-start)

---

## Business Objectives

Support operations leadership needs visibility into whether queue delays stem from staffing gaps or complex issue types. This project answers six core operational questions:

| # | Analysis Area | Core Business Question | Primary KPIs |
| :- | :--- | :--- | :--- |
| **1** | **Shift Efficiency** | How do workload and experience compare across Morning, Evening, and Night shifts? | `total_chats`, `avg_wait_seconds`, `avg_handle_minutes`, `avg_csat` |
| **2** | **Topic Friction** | Which contact topics drive the highest escalations and lowest resolution rates? | `resolution_rate_pct`, `total_resolved`, `total_escalated` |
| **3** | **Agent Scorecards** | How does each agent perform relative to peers on the same shift? | `total_chats_handled`, `avg_csat`, `shift_csat_rank` |
| **4** | **Repeat Contacts** | Which customers initiate a follow-up chat within 24 hours of a previous session ending? | `hours_since_last_chat` (`<= 24 hrs`) |
| **5** | **SLA Tier Impact** | Are `Enterprise` or `Pro` accounts breaching the 120-second queue SLA? | `breached_chats`, `breach_rate_pct`, `avg_wait_seconds` |
| **6** | **Hourly Heatmap** | Which hours of the day experience `Peak`, `Moderate`, or `Low` arrival volume? | `chat_hour` (`0–23`), `volume_category`, `avg_wait_seconds` |

---

## Database Schema & ER Diagram

The `support_analytics` database uses a star-inspired relational layout with two dimension tables (`agents`, `customers`) and one central fact table (`chat_interactions`) at the grain of **one row per chat session**.

```text
+---------------------------+          +---------------------------------------+
|          agents           |          |           chat_interactions           |
+---------------------------+          +---------------------------------------+
| PK | agent_id     | INT   |<---+ +-->| PK | chat_id            | INT         |
|    | agent_name   | VCHAR |    | |   | FK | customer_id        | INT         |
|    | tier         | ENUM  |    +-|---+ FK | agent_id           | INT         |
|    | shift        | ENUM  |      |   |    | chat_start_time    | DATETIME    |
|    | hire_date    | DATE  |      |   |    | chat_end_time      | DATETIME    |
+---------------------------+      |   |    | wait_time_seconds  | INT         |
                                   |   |    | topic              | VARCHAR     |
+---------------------------+      |   |    | resolution_status  | ENUM        |
|         customers         |      |   |    | csat_score         | INT (NULL)  |
+---------------------------+      |   +---------------------------------------+
| PK | customer_id  | INT   |<-----+
|    | customer_name| VCHAR |
|    | email        | VCHAR |
|    | account_tier | ENUM  |
|    | signup_date  | DATE  |
+---------------------------+
```

<details>
<summary><strong>View Table Definitions & Cardinality Details</strong></summary>

* **`agents` -> `chat_interactions` (`1 : Many`):** Links each chat to the handling agent's `tier` (`Tier 1`–`Tier 3`) and `shift` (`Morning`, `Evening`, `Night`).
* **`customers` -> `chat_interactions` (`1 : Many`):** Links each chat to the customer's `account_tier` (`Free`, `Pro`, `Enterprise`) and tracks repeat sessions per customer.
* **`chat_interactions`:** Central fact table capturing timestamps, queue `wait_time_seconds`, `topic`, `resolution_status` (`Resolved`, `Escalated`, `Unresolved`), and nullable `csat_score` (`1–5`).

</details>

---

## Analytical Tasks & SQL Techniques

| SQL Concept | Implementation in Project | Purpose |
| :--- | :--- | :--- |
| **Window Functions** | `LAG(chat_end_time) OVER (PARTITION BY customer_id ORDER BY chat_start_time)` | Measures elapsed hours between consecutive chats per customer (Task 4). |
| **Partitioned Ranking** | `ROW_NUMBER() OVER (PARTITION BY shift ORDER BY avg_csat DESC)` | Ranks agents strictly against peers working the same shift (Task 3). |
| **Conditional Aggregation** | `SUM(CASE WHEN resolution_status = 'Resolved' THEN 1 ELSE 0 END)` | Computes resolved, escalated, and SLA-breached counts in a single scan (Tasks 2 & 5). |
| **Defensive Joins & Nulls** | `LEFT JOIN` from dimensions + `NULLIF(total_chats, 0)` | Preserves zero-activity records and prevents division-by-zero errors. |
| **Recursive CTEs** | `WITH RECURSIVE seq AS (...)` | Generates 100 customers and 1,200 interactions natively without external CSVs. |

---

## Project Scope & Limitations

> **Note on Synthetic Data:** All 1,200 interaction rows are generated programmatically in MySQL using `RAND()` across March 2026 to make the repository self-contained and reproducible.

* **Uniform Distribution:** Wait times (`20–450s`), topics, and resolution outcomes (`~70%` Resolved, `~18%` Escalated, `~12%` Unresolved) follow uniform random probabilities rather than real-world peak-hour surges or topic-specific bottlenecks. Query outputs validate analytical accuracy rather than empirical trends.
* **Overlapping Session Windows:** Because `chat_start_time` is randomized per row, a customer may occasionally have two simulated sessions overlap (`chat_start_time < previous_chat_end_time`), yielding negative elapsed intervals unless filtered with `hours_since_last_chat >= 0`.
* **Random Agent Routing:** Chats are distributed uniformly across all 15 agents rather than routing complex escalations strictly to `Tier 2` or `Tier 3` specialists.

---

## Quick Start

1. **Create Schema:** Run `01_schema.sql` to initialize the `support_analytics` database and tables.
2. **Load Synthetic Data:** Run `02_data_population.sql` to insert 15 agents, 100 customers, and 1,200 interactions.
3. **Execute Analysis:** Run `03_analysis_queries.sql` in **MySQL 8.0+** (required for window functions and recursive CTEs).
