# Day 1 - Power BI, DAX, SQL, Data Warehouse & Python Interview Questions

## 📌 POWER BI + DAX QUESTIONS (5)

### Q1: What is the difference between Calculated Columns and Measures in Power BI DAX?

**Definition:**
- **Calculated Columns**: Created during data transformation, stored in the model's memory, evaluated for every row
- **Measures**: Virtual columns created in the data model, calculated on-demand during visualization, not stored physically

**Real-World Org Scenario:**
A retail company needs to track sales. For each transaction, they need:
- Product full name (combining category + product name) = Calculated Column
- Total monthly revenue = Measure

**Code Examples:**

```dax
-- CALCULATED COLUMN (stored in memory)
Full_Product_Name = [Category] & " - " & [Product_Name]

-- MEASURE (calculated on-demand)
Total_Revenue = SUM(Sales[Amount])
```

```sql
-- SQL equivalent - Calculated Column (like a derived column in view)
SELECT 
    ProductID,
    Category + ' - ' + ProductName AS Full_Product_Name,
    Amount
FROM Sales

-- SQL equivalent - Measure (like aggregation in query)
SELECT 
    SUM(Amount) AS Total_Revenue
FROM Sales
GROUP BY Period
```

```python
import pandas as pd

# Calculated Column (stored)
df['Full_Product_Name'] = df['Category'] + ' - ' + df['Product_Name']

# Measure (aggregation)
total_revenue = df['Amount'].sum()
```

**Interview Tips:**
- Explain memory impact: Calculated Columns increase model size
- Measures are more efficient for aggregations
- Use Calculated Columns for row-level transformations
- Use Measures for aggregate functions

**Feynman Explanation:**
Think of a library. A **Calculated Column** is like writing extra information on every book's cover (takes physical space). A **Measure** is like answering "How many books are in science?" on demand (no physical change needed).

**Related Examples:**
- Customer Age (Calculated Column) vs Total Customers (Measure)
- Product SKU (Calculated Column) vs Average Price (Measure)

---

### Q2: Explain Time Intelligence Functions in DAX with a YTD example

**Definition:**
Time Intelligence Functions in DAX help you perform calculations based on dates and time periods (YTD, MTD, QTD, YoY comparisons).

**Real-World Org Scenario:**
A financial company needs to show:
- Sales Year-to-Date
- Sales for the same period last year
- Month-over-month growth

**Code Examples:**

```dax
-- Year-to-Date Sales
YTD_Sales = CALCULATE(
    SUM(Sales[Amount]),
    DATESYTD(Calendar[Date])
)

-- Previous Year Sales
Prior_Year_Sales = CALCULATE(
    SUM(Sales[Amount]),
    DATEADD(Calendar[Date], -1, YEAR)
)

-- YTD Growth %
YTD_Growth = DIVIDE(
    [YTD_Sales] - [Prior_Year_Sales],
    [Prior_Year_Sales]
)
```

```sql
-- SQL equivalent
SELECT 
    DATE_TRUNC('year', OrderDate) as YearStart,
    SUM(Amount) as YTD_Sales,
    LAG(SUM(Amount), 365) OVER (ORDER BY Date) as Prior_Year_Sales
FROM Sales
GROUP BY DATE_TRUNC('year', OrderDate)
```

```python
# Python equivalent with Pandas
df['Date'] = pd.to_datetime(df['Date'])
df['Year'] = df['Date'].dt.year
df['YTD_Sales'] = df.groupby('Year')['Amount'].cumsum()
```

**Interview Tips:**
- DATESYTD, DATEMTD, DATEQUARTERYEARTD are common
- DATEADD is used for year-over-year comparisons
- Always specify the calendar table
- Filter context is important

**Feynman Explanation:**
Time Intelligence is like tracking your savings goal. You can ask: "How much did I save from January to today?" (YTD) or "How much was I saving last year at this time?" (PY comparison).

**Related Examples:**
- Month-to-Date sales
- Quarter-to-Date revenue
- Rolling 12-month total

---

### Q3: What is Row-Level Security (RLS) in Power BI and how would you implement it?

**Definition:**
RLS restricts data visibility at the row level based on user identity or role, ensuring users see only data they're authorized to view.

**Real-World Org Scenario:**
A multinational company has sales data for 50 countries. Each regional manager should see only their region's data. The HR department should see only their department's records.

**Code Examples:**

```dax
-- RLS Formula (in Security role)
-- Only show data where Country = User's Country
[Country] = USERNAME()

-- Advanced RLS with lookup table
[ManagerID] = LOOKUPVALUE(
    UserMapping[ManagerID],
    UserMapping[Email],
    USERNAME()
)
```

```sql
-- SQL equivalent using views with dynamic security
CREATE VIEW Sales_Filtered AS
SELECT *
FROM Sales
WHERE Country = CURRENT_USER()

-- Or using a mapping table
CREATE VIEW Sales_Dynamic AS
SELECT s.*
FROM Sales s
INNER JOIN UserCountryMapping u 
    ON s.Country = u.Country
WHERE u.Email = CURRENT_USER()
```

```python
# Python equivalent - filter data before loading to Power BI
import pandas as pd

def filter_sales_by_user(df, user_email):
    user_country = user_mapping[user_mapping['Email'] == user_email]['Country'].values[0]
    return df[df['Country'] == user_country]
```

**Interview Tips:**
- Static RLS vs Dynamic RLS
- Test with different user accounts
- Performance impact with large datasets
- Use security roles cautiously in Desktop, enforce in Service

**Feynman Explanation:**
RLS is like giving different employees access to different filing cabinets. An employee in US gets only US files, while an employee in UK gets only UK files, even though they're using the same application.

**Related Examples:**
- Sales Rep sees their own sales
- Manager sees their team's data
- Director sees division-wide data

---

### Q4: Explain CALCULATE and context transition in DAX

**Definition:**
CALCULATE modifies the filter context in which a formula is evaluated. Context transition converts row context into filter context.

**Real-World Org Scenario:**
You need to compare each product's sales against the total sales. Without context transition, you'd get the same total for every row.

**Code Examples:**

```dax
-- Without CALCULATE (wrong - shows total for each row)
Wrong_Total = SUM(Sales[Amount])

-- With CALCULATE (correct - calculates context-aware)
Product_Sales = CALCULATE(SUM(Sales[Amount]))

-- Complex CALCULATE with filters
Sales_Excluding_Discount = CALCULATE(
    SUM(Sales[Amount]),
    REMOVEFILTERS(Sales[DiscountType]),
    Sales[Region] = "North"
)

-- Context Transition example
Percentage_of_Total = DIVIDE(
    [Current_Product_Sales],
    CALCULATE(
        SUM(Sales[Amount]),
        REMOVEFILTERS(Sales[Product])
    )
)
```

```sql
-- SQL equivalent using window functions
SELECT 
    Product,
    SUM(Amount) as Product_Sales,
    SUM(SUM(Amount)) OVER () as Total_Sales,
    CAST(SUM(Amount) * 100.0 / SUM(SUM(Amount)) OVER () AS DECIMAL(5,2)) as Percentage
FROM Sales
GROUP BY Product
```

```python
# Python equivalent
import pandas as pd

df['Product_Sales'] = df.groupby('Product')['Amount'].transform('sum')
df['Total_Sales'] = df['Amount'].sum()
df['Percentage'] = (df['Product_Sales'] / df['Total_Sales'] * 100).round(2)
```

**Interview Tips:**
- CALCULATE is the most important DAX function
- Filter context vs Row context
- REMOVEFILTERS clears all filters
- ALL() function removes filters from a table

**Feynman Explanation:**
CALCULATE is like changing the rules of a game mid-play. Normally, you calculate within the current filter (like "show me sales for January"). CALCULATE lets you modify those rules (like "show me sales for January, but ignore the region filter").

**Related Examples:**
- Running totals
- Cumulative sales
- Comparison calculations

---

### Q5: What are aggregation functions in DAX and their differences?

**Definition:**
Aggregation functions (SUM, AVERAGE, COUNT, MAX, MIN, etc.) combine multiple values into a single result, with specific behaviors in Power BI context.

**Real-World Org Scenario:**
A company needs:
- Total sales (SUM)
- Average order value (AVERAGE)
- Count of unique customers (DISTINCTCOUNT)
- Highest single transaction (MAX)

**Code Examples:**

```dax
-- Basic aggregations
Total_Sales = SUM(Sales[Amount])
Avg_Order_Value = AVERAGE(Sales[Amount])
Total_Orders = COUNTA(Sales[OrderID])
Distinct_Customers = DISTINCTCOUNT(Sales[CustomerID])
Highest_Sale = MAX(Sales[Amount])
Lowest_Sale = MIN(Sales[Amount])

-- Advanced: SUMX (sum with expression)
Total_With_Tax = SUMX(
    Sales,
    Sales[Amount] * 1.1
)

-- Count non-blank
Non_Blank_Orders = COUNTA(Sales[OrderID])
```

```sql
-- SQL equivalents
SELECT 
    SUM(Amount) as Total_Sales,
    AVG(Amount) as Avg_Order_Value,
    COUNT(OrderID) as Total_Orders,
    COUNT(DISTINCT CustomerID) as Distinct_Customers,
    MAX(Amount) as Highest_Sale,
    MIN(Amount) as Lowest_Sale
FROM Sales
```

```python
# Python equivalents
import pandas as pd

total_sales = df['Amount'].sum()
avg_order = df['Amount'].mean()
total_orders = df['OrderID'].count()
distinct_customers = df['CustomerID'].nunique()
highest = df['Amount'].max()
lowest = df['Amount'].min()
```

**Interview Tips:**
- Know the difference between COUNT, COUNTA, COUNTBLANK
- DISTINCTCOUNT is crucial for accurate analysis
- X-versions (SUMX, AVERAGEX) iterate over rows
- Choose correct function based on data type

**Feynman Explanation:**
Aggregation functions are like summarizing sports statistics. SUM is total points, AVERAGE is points per game, COUNT is games played, DISTINCTCOUNT is unique opponents.

**Related Examples:**
- Sales aggregation by region
- Customer purchase frequency
- Product performance metrics

---

## 🗄️ SQL QUESTIONS (3)

### Q6: Explain JOINs (INNER, LEFT, RIGHT, FULL) with a real example

**Definition:**
JOINs combine rows from two or more tables based on a related column. Different JOIN types control which rows are included.

**Real-World Org Scenario:**
A company has Customers table and Orders table. You need to:
- Find all customers with their orders (LEFT JOIN)
- Find matching customers and orders (INNER JOIN)
- Include all orders even if no customer info (RIGHT JOIN)

**Code Examples:**

```sql
-- Sample Tables
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    Name VARCHAR(100),
    Country VARCHAR(50)
);

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    Amount DECIMAL(10,2),
    OrderDate DATE,
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- INNER JOIN (only matching records)
SELECT 
    c.Name,
    o.OrderID,
    o.Amount
FROM Customers c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID;

-- LEFT JOIN (all customers, matching orders)
SELECT 
    c.Name,
    COALESCE(o.OrderID, 'No Order') as OrderID,
    COALESCE(o.Amount, 0) as Amount
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID;

-- FULL OUTER JOIN (all records from both)
SELECT 
    c.Name,
    o.OrderID,
    o.Amount
FROM Customers c
FULL OUTER JOIN Orders o ON c.CustomerID = o.CustomerID;
```

**Interview Tips:**
- INNER JOIN is fastest, returns matching records only
- LEFT JOIN includes unmatched left table records
- Watch for NULL values in FULL JOINs
- Use aliases for clarity (c, o)
- Index the JOIN columns for performance

**Feynman Explanation:**
JOINs are like matching puzzle pieces. INNER JOIN only keeps complete pairs. LEFT JOIN keeps all left pieces, filling gaps with nothing. FULL JOIN keeps all pieces from both sides.

**Related Examples:**
- Product and ProductCategory relationship
- Employee and Department relationship

---

### Q7: What are Window Functions and how would you use them?

**Definition:**
Window Functions perform calculations across a set of rows related to the current row, without reducing the number of output rows.

**Real-World Org Scenario:**
An analyst needs:
- Running total of sales
- Rank products by sales
- Compare each sale to previous month average
- Calculate moving average

**Code Examples:**

```sql
-- Running Total (cumulative sum)
SELECT 
    Date,
    Amount,
    SUM(Amount) OVER (
        ORDER BY Date 
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) as Running_Total
FROM Sales
ORDER BY Date;

-- Row Number and Ranking
SELECT 
    Product,
    Amount,
    ROW_NUMBER() OVER (ORDER BY Amount DESC) as Row_Num,
    RANK() OVER (ORDER BY Amount DESC) as Rank,
    DENSE_RANK() OVER (ORDER BY Amount DESC) as Dense_Rank
FROM Sales;

-- Moving Average (last 3 months)
SELECT 
    Date,
    Amount,
    AVG(Amount) OVER (
        ORDER BY Date 
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) as Moving_Avg_3M
FROM Sales
ORDER BY Date;

-- LAG and LEAD (access previous/next rows)
SELECT 
    Date,
    Amount,
    LAG(Amount, 1) OVER (ORDER BY Date) as Previous_Amount,
    LEAD(Amount, 1) OVER (ORDER BY Date) as Next_Amount,
    Amount - LAG(Amount, 1) OVER (ORDER BY Date) as Amount_Change
FROM Sales
ORDER BY Date;
```

**Interview Tips:**
- PARTITION BY creates separate windows
- ORDER BY controls row order within window
- ROWS/RANGE controls frame boundaries
- Common: ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD
- Performance: Window functions can be expensive on large datasets

**Feynman Explanation:**
Window Functions are like watching a parade. You see the current float (current row), the previous float (LAG), the next float (LEAD), and can sum all floats you've seen so far (Running Total).

**Related Examples:**
- Employee salary vs department average
- Sales month-over-month growth

---

### Q8: Explain indexes and their impact on query performance

**Definition:**
Indexes are database objects that improve query speed by creating a sorted structure for quick data lookup, similar to a book's index.

**Real-World Org Scenario:**
A sales database has 100 million transactions. Without proper indexing, finding all sales for a specific customer takes 10 seconds. With the right index, it takes 100ms.

**Code Examples:**

```sql
-- Create a simple index
CREATE INDEX idx_customer_id ON Sales(CustomerID);

-- Create composite index (multiple columns)
CREATE INDEX idx_customer_date ON Sales(CustomerID, OrderDate);

-- Create unique index
CREATE UNIQUE INDEX idx_email ON Customers(Email);

-- Clustered Index (table sorted by this column)
CREATE CLUSTERED INDEX idx_customer_primary ON Customers(CustomerID);

-- Non-clustered Index
CREATE NONCLUSTERED INDEX idx_sales_region ON Sales(Region, Amount DESC);

-- Check index usage
SELECT 
    OBJECT_NAME(i.object_id) as TableName,
    i.name as IndexName,
    s.user_seeks,
    s.user_scans,
    s.user_lookups,
    s.user_updates
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s 
    ON i.object_id = s.object_id 
    AND i.index_id = s.index_id;

-- Drop unused index
DROP INDEX idx_old_index ON Sales;
```

**Interview Tips:**
- Balance between read speed and write performance
- More indexes = slower inserts/updates
- Analyze query execution plans (EXPLAIN)
- Regular maintenance (rebuild, reorganize)
- Composite indexes: most restrictive column first

**Feynman Explanation:**
An index is like a book's table of contents. Without it, you read the whole book to find a topic. With it, you jump directly to the right page.

**Related Examples:**
- Covering indexes
- Indexed views
- Column store indexes for analytics

---

## 📊 DATA WAREHOUSE QUESTIONS (2)

### Q9: Explain Slowly Changing Dimensions (SCD) with Type 1 and Type 2

**Definition:**
SCD handles how to manage changes to dimension attributes over time in a data warehouse. Type 1 overwrites, Type 2 creates new records.

**Real-World Org Scenario:**
A customer's address changes. Should you:
- **Type 1**: Update the record (lose history)
- **Type 2**: Create a new record (keep history)

For a product price change, Type 2 lets you track price history.

**Code Examples:**

```sql
-- SCD Type 1: Overwrite (no history)
UPDATE Customers 
SET Address = '123 New Street'
WHERE CustomerID = 1;

-- SCD Type 2: Keep history with version control
-- Original record
INSERT INTO Customer_Dim VALUES (
    1001,           -- SK
    1,              -- CustomerID
    'John Doe',
    '123 Old St',
    '2024-01-01',   -- EffectiveDate
    '9999-12-31',   -- ExpirationDate
    1               -- IsCurrent
);

-- Customer moved - create new record
UPDATE Customer_Dim 
SET ExpirationDate = '2025-01-01', IsCurrent = 0
WHERE CustomerID = 1 AND IsCurrent = 1;

INSERT INTO Customer_Dim VALUES (
    1002,           -- New SK
    1,              -- Same CustomerID
    'John Doe',
    '123 New Street',
    '2025-01-02',   -- New EffectiveDate
    '9999-12-31',
    1               -- New record is current
);

-- Query to see customer history
SELECT * FROM Customer_Dim 
WHERE CustomerID = 1
ORDER BY EffectiveDate;
```

**Interview Tips:**
- Type 1 loses historical data
- Type 2 increases table size
- Use EffectiveDate and ExpirationDate for tracking
- Surrogate Key (SK) helps with relationships
- Type 3 (hybrid) is rarely used

**Feynman Explanation:**
SCD is like maintaining a customer file. Type 1 is updating one form with new info (old info lost). Type 2 is keeping old forms in an archive and adding a new form (complete history kept).

**Related Examples:**
- Product price changes
- Employee salary history
- Store location changes

---

### Q10: What is a Fact Table and Dimension Table? Explain with Star Schema

**Definition:**
- **Fact Table**: Contains measurable events/transactions (sales, clicks, orders)
- **Dimension Table**: Contains descriptive attributes (customers, products, dates)
- **Star Schema**: Fact table in center, dimensions around it like a star

**Real-World Org Scenario:**
A retail company sells products. Their data warehouse has:
- **Fact_Sales**: amount, quantity, date, store, product, customer
- **Dim_Product**: product name, category, supplier, price
- **Dim_Customer**: name, country, segment
- **Dim_Date**: day, month, quarter, year, holiday flag

**Code Examples:**

```sql
-- DIMENSION TABLES
CREATE TABLE Dim_Product (
    ProductKey INT PRIMARY KEY,
    ProductID INT,
    ProductName VARCHAR(100),
    Category VARCHAR(50),
    Supplier VARCHAR(100),
    UnitPrice DECIMAL(10,2)
);

CREATE TABLE Dim_Customer (
    CustomerKey INT PRIMARY KEY,
    CustomerID INT,
    CustomerName VARCHAR(100),
    Country VARCHAR(50),
    Segment VARCHAR(50)
);

CREATE TABLE Dim_Date (
    DateKey INT PRIMARY KEY,
    FullDate DATE,
    DayOfMonth INT,
    MonthName VARCHAR(20),
    Quarter INT,
    Year INT,
    IsHoliday BIT
);

-- FACT TABLE
CREATE TABLE Fact_Sales (
    SalesKey INT PRIMARY KEY,
    ProductKey INT,
    CustomerKey INT,
    DateKey INT,
    Amount DECIMAL(12,2),
    Quantity INT,
    FOREIGN KEY (ProductKey) REFERENCES Dim_Product(ProductKey),
    FOREIGN KEY (CustomerKey) REFERENCES Dim_Customer(CustomerKey),
    FOREIGN KEY (DateKey) REFERENCES Dim_Date(DateKey)
);

-- STAR SCHEMA QUERY
SELECT 
    d.MonthName,
    d.Year,
    p.Category,
    c.Segment,
    SUM(f.Amount) as TotalSales,
    SUM(f.Quantity) as TotalQty
FROM Fact_Sales f
INNER JOIN Dim_Date d ON f.DateKey = d.DateKey
INNER JOIN Dim_Product p ON f.ProductKey = p.ProductKey
INNER JOIN Dim_Customer c ON f.CustomerKey = c.CustomerKey
GROUP BY d.MonthName, d.Year, p.Category, c.Segment
ORDER BY d.Year, d.MonthName;
```

**Interview Tips:**
- Fact table is usually much larger than dimension tables
- Denormalize dimension tables for performance
- Use surrogate keys in fact tables
- Conformed dimensions are shared across fact tables
- Slowly Changing Dimensions apply to dimension tables

**Feynman Explanation:**
A Star Schema is like a restaurant review database. The **Fact Table** is the reviews (what happened). **Dimension Tables** are restaurant info, customer info, date info (who, what, when).

**Related Examples:**
- Snowflake schema (normalized dimensions)
- Aggregate tables for performance
- Role-playing dimensions

---

## 🐍 PYTHON QUESTIONS (1)

### Q11: How would you use Pandas for data cleaning and transformation?

**Definition:**
Pandas is a Python library for data manipulation, providing DataFrames (2D tables) for handling, cleaning, and transforming data.

**Real-World Org Scenario:**
You have a raw sales CSV with:
- Missing values
- Date formats inconsistent
- Duplicate rows
- Outliers in prices

**Code Examples:**

```python
import pandas as pd
import numpy as np

# Load data
df = pd.read_csv('sales_raw.csv')

# Check data info
print(df.info())
print(df.head())
print(df.describe())

# HANDLING MISSING VALUES
# 1. Drop rows with missing values
df_clean = df.dropna()

# 2. Fill missing values with specific strategy
df['Price'].fillna(df['Price'].mean(), inplace=True)  # Mean
df['Category'].fillna('Unknown', inplace=True)  # String

# 3. Forward fill (copy previous value)
df['Region'].fillna(method='ffill', inplace=True)

# REMOVING DUPLICATES
df_unique = df.drop_duplicates(subset=['OrderID'])
duplicates = df[df.duplicated(subset=['OrderID'])]

# DATA TYPE CONVERSION
df['OrderDate'] = pd.to_datetime(df['OrderDate'])
df['Amount'] = pd.to_numeric(df['Amount'], errors='coerce')

# OUTLIER DETECTION (IQR method)
Q1 = df['Amount'].quantile(0.25)
Q3 = df['Amount'].quantile(0.75)
IQR = Q3 - Q1
outliers = df[(df['Amount'] < Q1 - 1.5 * IQR) | (df['Amount'] > Q3 + 1.5 * IQR)]
df_clean = df[~((df['Amount'] < Q1 - 1.5 * IQR) | (df['Amount'] > Q3 + 1.5 * IQR))]

# STRING OPERATIONS
df['CustomerName'] = df['CustomerName'].str.strip()  # Remove spaces
df['CustomerName'] = df['CustomerName'].str.upper()  # Uppercase
df['Email'] = df['Email'].str.lower()  # Lowercase

# CREATING NEW COLUMNS
df['YearMonth'] = df['OrderDate'].dt.to_period('M')
df['Year'] = df['OrderDate'].dt.year
df['Month'] = df['OrderDate'].dt.month

# GROUPING AND AGGREGATION
monthly_sales = df.groupby('YearMonth')['Amount'].sum()
customer_orders = df.groupby('CustomerID')['OrderID'].count()

# MERGING DATASETS
orders = pd.read_csv('orders.csv')
customers = pd.read_csv('customers.csv')
merged = pd.merge(orders, customers, on='CustomerID', how='left')

# SAVE CLEANED DATA
df_clean.to_csv('sales_clean.csv', index=False)
df_clean.to_excel('sales_clean.xlsx', index=False)
```

**Interview Tips:**
- Know pandas methods: `fillna()`, `dropna()`, `drop_duplicates()`
- Understanding `inplace=True` vs returning new DataFrame
- `.apply()` for custom functions
- Vectorized operations faster than loops
- Memory optimization with `category` dtype for strings

**Feynman Explanation:**
Pandas cleaning is like preparing ingredients for cooking. You remove bad items (outliers), combine similar items (grouping), fix format issues (type conversion), and organize everything (sorting/ordering).

**Related Examples:**
- Merging customer data with transactions
- Time series aggregation
- Feature engineering for machine learning

---

## 📚 KEY TAKEAWAYS
1. **Calculated Columns** (stored) vs **Measures** (calculated)
2. **Time Intelligence** for date-based analysis
3. **RLS** for security in shared reports
4. **CALCULATE** for context manipulation
5. **JOINs** combine multiple tables
6. **Window Functions** for running totals and rankings
7. **Indexes** improve query performance
8. **SCD Type 2** maintains dimensional history
9. **Star Schema** organizes warehouse data
10. **Pandas** cleans and transforms data efficiently

---

## 🎯 ACTION ITEMS
- [ ] Practice creating calculated columns vs measures
- [ ] Write a DAX measure with multiple CALCULATE functions
- [ ] Create indexes on a test database
- [ ] Build a small star schema model
- [ ] Clean a dirty CSV with Pandas
