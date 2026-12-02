# Lesson 4: Aggregate Functions in SQL

## 1. Lesson Overview

In previous lessons, we learned how to create database tables, insert records, retrieve information, filter results, and modify existing records.

However, businesses often need more than individual records. They need summaries that help them understand their overall performance.

For example, a retail business may want to know:

- How many customers are registered in the database?
- How many products are available for sale?
- What is the total value of the products in stock?
- What is the average product price?
- Which product has the highest price?
- What is the lowest stock quantity recorded?

SQL provides aggregate functions to perform these calculations directly on data stored in database tables.

In this lesson, we will explore five commonly used aggregate functions:

1. COUNT()
2. SUM()
3. AVG()
4. MIN()
5. MAX()

## 2. The Business Problem

Imagine you are working as a data analyst for our retail business.

Management wants a summary of the information stored in the database to support business decisions.

They have requested answers to the following questions:

1. How many customers does the business have?
2. How many products are registered?
3. What is the total quantity of stock available?
4. What is the average price of the products?
5. What is the most expensive product?
6. What is the cheapest product?
7. What is the total stock value based on the current product prices and quantities?

The business does not need to see every individual record to answer these questions. It needs calculations that summarise the information.

Our task is to use SQL aggregate functions to generate these summaries.

## 3. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain what aggregate functions are.
2. Understand the purpose of COUNT().
3. Calculate totals using SUM().
4. Calculate averages using AVG().
5. Identify minimum and maximum values using MIN() and MAX().
6. Combine aggregate functions with WHERE conditions.
7. Use aliases to give calculated columns meaningful names.
8. Understand how aggregate functions handle NULL values.
9. Apply aggregate functions to answer business questions.

## 4. Understanding Aggregate Functions

An aggregate function performs a calculation on a set of values and returns a single result.

Unlike a regular SELECT query, which can return multiple records, an aggregate function summarises values from several records.

Consider our Products table.

It contains individual product records, each with a price and stock quantity.

A regular query might retrieve the price of every product:

```sql
SELECT ProductName, Price
FROM Products;
```

The result contains one row for each product.

However, management may not need all those individual prices. They may only want to know the average price of the products.

We can calculate this using:

```sql
SELECT AVG(Price)
FROM Products;
```

Instead of returning every product's price, SQL calculates the average and returns one result.

This is the main purpose of aggregate functions: turning individual records into meaningful summaries.

## 5. The COUNT() Function

### What does COUNT() do?

COUNT() is used to count records or values in a database.

It is particularly useful when a business needs to determine how many records exist in a table or how many records meet a particular condition.

For example, our retail business may want to know how many customers are registered.

We can write:

```sql
SELECT COUNT(*)
FROM Customers;
```

This counts all rows in the Customers table.

### Understanding COUNT(*)

The asterisk means that we want to count all rows, regardless of the values stored in individual columns.

For example, if the Customers table contains 10 records, the query returns:

| COUNT(*) |
|---:|
| 10 |

### Giving the result a meaningful name

The default column name returned by an aggregate function may not be very descriptive.

We can use an alias to provide a more meaningful name.

```sql
SELECT COUNT(*) AS TotalCustomers
FROM Customers;
```

The result will now have a column called TotalCustomers.

Aliases make query results easier to understand, especially when preparing reports.

### Counting records that meet a condition

Suppose management wants to know how many products belong to the Electronics category.

We can combine COUNT() with WHERE:

```sql
SELECT COUNT(*) AS TotalElectronics
FROM Products
WHERE Category = 'Electronics';
```

The WHERE clause filters the records before COUNT() calculates the result.

### Understanding COUNT(column_name)

COUNT() can also be used with a specific column.

For example:

```sql
SELECT COUNT(PhoneNumber) AS CustomersWithPhone
FROM Customers;
```

There is an important distinction:

- COUNT(*) counts all rows.
- COUNT(column_name) counts only rows where that particular column is not NULL.

This distinction matters when some records have missing or optional values.

## 6. The SUM() Function

### What does SUM() do?

SUM() calculates the total of numeric values in a column.

It is useful when a business needs to calculate quantities, revenue components, expenses, or other numerical totals.

For example, our retail business wants to know the total number of product units currently recorded in stock.

We can write:

```sql
SELECT SUM(Stock) AS TotalStock
FROM Products;
```

SQL adds the stock quantities from all product records and returns the total.

### Calculating totals using conditions

Suppose management wants to know the total stock quantity of Electronics products only.

```sql
SELECT SUM(Stock) AS ElectronicsStock
FROM Products
WHERE Category = 'Electronics';
```

The WHERE clause ensures that only Electronics products are included in the calculation.

### Calculating the total stock value

The business may also want to estimate the total value of its current inventory.

The value of each product's stock can be calculated by multiplying its price by its stock quantity.

We can calculate the total across all products using:

```sql
SELECT SUM(Price * Stock) AS TotalInventoryValue
FROM Products;
```

This is an example of using an expression inside an aggregate function.

For each product, SQL calculates Price multiplied by Stock and then adds the resulting values together.

This gives the estimated inventory value based on the current recorded prices.

**Important:** This is the value of inventory at current listed prices. It is not necessarily the same as accounting inventory value, which may depend on the business's costing method.

## 7. The AVG() Function

### What does AVG() do?

AVG() calculates the arithmetic mean of numeric values in a column.

It adds the relevant values and divides the total by the number of non-NULL values.

For example, management wants to know the average price of all products.

```sql
SELECT AVG(Price) AS AverageProductPrice
FROM Products;
```

SQL calculates the average product price and returns a single result.

### Calculating averages using conditions

Suppose the business wants to know the average price of Electronics products.

```sql
SELECT AVG(Price) AS AverageElectronicsPrice
FROM Products
WHERE Category = 'Electronics';
```

Only products belonging to the Electronics category are included in the calculation.

### Understanding how AVG() handles NULL values

Aggregate functions generally ignore NULL values when performing calculations on a specific column.

For AVG(), this means NULL values are not included in either the total or the count used to calculate the average.

For example, if a column contains:

| Value |
|---:|
| 100 |
| 200 |
| NULL |
| 300 |

The average is:

\[
\frac{100+200+300}{3}=200
\]

NULL is not treated as zero.

This distinction is important when analysing datasets with missing values.

## 8. The MIN() Function

### What does MIN() do?

MIN() identifies the smallest value in a specified column.

For our retail business, management may want to identify the cheapest product.

We can write:

```sql
SELECT MIN(Price) AS LowestProductPrice
FROM Products;
```

The query returns the smallest value in the Price column.

MIN() can also be used with other data types, such as dates, to identify the earliest date.

### Using MIN() with conditions

Suppose management wants to know the cheapest product in the Electronics category.

```sql
SELECT MIN(Price) AS CheapestElectronicsPrice
FROM Products
WHERE Category = 'Electronics';
```

The function calculates the minimum price only among the records that satisfy the WHERE condition.

## 9. The MAX() Function

### What does MAX() do?

MAX() identifies the largest value in a specified column.

For example, management wants to know the highest product price in the database.

```sql
SELECT MAX(Price) AS HighestProductPrice
FROM Products;
```

The query returns the largest value in the Price column.

### Using MAX() with conditions

Suppose management wants to identify the most expensive product in the Furniture category.

```sql
SELECT MAX(Price) AS MostExpensiveFurniture
FROM Products
WHERE Category = 'Furniture';
```

Only Furniture products are considered in the calculation.

### Understanding the difference between MIN() and MAX()

| Function | Purpose | Business question |
|---|---|---|
| MIN() | Returns the smallest value | What is the cheapest product? |
| MAX() | Returns the largest value | What is the most expensive product? |

Both functions can be applied to numeric columns and certain other comparable data types.

## 10. Comparing the Five Aggregate Functions

The five functions we have covered serve different purposes.

| Function | Purpose | Example |
|---|---|---|
| COUNT() | Counts records or non-NULL values | Number of customers |
| SUM() | Calculates a total | Total stock |
| AVG() | Calculates an average | Average product price |
| MIN() | Finds the smallest value | Lowest product price |
| MAX() | Finds the largest value | Highest product price |

Each function helps answer a different type of business question.

The important skill is understanding the question being asked and selecting the appropriate function.

## 11. Combining Aggregate Functions in One Query

We do not have to execute each aggregate function separately.

SQL allows us to use several aggregate functions in a single SELECT statement.

For example, management wants a summary of product prices and stock quantities.

```sql
SELECT
    COUNT(*) AS TotalProducts,
    SUM(Stock) AS TotalStock,
    AVG(Price) AS AveragePrice,
    MIN(Price) AS LowestPrice,
    MAX(Price) AS HighestPrice
FROM Products;
```

This query returns one row containing five calculated values.

Each expression performs a different calculation on the Products table.

This is useful when preparing summary reports because several business metrics can be generated in one query.

## 12. Aggregate Functions and WHERE

Aggregate functions can be combined with WHERE to calculate summaries for selected records.

For example, management wants a summary of Electronics products only.

```sql
SELECT
    COUNT(*) AS TotalProducts,
    SUM(Stock) AS TotalStock,
    AVG(Price) AS AveragePrice,
    MIN(Price) AS LowestPrice,
    MAX(Price) AS HighestPrice
FROM Products
WHERE Category = 'Electronics';
```

The WHERE clause filters the Products table first.

The aggregate functions then calculate their results using only the matching records.

This allows us to generate summaries for particular product categories, price ranges, or stock conditions.

## 13. Understanding NULL Values in Aggregate Functions

NULL represents a missing or unknown value in a database.

Aggregate functions generally handle NULL values differently from ordinary numeric values.

For COUNT(*), every row is counted, including rows containing NULL values.

For COUNT(column_name), SUM(), AVG(), MIN(), and MAX(), NULL values in the specified column are ignored.

Consider the following data:

| Price |
|---:|
| 100 |
| 200 |
| NULL |
| 300 |

The results would be:

| Function | Result |
|---|---:|
| COUNT(*) | 4 |
| COUNT(Price) | 3 |
| SUM(Price) | 600 |
| AVG(Price) | 200 |
| MIN(Price) | 100 |
| MAX(Price) | 300 |

Understanding this behaviour is important because missing values can affect how we interpret summary statistics.

## 14. Practical Business Examples

The following queries demonstrate how aggregate functions can help answer common questions from the retail business.

```sql
-- 1. Count all registered customers
SELECT COUNT(*) AS TotalCustomers
FROM Customers;

-- 2. Count all products
SELECT COUNT(*) AS TotalProducts
FROM Products;

-- 3. Count products in the Electronics category
SELECT COUNT(*) AS ElectronicsProducts
FROM Products
WHERE Category = 'Electronics';

-- 4. Calculate total available stock
SELECT SUM(Stock) AS TotalStock
FROM Products;

-- 5. Calculate average product price
SELECT AVG(Price) AS AveragePrice
FROM Products;

-- 6. Find the cheapest product price
SELECT MIN(Price) AS LowestPrice
FROM Products;

-- 7. Find the highest product price
SELECT MAX(Price) AS HighestPrice
FROM Products;

-- 8. Calculate total inventory value
SELECT SUM(Price * Stock) AS InventoryValue
FROM Products;

-- 9. Calculate the average price of Furniture products
SELECT AVG(Price) AS AverageFurniturePrice
FROM Products
WHERE Category = 'Furniture';

-- 10. Count orders with a Completed status
SELECT COUNT(*) AS CompletedOrders
FROM Orders
WHERE Status = 'Completed';
```

## 15. Knowledge Check

Answer the following questions to assess your understanding.

1. What is an aggregate function?
2. What is the difference between COUNT(*) and COUNT(column_name)?
3. Which aggregate function would you use to calculate total product stock?
4. Which function calculates the average value of a numeric column?
5. What is the difference between MIN() and MAX()?
6. Why might a business use SUM(Price * Stock)?
7. Can multiple aggregate functions be used in one SELECT statement?
8. How does WHERE affect the results of an aggregate function?
9. How do aggregate functions handle NULL values?
10. Why is COUNT(*) different from COUNT(PhoneNumber)?

## 16. Practical Exercise

The retail business wants a summary of its customers, products, and orders.

Using the `retailstore1` database, complete the following tasks:

### Part A: Customer Analysis

1. Count the total number of customers.
2. Count how many customers have a phone number recorded.
3. Count the total number of customer records with a particular email domain, such as `email.com`.

### Part B: Product Analysis

4. Count the total number of products.
5. Calculate the total stock available across all products.
6. Calculate the average price of all products.
7. Identify the cheapest product price.
8. Identify the most expensive product price.
9. Calculate the total estimated inventory value.
10. Calculate the total stock available in the Electronics category.

### Part C: Order Analysis

11. Count the total number of orders.
12. Count the number of orders with a Pending status.
13. Count the number of orders with a Completed status.

### Challenge

Management wants a single summary query for the Products table containing:

- Total number of products.
- Total stock quantity.
- Average product price.
- Lowest product price.
- Highest product price.
- Total estimated inventory value.

Write one SELECT statement that returns all six metrics.

**Reflection:** How can aggregate functions help a business make decisions without having to inspect every individual record?

## 17. Lesson Summary

In this lesson, we explored how SQL aggregate functions can be used to summarise information stored in database tables.

We covered five important functions:

- COUNT() for counting records or non-NULL values.
- SUM() for calculating totals.
- AVG() for calculating averages.
- MIN() for identifying the smallest value.
- MAX() for identifying the largest value.

We also explored how aggregate functions can be combined with WHERE conditions, used together in a single query, and how they handle NULL values.

The key takeaway is that aggregate functions help transform individual records into useful business summaries. They are particularly important in data analysis and reporting because they allow us to calculate meaningful metrics directly from stored data.