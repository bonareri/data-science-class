# Lesson 9: Window Functions in SQL

## 1. Introduction to Window Functions

In data analysis, there are situations where we need to calculate values across multiple records without losing the individual rows in the original result.

For example, a retail business may want to:

- Calculate the total sales made by each customer while still displaying individual orders.
- Rank products according to their prices.
- Compare each month's sales with the previous month.
- Calculate a running total of sales over time.
- Identify the highest-value order for each customer.

These tasks require calculations across multiple rows of data.

SQL provides **window functions** to perform these calculations.

A window function performs a calculation across a set of related rows, called a *window*, while retaining the individual rows in the query result.

This is different from aggregate functions used with `GROUP BY`.

### GROUP BY vs Window Functions

Consider a table containing customer orders.

When we use `GROUP BY`, SQL combines records into groups and returns one result per group.

When we use a window function, SQL calculates values across related records but keeps the individual records in the result.

For example:

**Using GROUP BY:**

```sql
SELECT
    CustomerID,
    COUNT(OrderID) AS TotalOrders
FROM Orders
GROUP BY CustomerID;
```

This returns one row per customer.

**Using a window function:**

```sql
SELECT
    OrderID,
    CustomerID,
    OrderDate,
    COUNT(OrderID) OVER (
        PARTITION BY CustomerID
    ) AS TotalOrders
FROM Orders;
```

This returns individual orders while displaying the total number of orders placed by each customer on every corresponding row.

The difference is that `GROUP BY` reduces the number of rows, whereas a window function preserves the individual records.

## 2. Understanding the OVER() Clause

Window functions use the `OVER()` clause to define the set of rows over which a calculation should be performed.

Basic syntax:

```sql
function_name() OVER (
    PARTITION BY column_name
    ORDER BY column_name
)
```

The `OVER()` clause can contain two important components:

**PARTITION BY**

Divides the result set into smaller groups, called partitions.

Each partition is processed independently.

For example:

```sql
PARTITION BY CustomerID
```

This means that calculations will be performed separately for each customer.

Unlike `GROUP BY`, partitioning does not combine the rows into one record per group.

**ORDER BY**

Defines the order in which rows should be considered within a window.

For example:

```sql
ORDER BY OrderDate
```

This arranges the records chronologically within each partition.

`PARTITION BY` and `ORDER BY` are optional depending on the window function and the calculation being performed.

## 3. Aggregate Window Functions

Aggregate functions such as `SUM()`, `AVG()`, `COUNT()`, `MIN()`, and `MAX()` can be used as window functions.

This allows us to calculate aggregate values without grouping the records into a single row.

### Example 1: Total orders per customer

A retail business wants to see every order alongside the total number of orders placed by that customer.

```sql
SELECT
    OrderID,
    CustomerID,
    OrderDate,
    COUNT(OrderID) OVER (
        PARTITION BY CustomerID
    ) AS TotalOrders
FROM Orders;
```

The `COUNT()` function calculates the number of orders in each customer's partition.

Every order remains visible, and the customer's total order count is repeated across their records.

### Example 2: Total spending per customer

Suppose a business wants to calculate the total spending per customer while retaining individual order details.

```sql
SELECT
    o.OrderID,
    o.CustomerID,
    od.ProductID,
    od.Quantity,
    p.Price,
    od.Quantity * p.Price AS OrderValue,
    SUM(od.Quantity * p.Price) OVER (
        PARTITION BY o.CustomerID
    ) AS CustomerTotalSpending
FROM Orders o
INNER JOIN OrderDetails od
    ON o.OrderID = od.OrderID
INNER JOIN Products p
    ON od.ProductID = p.ProductID;
```

The query calculates the value of each order detail and then calculates the total spending across all records belonging to the same customer.

The result retains the individual order-detail records.

*Note: This example uses the current product price. Use a stored transaction price instead if the database records historical selling prices.*

### Example 3: Average product price by category

A business wants to compare individual product prices against the average price of products in the same category.

```sql
SELECT
    ProductID,
    ProductName,
    Category,
    Price,
    AVG(Price) OVER (
        PARTITION BY Category
    ) AS CategoryAveragePrice
FROM Products;
```

The average price is calculated separately for each product category.

Each product remains visible alongside its category's average price.

## 4. Ranking Window Functions

Ranking functions assign positions to records based on a specified ordering.

They are useful when analysing product performance, customer activity, sales, or other business metrics.

SQL provides three commonly used ranking functions:

- `ROW_NUMBER()`
- `RANK()`
- `DENSE_RANK()`

### 4.1 ROW_NUMBER()

`ROW_NUMBER()` assigns a unique sequential number to each row within a window.

Example: Rank products according to their prices, from highest to lowest.

```sql
SELECT
    ProductID,
    ProductName,
    Category,
    Price,
    ROW_NUMBER() OVER (
        ORDER BY Price DESC
    ) AS RowNumber
FROM Products;
```

The most expensive product receives row number 1, followed by row number 2, and so on.

Even when two products have the same price, they receive different row numbers.

To ensure consistent ordering when prices are equal, include another column:

```sql
ROW_NUMBER() OVER (
    ORDER BY Price DESC, ProductID ASC
)
```

### 4.2 RANK()

`RANK()` assigns the same rank to records with equal values.

However, it skips subsequent rank positions when there are ties.

Example:

```sql
SELECT
    ProductID,
    ProductName,
    Price,
    RANK() OVER (
        ORDER BY Price DESC
    ) AS ProductRank
FROM Products;
```

Suppose the product prices produce the following ranking:

| Product | Price | Rank |
|---|---:|---:|
| Product A | 5,000 | 1 |
| Product B | 4,000 | 2 |
| Product C | 4,000 | 2 |
| Product D | 3,000 | 4 |

Products B and C receive the same rank because their prices are equal. The next product receives rank 4.

### 4.3 DENSE_RANK()

`DENSE_RANK()` also assigns the same rank to records with equal values, but it does not skip rank positions.

```sql
SELECT
    ProductID,
    ProductName,
    Price,
    DENSE_RANK() OVER (
        ORDER BY Price DESC
    ) AS ProductRank
FROM Products;
```

Using the same example:

| Product | Price | Dense Rank |
|---|---:|---:|
| Product A | 5,000 | 1 |
| Product B | 4,000 | 2 |
| Product C | 4,000 | 2 |
| Product D | 3,000 | 3 |

### Comparing the Ranking Functions

| Function | Handles ties | Skips ranks after ties |
|---|---|---|
| ROW_NUMBER() | Assigns different numbers | No |
| RANK() | Assigns the same rank | Yes |
| DENSE_RANK() | Assigns the same rank | No |

### Ranking products within each category

Ranking does not have to be performed across the entire result set.

We can use `PARTITION BY` to rank products separately within each category.

```sql
SELECT
    ProductID,
    ProductName,
    Category,
    Price,
    RANK() OVER (
        PARTITION BY Category
        ORDER BY Price DESC
    ) AS CategoryRank
FROM Products;
```

The ranking starts again within each category.

This is useful when a business wants to identify the most expensive products within each product category rather than across the entire inventory.

## 5. Using LAG() and LEAD()

Sometimes analysis requires comparing a record with another record that appears before or after it.

SQL provides two window functions for this purpose:

- `LAG()`: Retrieves a value from a previous row.
- `LEAD()`: Retrieves a value from a subsequent row.

These functions are particularly useful when analysing changes over time.

### 5.1 LAG()

Suppose a business wants to compare each customer's order date with the date of their previous order.

```sql
SELECT
    OrderID,
    CustomerID,
    OrderDate,
    LAG(OrderDate) OVER (
        PARTITION BY CustomerID
        ORDER BY OrderDate
    ) AS PreviousOrderDate
FROM Orders;
```

The function:

- Separates orders by customer.
- Arranges each customer's orders chronologically.
- Retrieves the order date from the previous row.

For the first order belonging to each customer, there is no previous order, so the result is `NULL` by default.

### Comparing values using LAG()

We can also use `LAG()` to compare the current order value with the previous order value.

```sql
SELECT
    OrderID,
    CustomerID,
    OrderDate,
    TotalAmount,
    LAG(TotalAmount) OVER (
        PARTITION BY CustomerID
        ORDER BY OrderDate
    ) AS PreviousOrderAmount
FROM Orders;
```

This example assumes the Orders table contains a `TotalAmount` column. If the order value is calculated from OrderDetails and Products, first prepare that calculation in a CTE.

### 5.2 LEAD()

`LEAD()` retrieves a value from a subsequent row.

For example:

```sql
SELECT
    OrderID,
    CustomerID,
    OrderDate,
    LEAD(OrderDate) OVER (
        PARTITION BY CustomerID
        ORDER BY OrderDate
    ) AS NextOrderDate
FROM Orders;
```

This retrieves the date of each customer's next order.

For the final order in each customer's sequence, the result is `NULL` because there is no subsequent order.

### Difference between LAG() and LEAD()

| LAG() | LEAD() |
|---|---|
| Looks at a previous row | Looks at a subsequent row |
| Useful for previous-period comparisons | Useful for next-period comparisons |
| Can compare current and previous values | Can compare current and next values |

## 6. Calculating Running Totals

A running total is a cumulative calculation that adds values progressively as we move through an ordered set of records.

For example, a business may want to monitor how much revenue has accumulated over time.

We can use `SUM()` as a window function with `ORDER BY`.

```sql
SELECT
    OrderID,
    OrderDate,
    TotalAmount,
    SUM(TotalAmount) OVER (
        ORDER BY OrderDate, OrderID
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS RunningTotal
FROM Orders;
```

This example assumes that the Orders table contains a `TotalAmount` column.

The window frame defines which rows are included in the calculation:

- `UNBOUNDED PRECEDING` means the calculation starts from the first row in the window.
- `CURRENT ROW` means the calculation includes the current row.

As each new order is processed, its amount is added to the previous accumulated total.

### Running total per customer

A business may want to calculate cumulative spending separately for each customer.

```sql
SELECT
    OrderID,
    CustomerID,
    OrderDate,
    TotalAmount,
    SUM(TotalAmount) OVER (
        PARTITION BY CustomerID
        ORDER BY OrderDate, OrderID
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS CustomerRunningTotal
FROM Orders;
```

The `PARTITION BY CustomerID` ensures that the running total starts again for each customer.

The `ORDER BY` clause establishes the sequence in which the values are accumulated.

The explicit `ROWS` frame makes the intended row-by-row accumulation clear.

## 7. Understanding Window Frames

A window frame determines which rows within a window are included in a calculation for the current row.

This is especially important when calculating running totals, moving averages, and other cumulative or rolling calculations.

Consider the following example:

```sql
SUM(TotalAmount) OVER (
    ORDER BY OrderDate
    ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
)
```

This calculates the sum of:

- The current row.
- The row immediately before it.
- The second row before it.

The result is a rolling sum across up to three rows.

Other useful frame boundaries include:

- `UNBOUNDED PRECEDING`: Starts at the first row in the partition.
- `N PRECEDING`: Includes a specified number of rows before the current row.
- `CURRENT ROW`: Includes the current row.
- `N FOLLOWING`: Includes a specified number of rows after the current row.
- `UNBOUNDED FOLLOWING`: Extends to the last row in the partition.

The frame can be defined using `ROWS` or `RANGE`. `ROWS` counts physical rows, while `RANGE` considers ordering values and their peers. For beginner exercises involving running totals, `ROWS` is often easier to reason about.

## 8. Combining Window Functions with CTEs

Window functions are frequently combined with CTEs to organize more complex analysis.

For example, a business wants to identify the three highest-priced products in each category.

We can first rank the products using a window function, then filter the resulting ranks in the main query.

```sql
WITH RankedProducts AS (
    SELECT
        ProductID,
        ProductName,
        Category,
        Price,
        RANK() OVER (
            PARTITION BY Category
            ORDER BY Price DESC
        ) AS ProductRank
    FROM Products
)

SELECT *
FROM RankedProducts
WHERE ProductRank <= 3;
```

The CTE calculates the rank of every product within its category.

The main query retrieves products whose rank is three or less.

This is useful because window functions generally cannot be filtered directly in the `WHERE` clause of the same query block in MySQL.

A CTE or subquery provides an intermediate result that can be filtered in an outer query.

**Important:** Using `RANK()` may return more than three products in a category if there are ties. If the requirement is exactly three rows per category, use `ROW_NUMBER()` with a deterministic tie-breaker such as `ProductID`.

## 9. Combining Window Functions with CASE WHEN

Window functions can also be used alongside conditional logic.

For example, a business wants to rank products by price and classify them according to their position.

```sql
WITH RankedProducts AS (
    SELECT
        ProductID,
        ProductName,
        Category,
        Price,
        ROW_NUMBER() OVER (
            PARTITION BY Category
            ORDER BY Price DESC, ProductID
        ) AS ProductRank
    FROM Products
)

SELECT
    ProductID,
    ProductName,
    Category,
    Price,
    ProductRank,
    CASE
        WHEN ProductRank = 1 THEN 'Most Expensive'
        WHEN ProductRank <= 3 THEN 'Top 3'
        ELSE 'Other Products'
    END AS ProductCategory
FROM RankedProducts;
```

The CTE first assigns a row number to each product within its category.

The main query then uses `CASE WHEN` to classify the products according to their rankings.

This demonstrates how window functions can be integrated with other SQL features to perform more advanced analysis.

## 10. Window Functions vs Aggregate Functions

It is important to understand that aggregate functions and window functions are related, but they serve different purposes.

| Aggregate functions with GROUP BY | Window functions |
|---|---|
| Summarise records into groups | Calculate values across related rows |
| Usually reduce the number of returned rows | Preserve individual rows |
| Use GROUP BY to define groups | Use OVER() to define windows |
| Useful for summary reports | Useful for comparisons, rankings, and trends |

For example, if a business wants one row showing total orders per customer, `GROUP BY` is appropriate.

If it wants every order displayed alongside the customer's total order count, a window function is more suitable.

## 11. Common Mistakes When Using Window Functions

**1. Forgetting the OVER() clause**

Window functions require an `OVER()` clause to define the window over which the calculation is performed.

**2. Confusing PARTITION BY with GROUP BY**

`PARTITION BY` divides rows into calculation windows but does not collapse them into one row per group.

**3. Using ORDER BY incorrectly**

For ranking and sequential calculations, the ordering determines how rows are processed. Make sure it reflects the intended business requirement.

**4. Filtering window function results directly in WHERE**

In MySQL, you cannot generally reference a window function result in the `WHERE` clause of the same query block. Use a CTE or subquery to filter the result.

**5. Ignoring ties in ranking**

Understand the difference between `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()` before selecting a ranking function.

**6. Forgetting the window frame**

For running totals and rolling calculations, explicitly defining the frame can prevent unintended results.

**7. Using non-unique ordering for sequential calculations**

When multiple records share the same date or ordering value, include a unique tie-breaker where a consistent sequence is required.

## 12. Practical Exercise

### Business Scenario: Retail Sales Performance Analysis

A retail business wants to analyse its products, customer activity, and order performance.

Using the `retailstore1` database, complete the following tasks.

**Task 1: Customer Order Counts**

Write a query that displays:

- OrderID
- CustomerID
- OrderDate
- Total number of orders placed by each customer

Use `COUNT()` as a window function and partition the results by CustomerID.

**Task 2: Product Ranking**

Rank all products according to their prices, from highest to lowest.

Display:

- ProductID
- ProductName
- Category
- Price
- Product rank

Use `RANK()`.

**Task 3: Category-Based Ranking**

Rank products separately within each category according to their prices.

Display the product details and their category ranking.

**Task 4: Previous Order Comparison**

Use `LAG()` to retrieve the previous order date for each customer.

Display the current order date alongside the previous order date.

**Task 5: Next Order Comparison**

Use `LEAD()` to retrieve the next order date for each customer.

**Task 6: Running Total**

Using an available order amount column or a calculated order value, calculate the running total of sales ordered chronologically.

**Task 7: Top Three Products**

Use a CTE and a window function to identify the three highest-priced products in each category.

**Task 8: Customer Spending Analysis**

Calculate the total spending per customer using a window function.

Display individual order details alongside the total spending for each customer.

**Task 9: Product Classification**

Use a window function to rank products within each category.

Then use `CASE WHEN` to classify them as:

- First: Rank 1.
- Top Three: Ranks 2 and 3.
- Other: All remaining ranks.

## 13. Lesson Summary

In this lesson, we explored window functions and how they allow SQL to perform calculations across related rows without removing individual records.

You should now understand:

- What window functions are and when they are useful.
- The purpose of the `OVER()` clause.
- How `PARTITION BY` divides records into calculation windows.
- How aggregate functions can be used as window functions.
- The difference between `ROW_NUMBER()`, `RANK()`, and `DENSE_RANK()`.
- How `LAG()` and `LEAD()` compare records across rows.
- How to calculate running totals and rolling calculations.
- How to combine window functions with CTEs and CASE WHEN.

Window functions are particularly important in data analysis because they allow us to perform rankings, comparisons, cumulative calculations, and trend analysis directly in SQL.

They are widely used when preparing datasets for reporting, business intelligence, and analytical applications.

**Next lesson:** Views in SQL and how to save reusable queries as database objects.