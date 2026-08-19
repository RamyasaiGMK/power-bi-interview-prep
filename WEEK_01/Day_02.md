# Day 02 — Filter & Evaluation Contexts (Begin → Intermediate)

Daily layout: 11 Qs (5 DAX, 3 SQL, 2 DW, 1 Power Query)

---

### Power BI / DAX (5)
Q1 — Row vs Filter Context (detailed)
Q2 — CALCULATE and how it changes filter context
Q3 — ALL / ALLEXCEPT usage patterns
Q4 — Basic RLS concept
Q5 — Using RELATED and RELATEDTABLE

Example: Sales Growth % = DIVIDE([Total Sales] - CALCULATE([Total Sales], DATEADD('Date'[Date], -1, YEAR)), CALCULATE([Total Sales], DATEADD('Date'[Date], -1, YEAR)))

---

### SQL (3)
Q6 — INNER join optimization tips
Q7 — USING CTEs for readability
Q8 — Simple index-awareness: when an index helps

---

### Data Warehouse (2)
Q9 — Grain definition with business examples
Q10 — Conformed dimensions and shared dimensions across marts

---

### Power Query (1)
Q11 — Query folding: what it is and how to preserve it

Interview tips
- Walk through how CALCULATE modifies context step-by-step. Use a simple table example.

