# Lesson 5: Combining Data from Multiple Tables Using SQL JOINs

## 1. Introduction

In a relational database, information is usually organised into separate tables rather than stored in one large table.

For example, in our `retailstore1` database:

- The `Customers` table stores customer information.
- The `Orders` table stores customer orders.
- The `Products` table stores product information.
- The `OrderDetails` table stores the products included in each order.

This separation helps reduce data duplication and maintain organised records. However, it also means that some business questions require information from more than one table.

Consider the following questions:

- Which customers have placed orders?
- What products were included in each order?
- Which customer placed a particular order?
- How much did each customer spend?
- How many orders has each customer placed?

The information needed to answer these questions exists in different tables. SQL JOINs allow us to combine related records using columns that connect those tables.

## 2. Understanding How Tables Are Related

Before learning JOIN syntax, it is important to understand how tables are connected.

In our database, the `Orders` table contains a `CustomerID` column. This column identifies the customer who placed each order.

The `Customers` table also contains `CustomerID`, which is its primary key.

The relationship is established through:

- `Customers.CustomerID`: Primary key.
- `Orders.CustomerID`: Foreign key.

These columns allow SQL to identify which customer belongs to each order.

Similarly, `OrderDetails` contains `OrderID` and `ProductID`, connecting individual order records to the `Orders` and `Products` tables.

A JOIN uses these relationships to retrieve related information.

## 3. INNER JOIN

An INNER JOIN returns records that have matching values in both tables.

For example, suppose the retail manager wants a list of customers who have placed orders, together with their order dates.

The customer details are stored in `Customers`, while the order dates are stored in `Orders`.

We can combine these tables using an INNER JOIN.

```sql
SELECT
    Customers.CustomerID,
    Customers.FirstName,
    Customers.LastName,
    Orders.OrderID,
    Orders.OrderDate
FROM Customers
INNER JOIN Orders
    ON Customers.CustomerID = Orders.CustomerID;
```

### Understanding the syntax

- `SELECT` specifies the columns we want to retrieve.
- `FROM Customers` identifies the first table.
- `INNER JOIN Orders` specifies the second table to combine.
- `ON` defines the condition used to match records.

The condition:

```sql
ON Customers.CustomerID = Orders.CustomerID
```

tells SQL to match each order to the customer whose ID is recorded in that order.

Only records with matching customer IDs in both tables appear in the result.

### Using table aliases

When queries involve multiple tables, repeatedly writing full table names can make the query lengthy.

SQL allows us to assign shorter names, known as aliases, to tables.

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    o.OrderID,
    o.OrderDate
FROM Customers AS c
INNER JOIN Orders AS o
    ON c.CustomerID = o.CustomerID;
```

Here:

- `c` represents the `Customers` table.
- `o` represents the `Orders` table.

Aliases make queries shorter and easier to read, particularly when several tables are involved.

## 4. LEFT JOIN

A LEFT JOIN returns all records from the left table and matching records from the right table.

If a record in the left table has no match in the right table, SQL still includes the left-table record. The columns from the right table contain `NULL`.

Consider a manager who wants to see all registered customers, including customers who have never placed an order.

An INNER JOIN would exclude customers without orders. A LEFT JOIN allows us to retain them.

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    o.OrderID,
    o.OrderDate
FROM Customers AS c
LEFT JOIN Orders AS o
    ON c.CustomerID = o.CustomerID;
```

The `Customers` table is the left table because it appears immediately after `FROM`.

The `Orders` table is the right table because it appears after `LEFT JOIN`.

The result includes every customer. Customers without orders will have `NULL` values in the order-related columns.

### Finding customers who have never placed an order

We can use a LEFT JOIN together with a WHERE condition to identify customers without matching orders.

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName
FROM Customers AS c
LEFT JOIN Orders AS o
    ON c.CustomerID = o.CustomerID
WHERE o.OrderID IS NULL;
```

This query identifies customers whose records have no matching order.

## 5. RIGHT JOIN

A RIGHT JOIN returns all records from the right table and matching records from the left table.

Where a matching record does not exist in the left table, the corresponding columns contain `NULL`.

For example:

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    o.OrderID,
    o.OrderDate
FROM Customers AS c
RIGHT JOIN Orders AS o
    ON c.CustomerID = o.CustomerID;
```

This query retains all records from `Orders` and includes matching customer information.

RIGHT JOIN is less commonly necessary because the same result can often be achieved by reversing the table order and using LEFT JOIN.

## 6. Joining More Than Two Tables

Business questions often require information from three or more tables.

For example, a retail manager may want to know:

- Which customer placed an order?
- When was the order placed?
- Which products were included?
- What was the price of each product?

The required information is distributed across four tables:

- `Customers`
- `Orders`
- `OrderDetails`
- `Products`

We can combine all four tables using multiple JOIN statements.

```sql
SELECT
    c.FirstName,
    c.LastName,
    o.OrderID,
    o.OrderDate,
    p.ProductName,
    od.Quantity,
    p.Price
FROM Customers AS c
INNER JOIN Orders AS o
    ON c.CustomerID = o.CustomerID
INNER JOIN OrderDetails AS od
    ON o.OrderID = od.OrderID
INNER JOIN Products AS p
    ON od.ProductID = p.ProductID;
```

Each JOIN establishes a relationship between two tables.

The query follows the relationships in the database:

1. Customers are connected to Orders through `CustomerID`.
2. Orders are connected to OrderDetails through `OrderID`.
3. OrderDetails are connected to Products through `ProductID`.

This produces a result containing customer, order, and product information in one dataset.

## 7. Using GROUP BY and HAVING with JOINs

JOINs allow us to combine related information from different tables. However, businesses often need more than a list of combined records. They also need summaries and comparisons based on that information.

For example, the retail management team may want to answer questions such as:

- How many orders has each customer placed?
- How much has each customer spent?
- Which customers have spent more than KSh 50,000?
- How many units of each product have been ordered?

These questions require us to combine JOINs with aggregate functions, `GROUP BY`, and `HAVING`.

### 7.1 Understanding GROUP BY with JOINs

Suppose management wants to know how many orders each customer has placed.

The customer information is stored in `Customers`, while the order records are stored in `Orders`.

We first use an INNER JOIN to connect the two tables. We then use GROUP BY to organise the results by customer.

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    COUNT(o.OrderID) AS TotalOrders
FROM Customers AS c
INNER JOIN Orders AS o
    ON c.CustomerID = o.CustomerID
GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName;
```

### Understanding the query

- The INNER JOIN connects each customer to their orders.
- `COUNT(o.OrderID)` counts the orders belonging to each customer.
- `GROUP BY` groups the records according to the customer's details.

The result contains one row for each customer who has placed an order, together with their total number of orders.

Notice that the query combines three concepts:

1. JOIN retrieves related records from two tables.
2. GROUP BY organises those records into customer groups.
3. COUNT calculates the number of orders in each group.

### 7.2 Calculating Total Customer Spending

Now suppose management wants to understand how much each customer has spent.

To calculate this, we need information from three tables:

- `Customers` provides customer details.
- `Orders` connects customers to their purchases.
- `OrderDetails` provides the quantities of products purchased.

We can use JOINs to combine these tables and then calculate the total value of the purchases for each customer.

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
GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName;
```

### Understanding the calculation

The expression:

```sql
od.Quantity * p.Price
```

calculates the value of each product line by multiplying the quantity purchased by the product price.

The aggregate function:

```sql
SUM(od.Quantity * p.Price)
```

adds the values of the product lines belonging to each customer.

GROUP BY then ensures that the calculation is performed separately for every customer.

This query assumes `Products.Price` represents the price to use for the calculation. If the database stores the actual purchase price in `OrderDetails`, that column should be used instead.

### 7.3 Filtering Grouped Results Using HAVING

Suppose management wants to identify customers whose total purchases exceed KSh 50,000.

We already know how to calculate the total spending for each customer. We now need to filter the grouped results using the calculated total.

This is where HAVING becomes useful.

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
GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName
HAVING SUM(od.Quantity * p.Price) > 50000;
```

The query performs the following operations:

1. Combines customer, order, order detail, and product information.
2. Groups the records by customer.
3. Calculates the total spending for each customer.
4. Uses HAVING to retain only customers whose total spending exceeds KSh 50,000.

The important distinction is that HAVING filters the grouped results rather than individual product or order records.

### 7.4 Counting Orders and Filtering Customers

Consider another business requirement: management wants to identify customers who have placed more than two orders.

We can use COUNT() together with GROUP BY and HAVING.

```sql
SELECT
    c.CustomerID,
    c.FirstName,
    c.LastName,
    COUNT(DISTINCT o.OrderID) AS TotalOrders
FROM Customers AS c
INNER JOIN Orders AS o
    ON c.CustomerID = o.CustomerID
GROUP BY
    c.CustomerID,
    c.FirstName,
    c.LastName
HAVING COUNT(DISTINCT o.OrderID) > 2;
```

Here, `COUNT(DISTINCT o.OrderID)` counts unique orders for each customer.

Using DISTINCT is useful when a query joins a table such as `OrderDetails`, where one order can produce several rows because it may contain multiple products.

The HAVING condition then retains only customers with more than two orders.

### 7.5 Understanding WHERE and HAVING When Using JOINs

WHERE and HAVING can both be used in a query containing JOINs and GROUP BY, but they perform different roles.

- WHERE filters individual records before grouping.
- HAVING filters groups after aggregate calculations have been performed.

For example, suppose management wants to calculate customer spending using only orders placed from 1 January 2026 onwards, and then identify customers whose spending exceeds KSh 50,000.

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
HAVING SUM(od.Quantity * p.Price) > 50000;
```

In this query:

- JOIN combines the related records.
- WHERE restricts the records to orders placed from the specified date.
- GROUP BY organises the remaining records by customer.
- SUM calculates customer spending.
- HAVING filters customers based on their total spending.

This demonstrates how different SQL clauses work together to answer more detailed business questions.

## 8. Combining JOINs with Filtering and Sorting

JOINs can also be combined with other SQL clauses to answer more specific business questions.

For example, suppose the manager wants to see orders placed after a particular date, sorted from the most recent to the oldest.

```sql
SELECT
    c.FirstName,
    c.LastName,
    o.OrderID,
    o.OrderDate
FROM Customers AS c
INNER JOIN Orders AS o
    ON c.CustomerID = o.CustomerID
WHERE o.OrderDate >= '2026-01-01'
ORDER BY o.OrderDate DESC;
```

The query combines:

- `INNER JOIN` to connect customers and orders.
- `WHERE` to filter orders by date.
- `ORDER BY` to sort the results.

JOINs do not replace other SQL clauses. They work together to retrieve the information required.

## 9. Understanding NULL Values in JOIN Results

When using LEFT JOIN or RIGHT JOIN, some columns may contain `NULL`.

This happens when a record exists in one table but has no matching record in the other table.

For example, a customer who has never placed an order will still appear in a LEFT JOIN result, but their order columns will contain `NULL`.

It is important to distinguish between:

- A record that does not exist in the related table.
- A record that exists but has a NULL value in one of its columns.

This distinction matters when interpreting query results and writing conditions.

## 10. Choosing the Appropriate JOIN

| JOIN type | What it returns |
|---|---|
| INNER JOIN | Only records with matching values in both tables |
| LEFT JOIN | All records from the left table and matching records from the right |
| RIGHT JOIN | All records from the right table and matching records from the left |

The choice depends on the business question.

If the manager only wants customers who have placed orders, INNER JOIN is appropriate.

If the manager wants every registered customer, including those without orders, LEFT JOIN is more appropriate.

## 11. Common JOIN Mistakes

### Forgetting the ON condition

A JOIN needs a condition that explains how records should be matched.

Without the correct condition, the query may produce an unintended Cartesian product or an error, depending on the syntax used.

### Joining unrelated columns

The columns used in the ON condition should represent the relationship between the tables.

For example, `Customers.CustomerID` should be matched with `Orders.CustomerID`, not with an unrelated column.

### Ambiguous column names

Different tables can contain columns with identical names, such as `CustomerID` or `OrderID`.

Qualifying columns with table names or aliases makes it clear which table a column belongs to.

### Unexpected duplicate rows

A JOIN can return multiple rows for one record when the relationship is one-to-many.

For example, one customer can place several orders. Therefore, that customer's information may appear several times in the result.

This is expected behaviour, not necessarily a database error.

### Incorrect GROUP BY results after a JOIN

When joining tables with one-to-many relationships, a single record from one table can appear several times in the joined result.

For example, an order containing three products produces three matching rows when joined to `OrderDetails`.

This is why it is important to understand which records are being counted or summed.

When counting orders after joining to order details, consider using:

```sql
COUNT(DISTINCT o.OrderID)
```

This prevents the same order from being counted multiple times because it contains several products.

## 12. Knowledge Check

1. What problem do SQL JOINs solve in a relational database?
2. What is the purpose of the ON clause?
3. What is the difference between INNER JOIN and LEFT JOIN?
4. Why might a LEFT JOIN return NULL values?
5. Why can one customer appear multiple times in a JOIN result?
6. What is the purpose of table aliases?
7. Which JOIN would you use to find customers who have never placed an order?
8. Why would we use GROUP BY after joining Customers and Orders?
9. What is the difference between WHERE and HAVING?
10. Why might COUNT(DISTINCT OrderID) be more appropriate than COUNT(OrderID) when joining Orders to OrderDetails?

## 13. Practical Exercise

The retail management team wants to analyse customer orders and product purchases.

Using the `retailstore1` database, write SQL queries to:

1. Retrieve customer names together with their order IDs.
2. Retrieve customer names and the dates on which they placed orders.
3. Retrieve all customers, including those who have not placed any orders.
4. Identify customers who have never placed an order.
5. Retrieve order IDs together with the names of products included in each order.
6. Retrieve customer names, order dates, product names, quantities, and product prices.
7. Retrieve all orders placed after a specified date, displaying the customer name and order date.
8. Retrieve all products included in orders, together with their quantities.
9. Count the number of orders placed by each customer.
10. Calculate the total amount spent by each customer.
11. Identify customers who have placed more than two orders using GROUP BY and HAVING.
12. Identify customers whose total purchases exceed KSh 50,000 using GROUP BY and HAVING.
13. Calculate the total quantity of each product ordered.
14. Display only products whose total ordered quantity exceeds a specified amount.

For each query, students should identify:

- The tables involved.
- The columns used to establish relationships.
- The appropriate JOIN type.
- Whether grouping is required.
- Whether the condition should be placed in WHERE or HAVING.

## 14. Lesson Summary

SQL JOINs allow us to retrieve related information stored across multiple tables.

In this lesson, we covered:

- Why relational databases separate information into multiple tables.
- How primary keys and foreign keys establish relationships.
- INNER JOIN for retrieving matching records.
- LEFT JOIN for retaining all records from the left table.
- RIGHT JOIN for retaining all records from the right table.
- Joining multiple tables in one query.
- Combining JOINs with filtering and sorting.
- Using GROUP BY to summarise joined records.
- Using aggregate functions to calculate totals and counts.
- Using HAVING to filter grouped results.
- Understanding the difference between WHERE and HAVING.
- Understanding NULL values and duplicate rows in JOIN results.

Remember the roles of the different clauses:

- JOIN combines related records from multiple tables.
- GROUP BY organises records into groups.
- Aggregate functions calculate summaries for each group.
- HAVING filters groups based on aggregate results.
- WHERE filters individual records before grouping.

In the next lesson, we will explore **SQL subqueries**, which allow one query to use the result of another query.