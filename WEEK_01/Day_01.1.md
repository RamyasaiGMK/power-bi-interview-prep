# Day 1.1 - Advanced Real-Time Product Company Scenarios

## 🎯 POWER BI + DAX QUESTIONS (5)

### Q1: How would you design a Real-Time Sales Dashboard for a product company's executive team?

**Definition:**
A real-time dashboard that updates multiple times per hour, showing KPIs like revenue, conversion rates, and customer acquisition costs (CAC).

**Real Product Company Scenario (Google Analytics 360 / Mixpanel):**
You're a BI lead at a SaaS company (like Salesforce, HubSpot). The VP Sales needs to see:
- Revenue today vs target
- Number of deals closed in real-time
- Sales pipeline by stage
- Win rate by region
- Average deal size trending

Challenge: Data comes from 5 different sources (Salesforce, Stripe, Pipedrive, custom database, API).

**Code Examples:**

```dax
-- Real-time Revenue measure
Today_Revenue = CALCULATE(
    SUM(Transactions[Amount]),
    FILTER(
        ALL(Calendar),
        Calendar[Date] = TODAY()
    )
)

-- Revenue vs Target with dynamic target
Revenue_vs_Target = 
VAR CurrentRevenue = [Today_Revenue]
VAR DailyTarget = DIVIDE(
    [Monthly_Target],
    DAY(EOMONTH(TODAY(), 0))
)
VAR CompletedDays = DAY(TODAY())
VAR PaceTarget = DailyTarget * CompletedDays
RETURN
    DIVIDE(CurrentRevenue - PaceTarget, PaceTarget, 0)

-- Real-time deal count
Deals_Closed_Today = CALCULATE(
    DISTINCTCOUNT(Deals[DealID]),
    FILTER(
        ALL(Calendar),
        Calendar[Date] = TODAY()
    ),
    Deals[Status] = "Won"
)

-- Win rate calculation
Win_Rate = DIVIDE(
    CALCULATE(COUNTA(Deals[DealID]), Deals[Status] = "Won"),
    COUNTA(Deals[DealID])
)

-- CAC (Customer Acquisition Cost)
CAC = DIVIDE(
    [Marketing_Spend],
    [New_Customers_Acquired]
)
```

```sql
-- SQL: Real-time dashboard queries
-- Revenue today
SELECT 
    SUM(amount) as Today_Revenue,
    COUNT(DISTINCT transaction_id) as Transaction_Count,
    AVG(amount) as Avg_Transaction
FROM transactions
WHERE DATE(created_at) = CURRENT_DATE;

-- Pipeline by stage (refresh every 5 min)
SELECT 
    deal_stage,
    COUNT(*) as deal_count,
    SUM(deal_value) as total_value,
    AVG(deal_value) as avg_value,
    PERCENT_RANK() OVER (ORDER BY SUM(deal_value)) as percentile
FROM deals
WHERE status NOT IN ('Lost', 'Closed')
GROUP BY deal_stage
ORDER BY total_value DESC;

-- Win rate by region (last 30 days)
SELECT 
    region,
    SUM(CASE WHEN status = 'Won' THEN 1 ELSE 0 END) as won_deals,
    COUNT(*) as total_deals,
    ROUND(
        100.0 * SUM(CASE WHEN status = 'Won' THEN 1 ELSE 0 END) / COUNT(*),
        2
    ) as win_rate_pct
FROM deals
WHERE created_date >= CURRENT_DATE - INTERVAL 30 DAY
GROUP BY region
ORDER BY win_rate_pct DESC;
```

```python
import pandas as pd
from datetime import datetime, timedelta
import requests

# Fetch from multiple APIs and combine
def get_realtime_dashboard_data():
    # From Salesforce API
    sf_deals = requests.get('https://salesforce.api/deals', 
                           params={'created_today': True}).json()
    
    # From Stripe API
    stripe_revenue = requests.get('https://stripe.api/charges',
                                 params={'created': {'gte': int(datetime.now().timestamp())}})
    
    # Combine data
    df_deals = pd.DataFrame(sf_deals)
    df_revenue = pd.DataFrame(stripe_revenue.json())
    
    # Real-time calculations
    today_revenue = df_revenue[df_revenue['created'] >= datetime.now().replace(hour=0, minute=0)]['amount'].sum()
    deals_closed = len(df_deals[df_deals['status'] == 'Won'])
    win_rate = len(df_deals[df_deals['status'] == 'Won']) / len(df_deals) if len(df_deals) > 0 else 0
    
    # Calculate pace vs target
    daily_target = 10000  # $10k per day target
    hours_elapsed = datetime.now().hour
    expected_revenue = daily_target * (hours_elapsed / 24)
    
    return {
        'today_revenue': today_revenue,
        'pace_vs_target': ((today_revenue - expected_revenue) / expected_revenue * 100),
        'deals_closed': deals_closed,
        'win_rate': win_rate * 100
    }
```

**Interview Tips:**
- Mention data refresh rates: real-time (Stripe), every 5min (Salesforce), hourly (warehouse)
- Discuss caching strategies for large datasets
- Talk about handling data inconsistencies across sources
- Explain how you'd handle late-arriving data
- Performance: real-time dashboards can become slow quickly

**Feynman Explanation:**
Imagine tracking a race in real-time. You need to know current position, pace vs expected finish time, and compare all racers. Data comes from multiple sources (GPS, judges, timers) that don't always agree.

**Related Interview Scenarios:**
- "Our dashboard takes 30 seconds to load. How would you optimize it?"
- "Revenue numbers differ between Salesforce and Stripe. How do you reconcile?"
- "Users want to drill down from $10M to individual transactions. How do you structure this?"

---

### Q2: DAX Challenge - Build a Dynamic Segmentation Measure for Customer Profiling

**Definition:**
Dynamic segmentation automatically categorizes customers into tiers (Gold, Silver, Bronze) based on real-time spending patterns.

**Real Product Company Scenario (Amazon, Shopify, Airbnb):**
You're building a customer profiling system where:
- **Gold**: Top 10% spenders
- **Silver**: Next 30% spenders
- **Bronze**: Bottom 60% spenders

The business wants to dynamically assign discounts, marketing campaigns, and support tiers based on real-time customer value.

**Code Examples:**

```dax
-- Customer Lifetime Value
CLV = CALCULATE(
    SUM(Transactions[Amount]),
    REMOVEFILTERS(Calendar),
    Transactions[CustomerID] = VALUES(Customers[CustomerID])
)

-- Percentile ranking
Customer_Percentile = RANKX(
    ALL(Customers[CustomerID]),
    [CLV],
    ,
    DESC
) / COUNTA(ALL(Customers[CustomerID]))

-- Dynamic Segment Assignment
Customer_Segment = 
IF([Customer_Percentile] <= 0.1, "Gold",
    IF([Customer_Percentile] <= 0.4, "Silver", "Bronze")
)

-- Segment-specific pricing
Segment_Discount = 
SWITCH(
    [Customer_Segment],
    "Gold", 0.15,
    "Silver", 0.10,
    "Bronze", 0.05,
    0
)

-- Revenue impact of segmentation
Segmented_Revenue = SUM(Transactions[Amount]) * (1 - [Segment_Discount])
```

```sql
-- SQL: Customer segmentation with percentiles
WITH customer_value AS (
    SELECT 
        customer_id,
        SUM(amount) as total_spending,
        COUNT(*) as transaction_count,
        PERCENT_RANK() OVER (ORDER BY SUM(amount)) as spending_percentile
    FROM transactions
    GROUP BY customer_id
)
SELECT 
    customer_id,
    total_spending,
    spending_percentile,
    CASE 
        WHEN spending_percentile >= 0.9 THEN 'Gold'
        WHEN spending_percentile >= 0.7 THEN 'Silver'
        ELSE 'Bronze'
    END as segment,
    CASE 
        WHEN spending_percentile >= 0.9 THEN 0.15
        WHEN spending_percentile >= 0.7 THEN 0.10
        ELSE 0.05
    END as discount_rate
FROM customer_value
ORDER BY total_spending DESC;
```

```python
import pandas as pd
import numpy as np

# Load customer transaction data
transactions = pd.read_csv('transactions.csv')

# Calculate CLV
clv = transactions.groupby('customer_id')['amount'].sum().reset_index()
clv.columns = ['customer_id', 'lifetime_value']

# Dynamic percentile-based segmentation
clv['percentile'] = pd.qcut(clv['lifetime_value'], 
                             q=100, 
                             labels=False, 
                             duplicates='drop') / 100

# Assign segments
clv['segment'] = pd.cut(clv['percentile'], 
                         bins=[0, 0.1, 0.4, 1.0],
                         labels=['Bronze', 'Silver', 'Gold'])

# Discount rates by segment
discount_map = {'Gold': 0.15, 'Silver': 0.10, 'Bronze': 0.05}
clv['discount_rate'] = clv['segment'].map(discount_map)

print(clv.head(20))
print(f"\nSegment Distribution:\n{clv['segment'].value_counts()}")
```

**Interview Tips:**
- This is a common ML-like problem in product companies
- Discuss how segmentation changes when new customers join
- Talk about cascading impact on business metrics (LTV, CAC, retention)
- Mention A/B testing different segment thresholds

**Related Interview Scenarios:**
- "Our Gold customers churned after we moved them to a new system. How would you monitor this?"
- "Sales wants to manually override segments. How do you prevent gaming the system?"

---

### Q3: CHALLENGE - Data Model for Multi-Tenant SaaS Product Analytics

**Definition:**
Building a data model that serves multiple customers while maintaining security and performance isolation.

**Real Product Company Scenario (Slack, Notion, Atlassian):**
You have 1000+ customers (tenants), each with:
- Different data volumes
- Different feature usage patterns
- Privacy/compliance requirements

Your Power BI needs to serve both:
- Per-tenant dashboards (customer success teams)
- Cross-tenant analytics (product team)

**DAX Challenges:**

```dax
-- Tenant isolation with RLS
[TenantID] = VALUE(USERNAME())

-- Cross-tenant metrics (only for authorized users)
All_Tenants_Revenue = 
IF(
    USERPRINCIPALNAME() = "analytics@company.com",
    CALCULATE(SUM(Usage[Revenue]), REMOVEFILTERS(Tenants)),
    BLANK()
)

-- Per-tenant growth
Tenant_MoM_Growth = DIVIDE(
    [Current_Month_Usage] - [Previous_Month_Usage],
    [Previous_Month_Usage]
)

-- Feature adoption (how many tenants use each feature)
Feature_Adoption_Rate = DIVIDE(
    CALCULATE(
        DISTINCTCOUNT(Tenants[TenantID]),
        Usage[FeatureUsed] = 1
    ),
    DISTINCTCOUNT(Tenants[TenantID])
)
```

**Interview Tips:**
- Discuss tenant data isolation strategies
- Multi-tenant architectures are complex and highly valued
- Talk about performance under scale
- Compliance: GDPR, SOC2, data residency

---

### Q4: Performance Optimization - Why is My Dashboard Slow?

**Real Product Company Scenario:**
You built a dashboard that works great with 1 month of data but crawls with 3 years of history. CEO is frustrated.

**Common Issues & Solutions:**

```dax
-- SLOW: Iterating over all rows
Slow_Measure = SUMX(
    Sales,
    Sales[Amount] * 1.1
)

-- FAST: Use aggregation functions
Fast_Measure = SUM(Sales[Amount]) * 1.1

-- SLOW: Complex nested CALCULATE
Slow_Complex = CALCULATE(
    CALCULATE(
        CALCULATE(
            SUM(Sales[Amount]),
            REMOVEFILTERS()
        ),
        FILTER(ALL(Dates), ...)
    ),
    ...
)

-- FAST: Simplify with variables
Fast_Complex = 
VAR AllSales = CALCULATE(SUM(Sales[Amount]), REMOVEFILTERS())
VAR FilteredSales = CALCULATE(AllSales, Sales[Region] = "North")
RETURN FilteredSales
```

**Interview Tip:** Always mention using `Measure Analyzer` in Power BI Desktop and DAX Studio for profiling.

---

### Q5: Explain Additive vs Non-Additive Measures

**Definition:**
- **Additive**: Can sum across any dimension (Sales amount)
- **Non-Additive**: Cannot sum across all dimensions (Profit margin %)
- **Semi-additive**: Can sum across some dimensions (Inventory level at month-end)

**Real Product Company Scenario (E-commerce):**

```dax
-- ADDITIVE: Can sum by date, region, product, customer
Total_Revenue = SUM(Sales[Amount])  -- ✓ Additive

-- NON-ADDITIVE: Cannot simply sum percentages
Profit_Margin = DIVIDE(SUM(Sales[Profit]), SUM(Sales[Revenue]))

-- Solution for non-additive
Profit_Margin = 
    DIVIDE(
        CALCULATE(SUM(Sales[Profit]), REMOVEFILTERS(Products)),
        CALCULATE(SUM(Sales[Revenue]), REMOVEFILTERS(Products))
    )

-- SEMI-ADDITIVE: Inventory at end of month (only aggregate at month-end)
Month_End_Inventory = 
    CALCULATE(
        SUM(Inventory[Quantity]),
        Calendar[Day] = DAY(EOMONTH(Calendar[Date], 0))
    )
```

---

## 🗄️ SQL QUESTIONS (3)

### Q6: Complex Query - Customer Cohort Analysis

**Real Product Company Scenario (SaaS metrics):**
You need to show customer cohorts: group customers by signup month, track retention/churn over time.

```sql
WITH cohorts AS (
    SELECT 
        customer_id,
        DATE_TRUNC('month', signup_date)::DATE as cohort_month,
        DATE_TRUNC('month', activity_date)::DATE as activity_month
    FROM user_events
),
cohort_age AS (
    SELECT 
        cohort_month,
        activity_month,
        DATEDIFF(month, cohort_month, activity_month) as cohort_age,
        COUNT(DISTINCT customer_id) as customers
    FROM cohorts
    GROUP BY cohort_month, activity_month
)
SELECT 
    cohort_month,
    cohort_age,
    customers,
    LAG(customers) OVER (PARTITION BY cohort_month ORDER BY cohort_age) as prev_month,
    ROUND(
        100.0 * customers / LAG(customers) OVER (PARTITION BY cohort_month ORDER BY cohort_age),
        2
    ) as retention_rate
FROM cohort_age
WHERE cohort_age >= 0
ORDER BY cohort_month DESC, cohort_age;
```

**Interview Tip:** This is a very common product company interview question. Cohort analysis is crucial for SaaS metrics.

---

### Q7: Query Optimization Challenge

**Scenario:** "Our product analytics query takes 2 minutes to run. Users refresh every 5 minutes. How do you fix it?"

```sql
-- SLOW VERSION (scans entire table)
SELECT 
    DATE_TRUNC('day', created_at)::DATE as date,
    product_id,
    COUNT(*) as events
FROM events  -- Table has 1 billion rows
WHERE product_id = 'prod_123'
GROUP BY DATE_TRUNC('day', created_at), product_id;

-- OPTIMIZATION 1: Add indexes
CREATE INDEX idx_events_product_date ON events(product_id, created_at);
CREATE INDEX idx_events_created ON events(created_at);

-- OPTIMIZATION 2: Partition by date
CREATE TABLE events_partitioned (
    event_id VARCHAR,
    product_id VARCHAR,
    created_at TIMESTAMP
) PARTITION BY RANGE (YEAR(created_at), MONTH(created_at));

-- OPTIMIZATION 3: Use materialized views (pre-aggregated)
CREATE MATERIALIZED VIEW events_daily AS
SELECT 
    DATE_TRUNC('day', created_at)::DATE as date,
    product_id,
    COUNT(*) as event_count
FROM events
GROUP BY DATE_TRUNC('day', created_at), product_id;

-- OPTIMIZATION 4: Query against materialized view (instant!)
SELECT * FROM events_daily WHERE product_id = 'prod_123';

-- OPTIMIZATION 5: Data warehouse approach (batch processing)
-- Nightly job aggregates previous day's data into summary table
SELECT * FROM events_summary WHERE product_id = 'prod_123';
```

---

### Q8: Data Quality & Debugging

**Scenario:** "Product team says our numbers don't match their internal metrics. How do you debug?"

```sql
-- 1. Check for missing data
SELECT 
    DATE(created_at) as date,
    COUNT(*) as event_count
FROM events
GROUP BY DATE(created_at)
HAVING COUNT(*) = 0 OR COUNT(*) > 1000000  -- Anomalies
ORDER BY date DESC;

-- 2. Find duplicates
SELECT 
    event_id,
    COUNT(*) as duplicate_count
FROM events
GROUP BY event_id
HAVING COUNT(*) > 1
ORDER BY duplicate_count DESC;

-- 3. Data validation checks
SELECT 
    'Missing customer_id' as issue,
    COUNT(*) as count
FROM events
WHERE customer_id IS NULL
UNION ALL
SELECT 
    'Invalid amount' as issue,
    COUNT(*) as count
FROM events
WHERE amount < 0 OR amount IS NULL;

-- 4. Reconciliation
SELECT 
    source,
    COUNT(*) as count,
    SUM(amount) as total
FROM events
GROUP BY source  -- Compare SQL vs Salesforce vs Stripe
ORDER BY source;
```

---

## 📊 DATA WAREHOUSE QUESTIONS (2)

### Q9: Design a Data Warehouse for a Growth-Stage SaaS Company

**Real Scenario:**
You just joined a company with $10M ARR growing 30% YoY. Raw data lives in PostgreSQL, analytical queries are slow.

**Your DW Architecture:**

```
Production Databases (OLTP)
    ↓
ETL/ELT Pipeline (Python/Airbyte/dbt)
    ↓
Data Warehouse (Snowflake/BigQuery/Redshift)
    ├─ Raw Tables (unmodified copies)
    ├─ Staging Tables (cleaned data)
    ├─ Core Fact/Dimension Tables
    └─ Mart Tables (optimized for BI)
    ↓
BI Tools (Power BI, Tableau, Looker)
```

**Key Design Decisions:**

```sql
-- Core Dimensions
CREATE TABLE dim_customer (
    customer_key INT PRIMARY KEY,
    customer_id VARCHAR,
    company_name VARCHAR,
    industry VARCHAR,
    segment VARCHAR,  -- SMB, Mid-market, Enterprise
    signup_date DATE,
    churn_date DATE,
    lifetime_value DECIMAL(12,2),
    effective_date DATE,
    expiration_date DATE,
    is_current BOOLEAN
);

-- Fact Table: All events in your product
CREATE TABLE fact_product_events (
    event_id VARCHAR PRIMARY KEY,
    customer_key INT,
    feature_key INT,
    event_date DATE,
    event_timestamp TIMESTAMP,
    event_type VARCHAR,  -- login, feature_used, error, etc.
    session_id VARCHAR,
    duration_seconds INT,
    error_flag BOOLEAN
);

-- Mart: Customer Health (denormalized for dashboards)
CREATE TABLE mart_customer_health (
    customer_id VARCHAR,
    month_date DATE,
    login_count INT,
    features_used INT,
    error_count INT,
    api_calls INT,
    health_score DECIMAL(3,2),  -- 0.0 to 1.0
    churn_probability DECIMAL(3,2)
);
```

---

### Q10: ETL vs ELT - Which should you use and why?

**Definition:**
- **ETL (Extract, Transform, Load)**: Transform in staging, then load to warehouse
- **ELT (Extract, Load, Transform)**: Load raw data, transform in warehouse

**Real Product Company Scenario:**

**Use ETL when:**
- Data needs heavy transformation before loading
- You have compliance requirements (PII masking, HIPAA)
- Your warehouse is expensive (Redshift per-compute-hour)

```python
# ETL Example: Transform before loading
import pandas as pd

# Extract from Salesforce
salesforce_data = sf.query("SELECT * FROM Opportunities")

# Transform
df = pd.DataFrame(salesforce_data)
df['opportunity_amount'] = df['amount'].astype(float)
df['stage_category'] = df['stage'].map({
    'Prospecting': 'Early',
    'Negotiation': 'Late',
    'Closed Won': 'Won'
})

# Load to warehouse
df.to_sql('opportunities', warehouse_connection, if_exists='replace')
```

**Use ELT when:**
- Your warehouse is fast and cheap (BigQuery, Snowflake)
- You want flexible transformations
- Data scientists need raw data

```sql
-- ELT Example: Load raw, transform in warehouse
-- Step 1: Load raw (Fivetran or Airbyte)
CREATE TABLE raw_salesforce_opportunities AS
SELECT * FROM external_source;

-- Step 2: Transform (dbt)
CREATE TABLE stg_opportunities AS
SELECT 
    id as opportunity_id,
    amount::FLOAT as opportunity_amount,
    CASE 
        WHEN stage = 'Prospecting' THEN 'Early'
        WHEN stage = 'Negotiation' THEN 'Late'
        WHEN stage = 'Closed Won' THEN 'Won'
    END as stage_category,
    created_date
FROM raw_salesforce_opportunities;
```

**Interview Answer:** "For modern product companies, I'd recommend ELT with Snowflake/BigQuery and dbt because it's faster to implement, more flexible, and the warehouse is optimized for transformation queries."

---

## 🐍 PYTHON QUESTIONS (1)

### Q11: Build a Data Pipeline Script for Real-Time Metrics

**Real Product Company Scenario:**
Your analytics team needs to track feature adoption metrics every hour. Build a Python script that:
1. Pulls data from multiple APIs
2. Transforms it
3. Uploads to warehouse
4. Sends alerts on anomalies

```python
import requests
import pandas as pd
from datetime import datetime, timedelta
import logging

class MetricsPipeline:
    def __init__(self, api_keys):
        self.api_keys = api_keys
        self.logger = logging.getLogger(__name__)
    
    def extract_data(self):
        """Fetch from multiple sources"""
        # From Segment (CDP)
        segment_data = requests.get(
            'https://api.segment.com/v1/sources',
            auth=('workspace_token', '')
        ).json()
        
        # From Stripe
        stripe_revenue = requests.get(
            'https://api.stripe.com/v1/charges',
            params={'limit': 100, 'created[gte]': int((datetime.now() - timedelta(hours=1)).timestamp())},
            headers={'Authorization': f'Bearer {self.api_keys["stripe"]}'}
        ).json()
        
        return segment_data, stripe_revenue
    
    def transform_data(self, segment_data, stripe_data):
        """Clean and standardize"""
        # Convert to DataFrames
        df_segment = pd.DataFrame(segment_data.get('sources', []))
        df_stripe = pd.DataFrame(stripe_data.get('data', []))
        
        # Standardize timestamps
        df_segment['recorded_at'] = pd.to_datetime(df_segment['created_at'])
        df_stripe['created'] = pd.to_datetime(df_stripe['created'], unit='s')
        
        # Calculate hourly metrics
        metrics = {
            'timestamp': datetime.now(),
            'revenue_1h': df_stripe['amount'].sum() / 100,  # Stripe uses cents
            'transactions_1h': len(df_stripe),
            'segment_events': len(df_segment)
        }
        
        return pd.DataFrame([metrics])
    
    def load_to_warehouse(self, df):
        """Upload to Snowflake/BigQuery"""
        # Example: BigQuery
        from google.cloud import bigquery
        client = bigquery.Client()
        job = client.load_table_from_dataframe(
            df,
            'project.dataset.metrics_hourly'
        )
        job.result()  # Wait for completion
    
    def detect_anomalies(self, df):
        """Alert on unusual values"""
        recent_avg = df['revenue_1h'].tail(24).mean()
        current = df['revenue_1h'].iloc[-1]
        
        if abs(current - recent_avg) / recent_avg > 0.5:  # 50% deviation
            self.logger.warning(f"Revenue anomaly: {current} vs {recent_avg}")
            # Send Slack alert
            requests.post(
                'https://hooks.slack.com/...',
                json={'text': f'Revenue alert: {current}'}
            )
    
    def run(self):
        """Execute full pipeline"""
        try:
            segment, stripe = self.extract_data()
            df = self.transform_data(segment, stripe)
            self.load_to_warehouse(df)
            self.detect_anomalies(df)
            self.logger.info("Pipeline completed successfully")
        except Exception as e:
            self.logger.error(f"Pipeline failed: {e}")
            raise

# Schedule with Airflow or GitHub Actions
if __name__ == "__main__":
    pipeline = MetricsPipeline({
        'stripe': 'sk_...',
        'segment': 'workspace_...',
    })
    pipeline.run()
```

---

## 🎯 KEY TAKEAWAYS FOR PRODUCT COMPANIES
1. **Real-time vs Batch**: Know when to use each
2. **Multi-source data**: ETL/ELT to consolidate
3. **Customer segmentation**: Critical for growth
4. **Performance**: Dashboards must load in <3 seconds
5. **Data quality**: Single source of truth

## 📝 INTERVIEW SCENARIO SUMMARY
- ✅ Real-time dashboard design
- ✅ Customer segmentation/profiling
- ✅ Multi-tenant architecture
- ✅ Cohort analysis
- ✅ Performance debugging
- ✅ Data warehouse architecture
- ✅ Python data pipeline
