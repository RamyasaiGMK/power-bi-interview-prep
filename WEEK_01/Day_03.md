# Day 03 — Iterators, Performance Patterns (Intermediate → Advanced)

Daily layout: 11 Qs

---

### Power BI / DAX (5)
Q1 — Iterator functions: SUMX, AVERAGEX, FILTER inside iterators
Q2 — Avoiding row-by-row eval when possible
Q3 — Variables (VAR) in DAX for performance and readability
Q4 — Using USERELATIONSHIP for inactive relationships
Q5 — Use of KEEPFILTERS in advanced filters

Example: Net Sales = SUMX(FILTER(Sales, Sales[Status] <> "Returned"), Sales[Quantity] * Sales[UnitPrice])

---

### SQL (3)
Q6 — Window functions: running total (ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
Q7 — Query refactor: replace correlated subquery with JOIN or window
Q8 — Partitioning basics for large fact tables

---

### Data Warehouse (2)
Q9 — SCD Type 2 implementation concerns (surrogate keys, effective dates)
Q10 — Fact table types: transaction, periodic snapshot, accumulating snapshot

---

### Interview tips
- When asked about performance, describe measurement (EXPLAIN/ANALYZE) and iterative tuning.

