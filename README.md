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
