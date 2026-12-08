# Data Analytics Interview Preparation

## Part 1: Technical Core Competencies

### Q1: What is the operational difference between an `INNER JOIN` and a `LEFT JOIN` in SQL?
*   **Answer:** An `INNER JOIN` matches and returns records only when the joining key exists across *both* target tables. If a row's key does not have an identical match in the opposing table, it is entirely omitted from the output. 
*   **Contrast:** A `LEFT JOIN` returns *all* rows from the left (primary) table, regardless of whether a matching record exists in the right table. If no match exists on the right side, fields from the right table return as `NULL`. 
*   **Capstone Context:** In our sugar architecture, we utilized an `INNER JOIN` between `factory_performance` and `national_trade_balance` because we explicitly required metrics only for months where both factory operational logs and national trade balances were present.

### Q2: What is a SQL Window Function and when would you use it over a `GROUP BY` clause?
*   **Answer:** A `GROUP BY` clause collapses individual transactional rows into a single aggregated summary row (reducing the total row count of your dataset). 
*   **Contrast:** A Window Function performs calculations across a specified set of table rows (the window), but *retains the individual identity of every single row* in the output. It uses the `OVER()` clause to partition and order data.
*   **Usage Case:** You use a Window Function when you need to compute rolling averages, running totals, or partition-based ranks (`DENSE_RANK()`) while keeping the granular, raw rows completely visible.

### Q3: Explain the 6 Dimensions of Data Quality used during a data ingestion audit.
1.  **Accuracy:** Does the recorded data reflect real-world values? (e.g., Ensuring `sugar_made_mt` is never logically larger than the raw `cane_crushed_mt` matrix).
2.  **Completeness:** Are there any missing data values or empty entries across critical database attributes?
3.  **Consistency:** Does the data conflict across different tables? (e.g., Ensuring every single `month_year_key` used in factory logs exists cleanly inside the master trade ledger).
4.  **Validity:** Does the data follow standard structural rules, formats, and ranges? (e.g., Checking that `sugar_recovery_rate_pct` sits strictly between a boundary of 0% and 100%).
5.  **Uniqueness:** Is the data completely free of duplicate rows or duplicate primary key records?
6.  **Timeliness:** Is the dataset current and chronologically complete for the business question being asked?

### Q4: What is the purpose of using Python `with open()` as a context manager?
*   **Answer:** `with open()` acts as a built-in context manager that automatically handles resource allocation. It safely opens a file stream and guarantees that the file descriptor is **programmatically closed** the instant the execution block exits—even if an unexpected system exception or runtime crash occurs mid-stream. This prevents file corruption and system memory leaks.

### Q5: What does a p-value less than 0.05 signify in a statistical significance test?
*   **Answer:** A p-value below the standard alpha threshold of 0.05 indicates that the observed data trend is highly unlikely to have occurred by random chance alone. It provides strong empirical evidence to **reject the Null Hypothesis ($H_0$)**, proving that there is a statistically significant relationship, effect, or correlation present in the population framework.

---

## Part 2: Behavioral STAR Stories

### Story 1: Handling a Data Anomaly & Challenging Situation (Analytical Rigor)
*   **Situation (S):** While auditing the raw data logs for our agricultural data capstone project, I discovered a major data anomaly starting in January 2019. Three major factories (Mumias, Soin, and Miwani) suddenly showed `0.0` for metric tons of cane crushed and sugar produced, even though they still listed thousands of hectares under active cane cultivation.
*   **Task (T):** My task was to address these zero values without permanently deleting rows from the database, which would violate data completeness rules, but also without letting these zeros skew our downstream weather correlation models.
*   **Action (A):** Instead of dropping the data, I used Python to implement a soft-partitioning strategy. I created a binary tracking column called `is_actively_crushing`. I wrote a programmatic mask that assigned a `0` to inactive factory windows and a `1` to operational months. I recorded this logic in a physical `cleaning_log.txt` file and built an isolated SQL database view (`v_master_sugar_analytics`) to separate these records conditionally during calculations.
*   **Result (R):** This preserved the entire 7,920-row master history. It allowed me to filter out the 576 insolvent records during climate analysis, leaving **7,344 rows of true operational baseline data**. This stopped the correlation models from falsely concluding that weather patterns caused zero production when it was actually corporate insolvency.

### Story 2: Delivering Insights to a Non-Technical Stakeholder (Data Storytelling)
*   **Situation (S):** For our Demo Day panel evaluation, I had to present complex agricultural supply chain and weather data to a senior non-technical stakeholder, modeled after Kenya's Principal Secretary for Agriculture.
*   **Task (T):** I needed to translate over 7,000 rows of raw time-series data and high-level Pearson statistical outputs into clear, actionable policy advice without getting bogged down in math jargon.
*   **Action (A):** I built a 3-tab workbook in Excel (`stakeholder_summary.xlsx`), putting a clean, aggregated 5-row regional county summary table on the very first tab. In Looker Studio, I designed a dual-axis line and column chart. This placed massive import scales on the left axis and small retail prices on the right axis, clearly showing how they interact over time. 
*   **Result (R):** By separating the scales, the retail price line became clearly visible. It mapped out a clear **2-to-3-month lag phase** between a drop in local output and an import surge at Mombasa. The Principal Secretary could instantly see that **Kisumu County** was a high-risk zone with over 56,000 breakdown hours. This insight supported my recommendation to establish a weather-indexed import timeline with a 60-day early warning window.
