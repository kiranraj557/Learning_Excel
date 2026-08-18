# ☕ Coffee Shop Sales Analysis — SQL Projec
## 📌 Project Overview
This project analyzes **coffee shop sales data using MySQL** to uncover sales trends, customer purchasing patterns, product performance, and store-level performance.

# 🎯 Project Objectives
## KPI Requirements
1. Total Sales Analysis
- calculate the total sales for each respective month.  
- determine the month-on-month increase or decrease in sales.
- calculate the difference in sales between the selected month and the previous month.

2. Total Orders Analysis
- calculate the total number of orders for each respective month.  
- determine the month-on-month increase or decrease in the total number of orders.
- calculate the difference in the total number of orders between the selected month and the previous month.

3. Total Quentity Sold Analysis
- calculate the total Quentity Sold for each respective month.  
- determine the month-on-month increase or decrease in the total Quentity Sold.
- calculate the difference in the total Quentity Sold between the selected month and the previous month.

## CHART Requirements
1. calender heat map
- implement a calendar heat map that dynamically adjust based on the selected month from a slicer.
- each day on the calendar will be color-coded to represent sales ,volume,with darker shades indicating higher sales.
- implement tooltip to display detailed metrics(sales,orders,quantity) when hovering over a specific day.

2. sales analysis by weekdays and weekends
- segment sales data into weekdays and weekends to analyze performance variations.
- provide insights into whether sales patterns differ significantly betwnne weekdays and weekends.

3. sales analysis by store location
- visualize sales data by different store locations.
- include month -over-month(MoM) difference method based  on the selected month in the slicer.
- highlight MoM increase or decrease for each store location to identify trends.

4. daily sales analysis with average line 
- display dailyy sales for the selected month with a line chart.
- incorporate an average line on the chart to represent the average daily sales.
- highlights bars exceeding or falling below the average sales to identify exceptional sales days.

5. sales analysis by product category 
- analyse sales performance across different product category 
- provide insights into which product categorys contribute the most to overall sales.

6. top 10 products by sales
- identify and display the top 10 products on sales volume
-allow users to quickly visualize the best performing product in teams of sales.

7. sales analysis by days and hours
- utilize a heat map to visualize sales patterns by days and hours 
- implement tooltip to display detailed metrics(sales,orders,quantity) when hovering over a specific day-hours.

# 📊 Dataset Description

The dataset contains transactional sales data from a coffee shop business.
Each row represents a product-level transaction and contains information about the transaction, store, product, quantity, and pricing.

| Column | Description |
|---|---|
| `transaction_id` | Unique identifier for each transaction |
| `transaction_date` | Date on which the transaction occurred |
| `transaction_time` | Time at which the transaction occurred |
| `transaction_qty` | Quantity of products purchased |
| `store_id` | Unique identifier for the store |
| `store_location` | Location of the store |
| `product_id` | Unique identifier for the product |
| `unit_price` | Price of one unit of the product |
| `product_category` | Category of the product |
| `product_type` | Specific type of product |
| `product_detail` | Detailed description of the product |

---

# 🛠️ SQL Analysis

-- View the dataset
```sql
SELECT * FROM coffee_shop_sales;
```

-- Check table structure
```sql
DESCRIBE coffee_shop_sales;
```
-- Convert transaction date
```sql
UPDATE coffee_shop_sales
SET transaction_date = STR_TO_DATE(transaction_date, '%m/%d/%Y');
```
-- Convert transaction time
```sql
UPDATE coffee_shop_sales
SET transaction_time = STR_TO_DATE(transaction_time, '%h:%i:%s %p');
```
-- Change column data types
```sql
ALTER TABLE coffee_shop_sales 
MODIFY COLUMN transaction_date DATE;

ALTER TABLE coffee_shop_sales 
MODIFY COLUMN transaction_time TIME;
```
-- Calculate total sales for May
```sql
SELECT CONCAT(ROUND(SUM(unit_price * transaction_qty)) / 1000, "k") AS Total_sales
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5;
```
-- Calculate total sales for March
```sql
SELECT CONCAT(ROUND(SUM(unit_price * transaction_qty)) / 1000, "k") AS Total_sales
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 3;
```

-- determine the month-on-month increase or decrease in sales
```sql
SELECT
    MONTH(transaction_date) AS month,
    ROUND(SUM(unit_price * transaction_qty)) AS total_sales,

    -- Calculate month-over-month sales difference
    (
        SUM(unit_price * transaction_qty)
        - LAG(SUM(unit_price * transaction_qty), 1)
          OVER (ORDER BY MONTH(transaction_date))
    )
    /
    LAG(SUM(unit_price * transaction_qty), 1)
    OVER (ORDER BY MONTH(transaction_date))
    * 100 AS mom_increase_percentage

FROM coffee_shop_sales

-- Analyze April and May
WHERE MONTH(transaction_date) IN (4, 5)

GROUP BY MONTH(transaction_date)
ORDER BY MONTH(transaction_date);
```

-- calculate the total number of orders for each respective month  
```sql
SELECT 
    COUNT(transaction_id) AS Total_orders
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 3; -- March
```

-- determine the month-on-month increase or decrease in the total number of orders
```sql
SELECT
    MONTH(transaction_date) AS month,
    ROUND(COUNT(transaction_id)) AS total_orders,

    -- Calculate month-over-month order difference
    (
        COUNT(transaction_id)
        - LAG(COUNT(transaction_id), 1)
          OVER (ORDER BY MONTH(transaction_date))
    )
    /
    LAG(COUNT(transaction_id), 1)
    OVER (ORDER BY MONTH(transaction_date))
    * 100 AS mom_increase_percentage

FROM coffee_shop_sales

-- Analyze April and May
WHERE MONTH(transaction_date) IN (4, 5)

GROUP BY MONTH(transaction_date)
ORDER BY MONTH(transaction_date);
```
-- calculate the total Quentity Sold for each respective month
```sql
SELECT 
    SUM(transaction_qty) AS Total_quantity_sold
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5; -- May
```

-- determine the month-on-month increase or decrease in the total Quentity Sold
```sql
SELECT
    MONTH(transaction_date) AS month,
    ROUND(SUM(transaction_qty)) AS total_quantity_sold,

    -- Calculate month-over-month quantity difference
    (
        SUM(transaction_qty)
        - LAG(SUM(transaction_qty), 1)
          OVER (ORDER BY MONTH(transaction_date))
    )
    /
    LAG(SUM(transaction_qty), 1)
    OVER (ORDER BY MONTH(transaction_date))
    * 100 AS mom_increase_percentage

FROM coffee_shop_sales

-- Analyze April and May
WHERE MONTH(transaction_date) IN (4, 5)

GROUP BY MONTH(transaction_date)
ORDER BY MONTH(transaction_date);
```

-- The following query calculates the key metrics for a specific date
```sql
SELECT
    ROUND(
        SUM(unit_price * transaction_qty),
        2
    ) AS Total_sales,

    SUM(transaction_qty) AS Total_qty_sold,

    COUNT(transaction_id) AS Total_orders

FROM coffee_shop_sales
WHERE transaction_date = '2023-05-18';
```

-- It compares sales generated on weekdays vs. weekends for May
```sql
SELECT
    CASE
        WHEN DAYOFWEEK(transaction_date) IN (1, 7)
        THEN 'Weekends'
        ELSE 'Weekdays'
    END AS day_type,

    CONCAT(
        ROUND(SUM(unit_price * transaction_qty) / 1000, 1),
        'k'
    ) AS Total_sales

FROM coffee_shop_sales

WHERE MONTH(transaction_date) = 5

GROUP BY
    CASE
        WHEN DAYOFWEEK(transaction_date) IN (1, 7)
        THEN 'Weekends'
        ELSE 'Weekdays'
    END;
```

-- It calculates total sales by store location for June and ranks the stores from highest to lowest sales
```sql
SELECT 
    store_location,
    CONCAT(
        ROUND(SUM(unit_price * transaction_qty) / 1000, 2),
        'k'
    ) AS Total_sales

FROM coffee_shop_sales

WHERE MONTH(transaction_date) = 6  -- June

GROUP BY store_location

ORDER BY SUM(unit_price * transaction_qty) DESC;
```

-- this query calculates the average sales value per transaction line for May
```sql
SELECT
AVG(unit_price * transaction_qty) AS Avg_sales
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5;
```

-- this query calculates the average daily sales for May
```sql
SELECT
CONCAT(ROUND(AVG(total_sales)/1000, 1), 'k') AS Avg_sales
FROM 
(
SELECT SUM(transaction_qty * unit_price) AS total_sales
FROM coffee_shop_sales
WHERE MONTH (transaction_date) = 5
GROUP BY transaction_date
) AS Internal_query;
```

-- It calculates daily sales for each day in May
```sql
SELECT
    DAY(transaction_date) AS day_of_month,
    SUM(unit_price * transaction_qty) AS total_sales
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5
GROUP BY DAY(transaction_date)
ORDER BY DAY(transaction_date);
```

-- It classifies each day in May as Above Average, Below Average, or Average based on that days sales compared with the average daily sales for May
```sql
SELECT
    day_of_month,
    CASE
        WHEN total_sales > avg_sales THEN 'Above Average'
        WHEN total_sales < avg_sales THEN 'Below Average'
        ELSE 'Average'
    END AS sales_status,
    total_sales
FROM (
    SELECT 
        DAY(transaction_date) AS day_of_month,
        SUM(unit_price * transaction_qty) AS total_sales,
        AVG(SUM(unit_price * transaction_qty)) OVER () AS avg_sales
    FROM coffee_shop_sales
    WHERE MONTH(transaction_date) = 5
    GROUP BY DAY(transaction_date)
) AS sales_data
ORDER BY day_of_month;
```

-- It calculates total sales by product category for May and ranks the categories from highest to lowest sales
```sql
SELECT
    product_category,
    SUM(unit_price * transaction_qty) AS total_sales
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5
GROUP BY product_category
ORDER BY SUM(unit_price * transaction_qty) DESC;
```

-- It identifies the Top 10 product types by sales in May
```sql
SELECT
    product_type,
    SUM(unit_price * transaction_qty) AS total_sales
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5
GROUP BY product_type
ORDER BY SUM(unit_price * transaction_qty) DESC
LIMIT 10;
```

-- It finds the Top 10 best-selling product types within the Coffee category for May
```sql
SELECT
    product_type,
    SUM(unit_price * transaction_qty) AS total_sales
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5
  AND product_category = 'coffee'
GROUP BY product_type
ORDER BY SUM(unit_price * transaction_qty) DESC
LIMIT 10;
```

-- It calculates sales, quantity sold, and transaction count for Mondays in May at 8 AM
```sql
SELECT
    SUM(unit_price * transaction_qty) AS total_sales,
    SUM(transaction_qty) AS total_qty_sales,
    COUNT(*) AS total_transactions
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5        -- May
  AND DAYOFWEEK(transaction_date) = 2    -- Monday
  AND HOUR(transaction_time) = 8;        -- 8 AM
```

-- It calculates total sales for each hour of the day in May
```sql
SELECT
    HOUR(transaction_time) AS sales_hour,
    SUM(unit_price * transaction_qty) AS total_sales
FROM coffee_shop_sales
WHERE MONTH(transaction_date) = 5
GROUP BY HOUR(transaction_time)
ORDER BY HOUR(transaction_time);
```

-- It calculates total sales by day of the week for May
```sql
SELECT
    CASE 
        WHEN DAYOFWEEK(transaction_date) = 2 THEN 'Monday'
        WHEN DAYOFWEEK(transaction_date) = 3 THEN 'Tuesday'
        WHEN DAYOFWEEK(transaction_date) = 4 THEN 'Wednesday'
        WHEN DAYOFWEEK(transaction_date) = 5 THEN 'Thursday'
        WHEN DAYOFWEEK(transaction_date) = 6 THEN 'Friday'
        WHEN DAYOFWEEK(transaction_date) = 7 THEN 'Saturday'
        ELSE 'Sunday'
    END AS Day_of_Week,

    ROUND(
        SUM(unit_price * transaction_qty)
    ) AS total_sales

FROM coffee_shop_sales

WHERE MONTH(transaction_date) = 5

GROUP BY
    CASE
        WHEN DAYOFWEEK(transaction_date) = 2 THEN 'Monday'
        WHEN DAYOFWEEK(transaction_date) = 3 THEN 'Tuesday'
        WHEN DAYOFWEEK(transaction_date) = 4 THEN 'Wednesday'
        WHEN DAYOFWEEK(transaction_date) = 5 THEN 'Thursday'
        WHEN DAYOFWEEK(transaction_date) = 6 THEN 'Friday'
        WHEN DAYOFWEEK(transaction_date) = 7 THEN 'Saturday'
        ELSE 'Sunday'
    END;
```

# Date Table – Power BI
### 1. Create the Date Table
In Power BI, go to **Modeling → New Table** and create:

```DAX
Date Table =
CALENDAR(
    MIN(Transactions[transaction_date]),
    MAX(Transactions[transaction_date])
)
```
### 2. Add Month Column

Create a month column to display the month name in short format:

```DAX
Month = FORMAT('Date Table'[Date], "mmm")
```
### 3. Add Month Number Column

Create a numeric month column for sorting the `Month` column correctly:

```DAX
Month Number = MONTH('Date Table'[Date])
```
### 4. Create Relationship Between Tables

In **Model View**, connect the two tables:

- `Date Table[Date]` → `Transactions[transaction_date]`
- Relationship: **One-to-Many (1:*)**
- `Date Table` = **One** side
- `Transactions` = **Many** side

This relationship allows the Date Table to filter transaction data by date.

### 5. Design the Report

In **Report View**:

1. Select **Report View** from the left navigation.
2. Add a suitable **Background** to the report page.
3. Apply a **Template/Theme** to maintain a consistent design.
4. Arrange the visuals neatly on the report canvas.
5. Ensure the colors, fonts, and layout are consistent throughout the report.

### 6. Create Sales Column(in original table)

Create a calculated column to calculate sales for each transaction:

```DAX
Sales = Transactions[unit_price] * Transactions[transaction_qty]
```

## Format and Improve the Month Slicer

### 7.  Create Month Year Column

Since the report may contain data from multiple years, create a **Month Year** column in the **Date Table**.

1. Select the **Date Table**.
2. Go to **Table tools → New column**.
3. Enter the following DAX:

```DAX
Month Year = FORMAT('Date Table'[Date], "mmm yyyy")
```
### Create Month Year 

1. Go to **Report View**.
2. In the **Build visual** pane, select the **Slicer** visual.
3. From the **Data** pane, expand the **Date Table**.
4. Drag and drop the **Month** column into the Slicer field.
5. The Slicer will display the available month names.
6. Select a month from the Slicer to filter the report visuals based on that month.
7. To display the months in chronological order:
   - Select the **Month** column in the **Data/Model view**.
   - Go to **Column tools**.
   - Select **Sort by column → Month Number**.

### 8. Create Total Sales Measure

1. Select **New Measure** (in report view section)
2. Enter the following DAX formula:

```DAX
Total Sales = SUM(Transactions[Sales])
```
### 9. Create Total Sales Card

1. Go to **Report View**.
2. In the **Build visual** pane, select the **Card** visual.
3. Drag and drop the **Total Sales** measure into the **Data** field.
4. The Card will display the **Total Sales** value.
5. Use the **Format visual** pane to customize the Card:
   - Change the **Title**
   - Adjust the **Font size**
   - Change the **Text/Value color**
   - Add or change the **Background**
6. Position the Card neatly on the report canvas.

### 10. Create a Sales Trend Line Chart

1. Go to **Report View**.
2. In the **Build visual** pane, select the **Line chart** visual.
3. In the **Data** pane, locate the **Date** field from the **Date Table**.
4. Right-click the **Date** field and select **Create hierarchy**.
5. Drag and drop the **Date Hierarchy** into the **X-axis** field.
6. Drag and drop the **Total Sales** measure into the **Y-axis** field.
7. The line chart will display the **Total Sales trend over time**.
8. Use the hierarchy levels such as **Year, Quarter, Month, and Day** to drill down or up in the chart.
9. Use the **Format visual** pane to customize the chart title, colors, data labels, and other formatting options.

### 11. Create MoM Growth & Difference Sales

Go to **Modeling → New Measure** and create:

1. Create Current Month Sales

```DAX
CM Sales =
CALCULATE(
    [Total Sales],
    DATESMTD('Date Table'[Date])
)
```
2. Create Previous Month Sales

```DAX
PM Sales =
CALCULATE(
    [Total Sales],
    DATEADD('Date Table'[Date], -1, MONTH)
)
```

3. Create MoM Growth & Difference Sales

```DAX
MoM Growth & Diff Sales =
VAR month_diff = [CM Sales] - [PM Sales]
VAR mom =
    DIVIDE(
        [CM Sales] - [PM Sales],
        [PM Sales]
    )
VAR _sign =
    IF(month_diff > 0, "+", "")
VAR _sign_trend =
    IF(month_diff > 0, "▲", "▼")
RETURN
    _sign_trend
        & " "
        & FORMAT(mom, "0.0%")
        & " | "
        & _sign
        & FORMAT(month_diff / 1000, "0.0K")
        & " vs LM"
```
4. To apply it:

Select the Sales Trend Line Chart.
Go to Format visual → General → Title.
Turn Title on.
Click fx next to the title.
Select Format style → Field value.
Select Line Chart Title.
Click OK.
Select the Total Sales Card.
Hold Ctrl and select the Sales Trend Line Chart.
Right-click and select Group → Group.

### 12. Create Total Orders & Total Quantity Sold Card

## Total Orders

Copy the **Total Sales Card + Line Chart** group.

Create:

```DAX
Total Orders =
DISTINCTCOUNT(Transactions[transaction_id])
```
Card → Replace Total Sales with Total Orders
Line Chart Y-axis → Replace Total Sales with Total Orders

Create Current Month Orders:

```DAX
CM Orders =
CALCULATE(
    [Total Orders],
    DATESMTD('Date Table'[Date])
)
```
Create Previous Month Orders:

```DAX
PM Orders =
CALCULATE(
    [Total Orders],
    DATEADD('Date Table'[Date], -1, MONTH)
)
```
Create MoM Growth & Diff Order:

```DAX
MoM Growth & Diff Order =
VAR month_diff = [CM Orders] - [PM Orders]
VAR mom = DIVIDE([CM Orders] - [PM Orders], [PM Orders])
VAR _sign = IF(month_diff > 0, "+", "")
VAR _sign_trend = IF(month_diff > 0, "▲", "▼")
RETURN
    _sign_trend & " "
    & FORMAT(mom, "0.0%")
    & " | "
    & _sign
    & FORMAT(month_diff / 1000, "0.0K")
    & " vs LM"
```
Format visual → Title → fx → Field value → Order Chart Title

## Total Quantity Sold

Copy the **Total Orders Card + Line Chart** group.

Create:

```DAX
Total Quantity Sold =
SUM(Transactions[transaction_qty])
```
Card → Replace Total Orders with Total Quantity Sold
Line Chart Y-axis → Replace Total Orders with Total Quantity Sold

Create Current Month Orders:
```DAX
CM Quantity =
CALCULATE(
    [Total Quantity Sold],
    DATESMTD('Date Table'[Date])
)
```
Create Previous Month Orders:
```DAX
PM Quantity =
CALCULATE(
    [Total Quantity Sold],
    DATEADD('Date Table'[Date], -1, MONTH)
)
```
Create MoM Growth & Diff Order:
```DAX
MoM Growth & Diff Quantity =
VAR month_diff = [CM Quantity] - [PM Quantity]
VAR mom = DIVIDE([CM Quantity] - [PM Quantity], [PM Quantity])
VAR _sign = IF(month_diff > 0, "+", "")
VAR _sign_trend = IF(month_diff > 0, "▲", "▼")
RETURN
    _sign_trend & " "
    & FORMAT(mom, "0.0%")
    & " | "
    & _sign
    & FORMAT(month_diff / 1000, "0.0K")
    & " vs LM"
```
Format visual → Title → fx → Field value → Quantity Chart Title

