# Lesson 1: Database Design – Creating Tables and Inserting Data

## 1. Lesson Overview

In this lesson, we explore how relational databases are designed and populated with information.

We will use a retail store scenario to understand how businesses organise information about customers, products, and orders. We will then translate the business requirements into database tables, define relationships between those tables, and insert sample records.

The focus is on understanding the purpose of each database component and how the different tables work together.

## 2. The Business Problem

Imagine you are working as a data professional for a retail business that sells electronics, furniture, stationery, accessories, and household products.

The business currently manages its information using separate spreadsheets and manual records.

As the business grows, several challenges emerge:

- Customer information is scattered across different files.
- Product prices and stock quantities are not consistently maintained.
- Employees struggle to track which customers placed particular orders.
- It is difficult to determine which products belong to each order.
- Repeated information makes records difficult to maintain and update.
- The business has no centralised system for organising its sales information.

The management team wants a centralised database that can store this information in a structured and consistent manner.

### Our task

As the database developer, your responsibility is to design and create a relational database that allows the business to manage:

1. Customer information.
2. Product information and available stock.
3. Customer orders.
4. The individual products included in each order.

The database should also maintain relationships between related records and enforce basic rules to protect data quality.

## 3. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain what a relational database is and why businesses use it.
2. Identify the tables required to solve a business problem.
3. Explain the difference between rows and columns.
4. Select appropriate data types for database columns.
5. Explain and implement primary keys and foreign keys.
6. Apply constraints such as NOT NULL, UNIQUE, DEFAULT, CHECK, and AUTO_INCREMENT.
7. Create a database and its tables using SQL.
8. Explain relationships between tables.
9. Modify existing table structures using ALTER TABLE.
10. Add, modify, rename, and remove columns from existing tables.
11. Insert single and multiple records into database tables.
12. Explain why data must be inserted in a particular order when foreign key relationships exist.

## 4. Understanding Relational Database Design

Before writing SQL statements, we need to understand how the business information should be organised.

A relational database stores information in tables. Each table represents a particular subject or entity.

For our retail business, we have identified four main entities:

| Entity | Purpose |
|---|---|
| Customers | Stores customer information |
| Products | Stores information about products sold |
| Orders | Stores customer order information |
| OrderDetails | Stores the products and quantities included in each order |

### Why do we need separate tables?

Consider a situation where a customer places three different orders.

If we store all the information in one large table, the customer's name, email, and phone number may be repeated across multiple records.

This creates unnecessary duplication and makes updates more difficult.

For example, if the customer changes their phone number, we may have to update several records.

By separating the information into related tables, we can store customer details once and reference the customer whenever an order is placed.

This is one of the main benefits of relational database design.

### Understanding the relationships

Our retail database has the following relationships:

**Customers and Orders**

One customer can place many orders, but each order belongs to one customer.

This is a one-to-many relationship.

**Orders and OrderDetails**

One order can contain several order details because a customer may purchase multiple products in a single transaction.

Each order detail belongs to one order.

This is another one-to-many relationship.

**Products and OrderDetails**

One product can appear in many different order details because the same product can be purchased by different customers.

Each order detail refers to one product.

This is also a one-to-many relationship.

The OrderDetails table therefore connects Orders and Products. It resolves the many-to-many relationship between orders and products.

### Database relationship summary

| Relationship | Type |
|---|---|
| Customers → Orders | One-to-many |
| Orders → OrderDetails | One-to-many |
| Products → OrderDetails | One-to-many |

## 5. Creating the Database

A database provides a container for storing related tables and other database objects.

For our retail business, we will create a database called `retailstore1`.

The `CREATE DATABASE` statement creates a new database.

```sql
CREATE DATABASE retailstore1;
```

To work with the database, we need to select it using the `USE` statement.

```sql
USE retailstore1;
```

Once selected, subsequent table creation and data operations will be performed within this database.

**Important:** If the database already exists, MySQL will return an error when you attempt to create it again. For repeatable setup scripts, you can use:

```sql
CREATE DATABASE IF NOT EXISTS retailstore1;
USE retailstore1;
```

## 6. Understanding Table Structure

Before creating our tables, we need to understand the components that define a table.

A table consists of:

- **Columns:** Define the attributes or characteristics we want to store.
- **Rows:** Represent individual records.
- **Data types:** Determine what kind of information each column can contain.
- **Constraints:** Define rules that the stored information must follow.

For example, the Customers table needs columns for the customer's ID, first name, last name, email, and phone number.

### Choosing appropriate data types

A data type determines the kind of value a column can store.

| Data type | Description | Example |
|---|---|---|
| INT | Stores whole numbers | CustomerID |
| VARCHAR(n) | Stores variable-length text | FirstName |
| DECIMAL(p,s) | Stores exact decimal values | Price |
| DATETIME | Stores a date and time | OrderDate |

The choice of data type depends on the kind of information being stored.

For example, a product price should use DECIMAL rather than VARCHAR because we may need to perform calculations using that value.

Similarly, a phone number is generally stored as text rather than an integer because it is an identifier, not a quantity used in arithmetic. Text also preserves leading zeros.

## 7. Understanding Database Constraints

Constraints are rules applied to columns to maintain data quality and consistency.

They help prevent invalid, incomplete, or duplicate information from being stored.

### PRIMARY KEY

A primary key uniquely identifies every record in a table.

For example, each customer needs a unique CustomerID.

```sql
CustomerID INT PRIMARY KEY
```

A primary key cannot contain duplicate values or NULL values.

### AUTO_INCREMENT

AUTO_INCREMENT automatically generates a numeric identifier when a new record is inserted without an explicitly supplied ID.

```sql
CustomerID INT PRIMARY KEY AUTO_INCREMENT
```

This means we do not need to manually assign a unique CustomerID to every new customer.

### NOT NULL

NOT NULL ensures that a column must contain a value.

```sql
FirstName VARCHAR(50) NOT NULL
```

A customer record cannot be inserted without a first name.

### UNIQUE

UNIQUE prevents duplicate values from being stored in a column.

```sql
Email VARCHAR(70) UNIQUE
```

This is useful because each customer's email address should be unique in our database.

### DEFAULT

DEFAULT assigns a predefined value when no value is supplied during insertion.

```sql
Status VARCHAR(20) DEFAULT 'Pending'
```

If an order is created without specifying its status, MySQL automatically assigns `Pending`.

### CHECK

CHECK enforces a condition on values being inserted or updated.

```sql
Price DECIMAL(10,2) CHECK (Price >= 0)
```

This ensures that product prices cannot be negative.

MySQL enforces CHECK constraints in versions 8.0.16 and later.

## 8. Creating the Customers Table

We begin with the Customers table because customer information is required when creating orders.

The table will store:

| Column | Description |
|---|---|
| CustomerID | Unique identifier for each customer |
| FirstName | Customer's first name |
| LastName | Customer's last name |
| Email | Customer's email address |
| Phone | Customer's phone number |

The table definition is:

```sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY AUTO_INCREMENT,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(70) UNIQUE NOT NULL,
    Phone VARCHAR(15)
);
```

### Understanding the table definition

The `CREATE TABLE` statement defines the structure of a new table.

Each column is defined using a column name, data type, and any applicable constraints.

Notice that CustomerID is both a primary key and an AUTO_INCREMENT column.

This means MySQL automatically generates a unique identifier for each customer.

FirstName and LastName are NOT NULL because we require these details when registering a customer.

Email is UNIQUE and NOT NULL because every customer must have an email address, and no two customers should share the same email address in this database.

Phone is optional because a customer may not provide a phone number.

## 9. Creating the Products Table

The next requirement is to manage the products sold by the retail business.

The Products table will store product details, including the product name, category, price, and available stock.

| Column | Description |
|---|---|
| ProductID | Unique product identifier |
| ProductName | Name of the product |
| Category | Product category |
| Price | Current product price |
| Stock | Available stock quantity |
| CreatedAt | Date and time the product record was created |

The table definition is:

```sql
CREATE TABLE Products (
    ProductID INT PRIMARY KEY AUTO_INCREMENT,
    ProductName VARCHAR(100) NOT NULL,
    Category VARCHAR(50) NOT NULL,
    Price DECIMAL(10,2) CHECK (Price >= 0),
    Stock INT NOT NULL CHECK (Stock >= 0),
    CreatedAt DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Understanding the design decisions

ProductID uniquely identifies each product and is automatically generated.

ProductName and Category are required fields because every product must have a name and belong to a category.

Price uses DECIMAL(10,2) because product prices can contain decimal values and should be stored accurately.

Stock uses INT because stock quantities are whole numbers in this example.

The CHECK constraints prevent negative prices and negative stock quantities.

CreatedAt uses DATETIME to store the date and time when a product record is created.

The DEFAULT CURRENT_TIMESTAMP expression automatically supplies the current date and time when a new product is inserted without a CreatedAt value.

## 10. Creating the Orders Table

The business also needs to keep track of customer orders.

An order records information about a transaction, including the customer who placed it, when it was created, and its current status.

| Column | Description |
|---|---|
| OrderID | Unique order identifier |
| CustomerID | Identifies the customer who placed the order |
| OrderDate | Date and time the order was created |
| Status | Current order status |

The table definition is:

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY AUTO_INCREMENT,
    CustomerID INT NOT NULL,
    OrderDate DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    Status VARCHAR(20) DEFAULT 'Pending',

    FOREIGN KEY (CustomerID)
        REFERENCES Customers(CustomerID)
        ON DELETE CASCADE
);
```

### Understanding foreign keys

Notice that the Orders table contains a CustomerID column.

This column identifies the customer associated with each order.

However, CustomerID is not just an ordinary column. It is also a foreign key referencing the Customers table.

A foreign key establishes a relationship between two tables by referring to a key in another table.

In this example:

- Customers.CustomerID is the primary key.
- Orders.CustomerID is the foreign key.

This relationship ensures that an order references an existing customer.

For example, we should not be able to create an order for CustomerID 100 if that customer does not exist in the Customers table.

### Understanding ON DELETE CASCADE

The foreign key definition includes:

```sql
ON DELETE CASCADE
```

This specifies what happens to related order records when a customer record is deleted.

If a customer is deleted, their related orders are also deleted automatically.

This is known as cascading deletion.

It is important to understand that cascading deletion can remove dependent records, so it should only be used when that behaviour is appropriate for the business.

## 11. Creating the OrderDetails Table

An order may contain several products.

For example, a customer may purchase a laptop, headphones, and a backpack in a single order.

If we only stored one ProductID in the Orders table, we would not be able to represent multiple products in the same order without repeating or redesigning the order record.

This is why we introduce the OrderDetails table.

It stores the individual products associated with each order.

| Column | Description |
|---|---|
| OrderDetailID | Unique identifier for each order detail |
| OrderID | Identifies the associated order |
| ProductID | Identifies the product purchased |
| Quantity | Number of units purchased |
| UnitPrice | Price per unit at the time of the order |

The table definition is:

```sql
CREATE TABLE OrderDetails (
    OrderDetailID INT PRIMARY KEY AUTO_INCREMENT,
    OrderID INT NOT NULL,
    ProductID INT NOT NULL,
    Quantity INT NOT NULL CHECK (Quantity > 0),
    UnitPrice DECIMAL(10,2) NOT NULL CHECK (UnitPrice >= 0),

    FOREIGN KEY (OrderID)
        REFERENCES Orders(OrderID)
        ON DELETE CASCADE,

    FOREIGN KEY (ProductID)
        REFERENCES Products(ProductID)
        ON DELETE CASCADE
);
```

### Understanding the relationships

OrderDetails contains two foreign keys.

The OrderID foreign key connects each order detail to an existing order.

The ProductID foreign key connects each order detail to an existing product.

This means every order detail must reference a valid order and a valid product.

### Why store Quantity and UnitPrice?

Quantity tells us how many units of a product were purchased.

UnitPrice stores the price per unit associated with that particular order detail.

We store UnitPrice in OrderDetails rather than relying only on the current price in Products because product prices may change over time.

For example, a laptop may cost 1189.99 today but be sold at a different price next month.

Keeping the transaction price in OrderDetails helps preserve the original sales information.

### Understanding the complete database structure

At this point, our database contains four related tables:

| Table | Primary key | Foreign key |
|---|---|---|
| Customers | CustomerID | None |
| Products | ProductID | None |
| Orders | OrderID | CustomerID |
| OrderDetails | OrderDetailID | OrderID, ProductID |

The structure allows the business to maintain customer information, product information, orders, and the products included in each order without storing everything in one table.

## Modifying Existing Table Structures Using ALTER TABLE

### 1. Understanding Why Table Structures Change

Creating a database does not mean its structure will remain the same forever.

As a business grows, its information requirements may change. New fields may be needed, existing fields may require adjustments, or some columns may become unnecessary.

Consider our retail business. When we initially designed the Customers table, we included the customer's first name, last name, email, and phone number.

However, management now wants to:

- Track whether a customer is active or inactive.
- Allow longer phone numbers.
- Introduce additional information about products, such as their reorder levels.
- Remove columns that are no longer relevant.

We could delete the existing tables and recreate them, but this would be unnecessary and could result in losing existing records.

Instead, SQL provides the `ALTER TABLE` statement, which allows us to change the structure of an existing table.

### 2. What Does ALTER TABLE Do?

`ALTER TABLE` is used to modify the structure of an existing database table.

It allows us to:

- Add new columns.
- Change the definition of existing columns.
- Rename columns.
- Remove columns.
- Add or remove certain constraints.

It is important to distinguish between modifying a table's structure and modifying the information stored inside it.

| SQL statement | Purpose |
|---|---|
| CREATE TABLE | Creates a new table |
| ALTER TABLE | Changes an existing table's structure |
| INSERT INTO | Adds new records |
| UPDATE | Changes values in existing records |
| DELETE | Removes records |

For example, adding a `Status` column to Customers changes the table structure. Changing a customer's status from Active to Inactive changes the data stored in that column.

### 3. Inspecting an Existing Table

Before modifying a table, we should understand its current structure.

MySQL provides the `DESCRIBE` statement for inspecting a table's columns, data types, and other properties.

```sql
DESCRIBE Customers;
```

You can also use:

```sql
SHOW COLUMNS FROM Customers;
```

These statements help us establish which columns already exist and how they are defined.

### 4. Adding a New Column

Suppose the retail business wants to track whether a customer is active or inactive.

Our original Customers table does not have a column for this information.

We can introduce one using `ALTER TABLE` with `ADD COLUMN`.

```sql
ALTER TABLE Customers
ADD COLUMN Status VARCHAR(20) DEFAULT 'Active';
```

The statement adds a new column called `Status` to the Customers table.

Let's understand the components:

- `ALTER TABLE Customers` identifies the table we want to change.
- `ADD COLUMN` specifies that we want to introduce a new column.
- `Status` is the name of the new column.
- `VARCHAR(20)` defines the data type.
- `DEFAULT 'Active'` assigns Active when a value is not supplied.

Because we have already inserted customer records, MySQL also applies the default value to existing records when this column is added.

We can inspect the updated structure:

```sql
DESCRIBE Customers;
```

The Customers table now contains an additional column.

### 5. Adding a Column to Another Table

The business also wants to manage stock replenishment.

A reorder level represents the stock quantity at which the business should consider replenishing a product.

For example, if a product has a reorder level of 10, the business may want to restock it when its available quantity reaches 10 or fewer units.

Our Products table currently stores the product name, category, price, stock, and creation date. It does not contain a reorder level.

We can add one:

```sql
ALTER TABLE Products
ADD COLUMN ReorderLevel INT NOT NULL DEFAULT 10;
```

Every product will have a default reorder level of 10 unless another value is specified.

### 6. Modifying an Existing Column

Sometimes, we do not need an entirely new column. We may simply need to change the definition of an existing one.

For example, our Customers table originally defines Phone as:

```sql
Phone VARCHAR(15)
```

Suppose the business wants to accommodate longer phone numbers.

We can modify the column definition using `MODIFY COLUMN`.

```sql
ALTER TABLE Customers
MODIFY COLUMN Phone VARCHAR(20);
```

This changes the Phone column's maximum character length from 15 to 20.

The general syntax is:

```sql
ALTER TABLE table_name
MODIFY COLUMN column_name new_data_type;
```

**Important:** When using MODIFY COLUMN, you should specify the complete column definition you want to retain. If the original column had attributes such as NOT NULL or DEFAULT, omitting them from the new definition can change those attributes.

For example, if a column was originally defined as:

```sql
Phone VARCHAR(15) NOT NULL
```

And we want to increase its length while retaining NOT NULL, we should write:

```sql
ALTER TABLE Customers
MODIFY COLUMN Phone VARCHAR(20) NOT NULL;
```

### 7. Renaming an Existing Column

There may also be situations where the original column name no longer describes the information clearly.

MySQL supports `CHANGE COLUMN` to rename a column while redefining its data type and other attributes.

For example:

```sql
ALTER TABLE Customers
CHANGE COLUMN Phone PhoneNumber VARCHAR(20);
```

This renames Phone to PhoneNumber.

Notice that we specify both the old column name and the new column name, followed by the new column definition.

### 8. Removing a Column

As business requirements change, some columns may become unnecessary.

Suppose we temporarily introduced a column called LegacyCode, but the business has decided it no longer needs it.

First, we can add it:

```sql
ALTER TABLE Customers
ADD COLUMN LegacyCode VARCHAR(30);
```

If the column is no longer required, we can remove it:

```sql
ALTER TABLE Customers
DROP COLUMN LegacyCode;
```

The `DROP COLUMN` operation permanently removes the column and the information stored in it.

**Important:** Dropping a column is different from deleting a record. It removes the entire column from the table structure, including its stored values. Always confirm that the column is no longer needed before removing it.

### 9. Bringing the Changes Together

The following statements demonstrate how the structure of our existing retail database can evolve.

```sql
-- Inspect the original Customers table
DESCRIBE Customers;

-- Add a customer status column
ALTER TABLE Customers
ADD COLUMN Status VARCHAR(20) DEFAULT 'Active';

-- Add a reorder level to Products
ALTER TABLE Products
ADD COLUMN ReorderLevel INT NOT NULL DEFAULT 10;

-- Increase the allowed phone number length
ALTER TABLE Customers
MODIFY COLUMN Phone VARCHAR(20);

-- Rename Phone to PhoneNumber
ALTER TABLE Customers
CHANGE COLUMN Phone PhoneNumber VARCHAR(20);

-- Add a temporary column
ALTER TABLE Customers
ADD COLUMN LegacyCode VARCHAR(30);

-- Remove the temporary column
ALTER TABLE Customers
DROP COLUMN LegacyCode;

-- Inspect the updated structures
DESCRIBE Customers;
DESCRIBE Products;
```

Run these statements in sequence on your practice database. If you have already run some of them, do not repeat the same changes without first checking whether the columns exist.

### 10. Important Considerations When Modifying Tables

Before modifying an existing table, consider the following:

1. **Inspect the table first.** Use DESCRIBE to understand its current structure.
2. **Consider existing records.** Adding a NOT NULL column without an appropriate default can cause problems when existing records are present.
3. **Be careful when changing data types.** Some changes can result in data truncation, conversion, or errors.
4. **Understand the impact of removing columns.** DROP COLUMN permanently removes the values stored in that column.
5. **Consider relationships and constraints.** A column may be referenced by a foreign key or other database objects.
6. **Back up important data.** Test structural changes before applying them to production databases.

## 12. Inserting Data into Tables

Creating tables defines where information will be stored and the rules that apply to it.

However, the tables are initially empty.

To make the database useful, we need to populate them with records.

SQL uses the `INSERT INTO` statement to add new records to a table.

### Understanding INSERT INTO

The general syntax is:

```sql
INSERT INTO table_name (column1, column2, column3)
VALUES (value1, value2, value3);
```

The column list specifies where the supplied values should be stored.

The values must correspond to the columns in the same order.

When a column uses AUTO_INCREMENT or has a DEFAULT value, we can leave it out of the INSERT statement.

## 13. Inserting Customer Records

We begin by inserting customer information.

```sql
INSERT INTO Customers (FirstName, LastName, Email, Phone)
VALUES
('Brian', 'Otieno', 'brian.otieno@email.com', '0712345678'),
('Akinyi', 'Wanjiku', 'akinyi.wanjiku@email.com', '0723456789'),
('Kevin', 'Mwangi', 'kevin.mwangi@email.com', '0734567890'),
('Faith', 'Akinyi', 'faith.akinyi@email.com', '0745678901'),
('Dennis', 'Omondi', 'dennis.omondi@email.com', '0756789012'),
('Sharon', 'Chebet', 'sharon.chebet@email.com', '0767890123'),
('Peter', 'Kiptoo', 'peter.kiptoo@email.com', '0778901234'),
('Mercy', 'Njeri', 'mercy.njeri@email.com', '0789012345'),
('Samuel', 'Wekesa', 'samuel.wekesa@email.com', '0790123456'),
('Cynthia', 'Mutheu', 'cynthia.mutheu@email.com', '0701234567');
```

### Why don't we include CustomerID?

CustomerID is an AUTO_INCREMENT column.

MySQL generates the identifier automatically for each inserted record.

We also do not provide a value for CreatedAt in the Products table later because it has a default value.

The database handles these values for us.

## 14. Inserting Product Records

Next, we populate the Products table with the products sold by the retail business.

```sql
INSERT INTO Products
(ProductName, Category, Price, Stock)
VALUES
('Laptop', 'Electronics', 1189.99, 8),
('Smartphone', 'Electronics', 799.50, 30),
('Headphones', 'Accessories', 145.75, 45),
('Desk Chair', 'Furniture', 215.20, 12),
('Notebook', 'Stationery', 3.25, 120),
('Pen', 'Stationery', 1.15, 600),
('Backpack', 'Accessories', 62.40, 35),
('Monitor', 'Electronics', 310.99, 18),
('Coffee Mug', 'Kitchen', 11.80, 80),
('Table Lamp', 'Furniture', 47.25, 25),
('Dish Washer', 'Kitchen', 220.00, 15);
```

Notice that ProductID is not included in the column list.

MySQL automatically generates the product identifiers.

The CreatedAt column is also omitted because its default value automatically records the current timestamp.

## 15. Inserting Customer Orders

Now that customer records exist, we can create orders.

Remember that the Orders table contains CustomerID as a foreign key.

Therefore, every CustomerID used when creating an order must already exist in the Customers table.

```sql
INSERT INTO Orders (CustomerID, Status)
VALUES
(2, 'Shipped'),
(3, 'Completed'),
(1, 'Completed'),
(5, 'Pending'),
(6, 'Cancelled'),
(7, 'Shipped'),
(8, 'Completed'),
(9, 'Pending'),
(10, 'Completed');
```

We do not supply OrderID because it is automatically generated.

We also omit OrderDate because it has a default value of CURRENT_TIMESTAMP.

### Why is the insertion order important?

We inserted customers before inserting orders.

This is because the Orders table depends on the Customers table through a foreign key.

If we attempted to insert an order referencing a customer who does not exist, MySQL would reject the operation.

This is an example of referential integrity: related records must reference valid records.

## 16. Inserting Order Details

Finally, we populate the OrderDetails table.

This table depends on both Orders and Products.

Every OrderID must exist in the Orders table, and every ProductID must exist in the Products table.

```sql
INSERT INTO OrderDetails
(OrderID, ProductID, Quantity, UnitPrice)
VALUES
-- Order 1: High-value order
(1, 1, 1, 1189.99),
(1, 7, 1, 62.40),
(1, 3, 2, 145.75),

-- Order 2: Electronics bundle
(2, 2, 1, 780.00),
(2, 8, 1, 295.00),

-- Order 3: Bulk stationery
(3, 5, 20, 3.00),
(3, 6, 50, 1.00),

-- Order 4: Furniture combination
(4, 4, 1, 210.00),
(4, 10, 1, 45.00),

-- Order 5: Household purchase
(5, 9, 4, 10.50),
(5, 5, 6, 3.25),

-- Order 6: Bulk pens
(6, 6, 100, 1.00),

-- Order 7: Accessories
(7, 7, 2, 60.00),
(7, 3, 1, 145.75),

-- Order 8: Premium electronics
(8, 1, 1, 1150.00),
(8, 8, 1, 300.00),

-- Order 9: Small household order
(9, 9, 2, 11.80);
```

### Understanding the inserted records

Consider the following record:

```sql
(1, 1, 1, 1189.99)
```

It represents:

- OrderID = 1
- ProductID = 1
- Quantity = 1
- UnitPrice = 1189.99

This means that Order 1 contains one unit of Product 1, which is the Laptop.

Another example:

```sql
(1, 3, 2, 145.75)
```

This means that Order 1 also contains two units of Product 3, which is Headphones.

Therefore, one order can have multiple records in the OrderDetails table.

This is how the database represents orders containing multiple products.

## 17. Why Does the Insertion Order Matter?

Our database has relationships enforced through foreign keys.

This means that records in dependent tables must reference records that already exist in the parent tables.

The correct insertion order is:

1. Customers
2. Products
3. Orders
4. OrderDetails

The Customers and Products tables are independent of the other tables.

Orders depends on Customers.

OrderDetails depends on both Orders and Products.

If we attempt to insert an order detail before the corresponding order or product exists, MySQL will return a foreign key constraint error.

This is why understanding table relationships is important when designing and populating a relational database.


## 19. Knowledge Check

Answer these questions to assess your understanding of the lesson.

1. What is a relational database, and why would a retail business use one?
2. Why have we separated Customers, Products, Orders, and OrderDetails into different tables?
3. What is the difference between a primary key and a foreign key?
4. Why is CustomerID an AUTO_INCREMENT column?
5. Why do we use DECIMAL for product prices instead of VARCHAR?
6. What is the purpose of the UNIQUE constraint on the Email column?
7. What would happen if we tried to insert an order with a CustomerID that does not exist?
8. Why does the OrderDetails table contain both OrderID and ProductID?
9. Why do we store UnitPrice in OrderDetails instead of relying only on the Products table?
10. Why must customer and product records exist before inserting related orders and order details?

## 20. Practical Exercise

The retail business has expanded and wants to add more information to its database.

Complete the following tasks:

1. Create a new database called `practice_retail_db`.
2. Create a Suppliers table with:
   - SupplierID
   - SupplierName
   - Email
   - Phone
3. Ensure SupplierID is the primary key and automatically generated.
4. Ensure SupplierName cannot be NULL.
5. Ensure Email is unique.
6. Insert at least five suppliers.
7. Create a Categories table with a category ID and category name.
8. Insert at least five product categories.
9. Explain how the Products table could be related to the Suppliers and Categories tables.

Complete the following tasks:
1. Inspect the structure of the Customers table.
2. Add a `Status` column to Customers using VARCHAR(20), with a default value of Active.
3. Add a `ReorderLevel` column to Products using INT, with a default value of 10.
4. Modify the Phone column in Customers to allow up to 20 characters.
5. Rename the Phone column to PhoneNumber.
6. Add a temporary column called `CustomerNotes` to Customers.
7. Remove the CustomerNotes column.
8. Use DESCRIBE to confirm the final structure of Customers and Products.

**Reflection:** Before writing SQL, think about what information the business needs to store, which entities require separate tables, and how those entities relate to one another.

## 21. Lesson Summary

In this lesson, we explored how to translate a business problem into a relational database structure.

We identified the information the retail business needed to manage, designed four related tables, selected appropriate data types, and applied constraints to maintain data quality.

We also established relationships using primary and foreign keys and populated the database with sample records.

The key takeaway is that database development starts with understanding the information a business needs to manage. SQL provides the tools to translate that understanding into a structured database.