Customer Support SQL Analytics
An end-to-end MySQL analytics project modeling customer chat support operations across 15 agents, 100 customers, and 1,200 support interactions. Built to translate real-world contact center KPIs—queue wait times, handle duration, First Contact Resolution (FCR), SLA compliance, CSAT, and repeat contacts—into actionable operational reporting.

Business Problem & Objectives
Support operations teams need visibility into where customer friction occurs and whether delays stem from staffing gaps or complex issue types. This project answers six core operational questions:

Shift Performance & Efficiency: Compare chat volume, average queue wait time, average handle time, and CSAT across Morning, Evening, and Night shifts.

Topic Friction & Escalations: Measure resolution and escalation rates by contact topic (Billing, Account Access, Bug Report, Subscription, Technical Issue).

Agent Performance Scorecards: Rank agents within their respective shifts by average CSAT alongside total chat volume.

24-Hour Repeat Contact Detection: Flag consecutive interactions from the same customer occurring within 24 hours of a previous chat ending.

SLA Breach Impact by Account Tier: Track queue wait times exceeding the 120-second SLA threshold across Free, Pro, and Enterprise customers.

Hourly Arrival Heatmap: Categorize hourly chat volume (Peak, Moderate, Low) alongside average wait times to support workforce scheduling.

Database Schema
The support_analytics database follows a star-inspired relational design with two dimension tables (agents, customers) and one central fact table (chat_interactions):

agents: Stores agent_id (PK), agent_name, tier (Tier 1–Tier 3), shift (Morning, Evening, Night), and hire_date.

customers: Stores customer_id (PK), customer_name, email, account_tier (Free, Pro, Enterprise), and signup_date.

chat_interactions: Stores chat_id (PK), customer_id (FK), agent_id (FK), chat_start_time, chat_end_time, wait_time_seconds, topic, resolution_status (Resolved, Escalated, Unresolved), and csat_score (1–5, nullable for unrated chats).

SQL Techniques Demonstrated
Window Functions: LAG() with PARTITION BY customer_id ORDER BY chat_start_time to calculate elapsed hours between consecutive customer chats; ROW_NUMBER() with PARTITION BY shift for intra-shift agent rankings.

Conditional Aggregation: SUM(CASE WHEN ... THEN 1 ELSE 0 END) to compute resolution counts, escalation counts, and SLA breaches in a single table scan.

Defensive SQL & Null Handling: NULLIF() to prevent division-by-zero errors in rate calculations, LEFT JOINs from dimension tables to retain zero-activity records, and natural AVG() exclusion of NULL CSAT ratings.

Common Table Expressions (CTEs) & Recursive Generation: Multi-step analytical CTEs for clean metric separation, plus recursive CTEs (WITH RECURSIVE) to generate reproducible customer and interaction records without external CSV dependencies.

Project Scope & Limitations
Synthetic Uniform Data Distribution: All 1,200 interaction records are generated programmatically using RAND() across March 2026. Because timestamps, topics, wait times (20–450s), and resolution probabilities (~70% Resolved, ~18% Escalated, ~12% Unresolved) are uniformly distributed, query outputs validate SQL logic and aggregation accuracy rather than reflecting real-world seasonal spikes or topic-specific bottlenecks.

Overlapping Session Timestamps in Repeat-Contact Logic: Because random start timestamps are generated independently per row, a single customer may occasionally have two simulated chats whose active windows overlap (chat_start_time < previous_chat_end_time), producing negative elapsed intervals unless filtered with hours_since_last_chat >= 0.

Simplified Agent-to-Topic Routing: Interactions are assigned randomly across all agents rather than routing complex escalations strictly to Tier 2 or Tier 3 specialists.

How to Run
Execute schema.sql to create the support_analytics database and tables.

Execute data_population.sql to populate the 15 agents, 100 customers, and 1,200 chat interactions.

Run analysis_queries.sql in MySQL 8.0+ (required for window functions and recursive CTEs).
