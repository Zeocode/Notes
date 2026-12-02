# SQL Notes — W3Schools Left Panel (up to Hosting)
> Source: https://www.w3schools.com/sql/default.asp

---

## Table of Contents

### SQL Tutorial
1. [SQL Intro](#1-sql-intro)
2. [SQL Syntax](#2-sql-syntax)
3. [SQL Select](#3-sql-select)
4. [SQL Select Distinct](#4-sql-select-distinct)
5. [SQL Where](#5-sql-where)
6. [SQL Order By](#6-sql-order-by)
7. [SQL And](#7-sql-and)
8. [SQL Or](#8-sql-or)
9. [SQL Not](#9-sql-not)
10. [SQL Insert Into](#10-sql-insert-into)
11. [SQL Null Values](#11-sql-null-values)
12. [SQL Update](#12-sql-update)
13. [SQL Delete](#13-sql-delete)
14. [SQL Select Top](#14-sql-select-top)
15. [SQL Aggregate Functions](#15-sql-aggregate-functions)
16. [SQL Min() and Max()](#16-sql-min-and-max)
17. [SQL Count()](#17-sql-count)
18. [SQL Sum()](#18-sql-sum)
19. [SQL Avg()](#19-sql-avg)
20. [SQL Like](#20-sql-like)
21. [SQL Wildcards](#21-sql-wildcards)
22. [SQL In](#22-sql-in)
23. [SQL Between](#23-sql-between)
24. [SQL Aliases](#24-sql-aliases)
25. [SQL Joins](#25-sql-joins)
26. [SQL Inner Join](#26-sql-inner-join)
27. [SQL Left Join](#27-sql-left-join)
28. [SQL Right Join](#28-sql-right-join)
29. [SQL Full Join](#29-sql-full-join)
30. [SQL Self Join](#30-sql-self-join)
31. [SQL Union](#31-sql-union)
32. [SQL Union All](#32-sql-union-all)
33. [SQL Group By](#33-sql-group-by)
34. [SQL Having](#34-sql-having)
35. [SQL Exists](#35-sql-exists)
36. [SQL Any](#36-sql-any)
37. [SQL All](#37-sql-all)
38. [SQL Select Into](#38-sql-select-into)
39. [SQL Insert Into Select](#39-sql-insert-into-select)
40. [SQL Case](#40-sql-case)
41. [SQL Null Functions](#41-sql-null-functions)
42. [SQL Stored Procedures](#42-sql-stored-procedures)
43. [SQL Comments](#43-sql-comments)
44. [SQL Operators](#44-sql-operators)

### SQL Database
45. [SQL Create DB](#45-sql-create-db)
46. [SQL Drop DB](#46-sql-drop-db)
47. [SQL Backup DB](#47-sql-backup-db)
48. [SQL Create Table](#48-sql-create-table)
49. [SQL Drop Table](#49-sql-drop-table)
50. [SQL Alter Table](#50-sql-alter-table)
51. [SQL Constraints](#51-sql-constraints)
52. [SQL Not Null](#52-sql-not-null)
53. [SQL Unique](#53-sql-unique)
54. [SQL Primary Key](#54-sql-primary-key)
55. [SQL Foreign Key](#55-sql-foreign-key)
56. [SQL Check](#56-sql-check)
57. [SQL Default](#57-sql-default)
58. [SQL Index](#58-sql-index)
59. [SQL Auto Increment](#59-sql-auto-increment)
60. [SQL Dates](#60-sql-dates)
61. [SQL Views](#61-sql-views)
62. [SQL Injection](#62-sql-injection)
63. [SQL Hosting](#63-sql-hosting)

### SQL Window / Ranking Functions
64. [ROW_NUMBER()](#64-row_number)
65. [RANK()](#65-rank)
66. [DENSE_RANK()](#66-dense_rank)

---

# SQL Tutorial

---

## 1. SQL Intro

**SQL** (Structured Query Language) is the standard language for accessing and manipulating relational databases.

- SQL stands for **Structured Query Language**
- SQL lets you access and manipulate databases
- SQL became an ISO standard in 1987
- Works with: MySQL, SQL Server, MS Access, Oracle, Sybase, Informix, Postgres, and more

### What SQL Can Do
- Execute queries against a database
- Retrieve data from a database (`SELECT`)
- Insert records (`INSERT INTO`)
- Update records (`UPDATE`)
- Delete records (`DELETE`)
- Create new databases and tables
- Create stored procedures and views
- Set permissions on tables, procedures, and views

---

## 2. SQL Syntax

SQL statements are composed of keywords and are **not case-sensitive** (`SELECT` = `select`).

### Basic Syntax Rules
- Statements end with a semicolon `;` (required for some systems)
- Keywords are conventionally written in **UPPERCASE**
- String values use **single quotes** `'value'`
- Table and column names are case-insensitive (varies by RDBMS)

### Most Important SQL Commands
| Command | Description |
|---|---|
| `SELECT` | Extracts data from a database |
| `UPDATE` | Updates data in a database |
| `DELETE` | Deletes data from a database |
| `INSERT INTO` | Inserts new data |
| `CREATE DATABASE` | Creates a new database |
| `ALTER DATABASE` | Modifies a database |
| `CREATE TABLE` | Creates a new table |
| `ALTER TABLE` | Modifies a table |
| `DROP TABLE` | Deletes a table |
| `CREATE INDEX` | Creates an index |
| `DROP INDEX` | Deletes an index |

---

## 3. SQL Select

Used to select data from a database. The result is stored in a result-set.

```sql
SELECT column1, column2 FROM table_name;

-- Select ALL columns
SELECT * FROM table_name;
```

---

## 4. SQL Select Distinct

Returns only distinct (different) values — removes duplicates.

```sql
SELECT DISTINCT column1 FROM table_name;

-- Count distinct values
SELECT COUNT(DISTINCT column1) FROM table_name;
```

---

## 5. SQL Where

Used to filter records; only returns rows that satisfy the condition.

```sql
SELECT * FROM table_name WHERE condition;

-- Examples
SELECT * FROM Customers WHERE Country = 'Mexico';
SELECT * FROM Customers WHERE CustomerID = 1;
```

### Operators in WHERE
| Operator | Description |
|---|---|
| `=` | Equal |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `<>` or `!=` | Not equal |
| `BETWEEN` | Between a range |
| `LIKE` | Search for a pattern |
| `IN` | Match any in a list |

---

## 6. SQL Order By

Sorts the result-set in ascending or descending order.

```sql
SELECT * FROM table_name ORDER BY column1 ASC;
SELECT * FROM table_name ORDER BY column1 DESC;

-- Sort by multiple columns
SELECT * FROM Customers ORDER BY Country ASC, CustomerName DESC;
```

- `ASC` — ascending (default)
- `DESC` — descending

---

## 7. SQL And

Combines multiple conditions — ALL conditions must be true.

```sql
SELECT * FROM Customers WHERE Country = 'Spain' AND CustomerName LIKE 'G%';
```

---

## 8. SQL Or

Combines conditions — at least ONE condition must be true.

```sql
SELECT * FROM Customers WHERE Country = 'Germany' OR Country = 'Spain';
```

---

## 9. SQL Not

Returns rows where the condition is NOT true.

```sql
SELECT * FROM Customers WHERE NOT Country = 'Spain';
SELECT * FROM Customers WHERE CustomerName NOT LIKE 'A%';
```

---

## 10. SQL Insert Into

Used to insert new records into a table.

```sql
-- Specify both columns and values
INSERT INTO table_name (column1, column2) VALUES (value1, value2);

-- Insert into all columns (values must match column order)
INSERT INTO table_name VALUES (value1, value2, value3);

-- Insert multiple rows
INSERT INTO Customers (CustomerName, City) VALUES
  ('Cardinal', 'Stavanger'),
  ('Greasy Burger', 'Bergen');
```

---

## 11. SQL Null Values

A field with no value is `NULL` — it is different from zero or empty string.

```sql
-- Test for NULL
SELECT * FROM table_name WHERE column IS NULL;
SELECT * FROM table_name WHERE column IS NOT NULL;
```

> **Note:** You cannot use `= NULL` — always use `IS NULL` or `IS NOT NULL`.

---

## 12. SQL Update

Used to modify existing records in a table.

```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;

-- Example
UPDATE Customers SET ContactName = 'Alfred Schmidt', City = 'Frankfurt' WHERE CustomerID = 1;
```

> ⚠️ **Warning:** Omitting the `WHERE` clause updates ALL rows.

---

## 13. SQL Delete

Used to delete existing records in a table.

```sql
DELETE FROM table_name WHERE condition;

-- Delete all records (keeps table structure)
DELETE FROM table_name;
```

> ⚠️ **Warning:** Without `WHERE`, all records are deleted.

---

## 14. SQL Select Top

Used to specify the number of records to return. Useful on large tables.

```sql
-- SQL Server / MS Access
SELECT TOP 3 * FROM Customers;
SELECT TOP 50 PERCENT * FROM Customers;

-- MySQL
SELECT * FROM Customers LIMIT 3;

-- Oracle
SELECT * FROM Customers FETCH FIRST 3 ROWS ONLY;
```

---

## 15. SQL Aggregate Functions

Aggregate functions perform calculations on a set of values and return a single value.

| Function | Description |
|---|---|
| `MIN()` | Minimum value |
| `MAX()` | Maximum value |
| `COUNT()` | Number of rows |
| `SUM()` | Total sum |
| `AVG()` | Average value |

---

## 16. SQL Min() and Max()

```sql
SELECT MIN(Price) FROM Products;
SELECT MAX(Price) FROM Products;

-- With alias
SELECT MIN(Price) AS SmallestPrice FROM Products;
```

---

## 17. SQL Count()

Returns the number of rows that match a condition.

```sql
SELECT COUNT(*) FROM Products;
SELECT COUNT(ProductName) FROM Products;  -- ignores NULLs
SELECT COUNT(DISTINCT Price) FROM Products;
```

---

## 18. SQL Sum()

Returns the total sum of a numeric column.

```sql
SELECT SUM(Quantity) FROM OrderDetails;
SELECT SUM(Quantity * 10) AS TotalQty FROM OrderDetails;
```

---

## 19. SQL Avg()

Returns the average value of a numeric column.

```sql
SELECT AVG(Price) FROM Products;
SELECT * FROM Products WHERE Price > (SELECT AVG(Price) FROM Products);
```

---

## 20. SQL Like

Used in a `WHERE` clause to search for a specified pattern.

```sql
-- Starts with 'a'
SELECT * FROM Customers WHERE CustomerName LIKE 'a%';

-- Ends with 'a'
SELECT * FROM Customers WHERE CustomerName LIKE '%a';

-- Contains 'or'
SELECT * FROM Customers WHERE CustomerName LIKE '%or%';

-- Does NOT start with 'a'
SELECT * FROM Customers WHERE CustomerName NOT LIKE 'a%';
```

### Wildcards with LIKE
| Symbol | Description |
|---|---|
| `%` | Zero or more characters |
| `_` | Exactly one character |
| `[]` | Any character in the bracket (SQL Server) |
| `^` | Not in the bracket (SQL Server) |

---

## 21. SQL Wildcards

Wildcard characters substitute one or more characters in a string.

```sql
-- _: single character
SELECT * FROM Customers WHERE City LIKE '_ondon';

-- []: any single char in brackets (SQL Server/Access)
SELECT * FROM Customers WHERE City LIKE '[bsp]%';

-- [!] or [^]: not in brackets
SELECT * FROM Customers WHERE City LIKE '[!bsp]%';
```

---

## 22. SQL In

Shorthand for multiple `OR` conditions.

```sql
SELECT * FROM Customers WHERE Country IN ('Germany', 'France', 'UK');
SELECT * FROM Customers WHERE Country NOT IN ('Germany', 'France', 'UK');

-- IN with subquery
SELECT * FROM Customers WHERE CustomerID IN (SELECT CustomerID FROM Orders);
```

---

## 23. SQL Between

Selects values within a given range (inclusive on both ends).

```sql
SELECT * FROM Products WHERE Price BETWEEN 10 AND 20;
SELECT * FROM Products WHERE Price NOT BETWEEN 10 AND 20;

-- With text
SELECT * FROM Products WHERE ProductName BETWEEN 'Carnarvon Tigers' AND 'Mozzarella di Giovanni' ORDER BY ProductName;

-- With dates
SELECT * FROM Orders WHERE OrderDate BETWEEN '1996-07-01' AND '1996-07-31';
```

---

## 24. SQL Aliases

Assigns a temporary name to a table or column. Only exists for the duration of the query.

```sql
-- Column alias
SELECT CustomerName AS Customer, City AS Town FROM Customers;

-- Alias with space (use quotes)
SELECT CustomerName AS "Contact Person" FROM Customers;

-- Table alias
SELECT o.OrderID, c.CustomerName FROM Customers AS c, Orders AS o WHERE c.CustomerID = o.CustomerID;
```

---

## 25. SQL Joins

Used to combine rows from two or more tables based on a related column.

| Join Type | Description |
|---|---|
| `INNER JOIN` | Records with matching values in both tables |
| `LEFT JOIN` | All records from left + matched from right |
| `RIGHT JOIN` | All records from right + matched from left |
| `FULL OUTER JOIN` | All records when there is a match in either table |
| `SELF JOIN` | A table joined with itself |
| `CROSS JOIN` | All combinations of rows |

---

## 26. SQL Inner Join

Returns rows with matching values in **both** tables.

```sql
SELECT Orders.OrderID, Customers.CustomerName
FROM Orders
INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID;
```

---

## 27. SQL Left Join

Returns **all records from the left table**, and matching records from the right. Non-matching right records return NULL.

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
LEFT JOIN Orders ON Customers.CustomerID = Orders.CustomerID
ORDER BY Customers.CustomerName;
```

---

## 28. SQL Right Join

Returns **all records from the right table**, and matching records from the left.

```sql
SELECT Orders.OrderID, Employees.LastName
FROM Orders
RIGHT JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID;
```

---

## 29. SQL Full Join

Returns **all records** when there is a match in either the left or right table. Returns NULL for non-matches on either side.

```sql
SELECT Customers.CustomerName, Orders.OrderID
FROM Customers
FULL OUTER JOIN Orders ON Customers.CustomerID = Orders.CustomerID;
```

---

## 30. SQL Self Join

A regular join but the table is joined with **itself**.

```sql
-- Find customers from the same city
SELECT A.CustomerName AS Customer1, B.CustomerName AS Customer2, A.City
FROM Customers A, Customers B
WHERE A.CustomerID <> B.CustomerID AND A.City = B.City
ORDER BY A.City;
```

---

## 31. SQL Union

Combines the result-set of two or more `SELECT` statements.

**Rules:**
- Every `SELECT` must have the **same number of columns**
- Columns must have **compatible data types**
- Columns must be in the **same order**
- `UNION` removes duplicate values (use `UNION ALL` to keep them)

```sql
SELECT City FROM Customers
UNION
SELECT City FROM Suppliers
ORDER BY City;
```

---

## 32. SQL Union All

Same as `UNION` but **keeps duplicate values**.

```sql
SELECT City FROM Customers
UNION ALL
SELECT City FROM Suppliers
ORDER BY City;
```

---

## 33. SQL Group By

Groups rows with the same values into summary rows, typically used with aggregate functions.

```sql
SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country;
SELECT COUNT(CustomerID), Country FROM Customers GROUP BY Country ORDER BY COUNT(CustomerID) DESC;
```

---

## 34. SQL Having

`HAVING` was added because `WHERE` cannot be used with aggregate functions.

```sql
SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5;

SELECT COUNT(CustomerID), Country
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5
ORDER BY COUNT(CustomerID) DESC;
```

> `WHERE` filters rows **before** grouping; `HAVING` filters **after** grouping.

---

## 35. SQL Exists

Tests for the existence of any record in a subquery. Returns `TRUE` if the subquery returns one or more records.

```sql
SELECT SupplierName
FROM Suppliers
WHERE EXISTS (
  SELECT ProductName FROM Products
  WHERE Products.SupplierID = Suppliers.SupplierID AND Price < 20
);
```

---

## 36. SQL Any

Returns rows where the condition is true for **at least one** value returned by the subquery.

Think of it like: *"Does this match **any** of these?"*

```sql
SELECT ProductName
FROM Products
WHERE ProductID = ANY (SELECT ProductID FROM OrderDetails WHERE Quantity = 10);
```

**What this does:** Returns every product where at least one order exists with Quantity = 10. If a product appears even once in OrderDetails with that quantity, it's included.

```sql
-- Products priced higher than ANY product in category 3
SELECT ProductName FROM Products
WHERE Price > ANY (SELECT Price FROM Products WHERE CategoryID = 3);
-- Returns products that cost more than the CHEAPEST item in category 3
```

---

## 37. SQL All

Returns rows where the condition is true for **every single** value returned by the subquery.

Think of it like: *"Does this match **all** of these?"*

```sql
SELECT ProductName
FROM Products
WHERE ProductID = ALL (SELECT ProductID FROM OrderDetails WHERE Quantity = 10);
```

**What this does:** Returns products where the ProductID matches every ProductID in OrderDetails where Quantity = 10 — very restrictive, usually returns nothing unless there's only one such ProductID.

```sql
-- Products priced higher than ALL products in category 3
SELECT ProductName FROM Products
WHERE Price > ALL (SELECT Price FROM Products WHERE CategoryID = 3);
-- Returns products that cost more than the MOST EXPENSIVE item in category 3
```

### ANY vs ALL — Side-by-Side

| | `ANY` | `ALL` |
|---|---|---|
| Returns true when... | Condition matches **at least one** subquery value | Condition matches **every** subquery value |
| With `>` | Greater than the **minimum** | Greater than the **maximum** |
| With `<` | Less than the **maximum** | Less than the **minimum** |
| With `=` | Equals **any one** value (like `IN`) | Equals **all** values (rarely useful) |
| Result set | Usually **larger** | Usually **smaller / empty** |
| Equivalent to | `= ANY` → same as `IN` | `<> ALL` → same as `NOT IN` |

### Key Takeaway
- Use **`ANY`** when you want broad matches — "give me rows that satisfy the condition for at least one case"
- Use **`ALL`** when you want strict matches — "give me rows that satisfy the condition for every single case"
- `= ANY` behaves exactly like `IN`; `<> ALL` behaves exactly like `NOT IN`

---

## 38. SQL Select Into

Copies data from one table into a **new table**.

```sql
-- Copy all columns
SELECT * INTO NewTable FROM OldTable;

-- Copy only some columns
SELECT CustomerName, City INTO CustomersGermany FROM Customers WHERE Country = 'Germany';

-- Copy into a table in another database
SELECT * INTO CustomersBackup2024 IN 'Backup.mdb' FROM Customers;
```

---

## 39. SQL Insert Into Select

Copies data from one table and inserts it into **another existing table**.

```sql
INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers;

INSERT INTO Customers (CustomerName, City, Country)
SELECT SupplierName, City, Country FROM Suppliers WHERE Country = 'Germany';
```

---

## 40. SQL Case

Goes through conditions and returns a value when the first condition is met (like an if-else).

```sql
SELECT OrderID, Quantity,
CASE
  WHEN Quantity > 30 THEN 'Over 30'
  WHEN Quantity = 30 THEN 'Exactly 30'
  ELSE 'Under 30'
END AS QuantityText
FROM OrderDetails;
```

---

## 41. SQL Null Functions

Functions to handle `NULL` values:

| Function | DB | Description |
|---|---|---|
| `IFNULL(expr, alt)` | MySQL | Return alt if expr is NULL |
| `ISNULL(expr, alt)` | SQL Server | Return alt if expr is NULL |
| `NVL(expr, alt)` | Oracle | Return alt if expr is NULL |
| `COALESCE(e1, e2, ...)` | All | Return first non-NULL value |

```sql
-- MySQL
SELECT ProductName, UnitPrice * (UnitsInStock + IFNULL(UnitsOnOrder, 0)) FROM Products;

-- SQL Server
SELECT ProductName, UnitPrice * (UnitsInStock + ISNULL(UnitsOnOrder, 0)) FROM Products;

-- Universal
SELECT ProductName, UnitPrice * (UnitsInStock + COALESCE(UnitsOnOrder, 0)) FROM Products;
```

---

## 42. SQL Stored Procedures

A stored procedure is a prepared SQL code that you can save and reuse.

```sql
-- Create a stored procedure
CREATE PROCEDURE SelectAllCustomers
AS
SELECT * FROM Customers
GO;

-- Execute
EXEC SelectAllCustomers;

-- With parameters
CREATE PROCEDURE SelectCustomersByCity @City NVARCHAR(30)
AS
SELECT * FROM Customers WHERE City = @City
GO;

EXEC SelectCustomersByCity @City = 'London';
```

---

## 43. SQL Comments

Used to explain sections of SQL code or to prevent execution.

```sql
-- Single-line comment
SELECT * FROM Customers; -- This is a comment

/* Multi-line
   comment */
SELECT * FROM Customers;

-- Ignore part of a statement
SELECT CustomerName, /*City,*/ Country FROM Customers;
```

---

## 44. SQL Operators

### Arithmetic Operators
| Operator | Description |
|---|---|
| `+` | Add |
| `-` | Subtract |
| `*` | Multiply |
| `/` | Divide |
| `%` | Modulo |

### Comparison Operators
| Operator | Description |
|---|---|
| `=` | Equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `<>` | Not equal to |

### Logical Operators
| Operator | Description |
|---|---|
| `ALL` | TRUE if all subquery values meet the condition |
| `AND` | TRUE if all conditions are TRUE |
| `ANY` | TRUE if any subquery value meets the condition |
| `BETWEEN` | TRUE if operand is within range |
| `EXISTS` | TRUE if subquery returns one or more records |
| `IN` | TRUE if operand equals one in a list |
| `LIKE` | TRUE if operand matches a pattern |
| `NOT` | Reverses the result of a condition |
| `OR` | TRUE if any condition is TRUE |
| `SOME` | TRUE if any subquery value meets the condition |

---

# SQL Database

---

## 45. SQL Create DB

```sql
CREATE DATABASE databasename;
```

---

## 46. SQL Drop DB

```sql
DROP DATABASE databasename;
```

> ⚠️ Be careful — this permanently deletes the database and all its data.

---

## 47. SQL Backup DB

```sql
-- SQL Server: Full backup
BACKUP DATABASE databasename TO DISK = 'filepath';

-- Differential backup (only changes since last full backup)
BACKUP DATABASE databasename TO DISK = 'filepath' WITH DIFFERENTIAL;
```

---

## 48. SQL Create Table

```sql
CREATE TABLE Persons (
  PersonID   INT,
  LastName   VARCHAR(255),
  FirstName  VARCHAR(255),
  Address    VARCHAR(255),
  City       VARCHAR(255)
);

-- Create from existing table
CREATE TABLE NewTable AS
SELECT CustomerName, City FROM Customers;
```

---

## 49. SQL Drop Table

```sql
-- Delete the table entirely
DROP TABLE table_name;

-- Delete data but keep table structure
TRUNCATE TABLE table_name;
```

---

## 50. SQL Alter Table

Used to add, delete, or modify columns in an existing table.

```sql
-- Add column
ALTER TABLE Customers ADD Email VARCHAR(255);

-- Drop column
ALTER TABLE Customers DROP COLUMN Email;

-- Rename column (SQL Server)
ALTER TABLE Customers RENAME COLUMN OldName TO NewName;

-- Modify data type (SQL Server)
ALTER TABLE Customers ALTER COLUMN Email VARCHAR(100);
```

---

## 51. SQL Constraints

Constraints enforce rules on data in a table.

| Constraint | Description |
|---|---|
| `NOT NULL` | Column cannot have NULL values |
| `UNIQUE` | All values in column are different |
| `PRIMARY KEY` | `NOT NULL` + `UNIQUE`, uniquely identifies each row |
| `FOREIGN KEY` | Prevents actions that would destroy links between tables |
| `CHECK` | Ensures values satisfy a specific condition |
| `DEFAULT` | Sets a default value if no value is specified |
| `CREATE INDEX` | Creates indexes for fast data retrieval |

```sql
CREATE TABLE Orders (
  OrderID    INT NOT NULL,
  OrderDate  DATE DEFAULT GETDATE(),
  CustomerID INT,
  PRIMARY KEY (OrderID),
  FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);
```

---

## 52. SQL Not Null

Ensures a column cannot accept `NULL` values.

```sql
CREATE TABLE Persons (
  ID        INT NOT NULL,
  LastName  VARCHAR(255) NOT NULL,
  Age       INT
);

-- Add NOT NULL to existing column
ALTER TABLE Persons MODIFY Age INT NOT NULL;
```

---

## 53. SQL Unique

Ensures all values in a column are unique.

```sql
-- On create
CREATE TABLE Persons (
  ID   INT NOT NULL UNIQUE,
  Name VARCHAR(255)
);

-- Named constraint on multiple columns
CONSTRAINT UC_Person UNIQUE (ID, LastName)

-- Add to existing table (MySQL)
ALTER TABLE Persons ADD UNIQUE (ID);

-- Drop unique constraint
ALTER TABLE Persons DROP INDEX UC_Person;       -- MySQL
ALTER TABLE Persons DROP CONSTRAINT UC_Person;  -- SQL Server
```

---

## 54. SQL Primary Key

Uniquely identifies each record. Must be `NOT NULL` and `UNIQUE`. Only one primary key per table (can be on multiple columns).

```sql
CREATE TABLE Persons (
  ID        INT NOT NULL PRIMARY KEY,
  LastName  VARCHAR(255) NOT NULL
);

-- Named + multi-column PK
CONSTRAINT PK_Person PRIMARY KEY (ID, LastName)

-- Add to existing table
ALTER TABLE Persons ADD PRIMARY KEY (ID);
ALTER TABLE Persons DROP PRIMARY KEY;             -- MySQL
ALTER TABLE Persons DROP CONSTRAINT PK_Person;    -- SQL Server
```

---

## 55. SQL Foreign Key

A field in one table that refers to the `PRIMARY KEY` in another table. Prevents invalid data and maintains referential integrity.

```sql
CREATE TABLE Orders (
  OrderID    INT NOT NULL PRIMARY KEY,
  CustomerID INT FOREIGN KEY REFERENCES Customers(CustomerID)
);

-- Named foreign key
CONSTRAINT FK_PersonOrder FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)

-- Add to existing
ALTER TABLE Orders ADD FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID);

-- Drop
ALTER TABLE Orders DROP FOREIGN KEY FK_PersonOrder;  -- MySQL
ALTER TABLE Orders DROP CONSTRAINT FK_PersonOrder;   -- SQL Server
```

---

## 56. SQL Check

Ensures all values in a column satisfy a specific condition.

```sql
CREATE TABLE Persons (
  Age INT CHECK (Age >= 18)
);

-- Named check
CONSTRAINT CHK_Person CHECK (Age >= 18 AND City = 'Sandnes')

-- Add to existing table
ALTER TABLE Persons ADD CHECK (Age >= 18);

-- Drop
ALTER TABLE Persons DROP CHECK CHK_Person;       -- MySQL
ALTER TABLE Persons DROP CONSTRAINT CHK_Person;  -- SQL Server
```

---

## 57. SQL Default

Sets a default value for a column when no value is specified.

```sql
CREATE TABLE Orders (
  OrderDate DATE DEFAULT GETDATE(),
  City      VARCHAR(255) DEFAULT 'Sandnes'
);

-- Add to existing
ALTER TABLE Persons ALTER City SET DEFAULT 'Sandnes';                    -- MySQL
ALTER TABLE Persons ADD CONSTRAINT df_City DEFAULT 'Sandnes' FOR City;  -- SQL Server

-- Drop
ALTER TABLE Persons ALTER City DROP DEFAULT;         -- MySQL
ALTER TABLE Persons ALTER COLUMN City DROP DEFAULT;  -- SQL Server
```

---

## 58. SQL Index

Indexes are used to retrieve data faster. Users don't see indexes — they're used behind the scenes.

```sql
-- Create index (allows duplicates)
CREATE INDEX idx_lastname ON Persons (LastName);

-- Create unique index
CREATE UNIQUE INDEX idx_pname ON Persons (LastName, FirstName);

-- Drop index
ALTER TABLE Persons DROP INDEX idx_lastname;  -- MySQL
DROP INDEX idx_lastname ON Persons;           -- SQL Server / MS Access
DROP INDEX idx_lastname;                      -- DB2 / Oracle
```

---

## 59. SQL Auto Increment

Automatically generates a unique number for each new record (typically used for primary keys).

```sql
-- MySQL
CREATE TABLE Persons (
  PersonID INT NOT NULL AUTO_INCREMENT,
  PRIMARY KEY (PersonID)
);
ALTER TABLE Persons AUTO_INCREMENT = 100;  -- Start from 100

-- SQL Server
PersonID INT IDENTITY(1,1) PRIMARY KEY

-- Access
PersonID AUTOINCREMENT PRIMARY KEY

-- Oracle (uses SEQUENCE)
CREATE SEQUENCE seq_person MINVALUE 1 START WITH 1 INCREMENT BY 1 CACHE 10;
INSERT INTO Persons VALUES (seq_person.nextval, 'Hansen', 'Ola');
```

---

## 60. SQL Dates

SQL stores dates in formats. Comparing or working with dates only works if stored consistently.

| Data Type | Format |
|---|---|
| `DATE` | YYYY-MM-DD |
| `DATETIME` | YYYY-MM-DD HH:MM:SS |
| `TIMESTAMP` | YYYY-MM-DD HH:MM:SS |
| `YEAR` | YYYY or YY |

```sql
SELECT * FROM Orders WHERE OrderDate = '2008-11-11';
```

> ⚠️ Tip: Keep date storage consistent. Avoid time portions if you only need dates.

---

## 61. SQL Views

A view is a virtual table based on the result of a `SELECT` statement. It doesn't store data itself.

```sql
-- Create a view
CREATE VIEW [Brazil Customers] AS
SELECT CustomerName, ContactName FROM Customers WHERE Country = 'Brazil';

-- Query a view
SELECT * FROM [Brazil Customers];

-- Update a view
CREATE OR REPLACE VIEW [Brazil Customers] AS
SELECT CustomerName, ContactName, City FROM Customers WHERE Country = 'Brazil';

-- Drop a view
DROP VIEW [Brazil Customers];
```

---

## 62. SQL Injection

SQL Injection is a technique where malicious SQL code is inserted via user input to manipulate or destroy a database.

### Example of Vulnerable Code
```sql
-- If userInput = '105 OR 1=1', this returns ALL rows
SELECT * FROM Users WHERE UserId = 105 OR 1=1;
```

### Prevention
- Use **parameterized queries** (prepared statements)
- Use **stored procedures**
- Validate and sanitize all user inputs
- Use an ORM
- Limit database permissions

```sql
-- Example of a parameterized query (pseudo-code)
SELECT * FROM Users WHERE UserId = @userId;
```

---

## 63. SQL Hosting

If you want to make your website/app available on the internet with a database, you need a hosting provider.

### Popular SQL Hosting Options

| Provider | Details |
|---|---|
| **MySQL Hosting** | Most popular open-source DB — widely supported by web hosts |
| **Microsoft SQL Server** | Common for .NET applications; offered by many Windows hosts |
| **MS Access** | Suitable for small, non-high-traffic websites |
| **Oracle** | Enterprise-grade, offered by specialized hosts |

### What to Look For
- **Disk space** — enough for your data
- **Bandwidth** — sufficient for your traffic
- **Uptime guarantee** — ideally 99.9%+
- **Backup options** — automatic scheduled backups
- **Security** — SSL, firewalls, access controls
- **Support for your chosen RDBMS** — MySQL, MS SQL, PostgreSQL, etc.

### Common Web Hosts Supporting SQL
- **Hostinger** — MySQL support on all plans
- **Bluehost** — MySQL with cPanel
- **AWS RDS** — MySQL, PostgreSQL, SQL Server, Oracle
- **Azure SQL Database** — Managed SQL Server in the cloud
- **Google Cloud SQL** — MySQL, PostgreSQL, SQL Server
- **Heroku Postgres** — Managed PostgreSQL

### Connecting to a Hosted Database
```text
Host:     your-db-host.example.com
Port:     3306 (MySQL default)
Username: your_username
Password: your_password
Database: your_database_name
```

> **Note:** Always use environment variables or secret managers to store credentials — never hardcode them in your source code.

---

# SQL Window / Ranking Functions

---

## 64. ROW_NUMBER()

Assigns a **unique sequential number** to each row. No ties — every row gets a distinct number.

```sql
SELECT CustomerName, Country,
  ROW_NUMBER() OVER (ORDER BY CustomerName) AS RowNum
FROM Customers;
```

---

## 65. RANK()

Assigns a rank to each row. **Ties get the same rank**, and the next rank is skipped (gaps appear).

```sql
SELECT ProductName, Price,
  RANK() OVER (ORDER BY Price DESC) AS PriceRank
FROM Products;
```

> Example output: 1, 1, 3 — rank 2 is skipped after a tie.

---

## 66. DENSE_RANK()

Like `RANK()` but **no gaps** after ties — ranks are always consecutive.

```sql
SELECT ProductName, Price,
  DENSE_RANK() OVER (ORDER BY Price DESC) AS DenseRank
FROM Products;
```

> Example output: 1, 1, 2 — no skipped ranks.

---

# Bonus — Frequently Asked SQL Interview Query

## Fetch the Second Highest Salary

### Method 1: Using `LIMIT` with `OFFSET` (MySQL)
```sql
SELECT Salary
FROM Employees
ORDER BY Salary DESC
LIMIT 1 OFFSET 1;
```
> Sorts all salaries descending, skips the first (highest), returns the next one.

---

### Method 2: Using Subquery
```sql
SELECT MAX(Salary)
FROM Employees
WHERE Salary < (SELECT MAX(Salary) FROM Employees);
```
> Inner query finds the highest salary; outer query finds the max of everything below it.

---

### Method 3: Using `DENSE_RANK()`
```sql
SELECT Salary
FROM (
  SELECT Salary,
    DENSE_RANK() OVER (ORDER BY Salary DESC) AS rnk
  FROM Employees
) ranked
WHERE rnk = 2;
```
> Most robust method — handles ties correctly and is easy to extend to Nth highest.

---

### Method 4: Using `TOP` with Subquery (SQL Server)
```sql
SELECT TOP 1 Salary
FROM Employees
WHERE Salary < (SELECT MAX(Salary) FROM Employees)
ORDER BY Salary DESC;
```

---

### Extend to Nth Highest Salary
Just change `rnk = 2` to any `N`:
```sql
SELECT Salary
FROM (
  SELECT Salary,
    DENSE_RANK() OVER (ORDER BY Salary DESC) AS rnk
  FROM Employees
) ranked
WHERE rnk = 3;  -- 3rd highest, 4th highest, etc.
```

> **Recommended approach:** Method 3 (`DENSE_RANK`) — handles duplicate salaries gracefully and works across most modern databases.

---

*Notes compiled from W3Schools SQL Tutorial — https://www.w3schools.com/sql/default.asp*
