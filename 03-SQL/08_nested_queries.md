# Nested Queries (Subqueries) in SQL

## 1. Introduction to Nested Queries

A nested query, also known as a subquery, is a SQL query written inside another SQL query.

The inner query is called the **subquery**, while the outer query is called the **main query**.

The subquery retrieves information that the main query uses to complete a larger operation.

Nested queries are useful when a business question requires information to be retrieved or calculated before the final result can be determined.

For example, a retail business may want to identify products whose prices are higher than the average price of all products.

To answer this question, SQL first needs to calculate the average product price. The main query can then compare individual product prices against that average.

This can be achieved using a nested query.

## 2. General Structure of a Nested Query

A nested query follows this general structure:

```sql
SELECT column1, column2
FROM TableName
WHERE column_name operator (
    SELECT column_name
    FROM AnotherTable
    WHERE condition
);
```

The inner query is enclosed in parentheses.

For example:

```sql
SELECT ProductName, Price
FROM Products
WHERE Price > (
    SELECT AVG(Price)
    FROM Products
);
```

### Understanding how the query works

The query has two parts:

**Inner query:**

```sql
SELECT AVG(Price)
FROM Products;
```

This calculates the average price of all products.

**Outer query:**

```sql
SELECT ProductName, Price
FROM Products
WHERE Price > average_price;
```

The outer query uses the result of the inner query to identify products whose prices are above the average.

The database evaluates the subquery and uses its result when processing the main query.

## 3. Types of Nested Queries

Nested queries can be classified according to the type of result they return and how they interact with the outer query.

The main types include:

1. Single-row subqueries.
2. Multiple-row subqueries.
3. Multiple-column subqueries.
4. Correlated subqueries.

## 4. Single-Row Subqueries

A single-row subquery returns one row of data.

It is commonly used with comparison operators such as:

- `=`
- `>`
- `<`
- `>=`
- `<=`
- `<>`

### Example 1: Finding Products Above the Average Price

**Business problem:**

The business wants to identify products whose prices are higher than the average price of all products.

```sql
SELECT
    ProductID,
    ProductName,
    Price
FROM Products
WHERE Price > (
    SELECT AVG(Price)
    FROM Products
);
```

**Explanation:**

1. The inner query calculates the average price of all products.
2. The outer query retrieves products from the Products table.
3. The WHERE condition compares each product's price against the calculated average.
4. Only products with prices above the average are returned.

### Example 2: Finding the Most Expensive Product

**Business problem:**

The business wants to identify the product or products with the highest price.

```sql
SELECT
    ProductID,
    ProductName,
    Price
FROM Products
WHERE Price = (
    SELECT MAX(Price)
    FROM Products
);
```

**Explanation:**

- The inner query identifies the highest price in the Products table.
- The outer query retrieves products whose prices match that value.

This approach can return more than one product if multiple products share the highest price.

### Example 3: Finding Products More Expensive Than a Specific Product

**Business problem:**

The business wants to identify products that are more expensive than the product with ProductID 5.

```sql
SELECT
    ProductName,
    Price
FROM Products
WHERE Price > (
    SELECT Price
    FROM Products
    WHERE ProductID = 5
);
```

**Explanation:**

- The inner query retrieves the price of the product whose ProductID is 5.
- The outer query identifies products with prices greater than that value.

The inner query must return only one row for this comparison to work.

## 5. Multiple-Row Subqueries

A multiple-row subquery returns more than one row.

Since the inner query can return several values, ordinary single-value comparison operators such as `=` and `>` are generally not appropriate.

Instead, SQL provides operators such as:

- `IN`
- `ANY`
- `ALL`

### 5.1 Using IN

The `IN` operator checks whether a value matches any value returned by the subquery.

**Business problem:**

The business wants to identify customers who have placed at least one order.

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

**Explanation:**

1. The inner query retrieves customer IDs from the Orders table.
2. The outer query retrieves customers whose IDs appear in the inner query result.
3. Customers without matching orders are excluded.

The IN operator is useful when checking whether a value belongs to a list of values returned by a subquery.

### 5.2 Using NOT IN

`NOT IN` retrieves records whose values do not match any value returned by the subquery.

**Business problem:**

The business wants to identify customers who have never placed an order.

```sql
SELECT
    CustomerID,
    FirstName,
    LastName
FROM Customers
WHERE CustomerID NOT IN (
    SELECT CustomerID
    FROM Orders
);
```

**Explanation:**

- The inner query retrieves customer IDs found in Orders.
- The outer query retrieves customers whose IDs are not in that list.

**Important:** `NOT IN` can produce unexpected results if the subquery returns NULL. If NULL values are possible, `NOT EXISTS` is often a safer alternative.

### 5.3 Using ANY

The `ANY` operator compares a value with the values returned by a subquery.

The condition is true if the comparison is true for at least one value returned by the subquery.

**Business problem:**

The business wants to identify products whose prices are higher than at least one product in the Furniture category.

```sql
SELECT
    ProductName,
    Price
FROM Products
WHERE Price > ANY (
    SELECT Price
    FROM Products
    WHERE Category = 'Furniture'
);
```

**Explanation:**

The query retrieves products whose prices are greater than at least one price returned by the inner query.

For a greater-than comparison, this is effectively a comparison against the lowest value in the returned set.

### 5.4 Using ALL

The `ALL` operator compares a value against every value returned by the subquery.

The condition is true only when the comparison is true for all returned values.

**Business problem:**

The business wants to identify products whose prices are higher than every product in the Furniture category.

```sql
SELECT
    ProductName,
    Price
FROM Products
WHERE Price > ALL (
    SELECT Price
    FROM Products
    WHERE Category = 'Furniture'
);
```

**Explanation:**

The query returns products whose prices are greater than the prices of all products in the Furniture category.

For a greater-than comparison, this is effectively a comparison against the highest value in the returned set.

### Difference between ANY and ALL

| ANY | ALL |
|---|---|
| Condition must be true for at least one returned value. | Condition must be true for every returned value. |
| Uses an at-least-one comparison. | Uses an every-value comparison. |
| `Price > ANY (...)` means greater than at least one price. | `Price > ALL (...)` means greater than every price. |

## 6. Multiple-Column Subqueries

A multiple-column subquery returns more than one column.

It is useful when a comparison requires matching multiple values together.

### Example: Finding Order Details Matching Specific Orders and Products

```sql
SELECT
    OrderID,
    ProductID,
    Quantity
FROM OrderDetails
WHERE (OrderID, ProductID) IN (
    SELECT OrderID, ProductID
    FROM OrderDetails
    WHERE Quantity > 5
);
```

**Explanation:**

- The inner query retrieves pairs of OrderID and ProductID where the quantity is greater than 5.
- The outer query retrieves records whose OrderID and ProductID combinations match those pairs.

The number and order of columns in the comparison must correspond to the columns returned by the subquery.

## 7. Correlated Subqueries

A correlated subquery is a subquery that references a column from the outer query.

Unlike a simple subquery, which can be evaluated independently, a correlated subquery depends on the current row being processed by the outer query.

It is useful when a comparison must be made separately for each record or group.

### Example 1: Finding Products More Expensive Than Their Category Average

**Business problem:**

The business wants to identify products whose prices are higher than the average price of products in their respective categories.

```sql
SELECT
    p1.ProductID,
    p1.ProductName,
    p1.Category,
    p1.Price
FROM Products p1
WHERE p1.Price > (
    SELECT AVG(p2.Price)
    FROM Products p2
    WHERE p2.Category = p1.Category
);
```

**Explanation:**

1. The outer query retrieves products from the Products table using the alias `p1`.
2. The inner query calculates the average price of products.
3. The condition `p2.Category = p1.Category` connects the inner query to the current product being evaluated.
4. The outer query returns products whose prices exceed their own category's average.

For example, a product in Electronics is compared against the average price of Electronics products, not the average price of all products.

This is a correlated subquery because the inner query references `p1.Category` from the outer query.

### Example 2: Finding Customers Who Have Placed Orders

A correlated subquery can also be used with EXISTS.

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

**Explanation:**

- The outer query retrieves customers.
- The inner query checks whether an order exists for the current customer.
- EXISTS returns TRUE when at least one matching record is found.
- Only customers with matching orders are returned.

## 8. Using EXISTS and NOT EXISTS

`EXISTS` and `NOT EXISTS` check whether a subquery returns at least one row.

They are commonly used with correlated subqueries.

### 8.1 EXISTS

EXISTS returns TRUE if the inner query produces at least one row.

**Business problem:**

Find customers who have placed orders.

```sql
SELECT
    CustomerID,
    FirstName,
    LastName
FROM Customers c
WHERE EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.CustomerID = c.CustomerID
);
```

### 8.2 NOT EXISTS

NOT EXISTS returns TRUE if the inner query produces no matching rows.

**Business problem:**

Find customers who have never placed orders.

```sql
SELECT
    CustomerID,
    FirstName,
    LastName
FROM Customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders o
    WHERE o.CustomerID = c.CustomerID
);
```

### Difference between IN and EXISTS

| IN | EXISTS |
|---|---|
| Checks whether a value matches a value in a subquery result. | Checks whether the subquery returns at least one row. |
| Commonly used for comparing values against a list. | Commonly used for checking whether related records exist. |
| Can be used with non-correlated subqueries. | Often used with correlated subqueries. |

Both can solve similar problems, but their logic is different.

## 9. Nested Queries with Aggregate Functions

Subqueries can be combined with aggregate functions to answer more advanced business questions.

### Example: Finding Customers Who Have Spent More Than the Average Customer Spending

**Business problem:**

The business wants to identify customers whose total spending is greater than the average total spending across customers who have placed orders.

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    SUM(od.Quantity * p.Price) AS TotalSpending
FROM Customers c
JOIN Orders o
    ON c.CustomerID = o.CustomerID
JOIN OrderDetails od
    ON o.OrderID = od.OrderID
JOIN Products p
    ON od.ProductID = p.ProductID
GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName
HAVING SUM(od.Quantity * p.Price) > (
    SELECT AVG(CustomerSpending)
    FROM (
        SELECT
            o.CustomerID,
            SUM(od.Quantity * p.Price) AS CustomerSpending
        FROM Orders o
        JOIN OrderDetails od
            ON o.OrderID = od.OrderID
        JOIN Products p
            ON od.ProductID = p.ProductID
        GROUP BY o.CustomerID
    ) AS CustomerTotals
);
```

**Explanation:**

This query uses a subquery inside another subquery.

1. The innermost query calculates the total spending for each customer.
2. The middle query treats those customer totals as a temporary result called `CustomerTotals`.
3. The outer query calculates each customer's spending.
4. HAVING compares each customer's total spending with the average spending calculated by the subquery.
5. Only customers whose spending exceeds that average are returned.

This is an example of a nested aggregate analysis.

**Note:** The example uses the current product prices stored in Products. If historical selling prices are recorded in OrderDetails, use those instead.

## 10. Subqueries in Different SQL Clauses

Subqueries are not limited to the WHERE clause. They can also be used in SELECT and FROM.

### 10.1 Subquery in the SELECT Clause

A subquery in SELECT can calculate an additional value for each row in the outer query.

**Example: Displaying Each Product Alongside the Average Product Price**

```sql
SELECT
    ProductName,
    Price,
    (
        SELECT AVG(Price)
        FROM Products
    ) AS AveragePrice
FROM Products;
```

The inner query calculates the average price once as a scalar result, which is displayed alongside each product.

### 10.2 Subquery in the FROM Clause

A subquery in the FROM clause creates a derived table.

A derived table is a temporary result that the outer query can treat like a table.

**Example: Finding Customers Whose Total Spending Exceeds KSh 50,000**

```sql
SELECT
    CustomerID,
    TotalSpending
FROM (
    SELECT
        o.CustomerID,
        SUM(od.Quantity * p.Price) AS TotalSpending
    FROM Orders o
    JOIN OrderDetails od
        ON o.OrderID = od.OrderID
    JOIN Products p
        ON od.ProductID = p.ProductID
    GROUP BY o.CustomerID
) AS CustomerTotals
WHERE TotalSpending > 50000;
```

**Explanation:**

1. The inner query calculates total spending for each customer.
2. The result is given the alias `CustomerTotals`.
3. The outer query treats this result as a temporary table.
4. The WHERE clause filters customers whose spending exceeds KSh 50,000.

In MySQL, a derived table in the FROM clause must have an alias.

## 11. Subqueries vs JOINs vs CTEs

These SQL concepts can sometimes solve similar problems, but they serve different purposes.

| Concept | Main purpose |
|---|---|
| Subquery | Uses the result of one query inside another query. |
| JOIN | Combines related records from multiple tables. |
| CTE | Creates a named temporary result set that can be referenced within a statement. |

For example, customers who have placed orders can be retrieved using a subquery:

```sql
SELECT *
FROM Customers
WHERE CustomerID IN (
    SELECT CustomerID
    FROM Orders
);
```

The same result can be retrieved using a JOIN:

```sql
SELECT DISTINCT
    c.CustomerID,
    c.FirstName,
    c.LastName
FROM Customers c
JOIN Orders o
    ON c.CustomerID = o.CustomerID;
```

A CTE can also be used:

```sql
WITH CustomersWithOrders AS (
    SELECT DISTINCT CustomerID
    FROM Orders
)
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName
FROM Customers c
JOIN CustomersWithOrders co
    ON c.CustomerID = co.CustomerID;
```

The best approach depends on the problem, readability and query performance.

## 12. Common Mistakes When Writing Nested Queries

### 1. Using a single-value operator with a multiple-row subquery

Incorrect:

```sql
SELECT ProductName, Price
FROM Products
WHERE Price > (
    SELECT Price
    FROM Products
    WHERE Category = 'Electronics'
);
```

If Electronics contains multiple products, the subquery may return several prices, causing an error.

A suitable alternative is:

```sql
SELECT ProductName, Price
FROM Products
WHERE Price > ALL (
    SELECT Price
    FROM Products
    WHERE Category = 'Electronics'
);
```

Use an operator that matches the number of values returned by the subquery.

### 2. Forgetting parentheses

Subqueries must be enclosed in parentheses.

### 3. Forgetting aliases in derived tables

Incorrect:

```sql
SELECT *
FROM (
    SELECT CustomerID
    FROM Orders
);
```

Correct:

```sql
SELECT *
FROM (
    SELECT CustomerID
    FROM Orders
) AS CustomerList;
```

### 4. Confusing correlated and non-correlated subqueries

A non-correlated subquery can run independently of the outer query.

A correlated subquery references columns from the outer query and depends on its current row.

### 5. Using NOT IN when NULL values are possible

A NULL returned by a NOT IN subquery can cause the condition to evaluate to UNKNOWN rather than TRUE.

Consider NOT EXISTS when NULL values may occur.

### 6. Forgetting that a subquery can return no rows

A comparison with a scalar subquery returning no rows generally produces NULL. Handle such cases when the business logic requires a default value or a different result.

## 13. Practical Exercises

Use the `retailstore1` database to complete the following tasks.

### Task 1: Products Above Average Price

Retrieve products whose prices are greater than the average price of all products.

Display:
- ProductID
- ProductName
- Price

Use a single-row subquery.

### Task 2: Most Expensive Products

Retrieve the product or products with the highest price.

Display:
- ProductID
- ProductName
- Price

Use MAX() inside a subquery.

### Task 3: Customers with Orders

Retrieve customers who have placed at least one order.

Display:
- CustomerID
- FirstName
- LastName

Use IN.

### Task 4: Customers Without Orders

Retrieve customers who have never placed an order.

Display:
- CustomerID
- FirstName
- LastName

Use NOT EXISTS.

### Task 5: Products Above Category Average

Retrieve products whose prices are greater than the average price of products in their respective categories.

Display:
- ProductID
- ProductName
- Category
- Price

Use a correlated subquery.

### Task 6: Products More Expensive Than Furniture

Retrieve products whose prices are higher than every product in the Furniture category.

Use ALL.

### Task 7: Products in a Price Range

Retrieve products whose prices are greater than at least one product in the Electronics category.

Use ANY.

### Task 8: Customer Spending Analysis

Calculate the total spending for each customer and retrieve customers whose total spending exceeds KSh 50,000.

Use a subquery in the FROM clause.

### Task 9: Products Never Ordered

Retrieve products that have never appeared in the OrderDetails table.

Use NOT EXISTS.

### Task 10: Average Customer Spending

Retrieve customers whose total spending is greater than the average total spending across customers who have placed orders.

Use nested queries and aggregate functions.

## 14. Lesson Summary

Nested queries allow one SQL query to use the result of another query.

They are useful when a business problem requires an intermediate calculation, comparison, or existence check before the final result can be retrieved.

The key concepts covered include:

- Single-row subqueries for comparisons against one value.
- Multiple-row subqueries using IN, ANY and ALL.
- Multiple-column subqueries for comparing combinations of values.
- Correlated subqueries that depend on the outer query.
- EXISTS and NOT EXISTS for checking whether related records exist.
- Subqueries in SELECT, FROM and WHERE clauses.

When writing a nested query, first identify what information the inner query needs to retrieve. Then determine how the outer query will use that result to answer the business question.