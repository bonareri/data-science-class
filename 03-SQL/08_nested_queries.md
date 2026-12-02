# Lesson 7: Writing Combined SQL Queries

## 1. Introduction

So far, we have learned SQL concepts individually. We have used SELECT to retrieve data, WHERE to filter records, JOIN to combine tables, GROUP BY to summarise information, HAVING to filter grouped results, and CASE WHEN to apply conditional logic.

In real-world data analysis, these concepts are rarely used in isolation.

A business question may require us to:
- Retrieve information from several tables.
- Filter records based on specific conditions.
- Calculate totals or averages.
- Group records into categories.
- Filter groups based on aggregate results.
- Classify records using conditional logic.
- Sort the final results.

Combined queries allow us to bring these concepts together to answer more complex business questions.

## 2. Understanding the Structure of a Combined Query

Consider a retail business that wants to analyse customer purchasing behaviour.

The management team wants to identify customers who have spent more than KSh 50,000 on purchases made from January 2026 onwards.

To answer this question, we need to:

1. Retrieve customer information.
2. Connect customers to their orders.
3. Connect orders to the products purchased.
4. Calculate the value of each purchase.
5. Calculate total spending for each customer.
6. Retain customers whose total spending exceeds KSh 50,000.
7. Sort customers by their total spending.

This requires several SQL concepts working together.

A combined query generally follows this structure:

```sql
SELECT
    columns,
    aggregate_functions,
    CASE expressions
FROM table_name
JOIN another_table
    ON join_condition
WHERE row_conditions
GROUP BY grouping_columns
HAVING group_conditions
ORDER BY sorting_columns
LIMIT number_of_records;
```

Not every query requires all these clauses. The structure depends on the business question being addressed.

## 3. Combining JOIN, WHERE, GROUP BY, HAVING and ORDER BY

### Business problem

The retail management team wants to identify customers who have spent more than KSh 50,000 on purchases made from January 2026 onwards.

The results should display each customer's name and total spending, ordered from the highest spender to the lowest.

### SQL query

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    SUM(od.Quantity * p.Price) AS TotalSpent
FROM Customers AS c
INNER JOIN Orders AS o
    ON c.CustomerID = o.CustomerID
INNER JOIN OrderDetails AS od
    ON o.OrderID = od.OrderID
INNER JOIN Products AS p
    ON od.ProductID = p.ProductID
WHERE o.OrderDate >= '2026-01-01'
GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName
HAVING SUM(od.Quantity * p.Price) > 50000
ORDER BY TotalSpent DESC;
```

### Understanding the query

**Step 1: Retrieve the required information**

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    SUM(od.Quantity * p.Price) AS TotalSpent
```

We select the customer details and calculate their total spending.

**Step 2: Combine related tables**

```sql
FROM Customers AS c
INNER JOIN Orders AS o
    ON c.CustomerID = o.CustomerID
INNER JOIN OrderDetails AS od
    ON o.OrderID = od.OrderID
INNER JOIN Products AS p
    ON od.ProductID = p.ProductID
```

We connect the four tables to access customer information, order records, purchased quantities and product prices.

**Step 3: Filter individual records**

```sql
WHERE o.OrderDate >= '2026-01-01'
```

Only orders placed from 1 January 2026 onwards are considered.

**Step 4: Group records**

```sql
GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName
```

The records are grouped according to each customer.

**Step 5: Filter grouped results**

```sql
HAVING SUM(od.Quantity * p.Price) > 50000
```

Only customers whose total spending exceeds KSh 50,000 are retained.

**Step 6: Sort the results**

```sql
ORDER BY TotalSpent DESC;
```

Customers are displayed from the highest spender to the lowest.

This example demonstrates how different SQL clauses work together to answer one business question.

## 4. Combining CASE WHEN with Aggregate Functions and GROUP BY

### Business problem

The retail manager wants to understand the distribution of products according to their stock levels.

Products should be classified into three categories:

- Low Stock: Fewer than 10 units.
- Moderate Stock: 10 to 50 units.
- Sufficient Stock: More than 50 units.

The manager wants to know how many products fall into each category.

### SQL query

```sql
SELECT
    CASE
        WHEN Stock < 10 THEN 'Low Stock'
        WHEN Stock <= 50 THEN 'Moderate Stock'
        ELSE 'Sufficient Stock'
    END AS StockCategory,
    COUNT(*) AS TotalProducts
FROM Products
GROUP BY
    CASE
        WHEN Stock < 10 THEN 'Low Stock'
        WHEN Stock <= 50 THEN 'Moderate Stock'
        ELSE 'Sufficient Stock'
    END
ORDER BY TotalProducts DESC;
```

### Understanding the query

- CASE WHEN assigns each product a stock category.
- COUNT() calculates the number of products.
- GROUP BY groups products according to their calculated categories.
- ORDER BY displays the categories according to the number of products in each group.

The result provides a summary of the store's inventory distribution.

## 5. Combining JOIN, GROUP BY, HAVING and CASE WHEN

### Business problem

Management wants to analyse customer purchasing behaviour by classifying customers according to the number of orders they have placed.

The categories are:

- Frequent Customer: More than 5 orders.
- Regular Customer: Between 2 and 5 orders.
- New Customer: Fewer than 2 orders.

The report should display the customer's name, total number of orders and customer category.

### SQL query

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    COUNT(DISTINCT o.OrderID) AS TotalOrders,
    CASE
        WHEN COUNT(DISTINCT o.OrderID) > 5
            THEN 'Frequent Customer'
        WHEN COUNT(DISTINCT o.OrderID) >= 2
            THEN 'Regular Customer'
        ELSE 'New Customer'
    END AS CustomerCategory
FROM Customers AS c
LEFT JOIN Orders AS o
    ON c.CustomerID = o.CustomerID
GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName
ORDER BY TotalOrders DESC;
```

### Understanding the query

- LEFT JOIN ensures that customers without orders are also included.
- COUNT(DISTINCT o.OrderID) calculates the number of unique orders for each customer.
- GROUP BY creates a group for each customer.
- CASE WHEN assigns a category based on the calculated order count.
- ORDER BY sorts customers according to their order activity.

This query demonstrates how conditional logic can be applied to aggregate results.

## 6. Combining WHERE, GROUP BY and HAVING

### Business problem

The retail manager wants to identify product categories whose average product price exceeds KSh 10,000.

However, only products currently in stock should be included in the analysis.

### SQL query

```sql
SELECT
    Category,
    COUNT(*) AS TotalProducts,
    AVG(Price) AS AveragePrice,
    SUM(Stock) AS TotalStock
FROM Products
WHERE Stock > 0
GROUP BY Category
HAVING AVG(Price) > 10000
ORDER BY AveragePrice DESC;
```

### Understanding the query

- WHERE excludes products that are out of stock.
- GROUP BY organises the remaining products by category.
- COUNT() calculates the number of products in each category.
- AVG() calculates the average price.
- SUM() calculates the total available stock.
- HAVING retains categories whose average price exceeds KSh 10,000.
- ORDER BY sorts the categories by average price.

This example reinforces the difference between filtering individual records and filtering grouped results.

## 7. Combining JOINs with Conditional Aggregation

### Business problem

Management wants to compare completed and pending orders for each customer.

The report should display:
- Customer name.
- Number of completed orders.
- Number of pending orders.
- Total number of orders.

### SQL query

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,

    COUNT(
        CASE
            WHEN o.Status = 'Completed' THEN 1
        END
    ) AS CompletedOrders,

    COUNT(
        CASE
            WHEN o.Status = 'Pending' THEN 1
        END
    ) AS PendingOrders,

    COUNT(o.OrderID) AS TotalOrders

FROM Customers AS c
LEFT JOIN Orders AS o
    ON c.CustomerID = o.CustomerID

GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName

ORDER BY TotalOrders DESC;
```

### Understanding the query

This query uses conditional aggregation to calculate different summaries from the same set of records.

For completed orders, CASE WHEN returns 1 when the order status is Completed. COUNT() then counts the non-NULL results.

The same approach is used for pending orders.

The LEFT JOIN ensures customers without orders remain in the report. Their order counts will be zero.

This technique is particularly useful when building business reports and dashboards.

## 8. Understanding How SQL Clauses Work Together

When writing combined queries, it is important to understand the logical processing order.

A simplified logical processing sequence is:

| Order | SQL clause | Purpose |
|---:|---|---|
| 1 | FROM | Identifies the source table |
| 2 | JOIN / ON | Combines related tables |
| 3 | WHERE | Filters individual records |
| 4 | GROUP BY | Creates groups |
| 5 | HAVING | Filters grouped results |
| 6 | SELECT | Determines returned columns and calculations |
| 7 | ORDER BY | Sorts the results |
| 8 | LIMIT | Restricts the number of results |

The order in which clauses are written is not exactly the same as the logical order in which SQL processes them.

Understanding this sequence helps students decide where each condition belongs.

## 9. Common Mistakes When Writing Combined Queries

### Using WHERE instead of HAVING

WHERE filters individual records. HAVING filters grouped results.

For example, filtering customers based on their total spending requires HAVING because total spending is an aggregate calculation.

### Forgetting GROUP BY

When a query combines aggregate functions with ordinary selected columns, the non-aggregated columns generally need to be included in GROUP BY.

### Incorrect JOIN conditions

Joining unrelated columns can produce incorrect results and unexpected record duplication.

### Counting duplicated records

Joining an order to multiple order-detail records can cause an order to appear several times.

Use COUNT(DISTINCT OrderID) when the requirement is to count unique orders.

### Applying CASE WHEN in the wrong order

SQL evaluates CASE conditions from top to bottom. More specific conditions should appear before broader conditions where they overlap.

### Using incorrect aggregate calculations

Before writing a query, understand what each row represents and what should be counted or summed. A JOIN can change the number of rows, which can affect aggregate results.

## 10. Knowledge Check

1. Why are combined queries useful in data analysis?
2. What is the difference between WHERE and HAVING?
3. Why would a query require both JOIN and GROUP BY?
4. How can CASE WHEN be used with aggregate functions?
5. Why might COUNT(DISTINCT OrderID) be necessary after joining Orders and OrderDetails?
6. What happens when a LEFT JOIN is used instead of an INNER JOIN?
7. At what stage does SQL logically apply HAVING?
8. Why is it important to understand the logical processing order of SQL clauses?

## 11. Practical Exercise: Retail Business Analysis

The retail management team wants a comprehensive report to understand customer behaviour, product performance and inventory levels.

Using the `retailstore1` database, write queries to answer the following business questions.

### Task 1: Customer Order Analysis

Retrieve each customer's name and the total number of orders they have placed.

Classify customers as:

- Frequent Customer: More than 5 orders.
- Regular Customer: 2 to 5 orders.
- New Customer: Fewer than 2 orders.

Include customers who have never placed an order.

### Task 2: Customer Spending Analysis

Calculate the total amount spent by each customer.

Only consider orders placed from 1 January 2026 onwards.

Display customers whose total spending exceeds KSh 50,000, sorted from the highest spender to the lowest.

### Task 3: Product Inventory Analysis

Classify products according to their stock quantities:

- Low Stock: Below 10.
- Moderate Stock: 10 to 50.
- Sufficient Stock: Above 50.

Calculate the number of products in each category and sort the results by product count.

### Task 4: Product Category Analysis

For each product category, calculate:

- Number of products.
- Average product price.
- Total available stock.

Only include products with stock greater than zero.

Display categories whose average product price exceeds KSh 10,000.

### Task 5: Order Status Analysis

For each customer, calculate:

- Number of completed orders.
- Number of pending orders.
- Total number of orders.

Sort the results by total orders in descending order.

### Task 6: Product Sales Analysis

Using the Orders, OrderDetails and Products tables, calculate the total quantity ordered for each product.

Display only products whose total ordered quantity exceeds 10 units.

### Task 7: Customer Classification

Calculate the total spending for each customer and classify them as:

- High Value: Spending above KSh 100,000.
- Medium Value: Spending between KSh 50,000 and KSh 100,000.
- Low Value: Spending below KSh 50,000.

Display the customer's name, total spending and assigned category.

## 12. Lesson Summary

Combined SQL queries bring together multiple SQL concepts to answer realistic business questions.

In this lesson, we applied:

- SELECT to retrieve required information.
- JOIN to combine related tables.
- WHERE to filter individual records.
- Aggregate functions to calculate summaries.
- GROUP BY to organise records into groups.
- HAVING to filter grouped results.
- CASE WHEN to apply conditional classifications.
- ORDER BY to sort results.

The key skill is not simply memorising SQL syntax. It is understanding a business question, identifying the information required, and selecting the appropriate SQL clauses to construct a query that answers it.