# SQL Transactions

## 1. Introduction to Transactions

A **transaction** is a sequence of one or more SQL operations that are executed as a single unit of work.

A transaction ensures that a group of database operations is treated as one complete task. Either all the operations are successfully completed, or none of them are applied.

Transactions are important when performing operations that involve multiple changes to related records.

### Example: Bank Transfer

Suppose a customer wants to transfer KSh 5,000 from Account A to Account B.

The transfer involves two operations:

1. Deduct KSh 5,000 from Account A.
2. Add KSh 5,000 to Account B.

Both operations must succeed for the transfer to be considered complete.

If the money is deducted from Account A but the system fails before adding it to Account B, the database would have incorrect account balances.

A transaction ensures that if one operation fails, the database can undo the changes made during the transaction.

---

## 2. Why Are Transactions Important?

Transactions help maintain the accuracy, consistency, and reliability of data.

Some reasons why transactions are important include:

- **Maintaining data consistency:** Ensures that database records remain accurate after operations are performed.
- **Preventing incomplete operations:** Ensures that related operations are completed together.
- **Handling errors:** Allows changes to be reversed when an operation fails.
- **Supporting concurrent users:** Helps manage situations where multiple users access and modify the database simultaneously.
- **Protecting important records:** Prevents partial updates from leaving the database in an incorrect state.

---

## 3. The ACID Properties of Transactions

Database transactions follow four important properties known as **ACID**.

ACID stands for:

1. Atomicity
2. Consistency
3. Isolation
4. Durability

### 3.1 Atomicity

Atomicity means that a transaction is treated as a single unit of work.

Either all operations in the transaction are completed successfully, or none of them are applied.

**Example:**

During a bank transfer:

- KSh 5,000 is deducted from Account A.
- KSh 5,000 is added to Account B.

If the second operation fails, the first operation must also be reversed.

This prevents money from being deducted without being received by the other account.

### 3.2 Consistency

Consistency ensures that a transaction moves the database from one valid state to another valid state.

All database rules and constraints must remain satisfied after the transaction is completed.

**Example:**

Suppose a bank requires that an account balance cannot be negative.

If an account has KSh 3,000, a transaction attempting to withdraw KSh 5,000 should not be allowed.

The transaction must respect the database rules and prevent invalid account balances.

### 3.3 Isolation

Isolation ensures that concurrent transactions do not interfere with one another in a way that produces incorrect results.

When multiple users perform transactions at the same time, the database manages their execution to protect data accuracy.

**Example:**

Suppose two users attempt to withdraw money from the same account at almost the same time.

Isolation helps prevent both transactions from incorrectly using the same initial account balance and allowing withdrawals that exceed the available funds.

### 3.4 Durability

Durability ensures that once a transaction has been successfully committed, its changes are permanently saved.

Even if the database server crashes immediately afterward, the committed changes should not be lost, assuming the database's storage and recovery mechanisms are functioning correctly.

**Example:**

After a bank transfer is successfully completed, the updated account balances should remain saved even if the application is restarted.

### Summary of ACID Properties

| Property | Meaning |
|---|---|
| Atomicity | All operations succeed, or none are applied. |
| Consistency | The database moves from one valid state to another. |
| Isolation | Concurrent transactions do not interfere incorrectly. |
| Durability | Committed changes are permanently saved. |

---

## 4. Transaction Control Statements

SQL provides transaction control statements that allow us to manage transactions.

The main statements include:

1. `START TRANSACTION`
2. `COMMIT`
3. `ROLLBACK`
4. `SAVEPOINT`
5. `ROLLBACK TO SAVEPOINT`

### 4.1 START TRANSACTION

The `START TRANSACTION` statement begins a new transaction.

**Syntax:**

```sql
START TRANSACTION;
```

Once a transaction starts, we can execute multiple SQL statements as part of that transaction.

### 4.2 COMMIT

The `COMMIT` statement permanently saves all changes made during the current transaction.

**Syntax:**

```sql
COMMIT;
```

Once a transaction is committed, its changes cannot be undone using `ROLLBACK`.

### 4.3 ROLLBACK

The `ROLLBACK` statement reverses changes made during the current transaction that have not yet been committed.

**Syntax:**

```sql
ROLLBACK;
```

This is useful when an operation fails or when we discover that the changes made were incorrect.

### 4.4 SAVEPOINT

A `SAVEPOINT` creates a named point within a transaction.

It allows us to roll back part of a transaction without reversing all the operations performed.

**Syntax:**

```sql
SAVEPOINT savepoint_name;
```

### 4.5 ROLLBACK TO SAVEPOINT

The `ROLLBACK TO SAVEPOINT` statement reverses changes made after a specified savepoint while preserving changes made before that savepoint.

**Syntax:**

```sql
ROLLBACK TO SAVEPOINT savepoint_name;
```

The transaction remains active, allowing us to continue executing SQL statements.

---

## 5. Practical Examples of SQL Transactions

We will use a simple banking database to demonstrate how transactions work.

### Example 1: Creating the Accounts Table

```sql
CREATE DATABASE banking_system;

USE banking_system;

CREATE TABLE Accounts (
    AccountID INT PRIMARY KEY,
    AccountHolder VARCHAR(100),
    Balance DECIMAL(10, 2) NOT NULL
);

INSERT INTO Accounts (AccountID, AccountHolder, Balance)
VALUES
(1, 'Alice', 20000.00),
(2, 'Brian', 15000.00),
(3, 'Carol', 10000.00);
```

To view the account balances:

```sql
SELECT * FROM Accounts;
```

Expected output:

| AccountID | AccountHolder | Balance |
|---|---|---:|
| 1 | Alice | 20000.00 |
| 2 | Brian | 15000.00 |
| 3 | Carol | 10000.00 |

### Example 2: Performing a Bank Transfer Using COMMIT

Suppose Alice wants to transfer KSh 5,000 to Brian.

We need to:
1. Deduct KSh 5,000 from Alice's account.
2. Add KSh 5,000 to Brian's account.
3. Commit the transaction to save the changes.

```sql
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 5000
WHERE AccountID = 1;

UPDATE Accounts
SET Balance = Balance + 5000
WHERE AccountID = 2;

COMMIT;
```

To verify the changes:

```sql
SELECT * FROM Accounts;
```

Expected output:

| AccountID | AccountHolder | Balance |
|---|---|---:|
| 1 | Alice | 15000.00 |
| 2 | Brian | 20000.00 |
| 3 | Carol | 10000.00 |

Both operations have been successfully saved.

### Example 3: Reversing Changes Using ROLLBACK

Suppose we start another transfer but realize that we entered the wrong amount.

Instead of saving the changes, we can reverse them using `ROLLBACK`.

```sql
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 3000
WHERE AccountID = 1;

UPDATE Accounts
SET Balance = Balance + 3000
WHERE AccountID = 2;

ROLLBACK;
```

Now check the account balances:

```sql
SELECT * FROM Accounts;
```

The balances remain unchanged from the previous committed transaction:

| AccountID | AccountHolder | Balance |
|---|---|---:|
| 1 | Alice | 15000.00 |
| 2 | Brian | 20000.00 |
| 3 | Carol | 10000.00 |

The changes were reversed because the transaction was rolled back instead of committed.

### Example 4: Using SAVEPOINT

Suppose we want to perform three operations within one transaction:

1. Deduct KSh 2,000 from Alice's account.
2. Add KSh 2,000 to Brian's account.
3. Add KSh 1,000 to Carol's account.

However, we later decide that the third operation should not be applied.

We can use a savepoint to reverse only the third operation.

```sql
START TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 2000
WHERE AccountID = 1;

UPDATE Accounts
SET Balance = Balance + 2000
WHERE AccountID = 2;

SAVEPOINT transfer_completed;

UPDATE Accounts
SET Balance = Balance + 1000
WHERE AccountID = 3;

ROLLBACK TO SAVEPOINT transfer_completed;

COMMIT;
```

**What happens?**

- Alice's balance is reduced by KSh 2,000.
- Brian's balance is increased by KSh 2,000.
- Carol's balance is not changed because the third operation was rolled back.
- The remaining changes are saved using `COMMIT`.

This demonstrates how savepoints allow us to reverse specific operations without cancelling the entire transaction.

---

## 6. Autocommit in MySQL

MySQL uses a setting called `autocommit` to determine whether individual SQL statements are automatically committed.

By default, MySQL has autocommit enabled.

This means that each successful statement is automatically committed when it executes outside an explicitly started transaction.

To check the current autocommit setting:

```sql
SELECT @@autocommit;
```

A result of `1` means autocommit is enabled, while `0` means it is disabled.

To disable autocommit:

```sql
SET autocommit = 0;
```

To enable it again:

```sql
SET autocommit = 1;
```

**Important:** When autocommit is disabled, changes made outside an explicit transaction remain uncommitted until they are committed or rolled back. Starting an explicit transaction with `START TRANSACTION` is still a good way to clearly define a unit of work.

---

## 7. Important Considerations When Using Transactions

When working with SQL transactions, keep the following in mind:

1. Use transactions when multiple operations must succeed or fail together.
2. Always check that the operations have produced the expected results before committing.
3. Use `ROLLBACK` when you need to reverse uncommitted changes.
4. Use savepoints when you need to reverse only part of a transaction.
5. Keep transactions as short as reasonably possible to reduce locking and interference between concurrent users.
6. Make sure the tables support transactions. In MySQL, use a transactional storage engine such as InnoDB.

**Note:** Transactions do not work the same way for every SQL statement. Some statements, including many DDL statements such as `CREATE TABLE`, `ALTER TABLE`, and `DROP TABLE`, cause implicit commits in MySQL. Therefore, focus transaction practice on data manipulation statements such as `INSERT`, `UPDATE`, and `DELETE`.

---

## 8. Practice Exercises

Use the `banking_system` database and the `Accounts` table to complete the following exercises.

**Exercise 1: Basic Transaction**

Write a transaction that:
- Deducts KSh 1,500 from Brian's account.
- Adds KSh 1,500 to Carol's account.
- Saves the changes using `COMMIT`.

**Exercise 2: Rolling Back a Transaction**

Write a transaction that:
- Deducts KSh 2,000 from Alice's account.
- Adds KSh 2,000 to Carol's account.
- Reverses all the changes using `ROLLBACK`.

**Exercise 3: Using Savepoints**

Write a transaction that:
- Deducts KSh 1,000 from Alice's account.
- Creates a savepoint.
- Adds KSh 1,000 to Brian's account.
- Adds KSh 500 to Carol's account.
- Rolls back to the savepoint.
- Commits the remaining changes.

**Exercise 4: Understanding ACID**

Explain how each of the four ACID properties helps protect the accuracy and reliability of the bank transfer example.

**Exercise 5: Error Prevention**

Suppose Alice has KSh 1,000 in her account. A transaction attempts to deduct KSh 2,000 from her account and transfer it to Brian.

Explain why transactions alone are not enough to prevent this invalid withdrawal. What additional database constraint or application-level check could be used to prevent a negative balance?