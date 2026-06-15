# Day 3 - A/B Testing, ML Integration & Advanced Analytics

## 🎯 POWER BI + DAX QUESTIONS (5)

### Q1: Build an A/B Testing Dashboard with Statistical Significance

**Definition:**
A/B testing compares two versions (A and B) to see which performs better. Statistical significance tells you if the difference is real or just luck.

**Real Product Company Scenario (Netflix, Uber, Airbnb):**
You're testing:
- Button color change (Red vs Blue)
- Checkout flow redesign
- Homepage layout

Metrics to track:
- Click-through rate (CTR)
- Conversion rate
- Revenue per user
- Statistical significance (p-value)

**Code Examples:**

```dax
-- Basic metrics
Test_A_Visitors = CALCULATE(
    DISTINCTCOUNT(Sessions[UserID]),
    Tests[VariantID] = "A"
)

Test_B_Visitors = CALCULATE(
    DISTINCTCOUNT(Sessions[UserID]),
    Tests[VariantID] = "B"
)

Test_A_Conversions = CALCULATE(
    COUNTX(
        FILTER(Sessions, Sessions[Converted] = TRUE),
        Sessions[UserID]
    ),
    Tests[VariantID] = "A"
)

Test_B_Conversions = CALCULATE(
    COUNTX(
        FILTER(Sessions, Sessions[Converted] = TRUE),
        Sessions[UserID]
    ),
    Tests[VariantID] = "B"
)

-- Conversion rates
Test_A_CR = DIVIDE([Test_A_Conversions], [Test_A_Visitors])
Test_B_CR = DIVIDE([Test_B_Conversions], [Test_B_Visitors])

-- Difference
CR_Difference = [Test_B_CR] - [Test_A_CR]
CR_Percent_Lift = DIVIDE([CR_Difference], [Test_A_CR])

-- Statistical Significance (Chi-Square)
-- Note: Power BI doesn't have built-in stats, so we'll calculate Z-score as proxy
Standard_Error = SQRT(
    DIVIDE(
        [Test_A_CR] * (1 - [Test_A_CR]),
        [Test_A_Visitors]
    ) + DIVIDE(
        [Test_B_CR] * (1 - [Test_B_CR]),
        [Test_B_Visitors]
    )
)

Z_Score = DIVIDE([CR_Difference], [Standard_Error])

-- Approximate p-value (Z-score to p-value conversion)
-- Z > 1.96 = 95% confidence (p < 0.05)
-- Z > 2.58 = 99% confidence (p < 0.01)
Is_Significant_95 = ABS([Z_Score]) > 1.96
Is_Significant_99 = ABS([Z_Score]) > 2.58

Significance_Level = 
IF([Is_Significant_99], "99%",
    IF([Is_Significant_95], "95%",
        "Not Significant"
    )
)

-- Recommended variant
Winner = IF([Test_B_CR] > [Test_A_CR], "Test B", "Test A")
```

**SQL Equivalent:**

```sql
WITH test_metrics AS (
    SELECT 
        variant_id,
        COUNT(DISTINCT user_id) as visitors,
        SUM(CASE WHEN converted = TRUE THEN 1 ELSE 0 END) as conversions,
        ROUND(
            100.0 * SUM(CASE WHEN converted = TRUE THEN 1 ELSE 0 END) / 
            COUNT(DISTINCT user_id),
            4
        ) as conversion_rate
    FROM sessions
    WHERE test_name = 'checkout_redesign'
        AND test_date >= CURRENT_DATE - INTERVAL 14 DAY
    GROUP BY variant_id
),
chi_square_test AS (
    SELECT 
        variant_id,
        visitors,
        conversions,
        conversion_rate,
        
        -- Chi-square calculation
        POWER(
            (conversions - LAG(conversions) OVER (ORDER BY variant_id)) / 
            SQRT(LAG(conversions) OVER (ORDER BY variant_id)),
            2
        ) as chi_square,
        
        -- Z-score for proportion test
        (conversion_rate - LAG(conversion_rate) OVER (ORDER BY variant_id)) / 
        SQRT(
            (conversion_rate * (1 - conversion_rate) / visitors) +
            (LAG(conversion_rate) OVER (ORDER BY variant_id) * 
             (1 - LAG(conversion_rate) OVER (ORDER BY variant_id)) / 
             LAG(visitors) OVER (ORDER BY variant_id))
        ) as z_score
    FROM test_metrics
)
SELECT 
    variant_id,
    visitors,
    conversions,
    ROUND(conversion_rate, 4) as conversion_rate,
    ROUND(z_score, 4) as z_score,
    CASE 
        WHEN ABS(z_score) > 2.576 THEN '99% Significant'
        WHEN ABS(z_score) > 1.96 THEN '95% Significant'
        ELSE 'Not Significant'
    END as significance,
    CASE 
        WHEN conversion_rate > LAG(conversion_rate) OVER (ORDER BY variant_id) THEN 'Winner'
        ELSE 'Loser'
    END as result
FROM chi_square_test
ORDER BY variant_id;
```

**Python Equivalent:**

```python
import pandas as pd
from scipy.stats import chi2_contingency, norm
import numpy as np

# Load test data
df = pd.read_csv('ab_test_results.csv')

# Group by variant
test_a = df[df['variant'] == 'A']
test_b = df[df['variant'] == 'B']

# Calculate conversion rates
conv_a = test_a['converted'].sum()
visitors_a = len(test_a)
conv_rate_a = conv_a / visitors_a

conv_b = test_b['converted'].sum()
visitors_b = len(test_b)
conv_rate_b = conv_b / visitors_b

# Chi-square test
contingency_table = np.array([
    [conv_a, visitors_a - conv_a],
    [conv_b, visitors_b - conv_b]
])

chi2, p_value, dof, expected = chi2_contingency(contingency_table)

# Z-score calculation
pool_conversion = (conv_a + conv_b) / (visitors_a + visitors_b)
se = np.sqrt(pool_conversion * (1 - pool_conversion) * (1/visitors_a + 1/visitors_b))
z_score = (conv_rate_b - conv_rate_a) / se

# Results
results = {
    'Variant A': {
        'Conversions': conv_a,
        'Visitors': visitors_a,
        'Conversion Rate': f"{conv_rate_a:.4f}"
    },
    'Variant B': {
        'Conversions': conv_b,
        'Visitors': visitors_b,
        'Conversion Rate': f"{conv_rate_b:.4f}"
    },
    'Test Results': {
        'Chi-Square Statistic': f"{chi2:.4f}",
        'P-Value': f"{p_value:.6f}",
        'Z-Score': f"{z_score:.4f}",
        'Significance': 'SIGNIFICANT' if p_value < 0.05 else 'NOT SIGNIFICANT',
        'Winner': 'B' if conv_rate_b > conv_rate_a else 'A',
        'Lift': f"{((conv_rate_b / conv_rate_a - 1) * 100):.2f}%"
    }
}

print(pd.DataFrame(results).T)
```

**Interview Tips:**
- Know the difference: z-score (for proportions), t-test (for means), chi-square (for categories)
- p < 0.05 = 95% confidence (standard)
- p < 0.01 = 99% confidence (safer, but slower to reach)
- Sample size matters: small samples can't detect small differences
- Watch for peeking (stopping test early) - inflates significance

**Common Interview Question:**
"We ran an A/B test for 1 week. Test B has 52% conversion vs 50% for A. Can we declare B the winner?"

Answer: "No! Need to check sample size and p-value. With 1000 users/variant, 2% difference might not be significant. Need 2-4 weeks typically."

---

### Q2: Integrate ML Model Scores into Power BI Dashboard

**Definition:**
ML team built a churn prediction model. You need to visualize model outputs (churn scores 0-100) for business users.

**Real Product Company Scenario (SaaS - Hubspot, Intercom):**
ML model scores:
- Customer churn risk (0-100)
- Likelihood to upgrade (0-100)
- Support ticket volume forecast

Show:
- Distribution of scores
- Customers by risk tier
- Revenue impact of at-risk customers
- Recommended actions

**Code Examples:**

```dax
-- Import model predictions
Churn_Score = VALUES(MLPredictions[ChurnScore])  -- 0 to 100

-- Categorize into risk tiers
Churn_Risk_Tier = 
SWITCH(
    TRUE(),
    [Churn_Score] >= 80, "Critical (80-100)",
    [Churn_Score] >= 60, "High (60-79)",
    [Churn_Score] >= 40, "Medium (40-59)",
    "Low (0-39)"
)

-- Count customers by tier
Customers_in_Tier = DISTINCTCOUNT(Customers[CustomerID])

-- Revenue at risk
Revenue_at_Risk = CALCULATE(
    SUM(Contracts[AnnualValue]),
    FILTER(
        Customers,
        [Churn_Risk_Tier] IN {"Critical", "High"}
    )
)

-- Priority score for customer success team
CS_Priority = [Churn_Score] * [Customer_Lifetime_Value] / 10000

-- Expected churn impact
Expected_Churn_Revenue = CALCULATE(
    SUMX(
        VALUES(Customers[CustomerID]),
        [Customer_Lifetime_Value] * ([Churn_Score] / 100)
    )
)

-- Model confidence (if available)
Model_Confidence = VALUES(MLPredictions[ModelConfidence])  -- 0.0 to 1.0

-- Flag high-confidence predictions
High_Confidence_Alert = IF([Model_Confidence] > 0.85, "Alert", "Monitor")
```

**SQL: Store predictions**

```sql
-- Create predictions table (updated daily by ML pipeline)
CREATE TABLE ml_predictions_churn (
    customer_id INT,
    prediction_date DATE,
    churn_score DECIMAL(5,2),  -- 0-100
    churn_probability DECIMAL(3,2),  -- 0-1
    confidence DECIMAL(3,2),  -- Model confidence 0-1
    feature_importance VARCHAR(500),  -- Top 3 factors
    model_version INT,
    predicted_churn_date DATE,  -- When model predicts churn
    PRIMARY KEY (customer_id, prediction_date)
);

-- Join with customer data for dashboard
SELECT 
    c.customer_id,
    c.name,
    ct.annual_value,
    mp.churn_score,
    mp.confidence,
    CASE 
        WHEN mp.churn_score >= 80 THEN 'Critical'
        WHEN mp.churn_score >= 60 THEN 'High'
        WHEN mp.churn_score >= 40 THEN 'Medium'
        ELSE 'Low'
    END as risk_tier,
    ct.annual_value * (mp.churn_score / 100) as revenue_at_risk,
    mp.feature_importance,
    mp.predicted_churn_date
FROM customers c
JOIN contracts ct ON c.customer_id = ct.customer_id
JOIN ml_predictions_churn mp ON c.customer_id = mp.customer_id
    AND mp.prediction_date = CURRENT_DATE
WHERE mp.churn_score >= 40  -- Only at-risk
ORDER BY revenue_at_risk DESC;
```

**Interview Tips:**
- ML models aren't always right - show confidence scores
- Include top features (why is customer at risk?)
- Enable action: "Call top 50 at-risk customers"
- Track model performance over time (are predictions accurate?)
- Handle drift: model quality degrades if data changes

---

### Q3: KPI Hierarchy Dashboard with Drill-Down

**Definition:**
Create interactive KPI navigation: Company → Region → Territory → Sales Rep

**Real Product Company Scenario:**
CFO needs to drill from $100M revenue down to individual rep performance.

```dax
-- Define KPI at each level
Revenue = SUM(Sales[Amount])

-- Target (dynamic by level)
Target = 
IF(
    ISINSCOPE(SalesReps[SalesRepID]),
    VALUES(SalesReps[RepTarget]),
    IF(
        ISINSCOPE(Territory[TerritoryID]),
        VALUES(Territory[TerritoryTarget]),
        IF(
            ISINSCOPE(Region[RegionID]),
            VALUES(Region[RegionTarget]),
            VALUES(Company[AnnualTarget])
        )
    )
)

-- Variance (vs target)
Revenue_Variance = [Revenue] - [Target]
Revenue_Variance_Pct = DIVIDE([Revenue_Variance], [Target])

-- YoY Growth
Revenue_LY = CALCULATE(
    [Revenue],
    DATEADD(Calendar[Date], -1, YEAR)
)
Revenue_Growth_Pct = DIVIDE([Revenue] - [Revenue_LY], [Revenue_LY])

-- Ranking (who's top performer?)
Rank_by_Revenue = RANKX(
    ALL(SalesReps[SalesRepID]),
    [Revenue],
    ,
    DESC
)

-- Traffic light status
Status = 
IF(
    [Revenue_Variance_Pct] >= 0.1, "🟢 Exceeding",
    IF(
        [Revenue_Variance_Pct] >= -0.1, "🟡 On Track",
        "🔴 Below Target"
    )
)
```

**Interview Tip:** Use ISINSCOPE to detect which level user is viewing, then calculate metrics accordingly.

---

### Q4: Attribution Modeling - Multi-Touch Attribution

**Definition:**
Customer touches multiple channels before converting:
- See Instagram ad → Click email → Visit website → Buy

How do you credit each channel?

**Real Product Company Scenario (Uber, DoorDash - multi-channel acquisition):**

```dax
-- Touch points before conversion
Final_Click_Attribution = 
IF(
    Sessions[IsConverting],
    VALUES(Sessions[LastChannel]),
    BLANK()
)

-- All channels in journey
Journey_Channels = 
CALCULATE(
    CONCATENATEX(
        VALUES(Sessions[Channel]),
        Sessions[Channel],
        " → "
    ),
    FILTER(
        Sessions,
        Sessions[UserID] = SELECTEDVALUE(Customers[CustomerID])
    )
)

-- Time to convert (session count)
Sessions_to_Conversion = 
CALCULATE(
    DISTINCTCOUNT(Sessions[SessionID]),
    FILTER(
        Sessions,
        Sessions[UserID] = VALUES(Customers[CustomerID])
            && Sessions[SessionDate] <= MAX(Sessions[SessionDate])
    )
)

-- Linear attribution (credit all channels equally)
Linear_Attribution = 
DIVIDE(
    1,
    [Sessions_to_Conversion]
)

-- Time-decay attribution (recent channels get more credit)
Time_Decay_Attribution = 
IF(
    Sessions[IsConverting],
    DIVIDE(
        DATEDIFF(Sessions[SessionDate], MAX(Sessions[SessionDate]), DAY) + 1,
        CALCULATE(
            SUM(DATEDIFF(Sessions[SessionDate], MAX(Sessions[SessionDate]), DAY) + 1)
        )
    ),
    BLANK()
)
```

**SQL Equivalent:**

```sql
WITH user_journey AS (
    SELECT 
        user_id,
        session_id,
        channel,
        session_date,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY session_date) as touch_sequence,
        CASE WHEN converted = TRUE THEN 1 ELSE 0 END as is_converting,
        
        -- Total touches in journey
        COUNT(*) OVER (PARTITION BY user_id) as total_touches,
        
        -- Days from first touch
        DATEDIFF(DAY, 
            FIRST_VALUE(session_date) OVER (PARTITION BY user_id ORDER BY session_date),
            MAX(session_date) OVER (PARTITION BY user_id ORDER BY session_date)
        ) + 1 as days_to_convert
    FROM sessions
    WHERE converted = TRUE
)
SELECT 
    user_id,
    channel,
    touch_sequence,
    total_touches,
    is_converting,
    
    -- Linear attribution
    ROUND(1.0 / total_touches, 4) as linear_attribution,
    
    -- First touch
    CASE WHEN touch_sequence = 1 THEN 1 ELSE 0 END as first_touch,
    
    -- Last touch
    CASE WHEN touch_sequence = total_touches THEN 1 ELSE 0 END as last_touch,
    
    -- Time-decay (exponential)
    ROUND(
        POWER(2, touch_sequence - 1) / 
        (POWER(2, total_touches) - 1),
        4
    ) as time_decay_attribution
FROM user_journey
WHERE is_converting = 1
ORDER BY user_id, touch_sequence;
```

---

### Q5: Real-Time Anomaly Detection in KPI Dashboards

**Definition:**
Automatically flag when KPI deviates from expected range (e.g., revenue drops 20% unexpectedly).

**Real Product Company Scenario:**

```dax
-- Daily revenue (last 90 days baseline)
Daily_Revenue = SUM(Sales[Amount])

-- 90-day average (baseline)
Baseline_Revenue = 
CALCULATE(
    AVERAGE(Sales[Amount]),
    DATESBETWEEN(
        Calendar[Date],
        TODAY() - 90,
        TODAY() - 1
    )
)

-- Standard deviation
Revenue_StdDev = 
CALCULATE(
    STDEVX.P(VALUES(Calendar[Date]), [Daily_Revenue]),
    DATESBETWEEN(
        Calendar[Date],
        TODAY() - 90,
        TODAY() - 1
    )
)

-- Z-score (how many std devs from mean?)
Revenue_ZScore = DIVIDE(
    [Daily_Revenue] - [Baseline_Revenue],
    [Revenue_StdDev]
)

-- Alert if Z-score > 2 (99% confidence)
Revenue_Anomaly = 
IF(
    ABS([Revenue_ZScore]) > 2,
    "🚨 ANOMALY DETECTED",
    "✓ Normal"
)

-- Alert severity
Anomaly_Severity = 
IF(
    ABS([Revenue_ZScore]) > 3, "Critical",
    IF(ABS([Revenue_ZScore]) > 2, "Warning", "OK")
)
```

---

## 🗄️ SQL QUESTIONS (3)

### Q6: A/B Test Statistical Significance Query

**Real Product Company Scenario:**
"Should we ship variant B?" - requires statistical proof.

```sql
WITH test_data AS (
    SELECT 
        variant,
        COUNT(DISTINCT user_id) as sample_size,
        SUM(CASE WHEN converted = TRUE THEN 1 ELSE 0 END) as conversions,
        ROUND(
            100.0 * SUM(CASE WHEN converted = TRUE THEN 1 ELSE 0 END) /
            COUNT(DISTINCT user_id),
            4
        ) as conversion_rate
    FROM ab_test
    WHERE test_name = 'homepage_redesign'
        AND test_start_date >= CURRENT_DATE - INTERVAL 21 DAY
    GROUP BY variant
),
stats AS (
    SELECT 
        variant,
        sample_size,
        conversions,
        conversion_rate,
        
        -- Pooled conversion rate
        SUM(conversions) OVER () / SUM(sample_size) OVER () as pooled_rate,
        
        -- Standard error
        SQRT(
            (SUM(conversions) OVER () / SUM(sample_size) OVER ()) *
            (1 - SUM(conversions) OVER () / SUM(sample_size) OVER ()) *
            (1.0 / sample_size)
        ) as standard_error,
        
        -- Chi-square statistic
        POWER(
            (conversions - (SUM(conversions) OVER () / SUM(sample_size) OVER () * sample_size)) /
            SQRT(SUM(conversions) OVER () / SUM(sample_size) OVER () * sample_size),
            2
        ) as chi_square
    FROM test_data
),
results AS (
    SELECT 
        variant,
        sample_size,
        conversions,
        ROUND(conversion_rate, 4) as conversion_rate,
        ROUND(chi_square, 4) as chi_square_stat,
        
        -- Interpret significance
        CASE 
            WHEN chi_square >= 6.635 THEN 'Significant at 99%'
            WHEN chi_square >= 3.841 THEN 'Significant at 95%'
            ELSE 'Not Significant'
        END as significance,
        
        -- Declare winner
        CASE 
            WHEN conversion_rate = MAX(conversion_rate) OVER () 
                AND chi_square >= 3.841 THEN 'WINNER'
            WHEN conversion_rate = MAX(conversion_rate) OVER () THEN 'Leading (not sig)'
            ELSE 'Loser'
        END as result,
        
        -- Lift
        ROUND(
            100 * (conversion_rate / LAG(conversion_rate) OVER (ORDER BY variant) - 1),
            2
        ) as lift_pct
    FROM stats
)
SELECT * FROM results ORDER BY variant;
```

---

### Q7: Retention Cohort with Statistical Trending

**Real Product Company Scenario:**
"Is retention improving month-over-month?"

```sql
WITH cohorts AS (
    SELECT 
        DATE_TRUNC('month', signup_date)::DATE as cohort_month,
        DATE_TRUNC('month', activity_date)::DATE as activity_month,
        user_id
    FROM user_activity
),
cohort_retention AS (
    SELECT 
        cohort_month,
        DATE_DIFF(month, cohort_month, activity_month) as cohort_age,
        COUNT(DISTINCT user_id) as active_users
    FROM cohorts
    GROUP BY cohort_month, DATE_DIFF(month, cohort_month, activity_month)
),
retention_rate AS (
    SELECT 
        cohort_month,
        cohort_age,
        active_users,
        FIRST_VALUE(active_users) OVER (PARTITION BY cohort_month ORDER BY cohort_age) as cohort_size,
        ROUND(
            100.0 * active_users / FIRST_VALUE(active_users) OVER (PARTITION BY cohort_month ORDER BY cohort_age),
            2
        ) as retention_pct,
        
        -- Trend: Month over month change
        LAG(active_users) OVER (PARTITION BY cohort_age ORDER BY cohort_month) as prev_month_active,
        
        -- Calculate trend slope
        (active_users - LAG(active_users) OVER (PARTITION BY cohort_age ORDER BY cohort_month)) /
        NULLIF(LAG(active_users) OVER (PARTITION BY cohort_age ORDER BY cohort_month), 0) as cohort_age_trend
    FROM cohort_retention
)
SELECT 
    cohort_month,
    cohort_age,
    active_users,
    cohort_size,
    retention_pct,
    ROUND(cohort_age_trend * 100, 2) as trend_pct_change,
    CASE 
        WHEN cohort_age_trend > 0.05 THEN 'Improving'
        WHEN cohort_age_trend < -0.05 THEN 'Declining'
        ELSE 'Stable'
    END as trend_direction
FROM retention_rate
WHERE cohort_month >= CURRENT_DATE - INTERVAL 12 MONTH
ORDER BY cohort_month DESC, cohort_age;
```

---

### Q8: Advanced Analytics - Price Elasticity

**Real Product Company Scenario (E-commerce, Uber pricing):**
"What happens to sales volume if we raise prices 10%?"

```sql
WITH daily_price_volume AS (
    SELECT 
        product_id,
        DATE(order_date) as date,
        price,
        COUNT(order_id) as order_count,
        SUM(quantity) as quantity_sold,
        SUM(amount) as revenue
    FROM orders
    WHERE DATE(order_date) >= CURRENT_DATE - INTERVAL 180 DAY
    GROUP BY product_id, DATE(order_date), price
),
lagged_data AS (
    SELECT 
        product_id,
        date,
        price,
        order_count,
        quantity_sold,
        revenue,
        
        -- Price change from previous day
        LAG(price) OVER (PARTITION BY product_id ORDER BY date) as prev_price,
        ROUND(
            100.0 * (price - LAG(price) OVER (PARTITION BY product_id ORDER BY date)) /
            LAG(price) OVER (PARTITION BY product_id ORDER BY date),
            2
        ) as price_change_pct,
        
        -- Volume change from previous day
        LAG(quantity_sold) OVER (PARTITION BY product_id ORDER BY date) as prev_quantity,
        ROUND(
            100.0 * (quantity_sold - LAG(quantity_sold) OVER (PARTITION BY product_id ORDER BY date)) /
            LAG(quantity_sold) OVER (PARTITION BY product_id ORDER BY date),
            2
        ) as volume_change_pct
    FROM daily_price_volume
),
elasticity_calc AS (
    SELECT 
        product_id,
        ROUND(AVG(volume_change_pct) / NULLIF(AVG(price_change_pct), 0), 3) as price_elasticity,
        COUNT(*) as observation_count,
        ROUND(CORR(price_change_pct, volume_change_pct), 3) as correlation
    FROM lagged_data
    WHERE price_change_pct IS NOT NULL
        AND volume_change_pct IS NOT NULL
    GROUP BY product_id
)
SELECT 
    product_id,
    price_elasticity,
    CASE 
        WHEN price_elasticity < -1 THEN 'Elastic (sensitive to price)'
        WHEN price_elasticity BETWEEN -1 AND 0 THEN 'Inelastic (price sensitive)'
        WHEN price_elasticity >= 0 THEN 'Positive correlation (unusual)'
    END as elasticity_type,
    correlation,
    observation_count
FROM elasticity_calc
ORDER BY ABS(price_elasticity) DESC;
```

---

## 📊 DATA WAREHOUSE QUESTIONS (2)

### Q9: Event-Based Data Warehouse Architecture

**Real Product Company Scenario (Netflix, Spotify - tracking user behavior):**
You have billions of events:
- Page views
- Clicks
- Video plays
- Purchases

Design a warehouse that supports:
- Real-time dashboards
- Detailed user journey analysis
- Event-level drill-downs

**Code Examples:**

```sql
-- RAW events table (immutable)
CREATE TABLE raw_events (
    event_id VARCHAR PRIMARY KEY,
    user_id INT,
    event_type VARCHAR,
    event_timestamp TIMESTAMP,
    event_date DATE,
    properties JSONB,  -- Flexible: stores any data
    
    -- Partitioned by date for performance
    PARTITION BY RANGE (DATE(event_timestamp))
);

-- FACT table: Flattened events (optimized for BI)
CREATE TABLE fact_events (
    event_id VARCHAR,
    user_id INT,
    session_id VARCHAR,
    event_type_key INT,
    event_date_key INT,
    event_timestamp TIMESTAMP,
    
    -- Denormalized properties
    page_url VARCHAR,
    button_clicked VARCHAR,
    video_id VARCHAR,
    watch_duration_seconds INT,
    revenue_amount DECIMAL(12,2),
    
    -- Foreign keys
    FOREIGN KEY (user_id) REFERENCES dim_user(user_key),
    FOREIGN KEY (event_type_key) REFERENCES dim_event_type(event_type_key),
    FOREIGN KEY (event_date_key) REFERENCES dim_date(date_key)
);

-- Dimension: Event Types
CREATE TABLE dim_event_type (
    event_type_key INT,
    event_type_name VARCHAR,
    category VARCHAR,  -- 'engagement', 'commerce', 'technical'
    description TEXT
);

-- Mart: User Sessions (aggregated)
CREATE TABLE mart_user_sessions (
    session_id VARCHAR,
    user_id INT,
    session_start TIMESTAMP,
    session_end TIMESTAMP,
    duration_minutes INT,
    events_in_session INT,
    revenue_in_session DECIMAL(12,2),
    converted BOOLEAN,
    conversion_event VARCHAR
);

-- Mart: User Daily Activity (for cohorts)
CREATE TABLE mart_user_daily (
    user_id INT,
    activity_date DATE,
    num_sessions INT,
    num_events INT,
    watch_minutes INT,
    revenue DECIMAL(12,2),
    last_event_type VARCHAR
);
```

**Design Decisions:**
- ✅ Raw events table: Immutable, JSON properties for flexibility
- ✅ Fact table: Flattened for fast queries
- ✅ Materialized marts: Pre-aggregated for dashboards
- ✅ Partitioning: By date for performance

---

### Q10: Real-Time Streaming Architecture

**Real Product Company Scenario (Uber real-time pricing):**
Need dashboards updated every 30 seconds, not nightly.

**Architecture:**

```
Application Events
    ↓
Kafka Topic (streaming)
    ↓
Apache Spark / Flink (stream processing)
    ↓
Snowflake / BigQuery (streaming inserts)
    ↓
Power BI (real-time dashboard)
```

**Code Examples:**

```python
# Python: Kafka consumer → Snowflake
from kafka import KafkaConsumer
from snowflake.connector import connect
import json
import logging

class RealtimeEventProcessor:
    def __init__(self, kafka_broker, snowflake_conn):
        self.consumer = KafkaConsumer(
            'events',
            bootstrap_servers=[kafka_broker],
            value_deserializer=lambda x: json.loads(x.decode('utf-8')),
            group_id='warehouse-loader'
        )
        self.sf_conn = snowflake_conn
    
    def process_events(self, batch_size=1000):
        """Read from Kafka, batch, and load to Snowflake"""
        events = []
        
        for message in self.consumer:
            event = message.value
            events.append(event)
            
            # Batch insert every 1000 events or 30 seconds
            if len(events) >= batch_size:
                self.batch_load(events)
                events = []
    
    def batch_load(self, events):
        """Insert batch into Snowflake"""
        try:
            cursor = self.sf_conn.cursor()
            
            # Use Snowflake VARIANT for JSON
            insert_sql = """
                INSERT INTO raw_events (event_id, user_id, event_type, event_timestamp, properties)
                VALUES (%(event_id)s, %(user_id)s, %(event_type)s, %(timestamp)s, PARSE_JSON(%(properties)s))
            """
            
            cursor.executemany(insert_sql, events)
            cursor.close()
            
            logging.info(f"Loaded {len(events)} events to Snowflake")
        
        except Exception as e:
            logging.error(f"Error loading events: {e}")
            # Implement dead letter queue
            self.send_to_dlq(events)
    
    def send_to_dlq(self, events):
        """Send failed events to dead letter queue for retry"""
        dlq_producer = KafkaProducer(bootstrap_servers=['kafka:9092'])
        for event in events:
            dlq_producer.send('events-dlq', json.dumps(event).encode())
```

**SQL: Aggregate streaming data**

```sql
-- Real-time aggregation (refreshed every 30 sec)
CREATE DYNAMIC TABLE realtime_metrics AS
SELECT 
    DATE_TRUNC('MINUTE', event_timestamp) as minute,
    event_type,
    COUNT(*) as event_count,
    COUNT(DISTINCT user_id) as unique_users,
    SUM(CASE WHEN revenue_amount > 0 THEN revenue_amount ELSE 0 END) as revenue
FROM raw_events
WHERE event_timestamp >= CURRENT_TIMESTAMP - INTERVAL '1 HOUR'
GROUP BY DATE_TRUNC('MINUTE', event_timestamp), event_type;
```

---

## 🐍 PYTHON QUESTION (1)

### Q11: Statistical Testing & ML Model Monitoring

**Real Product Company Scenario:**
Your ML churn prediction model was 95% accurate 3 months ago. Now it's 78%. What happened?

```python
import pandas as pd
import numpy as np
from sklearn.metrics import roc_auc_score, precision_recall_curve, confusion_matrix
from scipy.stats import chi2_contingency
import logging
from datetime import datetime, timedelta

class MLModelMonitor:
    def __init__(self, model_name, warehouse_conn):
        self.model_name = model_name
        self.conn = warehouse_conn
        self.logger = logging.getLogger(__name__)
    
    def check_model_performance(self, days_back=30):
        """Check if model accuracy has degraded"""
        query = f"""
            SELECT 
                prediction_date,
                predicted_label,
                actual_label,
                prediction_probability
            FROM ml_predictions
            WHERE model_name = '{self.model_name}'
                AND prediction_date >= CURRENT_DATE - INTERVAL {days_back} DAY
        """
        
        df = pd.read_sql(query, self.conn)
        
        # Calculate metrics
        accuracy = (df['predicted_label'] == df['actual_label']).sum() / len(df)
        auc = roc_auc_score(df['actual_label'], df['prediction_probability'])
        
        # Precision/Recall
        precision, recall, _ = precision_recall_curve(df['actual_label'], df['prediction_probability'])
        
        # Confusion matrix
        tn, fp, fn, tp = confusion_matrix(df['actual_label'], df['predicted_label']).ravel()
        
        return {
            'accuracy': accuracy,
            'auc': auc,
            'precision': precision[-1],  # At threshold 0.5
            'recall': recall[-1],
            'true_positives': int(tp),
            'false_positives': int(fp),
            'true_negatives': int(tn),
            'false_negatives': int(fn)
        }
    
    def detect_data_drift(self):
        """Check if input data distribution has changed"""
        query = f"""
            SELECT 
                training_data_month,
                feature_col1,
                feature_col2,
                feature_col3
            FROM training_data
            UNION ALL
            SELECT 
                'current' as training_data_month,
                feature_col1,
                feature_col2,
                feature_col3
            FROM raw_events
            WHERE DATE(event_date) >= CURRENT_DATE - INTERVAL 30 DAY
        """
        
        df = pd.read_sql(query, self.conn)
        training_data = df[df['training_data_month'] != 'current']
        current_data = df[df['training_data_month'] == 'current']
        
        # Chi-square test for distribution drift
        features = ['feature_col1', 'feature_col2', 'feature_col3']
        drift_results = {}
        
        for feature in features:
            # Discretize for chi-square
            training_bins = pd.qcut(training_data[feature], q=5, duplicates='drop')
            current_bins = pd.qcut(current_data[feature], q=5, duplicates='drop')
            
            contingency_table = pd.crosstab(training_bins, current_bins)
            chi2, p_value, dof, expected = chi2_contingency(contingency_table)
            
            drift_results[feature] = {
                'chi2_statistic': chi2,
                'p_value': p_value,
                'is_drift': p_value < 0.05  # Significant drift if p < 0.05
            }
        
        return drift_results
    
    def compare_model_versions(self, model_v1_id, model_v2_id):
        """A/B test: Is new model better than old model?"""
        query = f"""
            SELECT 
                model_version,
                actual_label,
                prediction_probability
            FROM ml_predictions
            WHERE model_version IN ({model_v1_id}, {model_v2_id})
                AND prediction_date >= CURRENT_DATE - INTERVAL 7 DAY
        """
        
        df = pd.read_sql(query, self.conn)
        
        v1_data = df[df['model_version'] == model_v1_id]
        v2_data = df[df['model_version'] == model_v2_id]
        
        v1_auc = roc_auc_score(v1_data['actual_label'], v1_data['prediction_probability'])
        v2_auc = roc_auc_score(v2_data['actual_label'], v2_data['prediction_probability'])
        
        # Statistical test: z-test for AUC
        se = np.sqrt(
            (v1_auc * (1 - v1_auc) / len(v1_data)) +
            (v2_auc * (1 - v2_auc) / len(v2_data))
        )
        z_score = (v2_auc - v1_auc) / se
        
        return {
            'model_v1_auc': v1_auc,
            'model_v2_auc': v2_auc,
            'improvement': v2_auc - v1_auc,
            'z_score': z_score,
            'is_significant': abs(z_score) > 1.96  # 95% confidence
        }
    
    def run_full_monitoring(self):
        """Comprehensive model health check"""
        results = {
            'check_time': datetime.now(),
            'model_name': self.model_name,
            'performance': self.check_model_performance(),
            'data_drift': self.detect_data_drift(),
        }
        
        # Alert if performance degraded
        if results['performance']['accuracy'] < 0.85:
            self.logger.warning(
                f"⚠️ Model accuracy below threshold: {results['performance']['accuracy']:.2%}"
            )
        
        # Alert if data drift detected
        drift_features = [f for f, r in results['data_drift'].items() if r['is_drift']]
        if drift_features:
            self.logger.warning(
                f"⚠️ Data drift detected in features: {', '.join(drift_features)}"
            )
        
        return results

# USAGE
monitor = MLModelMonitor('churn_prediction_v2', warehouse_connection)
results = monitor.run_full_monitoring()

print(f"""
Model Health Report
===================
Accuracy: {results['performance']['accuracy']:.2%}
AUC: {results['performance']['auc']:.4f}
Precision: {results['performance']['precision']:.4f}
Recall: {results['performance']['recall']:.4f}

Data Drift:
{pd.DataFrame(results['data_drift']).T}
""")
```

---

## 🎯 KEY TAKEAWAYS (Day 3)

✅ **A/B Testing** - Statistical significance matters  
✅ **ML Integration** - Show predictions with confidence  
✅ **KPI Dashboards** - Drill-down with ISINSCOPE  
✅ **Attribution** - Multi-touch modeling  
✅ **Anomaly Detection** - Z-scores for alerts  
✅ **Event Warehousing** - JSONB for flexibility  
✅ **Real-Time Streaming** - Kafka → Snowflake pipeline  
✅ **Model Monitoring** - Detect drift & degradation  

---

## 🚀 INTERVIEW READINESS AFTER DAY 3

You can now:
- ✅ Design A/B test dashboards with statistical rigor
- ✅ Integrate ML predictions into BI tools
- ✅ Build real-time event warehouses
- ✅ Monitor model performance over time
- ✅ Handle attribution modeling

**Progress:** 66 interview questions completed (11 questions/day × 6 days)  
**Remaining:** 330 days of content (3,630+ more questions)

**You're 18% of the way through the year! 🔥**
