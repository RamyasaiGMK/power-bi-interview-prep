# Day 04 — Time Intelligence & Advanced SQL (Intermediate → Advanced)

Daily layout: 11 Qs

---

### Power BI / DAX (5)
Q1 — SAMEPERIODLASTYEAR vs DATEADD vs PARALLELPERIOD
Q2 — Handling non-standard calendars
Q3 — Rolling averages: 30-day moving average patterns
Q4 — Handling missing dates (creating a complete date table)
Q5 — Performance tips for time-intel (pre-aggregation, use of measures)

DAX moving avg (example):

Rolling 30 = AVERAGEX(DATESINPERIOD('Date'[Date], LASTDATE('Date'[Date]), -30, DAY), [Total Sales])

---

### SQL (3)
Q6 — LEAD / LAG use-cases
Q7 — Efficient running totals with window frames
Q8 — EXPLAIN plan basics and reading costs

---

### Data Warehouse (2)
Q9 — Partition strategy for time-based fact tables
Q10 — Retention and archival strategy

---

### Interview tip
- Show sample EXPLAIN output interpretation; point out I/O-heavy operations and missing indexes.

