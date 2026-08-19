# Day 01 — Foundations (Basic → Practical)

Daily layout: 11 Qs (5 Power BI/DAX, 3 SQL, 2 Data Warehouse, 1 Python)

## Goals
- Start from fundamentals and build strong mental models: evaluation contexts, relational joins, grain, and data-transform steps.

---

### Power BI / DAX (5)

Q1 — Calculated Column vs Measure
- Definition, when to use, performance impact.
- Example measure: Sales per Customer = DIVIDE([Total Sales], DISTINCTCOUNT('Customer'[CustomerID]))

Q2 — Sum vs SUMX
- When to use row-by-row iterators vs simple aggregation.
- Example: SUMX(Sales, Sales[Quantity] * Sales[UnitPrice])

Q3 — Relationships: one-to-many vs many-to-many
- Cardinality and filter propagation basics.

Q4 — Data types & model sizing
- Data type choices, reducing cardinality, use of integers for keys.

Q5 — Simple time intelligence
- YTD basic: Total Sales YTD = TOTALYTD([Total Sales], 'Date'[Date])

---

### SQL (3)

Q6 — SELECT / JOIN basics
- INNER vs LEFT vs RIGHT joins — examples and when to keep nulls.

Q7 — GROUP BY and aggregation
- Aggregates, HAVING, common mistakes.

Q8 — Basic window function
- ROW_NUMBER() OVER (PARTITION BY Customer ORDER BY OrderDate DESC) as example.

---

### Data Warehouse (2)

Q9 — Star schema basics
- Fact vs dimension, grain definition.

Q10 — Slowly Changing Dimensions overview
- Type 1 vs Type 2 high-level differences.

---

### Python (1)

Q11 — pandas basics
- Read CSV, head(), describe(), simple groupby example:

```python
import pandas as pd
df = pd.read_csv('sales.csv')
summary = df.groupby('region')['sales'].sum()
```

---

Interview tips (Day 01)
- Communicate definitions clearly; use a simple business example; avoid over-optimizing early.
- Practice explaining why a measure is preferred over a column in a given scenario.

Feynman notes
- Column = stored value; Measure = formula reacting to filters.

Related reading
- The Definitive Guide to DAX (concepts for measure vs column)

