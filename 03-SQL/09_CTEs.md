# Lesson 8: Common Table Expressions (CTEs) in SQL

## 1. Introduction to Common Table Expressions

As SQL queries become more complex, they often involve multiple operations, including joining tables, filtering records, calculating aggregate values, and applying conditions.

Writing all these operations in one query can make the SQL difficult to read, understand, and maintain.

A **Common Table Expression (CTE)** provides a way to divide a complex query into smaller, named result sets that can be referenced within a main query.

A CTE behaves like a temporary result set that exists only while the query is executing. It does not create a permanent table or modify the original database.

CTEs make SQL queries easier to structure because each CTE can represent a particular step in a larger data analysis task.

### Why use CTEs?

CTEs are useful when:

- A query contains several joins and calculations.
- You want to separate data preparation from final analysis.
- You need to filter the results of an aggregation.
- You want to make a complex query easier to read and maintain.
- You need to reference an intermediate result more than once within a query.

## 2. Understanding the Basic CTE Syntax

A CTE is introduced using the `WITH` keyword.

```sql
WITH cte_name AS (
    SELECT column1, column2
    FROM table_name
)
SELECT *
FROM cte_name;
```

The syntax has three main parts:

1. **WITH:** Introduces the CTE.
2. **CTE name:** Gives the temporary result set a name.
3. **AS:** Defines the query that produces the result set.

The main query then references the CTE by its name, just as it would reference a table.

For example, consider a business that wants to retrieve all products with a stock level greater than 20.

```sql
WITH AvailableProducts AS (
    SELECT
        ProductID,
        ProductName,
        Category,
        Stock
    FROM Products
    WHERE Stock > 20
)
SELECT *
FROM AvailableProducts;
```

In this example, the CTE named `AvailableProducts` retrieves products whose stock is greater than 20.

The main query then retrieves all records from that temporary result set.

The original `Products` table remains unchanged.

## 3. Using CTEs with Aggregate Functions

CTEs can contain aggregate functions such as `COUNT()`, `SUM()`, and `AVG()`.

This is particularly useful when an analysis requires calculations to be performed before the results are retrieved or filtered.

### Example: Calculating the total number of orders per customer

A business wants to identify how many orders each customer has placed.

```sql
WITH CustomerOrders AS (
    SELECT
        CustomerID,
        COUNT(OrderID) AS TotalOrders
    FROM Orders
    GROUP BY CustomerID
)
SELECT *
FROM CustomerOrders;
```

The CTE performs the aggregation by grouping orders according to `CustomerID`.

The resulting temporary dataset contains each customer ID and their total number of orders.

The main query retrieves the aggregated results.

### Example: Calculating total spending per customer

A business wants to calculate how much each customer has spent.

```sql
WITH CustomerSpending AS (
    SELECT
        o.CustomerID,
        SUM(od.Quantity * p.Price) AS TotalSpending
    FROM Orders o
    INNER JOIN OrderDetails od
        ON o.OrderID = od.OrderID
    INNER JOIN Products p
        ON od.ProductID = p.ProductID
    GROUP BY o.CustomerID
)
SELECT *
FROM CustomerSpending;
```

Here, the CTE:

- Connects the Orders, OrderDetails, and Products tables.
- Calculates the value of each order detail using quantity multiplied by product price.
- Groups the records by customer.
- Calculates total spending for each customer.

The main query retrieves the calculated spending figures.

*Note: This example uses the current product price. If the database stores the actual selling price at the time of purchase in OrderDetails, that historical price should be used instead.*

## 4. Filtering CTE Results

One important advantage of CTEs is that they allow you to separate calculations from filtering conditions.

For example, suppose a business wants to identify customers whose total spending exceeds KSh 50,000.

The total spending must first be calculated for each customer. The resulting values can then be filtered.

```sql
WITH CustomerSpending AS (
    SELECT
        o.CustomerID,
        SUM(od.Quantity * p.Price) AS TotalSpending
    FROM Orders o
    INNER JOIN OrderDetails od
        ON o.OrderID = od.OrderID
    INNER JOIN Products p
        ON od.ProductID = p.ProductID
    GROUP BY o.CustomerID
)
SELECT *
FROM CustomerSpending
WHERE TotalSpending > 50000;
```

The CTE calculates total spending per customer.

The main query filters the resulting records to return only customers whose spending exceeds KSh 50,000.

This approach makes the query easier to understand because the calculation and filtering operations are separated.

## 5. Using Multiple CTEs in One Query

A query can contain more than one CTE.

This is useful when an analysis requires several intermediate calculations.

Each CTE is separated by a comma, and all CTEs are introduced using a single `WITH` keyword.

### Example: Identifying high-value customers

Suppose a business wants to identify customers who:

- Have placed more than two orders.
- Have spent more than KSh 50,000.

We can divide this analysis into two steps.

**Step 1: Calculate the number of orders per customer.**

**Step 2: Calculate total spending per customer.**

```sql
WITH CustomerOrderCounts AS (
    SELECT
        CustomerID,
        COUNT(OrderID) AS TotalOrders
    FROM Orders
    GROUP BY CustomerID
),

CustomerSpending AS (
    SELECT
        o.CustomerID,
        SUM(od.Quantity * p.Price) AS TotalSpending
    FROM Orders o
    INNER JOIN OrderDetails od
        ON o.OrderID = od.OrderID
    INNER JOIN Products p
        ON od.ProductID = p.ProductID
    GROUP BY o.CustomerID
)

SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    coc.TotalOrders,
    cs.TotalSpending
FROM Customers c
INNER JOIN CustomerOrderCounts coc
    ON c.CustomerID = coc.CustomerID
INNER JOIN CustomerSpending cs
    ON c.CustomerID = cs.CustomerID
WHERE coc.TotalOrders > 2
AND cs.TotalSpending > 50000;
```

In this query, two CTEs are created:

- `CustomerOrderCounts` calculates the number of orders per customer.
- `CustomerSpending` calculates the total spending per customer.

The main query joins these intermediate results with the Customers table and applies the required conditions.

Using multiple CTEs allows each calculation to be handled independently before combining the results.

## 6. Using CTEs with CASE WHEN

CTEs can also be combined with conditional logic to classify records.

For example, a business may want to categorize customers based on how much they spend.

```sql
WITH CustomerSpending AS (
    SELECT
        o.CustomerID,
        SUM(od.Quantity * p.Price) AS TotalSpending
    FROM Orders o
    INNER JOIN OrderDetails od
        ON o.OrderID = od.OrderID
    INNER JOIN Products p
        ON od.ProductID = p.ProductID
    GROUP BY o.CustomerID
)

SELECT
    CustomerID,
    TotalSpending,
    CASE
        WHEN TotalSpending >= 100000 THEN 'High Value'
        WHEN TotalSpending >= 50000 THEN 'Medium Value'
        ELSE 'Low Value'
    END AS CustomerCategory
FROM CustomerSpending;
```

The CTE first calculates the total spending for each customer.

The main query then uses `CASE WHEN` to classify customers based on their spending.

This demonstrates how CTEs can be combined with other SQL concepts to perform more structured analysis.

## 7. Using CTEs with JOINs

CTEs can also be used to prepare data from one table before joining it to another.

For example, suppose a business wants to retrieve customer details alongside the number of orders they have placed.

```sql
WITH CustomerOrderSummary AS (
    SELECT
        CustomerID,
        COUNT(OrderID) AS TotalOrders
    FROM Orders
    GROUP BY CustomerID
)

SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    COALESCE(cos.TotalOrders, 0) AS TotalOrders
FROM Customers c
LEFT JOIN CustomerOrderSummary cos
    ON c.CustomerID = cos.CustomerID;
```

The CTE calculates the total number of orders for each customer.

The main query uses a `LEFT JOIN` to include all customers, even those who have not placed any orders.

`COALESCE()` replaces a missing order count with zero.

This is useful when a business wants a complete customer report rather than a report containing only customers who have placed orders.

## 8. CTEs vs Subqueries

CTEs and subqueries can both be used to break down SQL operations and perform intermediate calculations.

However, they differ in how the queries are structured.

A subquery is a query nested inside another SQL statement, while a CTE is defined separately at the beginning of a query using `WITH`.

For example, consider retrieving products whose prices are above the average product price.

**Using a subquery:**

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

**Using a CTE:**

```sql
WITH AveragePrice AS (
    SELECT AVG(Price) AS AvgPrice
    FROM Products
)

SELECT
    ProductID,
    ProductName,
    Price
FROM Products
WHERE Price > (
    SELECT AvgPrice
    FROM AveragePrice
);
```

Both queries produce the same type of result.

The difference is that the CTE gives the intermediate calculation a name, making it easier to understand and extend when the query becomes more complex.

| Subqueries | CTEs |
|---|---|
| Nested inside another query | Defined using `WITH` |
| Can be harder to follow when deeply nested | Separate intermediate steps are easier to read |
| Suitable for relatively simple nested calculations | Useful for organizing complex queries |
| Can be correlated or non-correlated | Can reference earlier CTEs in the same `WITH` clause |

CTEs do not automatically make queries faster than subqueries. Their primary benefit is query organization and readability. Actual performance depends on the database engine and query structure.

## 9. Common Mistakes When Using CTEs

**1. Forgetting the WITH keyword**

Every non-recursive CTE must be introduced using `WITH`.

**2. Forgetting to reference the CTE**

Defining a CTE does not automatically return its results. A main query must reference it.

**3. Incorrectly separating multiple CTEs**

When defining multiple CTEs, separate them using commas. Do not start a new `WITH` keyword for each CTE within the same `WITH` clause.

**4. Using a column that is not included in the CTE**

The main query can only access columns returned by the CTE. If a column is needed later, include it in the CTE's `SELECT` statement.

**5. Confusing CTEs with permanent tables**

A CTE exists only for the duration of the statement. It is not saved as a permanent database table.

**6. Assuming CTEs always improve performance**

CTEs improve readability and organization, but they do not guarantee faster execution.

## 10. Practical Exercise

### Business Scenario: Customer and Product Analysis

A retail business wants to improve its understanding of customer purchasing patterns and product inventory.

Using the `retailstore1` database, write SQL queries to complete the following tasks.

**Task 1: Product Inventory**

Create a CTE named `ProductInventory` that retrieves:

- ProductID
- ProductName
- Category
- Stock
- Price

Use the CTE to display products with stock levels below 10.

**Task 2: Customer Order Summary**

Create a CTE named `CustomerOrders` that calculates the total number of orders placed by each customer.

Retrieve the results and sort customers by their total number of orders in descending order.

**Task 3: Customer Spending Analysis**

Create a CTE named `CustomerSpending` that calculates the total spending for each customer.

Retrieve only customers whose total spending exceeds KSh 30,000.

**Task 4: Customer Classification**

Create a CTE that calculates total spending per customer.

Use `CASE WHEN` in the main query to classify customers into:

- High Value: Spending of KSh 100,000 or more.
- Medium Value: Spending between KSh 50,000 and KSh 99,999.
- Low Value: Spending below KSh 50,000.

**Task 5: Multiple CTEs**

Create two CTEs:

- `CustomerOrderCounts`: Calculates the total number of orders per customer.
- `CustomerSpending`: Calculates total spending per customer.

Join the two CTEs with the Customers table to retrieve:

- CustomerID
- FirstName
- LastName
- TotalOrders
- TotalSpending

Display customers who have placed at least three orders and spent more than KSh 50,000.

## 11. Lesson Summary

In this lesson, we explored Common Table Expressions and how they help organize complex SQL queries.

You should now understand:

- What a CTE is and why it is useful.
- How to create a CTE using the `WITH` keyword.
- How to use CTEs with aggregate functions.
- How to filter the results produced by a CTE.
- How to define multiple CTEs within one query.
- How to combine CTEs with JOINs and CASE WHEN.
- The difference between CTEs and subqueries.

CTEs are particularly useful in data analysis because they allow complex SQL operations to be divided into smaller, meaningful steps. This makes queries easier to read, understand, troubleshoot, and maintain.

**Next lesson:** Recursive CTEs and how SQL can use them to work with hierarchical or repeated data structures.