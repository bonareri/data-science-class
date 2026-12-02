# Lesson 2: Retrieving, Filtering and Sorting Data Using SQL

## 1. Lesson Overview

Businesses collect large amounts of information, but storing data is only one part of working with a database. We also need to retrieve the information required to answer business questions.

In this lesson, we explore how SQL allows us to retrieve specific information from database tables, filter records based on conditions, sort results, and control the number of records returned.

We will continue using the `retailstore1` database created in Lesson 1.

## 2. The Business Problem

The retail business has successfully centralised its customer, product, and order information in a relational database.

However, the management team now needs to access specific information to support daily operations.

For example:

- The sales team wants to retrieve customer contact information.
- The inventory manager wants to identify products that cost more than KSh 500.
- The procurement team wants to identify products with low stock levels.
- The marketing team wants to know which product categories the business sells.
- Management wants to identify the most expensive products.
- The operations team wants to retrieve only the latest or most relevant records when reviewing information.

The database contains all this information, but management does not need every record every time they make a request.

### Our task

As a data professional, your responsibility is to write SQL queries that retrieve the relevant information from the database.

We will explore how to:

1. Retrieve all records from a table.
2. Select specific columns.
3. Filter records using conditions.
4. Combine multiple filtering conditions.
5. Sort query results.
6. Limit the number of records returned.
7. Retrieve unique values.

## 3. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of the SELECT statement.
2. Retrieve all columns or specific columns from a table.
3. Use the WHERE clause to filter records.
4. Apply SQL comparison operators.
5. Combine conditions using AND and OR.
6. Use parentheses to control the evaluation of conditions.
7. Sort records using ORDER BY.
8. Apply ascending and descending sorting.
9. Limit query results using LIMIT.
10. Retrieve unique values using DISTINCT.
11. Translate business questions into SQL queries.

## 4. Understanding Data Retrieval

Data retrieval refers to the process of accessing information stored in a database.

In SQL, the SELECT statement is used to retrieve data from one or more tables.

For example, consider a retail business with hundreds of products. If the inventory manager wants to review product information, SQL allows them to retrieve the required records without manually opening and searching through spreadsheets.

The general syntax of a SELECT statement is:

```sql
SELECT column_name
FROM table_name;
```

The SELECT clause specifies the information we want to retrieve, while FROM identifies the table containing that information.

## 5. Retrieving All Records Using SELECT *

Sometimes we need to retrieve all the information stored in a table.

The asterisk (`*`) represents all columns in the specified table.

```sql
SELECT *
FROM Customers;
```

This query retrieves every column and every record from the Customers table.

### When would this be useful?

- When exploring a new database.
- When checking whether records were inserted correctly.
- When reviewing the general structure and contents of a table.

Although SELECT * is useful when exploring data, it is generally better to select only the columns required when working with larger databases or building reports.

Retrieving unnecessary columns can increase the amount of data transferred and make query results harder to interpret.

## 6. Selecting Specific Columns

In many situations, we do not need every column in a table.

For example, the marketing team may only need customer names and email addresses when preparing a communication list.

We can specify the required columns in the SELECT statement.

```sql
SELECT FirstName, LastName, Email
FROM Customers;
```

This retrieves only the customer's first name, last name, and email address.

### Why select specific columns?

Selecting specific columns helps us:

- Retrieve only the information required.
- Make query results easier to read.
- Avoid unnecessary data retrieval.
- Produce cleaner outputs for reporting and analysis.

The order of the columns in the SELECT statement determines the order in which they appear in the result.

## 7. Filtering Records Using WHERE

When working with large datasets, retrieving every record is not always useful.

Often, we need records that meet particular conditions.

The WHERE clause allows us to filter records based on specified criteria.

For example, the sales team may want to find a customer using their email address.

```sql
SELECT *
FROM Customers
WHERE Email = 'faith.akinyi@email.com';
```

The database evaluates the condition for each record and returns only the records that satisfy it.

### Understanding comparison operators

SQL provides comparison operators that allow us to compare values when filtering records.

| Operator | Meaning | Example |
|---|---|---|
| `=` | Equal to | Price = 500 |
| `!=` | Not equal to | Status != 'Pending' |
| `<>` | Not equal to | Status <> 'Pending' |
| `>` | Greater than | Price > 500 |
| `<` | Less than | Price < 500 |
| `>=` | Greater than or equal to | Stock >= 20 |
| `<=` | Less than or equal to | Stock <= 20 |

### Filtering using equality

Suppose the inventory manager wants to retrieve all products belonging to the Electronics category.

```sql
SELECT *
FROM Products
WHERE Category = 'Electronics';
```

The query returns products whose Category value matches Electronics.

### Filtering using greater than

Management wants to identify products with a price greater than 500.

```sql
SELECT *
FROM Products
WHERE Price > 500;
```

This is useful when identifying high-value products or products that fall within a particular pricing range.

### Filtering using less than

The inventory manager wants to identify products with fewer than 20 units remaining.

```sql
SELECT *
FROM Products
WHERE Stock < 20;
```

This can help the business identify products that may require restocking.

### Filtering using not equal to

Suppose the operations team wants to retrieve all orders that have not been completed.

```sql
SELECT *
FROM Orders
WHERE Status != 'Completed';
```

This returns orders whose status is different from Completed.

## 8. Combining Conditions Using AND

Sometimes a business requirement involves more than one condition.

The AND operator allows us to combine conditions. A record is returned only when all specified conditions are true.

For example, the inventory manager wants to identify electronics products that cost more than 500.

```sql
SELECT *
FROM Products
WHERE Category = 'Electronics'
AND Price > 500;
```

Both conditions must be satisfied.

A product must belong to the Electronics category and have a price greater than 500 to appear in the result.

### When is AND useful?

AND is useful when a business needs to narrow down its search using multiple requirements.

Examples include:

- Customers from a particular location who registered within a specified period.
- Products belonging to a particular category with low stock.
- Orders that are completed and were placed by a particular customer.

## 9. Combining Conditions Using OR

The OR operator allows us to retrieve records when at least one of the specified conditions is true.

For example, management wants to identify products that belong to either the Electronics or Furniture categories.

```sql
SELECT *
FROM Products
WHERE Category = 'Electronics'
OR Category = 'Furniture';
```

A product will be returned if it belongs to either category.

### AND versus OR

The difference is important:

- AND requires all conditions to be true.
- OR requires at least one condition to be true.

Consider the following business requirements:

| Requirement | Operator |
|---|---|
| Electronics products costing more than 500 | AND |
| Electronics or Furniture products | OR |
| Orders that are Completed and belong to customer 2 | AND |
| Orders that are Pending or Cancelled | OR |

## 10. Combining AND and OR Using Parentheses

SQL allows us to combine multiple AND and OR conditions in a single query.

However, when combining these operators, we need to understand how SQL evaluates the conditions.

For example, suppose management wants:

- Electronics products costing more than 500, or
- Any product with fewer than 20 units in stock.

We can write:

```sql
SELECT *
FROM Products
WHERE (Category = 'Electronics' AND Price > 500)
OR Stock < 20;
```

The parentheses group the first two conditions together.

SQL evaluates the expression inside the parentheses before applying the OR condition.

This ensures that the query reflects the intended business requirement.

### Why do parentheses matter?

Without parentheses, SQL follows its operator precedence rules. AND is evaluated before OR.

When conditions become more complex, parentheses make the intended logic explicit and reduce the risk of retrieving incorrect records.

## 11. Sorting Records Using ORDER BY

Retrieving records is often not enough. Businesses may also want to arrange the results in a meaningful order.

For example:

- The inventory manager may want to see products with the lowest stock first.
- Management may want to identify the most expensive products.
- The sales team may want to review orders from the newest to the oldest.

SQL uses the ORDER BY clause to sort query results.

The general syntax is:

```sql
SELECT column_name
FROM table_name
ORDER BY column_name;
```

### Ascending order (ASC)

Ascending order arranges values from smallest to largest.

For text, it generally sorts alphabetically.

```sql
SELECT *
FROM Products
ORDER BY Price ASC;
```

This retrieves products starting with the lowest price.

ASC is the default sorting direction, so it can be omitted.

### Descending order (DESC)

Descending order arranges values from largest to smallest.

```sql
SELECT *
FROM Products
ORDER BY Price DESC;
```

This retrieves products starting with the highest price.

### Sorting using multiple columns

We can sort records using more than one column.

For example, the business may want to organise products by category and then by price within each category.

```sql
SELECT *
FROM Products
ORDER BY Category ASC, Price DESC;
```

The database first sorts products alphabetically by category. Within each category, products are arranged from the most expensive to the least expensive.

This is useful when preparing organised reports that require more than one sorting criterion.

## 12. Limiting Query Results Using LIMIT

When working with large datasets, we may only need a specific number of records.

The LIMIT clause restricts the number of rows returned by a query.

For example, management wants to identify the two most expensive products.

```sql
SELECT *
FROM Products
ORDER BY Price DESC
LIMIT 2;
```

The query first sorts the products by price in descending order and then returns only the first two records.

### Understanding the order of operations

The sorting happens before the limit is applied.

This is important because we want the two most expensive products, not simply the first two records stored in the table.

### Practical applications of LIMIT

LIMIT is useful when:

- Identifying the top five most expensive products.
- Retrieving the ten latest orders.
- Reviewing a small sample of records.
- Building reports that display a limited number of results.

## 13. Retrieving Unique Values Using DISTINCT

A database column may contain repeated values.

For example, the Products table may contain several products belonging to the Electronics category.

If management wants to know which categories exist in the store, retrieving every product category would produce repeated values.

The DISTINCT keyword removes duplicate rows from the query result.

```sql
SELECT DISTINCT Category
FROM Products;
```

This returns each product category once.

### DISTINCT with multiple columns

DISTINCT can also be applied to multiple columns.

```sql
SELECT DISTINCT Category, Price
FROM Products;
```

In this case, SQL returns unique combinations of Category and Price.

It does not independently remove duplicates from each column.

### When is DISTINCT useful?

DISTINCT is useful when:

- Identifying unique product categories.
- Finding the different order statuses.
- Identifying unique customers who appear in a dataset.
- Exploring the different values contained in a column.

## 14. Combining SQL Clauses

SQL clauses can be combined to answer more specific business questions.

Consider the following requirement:

The inventory manager wants to retrieve the three most expensive electronics products.

We need to:

1. Retrieve information from the Products table.
2. Filter records to include Electronics products only.
3. Sort the products by price from highest to lowest.
4. Return only three records.

```sql
SELECT *
FROM Products
WHERE Category = 'Electronics'
ORDER BY Price DESC
LIMIT 3;
```

This query combines SELECT, FROM, WHERE, ORDER BY, and LIMIT.

### Understanding the logical order of query processing

Although SQL is written starting with SELECT, the database logically processes a basic query in a different order.

A simplified logical order is:

1. FROM – identifies the source table.
2. WHERE – filters individual records.
3. SELECT – determines the columns and expressions returned.
4. DISTINCT – removes duplicate result rows, if specified.
5. ORDER BY – sorts the results.
6. LIMIT – restricts the number of returned rows.

Understanding this order helps explain why certain SQL clauses behave the way they do.

## 15. Common SQL Query Structure

A basic SQL query can contain several clauses.

```sql
SELECT column1, column2
FROM table_name
WHERE condition
ORDER BY column1 DESC
LIMIT 5;
```

Not every query needs all these clauses.

The requirements of the business question determine which clauses are necessary.

For example, if we only want to retrieve all customers, SELECT and FROM are sufficient.

If we want to retrieve electronics products costing more than 500, we also need WHERE.

If we want to display the most expensive products first, we add ORDER BY.

If we only want the top five results, we add LIMIT.

## 16. Knowledge Check

Answer the following questions to assess your understanding.

1. What is the purpose of the SELECT statement?
2. What is the difference between SELECT * and selecting specific columns?
3. What role does the WHERE clause play in a query?
4. What is the difference between AND and OR?
5. Why might parentheses be necessary when combining AND and OR?
6. What is the difference between ascending and descending sorting?
7. Why should ORDER BY be used before LIMIT when identifying top records?
8. What problem does DISTINCT solve?
9. What happens if a query uses WHERE without a condition that matches any records?
10. Explain the difference between filtering records and sorting records.

## 17. Practical Exercise

The retail management team has requested several reports from the database.

Using the `retailstore1` database, write SQL queries to answer the following questions.

### Customer information

1. Retrieve all records from the Customers table.
2. Retrieve only the first name, last name, and email address of customers.
3. Find the customer whose email address is `brian.otieno@email.com`.

### Product information

4. Retrieve all products belonging to the Electronics category.
5. Find products costing more than 200.
6. Identify products with fewer than 20 units in stock.
7. Retrieve products that belong to the Electronics category and cost more than 500.
8. Retrieve products belonging to either the Furniture or Kitchen categories.
9. Retrieve products that cost more than 100 or have fewer than 15 units in stock.

### Sorting and limiting

10. Arrange products from the cheapest to the most expensive.
11. Identify the three most expensive products.
12. Identify the five products with the lowest stock levels.
13. Retrieve the three most recent orders.

### Unique values

14. Identify all the unique product categories.
15. Identify all the unique order statuses.

### Challenge question

16. The inventory manager wants a list of the two most expensive products in the Electronics category, but only if their stock is greater than 10.

Write one SQL query that satisfies all these requirements.

## 18. Lesson Summary

In this lesson, we explored how SQL can be used to retrieve specific information from a relational database.

We learned that SELECT retrieves data, WHERE filters records, AND and OR combine conditions, ORDER BY sorts results, LIMIT controls the number of returned records, and DISTINCT removes duplicate results.

These concepts form the foundation of SQL querying and are essential when working with real-world business datasets.

The key takeaway is that a good SQL query begins with a clear question. Before writing the query, understand what information is required, where it is stored, and what conditions the results must satisfy.