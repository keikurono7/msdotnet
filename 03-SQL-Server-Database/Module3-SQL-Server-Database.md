# Module 3: Implementing Database using SQL Server

> Infosys DSE Foundation — Formative Assessment (FA) Study Notes
> Covers Day 1–Day 4 syllabus. Verified against Microsoft Learn (SQL Server 2022/2025, `ver17`/`ver16` docs) as of authoring date.
> **Sample schema used in every example** (see [Sample Schema](#sample-schema)): `Departments` and `Employees`.

---

## Table of Contents

**Day 1**
1. [Introduction to SSMS](#1-introduction-to-ssms)
2. [Sample Schema](#sample-schema)
3. [Storing and Manipulating Table Data (DDL/DML, Constraints, Data Types)](#2-storing-and-manipulating-table-data)
4. [IDENTITY and SEQUENCE](#3-identity-and-sequence)
5. [Indexes (Clustered, Non-Clustered)](#4-indexes)
6. [Temporary Objects (#temp, ##temp, Table Variables)](#5-temporary-objects)

**Day 2**
7. [Batches (GO)](#6-batches)
8. [Exception Handling (TRY...CATCH, RAISERROR, THROW)](#7-exception-handling)
9. [Transactions (ACID, Isolation Levels, Savepoints)](#8-transactions)

**Day 3**
10. [Stored Procedures](#9-stored-procedures)
11. [Introduction to Functions](#10-introduction-to-functions)
12. [Built-in Functions (String, Date, Aggregate, Math)](#11-built-in-functions)
13. [Scalar-Valued User-Defined Functions](#12-scalar-valued-functions)

**Day 4**
14. [Table-Valued Functions (Inline & Multi-Statement)](#13-table-valued-functions)
15. [Debugging T-SQL in SSMS](#14-debugging-t-sql-in-ssms)
16. [CTE — Common Table Expressions (incl. Recursive)](#15-common-table-expressions-cte)
17. [MERGE Statement](#16-merge-statement)
18. [PIVOT and UNPIVOT](#17-pivot-and-unpivot)
19. [Pagination (OFFSET-FETCH, ROW_NUMBER)](#18-pagination)
20. [Triggers (AFTER / INSTEAD OF)](#19-triggers)

**Exam Prep**
21. [Master Comparison Tables](#20-master-comparison-tables)
22. [Likely FA/Exam Questions with Model Answers](#21-likely-faexam-questions-with-model-answers)

---

## 1. Introduction to SSMS

**SQL Server Management Studio (SSMS)** is the primary GUI IDE used to connect to, configure, manage, administer, and develop on SQL Server instances (and Azure SQL).

### Key components
| Component | Purpose |
|---|---|
| **Object Explorer** | Tree view of server → Databases → Tables/Views/Programmability/Security objects. Right-click to script, design, or manage objects. |
| **Query Editor** | Window to write and execute T-SQL batches against a selected database connection. |
| **Results Pane** | Shows query output — *Grid*, *Text*, or *File* mode (Ctrl+D, Ctrl+T, Ctrl+Shift+F). |
| **Messages tab** | Shows `PRINT` output, row-count messages, and errors. |
| **IntelliSense** | Auto-complete for object names, keywords (Ctrl+Space to invoke manually). |
| **Execution Plan** | Graphical/text plan showing how the optimizer executes a query (Ctrl+M for Actual, Ctrl+L for Estimated). |
| **SQLCMD Mode** | Lets SSMS query windows run `sqlcmd` scripting commands (`:setvar`, `:r`, `:connect`). |
| **Templates** | Pre-built script skeletons (Ctrl+Alt+T) for common DDL/admin tasks. |
| **Activity Monitor** | Live view of processes, resource waits, expensive queries. |

### Connecting to a server
- **Server type**: Database Engine (default for this module).
- **Server name**: e.g., `localhost`, `.\SQLEXPRESS`, `(local)`, or a named instance / Azure SQL FQDN.
- **Authentication**: *Windows Authentication* (uses current OS login) or *SQL Server Authentication* (username/password created in SQL Server).

### Useful keyboard shortcuts
| Shortcut | Action |
|---|---|
| F5 / Ctrl+E | Execute query/batch |
| Ctrl+K, Ctrl+C | Comment selection |
| Ctrl+K, Ctrl+U | Uncomment selection |
| Ctrl+R | Toggle Results pane |
| Alt+F1 | `sp_help` on selected object |
| Ctrl+Shift+U / L | Uppercase / Lowercase selection |

### Common pitfalls
- Running a script against the **wrong database** — always check the database dropdown in the toolbar or use `USE DatabaseName;` at the top of scripts.
- Forgetting that **IntelliSense cache** can go stale after DDL changes — refresh with Ctrl+Shift+R.
- Confusing **Estimated Execution Plan** (no execution, uses statistics) with **Actual Execution Plan** (query actually runs).

---

## Sample Schema

All examples in this document use the following two tables, created in a working database (e.g., `CompanyDB`). Create the database first, then the tables:

```sql
CREATE DATABASE CompanyDB;
GO
USE CompanyDB;
GO

CREATE TABLE Departments
(
    DepartmentID    INT IDENTITY(1,1) PRIMARY KEY,
    DepartmentName  VARCHAR(50)  NOT NULL UNIQUE,
    Location        VARCHAR(50)  NULL
);
GO

CREATE TABLE Employees
(
    EmployeeID      INT IDENTITY(1,1) PRIMARY KEY,
    FirstName       VARCHAR(50)  NOT NULL,
    LastName        VARCHAR(50)  NOT NULL,
    Email           VARCHAR(100) NOT NULL UNIQUE,
    Salary          DECIMAL(10,2) NOT NULL CHECK (Salary > 0),
    DepartmentID    INT NULL REFERENCES Departments(DepartmentID),
    ManagerID       INT NULL REFERENCES Employees(EmployeeID),
    HireDate        DATE NOT NULL DEFAULT (GETDATE()),
    Gender          CHAR(1) NULL CHECK (Gender IN ('M','F','O'))
);
GO

INSERT INTO Departments (DepartmentName, Location) VALUES
('IT', 'Bengaluru'), ('HR', 'Pune'), ('Finance', 'Mumbai'), ('Sales', 'Delhi');

INSERT INTO Employees (FirstName, LastName, Email, Salary, DepartmentID, ManagerID, HireDate, Gender) VALUES
('Asha', 'Rao', 'asha.rao@co.com', 75000, 1, NULL, '2019-01-15', 'F'),
('Vikram', 'Shah', 'vikram.shah@co.com', 65000, 1, 1, '2020-03-10', 'M'),
('Neha', 'Verma', 'neha.verma@co.com', 55000, 2, NULL, '2018-07-01', 'F'),
('Rahul', 'Gupta', 'rahul.gupta@co.com', 48000, 2, 3, '2021-11-20', 'M'),
('Meera', 'Iyer', 'meera.iyer@co.com', 90000, 3, NULL, '2017-05-05', 'F'),
('Karan', 'Mehta', 'karan.mehta@co.com', 52000, NULL, NULL, '2022-01-10', 'M');
```

This document refers back to this schema in every example so the queries are runnable end-to-end.

---

## 2. Storing and Manipulating Table Data

T-SQL statements are classified as:

| Category | Full Form | Statements | Purpose |
|---|---|---|---|
| **DDL** | Data Definition Language | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | Defines/changes schema/structure |
| **DML** | Data Manipulation Language | `INSERT`, `UPDATE`, `DELETE`, `SELECT` (sometimes classed as DQL) | Reads/modifies data |
| **DCL** | Data Control Language | `GRANT`, `REVOKE`, `DENY` | Permissions |
| **TCL** | Transaction Control Language | `BEGIN TRAN`, `COMMIT`, `ROLLBACK` | Transaction boundaries |

### 2.1 CREATE TABLE and Data Types

Common SQL Server data types:

| Category | Types | Notes |
|---|---|---|
| Exact numeric | `INT`, `BIGINT`, `SMALLINT`, `TINYINT`, `DECIMAL(p,s)`/`NUMERIC(p,s)`, `BIT` | `BIT` stores 0/1/NULL (boolean-like) |
| Approximate numeric | `FLOAT`, `REAL` | Avoid for money due to rounding |
| Money | `MONEY`, `SMALLMONEY` | Fixed-precision currency |
| Character | `CHAR(n)`, `VARCHAR(n)`, `VARCHAR(MAX)` | Fixed vs variable length |
| Unicode character | `NCHAR(n)`, `NVARCHAR(n)`, `NVARCHAR(MAX)` | 2 bytes/char, supports all languages |
| Date/Time | `DATE`, `TIME`, `DATETIME`, `DATETIME2`, `SMALLDATETIME`, `DATETIMEOFFSET` | `DATETIME2` preferred (higher precision, wider range) |
| Binary | `BINARY(n)`, `VARBINARY(n)`, `VARBINARY(MAX)` | Raw bytes, files |
| Other | `UNIQUEIDENTIFIER` (GUID), `XML`, `JSON` (native type in SQL Server 2025), `SQL_VARIANT` | |

> **2025 note:** SQL Server 2025 introduces a native **`JSON`** data type (binary-optimized storage) in addition to the long-standing `NVARCHAR` + `JSON_VALUE/JSON_QUERY/OPENJSON` functions available since SQL Server 2016.

### 2.2 Constraints

| Constraint | Purpose | Example |
|---|---|---|
| `PRIMARY KEY` | Uniquely identifies each row; disallows NULL | `EmployeeID INT PRIMARY KEY` |
| `FOREIGN KEY` | Enforces referential integrity to another table | `DepartmentID INT REFERENCES Departments(DepartmentID)` |
| `UNIQUE` | No duplicate values, but NULL allowed (one NULL per column in SQL Server) | `Email VARCHAR(100) UNIQUE` |
| `NOT NULL` | Column must have a value | `FirstName VARCHAR(50) NOT NULL` |
| `CHECK` | Validates a boolean condition | `CHECK (Salary > 0)` |
| `DEFAULT` | Supplies a value when none given | `DEFAULT (GETDATE())` |

```sql
ALTER TABLE Employees
ADD CONSTRAINT CK_Employees_Salary CHECK (Salary > 0);

ALTER TABLE Employees
ADD CONSTRAINT FK_Employees_Departments
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID);
```

### 2.3 INSERT

```sql
-- Single row, all columns (order must match table definition)
INSERT INTO Departments (DepartmentName, Location) VALUES ('Legal', 'Chennai');

-- Multiple rows (table value constructor)
INSERT INTO Departments (DepartmentName, Location)
VALUES ('Marketing', 'Hyderabad'), ('R&D', 'Pune');

-- INSERT ... SELECT (copy data from a query)
INSERT INTO Departments (DepartmentName, Location)
SELECT 'Support', 'Noida';

-- INSERT with OUTPUT to capture generated IDENTITY value
INSERT INTO Departments (DepartmentName, Location)
OUTPUT inserted.DepartmentID, inserted.DepartmentName
VALUES ('Quality', 'Kochi');
```

### 2.4 SELECT

```sql
SELECT EmployeeID, FirstName, LastName, Salary
FROM Employees
WHERE Salary > 50000
ORDER BY Salary DESC;

-- Joins
SELECT e.FirstName, e.LastName, d.DepartmentName
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DepartmentID;

-- Aggregation with GROUP BY and HAVING
SELECT DepartmentID, COUNT(*) AS HeadCount, AVG(Salary) AS AvgSalary
FROM Employees
GROUP BY DepartmentID
HAVING COUNT(*) > 1;
```

**WHERE vs HAVING**

| Aspect | `WHERE` | `HAVING` |
|---|---|---|
| Applies to | Individual rows, before grouping | Groups, after `GROUP BY` aggregation |
| Can use aggregate functions? | No (`WHERE SUM(x) > 1` is invalid) | Yes (`HAVING SUM(x) > 1`) |
| Execution order | Filters rows first | Filters groups after `GROUP BY` |
| Can reference column aliases from SELECT? | No | Generally no either, but can reference aggregate expressions directly |

### 2.5 UPDATE

```sql
UPDATE Employees
SET Salary = Salary * 1.10
WHERE DepartmentID = 1;

-- UPDATE with JOIN
UPDATE e
SET e.Salary = e.Salary + 5000
FROM Employees e
INNER JOIN Departments d ON e.DepartmentID = d.DepartmentID
WHERE d.DepartmentName = 'IT';
```

### 2.6 DELETE vs TRUNCATE

```sql
DELETE FROM Employees WHERE EmployeeID = 6;   -- row-by-row, logged, can filter

TRUNCATE TABLE Employees;                      -- removes ALL rows, minimally logged
```

**DELETE vs TRUNCATE vs DROP**

| Aspect | `DELETE` | `TRUNCATE` | `DROP` |
|---|---|---|---|
| Type | DML | DDL | DDL |
| `WHERE` clause | Yes | No (all rows only) | N/A |
| Logging | Fully logged (each row) | Minimally logged (page deallocation) | Logged (metadata) |
| Triggers fired | Yes (AFTER DELETE fires) | No | No |
| Resets IDENTITY | No | Yes (back to seed) | N/A — table gone |
| Speed | Slower for large tables | Much faster | N/A |
| Rollback inside transaction | Yes | Yes (in SQL Server, unlike some other RDBMS) | Yes |
| Table structure | Retained | Retained | Removed entirely |
| Requires | `DELETE` permission | `ALTER TABLE` permission | `ALTER`/ownership |
| Foreign key referenced table | Allowed (if rows not referenced) | **Fails** if any FK references the table | Fails if FK exists |

### Common pitfalls
- Omitting `WHERE` in `UPDATE`/`DELETE` → affects **all rows**.
- Assuming `TRUNCATE` can be filtered — it cannot; use `DELETE ... WHERE` instead.
- Forgetting `NOT NULL` + `DEFAULT` interplay — a `DEFAULT` only applies when the column is omitted from the `INSERT` column list, not when `NULL` is explicitly inserted into a `NOT NULL` column (that still errors).
- Mismatched column/value counts in multi-row `INSERT`.

---

## 3. IDENTITY and SEQUENCE

### 3.1 IDENTITY

An **IDENTITY** column auto-generates sequential numeric values **tied to one specific table/column**.

```sql
CREATE TABLE Sample
(
    ID INT IDENTITY(1,1) PRIMARY KEY,   -- seed=1, increment=1
    Name VARCHAR(50)
);

INSERT INTO Sample (Name) VALUES ('A'), ('B');   -- IDs auto-generated: 1, 2

SELECT SCOPE_IDENTITY();     -- last identity value inserted in current scope/session (recommended)
SELECT @@IDENTITY;           -- last identity inserted in current session, ANY scope (can be wrong w/ triggers)
SELECT IDENT_CURRENT('Sample'); -- last identity for a specific table, across ANY session (least safe for concurrency)

-- Explicitly insert a specific ID (overrides IDENTITY, needs toggle)
SET IDENTITY_INSERT Sample ON;
INSERT INTO Sample (ID, Name) VALUES (100, 'C');
SET IDENTITY_INSERT Sample OFF;

DBCC CHECKIDENT ('Sample', RESEED, 0);  -- reset identity seed
```

| Function | Scope | Safety |
|---|---|---|
| `SCOPE_IDENTITY()` | Current session + current scope (batch/proc/trigger) | **Safest** — recommended |
| `@@IDENTITY` | Current session, any scope (including triggers) | Can return wrong value if a trigger also inserts into an identity table |
| `IDENT_CURRENT('table')` | Any session, specific table | Not safe under concurrency (race condition) |

### 3.2 SEQUENCE

A **SEQUENCE** is a standalone, schema-bound object (not tied to a table) that generates a sequence of numeric values, which can be shared across multiple tables/statements.

```sql
CREATE SEQUENCE dbo.OrderSeq
    AS INT
    START WITH 1
    INCREMENT BY 1
    MINVALUE 1
    MAXVALUE 1000000
    CYCLE          -- optional: restart after reaching MAXVALUE
    CACHE 50;      -- optional: performance - pre-allocates values in memory

-- Get next value
SELECT NEXT VALUE FOR dbo.OrderSeq;

-- Use directly in INSERT
INSERT INTO Departments (DepartmentID, DepartmentName, Location)
VALUES (NEXT VALUE FOR dbo.OrderSeq, 'Audit', 'Remote');

ALTER SEQUENCE dbo.OrderSeq RESTART WITH 1;
DROP SEQUENCE dbo.OrderSeq;
```

**IDENTITY vs SEQUENCE**

| Aspect | `IDENTITY` | `SEQUENCE` |
|---|---|---|
| Scope | Bound to one table/column | Independent schema-scoped object, usable across many tables |
| Value generation | Automatic on `INSERT` | Must explicitly call `NEXT VALUE FOR` |
| Pre-fetch value before insert | Not possible (generated at insert time) | Possible — can get the value first, then use it |
| Control over cycling/min/max/caching | Limited | Full control (`CYCLE`, `MINVALUE`, `MAXVALUE`, `CACHE`) |
| Gaps on rollback | Yes (identity not reused) | Yes (same behavior) |
| Reset | `DBCC CHECKIDENT` | `ALTER SEQUENCE ... RESTART WITH` |
| Can be shared by multiple tables | No | Yes |
| Order guarantee | Not 100% guaranteed under concurrency | Not 100% guaranteed either, but more flexible to coordinate |

### Common pitfalls
- Confusing `@@IDENTITY` with `SCOPE_IDENTITY()` — triggers can break `@@IDENTITY`.
- Forgetting `SET IDENTITY_INSERT ON/OFF` wraps only around the explicit insert, and only one table per session can have it ON at a time.
- Assuming `SEQUENCE` values are inserted automatically — they are **not** auto-applied like `IDENTITY`; you must reference `NEXT VALUE FOR` explicitly (or as a column `DEFAULT`).
- Gaps in IDENTITY/SEQUENCE values are **normal** after rollback or caching — not a bug.

---

## 4. Indexes

An **index** is a database object that speeds up data retrieval by maintaining a sorted structure (B-tree) pointing to table rows, at the cost of extra storage and slower writes.

### 4.1 How indexes work
- SQL Server stores indexes as **B-trees**. The leaf level holds either the actual data (clustered) or a pointer/row-locator to the data (non-clustered).
- The optimizer uses index statistics to decide between an **Index Seek** (fast, uses B-tree navigation) and an **Index/Table Scan** (reads all rows).

### 4.2 Clustered Index
- Determines the **physical storage order** of table rows.
- A table can have **only ONE** clustered index (because data can be physically sorted only one way).
- Created automatically on the `PRIMARY KEY` column by default (unless specified otherwise).
- The leaf level of the clustered index **IS** the actual data.

```sql
CREATE CLUSTERED INDEX IX_Employees_HireDate ON Employees(HireDate);
```

### 4.3 Non-Clustered Index
- A separate structure from the data; leaf level stores a pointer back to the data row — the **Row ID (RID)** (on heaps) or the **clustered index key** (if the table has a clustered index).
- A table can have **many** non-clustered indexes (up to 999 in SQL Server).

```sql
CREATE NONCLUSTERED INDEX IX_Employees_LastName ON Employees(LastName);

-- Composite (multi-column) index
CREATE NONCLUSTERED INDEX IX_Employees_Dept_Salary ON Employees(DepartmentID, Salary DESC);

-- Covering index using INCLUDE (avoids key lookup for included columns)
CREATE NONCLUSTERED INDEX IX_Employees_Dept_Covering
    ON Employees(DepartmentID)
    INCLUDE (FirstName, LastName, Salary);

-- Unique index
CREATE UNIQUE NONCLUSTERED INDEX IX_Employees_Email ON Employees(Email);

DROP INDEX IX_Employees_LastName ON Employees;
```

**Clustered vs Non-Clustered Index**

| Aspect | Clustered | Non-Clustered |
|---|---|---|
| Number per table | Only 1 | Many (up to 999) |
| Data storage | Leaf level = actual data rows (sorted) | Leaf level = pointer to data (RID or clustered key) |
| Default creation | Automatically with `PRIMARY KEY` (configurable) | Must be created explicitly (or with `UNIQUE`) |
| Lookup cost | Direct — data found at leaf | May require extra "Key/RID Lookup" to fetch non-indexed columns |
| Best for | Range queries, `ORDER BY`, primary access path | Frequently filtered/joined columns, covering queries |
| Impact on INSERT/UPDATE/DELETE | Can be more expensive if index key is updated (reorders rows) | Each additional index adds write overhead |

### 4.4 When to use indexes
- **Use** on columns frequently used in `WHERE`, `JOIN ON`, `ORDER BY`, `GROUP BY`.
- **Avoid over-indexing** on tables with heavy `INSERT`/`UPDATE`/`DELETE` traffic — every index must be maintained on every write.
- Avoid indexing columns with **low selectivity** (e.g., a `Gender` column with only 2–3 distinct values) — the optimizer may ignore it and scan anyway.
- Use `INCLUDE` to create **covering indexes** that satisfy a query entirely from the index (no key lookup).
- Review execution plans and `sys.dm_db_index_usage_stats` to find unused/duplicate indexes.

### Common pitfalls
- Thinking an index always helps — on small tables, a table scan can be faster than an index seek + lookup.
- Creating a clustered index on a frequently-updated column (e.g., a column that changes often) causes expensive row reorganization (page splits).
- Forgetting that a non-clustered index on a heap (no clustered index) uses a RID, while on a table with a clustered index it uses the clustered key — this affects index size.
- Too many indexes slow down `INSERT`/`UPDATE`/`DELETE` operations significantly.

---

## 5. Temporary Objects

SQL Server provides three ways to hold intermediate, session/batch-scoped result sets.

### 5.1 Local Temporary Table (`#table`)
- Prefixed with a single `#`.
- Visible only to the **current session/connection** that created it (and nested stored procedure calls within that session).
- Automatically dropped when the session disconnects or explicitly with `DROP TABLE`.
- Stored in `tempdb`.

```sql
CREATE TABLE #HighEarners
(
    EmployeeID INT,
    FullName VARCHAR(101),
    Salary DECIMAL(10,2)
);

INSERT INTO #HighEarners
SELECT EmployeeID, FirstName + ' ' + LastName, Salary
FROM Employees
WHERE Salary > 60000;

SELECT * FROM #HighEarners;

DROP TABLE #HighEarners;  -- optional; auto-dropped at session end
```

### 5.2 Global Temporary Table (`##table`)
- Prefixed with `##`.
- Visible to **all sessions/connections** on the server.
- Dropped automatically when the **creating session ends AND no other session is actively referencing it**.

```sql
CREATE TABLE ##AllDeptSummary
(
    DepartmentID INT,
    HeadCount INT
);

INSERT INTO ##AllDeptSummary
SELECT DepartmentID, COUNT(*) FROM Employees GROUP BY DepartmentID;
```

### 5.3 Table Variable (`@table`)
- Declared like a variable using `DECLARE @name TABLE (...)`.
- Scope is the **current batch/procedure/function** only — goes out of scope automatically, no explicit `DROP` needed.
- Historically, SQL Server assumed a fixed cardinality of 1 row for table variables (pre-2019 cardinality estimation), which could mislead the optimizer on large data; SQL Server 2019+ (compat level 150+) introduced **deferred compilation for table variables**, improving (but not fully eliminating) this limitation.

```sql
DECLARE @DeptTotals TABLE
(
    DepartmentID INT,
    TotalSalary DECIMAL(12,2)
);

INSERT INTO @DeptTotals
SELECT DepartmentID, SUM(Salary) FROM Employees GROUP BY DepartmentID;

SELECT * FROM @DeptTotals;
```

**#Temp Table vs ##Global Temp Table vs Table Variable vs CTE**

| Aspect | `#Local Temp` | `##Global Temp` | Table Variable `@t` | CTE |
|---|---|---|---|---|
| Scope | Creating session (+ nested calls) | All sessions | Current batch/proc/function | Current statement only |
| Lifetime | Until session ends or dropped | Until creator session ends & no other refs | Until batch/scope ends | Not materialized separately; exists only during the one query |
| Storage | `tempdb` (physical) | `tempdb` (physical) | `tempdb` (physical, in memory for small sets) | No independent storage — expands into the query |
| Indexes allowed | Yes (explicit `CREATE INDEX`) | Yes | Only `PRIMARY KEY`/`UNIQUE` via constraint at declare time (no separate CREATE INDEX in older versions; inline constraints allowed) | No |
| Statistics | Yes (query optimizer can use them) | Yes | Historically poor (assumed 1 row); improved via deferred compilation in SQL Server 2019+ | N/A |
| Transactions | Participates in transactions, rollback affects it | Participates | Changes to table variables are **not rolled back** by `ROLLBACK` in older versions*, but DML against it inside explicit transactions in modern SQL Server IS affected in most cases — commonly tested "gotcha" (see note) | N/A |
| Can use in multi-statement functions | No | No | Yes | No |
| Reusable across multiple queries | Yes | Yes | Yes | No — must repeat/redefine per statement (unless referenced multiple times within same statement) |

> **Transaction note (frequently asked):** A classic exam trivia point is that `ROLLBACK` does *not* undo changes made to a `@table` variable — because historically table variables were treated as if outside the transaction log scope for rollback purposes in certain versions/scenarios. In current SQL Server, table variable DML *is* logged and generally *does* roll back; but the **traditionally cited exam answer** is "table variables are not affected by transaction rollback" — mention both behaviors if asked, but the expected textbook answer is usually "not rolled back."

### Common pitfalls
- Using a `##global` temp table when a `#local` would suffice — risk of naming collisions and locking issues across sessions.
- Expecting a table variable to have query-optimizer statistics like a real table — plans may be suboptimal for large row counts (mitigated in 2019+ with deferred compilation, but not identical to real tables/temp tables).
- Forgetting `#temp` tables are automatically dropped — re-running a script with `CREATE TABLE #t` twice in the same session without `DROP`/disconnecting throws "object already exists" only if the first wasn't cleaned up; however, each new session gets a fresh copy.
- Trying to create a foreign key constraint referencing a `#temp` table from a permanent table (not supported).

---

## 6. Batches

A **batch** is a group of one or more T-SQL statements submitted together to SQL Server for parsing and execution as one unit.

### `GO`
- `GO` is **not** a T-SQL keyword — it is a **batch separator** recognized only by client tools (SSMS, `sqlcmd`, `osql`), not by the SQL Server engine itself.
- Ends the current batch and sends it to the server; statements in a batch are compiled together.
- `GO [count]` re-executes the preceding batch `count` times.

```sql
PRINT 'Batch 1';
GO

PRINT 'Batch 2';
GO 3   -- re-runs "PRINT 'Batch 2'" three times
```

### Why batches matter
- Certain statements **must** be the first/only statement in a batch: `CREATE PROCEDURE`, `CREATE FUNCTION`, `CREATE VIEW`, `CREATE TRIGGER` (must each start a new batch — commonly tested!).
- Local variables (`DECLARE @x`) declared in one batch are **not visible** in a subsequent batch — each batch has its own scope.
- A syntax/parse error in a batch prevents the **entire batch** from executing (not just the erroring statement); a runtime error may only stop statements after the failure point, depending on the error.

```sql
DECLARE @Msg VARCHAR(50) = 'Hello';
PRINT @Msg;
GO
PRINT @Msg;   -- ERROR: @Msg does not exist in this new batch
```

```sql
CREATE PROCEDURE dbo.GetAllEmployees
AS
BEGIN
    SELECT * FROM Employees;
END
GO   -- required before another CREATE statement or subsequent batch
```

### Common pitfalls
- Placing `CREATE PROCEDURE`/`CREATE VIEW`/`CREATE TRIGGER`/`CREATE FUNCTION` after other statements in the same batch → syntax error ("must be the first statement in a query batch").
- Assuming variables persist across `GO` — they do not.
- Confusing `GO` with a statement terminator `;` — `;` ends a single statement; `GO` ends a whole batch of statements.

---

## 7. Exception Handling

### 7.1 TRY...CATCH

```sql
BEGIN TRY
    DECLARE @Result INT;
    SET @Result = 10 / 0;   -- divide-by-zero error
END TRY
BEGIN CATCH
    SELECT
        ERROR_NUMBER()    AS ErrorNumber,
        ERROR_SEVERITY()  AS ErrorSeverity,
        ERROR_STATE()     AS ErrorState,
        ERROR_PROCEDURE() AS ErrorProcedure,
        ERROR_LINE()      AS ErrorLine,
        ERROR_MESSAGE()   AS ErrorMessage;
END CATCH;
```

**Error information functions (valid only inside a CATCH block):**

| Function | Returns |
|---|---|
| `ERROR_NUMBER()` | The error number |
| `ERROR_MESSAGE()` | Full text of the error message |
| `ERROR_SEVERITY()` | Severity level (0–25) |
| `ERROR_STATE()` | State number of the error |
| `ERROR_LINE()` | Line number where the error occurred |
| `ERROR_PROCEDURE()` | Name of stored procedure/trigger where error occurred (NULL if not in one) |

### 7.2 RAISERROR

Raises a user-defined error message and can optionally populate `ERROR_*()` functions when caught.

```sql
RAISERROR ('Salary cannot be negative. Value: %d', 16, 1, -500);
-- syntax: RAISERROR ( message_or_id, severity, state [, argument [, ...n]] )

BEGIN TRY
    IF EXISTS (SELECT 1 FROM Employees WHERE Salary < 0)
        RAISERROR ('Invalid salary detected.', 16, 1);
END TRY
BEGIN CATCH
    PRINT ERROR_MESSAGE();
END CATCH;
```
- Severity **16** is the conventional level for user errors handled in `TRY...CATCH`.
- Severity ≥ 20 terminates the connection and requires the `WITH LOG` option.

### 7.3 THROW (preferred since SQL Server 2012+)

```sql
-- Re-throw the original caught exception (must be the ONLY statement inside CATCH to preserve original error info)
BEGIN TRY
    SELECT 1/0;
END TRY
BEGIN CATCH
    PRINT 'Logging error...';
    THROW;              -- re-raises original error number/message/line
END CATCH;

-- Throw a brand-new custom error
THROW 51000, 'Custom business rule violated.', 1;
-- syntax: THROW [ error_number, message, state ]  -- error_number must be >= 50000
```

**RAISERROR vs THROW**

| Aspect | `RAISERROR` | `THROW` |
|---|---|---|
| Introduced | Early SQL Server versions | SQL Server 2012+ |
| Message formatting | Supports `printf`-style placeholders (`%s`, `%d`) | No placeholder substitution — use `FORMATMESSAGE()` or string concatenation instead |
| Severity parameter | Required, can set custom severity (and even cause connection termination at ≥20) | Not available — always acts with severity 16 when raising new; uses original severity when re-throwing |
| Re-throw original error | Not directly supported | `THROW;` with no arguments re-raises caught exception with original details |
| Can run without TRY...CATCH | Yes | Yes (terminates the batch if uncaught) |
| Custom error_number requirement | Can use IDs from `sys.messages` or ad-hoc text | Custom numbers must be **≥ 50000** |
| Recommended in new code | Legacy / specific formatting cases | **Preferred** (simpler, standards-compliant) |

### Common pitfalls
- Calling `THROW;` (bare) **outside** a `CATCH` block → compile error.
- Using `RAISERROR` with severity ≥ 20 without `WITH LOG` → fails (requires sysadmin + log option).
- Forgetting `THROW` requires a semicolon-terminated preceding statement in some contexts (best practice: always terminate T-SQL statements with `;`).
- Assuming `TRY...CATCH` catches **all** errors — it does NOT catch: compile errors that prevent batch parsing, some severity ≥ 20 (connection-terminating) errors, or errors in a different session/parallel thread.

---

## 8. Transactions

A **transaction** is a sequence of operations performed as a single logical unit of work — either **all** succeed or **all** fail.

### 8.1 ACID Properties

| Property | Meaning |
|---|---|
| **A**tomicity | All statements in the transaction succeed together, or none do (all-or-nothing) |
| **C**onsistency | Transaction brings the database from one valid state to another, respecting constraints/rules |
| **I**solation | Concurrent transactions do not interfere with each other's intermediate states |
| **D**urability | Once committed, changes persist even after a system crash (written to transaction log) |

### 8.2 Basic Syntax

```sql
BEGIN TRANSACTION;   -- or BEGIN TRAN

UPDATE Employees SET Salary = Salary - 5000 WHERE EmployeeID = 1;
UPDATE Employees SET Salary = Salary + 5000 WHERE EmployeeID = 2;

IF @@ERROR <> 0
BEGIN
    ROLLBACK TRANSACTION;
END
ELSE
BEGIN
    COMMIT TRANSACTION;
END
```

### 8.3 TRY...CATCH with Transactions (recommended pattern)

```sql
BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE Employees SET Salary = Salary - 5000 WHERE EmployeeID = 1;
    UPDATE Employees SET Salary = Salary + 5000 WHERE EmployeeID = 2;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRANSACTION;

    THROW;
END CATCH;
```

### 8.4 Savepoints

Savepoints allow a **partial rollback** within a transaction without undoing the entire transaction.

```sql
BEGIN TRANSACTION;

INSERT INTO Departments (DepartmentName, Location) VALUES ('Temp1', 'City1');
SAVE TRANSACTION SavePoint1;

INSERT INTO Departments (DepartmentName, Location) VALUES ('Temp2', 'City2');

ROLLBACK TRANSACTION SavePoint1;   -- undoes only 'Temp2' insert, keeps 'Temp1'

COMMIT TRANSACTION;    -- commits 'Temp1' only
```
> Note: `COMMIT` always commits the **entire** transaction from `BEGIN TRANSACTION` — savepoints only control how far back a `ROLLBACK` goes, they don't let you commit partially.

### 8.5 Isolation Levels

Controls how/whether one transaction can see uncommitted or changing data from another concurrent transaction.

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Notes |
|---|---|---|---|---|
| **READ UNCOMMITTED** | Possible | Possible | Possible | Lowest isolation, highest concurrency; uses no shared locks (`NOLOCK` equivalent) |
| **READ COMMITTED** (default in SQL Server) | Prevented | Possible | Possible | Reads only committed data; default behavior |
| **REPEATABLE READ** | Prevented | Prevented | Possible | Holds read locks until transaction ends |
| **SERIALIZABLE** | Prevented | Prevented | Prevented | Highest isolation; range locks prevent phantom rows; lowest concurrency |
| **SNAPSHOT** | Prevented | Prevented | Prevented | Uses row versioning (tempdb) instead of locks; must enable `ALLOW_SNAPSHOT_ISOLATION ON` at DB level |
| **READ COMMITTED SNAPSHOT (RCSI)** | Prevented | Possible | Possible | Database-level option; statement-level versioned reads without blocking writers |

- **Dirty Read**: Reading uncommitted changes from another transaction (which might later roll back).
- **Non-Repeatable Read**: Re-reading the same row within a transaction returns different data because another transaction modified and committed it in between.
- **Phantom Read**: Re-running the same range query returns a different **set of rows** because another transaction inserted/deleted qualifying rows in between.

### Common pitfalls
- Forgetting to check `@@TRANCOUNT` before `ROLLBACK` in nested procedures — can throw "ROLLBACK TRANSACTION request has no corresponding BEGIN TRANSACTION."
- Assuming `COMMIT` inside a nested transaction actually commits — SQL Server nested transactions only truly commit when the **outermost** `COMMIT` executes (inner `COMMIT`s just decrement `@@TRANCOUNT`); only the outermost `ROLLBACK` or any `ROLLBACK` always rolls back the **entire** transaction, regardless of nesting level.
- Confusing `SAVE TRANSACTION` (savepoint — partial rollback) with nested `BEGIN TRANSACTION` (does NOT create true independent sub-transactions in SQL Server).
- Leaving a transaction open (`BEGIN TRAN` without `COMMIT`/`ROLLBACK`) — causes blocking/locking for other sessions.
- Using `READ UNCOMMITTED`/`NOLOCK` for financial/critical reads — risk of dirty reads causing incorrect business decisions.

---

## 9. Stored Procedures

A **stored procedure** is a precompiled, named collection of one or more T-SQL statements stored in the database, which can accept parameters, return result sets, output values, and a status code.

### 9.1 CREATE PROCEDURE syntax

```sql
CREATE [ OR ALTER ] PROCEDURE dbo.GetEmployeesByDepartment
    @DeptID INT,
    @MinSalary DECIMAL(10,2) = 0        -- default value if not supplied
AS
BEGIN
    SET NOCOUNT ON;   -- suppresses the "(n rows affected)" message

    SELECT EmployeeID, FirstName, LastName, Salary
    FROM Employees
    WHERE DepartmentID = @DeptID
      AND Salary >= @MinSalary;
END;
GO

-- Execute
EXEC dbo.GetEmployeesByDepartment @DeptID = 1, @MinSalary = 50000;
EXEC dbo.GetEmployeesByDepartment 1;                 -- @MinSalary uses default 0
EXEC dbo.GetEmployeesByDepartment @DeptID = 1;        -- same as above
```

- `CREATE OR ALTER` (SQL Server 2016 SP1+) lets you create-if-missing or replace an existing procedure in one statement, avoiding `DROP PROCEDURE IF EXISTS ... ; CREATE PROCEDURE ...` boilerplate.
- `CREATE PROCEDURE` must be the **first statement in its batch** (see [Batches](#6-batches)).
- `SET NOCOUNT ON` is a best practice — reduces network chatter and avoids interfering with `@@ROWCOUNT` consumers.

### 9.2 Input parameters

Parameters are prefixed with `@` and can be passed **by position** or **by name** (`@param = value`), and can have **default values**, making them optional.

```sql
CREATE OR ALTER PROCEDURE dbo.AddEmployee
    @FirstName VARCHAR(50),
    @LastName  VARCHAR(50),
    @Email     VARCHAR(100),
    @Salary    DECIMAL(10,2),
    @DeptID    INT = NULL              -- optional parameter
AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO Employees (FirstName, LastName, Email, Salary, DepartmentID, HireDate)
    VALUES (@FirstName, @LastName, @Email, @Salary, @DeptID, GETDATE());
END;
GO
```

### 9.3 OUTPUT parameters

An `OUTPUT` parameter lets a procedure **return a value back to the caller** through the parameter itself (in addition to, or instead of, a result set).

```sql
CREATE OR ALTER PROCEDURE dbo.GetDepartmentHeadCount
    @DeptID    INT,
    @HeadCount INT OUTPUT
AS
BEGIN
    SET NOCOUNT ON;
    SELECT @HeadCount = COUNT(*)
    FROM Employees
    WHERE DepartmentID = @DeptID;
END;
GO

DECLARE @Count INT;
EXEC dbo.GetDepartmentHeadCount @DeptID = 1, @HeadCount = @Count OUTPUT;
SELECT @Count AS ITHeadCount;
```

- The `OUTPUT` keyword must appear in **both** the procedure definition and the `EXEC` call — omitting it at the call site silently passes the parameter as input-only (no compile error, but the caller's variable is never updated).

### 9.4 RETURN value (status code)

`RETURN` immediately exits the procedure and can optionally return a **single integer** status code (not for business data — use `OUTPUT`/result sets for that).

```sql
CREATE OR ALTER PROCEDURE dbo.DeleteEmployee
    @EmployeeID INT
AS
BEGIN
    SET NOCOUNT ON;
    IF NOT EXISTS (SELECT 1 FROM Employees WHERE EmployeeID = @EmployeeID)
        RETURN -1;                      -- not found

    DELETE FROM Employees WHERE EmployeeID = @EmployeeID;
    RETURN 0;                           -- success
END;
GO

DECLARE @Status INT;
EXEC @Status = dbo.DeleteEmployee @EmployeeID = 99;
SELECT @Status AS ReturnCode;   -- -1 (not found) in this case
```

**OUTPUT parameter vs RETURN value vs result set**

| Aspect | `OUTPUT` parameter | `RETURN` value | Result set (`SELECT`) |
|---|---|---|---|
| Data type | Any valid data type | `INT` only | Any (tabular) |
| Number of values | Many (one per OUTPUT param) | Exactly one | Many rows/columns |
| Typical use | Return business data (counts, IDs, computed values) | Return success/failure/status codes | Return query data to consume as a table |
| Must be declared at call site | Yes (`DECLARE @var`, pass `... OUTPUT`) | Optional (`EXEC @var = proc ...`) | No — just consume via `SELECT`/app-layer reader |

### 9.5 Advantages of stored procedures

| Advantage | Explanation |
|---|---|
| **Performance** | Execution plan can be cached/reused (plan caching) instead of recompiling ad-hoc SQL each time |
| **Security** | Grant `EXECUTE` permission on the procedure without granting direct table access — reduces SQL injection surface and enforces controlled data access paths |
| **Reduced network traffic** | Client sends only `EXEC ProcName @params` instead of a full SQL text block |
| **Maintainability/Reusability** | Centralized business logic — change the procedure once instead of every calling application |
| **Modularity** | Procedures can call other procedures, enabling composition |
| **Reduced SQL injection risk** | Parameterized execution avoids string-concatenated dynamic SQL (though dynamic SQL *inside* a procedure can reintroduce risk if built unsafely) |

### Common pitfalls
- Forgetting `OUTPUT` at the **call site** (`EXEC ... @HeadCount = @Count OUTPUT`) — compiles fine but the variable stays `NULL`/unchanged.
- Using `RETURN` to try to return business data larger than a single `INT` — `RETURN` only supports one integer status code.
- Omitting `SET NOCOUNT ON` in procedures called frequently from application code — causes extra round trips of "rows affected" messages.
- Confusing `CREATE OR ALTER` (SQL Server 2016 SP1+) with needing a separate `DROP PROCEDURE IF EXISTS` — not required when `CREATE OR ALTER` is supported/used.
- Mixing positional and named parameters incorrectly — once you use one named parameter, it's best practice (and sometimes required for correctness) to name the rest too.

---

## 10. Introduction to Functions

A **function** is a reusable routine that accepts parameters and returns a **single value** (scalar) or a **table**. Unlike stored procedures, functions can be used **inline inside a `SELECT`, `WHERE`, or `FROM` clause**.

### Stored Procedure vs Function

| Aspect | Stored Procedure | Function (Scalar/Table-valued) |
|---|---|---|
| Can return | Result set(s), OUTPUT params, INT return code | Exactly one scalar value, or one table (not multiple result sets) |
| Can be used in `SELECT`/`WHERE` | No — must `EXEC` separately | Yes — called like `dbo.fn(args)` inline |
| Can perform DML (`INSERT`/`UPDATE`/`DELETE` on permanent tables) | Yes | No (except DML against local table variables **inside** a multi-statement TVF) |
| Can call `EXEC`/dynamic SQL | Yes | No |
| Can have `TRY...CATCH` | Yes | No |
| Can have `OUTPUT` parameters | Yes | No (only input parameters) |
| Transaction control (`BEGIN TRAN`/`COMMIT`) | Yes | No |
| Side effects allowed | Yes | No — functions must be (mostly) deterministic/side-effect-free |
| Invocation | `EXEC proc_name` | `SELECT dbo.fn_name(args)` |

### Categories of functions
1. **Built-in (system) functions** — ship with SQL Server (`GETDATE()`, `LEN()`, `SUM()`, etc.) — see [section 11](#11-built-in-functions).
2. **User-Defined Functions (UDFs)**:
   - **Scalar-valued** — returns a single value ([section 12](#12-scalar-valued-functions)).
   - **Table-valued** — returns a table (**inline** or **multi-statement**) ([section 13](#13-table-valued-functions)).

### Common pitfalls
- Trying to call a stored procedure from inside a `SELECT` statement — not allowed; only functions can be used inline.
- Attempting DML against permanent tables inside a function — not permitted (functions must be free of such side effects).
- Forgetting the required **two-part name** (`schema.function_name`, e.g., `dbo.fn_GetBonus(...)`) when calling scalar/table-valued UDFs — unlike built-in functions, user-defined functions almost always require schema qualification.

---

## 11. Built-in Functions

SQL Server ships hundreds of built-in (system) functions. The most frequently tested categories:

### 11.1 String functions

```sql
SELECT
    LEN('  Hello World  ')                  AS Length,            -- 15 (LEN ignores trailing spaces, not leading)
    UPPER('hello')                          AS UpperCase,         -- HELLO
    LOWER('HELLO')                          AS LowerCase,         -- hello
    LTRIM(RTRIM('  Hello  '))               AS Trimmed,           -- 'Hello'
    TRIM('  Hello  ')                       AS TrimFn,            -- 'Hello' (SQL Server 2017+, trims both sides)
    SUBSTRING('Hello World', 1, 5)          AS SubStr,            -- 'Hello'
    CONCAT('Hello', ' ', 'World')           AS Concatenated,      -- 'Hello World' (NULL-safe, unlike '+')
    'Hello' + ' ' + 'World'                 AS PlusConcat,        -- 'Hello World' (NULL in any operand -> NULL result)
    REPLACE('2024-01-01', '-', '/')         AS Replaced,          -- '2024/01/01'
    CHARINDEX('World', 'Hello World')       AS Position,          -- 7
    LEFT('Hello World', 5)                  AS LeftPart,          -- 'Hello'
    RIGHT('Hello World', 5)                 AS RightPart,         -- 'World'
    REVERSE('Hello')                        AS Reversed,          -- 'olleH'
    STRING_AGG(FirstName, ', ')             AS Names              -- aggregates rows into one delimited string (2017+)
FROM Employees;

-- FORMAT and string padding
SELECT FORMAT(1234.5, 'N2') AS Formatted;          -- '1,234.50'
SELECT RIGHT('00' + CAST(EmployeeID AS VARCHAR(5)), 3) AS PaddedID FROM Employees;  -- zero-pad e.g. '001'
```

### 11.2 Date/time functions

```sql
SELECT
    GETDATE()                                   AS CurrentDateTime,   -- server local date+time
    SYSDATETIME()                               AS HiPrecisionNow,    -- higher precision (DATETIME2)
    GETUTCDATE()                                AS UtcNow,
    DATEADD(MONTH, 6, '2024-01-01')             AS SixMonthsLater,    -- 2024-07-01
    DATEDIFF(YEAR, HireDate, GETDATE())         AS YearsOfService,
    DATEPART(YEAR, HireDate)                    AS HireYear,
    DATENAME(MONTH, HireDate)                   AS HireMonthName,
    EOMONTH(GETDATE())                          AS LastDayOfMonth,
    CAST(GETDATE() AS DATE)                     AS DateOnly,
    ISDATE('2024-02-30')                        AS IsValidDate        -- 0 (invalid: Feb has no 30th)
FROM Employees;
```

| Function | Purpose |
|---|---|
| `GETDATE()` / `SYSDATETIME()` | Current date+time (local); `SYSDATETIME()` has more fractional-second precision |
| `DATEADD(datepart, number, date)` | Adds an interval to a date |
| `DATEDIFF(datepart, start, end)` | Difference between two dates in the given unit |
| `DATEPART(datepart, date)` | Extracts a numeric part (year, month, day, etc.) |
| `DATENAME(datepart, date)` | Extracts a part as a string name (e.g., `'January'`) |
| `EOMONTH(date)` | Last day of the month for the given date |

### 11.3 Aggregate functions

```sql
SELECT
    COUNT(*)            AS TotalEmployees,
    COUNT(DISTINCT DepartmentID) AS DistinctDepts,
    SUM(Salary)          AS TotalSalary,
    AVG(Salary)          AS AvgSalary,
    MIN(Salary)          AS MinSalary,
    MAX(Salary)          AS MaxSalary,
    STRING_AGG(FirstName, ', ') WITHIN GROUP (ORDER BY FirstName) AS AllNames
FROM Employees;
```
- `COUNT(*)` counts all rows (including NULLs); `COUNT(column)` counts only **non-NULL** values in that column.
- All aggregates except `COUNT(*)` **ignore NULLs** in their input column.

### 11.4 Math/numeric functions

```sql
SELECT
    ROUND(1234.5678, 2)   AS Rounded,         -- 1234.5700
    CEILING(1234.1)       AS CeilingVal,      -- 1235
    FLOOR(1234.9)         AS FloorVal,        -- 1234
    ABS(-50)              AS AbsoluteVal,     -- 50
    POWER(2, 10)          AS PowerVal,        -- 1024
    SQRT(16)              AS SquareRoot,      -- 4
    (Salary / 12)         AS MonthlySalary
FROM Employees;
```

### Common pitfalls
- Using `+` to concatenate strings when a column might be `NULL` → entire result becomes `NULL` silently; prefer `CONCAT()` (NULL-safe, treats NULL as empty string).
- `LEN()` strips **trailing** spaces but not leading ones — a common trick question (`DATALENGTH()` counts raw bytes, including all spaces).
- `GETDATE()` returns server local time — `GETUTCDATE()`/`SYSUTCDATETIME()` should be used for time-zone-independent storage.
- `ROUND()` vs display formatting — `ROUND(1234.5678, 2)` still stores as `1234.5700` (a DECIMAL with the same scale), it does not truncate trailing digits/change the column's declared scale by itself.
- `COUNT(column)` vs `COUNT(*)` confusion when NULLs are present in the column.

---

## 12. Scalar-Valued Functions

A **scalar-valued user-defined function (UDF)** returns a single value of a specified data type and can be used inline in a `SELECT`/`WHERE` clause.

### Syntax

```sql
CREATE [ OR ALTER ] FUNCTION dbo.fn_GetAnnualSalary (@MonthlySalary DECIMAL(10,2))
RETURNS DECIMAL(12,2)
AS
BEGIN
    RETURN @MonthlySalary * 12;
END;
GO

-- Usage: must schema-qualify (dbo.) and cannot omit parentheses even with no args
SELECT EmployeeID, Salary, dbo.fn_GetAnnualSalary(Salary) AS AnnualSalary
FROM Employees;
```

### Multi-statement scalar function (uses local variables/logic)

```sql
CREATE OR ALTER FUNCTION dbo.fn_GetExperienceLevel (@HireDate DATE)
RETURNS VARCHAR(20)
AS
BEGIN
    DECLARE @Years INT = DATEDIFF(YEAR, @HireDate, GETDATE());
    DECLARE @Level VARCHAR(20);

    IF @Years >= 5
        SET @Level = 'Senior';
    ELSE IF @Years >= 2
        SET @Level = 'Mid-level';
    ELSE
        SET @Level = 'Junior';

    RETURN @Level;
END;
GO

SELECT FirstName, HireDate, dbo.fn_GetExperienceLevel(HireDate) AS ExperienceLevel
FROM Employees;

DROP FUNCTION dbo.fn_GetExperienceLevel;
```

### Determinism: `SCHEMABINDING` and `WITH RETURNS NULL ON NULL INPUT`

```sql
CREATE OR ALTER FUNCTION dbo.fn_FullName (@First VARCHAR(50), @Last VARCHAR(50))
RETURNS VARCHAR(101)
WITH SCHEMABINDING                 -- prevents changes to underlying objects the function depends on
AS
BEGIN
    RETURN @First + ' ' + @Last;
END;
GO
```

### Common pitfalls
- **Performance**: scalar UDFs invoked row-by-row in a `SELECT` over a large table can severely degrade performance (traditionally not inlined by the optimizer; SQL Server 2019+ **Scalar UDF Inlining** improves many simple cases automatically under compatibility level 150+).
- Forgetting the schema prefix (`dbo.`) — calling just `fn_GetAnnualSalary(Salary)` without `dbo.` fails (built-in functions don't need a prefix, but UDFs almost always do).
- A scalar function **must** have a `RETURN` statement that is reached in every code path, or it errors at execution.
- Cannot use scalar UDFs to perform DML on permanent tables, nor call non-deterministic system functions causing security/replication concerns inside `SCHEMABINDING` functions in certain contexts.

---

## 13. Table-Valued Functions

A **Table-Valued Function (TVF)** returns a **table** that can be queried like a regular table/view, by joining or filtering it in a `FROM` clause.

### 13.1 Inline Table-Valued Function (ITVF)

- Contains a **single `RETURN (SELECT ...)`** statement — no `BEGIN...END` body, no local variables.
- The optimizer treats it almost like a parameterized **view** — it gets expanded/inlined into the calling query, so it is **generally much faster** than a multi-statement TVF.

```sql
CREATE OR ALTER FUNCTION dbo.fn_EmployeesByDept (@DeptID INT)
RETURNS TABLE
AS
RETURN
(
    SELECT EmployeeID, FirstName, LastName, Salary
    FROM Employees
    WHERE DepartmentID = @DeptID
);
GO

-- Usage: queried like a table, can filter/join/order further
SELECT * FROM dbo.fn_EmployeesByDept(1) ORDER BY Salary DESC;

SELECT f.FirstName, f.Salary, d.DepartmentName
FROM dbo.fn_EmployeesByDept(1) f
INNER JOIN Departments d ON d.DepartmentID = 1;
```

### 13.2 Multi-Statement Table-Valued Function (MSTVF)

- Declares an explicit **return table variable** (`RETURNS @TableName TABLE (...)`), fills it using `INSERT` inside a `BEGIN...END` body, allowing procedural logic (loops, multiple statements) before returning.
- Optimizer **cannot** inline it into the calling query plan — treated as a black box with a fixed (historically assumed) row-count estimate, which can lead to poor plans on large data.

```sql
CREATE OR ALTER FUNCTION dbo.fn_DepartmentSummary ()
RETURNS @Summary TABLE
(
    DepartmentID   INT,
    DepartmentName VARCHAR(50),
    HeadCount      INT,
    TotalSalary    DECIMAL(14,2)
)
AS
BEGIN
    INSERT INTO @Summary (DepartmentID, DepartmentName, HeadCount, TotalSalary)
    SELECT d.DepartmentID, d.DepartmentName, COUNT(e.EmployeeID), SUM(ISNULL(e.Salary, 0))
    FROM Departments d
    LEFT JOIN Employees e ON e.DepartmentID = d.DepartmentID
    GROUP BY d.DepartmentID, d.DepartmentName;

    RETURN;
END;
GO

SELECT * FROM dbo.fn_DepartmentSummary() ORDER BY TotalSalary DESC;
```

**Inline TVF vs Multi-statement TVF vs Scalar UDF**

| Aspect | Inline TVF | Multi-statement TVF | Scalar UDF |
|---|---|---|---|
| Returns | Table (single `SELECT`) | Table (built via `INSERT`s into table var) | Single value |
| Body | No `BEGIN...END`; one `RETURN (SELECT...)` | `BEGIN...END` block with procedural logic | `BEGIN...END` block, one `RETURN value` |
| Optimizer treatment | Expanded/inlined like a view — best performance | Opaque "black box" — can cause poor cardinality estimates | Historically row-by-row (RBAR); 2019+ inlining helps simple cases |
| Can contain multiple statements/loops | No | Yes | Yes |
| Recommended for | Reusable parameterized "views" | Complex logic that genuinely needs procedural steps | Simple scalar calculations (prefer inlineable ones) |

### Common pitfalls
- Using a multi-statement TVF when an inline TVF would do — multi-statement TVFs are a very common **performance anti-pattern** on large tables.
- Forgetting the explicit `RETURN;` (no value) at the end of a multi-statement TVF body — required even though the table has already been populated via `INSERT`.
- Trying to add a `BEGIN...END` block to an inline TVF — syntax error; inline TVFs are strictly `RETURN (SELECT ...)`.
- Omitting parentheses when calling any TVF: `SELECT * FROM dbo.fn_EmployeesByDept(1)` — the `()` around arguments is mandatory even for table-valued calls in a `FROM` clause.

---

## 14. Debugging T-SQL in SSMS

SSMS includes a built-in **T-SQL Debugger** for stepping through procedures, functions, and scripts.

### Starting a debug session
- **Debug menu → Start Debugging** (or **Alt+F5**), instead of **Execute (F5)**.
- Works on ad-hoc scripts, stored procedure calls (`EXEC dbo.MyProc ...`), and functions.

### Key debugging features

| Feature | Shortcut / Location | Purpose |
|---|---|---|
| **Breakpoint** | Click left margin, or F9 | Pauses execution at that line |
| **Step Into** | F11 | Steps into a called procedure/function |
| **Step Over** | F10 | Executes the current line without stepping into called procs |
| **Step Out** | Shift+F11 | Finishes the current procedure and returns to the caller |
| **Locals window** | Debug → Windows → Locals | Shows current values of local variables/parameters in scope |
| **Watch window** | Debug → Windows → Watch | Lets you add specific variables/expressions to monitor |
| **Call Stack window** | Debug → Windows → Call Stack | Shows the chain of nested procedure/function calls |
| **Continue** | F5 (while debugging) | Resumes execution until the next breakpoint or end |
| **Stop Debugging** | Shift+F5 | Ends the debug session |

### Example debugging walkthrough
1. Open the stored procedure `dbo.GetDepartmentHeadCount` definition (or a script calling it).
2. Set a breakpoint (F9) on the `SELECT @HeadCount = COUNT(*) ...` line.
3. Press **Alt+F5** (Start Debugging) — execution pauses at the breakpoint.
4. Inspect `@DeptID` in the **Locals** window to confirm the parameter value received.
5. Use **F10 (Step Over)** to execute the line, then re-check `@HeadCount` in Locals.
6. Press **F5** to continue to completion, or **Shift+F5** to stop.

### Common pitfalls
- Debugging requires appropriate **permissions** (`ALTER` on the object, or `sysadmin`/the `db_owner` fixed role in many setups) — plain `db_datareader`/`db_datawriter` roles are often insufficient.
- Forgetting that **Step Into (F11)** only steps into T-SQL objects (procs/functions), not into client application code.
- Using **Execute (F5)** instead of **Start Debugging (Alt+F5)** — the script just runs to completion, ignoring breakpoints.
- Leaving a long-running transaction open mid-debug (paused at a breakpoint **inside** `BEGIN TRAN`) — blocks other sessions until you resume/stop.

---

## 15. Common Table Expressions (CTE)

A **CTE** is a temporary, named result set defined with a `WITH` clause, scoped to the **single statement** immediately following it (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, or `MERGE`).

### 15.1 Syntax

```sql
WITH cte_name [ (column_name [, ...n]) ]
AS
(
    CTE_query_definition
)
SELECT ... FROM cte_name ...;
```

### 15.2 Basic (non-recursive) CTE

```sql
WITH HighEarners AS
(
    SELECT EmployeeID, FirstName, LastName, Salary, DepartmentID
    FROM Employees
    WHERE Salary > 60000
)
SELECT h.FirstName, h.LastName, d.DepartmentName
FROM HighEarners h
INNER JOIN Departments d ON d.DepartmentID = h.DepartmentID;

-- Multiple CTEs in one WITH clause (comma-separated)
WITH DeptTotals AS
(
    SELECT DepartmentID, SUM(Salary) AS TotalSalary
    FROM Employees
    GROUP BY DepartmentID
),
DeptAvg AS
(
    SELECT DepartmentID, AVG(Salary) AS AvgSalary
    FROM Employees
    GROUP BY DepartmentID
)
SELECT t.DepartmentID, t.TotalSalary, a.AvgSalary
FROM DeptTotals t
JOIN DeptAvg a ON a.DepartmentID = t.DepartmentID;
```

### 15.3 Recursive CTE

A recursive CTE has an **anchor member** (base query), a **UNION ALL**, and a **recursive member** that references the CTE itself — used for hierarchies (e.g., employee → manager chains, org charts, bill-of-materials).

```sql
WITH OrgChart AS
(
    -- Anchor member: top-level employees (no manager)
    SELECT EmployeeID, FirstName, LastName, ManagerID, 0 AS Level
    FROM Employees
    WHERE ManagerID IS NULL

    UNION ALL

    -- Recursive member: joins back to the CTE itself
    SELECT e.EmployeeID, e.FirstName, e.LastName, e.ManagerID, o.Level + 1
    FROM Employees e
    INNER JOIN OrgChart o ON e.ManagerID = o.EmployeeID
)
SELECT EmployeeID, FirstName, LastName, Level
FROM OrgChart
ORDER BY Level, EmployeeID
OPTION (MAXRECURSION 100);     -- optional: default limit is 100; 0 = unlimited (risk of infinite loop)
```

**Output**: Starting from Asha Rao and Neha Verma and Meera Iyer (`ManagerID IS NULL`, Level 0), then Vikram Shah (reports to Asha, Level 1) and Rahul Gupta (reports to Neha, Level 1), building a hierarchy depth-first per the recursive join.

### CTE vs Subquery vs View vs Temp Table

| Aspect | CTE | Derived Table (subquery) | View | Temp Table |
|---|---|---|---|---|
| Scope | One statement | One statement | Persisted object, reusable across sessions | Session/batch, physical rows |
| Can be recursive | Yes | No | No (not directly) | N/A |
| Materialized/stored | No (expands into query each reference) | No | No (just stored query text, unless indexed view) | Yes (physical rows in `tempdb`) |
| Readability for complex/multi-step logic | High (named, sequential steps) | Lower (nested) | High (but persisted, needs DDL permission) | High, but extra I/O overhead |
| Can be referenced multiple times within the **same** statement | Yes | No (must repeat subquery) | Yes | Yes |
| Indexable | No | No | Only if `WITH SCHEMABINDING` + indexed view | Yes |

### Common pitfalls
- Forgetting a CTE is only valid for the **single statement immediately following it** — cannot `SELECT` from it in an unrelated later statement.
- Omitting `MAXRECURSION` consideration on deep hierarchies — default cap is **100** levels; exceeding it throws an error (not a silent truncation).
- Column count/order mismatch between anchor and recursive members in a recursive CTE — both `SELECT`s must return the **same number of columns with compatible types**.
- Using aggregate functions/`ORDER BY`/`GROUP BY`/`TOP` directly inside the **recursive member** of a recursive CTE (mostly disallowed) — these restrictions commonly trip up learners.
- A semicolon (or lack of one) before `WITH` — if the preceding statement isn't terminated, `WITH` can be misparsed; best practice: always terminate the statement before a CTE with `;`.

---

## 16. MERGE Statement

`MERGE` performs **INSERT, UPDATE, and DELETE** in a single statement by comparing a **source** to a **target** — commonly called an "upsert" (update-or-insert), plus optional delete-on-no-match.

### 16.1 Syntax

```sql
MERGE [ INTO ] target_table [ AS target_alias ]
USING source_table_or_query [ AS source_alias ]
ON merge_search_condition
WHEN MATCHED [ AND clause_search_condition ] THEN
    { UPDATE SET col = value [, ...n] | DELETE }
WHEN NOT MATCHED [ BY TARGET ] [ AND clause_search_condition ] THEN
    INSERT ( column_list ) VALUES ( values_list )
WHEN NOT MATCHED BY SOURCE [ AND clause_search_condition ] THEN
    { UPDATE SET col = value [, ...n] | DELETE }
[ OUTPUT $action, inserted.*, deleted.* ]
;   -- the terminating semicolon is REQUIRED
```

### 16.2 Worked example

Suppose a staging table holds the latest salary feed from an HR system, and we want to synchronize it into `Employees`:

```sql
CREATE TABLE #StagingSalaries
(
    EmployeeID INT PRIMARY KEY,
    NewSalary  DECIMAL(10,2)
);

INSERT INTO #StagingSalaries VALUES
(1, 80000),    -- existing employee -> UPDATE
(2, 70000),    -- existing employee -> UPDATE
(999, 45000);  -- new employee ID not present in Employees -> no INSERT here (FK would fail);
               -- in practice NOT MATCHED usually inserts into a table without such constraints

MERGE INTO Employees AS tgt
USING #StagingSalaries AS src
ON tgt.EmployeeID = src.EmployeeID
WHEN MATCHED AND tgt.Salary <> src.NewSalary THEN
    UPDATE SET tgt.Salary = src.NewSalary
WHEN NOT MATCHED BY TARGET THEN
    INSERT (EmployeeID, FirstName, LastName, Email, Salary, HireDate)
    VALUES (src.EmployeeID, 'Unknown', 'Unknown', CONCAT('emp', src.EmployeeID, '@co.com'), src.NewSalary, GETDATE())
WHEN NOT MATCHED BY SOURCE THEN
    UPDATE SET tgt.Salary = tgt.Salary   -- no-op example; could DELETE instead
OUTPUT $action, inserted.EmployeeID, deleted.Salary AS OldSalary, inserted.Salary AS NewSalary;

DROP TABLE #StagingSalaries;
```

**Output explanation**: `$action` in the `OUTPUT` clause returns the literal string `'UPDATE'`, `'INSERT'`, or `'DELETE'` per affected row, letting you audit exactly what MERGE did to each row.

### MATCHED clause reference

| Clause | Meaning |
|---|---|
| `WHEN MATCHED` | Row exists in **both** source and target (joined on `ON` condition) — typically `UPDATE` (or `DELETE`) |
| `WHEN NOT MATCHED [BY TARGET]` | Row exists in source but **not** in target — typically `INSERT` |
| `WHEN NOT MATCHED BY SOURCE` | Row exists in target but **not** in source — typically `DELETE` (or `UPDATE` to flag it) |

### Common pitfalls
- Forgetting the **terminating semicolon** — `MERGE` is one of the few statements where SQL Server **enforces** it; omitting it is a syntax error.
- Assuming `MERGE` is always faster than separate `INSERT`/`UPDATE`/`DELETE` statements — on some workloads, well-indexed separate statements can perform comparably or better; `MERGE` is about **atomicity/readability**, not guaranteed speed.
- Known historical concurrency/race-condition edge cases with `MERGE` under high concurrency (Microsoft has documented rare issues) — for simple single-threaded ETL/batch loads it's safe and idiomatic.
- Using `WHEN MATCHED` more than twice, or in the wrong order relative to `AND` conditions — only up to **two** `WHEN MATCHED` clauses are allowed (one with `UPDATE`, one with `DELETE`, differentiated by `AND` conditions), and at most one each of `NOT MATCHED [BY TARGET]` and `NOT MATCHED BY SOURCE`.
- Forgetting that `WHEN NOT MATCHED BY SOURCE` operates on **target** rows that have no source match — a common source of accidental mass deletes if the source result set is incomplete (e.g., a `WHERE` filter excluded rows that should NOT be deleted).

---

## 17. PIVOT and UNPIVOT

`PIVOT` rotates **row values into columns** (with aggregation); `UNPIVOT` does the reverse — **columns into rows**.

### 17.1 PIVOT syntax

```sql
SELECT <non-pivoted column(s)>, [first_pivoted_col], [second_pivoted_col], ...
FROM ( <source query> ) AS SourceAlias
PIVOT
(
    <aggregate_function>(<column_to_aggregate>)
    FOR <column_whose_values_become_columns> IN ( [first_pivoted_col], [second_pivoted_col], ... )
) AS PivotAlias;
```

### 17.2 Worked example

Show total salary per department, pivoted so each department is its own column:

```sql
SELECT 'TotalSalary' AS Metric, [IT], [HR], [Finance], [Sales]
FROM
(
    SELECT d.DepartmentName, e.Salary
    FROM Employees e
    INNER JOIN Departments d ON d.DepartmentID = e.DepartmentID
) AS SourceData
PIVOT
(
    SUM(Salary)
    FOR DepartmentName IN ([IT], [HR], [Finance], [Sales])
) AS PivotTable;
```

**Output explanation**: Instead of 4 rows (one per department), the result is **1 row** with 4 columns (`IT`, `HR`, `Finance`, `Sales`), each holding the `SUM(Salary)` for that department. Departments not present in the data return `NULL` for that column (no `IT` row exists → `NULL`, unless matching rows exist).

### 17.3 UNPIVOT syntax and example

```sql
-- Starting from an already-pivoted shape, reverse it back to rows
SELECT Metric, DepartmentName, Amount
FROM
(
    SELECT 'TotalSalary' AS Metric, 500000 AS IT, 300000 AS HR, 250000 AS Finance, 180000 AS Sales
) AS SourceData
UNPIVOT
(
    Amount FOR DepartmentName IN ([IT], [HR], [Finance], [Sales])
) AS UnpivotTable;
```

**Output**: 4 rows — `('TotalSalary','IT',500000)`, `('TotalSalary','HR',300000)`, `('TotalSalary','Finance',250000)`, `('TotalSalary','Sales',180000)`.

**PIVOT vs UNPIVOT**

| Aspect | `PIVOT` | `UNPIVOT` |
|---|---|---|
| Direction | Rows → Columns | Columns → Rows |
| Requires aggregation | Yes (`SUM`, `COUNT`, `AVG`, etc.) | No aggregation — just reshaping |
| Typical use case | Reporting/dashboard-style cross-tab summaries | Normalizing a wide/denormalized table back into rows |
| Column list (`IN (...)`) must be known | Yes, at query-write time (static) — dynamic PIVOT needs dynamic SQL | Yes, same limitation |

### Common pitfalls
- The pivoted column **values** must be **hardcoded literals** in the `IN (...)` list at compile time — a fully dynamic set of departments requires building and executing **dynamic SQL** (`sp_executesql`).
- Forgetting to wrap the source query in a derived table (`FROM (...) AS SourceAlias`) — `PIVOT`/`UNPIVOT` operate on a table expression, not directly on a base table with extra unrelated columns.
- Including extra non-grouping columns in the source query that aren't part of the `PIVOT`'s implicit `GROUP BY` — causes unintended extra row granularity (every included column becomes part of the automatic grouping).
- Bracket/quoting requirements for column names that aren't valid identifiers (e.g., spaces, reserved words) in the `IN (...)` list — must use `[Column Name]`.

---

## 18. Pagination

Pagination retrieves a specific **"page"** (subset) of rows from a larger result set — essential for UI grids/APIs that don't want to return millions of rows at once.

### 18.1 OFFSET-FETCH (SQL Server 2012+, preferred)

```sql
SELECT EmployeeID, FirstName, LastName, Salary
FROM Employees
ORDER BY EmployeeID                 -- ORDER BY is MANDATORY with OFFSET-FETCH
OFFSET 0 ROWS                       -- skip 0 rows (page 1)
FETCH NEXT 3 ROWS ONLY;             -- return next 3 rows

-- Page 2 (rows 4-6), assuming page size = 3
SELECT EmployeeID, FirstName, LastName, Salary
FROM Employees
ORDER BY EmployeeID
OFFSET 3 ROWS
FETCH NEXT 3 ROWS ONLY;

-- Parameterized paging pattern
DECLARE @PageNumber INT = 2, @PageSize INT = 3;
SELECT EmployeeID, FirstName, LastName, Salary
FROM Employees
ORDER BY EmployeeID
OFFSET (@PageNumber - 1) * @PageSize ROWS
FETCH NEXT @PageSize ROWS ONLY;
```

### 18.2 ROW_NUMBER() approach (pre-2012-compatible pattern, still widely used)

```sql
WITH NumberedEmployees AS
(
    SELECT EmployeeID, FirstName, LastName, Salary,
           ROW_NUMBER() OVER (ORDER BY EmployeeID) AS RowNum
    FROM Employees
)
SELECT EmployeeID, FirstName, LastName, Salary
FROM NumberedEmployees
WHERE RowNum BETWEEN 4 AND 6;     -- page 2 of page size 3
```

**OFFSET-FETCH vs ROW_NUMBER() paging**

| Aspect | `OFFSET...FETCH` | `ROW_NUMBER()` + CTE/subquery |
|---|---|---|
| SQL Server version | 2012+ | All versions (works even pre-2012) |
| Syntax complexity | Simpler, reads naturally after `ORDER BY` | More verbose — needs a CTE/derived table wrapper |
| Requires `ORDER BY` | Yes (mandatory) | Yes, inside the `OVER()` clause |
| Can combine with `TOP` in same `SELECT` | No (`OFFSET` and `TOP` are mutually exclusive in one query) | Not applicable — filtering done via `WHERE RowNum BETWEEN...` |
| Flexibility for complex ranking needs (ties, partitions) | Limited | More flexible — can combine with `PARTITION BY`, `RANK()`, `DENSE_RANK()` |
| General recommendation | Preferred for simple paging in modern SQL Server | Use when you need per-group numbering or pre-2012 compatibility |

### Common pitfalls
- Omitting `ORDER BY` with `OFFSET...FETCH` — **not allowed**; SQL Server requires a deterministic order to make paging meaningful (raises an error if `ORDER BY` is missing).
- Using `OFFSET` without `FETCH` is legal (skips rows, returns all the rest) but `FETCH` without `OFFSET` is **not** legal — `OFFSET 0 ROWS` must be present even if you don't want to skip anything.
- Non-unique `ORDER BY` columns (e.g., paging by `DepartmentID` alone, with ties) can return **inconsistent results across pages** (same row appearing on two pages, or a row skipped) — always include a unique tiebreaker column (like the primary key) in `ORDER BY`.
- Forgetting `FETCH NEXT n ROWS ONLY` — writing `FETCH NEXT n ROWS` without `ONLY` is a syntax error; `ONLY` is mandatory.
- Large `OFFSET` values on big tables can still be slow (`OFFSET` still has to count/skip through rows) — not a true "seek" to the target page without an appropriately ordered index.

---

## 19. Triggers

A **trigger** is special stored-procedure-like code that **automatically fires** in response to a DML event (`INSERT`, `UPDATE`, `DELETE`) against a table or view — it cannot be invoked directly with `EXEC`.

### 19.1 Syntax

```sql
CREATE [ OR ALTER ] TRIGGER [schema_name.]trigger_name
ON { table | view }
{ FOR | AFTER | INSTEAD OF } { [INSERT] [,] [UPDATE] [,] [DELETE] }
AS
BEGIN
    -- trigger body: reference INSERTED and/or DELETED pseudo-tables
END;
```

### 19.2 The INSERTED and DELETED pseudo-tables

| Pseudo-table | Populated for | Contains |
|---|---|---|
| `inserted` | `INSERT`, `UPDATE` | The **new** row values |
| `deleted` | `DELETE`, `UPDATE` | The **old** row values |

> For `UPDATE`, **both** `inserted` (new values) and `deleted` (old values) are populated simultaneously — you can join them on the primary key to detect exactly which columns changed.

### 19.3 AFTER trigger (most common — fires after the DML operation completes)

```sql
CREATE TABLE EmployeeAudit
(
    AuditID     INT IDENTITY PRIMARY KEY,
    EmployeeID  INT,
    OldSalary   DECIMAL(10,2),
    NewSalary   DECIMAL(10,2),
    ChangedAt   DATETIME DEFAULT GETDATE()
);
GO

CREATE OR ALTER TRIGGER trg_Employees_AuditSalary
ON Employees
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;

    IF UPDATE(Salary)   -- only log if the Salary column was part of the UPDATE statement
    BEGIN
        INSERT INTO EmployeeAudit (EmployeeID, OldSalary, NewSalary)
        SELECT i.EmployeeID, d.Salary, i.Salary
        FROM inserted i
        INNER JOIN deleted d ON d.EmployeeID = i.EmployeeID
        WHERE i.Salary <> d.Salary;
    END
END;
GO

UPDATE Employees SET Salary = Salary * 1.05 WHERE DepartmentID = 1;
SELECT * FROM EmployeeAudit;   -- shows old/new salary rows logged automatically
```

### 19.4 INSTEAD OF trigger (replaces the DML operation entirely — commonly used on views)

```sql
CREATE OR ALTER TRIGGER trg_Employees_PreventDelete
ON Employees
INSTEAD OF DELETE
AS
BEGIN
    SET NOCOUNT ON;
    PRINT 'Deletion blocked: employees cannot be hard-deleted. Consider a soft-delete flag instead.';
    -- NOTE: because this is INSTEAD OF, the original DELETE never actually runs unless re-issued explicitly here
END;
GO

DELETE FROM Employees WHERE EmployeeID = 6;   -- row is NOT deleted; message is printed instead
```

**AFTER vs INSTEAD OF triggers**

| Aspect | `AFTER` (a.k.a. `FOR`) | `INSTEAD OF` |
|---|---|---|
| Timing | Fires **after** the triggering DML has been applied (but before transaction commit) | Fires **in place of** the triggering DML — the original statement never runs unless re-executed in the trigger body |
| Allowed on | Tables only | Tables and **views** (lets you make an otherwise non-updatable view updatable) |
| Number per table/event | Multiple allowed (order controllable via `sp_settriggerorder`) | Only **one** per DML event per table/view |
| Typical use case | Auditing, cascading updates, enforcing complex business rules after the fact | Validation/blocking before changes land, enabling updatable views, soft-delete enforcement |
| Access to `inserted`/`deleted` | Yes (reflects what was actually written) | Yes (reflects what *would* have been written had the statement run) |

### 19.5 Other important notes
- Triggers fire **once per statement**, not once per row — always use **set-based logic** against `inserted`/`deleted` (which may contain 0, 1, or many rows), never assume a single-row update.
- `DISABLE TRIGGER trg_name ON Employees;` / `ENABLE TRIGGER trg_name ON Employees;` — temporarily turn a trigger off/on without dropping it.
- `DROP TRIGGER trg_Employees_AuditSalary;`

### Common pitfalls
- Writing trigger logic assuming only **one row** is affected (`SELECT @ID = EmployeeID FROM inserted`) — breaks/returns wrong results for multi-row `UPDATE`/`INSERT` statements; must use set-based joins instead.
- Forgetting `IF UPDATE(ColumnName)` to check whether a **specific column** was part of the `UPDATE` statement's column list — without it, the trigger logic can run/log even when an unrelated column changed.
- Creating recursive triggers unintentionally (a trigger's own DML causes it to fire again) — controlled by the `RECURSIVE_TRIGGERS` database option (OFF by default for direct recursion, but indirect/cross-table recursion still needs care).
- Assuming `INSTEAD OF DELETE` still lets the delete happen automatically — it does **not**; you must explicitly re-issue the operation inside the trigger body if you want it to actually occur after your custom logic.
- Triggers add overhead to every matching DML statement — overusing them (e.g., several `AFTER` triggers doing expensive logic) can slow down high-throughput OLTP tables.

---

## 20. Master Comparison Tables

### DELETE vs TRUNCATE vs DROP (recap)

| Aspect | DELETE | TRUNCATE | DROP |
|---|---|---|---|
| Category | DML | DDL | DDL |
| Rows removed | Filtered or all | All only | Table removed entirely |
| Logging | Row-by-row | Minimal (page) | Metadata |
| Triggers fire | Yes | No | No |

### Stored Procedure vs Function vs Trigger

| Aspect | Stored Procedure | Function | Trigger |
|---|---|---|---|
| Invocation | Explicit `EXEC` | Called inline in `SELECT`/`WHERE`/`FROM` | Automatic, fired by DML event |
| Returns | Result sets, OUTPUT params, INT return code | Scalar value or table | Nothing directly (acts via side effects) |
| Can perform DML on base tables | Yes | No | Yes |
| Can use `TRY...CATCH`/transactions | Yes | No | Yes |
| Typical use | Encapsulated business logic, callable on demand | Reusable inline calculation/lookup | Auditing, enforcing rules, cascading changes automatically |

### Inline TVF vs Multi-statement TVF vs Scalar Function (recap)

| Aspect | Inline TVF | Multi-statement TVF | Scalar Function |
|---|---|---|---|
| Returns | Table (single SELECT) | Table (populated via INSERT) | Single value |
| Optimizer inlines it | Yes | No | Partially (2019+ inlining for simple cases) |
| Performance | Best | Can be poor on large data | Can be poor row-by-row (RBAR) unless inlined |

### MERGE vs separate INSERT/UPDATE/DELETE

| Aspect | `MERGE` | Separate statements |
|---|---|---|
| Atomicity | Single statement, single plan | Multiple statements (wrap in explicit transaction for atomicity) |
| Readability | One place to see sync logic | Logic spread across 2–3 statements |
| Performance | Comparable, sometimes better for large sync/ETL jobs | Can be faster for very targeted single-type operations with good indexes |

### OFFSET-FETCH vs ROW_NUMBER() paging (recap)

| Aspect | OFFSET-FETCH | ROW_NUMBER() |
|---|---|---|
| Version | 2012+ | All versions |
| Needs CTE/subquery wrapper | No | Yes |
| Good for partitioned/grouped ranking too | No | Yes |

### AFTER vs INSTEAD OF triggers (recap)

| Aspect | AFTER | INSTEAD OF |
|---|---|---|
| Fires | After DML applied | In place of DML |
| Works on views | No | Yes |
| Count allowed per event | Multiple | One |

---

## 21. Likely FA/Exam Questions with Model Answers

**Q1. What is the difference between `SCOPE_IDENTITY()`, `@@IDENTITY`, and `IDENT_CURRENT()`?**
> `SCOPE_IDENTITY()` returns the last identity value generated in the **current session and current scope** (safest, recommended). `@@IDENTITY` returns the last identity generated in the current session **regardless of scope**, so it can return an unexpected value if a trigger also performs an identity insert. `IDENT_CURRENT('table')` returns the last identity value for a **specific table across any session**, making it unsafe under concurrent access.

**Q2. Why must `CREATE PROCEDURE` be the first statement in a batch?**
> Because `CREATE PROCEDURE` (like `CREATE FUNCTION`, `CREATE VIEW`, `CREATE TRIGGER`) compiles as a self-contained unit, and the SQL Server parser requires these object-creation statements to be the only/first statement submitted in their batch; combining them with preceding statements in the same batch causes a syntax error.

**Q3. What is the difference between an `OUTPUT` parameter and a `RETURN` value in a stored procedure?**
> An `OUTPUT` parameter can carry **any data type** and **multiple values** back to the caller, and must be declared with `OUTPUT` both in the procedure definition and at the `EXEC` call site. A `RETURN` value is a **single `INT`** status/error code, typically used to signal success/failure rather than business data.

**Q4. Why can't you use a stored procedure directly inside a `SELECT` statement, but you can use a function?**
> Stored procedures can return multiple result sets, have side effects (DML, transactions), and aren't guaranteed to return a single deterministic value/table — making them unsuitable for inline composition. Functions are restricted (no side effects, single return value/table), which is exactly what the query processor needs to safely embed them inline.

**Q5. What is the key performance difference between an inline table-valued function and a multi-statement table-valued function?**
> An inline TVF has a single `RETURN (SELECT...)` and is expanded/inlined by the optimizer like a parameterized view, allowing full cost-based optimization with the calling query. A multi-statement TVF populates a declared return table variable procedurally inside `BEGIN...END`, which the optimizer treats as an opaque black box with a fixed row estimate — this can cause poor execution plans on larger data sets.

**Q6. Write a query to find the second-highest salary using a CTE and `ROW_NUMBER()`.**
```sql
WITH RankedSalaries AS
(
    SELECT Salary, ROW_NUMBER() OVER (ORDER BY Salary DESC) AS rn
    FROM Employees
)
SELECT Salary FROM RankedSalaries WHERE rn = 2;
```

**Q7. What does the `MERGE` statement's `WHEN NOT MATCHED BY SOURCE` clause do, and what is a common risk with it?**
> It identifies rows that exist in the **target** table but have no matching row in the **source**, letting you `UPDATE` or `DELETE` them (e.g., to remove records no longer present in a feed). The risk is accidental mass deletion/updates if the source query is incomplete or filtered — rows the author didn't intend to affect may be treated as "missing from source."

**Q8. Why is `ORDER BY` mandatory with `OFFSET...FETCH`, and what pitfall arises from a non-unique sort column?**
> SQL Server needs a deterministic row order to make "skip N, take M" meaningful and repeatable; without `ORDER BY`, page boundaries would be undefined. If the `ORDER BY` column(s) aren't unique (ties exist), different executions/pages can return duplicate rows or skip rows entirely across page boundaries — always add a unique tiebreaker column (e.g., the primary key).

**Q9. What's the difference between `PIVOT` and using conditional aggregation (`SUM(CASE WHEN ... THEN ... END)`)?**
> Functionally they can produce the same result — `PIVOT` is syntactic sugar that reads more cleanly for simple rotate-and-aggregate scenarios, but the pivoted column list must be static (hardcoded) at query-write time in both approaches (unless using dynamic SQL). Conditional aggregation (`CASE` + `SUM`/`COUNT`) is more flexible for custom conditions beyond a simple equality match on one column.

**Q10. Explain why a trigger should never assume only one row is affected.**
> DML statements can affect multiple rows in a single statement (e.g., `UPDATE Employees SET Salary = Salary*1.1 WHERE DepartmentID=1` affects many rows at once), and the trigger fires **once per statement**, not once per row. The `inserted`/`deleted` pseudo-tables can therefore contain 0, 1, or many rows — trigger logic must use set-based SQL (joins/aggregates against `inserted`/`deleted`) rather than scalar variable assignment assuming a single row.

**Q11. What happens if you forget `IF UPDATE(ColumnName)` in an `AFTER UPDATE` trigger meant to only react to a specific column change?**
> The trigger body executes for **every** `UPDATE` statement against the table, regardless of which columns were actually changed, potentially logging/auditing or taking action even when the column of interest wasn't modified — wasting work and polluting audit tables with irrelevant entries.

**Q12. Compare `AFTER` and `INSTEAD OF` triggers in terms of where they can be applied and how many are allowed.**
> `AFTER` triggers can only be created on **tables** and multiple `AFTER` triggers for the same event are allowed (their firing order can be influenced with `sp_settriggerorder`). `INSTEAD OF` triggers can be created on **tables or views** (notably enabling updatable views), but only **one** `INSTEAD OF` trigger per DML event is allowed per table/view.

**Q13. Why might a `MERGE` statement fail to compile with a syntax error even though the logic looks correct?**
> The most common cause is a **missing terminating semicolon** — `MERGE` is one of the few T-SQL statements where the trailing `;` is mandatory, not just best practice.

**Q14. What is the main advantage of `CREATE OR ALTER` over the older `DROP ... IF EXISTS` + `CREATE` pattern?**
> `CREATE OR ALTER` (SQL Server 2016 SP1+) lets you redeploy a procedure/function/view/trigger in a single statement without first dropping it — this preserves existing **permissions** (`GRANT`/`DENY` on the object) that would otherwise be lost when the object is dropped and recreated from scratch.

**Q15. Give one scenario each where you would choose (a) a scalar function, (b) an inline TVF, (c) a multi-statement TVF, (d) a stored procedure.**
> (a) Scalar function — computing a single derived value inline in a `SELECT`, e.g., `dbo.fn_GetAnnualSalary(Salary)`. (b) Inline TVF — a reusable parameterized filter/view, e.g., `dbo.fn_EmployeesByDept(@DeptID)` used in joins. (c) Multi-statement TVF — when genuinely procedural, multi-step logic is needed to build the result set (e.g., iterative/recursive business rules not expressible as one `SELECT`). (d) Stored procedure — encapsulated business operations involving DML, transactions, or multiple result sets/OUTPUT values, invoked explicitly by an application.

---
