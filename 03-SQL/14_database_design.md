# Database Design

## 1. Introduction to Database Design

Imagine you have been hired as a data analyst for an online retail company.

The company sells products to customers and needs a system to manage:
- Customer information.
- Product information.
- Customer orders.
- Products included in each order.
- Payments made by customers.

Initially, the company stores all this information in one large table.

Consider the following example:

| OrderID | CustomerName | CustomerEmail | ProductName | Price | Quantity |
|---|---|---|---|---|---|
| 101 | John Kamau | john@gmail.com | Laptop | 80000 | 1 |
| 101 | John Kamau | john@gmail.com | Mouse | 1500 | 2 |
| 102 | Mary Wanjiku | mary@gmail.com | Keyboard | 3000 | 1 |
| 103 | John Kamau | john@gmail.com | Monitor | 25000 | 1 |
| 104 | Peter Otieno | peter@gmail.com | Laptop | 80000 | 1 |

At first, this table might seem fine because all the required information is available.

However, as the business grows, several problems emerge.

### Problems with Poor Database Design

**1. Data Redundancy**

John's name and email address are repeated every time he places an order.

This results in unnecessary duplication of information.

**2. Data Inconsistency**

Suppose John changes his email address. We have to update every record containing his information.

If we update one record but forget another, the database will contain inconsistent information.

**3. Insertion Anomalies**

Suppose the business introduces a new product but nobody has purchased it yet.

If our table is designed around orders, we may not have an appropriate way to store the new product independently.

**4. Deletion Anomalies**

Suppose we delete the only order associated with a particular product. We might accidentally lose the only record containing information about that product.

### How Do We Solve These Problems?

Instead of storing everything in one large table, we organize the information into smaller, related tables.

For example:

**Customers**

| CustomerID | CustomerName | CustomerEmail |
|---|---|---|
| 1 | John Kamau | john@gmail.com |
| 2 | Mary Wanjiku | mary@gmail.com |
| 3 | Peter Otieno | peter@gmail.com |

**Products**

| ProductID | ProductName | Price |
|---|---|---|
| 1 | Laptop | 80000 |
| 2 | Mouse | 1500 |
| 3 | Keyboard | 3000 |
| 4 | Monitor | 25000 |

**Orders**

| OrderID | CustomerID | OrderDate |
|---|---|---|
| 101 | 1 | 2026-12-01 |
| 102 | 2 | 2026-12-02 |
| 103 | 1 | 2026-12-03 |
| 104 | 3 | 2026-12-04 |

**OrderDetails**

| OrderID | ProductID | Quantity |
|---|---|---|
| 101 | 1 | 1 |
| 101 | 2 | 2 |
| 102 | 3 | 1 |
| 103 | 4 | 1 |
| 104 | 1 | 1 |

Notice that:
- Customer information is stored once.
- Product information is stored once.
- Orders reference customers using CustomerID.
- OrderDetails connects orders to the products purchased.

The tables are connected using keys, allowing us to retrieve related information whenever we need it.

We have not lost any information. We have simply organized it better.

### What Is Database Design?

Database design is the process of planning and organizing how data will be stored, structured, related, and managed within a database.

It involves deciding:
- What information needs to be stored.
- What tables should be created.
- What columns each table should contain.
- How different tables should relate to one another.
- How to minimize unnecessary duplication.
- How to maintain data accuracy and consistency.

### Why Is Database Design Important?

A well-designed database:
- Reduces unnecessary data duplication.
- Maintains data integrity and consistency.
- Makes inserting, updating, and deleting records easier.
- Establishes meaningful relationships between tables.
- Makes data retrieval more efficient.
- Supports future growth and changes in business requirements.

---

## 2. Types of Database Design

Database design is commonly divided into three levels:

1. Conceptual Database Design
2. Logical Database Design
3. Physical Database Design

Each level focuses on a different aspect of the database.

### 2.1 Conceptual Database Design

Conceptual database design focuses on understanding the business requirements and identifying the main entities and their relationships.

At this stage, we are concerned with what information the business needs to store rather than how it will be implemented technically.

For example, for our retail business, we identify the following entities:

- Customers
- Products
- Orders
- OrderDetails

We also identify the relationships:

- A customer can place multiple orders.
- An order can contain multiple products.
- A product can appear in multiple orders.

The output of this stage is usually a high-level Entity Relationship Diagram (ERD).

**Key focus:** Understanding what data needs to be stored and how the different entities relate.

### 2.2 Logical Database Design

Logical database design takes the conceptual design and translates it into a more detailed database structure.

At this stage, we define:
- Tables.
- Columns (attributes).
- Primary keys.
- Foreign keys.
- Relationships.
- Data constraints.
- Normalization rules.

For example:

Customers:

| Column | Description |
|---|---|
| CustomerID | Primary key |
| FirstName | Customer's first name |
| LastName | Customer's last name |
| Email | Customer's email address |

Orders:

| Column | Description |
|---|---|
| OrderID | Primary key |
| CustomerID | Foreign key |
| OrderDate | Date the order was placed |

We also determine the appropriate relationships and ensure the design follows normalization principles.

**Key focus:** Defining the structure of the database independently of the specific database technology being used.

### 2.3 Physical Database Design

Physical database design focuses on how the logical database structure will be implemented in a specific Database Management System (DBMS), such as MySQL, PostgreSQL, or SQL Server.

At this stage, we determine:
- Appropriate SQL data types.
- Column sizes.
- Indexes.
- Storage considerations.
- Constraints and implementation details.
- Performance optimization strategies.

For example, we implement the Customers table using MySQL:

```sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE
);
```

Here, we have specified:
- `INT` for CustomerID.
- `VARCHAR(50)` for names.
- `VARCHAR(100)` for email addresses.
- A primary key constraint.
- A unique constraint on Email.

**Key focus:** Determining how the database will actually be stored and implemented.

### Summary: Types of Database Design

| Type | Main Focus | Output |
|---|---|---|
| Conceptual | Understanding business requirements and identifying entities and relationships. | Conceptual ERD |
| Logical | Defining tables, columns, keys, relationships and normalization. | Logical database model |
| Physical | Implementing the design using a specific DBMS. | Actual database structure |

---

## 3. Stages of Database Design

Database design follows a series of stages that help transform business requirements into a functional database.

### Stage 1: Requirements Gathering and Analysis

This is the first stage of database design.

Before creating a database, we need to understand what the organization wants to achieve and what information it needs to manage.

This involves gathering information from stakeholders, users, business processes, and existing systems.

For example, an online retail business may require a database that can:
- Register new customers.
- Store product information.
- Record customer orders.
- Track products purchased.
- Record payments.
- Generate sales reports.

We also need to understand the business rules.

For example:
- A customer can place multiple orders.
- Every order must belong to a registered customer.
- An order must contain at least one product.
- A product can appear in multiple orders.

**Output:** A clear understanding of the system requirements and business rules.

### Stage 2: Conceptual Database Design

At this stage, we identify the main entities and the relationships between them.

For our retail business, we identify:

**Entities:**
- Customers
- Products
- Orders
- OrderDetails

**Relationships:**
- Customers and Orders: One-to-Many.
- Orders and OrderDetails: One-to-Many.
- Products and OrderDetails: One-to-Many.

We then represent these entities and relationships using an Entity Relationship Diagram (ERD).

**Output:** A conceptual database model showing the entities and their relationships.

### Stage 3: Logical Database Design

At this stage, we translate the conceptual model into a structured relational database design.

We identify:

- Tables.
- Attributes.
- Primary keys.
- Foreign keys.
- Relationships.
- Data constraints.

We also apply normalization to minimize data redundancy and prevent insertion, update, and deletion anomalies.

For example, we define the Customers table as:

| Column | Key |
|---|---|
| CustomerID | Primary Key |
| FirstName | |
| LastName | |
| Email | |

And the Orders table as:

| Column | Key |
|---|---|
| OrderID | Primary Key |
| CustomerID | Foreign Key |
| OrderDate | |

**Output:** A detailed logical database model.

### Stage 4: Physical Database Design

At this stage, we translate the logical model into an implementation-specific database structure.

We determine:
- Data types.
- Column sizes.
- Constraints.
- Indexes.
- Storage requirements.

For example, we implement the Customers table in MySQL:

```sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE
);
```

We then create the remaining tables and establish their relationships using foreign keys.

**Output:** A physical database schema ready for implementation.

### Stage 5: Database Implementation

Once the database structure has been designed, we implement it using SQL.

This involves:
- Creating the database.
- Creating tables.
- Defining primary and foreign keys.
- Adding constraints.
- Inserting initial records.

Example:

```sql
CREATE DATABASE RetailStore;

USE RetailStore;

CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    FirstName VARCHAR(50) NOT NULL,
    LastName VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE
);
```

We repeat this process for the remaining tables.

**Output:** A working database structure.

### Stage 6: Testing and Validation

After implementing the database, we need to verify that it works as expected.

Testing involves checking:
- Whether records can be inserted successfully.
- Whether primary keys enforce uniqueness.
- Whether foreign keys maintain valid relationships.
- Whether constraints work correctly.
- Whether queries return the expected results.
- Whether the database handles invalid data appropriately.

For example, we should not be able to insert an order referencing a customer who does not exist.

**Output:** A tested and validated database.

### Stage 7: Deployment and Maintenance

After testing, the database can be deployed for use by the organization.

Deployment involves making the database available to the applications and users who need it.

Maintenance involves:
- Monitoring database performance.
- Managing backups.
- Applying security updates.
- Optimizing queries and indexes.
- Modifying the database as business requirements change.
- Managing user access and permissions.

**Output:** A functioning database that is maintained over time.

### Summary: Stages of Database Design

| Stage | What Happens? |
|---|---|
| 1. Requirements Gathering | Understand business needs and identify what data is required. |
| 2. Conceptual Design | Identify entities and relationships. |
| 3. Logical Design | Define tables, attributes, keys and normalization. |
| 4. Physical Design | Specify data types, constraints, indexes and storage details. |
| 5. Implementation | Create the database and tables using SQL. |
| 6. Testing and Validation | Verify the database structure and functionality. |
| 7. Deployment and Maintenance | Make the database available and manage it over time. |

**Important distinction:** Conceptual, logical, and physical design are the three levels of database design. Requirements gathering, implementation, testing, deployment, and maintenance are activities within the broader database development process.

---

## 4. Identifying Entities and Attributes

An entity is a real-world object, person, place, or concept about which we want to store information.

In relational databases, entities are usually represented as tables.

For our retail business:

| Entity | Description |
|---|---|
| Customers | Stores customer information. |
| Products | Stores product information. |
| Orders | Stores customer order information. |
| OrderDetails | Stores products included in each order. |

### Identifying Attributes

Attributes are the properties or characteristics that describe an entity.

They are represented as columns in a database table.

For example, the Customers entity may have:

- CustomerID
- FirstName
- LastName
- Email
- Phone

Example:

| CustomerID | FirstName | LastName | Email |
|---|---|---|---|
| 1 | John | Kamau | john@gmail.com |
| 2 | Mary | Wanjiku | mary@gmail.com |

CustomerID, FirstName, LastName, and Email are attributes of the Customers entity.

---

## 5. Identifying Primary Keys

A primary key is a column or combination of columns that uniquely identifies each record in a database table.

Characteristics of a primary key:
- Must contain unique values.
- Cannot contain NULL values.
- Uniquely identifies each record.
- Should remain stable over time.

Example:

```sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Email VARCHAR(100)
);
```

Here, CustomerID uniquely identifies each customer.

### Composite Primary Keys

A composite primary key consists of two or more columns that work together to uniquely identify a record.

Example:

```sql
CREATE TABLE OrderDetails (
    OrderID INT,
    ProductID INT,
    Quantity INT,
    PRIMARY KEY (OrderID, ProductID)
);
```

The combination of OrderID and ProductID identifies each product entry within an order.

---

## 6. Understanding Relationships Between Entities

Relationships describe how records in different tables are associated with one another.

There are three main types of relationships.

### 6.1 One-to-One (1:1)

One record in a table is associated with one record in another table, and vice versa.

Example: Employees and EmployeeProfiles.

```text
Employees (1) -------- (1) EmployeeProfiles
```

Each employee has one profile, and each profile belongs to one employee.

### 6.2 One-to-Many (1:M)

One record in a table can be associated with multiple records in another table.

Example: Customers and Orders.

```text
Customers (1) -------- (Many) Orders
```

One customer can place multiple orders, but each order belongs to one customer.

### 6.3 Many-to-Many (M:M)

Multiple records in one table can be associated with multiple records in another table.

Example: Orders and Products.

```text
Orders (Many) -------- (Many) Products
```

One order can contain multiple products, and one product can appear in multiple orders.

A junction table is used to implement this relationship.

```text
Orders (1) -------- (Many) OrderDetails
Products (1) ------ (Many) OrderDetails
```

---

## 7. Understanding Foreign Keys

A foreign key is a column or combination of columns in one table that references a primary key or qualifying unique key in another table.

Foreign keys establish relationships between tables and help maintain referential integrity.

Example:

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    FOREIGN KEY (CustomerID)
        REFERENCES Customers(CustomerID)
);
```

Here:
- OrderID is the primary key.
- CustomerID is the foreign key.
- CustomerID references the Customers table.

### Primary Key vs Foreign Key

| Primary Key | Foreign Key |
|---|---|
| Uniquely identifies a record. | Establishes relationships between tables. |
| Cannot contain NULL values. | Can contain NULL values unless restricted. |
| Must be unique. | Can contain duplicate values. |
| One primary key constraint per table. | A table can have multiple foreign keys. |

---

## 11. Database Design Best Practices

When designing a database:

1. Understand the business requirements before creating tables.
2. Identify all relevant entities and their attributes.
3. Assign appropriate primary keys.
4. Use foreign keys to establish relationships.
5. Choose suitable data types for each column.
6. Apply normalization to reduce unnecessary duplication.
7. Use constraints to maintain data integrity.
8. Use meaningful and consistent table and column names.
9. Avoid storing multiple unrelated values in one column.
10. Consider future system requirements and scalability.

---

## 12. Practice Exercise: Student Management Database

A school wants to develop a database to manage students, courses, instructors, and student enrollments.

The system should support the following requirements:

- Store student information, including names, email addresses, and phone numbers.
- Store course information, including course names and descriptions.
- Store instructor information.
- Allow instructors to teach multiple courses.
- Allow students to enroll in multiple courses.
- Track the enrollment date for each student in a course.

### Tasks

1. Identify the entities required for this database.
2. Identify at least four attributes for each entity.
3. Identify the primary key for each entity.
4. Identify the relationships between the entities.
5. Determine the cardinality of each relationship.
6. Identify any many-to-many relationships and determine how they should be implemented.
7. Draw an Entity Relationship Diagram (ERD).
8. Explain how normalization can be applied to the database.
9. Implement the database using MySQL.
10. Insert sample records into each table.

---

## 13. Summary

Database design is the process of planning how information will be organized, stored, and related within a database.

The three levels of database design are:

- **Conceptual Design:** Identifies entities and relationships.
- **Logical Design:** Defines tables, attributes, keys, and constraints.
- **Physical Design:** Specifies how the database will be implemented in a particular DBMS.

The broader database development process involves requirements gathering, design, implementation, testing, deployment, and maintenance.

A well-designed database provides a reliable foundation for storing, managing, retrieving, and analyzing data.