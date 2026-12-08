# Module 4: Developing Data Access Layer using Entity Framework Core

> Targets .NET 10 / EF Core 10 / C# 14 — project files use `net10.0` and NuGet packages/`dotnet-ef` are pinned to version `10.0.0`.

---

## Table of Contents

**Day 1**
1. [Environment Setup with NuGet Packages](#1-environment-setup-with-nuget-packages)
2. [Scaffolding (Database First Reverse Engineering)](#2-scaffolding-database-first-reverse-engineering)
3. [DB First Approach — CREATE and READ Operations](#3-db-first-approach--create-and-read-operations)

**Day 2**
4. [DB First Approach — UPDATE and DELETE Operations](#4-db-first-approach--update-and-delete-operations)
5. [Invoking User-Defined Stored Procedures (USP) from EF Core](#5-invoking-user-defined-stored-procedures-usp-from-ef-core)
6. [Table-Valued Functions and Scalar Functions in EF Core](#6-table-valued-functions-and-scalar-functions-in-ef-core)

**Day 3**
7. [Introduction to Code First Approach](#7-introduction-to-code-first-approach)
8. [Migrations — Add, Update, Remove (Full Workflow)](#8-migrations--add-update-remove-full-workflow)
9. [EDM Configuration: Conventions, Data Annotations, Fluent API](#9-edm-configuration-conventions-data-annotations-fluent-api)

**Reference**
10. [Comparison Tables](#10-comparison-tables)
11. [Common Pitfalls](#11-common-pitfalls)
12. [Likely FA/Exam Questions + Hands-on Exercise Ideas](#12-likely-faexam-questions--hands-on-exercise-ideas)

---

## 1. Environment Setup with NuGet Packages

### 1.1 Concept

Entity Framework Core (EF Core) is Microsoft's modern Object-Relational Mapper (ORM) for .NET — a library that lets you read/write a database using ordinary C# objects (called **entities**, e.g. a `Student` class) and LINQ queries, instead of writing SQL strings and manually mapping each column to a property. A **NuGet package** is just a reusable library you add to your project (similar to an npm/pip package); EF Core itself ships as a set of NuGet packages, and to use EF Core with SQL Server specifically you need three of them:

| Package | Purpose |
|---|---|
| `Microsoft.EntityFrameworkCore.SqlServer` | The SQL Server **database provider** — translates LINQ to T-SQL, manages connections for SQL Server/Azure SQL. |
| `Microsoft.EntityFrameworkCore.Tools` | Enables **PMC (Package Manager Console)** commands in Visual Studio: `Add-Migration`, `Update-Database`, `Scaffold-DbContext`, `Remove-Migration`. |
| `Microsoft.EntityFrameworkCore.Design` | Shared **design-time** logic used by both PMC and the `dotnet ef` CLI tool (scaffolding, migrations code generation). Required in the **startup project**. |
| `Microsoft.EntityFrameworkCore` | Core EF Core runtime (brought in transitively by the provider package, but can be referenced explicitly). |

> Always match major versions across these packages — mixing e.g. `SqlServer 10.0.0` with `Tools 9.0.0` causes build/runtime mismatches.

### 1.2 Creating the Project

Scaffold a plain console (or class-library) project and target `net10.0`, then add the EF Core packages to it.

```powershell
dotnet new console -n EfCoreDemo -f net10.0
cd EfCoreDemo
```

After adding the packages above, the project file looks like this — note the `PackageReference` entries for the three EF Core packages and `TargetFramework` set to `net10.0`:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <LangVersion>14.0</LangVersion>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="10.0.0">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="10.0.0">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
    </PackageReference>
  </ItemGroup>

</Project>
```

### 1.3 Installing via PMC (Visual Studio)

If you're in Visual Studio, the Package Manager Console (PMC) `Install-Package` cmdlet adds the reference to the `.csproj` and restores it in one step:

```powershell
Install-Package Microsoft.EntityFrameworkCore.SqlServer -Version 10.0.0
Install-Package Microsoft.EntityFrameworkCore.Tools -Version 10.0.0
Install-Package Microsoft.EntityFrameworkCore.Design -Version 10.0.0
```

### 1.4 Installing via .NET CLI

Outside Visual Studio (or in a terminal), `dotnet add package` does the same thing:

```powershell
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 10.0.0
dotnet add package Microsoft.EntityFrameworkCore.Tools --version 10.0.0
dotnet add package Microsoft.EntityFrameworkCore.Design --version 10.0.0
```

### 1.5 Installing / Updating the `dotnet-ef` Global CLI Tool

The CLI (`dotnet ef ...`) is a separate global tool from the Design/Tools NuGet packages; both are needed for CLI-based workflows.

```powershell
# Fresh install (global)
dotnet tool install --global dotnet-ef --version 10.0.0

# Update an existing install to the latest 10.x
dotnet tool update --global dotnet-ef

# Verify
dotnet ef --version
```

### 1.6 Connection Strings

A **connection string** is just a single line of text that tells a data-access library everything it needs to reach a specific database: which server/machine it's on, which database name on that server, and how to log in (Windows login vs a SQL username/password). EF Core doesn't invent its own format — it reuses the same connection string format as plain ADO.NET/`SqlConnection`. You'll pass this string to EF Core once, and from then on EF Core uses it for every query automatically — you never type the server address again anywhere else in your code.

Store connection strings in `appsettings.json` (ASP.NET Core projects) or a config class for console apps, rather than typing them directly into your C# code. Never hard-code credentials in source control.

```json
{
  "ConnectionStrings": {
    "SchoolDb": "Server=localhost;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

Common connection-string variants:

```text
// Windows Authentication (Trusted Connection)
Server=localhost;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;

// SQL Server Authentication
Server=localhost;Database=SchoolDB;User Id=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True;

// LocalDB (common in classroom/dev setups)
Server=(localdb)\\MSSQLLocalDB;Database=SchoolDB;Trusted_Connection=True;

// Azure SQL
Server=tcp:myserver.database.windows.net,1433;Database=SchoolDB;User ID=admin;Password=***;Encrypt=True;
```

> `TrustServerCertificate=True` is commonly needed in classroom setups because recent SqlClient versions enforce certificate validation by default (`Encrypt=True` is now the SqlClient default). Omitting it against a dev SQL Server with a self-signed cert throws `SqlException: A connection was successfully established... but then an error occurred during the pre-login handshake` or a certificate-chain trust error.

### 1.7 Wiring Up `DbContext` with the Connection String

Before this point you've only installed packages and written a connection string somewhere — nothing in your code actually uses EF Core yet. This section is where that happens, by introducing the one class every EF Core program needs: **`DbContext`**.

**What is a `DbContext`?** It's a class you write (you choose the name, e.g. `SchoolContext`) that inherits from EF Core's built-in `DbContext` base class. It represents "my connection/session to one particular database" — you create an instance of it whenever you want to talk to the database, use it to run queries or save changes, and it's the object every other piece of EF Core code in this module (`context.Students.Add(...)`, `context.SaveChangesAsync()`, etc.) is called on. Right now, at this early stage, the only job of `SchoolContext` is to know *which* database to connect to — that's what "wiring up" means here: connecting the `DbContext` class to the connection string from §1.6.

There are two ways to tell it which connection string to use:

**Option A — hard-code it inside the class itself**, by overriding a method called `OnConfiguring` (a method EF Core calls automatically, once, when the context is first created, specifically to ask "what database options should I use?"). This is simple but mixes configuration into your class, so it's mainly used for quick console-app demos:

```csharp
using Microsoft.EntityFrameworkCore;

public class SchoolContext : DbContext
{
    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlServer(
            "Server=localhost;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;");
    }
}
```

`UseSqlServer(...)` is the method that actually hands the connection string to the SQL Server provider package you installed in §1.1 — it's what makes `SchoolContext` a "SQL Server" context instead of, say, a PostgreSQL one.

**Option B — register it with Dependency Injection (DI) in an ASP.NET Core app's `Program.cs`.** This is the approach you'll actually use once you reach Module 5's Web API projects. `builder.Services.AddDbContext<SchoolContext>(...)` tells ASP.NET Core "whenever any of my code asks for a `SchoolContext`, construct one automatically and configure it with this connection string." You no longer `new SchoolContext()` yourself anywhere — the framework creates and hands you one when needed:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<SchoolContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("SchoolDb")));

var app = builder.Build();
```

`builder.Configuration.GetConnectionString("SchoolDb")` reads the `"SchoolDb"` entry under `"ConnectionStrings"` from `appsettings.json` (the file shown in §1.6) — this is why you put the string in that file instead of typing it directly here.

For now, in this module's examples, you'll mostly see Option A (`new SchoolContext()` directly) since it's simpler for console-app demos; just know that Option B is what a real ASP.NET Core project uses.

---

## 2. Scaffolding (Database First Reverse Engineering)

### 2.1 Concept

**Scaffolding** (a.k.a. **reverse engineering**) generates C# entity classes and a `DbContext` from an **existing database schema**. This is the backbone of the **Database First (DB First)** approach: the database is the source of truth, and code is generated to match it.

### 2.2 PMC Command (Visual Studio)

Run this in the Package Manager Console; it connects to the database, reads the schema, and writes out entity classes + a `DbContext`:

```powershell
Scaffold-DbContext "Server=localhost;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models -ContextDir Data -Context SchoolContext
```

Key switches:

| Switch | Meaning |
|---|---|
| `-OutputDir` | Folder for generated entity classes (e.g. `Models`). |
| `-ContextDir` | Folder for the generated `DbContext` class (e.g. `Data`). |
| `-Context` | Name to give the generated `DbContext` class. |
| `-Tables` | Restrict scaffolding to specific tables, e.g. `-Tables Student,Course`. |
| `-Schemas` | Restrict to specific schemas, e.g. `-Schemas dbo`. |
| `-DataAnnotations` | Generate Data Annotations in addition to Fluent API where possible. |
| `-UseDatabaseNames` | Keep exact DB names for tables/columns instead of pluralizing/pascal-casing. |
| `-Force` | Overwrite existing generated files. |
| `-NoOnConfiguring` | Don't generate the `OnConfiguring` method (useful when configuring the context via DI instead). |

### 2.3 Equivalent `dotnet ef` CLI Command

The same operation from a plain terminal, for non-Visual-Studio workflows (CI, VS Code, Rider):

```powershell
dotnet ef dbcontext scaffold "Server=localhost;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer --output-dir Models --context-dir Data --context SchoolContext --force
```

Scaffolding only specific tables, with Data Annotations and no `OnConfiguring`:

```powershell
dotnet ef dbcontext scaffold "Server=localhost;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer --table Student --table Course --data-annotations --no-onconfiguring --output-dir Models
```

### 2.4 What Gets Generated

For a `Student` table with columns `StudentId (PK, identity)`, `Name (nvarchar(100))`, `Email (nvarchar(150))`, `DepartmentId (FK)`:

```csharp
// Models/Student.cs (generated)
public partial class Student
{
    public int StudentId { get; set; }
    public string Name { get; set; } = null!;
    public string? Email { get; set; }
    public int DepartmentId { get; set; }

    public virtual Department Department { get; set; } = null!;
}
```

```csharp
// Data/SchoolContext.cs (generated, trimmed)
public partial class SchoolContext : DbContext
{
    public SchoolContext() { }

    public SchoolContext(DbContextOptions<SchoolContext> options) : base(options) { }

    public virtual DbSet<Student> Students { get; set; }
    public virtual DbSet<Department> Departments { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        if (!optionsBuilder.IsConfigured)
        {
            optionsBuilder.UseSqlServer("Server=localhost;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;");
        }
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Student>(entity =>
        {
            entity.HasKey(e => e.StudentId);
            entity.Property(e => e.Name).HasMaxLength(100);
            entity.Property(e => e.Email).HasMaxLength(150);

            entity.HasOne(d => d.Department).WithMany(p => p.Students)
                  .HasForeignKey(d => d.DepartmentId);
        });
    }
}
```

> **Note:** Classes are `partial`, which lets you extend them in separate files (e.g. add validation or helper methods) **without** risking loss when re-scaffolding overwrites the generated file.

### 2.5 Re-Scaffolding After DB Changes

If the underlying database schema changes, re-run the same scaffold command with `-Force` / `--force`. This **overwrites** generated files — any manual edits inside the generated files are lost (hence the `partial class` pattern above for extensions).

---

## 3. DB First Approach — CREATE and READ Operations

### 3.1 Concept

Once scaffolded, your `SchoolContext` has a property like `public DbSet<Student> Students { get; set; }` (you saw this generated in §2.4). A **`DbSet<T>`** represents one table — `context.Students` is your way of talking to the `Student` table through C# — reading from it looks and feels like reading from a `List<Student>`, except every operation you perform on it is translated into SQL and sent to the database. All four CRUD operations below (Create/Read/Update/Delete) are just different things you can do with `context.Students`.

Behind the scenes, EF Core also keeps a **Change Tracker** — think of it as a scratchpad that remembers, for every entity you've loaded or added through the context, what state it's in: `Added` (new, needs INSERT), `Unchanged` (loaded but untouched), `Modified` (loaded then changed, needs UPDATE), or `Deleted` (marked for removal, needs DELETE). Nothing is actually sent to the database until you call `SaveChanges()`/`SaveChangesAsync()` — that's the one method that looks at everything the Change Tracker has noted and generates/runs the matching SQL in one batch.

### 3.2 CREATE (Insert)

Create a new entity instance, add it to the `DbSet<T>` (this only marks it `Added` in memory — the Change Tracker notes it, nothing hits the database yet), then call `SaveChangesAsync()` to actually send the `INSERT` to the database:

```csharp
using var context = new SchoolContext();

var student = new Student
{
    Name = "Riya Sharma",
    Email = "riya.sharma@example.com",
    DepartmentId = 1
};

context.Students.Add(student);     // Marks entity state = Added
int rowsAffected = await context.SaveChangesAsync();   // Generates INSERT

Console.WriteLine($"New StudentId: {student.StudentId}"); // Identity value populated after save
```

Adding multiple entities at once:

```csharp
context.Students.AddRange(
    new Student { Name = "Amit", DepartmentId = 2 },
    new Student { Name = "Priya", DepartmentId = 1 }
);
await context.SaveChangesAsync();
```

### 3.3 READ (Query)

`DbSet<T>` is `IQueryable<T>`, so ordinary LINQ operators translate into SQL. The comments below walk through the common read patterns, from "get everything" to targeted lookups, eager loading, and projections:

```csharp
using var context = new SchoolContext();

// 1. Get all rows (tracked)
List<Student> all = await context.Students.ToListAsync();

// 2. Filter with LINQ (translated to WHERE)
List<Student> csStudents = await context.Students
    .Where(s => s.DepartmentId == 1)
    .OrderBy(s => s.Name)
    .ToListAsync();

// 3. Single row by primary key — fastest, checks local cache first
Student? byId = await context.Students.FindAsync(5);

// 4. Single row with a condition
Student? byEmail = await context.Students
    .FirstOrDefaultAsync(s => s.Email == "riya.sharma@example.com");

// 5. Eager loading related data (avoids N+1 — see Section 11)
List<Student> withDept = await context.Students
    .Include(s => s.Department)
    .ToListAsync();

// 6. Projection (select only needed columns -> DTO, more efficient)
var names = await context.Students
    .Select(s => new { s.StudentId, s.Name })
    .ToListAsync();

// 7. Read-only query -- no change tracking overhead (recommended for read-only screens)
List<Student> readOnly = await context.Students
    .AsNoTracking()
    .ToListAsync();
```

### 3.4 Tracking vs No-Tracking

| Aspect | Tracking (default) | `AsNoTracking()` |
|---|---|---|
| Change Tracker | Entities registered, snapshot kept | Entities **not** registered |
| Memory/CPU | Higher overhead | Lower overhead, faster |
| Use case | You plan to `Update`/`Delete` the entity later | Pure read / display-only / reporting |
| Updates possible? | Yes, directly via `SaveChanges()` | No — must `Attach()`/re-track first |

```csharp
// Set as default for an entire context (EF Core convenience)
optionsBuilder.UseSqlServer(connStr).UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking);
```

---

## 4. DB First Approach — UPDATE and DELETE Operations

### 4.1 UPDATE (Full Entity Tracked Update)

The most common update pattern: load the entity (so EF Core starts tracking it and takes a snapshot of its original values), change a property, then call `SaveChangesAsync()`. EF Core compares the current values against the snapshot and generates an `UPDATE` that touches only the columns that actually changed.

```csharp
using var context = new SchoolContext();

var student = await context.Students.FindAsync(5);
if (student is not null)
{
    student.Email = "updated.email@example.com";   // EF detects change via snapshot comparison
    await context.SaveChangesAsync();                // Generates UPDATE ... WHERE StudentId = 5 (only changed columns)
}
```

### 4.2 UPDATE on a Disconnected / No-Tracking Entity

In disconnected scenarios (e.g. a Web API that only receives a DTO from the client, with no prior tracked entity), there's no snapshot to diff against. Calling `Update()` on a fresh, never-tracked instance marks **every** property as `Modified`, so `SaveChangesAsync()` writes an `UPDATE` covering all columns, not just the ones that logically changed:

```csharp
var detachedStudent = new Student { StudentId = 5, Name = "Riya S.", Email = "x@y.com", DepartmentId = 1 };

context.Students.Update(detachedStudent);   // Marks ALL properties Modified
await context.SaveChangesAsync();           // Generates UPDATE with every column
```

### 4.3 DELETE (Tracked)

Just like update, the simplest delete loads the entity first, marks it `Deleted`, then saves:

```csharp
var student = await context.Students.FindAsync(5);
if (student is not null)
{
    context.Students.Remove(student);
    await context.SaveChangesAsync();   // Generates DELETE FROM Students WHERE StudentId = 5
}
```

### 4.4 DELETE without Loading the Entity First

If you already know the primary key and don't need the row's other data, skip the `SELECT` entirely: create a "stub" entity with just the key set, `Attach()` it (so EF Core starts tracking it as `Unchanged`), then `Remove()` it to mark it `Deleted`:

```csharp
var stub = new Student { StudentId = 5 };
context.Students.Attach(stub);
context.Students.Remove(stub);
await context.SaveChangesAsync();
```

### 4.5 Bulk UPDATE / DELETE — `ExecuteUpdate` / `ExecuteDelete`

These methods (introduced in EF Core 7) run a **single SQL `UPDATE`/`DELETE` statement directly against the database**, bypassing the Change Tracker entirely — much faster for bulk operations.

```csharp
// Bulk delete: no entities loaded into memory at all
int deleted = await context.Students
    .Where(s => s.DepartmentId == 99)
    .ExecuteDeleteAsync();

// Bulk update: set a constant value
int updated = await context.Students
    .Where(s => s.DepartmentId == 1)
    .ExecuteUpdateAsync(setters => setters.SetProperty(s => s.IsActive, true));

// Bulk update: computed value (new value based on old value)
await context.Students
    .Where(s => s.DepartmentId == 1)
    .ExecuteUpdateAsync(setters => setters.SetProperty(s => s.Rating, s => s.Rating + 1));

// Multiple columns in a single ExecuteUpdate
await context.Students
    .Where(s => s.DepartmentId == 1)
    .ExecuteUpdateAsync(setters => setters
        .SetProperty(s => s.IsActive, false)
        .SetProperty(s => s.Rating, 0));
```

> `ExecuteUpdateAsync` can also reference and bulk-update properties mapped **inside JSON columns** (the relational JSON column type), e.g. `setters.SetProperty(b => b.Address.City, "Pune")` when `Address` is JSON-mapped — without this, you'd have to load and re-save the whole document.

### 4.6 `SaveChanges()` vs `ExecuteUpdate`/`ExecuteDelete`

| Aspect | `SaveChanges()` | `ExecuteUpdate`/`ExecuteDelete` |
|---|---|---|
| Change tracking | Required (entities must be loaded/tracked) | Not required — works directly on `IQueryable` |
| Round trips | Entities loaded first (1 SELECT), then saved (1+ DML) | Single DML statement, no SELECT needed |
| Concurrency tokens | Honored (`[Timestamp]`/`RowVersion`) | **Not** honored automatically |
| Client-side logic | Can run C# logic / events before saving | Pure server-side set-based operation |
| Best for | Few rows, need validation/events | Bulk operations on many rows |

---

## 5. Invoking User-Defined Stored Procedures (USP) from EF Core

### 5.1 Concept

A **stored procedure (USP — user-defined stored procedure)** is a named, precompiled block of SQL saved inside the database itself (written in T-SQL, not C#) — instead of your app sending a full `SELECT`/`UPDATE` statement every time, it just says "run the procedure called `usp_GetStudentsByDepartment`." Everything in sections 1–4 used plain LINQ (`.Where(...)`, `.Add(...)`, etc.), which EF Core translates into SQL for you automatically. Stored procedures are different: you (or a DBA) write the SQL by hand ahead of time, and EF Core just needs a way to *call* it. LINQ can't express "call this named procedure," so EF Core gives you a separate, raw-SQL API for it. Three methods matter for this module:

| Method | Purpose | Returns | SQL Injection Safety |
|---|---|---|---|
| `FromSqlRaw` | Query **entities** using a raw SQL string + separate parameter objects | `IQueryable<TEntity>` (composable) | Safe **only** if you use parameter placeholders (`{0}`/`@p0`) — **never** string-concatenate |
| `FromSqlInterpolated` | Query **entities** using a C# interpolated string | `IQueryable<TEntity>` (composable) | **Always safe** — EF Core auto-converts each `{value}` into a `DbParameter` |
| `ExecuteSqlRaw` / `ExecuteSqlRawAsync` | Execute non-query SQL (INSERT/UPDATE/DELETE/stored procs with no result set) | `int` (rows affected) | Safe only with parameters, same caution as `FromSqlRaw` |
| `ExecuteSqlInterpolated` / `ExecuteSqlInterpolatedAsync` | Execute non-query SQL via interpolated string | `int` | Always safe |

> **Golden rule taught in this module:** prefer the **interpolated** variants whenever a value comes from user input or a variable, because EF Core automatically parameterizes every `{...}` placeholder. Only use the **Raw** variants when the SQL text itself must be built dynamically, and even then pass values as explicit `SqlParameter`/`{0}` placeholders — never via string concatenation (this is flagged by analyzer warning **EF1002**/**EF1003** and must be treated as a build error).

### 5.2 Sample Stored Procedures (SQL Server)

These two stored procedures are used by the examples below: one returns a result set (rows for a given department), the other performs a write with no result set.

```sql
CREATE PROCEDURE dbo.usp_GetStudentsByDepartment
    @DeptId INT
AS
BEGIN
    SELECT StudentId, Name, Email, DepartmentId
    FROM Student
    WHERE DepartmentId = @DeptId;
END
GO

CREATE PROCEDURE dbo.usp_UpdateStudentEmail
    @StudentId INT,
    @Email NVARCHAR(150)
AS
BEGIN
    UPDATE Student SET Email = @Email WHERE StudentId = @StudentId;
END
GO
```

### 5.3 `FromSqlRaw` — Calling a Stored Procedure that Returns Entities

`FromSqlRaw` runs the given SQL and maps the result set onto `Student` entities. The `{0}` placeholder is replaced with a real `DbParameter`, so this is safe as long as you never string-concatenate the value in instead:

```csharp
int deptId = 1;

List<Student> students = await context.Students
    .FromSqlRaw("EXEC dbo.usp_GetStudentsByDepartment @DeptId = {0}", deptId)
    .ToListAsync();
```

With an explicit `SqlParameter` (equivalent, more explicit about `SqlDbType`):

```csharp
var param = new SqlParameter("@DeptId", SqlDbType.Int) { Value = deptId };

List<Student> students = await context.Students
    .FromSqlRaw("EXEC dbo.usp_GetStudentsByDepartment @DeptId", param)
    .ToListAsync();
```

### 5.4 `FromSqlInterpolated` — Safer Equivalent

Same call, but written as a C# interpolated string. EF Core recognizes the `$"..."` and automatically converts every `{deptId}` into a parameter — you get the readability of string interpolation without the injection risk:

```csharp
List<Student> students = await context.Students
    .FromSqlInterpolated($"EXEC dbo.usp_GetStudentsByDepartment @DeptId = {deptId}")
    .ToListAsync();
```

### 5.5 Composing Further LINQ on Top of `FromSql*` (Entities Only)

Because `FromSqlRaw`/`FromSqlInterpolated` return `IQueryable<TEntity>`, you can chain additional LINQ after them — EF Core wraps the raw SQL as a subquery and applies the rest as a normal translatable query:

```csharp
// Additional LINQ composes into the SQL as a subquery WHERE EF can translate it
List<Student> activeCsStudents = await context.Students
    .FromSqlInterpolated($"EXEC dbo.usp_GetStudentsByDepartment @DeptId = {deptId}")
    .Where(s => s.Email != null)
    .OrderBy(s => s.Name)
    .ToListAsync();
```

> Composed LINQ after `FromSqlRaw`/`FromSqlInterpolated` must only use operations EF Core can translate on top of a raw query (it wraps the raw SQL as a subquery) — `Include()` for navigation properties loaded this way has restrictions; test behavior for your scenario.

### 5.6 `ExecuteSqlRaw`/`ExecuteSqlInterpolated` — Calling a Non-Query USP

For stored procedures that don't return rows (inserts/updates/deletes), use `context.Database.ExecuteSql*` instead of `FromSql*`; it returns the number of affected rows rather than an `IQueryable`:

```csharp
int rows = await context.Database.ExecuteSqlInterpolatedAsync(
    $"EXEC dbo.usp_UpdateStudentEmail @StudentId = {studentId}, @Email = {newEmail}");

// Raw variant with explicit parameters (avoid concatenation!)
int rows2 = await context.Database.ExecuteSqlRawAsync(
    "EXEC dbo.usp_UpdateStudentEmail @StudentId = {0}, @Email = {1}",
    studentId, newEmail);
```

### 5.7 Stored Procedures for Insert/Update/Delete Mapping (EF Core "SP Mapping")

EF Core also supports mapping `SaveChanges()` itself to call stored procedures for Add/Modify/Delete (Fluent API, via `UseStoredProcedure`), useful when a DBA mandates all writes go through USPs. You tell EF which stored procedure to call for each operation, and which entity properties map to its parameters/output columns:

```csharp
modelBuilder.Entity<Student>()
    .InsertUsingStoredProcedure("usp_InsertStudent", sp => sp
        .HasParameter(s => s.Name)
        .HasParameter(s => s.Email)
        .HasParameter(s => s.DepartmentId)
        .HasResultColumn(s => s.StudentId))
    .UpdateUsingStoredProcedure("usp_UpdateStudent", sp => sp
        .HasParameter(s => s.StudentId)
        .HasParameter(s => s.Name)
        .HasParameter(s => s.Email))
    .DeleteUsingStoredProcedure("usp_DeleteStudent", sp => sp
        .HasParameter(s => s.StudentId));
```

---

## 6. Table-Valued Functions and Scalar Functions in EF Core

### 6.1 Concept

SQL Server user-defined functions (UDFs) come in two flavors, and EF Core maps both using `modelBuilder.HasDbFunction(...)`:

- **Scalar Function** — returns a single value (e.g. `int`, `decimal`). Mapped to a static C# method that EF translates **inline inside the generated SQL**.
- **Table-Valued Function (TVF)** — returns a table/result set. Mapped to a static C# method returning `IQueryable<TEntity>`, composable with further LINQ (`Where`, `OrderBy`, `Join`, etc.).

### 6.2 Scalar Function Example

SQL:

```sql
CREATE FUNCTION dbo.GetStudentAge (@StudentId INT)
RETURNS INT
AS
BEGIN
    DECLARE @Age INT;
    SELECT @Age = DATEDIFF(YEAR, DateOfBirth, GETDATE()) FROM Student WHERE StudentId = @StudentId;
    RETURN @Age;
END
```

C# mapping:

```csharp
public partial class SchoolContext : DbContext
{
    // Static method used only as a translation marker; the body is never executed in C#.
    public static int GetStudentAge(int studentId)
        => throw new NotSupportedException("Only for use in LINQ-to-Entities queries.");

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasDbFunction(typeof(SchoolContext).GetMethod(nameof(GetStudentAge))!)
            .HasName("GetStudentAge")
            .HasSchema("dbo");
    }
}
```

Usage in LINQ:

```csharp
var results = await context.Students
    .Where(s => SchoolContext.GetStudentAge(s.StudentId) >= 18)
    .Select(s => new { s.Name, Age = SchoolContext.GetStudentAge(s.StudentId) })
    .ToListAsync();
```

### 6.3 Table-Valued Function Example

SQL:

```sql
CREATE FUNCTION dbo.GetStudentsByDept (@DeptId INT)
RETURNS TABLE
AS
RETURN
(
    SELECT StudentId, Name, Email, DepartmentId
    FROM Student
    WHERE DepartmentId = @DeptId
);
```

C# mapping — the method must return `IQueryable<TEntity>`:

```csharp
public partial class SchoolContext : DbContext
{
    public IQueryable<Student> GetStudentsByDept(int deptId)
        => FromExpression(() => GetStudentsByDept(deptId));

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.HasDbFunction(typeof(SchoolContext)
                .GetMethod(nameof(GetStudentsByDept), new[] { typeof(int) })!)
            .HasName("GetStudentsByDept")
            .HasSchema("dbo");
    }
}
```

Usage (fully composable with LINQ, unlike `FromSqlRaw`):

```csharp
var results = await context.GetStudentsByDept(1)
    .Where(s => s.Email != null)
    .OrderBy(s => s.Name)
    .ToListAsync();
```

### 6.4 Scalar Function vs Table-Valued Function vs Stored Procedure (quick reference)

| Feature | Scalar Function | Table-Valued Function | Stored Procedure |
|---|---|---|---|
| Returns | Single value | Result set (table) | Result set and/or output params, no return value usable in SELECT |
| Usable inside a `SELECT`/`WHERE` clause | Yes | Yes (via `APPLY`/`JOIN`) | No |
| EF Core mapping API | `HasDbFunction` (scalar) | `HasDbFunction` + `FromExpression` | `FromSqlRaw`/`FromSqlInterpolated` (query) or `ExecuteSqlRaw` (non-query) |
| LINQ composability | Yes, inline in expressions | Yes, full `IQueryable` | Limited (`FromSql*` + chained `Where`) |
| Typical teaching use case | Computed column (age, tax, discount) | Parameterized reusable query | Encapsulated business logic / multi-step writes |

---

## 7. Introduction to Code First Approach

### 7.1 Concept

In **Code First**, you write plain C# classes (**POCOs** — Plain Old CLR Objects) first; EF Core generates the database schema **from your code** via Migrations. The database is **derived from** the code, which is the reverse of DB First.

### 7.2 POCO Entity Classes

These are hand-written classes with normal auto-properties and navigation properties — nothing inherits from an EF Core base class or references EF Core at all:

```csharp
// Models/Department.cs
public class Department
{
    public int DepartmentId { get; set; }
    public string Name { get; set; } = string.Empty;

    // Navigation property (one-to-many)
    public ICollection<Student> Students { get; set; } = new List<Student>();
}

// Models/Student.cs
public class Student
{
    public int StudentId { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Email { get; set; }
    public DateTime DateOfBirth { get; set; }

    public int DepartmentId { get; set; }          // FK property
    public Department Department { get; set; } = null!;  // Navigation property
}
```

A POCO has **no base class dependency and no EF Core references required** — this is what makes it "plain." EF Core discovers properties, keys, and relationships through **conventions** (see Section 9).

### 7.3 `DbContext` for Code First

The `DbContext` in Code First looks similar to the DB First version, except you write the `DbSet<T>` properties and the model configuration yourself instead of them being generated by scaffolding:

```csharp
using Microsoft.EntityFrameworkCore;

public class SchoolContext : DbContext
{
    public DbSet<Student> Students => Set<Student>();
    public DbSet<Department> Departments => Set<Department>();

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        if (!optionsBuilder.IsConfigured)
        {
            optionsBuilder.UseSqlServer(
                "Server=localhost;Database=SchoolCodeFirstDB;Trusted_Connection=True;TrustServerCertificate=True;");
        }
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Fluent API configuration goes here (Section 9)
        base.OnModelCreating(modelBuilder);
    }
}
```

### 7.4 The Role of `OnModelCreating`

`OnModelCreating(ModelBuilder modelBuilder)` is where you fine-tune the **Entity Data Model (EDM)** beyond what conventions infer — e.g. explicit keys, relationships, constraints, seed data, indexes. It runs once, when the model is built (cached for the app's lifetime), **not** on every query.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Student>().HasData(
        new Student { StudentId = 1, Name = "Seed Student", DepartmentId = 1, DateOfBirth = new DateTime(2000,1,1) }
    ); // Seed data baked into a migration
}
```

### 7.5 Registering the Context with DI (ASP.NET Core / generic host)

Instead of hard-coding the connection string in `OnConfiguring`, register the context with the DI container so it picks up configuration (e.g. `appsettings.json`) and gets the correct lifetime (`Scoped`) automatically:

```csharp
var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddDbContext<SchoolContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("SchoolDb")));
var app = builder.Build();
```

---

## 8. Migrations — Add, Update, Remove (Full Workflow)

### 8.1 Concept

**Migrations** are EF Core's version-control mechanism for the database schema. Each migration is a C# class capturing the **delta** between the current model and the previous migration snapshot, with `Up()` (apply) and `Down()` (revert) methods.

### 8.2 Full Workflow Overview

The migrations workflow is a repeatable cycle: change your POCOs, generate a migration describing the delta, review it, then apply it to the database.

```
Edit POCO classes  →  Add-Migration <Name>  →  review generated migration  →  Update-Database  →  (repeat)
```

### 8.3 PMC Commands (Visual Studio Package Manager Console)

```powershell
# 1. Create the very first migration (captures the whole initial model)
Add-Migration InitialCreate

# 2. Apply pending migrations to the database (creates DB if it doesn't exist)
Update-Database

# 3. After changing POCOs/config, add an incremental migration
Add-Migration AddStudentPhoneNumber

# 4. Apply it
Update-Database

# 5. Remove the LAST migration IF it has not been applied to any database yet
Remove-Migration

# 6. Roll database back to a specific earlier migration (by name)
Update-Database InitialCreate

# 7. Roll ALL the way back (undo every migration)
Update-Database 0

# 8. List all migrations and their applied status
Get-Migration

# 9. Generate a SQL script for all migrations (for DBA review / manual deployment)
Script-Migration

# 10. Script a range of migrations
Script-Migration InitialCreate AddStudentPhoneNumber
```

> If multiple `DbContext` classes or multiple startup projects exist in the solution, specify them: `Add-Migration Name -Context SchoolContext -Project DataLayer -StartupProject WebApp`.

### 8.4 `dotnet ef` CLI Equivalent

Same ten operations as §8.3, run from a terminal instead of the PMC:

```powershell
# 1. First migration
dotnet ef migrations add InitialCreate

# 2. Apply to database
dotnet ef database update

# 3. Incremental migration
dotnet ef migrations add AddStudentPhoneNumber

# 4. Apply it
dotnet ef database update

# 5. Remove last unapplied migration
dotnet ef migrations remove

# 6. Roll back to a named migration
dotnet ef database update InitialCreate

# 7. Roll back everything
dotnet ef database update 0

# 8. List migrations
dotnet ef migrations list

# 9. Generate idempotent SQL script (safe to re-run; recommended for CI/CD & DBA handoff)
dotnet ef migrations script --idempotent --output migrate.sql

# 10. Specify context/project explicitly in multi-project solutions
dotnet ef migrations add InitialCreate --context SchoolContext --project DataLayer --startup-project WebApp
```

### 8.5 Anatomy of a Generated Migration File

Running `Add-Migration InitialCreate` produces a file like this. `Up()` contains the SQL-equivalent operations to apply the migration; `Down()` contains the inverse, used when rolling back:

```csharp
// Migrations/20261201120000_InitialCreate.cs
public partial class InitialCreate : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Departments",
            columns: table => new
            {
                DepartmentId = table.Column<int>(type: "int", nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Name = table.Column<string>(type: "nvarchar(max)", nullable: false)
            },
            constraints: table => table.PrimaryKey("PK_Departments", x => x.DepartmentId));

        migrationBuilder.CreateTable(
            name: "Students",
            columns: table => new
            {
                StudentId = table.Column<int>(type: "int", nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Name = table.Column<string>(type: "nvarchar(max)", nullable: false),
                Email = table.Column<string>(type: "nvarchar(max)", nullable: true),
                DateOfBirth = table.Column<DateTime>(type: "datetime2", nullable: false),
                DepartmentId = table.Column<int>(type: "int", nullable: false)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Students", x => x.StudentId);
                table.ForeignKey(
                    name: "FK_Students_Departments_DepartmentId",
                    column: x => x.DepartmentId,
                    principalTable: "Departments",
                    principalColumn: "DepartmentId",
                    onDelete: ReferentialAction.Cascade);
            });

        migrationBuilder.CreateIndex(
            name: "IX_Students_DepartmentId",
            table: "Students",
            column: "DepartmentId");
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "Students");
        migrationBuilder.DropTable(name: "Departments");
    }
}
```

There is also a `<ContextName>ModelSnapshot.cs` file — a single always-current snapshot of the **entire** model, used by EF Core to compute the diff for the *next* `Add-Migration`. **Never delete or hand-edit the snapshot** unless you fully understand the consequence (it will cause the next migration to be wrong or empty).

### 8.6 `EnsureCreated()` vs Migrations (important distinction)

| Aspect | `context.Database.EnsureCreated()` | Migrations (`Add-Migration` + `Update-Database`) |
|---|---|---|
| Purpose | Quick prototyping / unit tests | Production-grade, versioned schema evolution |
| Schema change tracking | None — no history table | Full history via `__EFMigrationsHistory` table |
| Can evolve schema later | No (must drop & recreate DB) | Yes, incrementally |
| Mixing with migrations | **Cannot** be used together on the same DB | N/A |

### 8.7 Common Migration Commands Cheat-Sheet

| Task | PMC | CLI |
|---|---|---|
| Add migration | `Add-Migration Name` | `dotnet ef migrations add Name` |
| Apply migrations | `Update-Database` | `dotnet ef database update` |
| Apply up to a named migration | `Update-Database Name` | `dotnet ef database update Name` |
| Revert all | `Update-Database 0` | `dotnet ef database update 0` |
| Remove last migration | `Remove-Migration` | `dotnet ef migrations remove` |
| List migrations | `Get-Migration` | `dotnet ef migrations list` |
| Generate SQL script | `Script-Migration` | `dotnet ef migrations script` |
| Drop database | `Drop-Database` | `dotnet ef database drop` |

---

## 9. EDM Configuration: Conventions, Data Annotations, Fluent API

### 9.1 Concept — The Three Ways EF Core Builds the Model

Throughout sections 1–8 you've seen EF Core make decisions on its own — deciding a property named `StudentId` is the primary key, deciding `string Name` becomes a NOT NULL column, deciding `Department` is a foreign-key relationship. The **Entity Data Model (EDM)** is simply EF Core's internal understanding of your database shape (tables, columns, keys, relationships), built from your C# classes. This section is about the three ways you can influence/override those decisions, in increasing order of precedence (if two of them disagree about the same property, the higher-precedence one wins):

1. **Conventions** — default behavior based on naming/types (lowest precedence).
2. **Data Annotations** — attributes on entity classes/properties (middle precedence).
3. **Fluent API** (`OnModelCreating`) — explicit code configuration (**highest precedence**, always wins conflicts).

### 9.2 Conventions (Default Behavior, No Code Needed)

| Convention | Rule |
|---|---|
| Primary key | A property named `Id` or `<ClassName>Id` is treated as the PK automatically. |
| Identity/auto-increment | `int`/`long` PKs are configured as auto-incrementing by default. |
| Required (NOT NULL) | Non-nullable CLR properties (`string` without `?` under `Nullable` context, value types) become NOT NULL columns. |
| Nullable | `string?`, `int?`, etc. become nullable columns. |
| String length | `string` maps to `nvarchar(max)` unless constrained. |
| Table name | Pluralized `DbSet<T>` property name (e.g. `Students`). |
| Relationships | FK property named `<NavProp>Id` or `<PrincipalClass>Id` is auto-detected. |

### 9.3 Data Annotations

Attributes placed directly on the entity class override the conventions above wherever they apply:

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

[Table("Students", Schema = "dbo")]
public class Student
{
    [Key]
    public int StudentId { get; set; }

    [Required]
    [MaxLength(100)]
    public string Name { get; set; } = string.Empty;

    [MaxLength(150)]
    [EmailAddress]
    public string? Email { get; set; }

    [Column("DOB", TypeName = "date")]
    public DateTime DateOfBirth { get; set; }

    [ForeignKey(nameof(Department))]
    public int DepartmentId { get; set; }
    public Department Department { get; set; } = null!;

    [Timestamp]                       // Optimistic concurrency token (rowversion)
    public byte[]? RowVersion { get; set; }

    [NotMapped]                       // Excluded from the database entirely
    public int AgeComputedClientSide { get; set; }

    [Index(nameof(Email), IsUnique = true)]  // Can also be placed at class level
    public string? _unusedMarkerForIndexExample { get; set; }
}
```

> `[Index]` is usually applied at the **class** level: `[Index(nameof(Student.Email), IsUnique = true)]` above the class declaration.

### 9.4 Fluent API (`OnModelCreating`) — Full Reference

Everything below runs inside `OnModelCreating` and always takes precedence over both conventions and Data Annotations when they conflict — use it for anything annotations can't express (composite keys, indexes with special options, named query filters, etc.):

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // --- Table & schema naming ---
    modelBuilder.Entity<Student>().ToTable("Students", schema: "dbo");

    // --- Primary key (composite example) ---
    modelBuilder.Entity<StudentCourse>().HasKey(sc => new { sc.StudentId, sc.CourseId });

    // --- Column naming / type / required / max length ---
    modelBuilder.Entity<Student>(entity =>
    {
        entity.Property(s => s.Name)
              .HasColumnName("StudentName")
              .IsRequired()
              .HasMaxLength(100);

        entity.Property(s => s.Email)
              .HasMaxLength(150);

        entity.Property(s => s.DateOfBirth)
              .HasColumnType("date");

        // --- Index ---
        entity.HasIndex(s => s.Email).IsUnique();

        // --- Concurrency token ---
        entity.Property(s => s.RowVersion).IsRowVersion();
    });

    // --- One-to-Many: Department (1) --- (many) Student ---
    modelBuilder.Entity<Student>()
        .HasOne(s => s.Department)
        .WithMany(d => d.Students)
        .HasForeignKey(s => s.DepartmentId)
        .OnDelete(DeleteBehavior.Cascade);

    // --- One-to-One: Student (1) --- (1) StudentProfile ---
    modelBuilder.Entity<Student>()
        .HasOne(s => s.Profile)
        .WithOne(p => p.Student)
        .HasForeignKey<StudentProfile>(p => p.StudentId);

    // --- Many-to-Many: Student <--> Course (implicit join table, EF Core 5+) ---
    modelBuilder.Entity<Student>()
        .HasMany(s => s.Courses)
        .WithMany(c => c.Students)
        .UsingEntity(j => j.ToTable("StudentCourses"));

    // --- Many-to-Many with explicit payload/join entity (extra columns like EnrollmentDate) ---
    modelBuilder.Entity<StudentCourse>(entity =>
    {
        entity.HasKey(sc => new { sc.StudentId, sc.CourseId });
        entity.HasOne(sc => sc.Student).WithMany(s => s.StudentCourses).HasForeignKey(sc => sc.StudentId);
        entity.HasOne(sc => sc.Course).WithMany(c => c.StudentCourses).HasForeignKey(sc => sc.CourseId);
    });

    // --- Named query filter (lets multiple filters coexist on one entity) ---
    modelBuilder.Entity<Student>()
        .HasQueryFilter("SoftDeleteFilter", s => !s.IsDeleted);

    // A second, independently-manageable named filter on the same entity:
    modelBuilder.Entity<Student>()
        .HasQueryFilter("ActiveDeptFilter", s => s.Department.IsActive);
}
```

### 9.5 Relationship Cardinality Reference

| Relationship | Fluent API skeleton | Typical FK placement |
|---|---|---|
| One-to-Many | `.HasOne(x => x.Principal).WithMany(p => p.Dependents).HasForeignKey(x => x.PrincipalId)` | On the "many" side |
| One-to-One | `.HasOne(x => x.Related).WithOne(r => r.Back).HasForeignKey<Dependent>(d => d.PrincipalId)` | On the dependent entity (must pick one side explicitly) |
| Many-to-Many (implicit join) | `.HasMany(x => x.Others).WithMany(o => o.Xs)` | Hidden join table auto-generated |
| Many-to-Many (explicit join / with payload) | Two `One-to-Many` relationships to a join entity | Composite key on join entity |

### 9.6 `DeleteBehavior` Options

| Value | Effect on dependents when principal is deleted |
|---|---|
| `Cascade` | Dependents are deleted too (default for required relationships) |
| `Restrict` | Delete is blocked at the database if dependents exist |
| `SetNull` | FK column set to `NULL` (only valid if FK is nullable) |
| `ClientSetNull` (default, optional relationships) | FK set to null client-side; tracked entities updated in memory |
| `NoAction` | No automatic action — must be handled manually |

### 9.7 Data Annotations vs Fluent API — When to Use Which

| Scenario | Prefer |
|---|---|
| Simple, single-property rule (required, max length) | Data Annotations (quick, co-located with property) |
| Composite keys | Fluent API only (no annotation exists) |
| Many-to-many with a payload/join entity | Fluent API |
| Index with filters / included columns | Fluent API |
| Keeping POCOs free of EF-specific attributes (clean domain model) | Fluent API |
| Shared understanding/readability for teams used to annotations | Data Annotations |
| Conflict between the two | **Fluent API always wins** |

---

## 10. Comparison Tables

### 10.1 Code First vs DB First vs Model First

| Aspect | Code First | Database First | Model First (legacy EF6, largely unused in EF Core) |
|---|---|---|---|
| Source of truth | C# POCO classes | Existing database | Visual EDMX designer model |
| Schema generation | Migrations generate/alter DB from code | `Scaffold-DbContext` generates code from DB | Designer generates both DB and code from diagram |
| Best for | Greenfield projects, full control over domain model | Existing/legacy databases, DBA-owned schema | Not supported in EF Core (EF Core has no visual designer) |
| Change workflow | Edit class → Add-Migration → Update-Database | Alter DB → re-run Scaffold-DbContext | Edit diagram → regenerate |
| EF Core support | Fully supported | Fully supported | **Not available** in EF Core |

### 10.2 Data Annotations vs Fluent API

| Aspect | Data Annotations | Fluent API |
|---|---|---|
| Location | Attributes directly on entity/property | Centralized in `OnModelCreating` |
| Expressiveness | Limited to what attributes exist | Full access to every EF Core configuration option |
| Composite keys | Not possible | Supported (`HasKey(x => new {...})`) |
| Precedence | Lower | Higher (overrides annotations on conflict) |
| Keeps POCOs "pure"? | No (couples domain model to EF Core) | Yes |

### 10.3 `FromSqlRaw` vs `FromSqlInterpolated` vs `ExecuteSqlRaw`

| Aspect | `FromSqlRaw` | `FromSqlInterpolated` | `ExecuteSqlRaw` |
|---|---|---|---|
| Query type | SELECT returning entities | SELECT returning entities | Any non-query (INSERT/UPDATE/DELETE/EXEC with no result set) |
| Return type | `IQueryable<TEntity>` | `IQueryable<TEntity>` | `int` (rows affected) / `Task<int>` |
| Parameterization | Manual (`{0}` placeholders + args) | Automatic (string interpolation `{value}`) | Manual (`{0}` placeholders + args) |
| SQL injection risk | High if misused (string concat) | Effectively none | High if misused (string concat) |
| Composable with LINQ | Yes | Yes | No (it's an action, not a query) |

### 10.4 `AsNoTracking()` vs Default Tracking

| Aspect | Default (Tracked) | `AsNoTracking()` |
|---|---|---|
| Change Tracker entries | Created | Not created |
| Performance | Slower for large result sets | Faster, less memory |
| Supports later `Update()`/`Remove()` directly | Yes | No (entity is detached) |
| Typical use | Edit forms, transactional workflows | Lists, reports, read-only APIs |

### 10.5 `SaveChanges()` vs `ExecuteUpdate`/`ExecuteDelete`

(See Section 4.6 above for full detail.)

| Aspect | `SaveChanges()` | `ExecuteUpdate`/`ExecuteDelete` |
|---|---|---|
| Entities loaded into memory | Yes | No |
| Statements generated | One per tracked change | One set-based statement |
| Best for | Few rows / need business logic | Bulk operations |

---

## 11. Common Pitfalls

1. **Migration conflicts from parallel branches.** Two developers each run `Add-Migration` on diverging branches; merging creates two migrations that both try to transform the model from the same baseline, producing a corrupted `ModelSnapshot.cs` or duplicate `CreateTable` calls. **Fix:** rebase/merge model changes first, delete and regenerate the newer migration (`Remove-Migration`, re-`Add-Migration`) after resolving the snapshot conflict; never hand-merge the snapshot file blindly.

2. **Applying a migration against an out-of-sync `__EFMigrationsHistory` table.** Running `Update-Database` on a database that was manually altered (tables added/renamed by hand, bypassing EF) throws errors like "There is already an object named 'Students' in the database." **Fix:** use `dotnet ef migrations script` to inspect pending SQL before applying, or reconcile via `Add-Migration` + manually editing the generated `Up()` to match reality, or mark migrations as applied with `Update-Database <LastGoodMigration>`.

3. **Connection string issues.** Wrong server name, missing `TrustServerCertificate=True` against a dev cert, or forgetting `Trusted_Connection=True` leads to `SqlException`/login failures. **Fix:** test the connection string independently (e.g. via `sqlcmd` or SSMS) before wiring into the app; keep secrets out of source control (use `dotnet user-secrets` or environment variables, not hard-coded strings).

4. **The N+1 query problem.** Looping over a collection and lazily accessing a navigation property per iteration issues one query per row:
   ```csharp
   var students = await context.Students.ToListAsync();     // 1 query
   foreach (var s in students)
       Console.WriteLine(s.Department.Name);                 // N additional queries (lazy loading or re-fetch)
   ```
   **Fix:** eager-load with `.Include(s => s.Department)` up front, or project only needed columns with `.Select(...)`, so the whole result comes back in a single round trip.

5. **Forgetting `Microsoft.EntityFrameworkCore.Design` in the startup project.** Scaffolding/migrations commands fail with "Unable to find `Microsoft.EntityFrameworkCore.Design`..." if this package is referenced only in a class library and not in the startup/executable project in multi-project solutions.

6. **Using `EnsureCreated()` together with Migrations.** `EnsureCreated()` does not create the `__EFMigrationsHistory` table, so calling `Update-Database` afterward either does nothing (table already "exists") or throws conflicts. Pick **one** strategy per database, never mix.

7. **Forgetting `AsNoTracking()` on read-heavy, high-throughput queries**, causing unnecessary Change Tracker memory/CPU overhead at scale.

8. **Removing an already-applied migration.** `Remove-Migration`/`dotnet ef migrations remove` only safely removes the **last** migration if it has **not** been applied to the target database (`Update-Database`'d). Removing an applied migration's file without reverting the DB first leaves the DB and model snapshot out of sync.

9. **SQL injection via `FromSqlRaw`/`ExecuteSqlRaw` string concatenation.** E.g. `FromSqlRaw($"SELECT * FROM Student WHERE Name = '{userInput}'")` is vulnerable. **Fix:** always use parameter placeholders or `FromSqlInterpolated`/`ExecuteSqlInterpolated`.

10. **Cascade delete surprises.** Default `DeleteBehavior.Cascade` on required relationships can silently delete large dependent graphs. **Fix:** explicitly set `DeleteBehavior.Restrict` where unintended cascading could cause data loss, and always review migration `Up()`/`Down()` SQL before `Update-Database` on production-like data.

---

## 12. Likely FA/Exam Questions + Hands-on Exercise Ideas

**Q1. What NuGet packages are mandatory to use EF Core with SQL Server, and what does each do?**
**A:** `Microsoft.EntityFrameworkCore.SqlServer` (SQL Server provider — LINQ-to-T-SQL translation), `Microsoft.EntityFrameworkCore.Tools` (PMC commands), `Microsoft.EntityFrameworkCore.Design` (shared design-time services needed by both PMC and `dotnet ef` CLI, must be in the startup project).

**Q2. Write the exact command to reverse-engineer an existing `SchoolDB` database into a `Models` folder with context `SchoolContext` in a `Data` folder, using the .NET CLI.**
**A:**
```powershell
dotnet ef dbcontext scaffold "Server=localhost;Database=SchoolDB;Trusted_Connection=True;TrustServerCertificate=True;" Microsoft.EntityFrameworkCore.SqlServer --output-dir Models --context-dir Data --context SchoolContext
```

**Q3. What is the difference between Database First and Code First?**
**A:** DB First generates C# classes from an existing database (scaffolding); the database is the source of truth. Code First starts from POCO classes, and EF Core Migrations generate/evolve the database from the code; the code is the source of truth.

**Q4. Differentiate `FromSqlRaw`, `FromSqlInterpolated`, and `ExecuteSqlRaw`.**
**A:** `FromSqlRaw`/`FromSqlInterpolated` both query entities and return a composable `IQueryable<T>`; `ExecuteSqlRaw` runs a non-query statement and returns an `int` (rows affected). `FromSqlInterpolated` auto-parameterizes `{value}` placeholders (safe by default); `FromSqlRaw`/`ExecuteSqlRaw` require manual parameters and are injection-prone if string-concatenated.

**Q5. How do you call a scalar user-defined function from a LINQ query in EF Core?**
**A:** Declare a matching static C# method, map it with `modelBuilder.HasDbFunction(...)` in `OnModelCreating` (specifying `HasName`/`HasSchema`), then call that method inside the LINQ expression — EF Core translates it to the SQL function call inline.

**Q6. What is the exact PMC command sequence to create and apply the first migration, then add a second migration for a new column?**
**A:**
```powershell
Add-Migration InitialCreate
Update-Database
# after editing the POCO class to add the new property
Add-Migration AddNewColumn
Update-Database
```

**Q7. What is the CLI equivalent of `Remove-Migration`, and what restriction applies?**
**A:** `dotnet ef migrations remove`. It can only safely remove the most recently added migration, and only if that migration has not already been applied to the database via `Update-Database`/`dotnet ef database update`.

**Q8. Explain the order of precedence when Data Annotations and Fluent API configure the same property differently.**
**A:** Fluent API (`OnModelCreating`) always takes precedence over Data Annotations, which in turn override default conventions.

**Q9. How do you configure a many-to-many relationship with extra columns (e.g., `EnrollmentDate`) in EF Core using Fluent API?**
**A:** Create an explicit join entity (e.g. `StudentCourse`) with a composite key (`HasKey(sc => new { sc.StudentId, sc.CourseId })`) and two separate one-to-many relationships from `Student`/`Course` to that join entity, instead of using the implicit `HasMany().WithMany()` shorthand.

**Q10. What is the N+1 query problem and how do you avoid it in EF Core?**
**A:** It occurs when a query for N parent rows is followed by N additional queries to fetch related data (e.g., lazy-loading a navigation property inside a loop), producing N+1 total round trips. Avoid it using eager loading (`.Include()`) or projection (`.Select()`), fetching everything in a single query.

**Q11. What does `AsNoTracking()` do and when should you use it?**
**A:** It tells EF Core not to register returned entities with the Change Tracker, improving performance and reducing memory for read-only scenarios (lists, reports, display-only API responses). Entities returned this way cannot be directly updated/removed without re-attaching them.

**Q12. What new EF Core 10 feature allows bulk updates to be named and separately managed query filters on the same entity?**
**A:** *Named query filters* — `modelBuilder.Entity<T>().HasQueryFilter("FilterName", predicate)` — letting multiple independent filters coexist and be toggled/overridden individually instead of one filter overwriting another.

**Hands-on Exercise Ideas:**
- Exercise 1 (Day 1): Create a `SchoolDB` database in SQL Server with `Department` and `Student` tables (with an FK). Scaffold it into a new .NET 10 console project using both the PMC command and the equivalent `dotnet ef` CLI command; compare generated output.
- Exercise 2 (Day 1): Using the scaffolded context, write a console menu that performs CREATE (`Add`+`SaveChangesAsync`) and READ (`ToListAsync`, `FindAsync`, `Include`) operations.
- Exercise 3 (Day 2): Extend the menu with UPDATE and DELETE (both tracked and `ExecuteUpdate`/`ExecuteDelete` bulk variants). Create a stored procedure `usp_GetStudentsByDepartment` and call it with `FromSqlInterpolated`.
- Exercise 4 (Day 2): Create a scalar function `GetStudentAge` and a table-valued function `GetStudentsByDept` in SQL Server; map and call both from EF Core LINQ.
- Exercise 5 (Day 3): Start a brand-new Code First project: define `Student`/`Department`/`Course` POCOs with a many-to-many relationship (with payload), configure via Fluent API, run `Add-Migration InitialCreate` and `Update-Database`, then add a new property and run a second migration.
- Exercise 6 (Day 3): Deliberately introduce a migration conflict (two migrations from a "common" baseline) to practice resolving it with `Remove-Migration` and re-generation.

---

*End of Module 4 notes.*
