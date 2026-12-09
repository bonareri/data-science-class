# SQL Performance Optimization

## 1. Introduction to SQL Performance Optimization

SQL performance optimization is the process of improving the efficiency of database queries and operations so that they execute faster and use fewer system resources.

As databases grow, they may contain thousands, millions, or even billions of records. Queries that initially execute quickly may become slower as the amount of data increases.

Performance optimization helps ensure that databases can retrieve, insert, update, and delete data efficiently.

### Example

Suppose an online retail store has a `Customers` table containing 2 million customer records.

A query that retrieves a customer's information might take longer if the database has to examine every record to find the requested customer.

```sql
SELECT *
FROM Customers
WHERE CustomerID = 1050;
```

Performance optimization involves identifying ways to execute such queries more efficiently.

## 2. Why Is Performance Optimization Important?

Performance optimization is important because it helps:

- **Reduce query execution time:** Queries return results faster.
- **Improve user experience:** Applications respond more quickly to user requests.
- **Reduce resource consumption:** Efficient queries use less CPU, memory, and disk activity.
- **Support larger datasets:** Databases can handle increasing amounts of information.
- **Improve concurrency:** Multiple users can access the database more efficiently.
- **Reduce operational costs:** Efficient database operations can reduce infrastructure requirements.

## 3. Understanding Query Performance

Before optimizing a query, it is important to understand what happens when the database executes it.

When a query is submitted, the database generally:

1. Parses and validates the SQL statement.
2. Determines possible ways to retrieve the required data.
3. Chooses an execution plan.
4. Executes the plan.
5. Returns the results.

The database optimizer evaluates different execution strategies and selects one based on factors such as available indexes, table statistics, and estimated costs.

A poorly written query or an inefficient execution plan can result in unnecessary data scanning, sorting, and processing.

## 4. Techniques for SQL Performance Optimization

There are several techniques that can help improve query performance.

### 4.1 Using Indexes

An **index** is a database structure that helps the database locate records more efficiently without scanning every row in a table.

Indexes work similarly to the index at the back of a textbook. Instead of reading every page to find a topic, you use the index to locate the relevant page.

Consider the following query:

```sql
SELECT *
FROM Customers
WHERE LastName = 'Kamau';
```

If the `Customers` table contains millions of records and there is no suitable index on `LastName`, the database may need to examine many or all of the rows to find matching records.

We can create an index on the `LastName` column:

```sql
CREATE INDEX idx_customer_lastname
ON Customers(LastName);
```

Now the database can use the index to locate customers with the specified last name more efficiently.

To view indexes on a table:

```sql
SHOW INDEX FROM Customers;
```

To remove an index:

```sql
DROP INDEX idx_customer_lastname
ON Customers;
```

**Important considerations when using indexes:**

- Index columns that are frequently used in `WHERE` conditions.
- Consider columns frequently used in joins.
- Index columns used in sorting and grouping when appropriate.
- Avoid creating unnecessary indexes because they consume storage space.
- Indexes can slow down `INSERT`, `UPDATE`, and `DELETE` operations because the database must maintain the indexes as data changes.
- Indexes are not equally useful for every query or every column.

### 4.2 Avoiding SELECT *

The `SELECT *` statement retrieves all columns from a table, even when we only need a few of them.

Consider:

```sql
SELECT *
FROM Customers;
```

If the table contains 20 columns but we only need the customer's name and email, retrieving all columns is unnecessary.

A better approach is:

```sql
SELECT FirstName, LastName, Email
FROM Customers;
```

**Why is this better?**

- Reduces the amount of data transferred.
- Avoids retrieving unnecessary columns.
- Makes queries easier to understand.
- Can reduce memory and processing requirements, especially when tables contain large columns.

### 4.3 Using WHERE to Filter Records

The `WHERE` clause restricts the records returned by a query.

Instead of retrieving all customers:

```sql
SELECT *
FROM Customers;
```

We can retrieve only customers from Nairobi:

```sql
SELECT CustomerID, FirstName, LastName
FROM Customers
WHERE City = 'Nairobi';
```

Filtering data reduces the number of records returned to the application.

For large tables, an appropriate index on the filtering column may also help the database locate matching records more efficiently.

### 4.4 Avoiding Unnecessary Functions on Indexed Columns

Applying functions to columns in filtering conditions can prevent the database from using an ordinary index efficiently.

Consider:

```sql
SELECT *
FROM Orders
WHERE YEAR(OrderDate) = 2026;
```

If there is an ordinary index on `OrderDate`, applying `YEAR()` to every value may prevent the database from using that index for an efficient range lookup.

A better approach is to use a date range:

```sql
SELECT *
FROM Orders
WHERE OrderDate >= '2026-01-01'
AND OrderDate < '2027-01-01';
```

This allows the database to use an index on `OrderDate` more effectively, where the optimizer determines that doing so is beneficial.

### 4.5 Optimizing JOIN Operations

JOIN operations combine records from multiple tables.

When working with large datasets, inefficient joins can significantly affect query performance.

Consider:

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    o.OrderID
FROM Customers c
JOIN Orders o
ON c.CustomerID = o.CustomerID;
```

To improve join performance:

- Ensure that join columns have appropriate indexes.
- Use matching data types for related columns.
- Avoid joining tables unnecessarily.
- Retrieve only the columns required.
- Filter records early when it reduces the amount of data being processed.

For example, we can retrieve only orders placed in 2026:

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    o.OrderID,
    o.OrderDate
FROM Customers c
JOIN Orders o
ON c.CustomerID = o.CustomerID
WHERE o.OrderDate >= '2026-01-01'
AND o.OrderDate < '2027-01-01';
```

In MySQL, the optimizer determines the join order and execution strategy. Writing a query with filters does not guarantee that a particular table will be processed first, but it gives the optimizer useful conditions to work with.

### 4.6 Using LIMIT to Restrict Results

The `LIMIT` clause restricts the number of records returned by a query.

For example:

```sql
SELECT *
FROM Products
LIMIT 10;
```

This returns only the first 10 records.

We can also retrieve the 10 most expensive products:

```sql
SELECT
    ProductName,
    Price
FROM Products
ORDER BY Price DESC
LIMIT 10;
```

Using `LIMIT` is useful when:

- Displaying a small number of records in an application.
- Previewing large datasets.
- Retrieving top-performing products or customers.
- Implementing pagination.

**Note:** `LIMIT` reduces the number of rows returned, but it does not always reduce the work required to find those rows. For example, sorting a large table before applying `LIMIT` can still be expensive.

### 4.7 Avoiding Unnecessary DISTINCT

The `DISTINCT` keyword removes duplicate records from query results.

However, removing duplicates may require additional processing, such as sorting or creating a temporary result.

Consider:

```sql
SELECT DISTINCT City
FROM Customers;
```

Use `DISTINCT` when you genuinely need unique values.

Avoid adding it unnecessarily:

```sql
SELECT DISTINCT CustomerID, FirstName, LastName
FROM Customers;
```

If `CustomerID` is a primary key, every row is already unique. Therefore, `DISTINCT` is unnecessary in this query.

### 4.8 Using EXISTS Instead of IN Where Appropriate

Both `IN` and `EXISTS` can be used to check whether matching records exist in another query.

For example, retrieve customers who have placed orders.

Using `IN`:

```sql
SELECT
    CustomerID,
    FirstName,
    LastName
FROM Customers
WHERE CustomerID IN (
    SELECT CustomerID
    FROM Orders
);
```

Using `EXISTS`:

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName
FROM Customers c
WHERE EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.CustomerID = c.CustomerID
);
```

`EXISTS` checks whether the subquery returns at least one matching record.

**Which one is faster?**

There is no universal answer. Modern database optimizers can often transform both queries into similar execution plans.

Performance depends on the data, indexes, query structure, and database optimizer. Use `EXPLAIN` to compare their execution plans rather than assuming one is always faster.

### 4.9 Avoiding Unnecessary Subqueries

Subqueries can make SQL statements more complex and may introduce additional processing.

Consider retrieving customers who have placed orders.

```sql
SELECT *
FROM Customers
WHERE CustomerID IN (
    SELECT CustomerID
    FROM Orders
);
```

An alternative is to use a JOIN:

```sql
SELECT DISTINCT
    c.CustomerID,
    c.FirstName,
    c.LastName
FROM Customers c
JOIN Orders o
ON c.CustomerID = o.CustomerID;
```

Both approaches can produce the required result.

However, a JOIN is not automatically faster than a subquery. The best approach depends on the query, data distribution, indexes, and execution plan.

Use the approach that is clear and appropriate, then measure its performance.

### 4.10 Choosing Appropriate Data Types

Choosing appropriate data types helps reduce storage requirements and can improve database efficiency.

For example, consider a `Products` table:

```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY,
    ProductName VARCHAR(100),
    Price DECIMAL(10, 2),
    Quantity INT
);
```

Here:

- `INT` is suitable for whole-number identifiers and quantities.
- `VARCHAR(100)` is suitable for variable-length product names.
- `DECIMAL(10, 2)` is suitable for monetary values requiring two decimal places.

Avoid using unnecessarily large data types when smaller appropriate types are sufficient.

Also ensure that related columns used in joins have compatible data types.

## 5. Understanding EXPLAIN in MySQL

The `EXPLAIN` statement helps us understand how MySQL plans to execute a query.

It provides information about the execution plan, including:

- Which tables are accessed.
- Which indexes may be used.
- How records are accessed.
- The estimated number of rows examined.
- How tables are joined.

This helps identify queries that may be inefficient.

### Example

Consider:

```sql
EXPLAIN
SELECT *
FROM Customers
WHERE CustomerID = 1050;
```

MySQL returns information about how it plans to execute the query.

Some important columns in the output include:

| Column | Description |
|---|---|
| `type` | Describes how MySQL accesses the table. |
| `possible_keys` | Indexes MySQL considers possible for the query. |
| `key` | The index MySQL actually chooses, if any. |
| `rows` | Estimated number of rows MySQL expects to examine. |
| `Extra` | Additional information about the execution plan. |

### Understanding the type Column

The `type` column describes the table access method.

Some common values include:

| Type | Description |
|---|---|
| `system` | A special case of a table with one row. |
| `const` | MySQL can retrieve at most one matching row using a primary key or unique index with constant values. |
| `eq_ref` | MySQL retrieves one matching row for each combination of rows from preceding tables, using a primary key or unique index. |
| `ref` | MySQL retrieves matching rows using a non-unique index or a non-unique prefix of an index. |
| `range` | MySQL retrieves rows within an index range. |
| `index` | MySQL scans the entire index. |
| `ALL` | MySQL performs a full table scan. |

Generally, `const`, `eq_ref`, and `ref` indicate efficient access patterns, while `ALL` may indicate that many rows need to be examined.

However, a full table scan is not always bad. It may be the most efficient approach when a table is small or a large proportion of its records must be retrieved.

### Example: Comparing Queries Using EXPLAIN

First, examine the query:

```sql
EXPLAIN
SELECT *
FROM Customers
WHERE LastName = 'Kamau';
```

Create an index:

```sql
CREATE INDEX idx_customer_lastname
ON Customers(LastName);
```

Run the execution plan again:

```sql
EXPLAIN
SELECT *
FROM Customers
WHERE LastName = 'Kamau';
```

Compare the `key`, `type`, and `rows` columns.

If MySQL chooses the index, the execution plan may show a more efficient access method.

The optimizer may still choose a table scan if it estimates that scanning the table is cheaper. This is why execution plans should be interpreted rather than judged using one column alone.

## 6. Measuring Query Execution Time

Optimization involves measuring query performance before and after making changes.

In MySQL, you can use:

```sql
SET profiling = 1;
```

Then execute a query:

```sql
SELECT *
FROM Customers
WHERE City = 'Nairobi';
```

You can inspect available query profiles using:

```sql
SHOW PROFILES;
```

**Note:** Query profiling through `SHOW PROFILES` is deprecated in modern MySQL 8.0 releases and may not be available in every installation. For practical performance testing, use `EXPLAIN ANALYZE` where supported.

### Using EXPLAIN ANALYZE

`EXPLAIN ANALYZE` executes a query and reports its actual execution plan, including timing and actual row counts.

Example:

```sql
EXPLAIN ANALYZE
SELECT *
FROM Customers
WHERE City = 'Nairobi';
```

Unlike ordinary `EXPLAIN`, which provides estimated execution information, `EXPLAIN ANALYZE` provides actual execution measurements.

**Important:** Because it executes the query, use it carefully with statements that modify data. For teaching and performance testing, start with SELECT queries.

## 7. Best Practices for SQL Performance Optimization

The following practices can help improve database performance:

1. Create indexes on columns frequently used in filtering and joining.
2. Avoid retrieving unnecessary columns using `SELECT *`.
3. Filter records using appropriate `WHERE` conditions.
4. Use appropriate data types when designing tables.
5. Avoid unnecessary sorting and duplicate removal.
6. Write efficient JOIN operations.
7. Avoid applying functions unnecessarily to indexed columns in filtering conditions.
8. Use `LIMIT` when only a subset of records is required.
9. Use `EXPLAIN` and `EXPLAIN ANALYZE` to investigate query execution.
10. Monitor query performance as the database grows.
11. Avoid creating too many indexes because they increase storage and write overhead.
12. Test optimization changes using realistic datasets.

## 8. Practice Exercises

Use the `retailstore` database to complete the following exercises.

**Exercise 1: Indexing**

1. Create an index on the `LastName` column in the `Customers` table.
2. Display all indexes on the `Customers` table.
3. Write a query to retrieve customers with the last name `'Kamau'`.
4. Use `EXPLAIN` to inspect the query execution plan.
5. Drop the index you created.

**Exercise 2: Avoiding SELECT \***

Write a query that retrieves only the following columns from the `Customers` table:

- CustomerID
- FirstName
- LastName
- Email

**Exercise 3: Filtering Records**

Write a query that retrieves products whose prices are greater than KSh 5,000.

Retrieve only the `ProductID`, `ProductName`, and `Price` columns.

**Exercise 4: Optimizing Date Queries**

Write a query that retrieves orders placed during the year 2026.

Use a date range instead of applying the `YEAR()` function to the `OrderDate` column.

**Exercise 5: Understanding Execution Plans**

1. Use `EXPLAIN` to inspect a query that retrieves customers based on their city.
2. Identify the access type.
3. Check whether an index is being used.
4. Explain what the estimated number of rows tells you.

**Exercise 6: Query Optimization**

Consider the following query:

```sql
SELECT DISTINCT *
FROM Customers
WHERE YEAR(RegistrationDate) = 2026;
```

Rewrite the query to improve its efficiency by:

- Retrieving only the necessary columns.
- Removing unnecessary `DISTINCT`.
- Using a date range instead of applying `YEAR()` to the column.

**Exercise 7: Query Comparison**

Write two queries to retrieve customers who have placed orders:

- One using `IN` with a subquery.
- Another using `EXISTS`.

Use `EXPLAIN ANALYZE` to compare their execution plans and actual execution times, where supported.

Explain whether one approach performs better in your test.

## 9. Key Takeaways

SQL performance optimization focuses on making database operations efficient as the amount of data increases.

Some of the most important techniques include:

- Using indexes appropriately.
- Retrieving only the required columns.
- Filtering records efficiently.
- Optimizing JOIN operations.
- Choosing appropriate data types.
- Understanding execution plans using `EXPLAIN`.
- Measuring query performance using `EXPLAIN ANALYZE`.

**Remember:** A query that returns the correct result is not necessarily an efficient query. Good SQL development involves writing queries that are both correct and efficient.