# Lesson 5: Grouping and Filtering Data Using GROUP BY and HAVING

## 1. Introduction

Businesses rarely need to look at individual records only. They often want summaries that reveal patterns across their data.

For example, the management team of a retail store may want to know:

- How many products are available in each category?
- What is the total stock quantity for each product category?
- What is the average product price in each category?
- How many orders have been placed under each order status?
- Which product categories have more than three products?

Aggregate functions such as `COUNT()`, `SUM()`, and `AVG()` help calculate summaries. However, when we want these calculations performed separately for different categories, we need `GROUP BY`.

The `HAVING` clause allows us to filter those groups based on aggregate results.

## 2. Understanding GROUP BY

The `GROUP BY` clause organises rows that share the same value in one or more columns into groups.

SQL then performs aggregate calculations separately for each group.

Consider the `Products` table in our `retailstore1` database.

Each product belongs to a category. Instead of calculating the total number of products in the entire store, management may want to know how many products belong to each category.

We can achieve this using `GROUP BY`.

```sql
SELECT
    Category,
    COUNT(*) AS TotalProducts
FROM Products
GROUP BY Category;
```

### Understanding the query

- `SELECT Category` specifies the category to display.
- `COUNT(*)` counts the number of records in each group.
- `FROM Products` identifies the source table.
- `GROUP BY Category` groups records according to their category.

The result contains one row for each distinct category, together with the number of products belonging to that category.

### How GROUP BY works

Suppose the Products table contains the following records:

| ProductName | Category | Price |
|---|---|---:|
| Laptop | Electronics | 75000 |
| Mouse | Electronics | 1500 |
| Desk | Furniture | 12000 |
| Chair | Furniture | 8500 |
| Notebook | Stationery | 200 |

When we group by `Category`, SQL organises the records into three groups:

- Electronics
- Furniture
- Stationery

The aggregate function is then applied separately to each group.

The important idea is that GROUP BY changes the level at which calculations are performed. Instead of calculating one summary for the entire table, SQL calculates a separate summary for each group.

## 3. Using GROUP BY with Aggregate Functions

GROUP BY becomes especially useful when combined with aggregate functions.

### Counting records in each group

Suppose management wants to know the number of products in each category.

```sql
SELECT
    Category,
    COUNT(*) AS TotalProducts
FROM Products
GROUP BY Category;
```

### Calculating total stock per category

The store also wants to understand how much inventory is available in each category.

```sql
SELECT
    Category,
    SUM(Stock) AS TotalStock
FROM Products
GROUP BY Category;
```

Here, `SUM(Stock)` calculates the total stock quantity for each category.

### Calculating average price per category

Management may also want to compare the average prices of products across categories.

```sql
SELECT
    Category,
    AVG(Price) AS AveragePrice
FROM Products
GROUP BY Category;
```

### Finding the highest and lowest prices per category

We can use `MAX()` and `MIN()` to identify the highest and lowest product prices within each category.

```sql
SELECT
    Category,
    MAX(Price) AS HighestPrice,
    MIN(Price) AS LowestPrice
FROM Products
GROUP BY Category;
```

These examples demonstrate that GROUP BY is not limited to counting records. It can be used with different aggregate functions depending on the business question.

## 4. Grouping by More Than One Column

Sometimes grouping by a single column is not enough to provide the level of detail required.

For example, management may want to analyse orders according to both their status and the customer who placed them.

SQL allows us to group records using multiple columns.

```sql
SELECT
    CustomerID,
    Status,
    COUNT(*) AS TotalOrders
FROM Orders
GROUP BY CustomerID, Status;
```

This query creates groups based on combinations of `CustomerID` and `Status`.

For example, orders belonging to Customer 1 with a status of Pending will form one group, while orders belonging to Customer 1 with a status of Completed will form another group.

Each unique combination produces a separate result row.

## 5. Understanding the HAVING Clause

The `HAVING` clause filters groups created by `GROUP BY`.

To understand why HAVING is necessary, consider this business requirement:

The retail manager wants to identify product categories that have more than two products.

We already know how to count products in each category using GROUP BY. However, we now need to filter the grouped results based on the calculated count.

This is where HAVING becomes useful.

```sql
SELECT
    Category,
    COUNT(*) AS TotalProducts
FROM Products
GROUP BY Category
HAVING COUNT(*) > 2;
```

### Understanding the query

- `GROUP BY Category` creates a group for each product category.
- `COUNT(*)` calculates the number of products in each category.
- `HAVING COUNT(*) > 2` retains only categories containing more than two products.

Unlike WHERE, HAVING is designed to filter grouped results using aggregate calculations.

## 6. Difference Between WHERE and HAVING

Both WHERE and HAVING filter data, but they operate at different stages of a query.

**WHERE filters individual rows before grouping.**

**HAVING filters groups after grouping and aggregation.**

Consider the following business question:

Management wants to calculate the average product price for each category, but only wants to consider products whose prices are above KSh 1,000.

We can use WHERE to filter the individual products before calculating the averages.

```sql
SELECT
    Category,
    AVG(Price) AS AveragePrice
FROM Products
WHERE Price > 1000
GROUP BY Category;
```

Now consider a different requirement:

Management wants to display only categories whose average product price is above KSh 10,000.

This requires HAVING because we are filtering based on an aggregate result.

```sql
SELECT
    Category,
    AVG(Price) AS AveragePrice
FROM Products
GROUP BY Category
HAVING AVG(Price) > 10000;
```

### Comparing WHERE and HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters groups |
| Applied before GROUP BY | Applied after GROUP BY |
| Commonly used with regular column conditions | Commonly used with aggregate conditions |
| Does not directly filter using aggregate calculations | Can filter using aggregate calculations |

The two clauses can also be used together.

```sql
SELECT
    Category,
    AVG(Price) AS AveragePrice
FROM Products
WHERE Stock > 0
GROUP BY Category
HAVING AVG(Price) > 10000;
```

This query first excludes products that are out of stock. It then groups the remaining products by category, calculates the average price, and retains only categories whose average price exceeds KSh 10,000.

## 7. Understanding the Logical Processing Order

SQL statements are written in a particular order, but the database processes their clauses according to a logical sequence.

For queries involving grouping, the simplified logical processing order is:

1. `FROM` – identifies the source table.
2. `WHERE` – filters individual records.
3. `GROUP BY` – organises records into groups.
4. `HAVING` – filters the groups.
5. `SELECT` – determines the columns and calculations returned.
6. `ORDER BY` – sorts the final results.
7. `LIMIT` – restricts the number of returned rows.

Understanding this order helps explain why aggregate functions are used in HAVING rather than directly in WHERE.

For example, SQL must first form the groups and calculate their aggregate values before it can filter those groups using HAVING.

## 8. Combining GROUP BY, HAVING and ORDER BY

We can combine grouping, filtering and sorting to answer more detailed business questions.

Suppose management wants to identify product categories with more than two products and display the categories with the highest number of products first.

```sql
SELECT
    Category,
    COUNT(*) AS TotalProducts
FROM Products
GROUP BY Category
HAVING COUNT(*) > 2
ORDER BY TotalProducts DESC;
```

This query:

- Groups products by category.
- Counts the products in each category.
- Retains categories with more than two products.
- Sorts the remaining categories by product count in descending order.

This is useful when management wants to identify categories with the largest product ranges.

## 9. Common GROUP BY and HAVING Mistakes

### Selecting columns that are not grouped or aggregated

Consider this query:

```sql
SELECT
    Category,
    ProductName,
    COUNT(*) AS TotalProducts
FROM Products
GROUP BY Category;
```

This query is problematic because `ProductName` is neither included in the GROUP BY clause nor aggregated.

A category can contain several product names, so SQL cannot determine which single product name should represent the entire category.

When using GROUP BY, every selected expression should generally be either:

- Included in the GROUP BY clause, or
- Calculated using an aggregate function.

### Using WHERE to filter aggregate results

The following query is invalid:

```sql
SELECT
    Category,
    COUNT(*) AS TotalProducts
FROM Products
GROUP BY Category
WHERE COUNT(*) > 2;
```

WHERE cannot directly filter the result of an aggregate calculation.

The correct approach is:

```sql
SELECT
    Category,
    COUNT(*) AS TotalProducts
FROM Products
GROUP BY Category
HAVING COUNT(*) > 2;
```

### Confusing row filtering with group filtering

Remember that WHERE removes individual records before grouping, while HAVING removes groups after aggregation.

Choosing the wrong clause can produce results that do not answer the intended business question.

## 10. Knowledge Check

1. What problem does GROUP BY solve?
2. What is the difference between using COUNT(*) with and without GROUP BY?
3. Can GROUP BY be used with SUM(), AVG(), MIN() and MAX()?
4. What happens when we group records using two columns?
5. What is the purpose of HAVING?
6. Why can't WHERE directly filter the result of COUNT(*)?
7. What is the difference between filtering rows and filtering groups?
8. In what order are WHERE, GROUP BY and HAVING logically processed?

## 11. Practical Exercise

The retail management team wants to understand how products and orders are distributed across the business.

Using the `retailstore1` database, write SQL queries to:

1. Count the number of products in each category.
2. Calculate the total stock quantity for each product category.
3. Calculate the average price of products in each category.
4. Identify the highest-priced product in each category.
5. Count the number of orders under each status.
6. Calculate the number of orders placed by each customer.
7. Display only customers who have placed more than one order.
8. Identify product categories with an average price greater than KSh 10,000.
9. Calculate the total stock for each category, considering only products with stock greater than zero.
10. Display product categories with more than two products, sorted by the number of products from highest to lowest.

For each query, students should identify whether the business requirement involves filtering individual records, grouping records, or filtering grouped results.

## 12. Lesson Summary

In this lesson, we explored how SQL groups records and calculates summaries for each group.

We covered:

- The purpose of GROUP BY.
- Using GROUP BY with aggregate functions.
- Grouping records using multiple columns.
- Filtering grouped results using HAVING.
- The difference between WHERE and HAVING.
- Combining GROUP BY, HAVING and ORDER BY.
- Common mistakes when writing grouped queries.

GROUP BY helps us summarise data at different levels, while HAVING allows us to focus on groups that meet specific business conditions.

In the next lesson, we will explore **SQL JOINs**, which allow us to combine related information stored across multiple tables.