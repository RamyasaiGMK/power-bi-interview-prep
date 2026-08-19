# Day 05 — Power Query, Model Tuning & ETL Intro (Intermediate → Pro)

Daily layout: 11 Qs

---

### Power Query / M (5)
Q1 — Custom functions and parameterization
Q2 — Merge vs Append performance considerations
Q3 — Preserving query folding with parameterized sources
Q4 — Buffering and Table.Buffer when to use
Q5 — Best practices for query step ordering

Example M snippet (simple):

let
  Source = Csv.Document(File.Contents("sales.csv"),[Delimiter=",", Columns=5, Encoding=1252]),
  Promote = Table.PromoteHeaders(Source)
in
  Promote

---

### SQL / DW (3)
Q6 — Incremental load strategies (high-level)
Q7 — Using staging tables for safe transformations
Q8 — Materialized views for performance

---

### ETL / Data Engineering (2)
Q9 — Orchestration basics: Airflow DAG concept
Q10 — dbt: models, seeds, tests overview

---

### Interview tips
- Explain trade-offs between doing transforms in-source (pushdown) vs ETL pipeline.

