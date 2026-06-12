# Day 2 - Advanced Power BI, DAX, SQL & Data Warehouse Patterns

## 📌 POWER BI + DAX QUESTIONS (5)

### Q1: Master ALLEXCEPT and Context Manipulation - Build a "% of Total" Measure

**Definition:**
ALLEXCEPT removes filter context from all columns EXCEPT the specified ones. It's crucial for calculations like "% of Grand Total" or "% within Category."

**Real Product Company Scenario (Amazon Product Analytics):**
You need to show:
- Revenue by product category
- Each product's % of its category's total revenue
- Each category's % of company's total revenue
- All on the same matrix visual

Challenge: Filters must cascade correctly (drilling down doesn't break calculations).

**Code Examples:**

```dax
-- Basic: Total Revenue (no filters)
Total_Revenue = SUM(Sales[Amount])

-- Revenue within current category
Category_Revenue = CALCULATE(
    [Total_Revenue],
    ALLEXCEPT(Sales, Sales[Category])
)

-- % of Category (solves cascading filters)
Pct_of_Category = DIVIDE(
    [Total_Revenue],
    CALCULATE(
        [Total_Revenue],
        ALLEXCEPT(Sales, Sales[Category])
    )
)

-- % of Grand Total (all filters removed except table structure)
Pct_of_Grand_Total = DIVIDE(
    [Total_Revenue],
    CALCULATE(
        [Total_Revenue],
        REMOVEFILTERS(Sales)
    )
)

-- Advanced: Multi-level hierarchy %
-- Show % of Region within Country
Pct_of_Region_in_Country = DIVIDE(
    [Total_Revenue],
    CALCULATE(
        [Total_Revenue],
        ALLEXCEPT(Sales, Sales[Country])
    )
)
```

**SQL Equivalent:**

```sql
-- Window functions achieve same result
SELECT 
    category,
    product,
    amount,
    SUM(amount) OVER () as total_revenue,
    SUM(amount) OVER (PARTITION BY category) as category_total,
    ROUND(
        100.0 * amount / SUM(amount) OVER (PARTITION BY category),
        2
    ) as pct_of_category,
    ROUND(
        100.0 * amount / SUM(amount) OVER (),
        2
    ) as pct_of_grand_total
FROM sales
ORDER BY category, product;
```

**Python Equivalent:**

```python
import pandas as pd

df = pd.read_csv('sales.csv')

# Calculate totals
df['total_revenue'] = df['amount'].sum()
df['category_total'] = df.groupby('category')['amount'].transform('sum')

# Calculate percentages
df['pct_of_category'] = (df['amount'] / df['category_total'] * 100).round(2)
df['pct_of_grand_total'] = (df['amount'] / df['total_revenue'] * 100).round(2)

print(df[['category', 'product', 'amount', 'pct_of_category', 'pct_of_grand_total']])
```

**Interview Tips:**
- ALLEXCEPT is more efficient than multiple REMOVEFILTERS
- Order of ALLEXCEPT arguments doesn't matter
- Combine with HASONEVALUE() for error handling
- Test with slicers to ensure filters cascade correctly

**Common Mistake:**
```dax
-- WRONG: Will blank out when you filter product
Wrong_Pct = DIVIDE(
    [Total_Revenue],
    CALCULATE([Total_Revenue], REMOVEFILTERS(Sales[Product]))
)

-- RIGHT: Removes only Product filter, keeps others
Right_Pct = DIVIDE(
    [Total_Revenue],
    CALCULATE([Total_Revenue], REMOVEFILTERS(Sales[Product]))
)
```

**Real Interview Question:**
"Our dashboard shows sales breakdown. When users filter by region, the YTD vs Last Year comparison breaks. What's wrong?"

Answer: Context conflict. Use ALLEXCEPT to remove only date filters, not region filters.

---

### Q2: TREATAS Function - Advanced Lookup Without Relationships

**Definition:**
TREATAS treats one column's values as if they came from another column, enabling lookups without physical relationships.

**Real Product Company Scenario (Stripe multi-currency):**
You have:
- Transactions table with amounts in different currencies
- Exchange rates table (USD to EUR, GBP, JPY, etc.)
- No foreign key relationship

How do you convert transaction amounts to USD for consolidated reporting?

**Code Examples:**

```dax
-- Standard: Won't work (no relationship)
-- Transaction[Currency] doesn't link to ExchangeRate[FromCurrency]
-- This would error:
-- Converted_Amount = SUM(Transactions[Amount]) * VALUES(ExchangeRate[Rate])

-- Solution 1: TREATAS creates virtual relationship
USD_Amount = 
CALCULATE(
    SUM(Transactions[Amount]),
    TREATAS(
        VALUES(Transactions[Currency]),
        ExchangeRate[FromCurrency]
    )
) * SELECTCOLUMNS(
    DISTINCT(ExchangeRate[Rate]),
    "Rate", ExchangeRate[Rate]
)

-- Solution 2: Better with LOOKUPVALUE
USD_Amount_v2 = 
SUMX(
    Transactions,
    Transactions[Amount] * LOOKUPVALUE(
        ExchangeRate[Rate],
        ExchangeRate[FromCurrency], Transactions[Currency],
        ExchangeRate[ToDate], TODAY()  -- Get today's rate
    )
)

-- Solution 3: TREATAS for matching multiple columns
-- Join Orders to Shipments even without relationship
OrdersWithTracking = 
CALCULATE(
    COUNTA(Shipments[TrackingID]),
    TREATAS(
        VALUES(Orders[OrderID]) & VALUES(Orders[CustomerID]),
        Shipments[OrderID] & Shipments[CustomerID]
    )
)
```

**SQL Equivalent:**

```sql
-- Simple JOIN (no relationship needed)
SELECT 
    t.transaction_id,
    t.amount,
    t.currency,
    t.amount * er.rate as usd_amount
FROM transactions t
JOIN exchange_rates er 
    ON t.currency = er.from_currency
    AND DATE(t.transaction_date) = er.rate_date
WHERE t.currency != 'USD';
```

**Interview Tips:**
- TREATAS is complex; many interviewers expect you to know it
- Alternative: Create relationships in Power Query
- Performance: TREATAS can be slow on large tables
- Use SELECTCOLUMNS to see what TREATS creates

**Real Scenario:**
"Our fact table has product names, but dimension table has product codes. They don't match for a relationship. How do you link them?"

Answer: TREATAS or create a bridge table in Power Query.

---

### Q3: CHALLENGE - Build a Rolling Window Calculation (Moving Average)

**Definition:**
Calculate a metric over a rolling time window (e.g., 7-day moving average of daily active users).

**Real Product Company Scenario (Netflix, Uber - Daily Active Users):**
Track 7-day moving average of:
- Daily active users
- Average session duration
- Revenue per active user

Why? Smooths out daily volatility, shows real trends.

**Code Examples:**

```dax
-- Daily Active Users (DAU)
DAU = DISTINCTCOUNT(Sessions[UserID])

-- 7-day moving average
DAU_7Day_MA = 
AVERAGEX(
    DATESBETWEEN(
        Calendar[Date],
        TODAY() - 6,  -- Last 7 days
        TODAY()
    ),
    CALCULATE([DAU])  -- Calculate DAU for each day
)

-- More sophisticated: Moving average with date slicer awareness
DAU_MA_Dynamic = 
VAR CurrentDate = MAX(Calendar[Date])
VAR MovingWindowStart = CurrentDate - 6
VAR MovingWindowEnd = CurrentDate
RETURN
    AVERAGEX(
        FILTER(
            ALL(Calendar[Date]),
            Calendar[Date] >= MovingWindowStart
            && Calendar[Date] <= MovingWindowEnd
        ),
        CALCULATE([DAU])
    )

-- 30-day moving average (for monthly trends)
DAU_30Day_MA = 
AVERAGEX(
    DATESBETWEEN(
        Calendar[Date],
        MAX(Calendar[Date]) - 29,
        MAX(Calendar[Date])
    ),
    CALCULATE([DAU])
)

-- Trend: Is current DAU above/below 7-day MA?
DAU_vs_MA = [DAU] - [DAU_7Day_MA]
DAU_vs_MA_Trend = IF([DAU_vs_MA] > 0, "Above MA", "Below MA")
```

**SQL Equivalent:**

```sql
-- Window function approach (much simpler!)
SELECT 
    date,
    dau,
    AVG(dau) OVER (
        ORDER BY date 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) as dau_7day_ma,
    AVG(dau) OVER (
        ORDER BY date 
        ROWS BETWEEN 29 PRECEDING AND CURRENT ROW
    ) as dau_30day_ma,
    dau - AVG(dau) OVER (
        ORDER BY date 
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) as dau_vs_ma
FROM (
    SELECT 
        DATE(session_date) as date,
        COUNT(DISTINCT user_id) as dau
    FROM sessions
    GROUP BY DATE(session_date)
) daily_stats
ORDER BY date DESC;
```

**Interview Tip:** SQL's window functions are WAY easier for this. In Power BI interviews, showing knowledge of both approaches impresses.

---

### Q4: CALCULATE vs CALCULATETABLE - When to Use Each

**Definition:**
- **CALCULATE**: Returns a scalar value (number) with modified filter context
- **CALCULATETABLE**: Returns a table with modified filter context

**Real Product Company Scenario:**
You need:
- CALCULATE: "What's revenue for Q4?"
- CALCULATETABLE: "Show me all orders from top 10% of customers"

**Code Examples:**

```dax
-- CALCULATE: Returns scalar
Q4_Revenue = CALCULATE(
    SUM(Sales[Amount]),
    Calendar[Quarter] = 4
)

-- CALCULATETABLE: Returns table (for use in other functions)
Top10Pct_Customers = 
CALCULATETABLE(
    VALUES(Customers[CustomerID]),
    FILTER(
        Customers,
        [Customer_Percentile] >= 0.90
    )
)

-- Use CALCULATETABLE output
Revenue_from_Top_Customers = 
CALCULATE(
    SUM(Sales[Amount]),
    FILTER(
        Sales,
        Sales[CustomerID] IN Top10Pct_Customers
    )
)

-- Advanced: CALCULATETABLE with ORDER BY
Top_Products_Last_30Days = 
CALCULATETABLE(
    TOPN(
        10,
        VALUES(Products[ProductID]),
        CALCULATE([Total_Revenue])
    ),
    DATESBETWEEN(
        Calendar[Date],
        TODAY() - 29,
        TODAY()
    )
)
```

**Interview Tip:** CALCULATETABLE is less common but shows advanced understanding. Few candidates know when to use it.

---

### Q5: Performance Optimization - Measure vs Calculated Column Decision Tree

**Real Product Company Scenario:**
Your dashboard is sluggish. You have 100+ calculated columns. Which should you convert to measures?

**Decision Guide:**

```dax
-- USE CALCULATED COLUMN when:
-- 1. Value is same regardless of filter context
-- 2. You need to filter/sort on it
-- 3. It's used in relationships

-- Example: Customer signup year (doesn't change)
Signup_Year = YEAR(Customers[SignupDate])  -- Calculated Column

-- USE MEASURE when:
-- 1. You aggregate data
-- 2. You need dynamic behavior with filters
-- 3. It's currency/percentage that changes by filter

-- Example: Total revenue (changes by region, time period)
Total_Revenue = SUM(Sales[Amount])  -- Measure

-- PERFORMANCE TEST:
-- Slow model? Check for:
-- 1. Complex SUMX/AVERAGEX on fact tables
-- 2. Calculated columns with many IF statements
-- 3. Measures referencing other slow measures

-- Example: This kills performance
Slow_Measure = 
SUMX(
    Sales,
    IF(Sales[Amount] > AVERAGE(Sales[Amount]),
        Sales[Amount] * [Complex_Measure_1] * [Complex_Measure_2],
        0
    )
)

-- Better approach
Fast_Measure =
VAR AverageAmount = CALCULATE(AVERAGE(Sales[Amount]), REMOVEFILTERS(Sales))
VAR FilteredSales = CALCULATE(
    SUM(Sales[Amount]),
    FILTER(Sales, Sales[Amount] > AverageAmount)
)
RETURN FilteredSales * [Multiplier]  -- Where Multiplier = cached value
```

**Optimization Checklist:**
```dax
-- 1. Use variables for repeated calculations
VAR keyword = CALCULATE(...)

-- 2. Avoid SUMX when SUM works
-- SUM(Table[Column]) faster than SUMX(Table, Table[Column])

-- 3. Filter BEFORE aggregating (better execution plan)
-- Good: CALCULATE(SUM(...), FILTER(...))
-- Bad: SUM(FILTER(...))

-- 4. Use Distinct Count of ID, not name
Unique_Customers = DISTINCTCOUNT(Sales[CustomerID])  -- Not DISTINCTCOUNT(Customers[Name])

-- 5. Test with DAX Studio Profiler
-- Shows execution time for each measure
```

---

## 🗄️ SQL QUESTIONS (3)

### Q6: Master Window Functions - LAG, LEAD, RANK for Trend Analysis

**Real Product Company Scenario (E-commerce):**
Track daily revenue with:
- Previous day's revenue (LAG)
- Tomorrow's revenue (LEAD)
- Day-over-day change %
- Rank today's revenue among last 30 days

**Code Examples:**

```sql
WITH daily_revenue AS (
    SELECT 
        DATE(order_date) as sale_date,
        SUM(amount) as daily_revenue,
        COUNT(DISTINCT customer_id) as unique_customers
    FROM orders
    GROUP BY DATE(order_date)
)
SELECT 
    sale_date,
    daily_revenue,
    unique_customers,
    
    -- LAG: Previous day's revenue
    LAG(daily_revenue, 1) OVER (ORDER BY sale_date) as prev_day_revenue,
    
    -- LEAD: Next day's revenue (for forecasting)
    LEAD(daily_revenue, 1) OVER (ORDER BY sale_date) as next_day_revenue,
    
    -- Day-over-day growth %
    ROUND(
        100.0 * (daily_revenue - LAG(daily_revenue, 1) OVER (ORDER BY sale_date)) / 
                LAG(daily_revenue, 1) OVER (ORDER BY sale_date),
        2
    ) as dod_growth_pct,
    
    -- RANK: Rank by revenue (1 = highest)
    RANK() OVER (ORDER BY daily_revenue DESC) as revenue_rank_all_time,
    
    -- RANK within rolling 30 days
    RANK() OVER (
        ORDER BY daily_revenue DESC
        RANGE BETWEEN INTERVAL 30 DAY PRECEDING AND CURRENT ROW
    ) as revenue_rank_30d,
    
    -- Running average (last 7 days)
    AVG(daily_revenue) OVER (
        ORDER BY sale_date
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) as revenue_7day_ma,
    
    -- Cumulative sum (year-to-date)
    SUM(daily_revenue) OVER (
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) as ytd_revenue
    
FROM daily_revenue
WHERE sale_date >= CURRENT_DATE - INTERVAL 90 DAY
ORDER BY sale_date DESC;
```

**Interview Tips:**
- LAG/LEAD always needs ORDER BY
- Default offset is 1 (previous/next row)
- Can reference 2+ rows back: LAG(column, 2)
- RANGE vs ROWS: RANGE = time-based, ROWS = count-based

**Real Interview Question:**
"Write a query showing days where revenue dropped >20% from previous day (alert for issues)."

```sql
WITH daily_trends AS (
    -- (above query)
)
SELECT 
    sale_date,
    daily_revenue,
    prev_day_revenue,
    dod_growth_pct
FROM daily_trends
WHERE dod_growth_pct < -20
ORDER BY dod_growth_pct ASC;
```

---

### Q7: Complex Aggregation - Funnel Analysis Query

**Real Product Company Scenario (SaaS - typical interview question):**
Users progress: Sign Up → Verify Email → Complete Profile → First Purchase → Second Purchase

Show conversion at each step and time taken.

**Code Examples:**

```sql
WITH user_events_ranked AS (
    SELECT 
        user_id,
        event_type,
        event_date,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_date) as event_sequence
    FROM user_events
    WHERE event_type IN ('signup', 'email_verified', 'profile_complete', 'first_purchase', 'second_purchase')
),
funnel_completion AS (
    SELECT 
        user_id,
        MAX(CASE WHEN event_type = 'signup' THEN event_date END) as signup_date,
        MAX(CASE WHEN event_type = 'email_verified' THEN event_date END) as email_verified_date,
        MAX(CASE WHEN event_type = 'profile_complete' THEN event_date END) as profile_complete_date,
        MAX(CASE WHEN event_type = 'first_purchase' THEN event_date END) as first_purchase_date,
        MAX(CASE WHEN event_type = 'second_purchase' THEN event_date END) as second_purchase_date
    FROM user_events_ranked
    GROUP BY user_id
),
funnel_stats AS (
    SELECT 
        COUNT(CASE WHEN signup_date IS NOT NULL THEN user_id END) as step_1_signups,
        COUNT(CASE WHEN email_verified_date IS NOT NULL THEN user_id END) as step_2_verified,
        COUNT(CASE WHEN profile_complete_date IS NOT NULL THEN user_id END) as step_3_profile,
        COUNT(CASE WHEN first_purchase_date IS NOT NULL THEN user_id END) as step_4_first_purchase,
        COUNT(CASE WHEN second_purchase_date IS NOT NULL THEN user_id END) as step_5_repeat,
        
        -- Time to conversion (for those who converted)
        AVG(DATEDIFF(DAY, signup_date, email_verified_date)) as days_to_verify,
        AVG(DATEDIFF(DAY, email_verified_date, profile_complete_date)) as days_to_profile,
        AVG(DATEDIFF(DAY, profile_complete_date, first_purchase_date)) as days_to_first_purchase
    FROM funnel_completion
)
SELECT 
    step_1_signups,
    step_2_verified,
    step_3_profile,
    step_4_first_purchase,
    step_5_repeat,
    ROUND(100.0 * step_2_verified / step_1_signups, 2) as verify_conversion_rate,
    ROUND(100.0 * step_3_profile / step_2_verified, 2) as profile_conversion_rate,
    ROUND(100.0 * step_4_first_purchase / step_3_profile, 2) as purchase_conversion_rate,
    ROUND(100.0 * step_5_repeat / step_4_first_purchase, 2) as repeat_conversion_rate,
    ROUND(100.0 * step_4_first_purchase / step_1_signups, 2) as overall_purchase_rate,
    days_to_verify,
    days_to_profile,
    days_to_first_purchase
FROM funnel_stats;
```

**Follow-up Questions (Common in interviews):**
- "Show funnel by cohort (signup month)"
- "Show funnel by region/device type"
- "Who dropped off at each step? (identify problem users)"

---

### Q8: Query Optimization - 1 Second vs 30 Minutes

**Real Scenario:**
Your query scans 2 billion rows and takes 30 minutes. CEO needs real-time dashboard.

**Slow Query (30 minutes):**

```sql
SELECT 
    product_id,
    SUM(amount) as total_sales,
    COUNT(*) as transaction_count
FROM transactions  -- 2 billion rows, 3 TB table
WHERE YEAR(transaction_date) = 2024
GROUP BY product_id;
```

Why slow? Full table scan, no indexes, function on date column.

**Optimizations (in order):**

```sql
-- 1. ADD INDEX on frequently filtered column
CREATE INDEX idx_transaction_date ON transactions(transaction_date);

-- 2. AVOID FUNCTION on indexed column
-- Bad: WHERE YEAR(transaction_date) = 2024
-- Good: WHERE transaction_date BETWEEN '2024-01-01' AND '2024-12-31'

-- 3. OPTIMIZED QUERY
SELECT 
    product_id,
    SUM(amount) as total_sales,
    COUNT(*) as transaction_count
FROM transactions
WHERE transaction_date >= '2024-01-01'
  AND transaction_date < '2025-01-01'  -- Range, not function
GROUP BY product_id;

-- 4. PARTITION TABLE by date (for very large tables)
CREATE TABLE transactions_partitioned (
    transaction_id INT,
    product_id INT,
    amount DECIMAL,
    transaction_date DATE
) PARTITION BY RANGE (YEAR(transaction_date));
-- Now query only touches 2024 partition, not all 3TB

-- 5. MATERIALIZED VIEW (pre-aggregate)
CREATE MATERIALIZED VIEW daily_product_sales AS
SELECT 
    DATE(transaction_date) as sale_date,
    product_id,
    SUM(amount) as daily_sales,
    COUNT(*) as daily_transactions
FROM transactions
GROUP BY DATE(transaction_date), product_id;

-- Query becomes instant (hits view, not raw table)
SELECT 
    product_id,
    SUM(daily_sales) as total_sales,
    SUM(daily_transactions) as transaction_count
FROM daily_product_sales
WHERE sale_date >= '2024-01-01'
GROUP BY product_id;

-- 6. EXECUTION PLAN analysis
EXPLAIN ANALYZE
SELECT ...
-- Look for: Full Table Scan → Index Scan → Index Seek (fastest)
```

**Interview Answer Framework:**
1. "Identify the bottleneck" → EXPLAIN ANALYZE
2. "Add indexes" → On WHERE columns
3. "Avoid functions" → Use range queries
4. "Partition" → For tables >100GB
5. "Pre-aggregate" → Materialized views
6. "Archive old data" → If data older than 2 years unused

---

## 📊 DATA WAREHOUSE QUESTIONS (2)

### Q9: Design a Dimensional Model for a Multi-Channel Retailer (Online + In-Store)

**Real Product Company Scenario (Target, Walmart, Best Buy):**
You have:
- Online sales (web, mobile app)
- In-store sales (POS systems)
- Customer returns (can happen in different channel than purchase)
- Inventory across 500 stores + warehouse

Design a star schema that supports:
- "Total sales by channel"
- "Customers who buy online and in-store (cross-channel)"
- "Inventory levels by location"

**Code Examples:**

```sql
-- FACT TABLE: All transactions
CREATE TABLE fact_sales (
    sales_key BIGINT PRIMARY KEY,
    
    -- Foreign Keys
    customer_key INT,
    product_key INT,
    store_location_key INT,
    date_key INT,
    promotion_key INT,
    
    -- Metrics (additive)
    quantity_sold INT,
    sale_amount DECIMAL(12,2),
    discount_amount DECIMAL(12,2),
    tax_amount DECIMAL(10,2),
    net_sales DECIMAL(12,2),
    
    -- Channel indicator
    channel VARCHAR(20),  -- 'online', 'in_store', 'mobile'
    
    -- Flags for filtering
    is_return BOOLEAN,
    is_refunded BOOLEAN
);

-- DIMENSION: Customer (SCD Type 2)
CREATE TABLE dim_customer (
    customer_key INT PRIMARY KEY,
    customer_id INT,
    name VARCHAR(200),
    email VARCHAR(200),
    phone VARCHAR(20),
    
    -- Address (may change)
    address VARCHAR(500),
    city VARCHAR(100),
    state VARCHAR(50),
    zip VARCHAR(10),
    
    -- Demographics
    age_group VARCHAR(20),
    segment VARCHAR(50),  -- Premium, Regular, Budget
    
    -- SCD Type 2 fields
    effective_date DATE,
    expiration_date DATE,
    is_current BOOLEAN,
    
    -- Derived metrics (pre-calculated for performance)
    total_purchases INT,
    lifetime_value DECIMAL(12,2),
    first_purchase_date DATE,
    last_purchase_date DATE
);

-- DIMENSION: Product
CREATE TABLE dim_product (
    product_key INT PRIMARY KEY,
    product_id INT,
    product_name VARCHAR(500),
    category VARCHAR(100),
    subcategory VARCHAR(100),
    brand VARCHAR(200),
    
    -- Pricing
    unit_cost DECIMAL(10,2),
    regular_price DECIMAL(10,2),
    current_price DECIMAL(10,2),
    
    -- Attributes
    color VARCHAR(50),
    size VARCHAR(50),
    weight_oz DECIMAL(8,2)
);

-- DIMENSION: Store Location
CREATE TABLE dim_store_location (
    store_location_key INT PRIMARY KEY,
    store_id INT,
    store_name VARCHAR(200),
    state VARCHAR(50),
    city VARCHAR(100),
    zip VARCHAR(10),
    
    -- Store attributes
    store_type VARCHAR(50),  -- 'flagship', 'standard', 'express'
    manager_name VARCHAR(200),
    opening_date DATE,
    closing_date DATE
);

-- DIMENSION: Date
CREATE TABLE dim_date (
    date_key INT PRIMARY KEY,
    full_date DATE,
    day_of_month INT,
    month_number INT,
    month_name VARCHAR(20),
    quarter INT,
    year INT,
    day_of_week INT,
    day_name VARCHAR(20),
    is_holiday BOOLEAN,
    holiday_name VARCHAR(100)
);

-- FACT TABLE: Inventory (Semi-additive)
CREATE TABLE fact_inventory (
    inventory_key BIGINT PRIMARY KEY,
    
    product_key INT,
    store_location_key INT,
    date_key INT,
    
    -- Metrics (only additive by product/location, NOT by date)
    quantity_on_hand INT,
    quantity_reserved INT,
    quantity_available INT,
    
    -- Cost
    inventory_value DECIMAL(12,2)
);

-- BRIDGE TABLE: Customer can have multiple addresses
CREATE TABLE bridge_customer_address (
    customer_key INT,
    address_key INT,
    address_type VARCHAR(50),  -- 'shipping', 'billing', 'home', 'work'
    is_primary BOOLEAN,
    FOREIGN KEY (customer_key) REFERENCES dim_customer(customer_key)
);
```

**Key Design Decisions:**
- ✅ Fact table at transaction level (most granular)
- ✅ Customer dimension tracks loyalty/value
- ✅ Inventory fact is semi-additive (only by location, product)
- ✅ Bridge table for many-to-many (customer addresses)
- ✅ Channel column in fact table (enables filtering)

**Interview Follow-up:**
"How would you handle a return that happened in a different channel than the purchase?"

Answer: Create separate return facts or add flags (is_return). Track both channels.

---

### Q10: Build a Slowly Changing Dimension Strategy for Product Prices

**Real Product Company Scenario (Amazon, Uber - prices change constantly):**
Product prices change daily. You need to:
- Report "actual price paid" in historical orders
- Track price changes over time
- Show price trends

But you can't store 1 million versions of each product!

**Solutions:**

```sql
-- APPROACH 1: SCD Type 2 (store versions)
-- Use when: Price changes are infrequent (weekly/monthly)
CREATE TABLE dim_product_scd2 (
    product_sk INT,  -- Surrogate key
    product_id INT,
    product_name VARCHAR(500),
    price DECIMAL(10,2),
    effective_date DATE,
    expiration_date DATE,
    is_current BOOLEAN
);

-- Fact table links to version
CREATE TABLE fact_sales_with_price_scd2 (
    sales_key INT,
    product_sk INT,  -- Links to specific price version
    amount DECIMAL(12,2)
);

-- Query actual price paid
SELECT 
    s.sales_key,
    p.product_name,
    p.price as price_at_purchase,
    s.amount
FROM fact_sales_with_price_scd2 s
JOIN dim_product_scd2 p ON s.product_sk = p.product_sk;

-- APPROACH 2: Price Bridge Table (RECOMMENDED)
-- Use when: Prices change frequently
CREATE TABLE dim_product_current (
    product_key INT PRIMARY KEY,
    product_id INT,
    product_name VARCHAR(500),
    current_price DECIMAL(10,2)
);

CREATE TABLE bridge_product_price_history (
    product_key INT,
    price DECIMAL(10,2),
    effective_date DATE,
    expiration_date DATE,
    PRIMARY KEY (product_key, effective_date)
);

-- Fact table has simple key
CREATE TABLE fact_sales_with_bridge (
    sales_key INT,
    product_key INT,
    sale_date DATE,
    amount DECIMAL(12,2)
);

-- Query joins bridge for historical price
SELECT 
    s.sales_key,
    p.product_name,
    bh.price as price_at_purchase,
    s.amount
FROM fact_sales_with_bridge s
JOIN dim_product_current p ON s.product_key = p.product_key
JOIN bridge_product_price_history bh ON p.product_key = bh.product_key
  AND s.sale_date BETWEEN bh.effective_date AND bh.expiration_date;

-- APPROACH 3: Compact - Store only when price CHANGES
-- Use when: Prices very stable (changes 1x per year)
CREATE TABLE dim_product_with_price_spine (
    product_key INT,
    product_id INT,
    price DECIMAL(10,2),
    
    -- Spine: next_price_date tells us when this price expires
    effective_date DATE,
    next_price_date DATE  -- When does this price end?
);

SELECT 
    s.sales_key,
    p.product_id,
    dp.price,
    s.amount
FROM fact_sales_with_bridge s
JOIN dim_product_current p ON s.product_key = p.product_key
JOIN dim_product_with_price_spine dp 
    ON p.product_key = dp.product_key
    AND s.sale_date >= dp.effective_date
    AND s.sale_date < COALESCE(dp.next_price_date, '9999-12-31');
```

**Interview Comparison:**

| Approach | Storage | Query Speed | Ease |
|----------|---------|-------------|------|
| SCD Type 2 | High (many versions) | Fast (direct join) | Easy |
| Bridge Table | Medium | Medium | Medium |
| Price Spine | Low | Slow (range condition) | Hard |

**Recommendation:** For most product companies, use **Price Bridge Table** - balances all three factors.

---

## 🐍 PYTHON QUESTION (1)

### Q11: Build a Real-Time Data Quality & Anomaly Detection System

**Real Product Company Scenario:**
You have 50+ data sources feeding your warehouse. How do you detect issues (missing data, spikes, schema changes) in real-time?

```python
import pandas as pd
import numpy as np
from datetime import datetime, timedelta
import logging
from sqlalchemy import create_engine, inspect
import requests

class RealtimeDataQualityMonitor:
    def __init__(self, warehouse_conn_string, slack_webhook):
        self.engine = create_engine(warehouse_conn_string)
        self.slack_webhook = slack_webhook
        self.logger = logging.getLogger(__name__)
    
    def check_table_freshness(self, table_name, timestamp_column, max_age_hours=24):
        """Check if table was updated recently"""
        query = f"""
            SELECT MAX({timestamp_column}) as latest_update
            FROM {table_name}
        """
        
        result = pd.read_sql(query, self.engine)
        latest = result['latest_update'].iloc[0]
        age_hours = (datetime.now() - latest).total_seconds() / 3600
        
        alert = age_hours > max_age_hours
        
        return {
            'table': table_name,
            'latest_update': latest,
            'age_hours': round(age_hours, 2),
            'is_stale': alert,
            'status': '🔴 STALE' if alert else '✅ FRESH'
        }
    
    def check_row_count_anomaly(self, table_name, expected_daily_rows=1000):
        """Alert if row count deviates significantly from baseline"""
        query = f"""
            SELECT 
                DATE(created_at) as date,
                COUNT(*) as row_count
            FROM {table_name}
            WHERE DATE(created_at) >= CURRENT_DATE - INTERVAL 30 DAY
            GROUP BY DATE(created_at)
        """
        
        df = pd.read_sql(query, self.engine)
        
        # Calculate baseline (exclude anomalies)
        baseline = df['row_count'].quantile(0.5)  # Median
        std_dev = df['row_count'].std()
        
        # Check today
        today_row = df.iloc[-1]
        today_count = today_row['row_count']
        z_score = (today_count - baseline) / std_dev if std_dev > 0 else 0
        
        alert = abs(z_score) > 3  # 3 std devs = significant anomaly
        
        return {
            'table': table_name,
            'date': today_row['date'],
            'row_count': today_count,
            'baseline': round(baseline),
            'z_score': round(z_score, 2),
            'is_anomaly': alert,
            'status': '🚨 ANOMALY' if alert else '✅ NORMAL'
        }
    
    def check_null_percentage(self, table_name, critical_columns, max_null_pct=5):
        """Check for unexpected NULL values"""
        columns_str = ', '.join([f"{col}, " for col in critical_columns])
        columns_str = columns_str[:-2]  # Remove trailing comma
        
        query = f"""
            SELECT 
                {columns_str}
            FROM {table_name}
            WHERE DATE(created_at) = CURRENT_DATE
        """
        
        df = pd.read_sql(query, self.engine)
        null_check = {}
        
        for col in critical_columns:
            null_pct = (df[col].isnull().sum() / len(df) * 100) if len(df) > 0 else 0
            alert = null_pct > max_null_pct
            
            null_check[col] = {
                'null_percentage': round(null_pct, 2),
                'is_alert': alert,
                'status': '🔴 HIGH NULLS' if alert else '✅ OK'
            }
        
        return {'table': table_name, 'columns': null_check}
    
    def check_schema_drift(self, table_name, expected_columns):
        """Alert if columns were added/removed unexpectedly"""
        inspector = inspect(self.engine)
        actual_columns = set([col['name'] for col in inspector.get_columns(table_name)])
        expected = set(expected_columns)
        
        missing = expected - actual_columns
        extra = actual_columns - expected
        
        alert = len(missing) > 0 or len(extra) > 0
        
        return {
            'table': table_name,
            'missing_columns': list(missing) if missing else None,
            'unexpected_columns': list(extra) if extra else None,
            'is_drift': alert,
            'status': '🚨 SCHEMA CHANGE' if alert else '✅ SCHEMA OK'
        }
    
    def check_duplicate_keys(self, table_name, key_columns):
        """Check for unexpected duplicates"""
        cols_str = ', '.join(key_columns)
        
        query = f"""
            SELECT 
                {cols_str},
                COUNT(*) as duplicate_count
            FROM {table_name}
            WHERE DATE(created_at) = CURRENT_DATE
            GROUP BY {cols_str}
            HAVING COUNT(*) > 1
        """
        
        df = pd.read_sql(query, self.engine)
        
        total_duplicates = df['duplicate_count'].sum() if len(df) > 0 else 0
        alert = total_duplicates > 0
        
        return {
            'table': table_name,
            'total_duplicate_records': total_duplicates,
            'duplicate_groups': len(df),
            'is_alert': alert,
            'status': '🔴 DUPLICATES FOUND' if alert else '✅ NO DUPLICATES'
        }
    
    def run_all_checks(self, config):
        """Run comprehensive data quality suite"""
        all_results = []
        
        for table_config in config:
            table_name = table_config['name']
            
            try:
                # Freshness check
                freshness = self.check_table_freshness(
                    table_name,
                    table_config['timestamp_col'],
                    table_config.get('max_age_hours', 24)
                )
                all_results.append(freshness)
                
                # Row count anomaly
                if 'expected_daily_rows' in table_config:
                    anomaly = self.check_row_count_anomaly(
                        table_name,
                        table_config['expected_daily_rows']
                    )
                    all_results.append(anomaly)
                
                # NULL check
                if 'critical_columns' in table_config:
                    nulls = self.check_null_percentage(
                        table_name,
                        table_config['critical_columns']
                    )
                    all_results.append(nulls)
                
                # Schema drift
                if 'expected_columns' in table_config:
                    schema = self.check_schema_drift(
                        table_name,
                        table_config['expected_columns']
                    )
                    all_results.append(schema)
                
                # Duplicates
                if 'key_columns' in table_config:
                    dupes = self.check_duplicate_keys(
                        table_name,
                        table_config['key_columns']
                    )
                    all_results.append(dupes)
                    
            except Exception as e:
                self.logger.error(f"Error checking {table_name}: {e}")
                all_results.append({
                    'table': table_name,
                    'status': f'❌ ERROR: {str(e)}'
                })
        
        return all_results
    
    def send_slack_alert(self, results):
        """Send Slack notification for failures"""
        failures = [r for r in results if r.get('is_alert') or r.get('is_stale') or r.get('is_drift')]
        
        if failures:
            message = f"🚨 *Data Quality Alerts* ({len(failures)} issues)\n\n"
            for f in failures:
                message += f"• {f.get('status', 'Unknown issue')}\n"
            
            requests.post(
                self.slack_webhook,
                json={'text': message}
            )

# CONFIG FOR DAILY RUN
config = [
    {
        'name': 'fact_orders',
        'timestamp_col': 'created_at',
        'max_age_hours': 2,
        'expected_daily_rows': 50000,
        'critical_columns': ['order_id', 'customer_id', 'amount'],
        'key_columns': ['order_id'],
        'expected_columns': ['order_id', 'customer_id', 'amount', 'created_at']
    },
    {
        'name': 'fact_events',
        'timestamp_col': 'event_timestamp',
        'max_age_hours': 1,  # Real-time
        'expected_daily_rows': 10000000,
        'critical_columns': ['user_id', 'event_type'],
        'key_columns': ['event_id']
    }
]

# RUN
monitor = RealtimeDataQualityMonitor(
    'snowflake://account.region/db/schema',
    'https://hooks.slack.com/...'
)
results = monitor.run_all_checks(config)
monitor.send_slack_alert(results)

print(f"\n✅ Checks completed. {len([r for r in results if 'status' in r and '✅' in r.get('status', '')])}/{len(results)} passed")
```

---

## 🎯 KEY TAKEAWAYS (Day 2)

✅ **ALLEXCEPT** - Master context manipulation  
✅ **TREATAS** - Advanced lookups without relationships  
✅ **Rolling Windows** - Moving averages & trends  
✅ **Window Functions** - LAG/LEAD for comparisons  
✅ **Funnel Analysis** - Conversion tracking  
✅ **Query Optimization** - Indexes, partitioning, materialized views  
✅ **Dimensional Modeling** - Multi-channel retail design  
✅ **SCD Strategies** - Trade-offs for large-scale data  
✅ **Data Quality** - Automated real-time monitoring  

---

## 🚀 INTERVIEW READINESS AFTER DAY 2

You can now:
- ✅ Design real-time dashboards
- ✅ Optimize queries from 30min → 1sec
- ✅ Build dimensional models at scale
- ✅ Debug data quality issues proactively
- ✅ Handle advanced DAX scenarios

**Progress:** 44 interview questions completed (11 questions/day × 4 days)  
**Next:** Day 3 brings machine learning integration and A/B testing analytics
