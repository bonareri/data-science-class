# 8. Database Normalization

## 8.1 Introduction to Normalization

Normalization is the process of organizing data in a relational database into well-structured tables to minimize unnecessary data duplication and improve data integrity.

It involves dividing large tables into smaller, related tables and establishing relationships between them.

The main objectives of normalization are to:

- Reduce data redundancy.
- Prevent data inconsistencies.
- Eliminate insertion, update, and deletion anomalies.
- Ensure that attributes are stored in the appropriate tables.
- Make databases easier to maintain.
- Improve the overall organization of data.

### Why Do We Need Normalization?

Consider a school that stores student enrollment information in one large table.

| StudentID | StudentName | CourseID | CourseName | Instructor |
|---|---|---|---|---|
| 101 | John Kamau | C01 | Python | Peter |
| 101 | John Kamau | C02 | SQL | Mary |
| 102 | Mary Wanjiku | C01 | Python | Peter |
| 103 | Peter Otieno | C03 | Data Analysis | James |
| 102 | Mary Wanjiku | C02 | SQL | Mary |

Notice that:
- John's name is repeated because he is enrolled in multiple courses.
- Python is repeated because multiple students are enrolled in it.
- The instructor's name is repeated for every student taking the same course.

As the number of students and courses increases, the amount of duplicated information also increases.

This can introduce several problems when managing the database.

### 8.2 Database Anomalies

Database anomalies are problems that occur when data is poorly organized or unnecessarily duplicated in a database.

There are three main types of anomalies.

#### A. Insertion Anomaly

An insertion anomaly occurs when we cannot insert certain information into a database without also inserting unrelated information.

**Example:**

Suppose the school introduces a new course called Machine Learning, but no student has enrolled in it yet.

In our existing table, course information is stored alongside student enrollment information.

How do we record the new course without having a student enrolled in it?

We may be forced to insert incomplete records or wait until a student enrolls.

This is an insertion anomaly.

#### B. Update Anomaly

An update anomaly occurs when the same information is stored in multiple records, meaning we have to update several records whenever that information changes.

**Example:**

Suppose Peter, who teaches Python, changes his name to Peter Mwangi.

Since his name appears in every record associated with the Python course, we have to update multiple records.

If we update only some records, the database will contain inconsistent information.

This is an update anomaly.

#### C. Deletion Anomaly

A deletion anomaly occurs when deleting one record unintentionally removes other important information.

**Example:**

Suppose Peter Otieno is the only student enrolled in Data Analysis.

If we delete Peter's enrollment record, we might also lose the only information we have about the Data Analysis course and its instructor.

This is a deletion anomaly.

### 8.3 Understanding Functional Dependencies

Before learning the different normal forms, it is important to understand functional dependencies.

A functional dependency describes a relationship where the value of one attribute determines the value of another attribute.

It is represented using an arrow:

\[
A \rightarrow B
\]

This means that attribute A determines attribute B.

In other words, if we know the value of A, we can uniquely determine the value of B.

**Example:**

Consider a Students table:

| StudentID | StudentName | Email |
|---|---|---|
| 101 | John Kamau | john@gmail.com |
| 102 | Mary Wanjiku | mary@gmail.com |
| 103 | Peter Otieno | peter@gmail.com |

StudentID uniquely identifies a student.

Therefore:

\[
StudentID \rightarrow StudentName
\]

\[
StudentID \rightarrow Email
\]

This means that knowing a StudentID allows us to determine the corresponding student's name and email address.

Similarly, in a Courses table:

\[
CourseID \rightarrow CourseName
\]

A CourseID determines the corresponding course name.

Functional dependencies help us identify which attributes belong together and how tables should be structured.

### 8.4 Understanding Keys Before Normalization

A key is an attribute or combination of attributes used to identify records in a table.

Some important key concepts include:

**1. Candidate Key**

A candidate key is a minimal attribute or combination of attributes that can uniquely identify each record in a table.

A table can have multiple candidate keys.

In a Students table, the following are candidate keys:
- StudentID
- AdmissionNumber
- Email
Each of these attributes can independently identify a student.

**2. Primary Key**

A primary key is the candidate key selected to uniquely identify records in a table.

In a Students table,
- StudentID is the primary key.
- AdmissionNumber and Email are alternative candidate keys.

**3. Composite Key**

A composite key consists of two or more attributes that work together to uniquely identify a record.

Consider an Enrollments table:

StudentID	| CourseID	| EnrollmentDate |	Grade

Neither StudentID nor CourseID can uniquely identify a record because:
- A student can enroll in multiple courses.
- A course can have multiple students.
However, the combination of StudentID and CourseID uniquely identifies each enrollment.

**4. Non-Key Attributes**

These are attributes that are not part of a candidate key.

Understanding these concepts is important because normalization examines how non-key attributes depend on keys.

---

## 8.5 First Normal Form (1NF)

First Normal Form is the first stage of database normalization.

A table is in First Normal Form if:

1. Each cell contains a single value for the attribute being stored.
2. There are no repeating groups or multiple values stored in one cell.
3. Each record can be uniquely identified.

The main objective of 1NF is to ensure that data is stored in a structured, atomic format.

### Example: A Table That Violates 1NF

Suppose a school stores student information and the courses each student is taking.

| StudentID | StudentName | Courses |
|---|---|---|
| 101 | John Kamau | Python, SQL |
| 102 | Mary Wanjiku | SQL, Data Analysis |
| 103 | Peter Otieno | Python |

The Courses column contains multiple values in a single cell.

This violates First Normal Form because each cell should contain a single value.

### Converting the Table into 1NF

We can restructure the table so that each student-course combination occupies a separate row.

| StudentID | StudentName | Course |
|---|---|---|
| 101 | John Kamau | Python |
| 101 | John Kamau | SQL |
| 102 | Mary Wanjiku | SQL |
| 102 | Mary Wanjiku | Data Analysis |
| 103 | Peter Otieno | Python |

Now:
- Each cell contains a single value.
- There are no multiple courses stored in one cell.
- Each student-course combination can be uniquely identified.

We can use StudentID and Course as a composite primary key, assuming each student can enroll in a particular course only once.

The table now satisfies 1NF.

**Important:** Achieving 1NF does not automatically mean that the database is fully normalized. We may still have duplicated information and other types of dependencies.

---

## 8.6 Second Normal Form (2NF)

Second Normal Form builds on First Normal Form.

A table is in Second Normal Form if:

1. It is already in First Normal Form.
2. Every non-key attribute depends on the entire candidate key, not just part of a composite key.

The main objective of 2NF is to eliminate partial dependencies.

### Understanding Partial Dependency

A partial dependency occurs when a non-key attribute depends on only part of a composite candidate key rather than the entire key.

Consider the following student enrollment table:

| StudentID | CourseID | StudentName | CourseName | Grade |
|---|---|---|---|---|
| 101 | C01 | John Kamau | Python | A |
| 101 | C02 | John Kamau | SQL | B |
| 102 | C01 | Mary Wanjiku | Python | A |
| 102 | C03 | Mary Wanjiku | Data Analysis | B |
| 103 | C02 | Peter Otieno | SQL | A |

Assume the combination of StudentID and CourseID uniquely identifies each enrollment record.

Therefore, our composite primary key is:

\[
(StudentID, CourseID)
\]

Now examine the dependencies.

**StudentID determines StudentName.**

\[
StudentID \rightarrow StudentName
\]

We do not need both StudentID and CourseID to determine the student's name.

**CourseID determines CourseName.**

\[
CourseID \rightarrow CourseName
\]

We do not need both StudentID and CourseID to determine the course name.

**StudentID and CourseID together determine Grade.**

\[
(StudentID, CourseID) \rightarrow Grade
\]

The grade belongs to a particular student's enrollment in a particular course.

### Identifying the Problem

| Attribute | Dependency |
|---|---|
| StudentName | Depends only on StudentID. |
| CourseName | Depends only on CourseID. |
| Grade | Depends on StudentID and CourseID together. |

StudentName and CourseName depend on only part of the composite primary key.

These are partial dependencies, meaning the table violates 2NF.

### Converting the Table into 2NF

To eliminate partial dependencies, we separate the information into three tables.

**1. Students Table**

| StudentID | StudentName |
|---|---|
| 101 | John Kamau |
| 102 | Mary Wanjiku |
| 103 | Peter Otieno |

Here:

\[
StudentID \rightarrow StudentName
\]

**2. Courses Table**

| CourseID | CourseName |
|---|---|
| C01 | Python |
| C02 | SQL |
| C03 | Data Analysis |

Here:

\[
CourseID \rightarrow CourseName
\]

**3. Enrollments Table**

| StudentID | CourseID | Grade |
|---|---|---|
| 101 | C01 | A |
| 101 | C02 | B |
| 102 | C01 | A |
| 102 | C03 | B |
| 103 | C02 | A |

Here:

\[
(StudentID, CourseID) \rightarrow Grade
\]

The Enrollments table uses StudentID and CourseID as a composite primary key.

Both columns are also foreign keys referencing the Students and Courses tables.

Now:
- Student information is stored in the Students table.
- Course information is stored in the Courses table.
- Enrollment information is stored in the Enrollments table.

All non-key attributes depend on the entire candidate key of their respective tables.

The tables now satisfy 2NF.

**Important:** Partial dependencies are relevant when a candidate key consists of multiple attributes. A table with only single-attribute candidate keys cannot have a partial dependency on part of such a key.

---

## 8.7 Third Normal Form (3NF)

Third Normal Form builds on Second Normal Form.

A table is in Third Normal Form if:

1. It is already in Second Normal Form.
2. It has no transitive dependencies of non-key attributes on candidate keys.

The main objective of 3NF is to eliminate transitive dependencies.

### Understanding Transitive Dependency

A transitive dependency occurs when a non-key attribute depends on another non-key attribute instead of depending directly on a candidate key.

Consider the following table:

**Courses**

| CourseID | CourseName | InstructorID | InstructorName |
|---|---|---|---|
| C01 | Python | I01 | Peter |
| C02 | SQL | I02 | Mary |
| C03 | Data Analysis | I03 | James |
| C04 | Machine Learning | I01 | Peter |

Assume CourseID is the primary key.

Examine the dependencies:

CourseID determines CourseName:

\[
CourseID \rightarrow CourseName
\]

CourseID determines InstructorID:

\[
CourseID \rightarrow InstructorID
\]

InstructorID determines InstructorName:

\[
InstructorID \rightarrow InstructorName
\]

This means InstructorName depends on CourseID through InstructorID.

The dependency can be represented as:

\[
CourseID \rightarrow InstructorID
\rightarrow InstructorName
\]

This is a transitive dependency.

### Identifying the Problem

InstructorName is stored repeatedly whenever the same instructor teaches multiple courses.

If Peter changes his name, we have to update multiple course records.

This creates an update anomaly.

The table therefore violates 3NF.

### Converting the Table into 3NF

We separate the information into two tables.

**1. Courses Table**

| CourseID | CourseName | InstructorID |
|---|---|---|
| C01 | Python | I01 |
| C02 | SQL | I02 |
| C03 | Data Analysis | I03 |
| C04 | Machine Learning | I01 |

**2. Instructors Table**

| InstructorID | InstructorName |
|---|---|
| I01 | Peter |
| I02 | Mary |
| I03 | James |

Now:
- Course information is stored in the Courses table.
- Instructor information is stored in the Instructors table.
- InstructorID connects the two tables.

The dependency in the Courses table is now:

\[
CourseID \rightarrow CourseName, InstructorID
\]

And in the Instructors table:

\[
InstructorID \rightarrow InstructorName
\]

There is no longer a transitive dependency within either table.

The design now satisfies 3NF.

---

## 8.8 Summary of Normal Forms

| Normal Form | Main Requirement | Problem Eliminated |
|---|---|---|
| 1NF | Each cell contains a single value; no repeating groups. | Non-atomic values and repeating groups. |
| 2NF | Must be in 1NF, and every non-key attribute must depend on the entire candidate key. | Partial dependencies. |
| 3NF | Must be in 2NF, and non-key attributes must not depend transitively on candidate keys. | Transitive dependencies. |

### How Normalization Progresses

Normalization is a step-by-step process.

<CodeBlock language="mermaid" editable>
flowchart TD
    A["Unnormalized Data"] --> B["First Normal Form (1NF)"]
    B --> C["Second Normal Form (2NF)"]
    C --> D["Third Normal Form (3NF)"]
    A1["Remove repeating groups and multiple values"] --- B
    B1["Remove partial dependencies"] --- C
    C1["Remove transitive dependencies"] --- D
</CodeBlock>

Remember:

- First Normal Form focuses on how values are stored.
- Second Normal Form focuses on how attributes depend on composite keys.
- Third Normal Form focuses on how non-key attributes depend on other non-key attributes.

### Important Considerations

1. A table must satisfy 1NF before it can satisfy 2NF.
2. A table must satisfy 2NF before it can satisfy 3NF.
3. Normalization does not mean creating as many tables as possible. Each table should represent a meaningful entity or relationship.
4. Not every table needs to have a composite primary key.
5. Normalization should be guided by the business rules and functional dependencies.

---

# 9. Entity Relationship Diagrams (ERDs)

## 9.1 Introduction to ERDs

An Entity Relationship Diagram (ERD) is a visual representation of the structure of a database.

It shows the entities in a database, their attributes, and how the entities relate to one another.

ERDs are used during database design to help us understand and plan the structure of a database before implementing it using SQL.

Instead of immediately creating tables, we first visualize the data and relationships.

### Why Are ERDs Important?

ERDs help us to:

- Identify the entities required in a database.
- Identify the attributes associated with each entity.
- Determine primary and foreign keys.
- Understand relationships between tables.
- Identify one-to-one, one-to-many, and many-to-many relationships.
- Detect potential design problems before implementation.
- Communicate database structures clearly to developers and other stakeholders.

## 9.2 Components of an ERD

An ERD consists of several components.

### A. Entities

An entity represents a real-world object, person, place, or concept about which we want to store information.

Entities are usually represented as rectangles in an ERD.

Examples:
- Customers
- Products
- Orders
- Employees
- Departments
- Students
- Courses

Each entity usually becomes a table when implementing a relational database.

### B. Attributes

Attributes describe the properties or characteristics of an entity.

They are represented as columns in relational database tables.

For example, a Customers entity may have:

- CustomerID
- FirstName
- LastName
- Email
- Phone

In a traditional Chen notation ERD, attributes are represented using ovals connected to their entities.

In crow's foot notation, attributes are usually listed inside the entity rectangle.

### C. Primary Keys

A primary key is an attribute or combination of attributes that uniquely identifies each record in an entity.

For example:

**Customers**

| CustomerID | FirstName | LastName |
|---|---|---|
| 1 | John | Kamau |
| 2 | Mary | Wanjiku |

CustomerID uniquely identifies each customer.

In an ERD, primary keys are marked with `PK` or underlined, depending on the notation used.

### D. Foreign Keys

A foreign key is an attribute in one table that references a primary key or qualifying unique key in another table.

Foreign keys establish relationships between entities.

For example:

**Customers**

| CustomerID (PK) | FirstName |
|---|---|
| 1 | John |
| 2 | Mary |

**Orders**

| OrderID (PK) | CustomerID (FK) |
|---|---|
| 101 | 1 |
| 102 | 2 |
| 103 | 1 |

CustomerID in Orders references CustomerID in Customers.

### E. Relationships

Relationships describe how two or more entities are associated with one another.

For example:
- A customer places orders.
- An employee belongs to a department.
- A student enrolls in courses.
- An order contains products.

Relationships are represented by connecting lines between entities.

### F. Cardinality

Cardinality describes the number of records in one entity that can be associated with records in another entity.

The three main relationship types are:

1. One-to-One (1:1)
2. One-to-Many (1:M)
3. Many-to-Many (M:M)

---

## 9.3 Types of Relationships in ERDs

### A. One-to-One Relationship (1:1)

A one-to-one relationship occurs when one record in an entity is associated with exactly one record in another entity, and vice versa.

**Example: Employees and EmployeeProfiles**

Suppose each employee has one profile, and each profile belongs to one employee.

```text
+-------------+          +------------------+
|  Employees  |          | EmployeeProfiles |
+-------------+          +------------------+
| PK EmployeeID| 1 ---- 1| PK ProfileID     |
| EmployeeName|          | FK EmployeeID    |
+-------------+          | Address          |
                         +------------------+
```

EmployeeID in EmployeeProfiles references EmployeeID in Employees.

A UNIQUE constraint on the foreign key ensures that an employee cannot have multiple profiles.

**Real-world examples:**
- Person and passport record.
- Employee and employee profile.
- User and user settings.

### B. One-to-Many Relationship (1:M)

A one-to-many relationship occurs when one record in an entity can be associated with multiple records in another entity.

However, each record in the second entity is associated with only one record in the first entity.

**Example: Customers and Orders**

A customer can place multiple orders, but each order belongs to one customer.

```text
+-------------+          +-------------+
|  Customers  |          |    Orders   |
+-------------+          +-------------+
| PK CustomerID| 1 -----<| PK OrderID  |
| CustomerName|          | FK CustomerID|
| Email       |          | OrderDate   |
+-------------+          +-------------+
```

The crow's foot represents the many side.

CustomerID is stored as a foreign key in the Orders table.

**Real-world examples:**
- One department has many employees.
- One customer places many orders.
- One instructor teaches many courses.

### C. Many-to-Many Relationship (M:M)

A many-to-many relationship occurs when multiple records in one entity can be associated with multiple records in another entity.

**Example: Students and Courses**

- One student can enroll in multiple courses.
- One course can have multiple students.

```text
+----------+          +----------+
| Students |          | Courses  |
+----------+          +----------+
| PK StudentID        | PK CourseID
| StudentName         | CourseName
+----------+          +----------+
      |                    |
      | 1                  | 1
      |                    |
      | Many               | Many
      +------ Enrollments--+
```

In relational databases, we cannot directly implement a many-to-many relationship using only the two original tables.

Instead, we introduce an intermediate table called a junction table or associative entity.

**Enrollments**

| StudentID (PK, FK) | CourseID (PK, FK) | EnrollmentDate |
|---|---|---|
| 101 | C01 | 2026-12-01 |
| 101 | C02 | 2026-12-02 |
| 102 | C01 | 2026-12-03 |

The Enrollments table resolves the many-to-many relationship into two one-to-many relationships.

```text
Students (1) ---- (Many) Enrollments
Courses  (1) ---- (Many) Enrollments
```

**Real-world examples:**
- Students enroll in courses.
- Doctors treat patients.
- Orders contain products.
- Authors write books, where books can also have multiple authors.

---

## 9.4 Understanding Cardinality and Optionality

When reading ERDs, it is important to understand both cardinality and optionality.

**Cardinality** tells us the maximum number of records that can participate in a relationship.

**Optionality** tells us whether participation in a relationship is mandatory or optional.

In crow's foot notation, the common symbols are:

| Symbol | Meaning |
|---|---|
| `|` | Exactly one |
| `O` | Zero (optional) |
| Crow's foot | Many |

These symbols can be combined to represent different relationship rules.

| Notation | Meaning |
|---|---|
| `||` | Exactly one |
| `O|` | Zero or one |
| `|<` | One or many |
| `O<` | Zero or many |

For example, consider Customers and Orders.

A customer may have zero or many orders, while each order must belong to exactly one customer.

This can be expressed as:

- Customer to Orders: Zero or many.
- Order to Customer: Exactly one.

This distinction helps us define business rules correctly.

---

## 9.5 Types of ERD Notations

There are different ways of representing entities, attributes, and relationships in an ERD.

Two commonly used approaches are:

### A. Chen Notation

Chen notation represents:
- Entities using rectangles.
- Attributes using ovals.
- Relationships using diamonds.
- Primary key attributes using underlining.

For example:

```text
                 (FirstName)
                      |
(CustomerID) --- [CUSTOMER] --- (Email)
                      |
                      |
                 < PLACES >
                      |
                      |
                   [ORDER]
                      |
                  (OrderID)
```

This notation is useful when explaining conceptual database design because it clearly separates entities, attributes, and relationships.

### B. Crow's Foot Notation

Crow's foot notation represents entities using boxes containing their attributes.

Relationships are represented using connecting lines with symbols that indicate cardinality and optionality.

For example:

```text
+------------------+       +------------------+
|     CUSTOMER     |       |       ORDER      |
+------------------+       +------------------+
| PK CustomerID    | 1   O< | PK OrderID       |
| FirstName        |-------| FK CustomerID    |
| LastName         |       | OrderDate        |
+------------------+       +------------------+
```

This notation is widely used when designing relational databases because it makes primary keys, foreign keys, and relationships easy to identify.

---

## 9.6 Steps for Creating an ERD

When designing an ERD, follow these steps:

### Step 1: Understand the Requirements

Read the business requirements carefully to understand what information needs to be stored.

Example:

A school needs a system to manage students, courses, instructors, and enrollments.

### Step 2: Identify the Entities

Identify the main objects about which the system needs to store information.

For the school system:

- Students
- Courses
- Instructors
- Enrollments

### Step 3: Identify the Attributes

Determine the information that needs to be stored for each entity.

For example:

Students:
- StudentID
- FirstName
- LastName
- Email

Courses:
- CourseID
- CourseName
- Description

Instructors:
- InstructorID
- InstructorName
- Email

Enrollments:
- StudentID
- CourseID
- EnrollmentDate

### Step 4: Identify Primary Keys

Determine which attributes uniquely identify records in each entity.

For example:
- StudentID identifies students.
- CourseID identifies courses.
- InstructorID identifies instructors.

### Step 5: Identify Relationships

Determine how the entities are connected.

For example:
- Students enroll in courses.
- Instructors teach courses.

### Step 6: Determine Cardinality and Optionality

Identify whether the relationships are one-to-one, one-to-many, or many-to-many.

Also determine whether participation is mandatory or optional.

### Step 7: Resolve Many-to-Many Relationships

Introduce junction tables wherever necessary.

For example, the many-to-many relationship between Students and Courses is resolved using Enrollments.

### Step 8: Draw and Validate the ERD

Draw the entities, attributes, keys, and relationships.

Review the diagram against the business requirements to ensure that it accurately represents the system.

---

## 9.7 Complete ERD Example: Student Management System

Suppose a school wants to build a database to manage students, courses, instructors, and enrollments.

The requirements are:

- Each student has a unique student ID.
- Each course has a unique course ID.
- Each instructor has a unique instructor ID.
- Students can enroll in multiple courses.
- Each course can have multiple students.
- Each course is assigned to one instructor.
- An instructor can teach multiple courses.
- The school needs to record the enrollment date.

### Identifying the Entities

We identify four entities:

1. Students
2. Courses
3. Instructors
4. Enrollments

### Identifying Relationships

| Relationship | Cardinality |
|---|---|
| Students to Enrollments | One-to-Many |
| Courses to Enrollments | One-to-Many |
| Instructors to Courses | One-to-Many |

### ERD

```text
+------------------+
|    INSTRUCTORS   |
+------------------+
| PK InstructorID  |
| InstructorName   |
| Email            |
+------------------+
         |
         | 1
         |
         | Many
+------------------+
|     COURSES      |
+------------------+
| PK CourseID      |
| CourseName       |
| FK InstructorID  |
+------------------+
         |
         | 1
         |
         | Many
+------------------+
|   ENROLLMENTS    |
+------------------+
| PK, FK StudentID |
| PK, FK CourseID  |
| EnrollmentDate   |
+------------------+
         |
         | Many
         |
         | 1
+------------------+
|     STUDENTS     |
+------------------+
| PK StudentID     |
| FirstName        |
| LastName         |
| Email            |
+------------------+
```

The Enrollments table acts as a junction table between Students and Courses.

### What Have We Achieved?

The ERD shows:
- The entities required by the school.
- The attributes associated with each entity.
- The primary keys.
- The foreign keys.
- The relationships between entities.
- The cardinality of each relationship.

Once the ERD is complete, we can translate it into SQL tables.

---

## 9.8 ERD vs Database Tables

An ERD is a visual representation of the database structure, while database tables are the actual structures used to store records.

| ERD Concept | Database Implementation |
|---|---|
| Entity | Table |
| Attribute | Column |
| Entity instance | Row or record |
| Primary key | Primary key constraint |
| Relationship | Foreign key relationship |
| Many-to-many relationship | Junction table |
| Cardinality | Relationship constraints and business rules |

An ERD is therefore a planning tool that helps us understand the database before implementation.

---

## 9.9 Practice Exercise: Design an ERD

A hospital wants to develop a database to manage patients, doctors, appointments, and prescriptions.

The system should support the following requirements:

- Store patient information, including patient names, phone numbers, and email addresses.
- Store doctor information, including names and specializations.
- Allow patients to book multiple appointments.
- Allow doctors to attend to multiple patients.
- Each appointment must be associated with one patient and one doctor.
- Store prescription information associated with appointments.

### Tasks

1. Identify all the entities required.
2. Identify at least four attributes for each entity.
3. Identify the primary key for each entity.
4. Identify the relationships between entities.
5. Determine the cardinality of each relationship.
6. Identify whether any many-to-many relationships exist.
7. Determine whether junction tables are necessary.
8. Draw an ERD using crow's foot notation.
9. Explain how the ERD can be translated into relational database tables.

---

## 9.10 Summary: Entity Relationship Diagrams

An ERD is an important database design tool used to visualize the structure of a relational database.

The key components include:

| Component | Description |
|---|---|
| Entity | An object or concept about which data is stored. |
| Attribute | A property that describes an entity. |
| Primary Key | Uniquely identifies an entity record. |
| Foreign Key | Connects related entities. |
| Relationship | Shows how entities are associated. |
| Cardinality | Defines how many records can participate in a relationship. |
| Junction Table | Resolves many-to-many relationships. |

ERDs help us plan and validate database structures before writing SQL code.

