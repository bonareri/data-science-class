# Lesson 3: Updating and Deleting Records Using SQL

## 1. Lesson Overview

In the previous lesson, we explored how to retrieve information from a database using SELECT, filter records using WHERE, and organise results using ORDER BY.

However, databases are not only used to retrieve information. Businesses also need to maintain the information they store.

For example:

- A customer may change their phone number.
- A product's price may increase.
- A product's stock quantity may need to be adjusted.
- An order's status may change from Pending to Shipped.
- A customer record may need to be removed.

SQL provides two important statements for managing these changes:

- `UPDATE` changes values in existing records.
- `DELETE` removes existing records from a table.

Understanding how to use these statements correctly is important because changes made to a database can affect the accuracy and reliability of business information.

## 2. The Business Problem

Imagine you are working as a data professional for our retail business.

The business has been using the `retailstore1` database to manage customers, products, and orders.

As daily operations continue, management identifies several changes that need to be made:

1. A customer has provided a new phone number.
2. The price of a laptop has increased.
3. The stock quantity of a product has changed after a new delivery.
4. An order that was previously Pending has now been shipped.
5. A temporary customer record needs to be removed.

Your task is to make these changes directly in the database without recreating the tables or inserting duplicate records.

## 3. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain the purpose of the UPDATE statement.
2. Modify existing records using UPDATE.
3. Use WHERE to identify the records that need to be changed.
4. Update multiple columns in a single statement.
5. Update records using conditions and operators.
6. Explain the purpose of the DELETE statement.
7. Remove specific records using DELETE and WHERE.
8. Explain the risks of executing UPDATE or DELETE without a WHERE clause.
9. Understand MySQL Safe Update Mode and how to work with it.

## 4. Understanding the UPDATE Statement

### What does UPDATE do?

The `UPDATE` statement is used to change existing values in a database table.

Unlike INSERT, which creates new records, UPDATE modifies records that already exist.

Consider our Customers table.

Suppose Brian Otieno has changed his phone number. His existing customer record is already stored in the database, so we do not need to create another customer record.

Instead, we update the Phone value associated with his existing CustomerID.

### General syntax

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition;
```

Let's understand the components:

| Component | Purpose |
|---|---|
| UPDATE | Specifies the table whose records we want to modify |
| table_name | Identifies the table |
| SET | Specifies the column and its new value |
| WHERE | Identifies the records to be updated |

The WHERE clause is particularly important because it determines which records are affected.

### 5. Updating a Specific Record

Suppose Brian Otieno has provided a new phone number: `0711111111`.

We can update his record using:

```sql
UPDATE Customers
SET PhoneNumber = '0711111111'
WHERE CustomerID = 1;
```

The statement identifies the Customers table, changes the PhoneNumber value, and uses CustomerID to identify the specific customer.

**Why use CustomerID instead of FirstName?**

A database may contain several customers with the same first name. Using a unique identifier makes it easier to target the intended record.

### 6. Why the WHERE Clause Matters

The WHERE clause determines which records an UPDATE statement affects.

Consider the following statement:

```sql
UPDATE Products
SET Price = 1000;
```

This statement changes the Price of every record in the Products table to 1000 because no condition has been provided.

If the intention was to update only the Laptop, this would be a serious mistake.

The correct statement is:

```sql
UPDATE Products
SET Price = 1250
WHERE ProductID = 1;
```

Now only the product with ProductID 1 is affected.

This demonstrates why conditions are important when modifying database records.

### 7. Updating Multiple Columns

An UPDATE statement can modify more than one column in the same record.

Suppose the business wants to update both the price and stock quantity of the Laptop.

We can do this in one statement:

```sql
UPDATE Products
SET Price = 1250,
    Stock = 15
WHERE ProductID = 1;
```

The SET clause contains multiple column assignments separated by commas.

This is useful when several attributes of the same record need to be changed together.

### 8. Updating Records Using Conditions

The WHERE clause does not have to use only unique identifiers.

It can also use comparison operators and logical operators to identify records.

For example, suppose the business wants to increase the price of all Electronics products by 5%.

```sql
UPDATE Products
SET Price = Price * 1.05
WHERE Category = 'Electronics';
```

This statement uses the existing Price value to calculate the new price.

The multiplication by 1.05 increases each matching product's price by 5%.

Another example: the business wants to mark all orders belonging to CustomerID 2 as Completed.

```sql
UPDATE Orders
SET Status = 'Completed'
WHERE CustomerID = 2;
```

This changes the status of every order belonging to that customer.

We can also combine conditions.

Suppose the business wants to increase the price of Electronics products that currently cost less than 500.

```sql
UPDATE Products
SET Price = Price * 1.10
WHERE Category = 'Electronics'
AND Price < 500;
```

Only products satisfying both conditions will be updated.

### 9. Updating Values Based on Existing Values

An UPDATE statement can use the current value of a column when calculating its replacement.

For example, suppose the business receives 20 additional units of the product with ProductID 3.

Instead of manually calculating the new stock quantity, we can write:

```sql
UPDATE Products
SET Stock = Stock + 20
WHERE ProductID = 3;
```

This adds 20 to the existing stock quantity.

Similarly, if 5 units are sold:

```sql
UPDATE Products
SET Stock = Stock - 5
WHERE ProductID = 3;
```

This reduces the existing stock quantity by 5.

This approach is useful because it allows us to perform calculations directly within the database.

## 10. Understanding the DELETE Statement

### What does DELETE do?

The `DELETE` statement removes existing records from a database table.

Businesses may need to remove records when:

- Duplicate records have been identified.
- Test records are no longer required.
- A record was created by mistake.
- Information needs to be removed according to business rules.

Unlike DROP TABLE, which removes an entire table structure, DELETE removes records while leaving the table itself in place.

### General syntax

```sql
DELETE FROM table_name
WHERE condition;
```

The components are:

| Component | Purpose |
|---|---|
| DELETE FROM | Specifies that records should be removed |
| table_name | Identifies the table |
| WHERE | Identifies which records should be removed |

### 11. Deleting a Specific Record

Suppose the business has identified a temporary customer record with CustomerID 10 that should be removed.

We can write:

```sql
DELETE FROM Customers
WHERE CustomerID = 10;
```

This removes the customer record with CustomerID 10.

The Customers table remains in the database, and all other customer records remain unchanged.

### 12. Deleting Records Using Conditions

Just like UPDATE, DELETE can use conditions to identify the records to remove.

Suppose the business wants to remove all products in the Stationery category.

```sql
DELETE FROM Products
WHERE Category = 'Stationery';
```

This removes every product whose category is Stationery.

We can also combine conditions.

For example, suppose the business wants to remove products that have no available stock and cost less than 10.

```sql
DELETE FROM Products
WHERE Stock = 0
AND Price < 10;
```

Only records satisfying both conditions will be removed.

## 13. The Risks of UPDATE and DELETE Without WHERE

One of the most important things to understand when working with UPDATE and DELETE is the impact of leaving out the WHERE clause.

Consider:

```sql
UPDATE Customers
SET Status = 'Inactive';
```

Every customer record will have its Status changed to Inactive.

Similarly:

```sql
DELETE FROM Customers;
```

Every customer record will be removed from the Customers table.

The table itself will still exist, but its records will be gone.

These operations can have serious consequences, particularly when working with production databases.

Before executing an UPDATE or DELETE statement, it is good practice to first run a SELECT query using the same condition.

For example:

```sql
SELECT *
FROM Products
WHERE Category = 'Electronics';
```

This allows us to inspect the records that match the condition before modifying them.

If the results are correct, we can use the same condition in the UPDATE or DELETE statement.

## 14. Understanding MySQL Safe Update Mode

MySQL Workbench may prevent certain UPDATE and DELETE statements from executing when Safe Update Mode is enabled.

This feature helps reduce the risk of accidentally modifying or deleting large numbers of records.

For example, a statement such as:

```sql
UPDATE Products
SET Price = 500
WHERE Category = 'Electronics';
```

may be blocked depending on the table's key structure and the Safe Update Mode settings.

Safe Update Mode generally requires UPDATE and DELETE statements to use a key column in their WHERE conditions, or to include a LIMIT clause.

### Option 1: Use a key column

A safer way to update a specific record is:

```sql
UPDATE Products
SET Price = 500
WHERE ProductID = 2;
```

ProductID is the primary key, so it uniquely identifies the record.

### Option 2: Temporarily disable Safe Update Mode

In MySQL, you can disable Safe Update Mode for the current session using:

```sql
SET SQL_SAFE_UPDATES = 0;
```

After executing your intended statements, you can enable it again:

```sql
SET SQL_SAFE_UPDATES = 1;
```

Disabling Safe Update Mode does not make an UPDATE or DELETE statement safer. You are responsible for ensuring that your conditions identify the correct records.

In MySQL Workbench, Safe Update Mode can also be configured through:

**Edit → Preferences → SQL Editor → Safe Updates**

After changing the setting, reconnect to the database for the change to take effect.

## 15. Understanding the Difference Between UPDATE and DELETE

Both statements modify the contents of a database, but they serve different purposes.

| UPDATE | DELETE |
|---|---|
| Changes existing values | Removes existing records |
| Uses SET to assign new values | Does not use SET |
| Can modify one or multiple columns | Removes complete records |
| The record remains in the table | The record is removed from the table |

For example:

```sql
UPDATE Customers
SET Status = 'Inactive'
WHERE CustomerID = 1;
```

This keeps the customer record but changes the customer's status.

```sql
DELETE FROM Customers
WHERE CustomerID = 1;
```

This removes the customer record.

The decision to update or delete should depend on the business requirement.

## 16. Practical Examples Using the Retail Database

The following examples bring together the concepts covered in this lesson.

```sql
-- Update a customer's phone number
UPDATE Customers
SET PhoneNumber = '0711111111'
WHERE CustomerID = 1;

-- Update the price of a specific product
UPDATE Products
SET Price = 1250
WHERE ProductID = 1;

-- Update multiple columns
UPDATE Products
SET Price = 1250,
    Stock = 15
WHERE ProductID = 1;

-- Increase prices of Electronics products by 5%
UPDATE Products
SET Price = Price * 1.05
WHERE Category = 'Electronics';

-- Add stock to a specific product
UPDATE Products
SET Stock = Stock + 20
WHERE ProductID = 3;

-- Change an order's status
UPDATE Orders
SET Status = 'Shipped'
WHERE OrderID = 4;

-- Remove a specific product
DELETE FROM Products
WHERE ProductID = 11;

-- Remove a specific customer
DELETE FROM Customers
WHERE CustomerID = 10;
```

**Important:** The last two DELETE statements may fail if the records have dependent records in tables that reference them. Our database uses foreign keys with ON DELETE CASCADE, so deleting a referenced product or customer can also remove related order details or orders. Always consider these relationships before deleting records.

## 17. Knowledge Check

Answer the following questions to assess your understanding.

1. What is the purpose of the UPDATE statement?
2. What is the difference between UPDATE and INSERT?
3. Why is the WHERE clause important when updating records?
4. What happens when an UPDATE statement is executed without a WHERE clause?
5. How can you update multiple columns in a single statement?
6. How would you increase the stock quantity of a product by 10 units?
7. What is the purpose of the DELETE statement?
8. What is the difference between DELETE and DROP TABLE?
9. What happens when DELETE is executed without a WHERE clause?
10. Why should you run a SELECT statement before executing UPDATE or DELETE?
11. What is MySQL Safe Update Mode, and why is it useful?
12. What could happen when deleting a record that is referenced by another table through a foreign key?

## 18. Practical Exercise

The retail business has reviewed its records and identified several changes that need to be made.

Using the `retailstore1` database, complete the following tasks:

1. Update Brian Otieno's phone number to `0719999999`.
2. Change the price of the Laptop to 1300.
3. Increase the stock quantity of the Smartphone by 15 units.
4. Reduce the stock quantity of the Headphones by 5 units.
5. Increase the prices of all Furniture products by 10%.
6. Change the status of OrderID 1 to Shipped.
7. Change the status of all orders belonging to CustomerID 3 to Completed.
8. Identify products with a stock quantity of zero using SELECT before attempting to remove them.
9. Delete a product record that has no related order details. First inspect the OrderDetails table to confirm that the product is not referenced.
10. Write a SELECT query to confirm that the updates were applied correctly.

### Challenge

The business wants to mark all products with stock below 10 as needing replenishment.

Update the `ReorderLevel` or another suitable existing field only if the intended business meaning is clear. Alternatively, use the existing stock values to identify which products need replenishment.

Write a query that identifies these products before making any changes.

**Reflection:** Why is it important to understand the relationships between tables before deleting records?

## 19. Lesson Summary

In this lesson, we explored how SQL can be used to maintain and manage existing database records.

We learned how UPDATE changes values in existing records and how WHERE helps identify the records that should be affected.

We also explored how DELETE removes records from a table and why it is important to use conditions when performing these operations.

Finally, we discussed MySQL Safe Update Mode and the importance of checking records before making changes.

The key takeaway is that updating and deleting records requires careful attention. A single SQL statement can affect one record or thousands of records, depending on the conditions provided.