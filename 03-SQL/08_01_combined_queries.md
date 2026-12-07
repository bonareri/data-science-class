# Combined Queries Using Set Operations in SQL

## 1. Introduction to Set Operations

In SQL, set operations are used to combine the results returned by two or more `SELECT` statements into a single result set.

Unlike JOINs, which combine columns from related tables, set operations combine rows returned by separate queries.

For example, a retail business may want to:

- Retrieve customers who have placed orders and customers who have registered but never placed orders.
- Combine products from different categories into one list.
- Identify records that appear in both query results.
- Identify records that appear in one query result but not another.

SQL provides four main set operations:

1. `UNION`
2. `UNION ALL`
3. `INTERSECT`
4. `EXCEPT`

## 2. Rules for Using Set Operations

Before combining SELECT statements, certain conditions must be met.

### Rule 1: The SELECT statements must return the same number of columns

For example, this is valid:

```sql
SELECT CustomerID, FirstName
FROM Customers

UNION

SELECT CustomerID, FirstName
FROM Customers;
```

Both SELECT statements return two columns.

However, this is invalid:

```sql
SELECT CustomerID, FirstName
FROM Customers

UNION

SELECT ProductID, ProductName, Price
FROM Products;
```

The first query returns two columns, while the second returns three.

### Rule 2: Corresponding columns must have compatible data types

The columns being combined should contain compatible types of data.

For example, combining an integer column with another integer column is valid. Combining a date column with an unrelated text column may produce an error or unexpected results.

### Rule 3: Column positions determine how results are combined

SQL combines columns according to their positions, not their names.

For example:

```sql
SELECT CustomerID, FirstName
FROM Customers

UNION

SELECT ProductID, ProductName
FROM Products;
```

The first column from each query is combined, and the second column from each query is combined.

The column names in the final result are normally taken from the first SELECT statement.

### Rule 4: ORDER BY is generally applied to the final combined result

When sorting the complete result, place `ORDER BY` at the end of the set operation.

```sql
SELECT CustomerID, FirstName
FROM Customers

UNION

SELECT CustomerID, FirstName
FROM Customers

ORDER BY FirstName;
```

## 3. UNION

`UNION` combines the results of two or more SELECT statements and removes duplicate rows.

### Syntax

```sql
SELECT column1, column2
FROM Table1

UNION

SELECT column1, column2
FROM Table2;
```

### Example 1: Combining Customers Who Have Placed Orders and Those Who Have Never Placed Orders

Suppose a retail business wants to generate a complete list of its registered customers, including:
- Customers who have placed at least one order.
- Customers who have registered but have never placed an order.

The business wants to combine these two groups into one result without displaying duplicate customer records.

```sql
SELECT CustomerID, FirstName, LastName
FROM Customers
WHERE CustomerID IN (
    SELECT CustomerID
    FROM Orders
)

UNION

SELECT CustomerID, FirstName, LastName
FROM Customers
WHERE CustomerID NOT IN (
    SELECT CustomerID
    FROM Orders
);
```

The query combines both result sets and removes duplicate rows.

**Important:** This example uses the same table twice to demonstrate the operation. In a real application, the SELECT statements would commonly retrieve records from different tables or use different conditions.

### Example 2: Combining Products from Different Categories

Suppose a business wants to retrieve products belonging to either the Electronics or Furniture categories.

```sql
SELECT ProductID, ProductName, Category
FROM Products
WHERE Category = 'Electronics'

UNION

SELECT ProductID, ProductName, Category
FROM Products
WHERE Category = 'Furniture';
```

The result contains products from both categories.

If the same complete row appears in both query results, UNION includes it only once.

### When to use UNION

Use UNION when you want to combine records from multiple queries but do not want duplicate rows in the final result.

## 4. UNION ALL

`UNION ALL` combines the results of multiple SELECT statements without removing duplicate rows.

### Syntax

```sql
SELECT column1, column2
FROM Table1

UNION ALL

SELECT column1, column2
FROM Table2;
```

### Example 1: Combining Product Lists

```sql
SELECT ProductID, ProductName, Category
FROM Products
WHERE Category = 'Electronics'

UNION ALL

SELECT ProductID, ProductName, Category
FROM Products
WHERE Category = 'Furniture';
```

The query returns all records from both SELECT statements, including duplicates if any exist.

### Example 2: Combining Customer Records

```sql
SELECT FirstName, LastName
FROM Customers
WHERE CustomerID <= 5

UNION ALL

SELECT FirstName, LastName
FROM Customers
WHERE CustomerID <= 10;
```

Customers whose IDs are between 1 and 5 appear in both query results. Therefore, they appear twice in the final result.

### When to use UNION ALL

Use UNION ALL when:

- You want to retain all records from each query.
- Duplicate records are meaningful and should not be removed.
- You want to avoid the additional work required to eliminate duplicates.

## 5. Difference Between UNION and UNION ALL

| UNION | UNION ALL |
|---|---|
| Combines results from multiple SELECT statements. | Combines results from multiple SELECT statements. |
| Removes duplicate rows. | Retains duplicate rows. |
| Performs duplicate elimination. | Does not perform duplicate elimination. |
| Can require more processing. | Is generally faster for large result sets. |

### Example comparison

```sql
SELECT FirstName, LastName
FROM Customers
WHERE CustomerID <= 5

UNION

SELECT FirstName, LastName
FROM Customers
WHERE CustomerID <= 10;
```

This returns each matching customer name once.

Compare that with:

```sql
SELECT FirstName, LastName
FROM Customers
WHERE CustomerID <= 5

UNION ALL

SELECT FirstName, LastName
FROM Customers
WHERE CustomerID <= 10;
```

This retains repeated rows from the two SELECT statements.

## 6. INTERSECT

`INTERSECT` returns only the rows that appear in the results of both SELECT statements.

In other words, it identifies the records common to the two result sets.

### Syntax

```sql
SELECT column1, column2
FROM Table1

INTERSECT

SELECT column1, column2
FROM Table2;
```

### Example 1: Identifying Products in Two Categories

Suppose a business maintains two product lists and wants to identify records appearing in both lists.

```sql
SELECT ProductID, ProductName
FROM Products
WHERE Stock > 10

INTERSECT

SELECT ProductID, ProductName
FROM Products
WHERE Price > 5000;
```

The result contains products that satisfy both conditions:

- Stock is greater than 10.
- Price is greater than KSh 5,000.

This example uses the same table to demonstrate the logic of INTERSECT. The same principle applies when comparing results from separate tables.

### Example 2: Identifying Customers with Multiple Conditions

```sql
SELECT CustomerID, FirstName, LastName
FROM Customers
WHERE CustomerID <= 10

INTERSECT

SELECT CustomerID, FirstName, LastName
FROM Customers
WHERE CustomerID >= 5;
```

The result contains customers whose IDs fall within both conditions.

### When to use INTERSECT

Use INTERSECT when you want to identify records that are common to two or more query results.

**MySQL compatibility note:** MySQL 8.0.31 and later supports INTERSECT. Earlier MySQL versions do not support it directly. If students are using an older version, the same logic can be implemented using an INNER JOIN or EXISTS.

## 7. EXCEPT

`EXCEPT` returns rows that appear in the first SELECT statement but do not appear in the second SELECT statement.

It is useful when identifying records that exist in one result set but are missing from another.

### Syntax

```sql
SELECT column1, column2
FROM Table1

EXCEPT

SELECT column1, column2
FROM Table2;
```

### Example 1: Identifying Customers Who Have Not Placed Orders

Suppose the business wants to identify customers who have registered but have never placed an order.

```sql
SELECT CustomerID
FROM Customers

EXCEPT

SELECT CustomerID
FROM Orders;
```

The first query retrieves all customer IDs.

The second query retrieves customer IDs that appear in the Orders table.

EXCEPT returns customer IDs that appear in Customers but not in Orders.

### Example 2: Identifying Products That Have Not Been Ordered

```sql
SELECT ProductID, ProductName
FROM Products

EXCEPT

SELECT p.ProductID, p.ProductName
FROM Products p
JOIN OrderDetails od
    ON p.ProductID = od.ProductID;
```

The result contains products that do not appear in any order details.

### When to use EXCEPT

Use EXCEPT when you want to identify records that exist in one query result but are absent from another.

**MySQL compatibility note:** MySQL 8.0.31 and later supports EXCEPT. Earlier versions require alternatives such as NOT EXISTS or LEFT JOIN with an IS NULL condition.

## 8. Comparing the Four Set Operations

Consider two query results:

**Query A**

| CustomerID |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |

**Query B**

| CustomerID |
|---:|
| 3 |
| 4 |
| 5 |
| 6 |

The set operations produce the following results:

### UNION

Returns all unique records from both query results.

| CustomerID |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
| 6 |

### UNION ALL

Returns all records from both queries, retaining duplicates.

| CustomerID |
|---:|
| 1 |
| 2 |
| 3 |
| 4 |
| 3 |
| 4 |
| 5 |
| 6 |

### INTERSECT

Returns records appearing in both query results.

| CustomerID |
|---:|
| 3 |
| 4 |

### EXCEPT

Returns records appearing in Query A but not Query B.

| CustomerID |
|---:|
| 1 |
| 2 |

## 9. Combining More Than Two SELECT Statements

Set operations can combine more than two SELECT statements.

For example:

```sql
SELECT ProductID, ProductName
FROM Products
WHERE Category = 'Electronics'

UNION

SELECT ProductID, ProductName
FROM Products
WHERE Category = 'Furniture'

UNION

SELECT ProductID, ProductName
FROM Products
WHERE Category = 'Clothing';
```

This query combines product records from three categories into one result.

The same principle applies to UNION ALL, INTERSECT and EXCEPT, subject to the database's supported syntax.

## 10. Common Mistakes When Using Set Operations

### 1. Returning different numbers of columns

Every SELECT statement must return the same number of columns.

### 2. Using incompatible data types

Corresponding columns should have compatible data types.

### 3. Assuming column names must be identical

Column names do not have to match. SQL combines columns based on their positions.

### 4. Confusing UNION with JOIN

UNION combines rows from separate query results.

JOIN combines columns from related tables by matching records.

### 5. Assuming UNION ALL removes duplicates

UNION ALL retains duplicate rows.

### 6. Applying ORDER BY incorrectly

To sort the combined result, place ORDER BY at the end of the complete set operation.

### 7. Using INTERSECT and EXCEPT on unsupported MySQL versions

Check the MySQL version before using these operators. For MySQL versions before 8.0.31, use alternative query approaches.

## 11. Practical Exercises

Use the `retailstore1` database to complete the following tasks.

### Task 1: Combining Product Categories

Retrieve all products belonging to the Electronics and Furniture categories using UNION.

Display:

- ProductID
- ProductName
- Category

### Task 2: Combining Product Records

Retrieve products with stock below 20 and products with prices above KSh 10,000 using UNION ALL.

Display:

- ProductID
- ProductName
- Price
- Stock

Observe whether any products appear more than once.

### Task 3: Identifying Common Products

Use INTERSECT to identify products that have stock greater than 10 and prices above KSh 5,000.

Display:

- ProductID
- ProductName

### Task 4: Identifying Customers Without Orders

Use EXCEPT to retrieve customer IDs belonging to customers who have never placed an order.

Display:

- CustomerID

### Task 5: Identifying Products Without Sales

Use EXCEPT to identify products that have never appeared in the OrderDetails table.

Display:

- ProductID
- ProductName

### Task 6: Combining Three Categories

Use UNION to combine products from three different categories into one result.

Display:

- ProductID
- ProductName
- Category

### Task 7: Comparing UNION and UNION ALL

Write two queries that retrieve overlapping customer records.

Run the first query using UNION and the second using UNION ALL.

Explain the difference in the number of rows returned.

## 12. Lesson Summary

Set operations allow us to combine the results of multiple SELECT statements into a single result set.

The four main set operations serve different purposes:

- **UNION:** Combines results and removes duplicate rows.
- **UNION ALL:** Combines results and retains duplicate rows.
- **INTERSECT:** Returns rows common to both result sets.
- **EXCEPT:** Returns rows in the first result set that are absent from the second.

The key distinction is that set operations combine query results vertically, while JOINs combine related tables horizontally.

Understanding these operations helps analysts compare datasets, consolidate records, identify common information and find missing records.