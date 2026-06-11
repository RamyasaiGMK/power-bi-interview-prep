# Day 1.2 - Advanced Product Company Challenges

## 📌 POWER BI + DAX QUESTIONS (5)

### Q1: How would you handle slowly changing dimensions in Power BI without increasing model size?

**Definition:**
SCD Type 2 creates new records for dimension changes, which can multiply your dimension table size. At scale, this becomes a problem.

**Real Product Company Scenario (Amazon, Shopify):**
You have 10 million products. Prices change weekly. Using SCD Type 2 creates 500 million product records (50+ versions each). Your Power BI model becomes 50GB.

**Solution: Hybrid Approach**

```dax
-- Instead of multiple product records in Power BI, use a bridge table
-- Dimension table: products (current version only)
-- Fact table: sales with product_version_key
-- Bridge table: product_versions maps versions to SCD attributes

-- In Power BI DAX:
Product_Price_at_Purchase = 
CALCULATE(
    VALUES(Products[Price]),
    FILTER(
        ProductVersionBridge,
        ProductVersionBridge[VersionDate] <= Sales[OrderDate]
    )
)

-- Or store versioning outside Power BI
Current_Price = CALCULATE(
    VALUES(Products[Price]),
    FILTER(Products, Products[IsCurrent] = 1)
)

Historical_Price_Measure = 
LOOKUPVALUE(
    HistoricalPrices[Price],
    HistoricalPrices[ProductID], Sales[ProductID],
    HistoricalPrices[EffectiveDate], Sales[OrderDate]
)
```

**SQL: Storage outside Power BI**

```sql
-- Keep SCD Type 2 in warehouse, Power BI gets views
CREATE TABLE product_history (
    product_id INT,
    price DECIMAL,
    version INT,
    effective_date DATE,
    expiration_date DATE
);

-- Power BI imports this view (minimal size)
CREATE VIEW dim_product_current AS
SELECT * FROM product_history
WHERE expiration_date = '9999-12-31';

-- For historical analysis, use calculated columns
CREATE VIEW v_sales_with_historical_price AS
SELECT 
    s.sale_id,
    s.product_id,
    s.sale_date,
    ph.price as price_at_sale  -- Lookup what price was on sale_date
FROM sales s
JOIN product_history ph 
    ON s.product_id = ph.product_id
    AND s.sale_date BETWEEN ph.effective_date AND ph.expiration_date;
```

**Interview Tip:** This shows you understand scale and can optimize for both Power BI and SQL warehouse.

---

### Q2: Build a Churn Prediction Model Output for Dashboards

**Real Product Company Scenario (SaaS companies like Intercom, Segment):**
Your ML team built a model predicting which customers will churn next month. How do you expose this in Power BI for the customer success team?

```dax
-- Import model predictions
Churn_Risk_Score = VALUES(ModelPredictions[ChurnScore])  -- 0.0 to 1.0

-- Categorize
Churn_Risk_Level = 
SWITCH(
    TRUE(),
    [Churn_Risk_Score] >= 0.8, "Critical",
    [Churn_Risk_Score] >= 0.6, "High",
    [Churn_Risk_Score] >= 0.4, "Medium",
    "Low"
)

-- Prioritize outreach
CS_Priority_Score = 
[Churn_Risk_Score] * [Customer_Lifetime_Value]  -- AI score × customer worth

-- Count at-risk customers
At_Risk_Customers = CALCULATE(
    DISTINCTCOUNT(Customers[CustomerID]),
    FILTER(Customers, [Churn_Risk_Level] IN {"Critical", "High"})
)

-- Revenue at risk
Revenue_At_Risk = CALCULATE(
    SUM(Contracts[AnnualValue]),
    FILTER(Customers, [Churn_Risk_Level] = "Critical")
)
```

**SQL: Store model outputs**

```sql
CREATE TABLE churn_predictions (
    customer_id INT,
    prediction_date DATE,
    churn_probability DECIMAL(3,2),
    risk_level VARCHAR,
    reason_codes VARCHAR,  -- Why is customer at risk?
    confidence_score DECIMAL(3,2),
    model_version INT
);

-- Join with contracts for revenue calculation
SELECT 
    c.customer_id,
    c.churn_probability,
    c.risk_level,
    ct.annual_value,
    ct.annual_value * c.churn_probability as expected_churn_impact,
    c.reason_codes
FROM churn_predictions c
JOIN contracts ct ON c.customer_id = ct.customer_id
WHERE c.risk_level IN ('High', 'Critical')
ORDER BY expected_churn_impact DESC;
```

**Python: ML model integration**

```python
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
import joblib

class ChurnPredictionPipeline:
    def __init__(self, model_path):
        self.model = joblib.load(model_path)
    
    def predict_churn(self, customer_features):
        """Predict churn for batch of customers"""
        df = pd.DataFrame(customer_features)
        
        # Features for model
        X = df[['login_count_30d', 'features_used', 'days_since_signup',
                'support_tickets', 'api_errors', 'annual_value']]
        
        # Predict
        churn_proba = self.model.predict_proba(X)[:, 1]
        df['churn_probability'] = churn_proba
        
        # Categorize
        df['risk_level'] = pd.cut(df['churn_probability'],
                                   bins=[0, 0.4, 0.6, 0.8, 1.0],
                                   labels=['Low', 'Medium', 'High', 'Critical'])
        
        return df
    
    def upload_to_warehouse(self, df):
        from sqlalchemy import create_engine
        engine = create_engine('snowflake://...')
        df.to_sql('churn_predictions', engine, if_exists='replace')

# Run daily
pipeline = ChurnPredictionPipeline('models/churn_model.pkl')
customers = get_active_customers()  # From database
predictions = pipeline.predict_churn(customers)
pipeline.upload_to_warehouse(predictions)
```

---

### Q3: Design a Funnel Analysis Dashboard

**Real Product Company Scenario (Uber, DoorDash, Airbnb):**
Track user progression through your product:
- Sign up → Verify email → Complete profile → First purchase → Repeat purchase

Which step loses the most users? How does conversion differ by region/device?

```dax
-- Step 1: Define each funnel step
Signup_Users = DISTINCTCOUNT(Users[UserID])
Email_Verified = CALCULATE(DISTINCTCOUNT(Users[UserID]), Users[EmailVerified] = TRUE)
Profile_Complete = CALCULATE(DISTINCTCOUNT(Users[UserID]), Users[ProfileComplete] = TRUE)
First_Purchase = CALCULATE(DISTINCTCOUNT(Users[UserID]), Users[HasPurchase] = TRUE)

-- Step 2: Conversion rates
Signup_to_Verify_Rate = DIVIDE([Email_Verified], [Signup_Users])
Verify_to_Profile_Rate = DIVIDE([Profile_Complete], [Email_Verified])
Profile_to_Purchase_Rate = DIVIDE([First_Purchase], [Profile_Complete])

-- Step 3: Cumulative conversion
Overall_to_Purchase_Rate = DIVIDE([First_Purchase], [Signup_Users])

-- Step 4: Cohort analysis (by signup month)
Cohort_Conversion = 
CALCULATE(
    DIVIDE([First_Purchase], [Signup_Users]),
    ALLEXCEPT(Calendar, Calendar[MonthYear])
)

-- Step 5: Find bottlenecks
Dropoff_at_Verify = [Signup_Users] - [Email_Verified]
Dropoff_at_Profile = [Email_Verified] - [Profile_Complete]
Dropoff_at_Purchase = [Profile_Complete] - [First_Purchase]
```

**SQL: Detailed funnel query**

```sql
WITH funnel_steps AS (
    SELECT 
        user_id,
        MIN(CASE WHEN event_type = 'signup' THEN event_date END) as signup_date,
        MIN(CASE WHEN event_type = 'email_verified' THEN event_date END) as verify_date,
        MIN(CASE WHEN event_type = 'profile_complete' THEN event_date END) as profile_date,
        MIN(CASE WHEN event_type = 'first_purchase' THEN event_date END) as purchase_date
    FROM user_events
    GROUP BY user_id
),
funnel_analysis AS (
    SELECT 
        COUNT(CASE WHEN signup_date IS NOT NULL THEN user_id END) as signed_up,
        COUNT(CASE WHEN verify_date IS NOT NULL THEN user_id END) as verified,
        COUNT(CASE WHEN profile_date IS NOT NULL THEN user_id END) as profile_complete,
        COUNT(CASE WHEN purchase_date IS NOT NULL THEN user_id END) as made_purchase
    FROM funnel_steps
)
SELECT 
    signed_up,
    verified,
    profile_complete,
    made_purchase,
    ROUND(100.0 * verified / signed_up, 2) as verify_rate,
    ROUND(100.0 * profile_complete / signed_up, 2) as profile_rate,
    ROUND(100.0 * made_purchase / signed_up, 2) as purchase_rate,
    signed_up - verified as verify_dropoff,
    verified - profile_complete as profile_dropoff,
    profile_complete - made_purchase as purchase_dropoff
FROM funnel_analysis;
```

---

### Q4: Build a Retention Cohort Table

**Real Product Company Scenario:**
Track how many users from each signup cohort are still active after 1, 3, 6, 12 months.

```dax
-- Retention measure by cohort
Retention_Rate = DIVIDE(
    CALCULATE(
        DISTINCTCOUNT(Users[UserID]),
        FILTER(
            ALL(Calendar),
            Calendar[Date] >= VALUES(CohortDate[Date])
        )
    ),
    DISTINCTCOUNT(Users[UserID])
)

-- Month 0 (signup month)
Month_0_Active = DISTINCTCOUNT(Users[UserID])

-- Month 3 Active (same cohort, 3 months later)
Month_3_Retention = 
CALCULATE(
    DISTINCTCOUNT(Users[UserID]),
    FILTER(
        ALL(Calendar),
        DATEDIFF(
            Calendar[Date],
            VALUES(Users[SignupDate]),
            MONTH
        ) >= 3
    )
)
```

**SQL: Classic cohort table**

```sql
WITH user_cohorts AS (
    SELECT 
        user_id,
        DATE_TRUNC('month', signup_date) as cohort_month,
        DATE_TRUNC('month', activity_date) as activity_month,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY activity_date) as activity_rank
    FROM user_activity
),
first_activity AS (
    SELECT 
        cohort_month,
        activity_month,
        DATEDIFF(month, cohort_month, activity_month) as cohort_age,
        COUNT(DISTINCT user_id) as active_users
    FROM user_cohorts
    WHERE activity_rank <= 1 OR DATEDIFF(month, cohort_month, activity_month) <= 12
    GROUP BY cohort_month, activity_month
)
SELECT 
    cohort_month,
    SUM(CASE WHEN cohort_age = 0 THEN active_users END) as month_0,
    SUM(CASE WHEN cohort_age = 1 THEN active_users END) as month_1,
    SUM(CASE WHEN cohort_age = 3 THEN active_users END) as month_3,
    SUM(CASE WHEN cohort_age = 6 THEN active_users END) as month_6,
    SUM(CASE WHEN cohort_age = 12 THEN active_users END) as month_12
FROM first_activity
GROUP BY cohort_month
ORDER BY cohort_month DESC;
```

---

### Q5: Advanced - Build a Recommendation Engine Output Dashboard

**Real Product Company Scenario (Netflix, Spotify, Amazon):**
ML team built a recommendation model. Show:
- Top recommendations per user
- CTR (Click-Through Rate) of recommendations
- Revenue impact of recommendations

```dax
Recommended_Items = 
VALUES(Recommendations[RecommendedProductID])

Recommendation_CTR = DIVIDE(
    [Recommendations_Clicked],
    [Recommendations_Shown]
)

Revenue_from_Recommendations = CALCULATE(
    SUM(Orders[Amount]),
    FILTER(
        Orders,
        Orders[ProductID] IN VALUES(Recommendations[RecommendedProductID])
    )
)

Rec_ROI = DIVIDE(
    [Revenue_from_Recommendations],
    [ML_Model_Cost]  -- Account for infrastructure
)
```

**SQL: Track recommendation effectiveness**

```sql
SELECT 
    r.recommendation_id,
    r.user_id,
    r.recommended_product_id,
    r.recommendation_score,
    COUNT(CASE WHEN e.event_type = 'shown' THEN 1 END) as times_shown,
    COUNT(CASE WHEN e.event_type = 'clicked' THEN 1 END) as times_clicked,
    COUNT(CASE WHEN o.order_id IS NOT NULL THEN 1 END) as conversions,
    SUM(o.amount) as revenue_generated,
    ROUND(
        100.0 * COUNT(CASE WHEN e.event_type = 'clicked' THEN 1 END) / 
                COUNT(CASE WHEN e.event_type = 'shown' THEN 1 END),
        2
    ) as ctr_pct
FROM recommendations r
LEFT JOIN events e ON r.recommendation_id = e.recommendation_id
LEFT JOIN orders o ON r.user_id = o.user_id 
    AND r.recommended_product_id = o.product_id
    AND o.order_date > r.recommendation_date
GROUP BY r.recommendation_id, r.user_id, r.recommended_product_id, r.recommendation_score
ORDER BY revenue_generated DESC;
```

---

## 🗄️ SQL QUESTIONS (3)

### Q6: Write a Query to Find Your Top 10% of Customers by Revenue (With Confidence)

**Real Scenario:** "Use the PERCENTILE function to segment customers accurately"

```sql
WITH customer_spending AS (
    SELECT 
        customer_id,
        SUM(amount) as total_spent,
        COUNT(DISTINCT order_id) as order_count,
        MAX(order_date) as last_order_date,
        PERCENT_RANK() OVER (ORDER BY SUM(amount)) as spending_percentile
    FROM orders
    GROUP BY customer_id
)
SELECT 
    customer_id,
    total_spent,
    order_count,
    last_order_date,
    CASE 
        WHEN spending_percentile >= 0.90 THEN 'Top 10%'
        WHEN spending_percentile >= 0.75 THEN 'Top 25%'
        WHEN spending_percentile >= 0.50 THEN 'Top 50%'
        ELSE 'Bottom 50%'
    END as segment
FROM customer_spending
WHERE spending_percentile >= 0.90
ORDER BY total_spent DESC;
```

---

### Q7: Identify Customer Lifetime Value (CLV) Anomalies

**Real Scenario:** "Our top customers suddenly have zero activity. Alert me!"

```sql
WITH customer_metrics AS (
    SELECT 
        customer_id,
        SUM(amount) as lifetime_value,
        COUNT(DISTINCT DATE(order_date)) as days_active,
        MAX(order_date) as last_purchase,
        DATE(CURRENT_DATE) - MAX(order_date) as days_since_purchase,
        AVG(amount) as avg_order_value,
        STDDEV(amount) as stddev_order_value
    FROM orders
    GROUP BY customer_id
),
anomalies AS (
    SELECT 
        customer_id,
        lifetime_value,
        last_purchase,
        days_since_purchase,
        CASE 
            WHEN days_since_purchase > 90 AND lifetime_value > 10000 THEN 'HIGH_VALUE_INACTIVE'
            WHEN ABS(avg_order_value - stddev_order_value) > 3 * stddev_order_value THEN 'UNUSUAL_SPENDING'
            WHEN days_since_purchase > 30 * 12 THEN 'DORMANT'
        END as anomaly_type
    FROM customer_metrics
    WHERE (days_since_purchase > 90 AND lifetime_value > 10000)
        OR (ABS(avg_order_value - stddev_order_value) > 3 * stddev_order_value)
)
SELECT * FROM anomalies ORDER BY lifetime_value DESC;
```

---

### Q8: Analyze Feature Usage Impact on Retention

**Real Scenario:** "Which features drive retention? Should we focus marketing on them?"

```sql
WITH feature_usage AS (
    SELECT 
        u.user_id,
        f.feature_name,
        COUNT(*) as usage_count,
        CASE WHEN u.last_active > DATE_SUB(CURRENT_DATE, INTERVAL 30 DAY) THEN 1 ELSE 0 END as is_active_30d
    FROM user_events e
    JOIN users u ON e.user_id = u.user_id
    JOIN features f ON e.feature_id = f.feature_id
    WHERE e.event_date >= DATE_SUB(CURRENT_DATE, INTERVAL 90 DAY)
    GROUP BY u.user_id, f.feature_name
),
feature_impact AS (
    SELECT 
        feature_name,
        COUNT(DISTINCT user_id) as users_used,
        SUM(CASE WHEN is_active_30d = 1 THEN 1 ELSE 0 END) as retained_users,
        ROUND(
            100.0 * SUM(CASE WHEN is_active_30d = 1 THEN 1 ELSE 0 END) / 
            COUNT(DISTINCT user_id),
            2
        ) as retention_rate,
        ROUND(AVG(usage_count), 2) as avg_usage_frequency
    FROM feature_usage
    GROUP BY feature_name
)
SELECT * FROM feature_impact
ORDER BY retention_rate DESC;
```

---

## 📊 DATA WAREHOUSE QUESTIONS (2)

### Q9: Design a Data Warehouse for Real-Time Reporting (vs Batch)

**Real Scenario:**
Your CEO refreshes the dashboard every 5 minutes. Your nightly ETL doesn't cut it anymore.

**Architecture Decision:**

```
Option 1: Traditional DW (Batch ETL)
- Pros: Cost-effective, simple
- Cons: Stale data (12+ hours old)

Option 2: Real-time Stream (Kafka + Spark)
- Pros: Live data
- Cons: Complex, expensive

Option 3: Hybrid (Recommended)
- Real-time mart for dashboards (updated every 5 min)
- Full warehouse updated nightly
```

```sql
-- Real-time mart (refreshed every 5 minutes)
CREATE TABLE mart_sales_realtime (
    sales_date DATE,
    revenue_total DECIMAL(15,2),
    transaction_count INT,
    unique_customers INT,
    top_product_id VARCHAR,
    last_updated TIMESTAMP
);

-- Trigger: Update on every transaction
CREATE TRIGGER trg_update_realtime_mart
AFTER INSERT ON transactions
FOR EACH ROW
BEGIN
    UPDATE mart_sales_realtime
    SET 
        revenue_total = revenue_total + NEW.amount,
        transaction_count = transaction_count + 1,
        last_updated = NOW()
    WHERE sales_date = DATE(NEW.transaction_date);
END;

-- Full warehouse (updated nightly)
CREATE TABLE fact_sales_daily (
    date_key INT,
    customer_key INT,
    product_key INT,
    revenue_amount DECIMAL(12,2),
    transaction_count INT
);
```

---

### Q10: Build a Metadata-Driven DW (Data Dictionary)

**Real Scenario:**
"What does field X mean? Where does it come from? When was it last updated?"

```sql
-- Metadata tables
CREATE TABLE table_metadata (
    table_id INT,
    table_name VARCHAR,
    description VARCHAR,
    source_system VARCHAR,
    refresh_frequency VARCHAR,
    last_refreshed TIMESTAMP,
    row_count INT,
    size_mb DECIMAL
);

CREATE TABLE column_metadata (
    column_id INT,
    table_id INT,
    column_name VARCHAR,
    data_type VARCHAR,
    description VARCHAR,
    business_definition VARCHAR,
    source_column VARCHAR,
    transformation_logic TEXT,
    null_percentage DECIMAL,
    unique_values INT,
    FOREIGN KEY (table_id) REFERENCES table_metadata(table_id)
);

CREATE TABLE data_lineage (
    source_system VARCHAR,
    source_table VARCHAR,
    target_table VARCHAR,
    transformation_type VARCHAR,  -- direct_copy, calculated, aggregated
    dbt_model VARCHAR,
    documentation_url VARCHAR
);

-- Query: Data dictionary for analysts
SELECT 
    t.table_name,
    c.column_name,
    c.business_definition,
    c.data_type,
    CONCAT(c.null_percentage, '%') as null_rate,
    c.source_column,
    t.refresh_frequency,
    t.last_refreshed
FROM table_metadata t
JOIN column_metadata c ON t.table_id = c.table_id
WHERE t.table_name = 'fact_orders'
ORDER BY c.column_name;
```

---

## 🐍 PYTHON QUESTIONS (1-2)

### Q11: Advanced - Build a Data Quality Monitoring System

**Real Product Company Scenario:**
You have 50+ data sources. How do you automatically detect data quality issues (missing data, duplicates, outliers)?

```python
import pandas as pd
import numpy as np
from datetime import datetime
import logging

class DataQualityMonitor:
    def __init__(self, warehouse_conn):
        self.conn = warehouse_conn
        self.logger = logging.getLogger(__name__)
        self.quality_scores = {}
    
    def check_completeness(self, df, table_name):
        """Check for missing data"""
        missing_pct = (df.isnull().sum() / len(df) * 100).to_dict()
        
        results = {
            'table': table_name,
            'check_type': 'completeness',
            'timestamp': datetime.now(),
            'missing_columns': missing_pct,
            'passed': all(v < 5 for v in missing_pct.values())  -- Alert if >5% missing
        }
        
        return results
    
    def check_uniqueness(self, df, table_name, key_columns):
        """Check for duplicates"""
        duplicates = df[key_columns].duplicated().sum()
        duplicate_pct = (duplicates / len(df) * 100) if len(df) > 0 else 0
        
        results = {
            'table': table_name,
            'check_type': 'uniqueness',
            'key_columns': key_columns,
            'duplicate_count': int(duplicates),
            'duplicate_pct': round(duplicate_pct, 2),
            'passed': duplicate_pct == 0
        }
        
        return results
    
    def check_validity(self, df, table_name, validation_rules):
        """Check data type and value validity"""
        issues = []
        
        for column, rules in validation_rules.items():
            if 'min' in rules:
                invalid = (df[column] < rules['min']).sum()
                if invalid > 0:
                    issues.append(f"{column}: {invalid} values below {rules['min']}")
            
            if 'max' in rules:
                invalid = (df[column] > rules['max']).sum()
                if invalid > 0:
                    issues.append(f"{column}: {invalid} values above {rules['max']}")
            
            if 'allowed_values' in rules:
                invalid = ~df[column].isin(rules['allowed_values']).sum()
                if invalid > 0:
                    issues.append(f"{column}: {invalid} invalid values")
        
        return {
            'table': table_name,
            'check_type': 'validity',
            'issues': issues,
            'passed': len(issues) == 0
        }
    
    def check_freshness(self, table_name, timestamp_column, max_age_hours=24):
        """Check if data is current"""
        query = f"""
            SELECT MAX({timestamp_column}) as latest_timestamp
            FROM {table_name}
        """
        
        result = pd.read_sql(query, self.conn)
        latest = result['latest_timestamp'].iloc[0]
        age_hours = (datetime.now() - latest).total_seconds() / 3600
        
        return {
            'table': table_name,
            'check_type': 'freshness',
            'latest_timestamp': latest,
            'age_hours': round(age_hours, 2),
            'passed': age_hours <= max_age_hours
        }
    
    def run_all_checks(self, table_configs):
        """Run comprehensive quality checks"""
        all_results = []
        
        for table_config in table_configs:
            table_name = table_config['name']
            
            try:
                # Read data
                df = pd.read_sql(f"SELECT * FROM {table_name}", self.conn)
                
                # Run checks
                completeness = self.check_completeness(df, table_name)
                uniqueness = self.check_uniqueness(df, table_name, table_config['keys'])
                validity = self.check_validity(df, table_name, table_config['rules'])
                freshness = self.check_freshness(table_name, table_config['timestamp_col'])
                
                all_results.extend([completeness, uniqueness, validity, freshness])
                
                # Calculate overall score
                passed_checks = sum([1 for r in [completeness, uniqueness, validity, freshness] if r.get('passed')])
                self.quality_scores[table_name] = (passed_checks / 4) * 100
                
            except Exception as e:
                self.logger.error(f"Error checking {table_name}: {e}")
        
        return all_results
    
    def alert_on_failures(self, results):
        """Send alerts for failed checks"""
        failures = [r for r in results if not r.get('passed')]
        
        if failures:
            alert_msg = f"\n".join([f"🚨 {f['table']}: {f['check_type']} check failed" for f in failures])
            # Send to Slack, email, etc.
            self.logger.warning(f"Data Quality Alerts:\n{alert_msg}")

# Usage
config = [
    {
        'name': 'fact_orders',
        'keys': ['order_id'],
        'timestamp_col': 'created_at',
        'rules': {
            'order_amount': {'min': 0, 'max': 1000000},
            'status': {'allowed_values': ['pending', 'confirmed', 'shipped', 'delivered']}
        }
    }
]

monitor = DataQualityMonitor(warehouse_connection)
results = monitor.run_all_checks(config)
monitor.alert_on_failures(results)

print(f"Quality Scores: {monitor.quality_scores}")
```

---

## 🎯 INTERVIEW SCENARIO SUMMARY (Day 1.2)
✅ SCD optimization for scale  
✅ Churn prediction integration  
✅ Funnel analysis  
✅ Retention cohorts  
✅ Recommendation engines  
✅ Real-time vs batch DW  
✅ Data quality monitoring  

**Key Insight for Product Companies:**
These are the actual problems you'll solve on Day 1 at a growth-stage company.
