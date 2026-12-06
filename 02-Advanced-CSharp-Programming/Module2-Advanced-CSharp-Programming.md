# Module 2: Advanced C# Programming — Infosys DSE Foundation

> Comprehensive exam-preparation notes covering Day 1–Day 4 syllabus: SOLID Principles, Exception Handling, Generics, Collections, C# Language Enhancements, Delegates, LINQ, and Asynchronous Programming.

---

## Table of Contents

**Day 1**
- [1. SOLID Principles](#1-solid-principles)
  - [1.1 Single Responsibility Principle (SRP)](#11-single-responsibility-principle-srp)
  - [1.2 Open/Closed Principle (OCP)](#12-openclosed-principle-ocp)
  - [1.3 Liskov Substitution Principle (LSP)](#13-liskov-substitution-principle-lsp)
  - [1.4 Interface Segregation Principle (ISP)](#14-interface-segregation-principle-isp)
  - [1.5 Dependency Inversion Principle (DIP)](#15-dependency-inversion-principle-dip)
- [2. Exception Handling](#2-exception-handling)
  - [2.1 try/catch/finally](#21-trycatchfinally)
  - [2.2 Custom Exceptions](#22-custom-exceptions)
  - [2.3 Exception Filters (`when`)](#23-exception-filters-when)
  - [2.4 Best Practices](#24-best-practices)
- [3. Generics](#3-generics)
  - [3.1 Generic Classes](#31-generic-classes)
  - [3.2 Generic Methods](#32-generic-methods)
  - [3.3 Constraints](#33-constraints)
  - [3.4 Generic Collections](#34-generic-collections)
  - [3.5 Variance (Covariance/Contravariance)](#35-variance-covariancecontravariance)

**Day 2**
- [4. Collections](#4-collections)
  - [4.1 List\<T\>](#41-listt)
  - [4.2 Dictionary\<TKey,TValue\>](#42-dictionarytkeytvalue)
  - [4.3 Queue\<T\>](#43-queuet)
  - [4.4 Stack\<T\>](#44-stackt)
  - [4.5 HashSet\<T\>](#45-hashsett)
  - [4.6 IEnumerable / ICollection / IList Hierarchy](#46-ienumerable--icollection--ilist-hierarchy)
  - [4.7 Comparison & When to Use Which](#47-comparison--when-to-use-which)
- [5. C# Language Enhancements](#5-c-language-enhancements)
  - [5.1 var](#51-var)
  - [5.2 Nullable Reference Types](#52-nullable-reference-types)
  - [5.3 Pattern Matching](#53-pattern-matching)
  - [5.4 Records](#54-records)
  - [5.5 Init-only Setters](#55-init-only-setters)
  - [5.6 String Interpolation](#56-string-interpolation)
  - [5.7 Tuples](#57-tuples)
  - [5.8 Local Functions](#58-local-functions)
  - [5.9 Expression-bodied Members](#59-expression-bodied-members)
  - [5.10 Null-coalescing / Null-conditional Operators](#510-null-coalescing--null-conditional-operators)
  - [5.11 Target-typed new](#511-target-typed-new)
  - [5.12 Switch Expressions](#512-switch-expressions)
  - [5.13 C# 14 Highlights (Current — ships with .NET 10)](#513-c-14-highlights-current--ships-with-net-10)

**Day 3**
- [6. Delegates](#6-delegates)
  - [6.1 Single-cast Delegates](#61-single-cast-delegates)
  - [6.2 Multicast Delegates](#62-multicast-delegates)
  - [6.3 Anonymous Methods](#63-anonymous-methods)
  - [6.4 Delegate Enhancements: Func, Action, Predicate](#64-delegate-enhancements-func-action-predicate)
  - [6.5 Lambda Expressions](#65-lambda-expressions)
  - [6.6 Events Built on Delegates](#66-events-built-on-delegates)

**Day 4**
- [7. LINQ](#7-linq)
  - [7.1 Query Syntax vs Method Syntax](#71-query-syntax-vs-method-syntax)
  - [7.2 Deferred vs Immediate Execution](#72-deferred-vs-immediate-execution)
  - [7.3 Common LINQ Operators](#73-common-linq-operators)
- [8. Asynchronous Programming](#8-asynchronous-programming)
  - [8.1 async/await, Task, Task\<T\>](#81-asyncawait-task-taskt)
  - [8.2 async void vs async Task](#82-async-void-vs-async-task)
  - [8.3 Exception Handling in Async Code](#83-exception-handling-in-async-code)
  - [8.4 Task.WhenAll / Task.WhenAny](#84-taskwhenall--taskwhenany)
  - [8.5 Deadlocks and ConfigureAwait](#85-deadlocks-and-configureawait)
- [9. Likely FA/Exam Questions — Model Answers](#9-likely-faexam-questions--model-answers)

---

# Day 1

## 1. SOLID Principles

SOLID is an acronym for five object-oriented design principles coined by Robert C. Martin ("Uncle Bob") that make software designs more understandable, flexible, and maintainable.

| Letter | Principle | One-line definition |
|---|---|---|
| S | Single Responsibility Principle | A class should have only one reason to change. |
| O | Open/Closed Principle | Software entities should be open for extension but closed for modification. |
| L | Liskov Substitution Principle | Subtypes must be substitutable for their base types without altering correctness. |
| I | Interface Segregation Principle | Clients should not be forced to depend on methods/interfaces they do not use. |
| D | Dependency Inversion Principle | High-level modules should not depend on low-level modules; both should depend on abstractions. |

### 1.1 Single Responsibility Principle (SRP)

**Definition:** A class/module should have one, and only one, reason to change — i.e., it should have a single, well-defined responsibility.

**Why:** Mixing responsibilities (e.g., business logic + persistence + formatting) in one class means a change in one concern forces changes/retesting of unrelated concerns, increasing bug risk and coupling.

#### ❌ Bad code (violates SRP)
```csharp
// Invoice does business logic, persistence, AND printing — 3 reasons to change.
public class Invoice
{
    public List<string> Items { get; set; } = new();
    public decimal Total { get; set; }

    public void AddItem(string item, decimal price)
    {
        Items.Add(item);
        Total += price;
    }

    // Responsibility 2: persistence
    public void SaveToDatabase()
    {
        Console.WriteLine("Saving invoice to SQL database...");
        // ADO.NET / EF Core code here
    }

    // Responsibility 3: presentation
    public void PrintInvoice()
    {
        Console.WriteLine($"Invoice Total: {Total:C}");
        foreach (var item in Items) Console.WriteLine(item);
    }
}
```

#### ✅ Refactored (SRP-compliant)
```csharp
public class Invoice
{
    public List<string> Items { get; } = new();
    public decimal Total { get; private set; }

    public void AddItem(string item, decimal price)
    {
        Items.Add(item);
        Total += price;
    }
}

public class InvoiceRepository
{
    public void Save(Invoice invoice) =>
        Console.WriteLine("Saving invoice to SQL database...");
}

public class InvoicePrinter
{
    public void Print(Invoice invoice)
    {
        Console.WriteLine($"Invoice Total: {invoice.Total:C}");
        foreach (var item in invoice.Items) Console.WriteLine(item);
    }
}
```
Each class now has exactly one reason to change: `Invoice` changes only if invoicing rules change, `InvoiceRepository` only if the storage mechanism changes, `InvoicePrinter` only if the output format changes.

### 1.2 Open/Closed Principle (OCP)

**Definition:** Classes/modules should be **open for extension** (you can add new behavior) but **closed for modification** (you don't need to edit existing, tested code to do so). Typically achieved via abstraction (interfaces/base classes) + polymorphism.

#### ❌ Bad code (violates OCP)
```csharp
public class DiscountCalculator
{
    // Every time a new customer type is added, this method must be MODIFIED.
    public decimal GetDiscount(string customerType, decimal amount)
    {
        if (customerType == "Regular") return amount * 0.0m;
        if (customerType == "Silver") return amount * 0.05m;
        if (customerType == "Gold") return amount * 0.10m;
        // adding "Platinum" means editing this method again
        throw new ArgumentException("Unknown customer type");
    }
}
```

#### ✅ Refactored (OCP-compliant)
```csharp
public interface IDiscountStrategy
{
    decimal GetDiscount(decimal amount);
}

public class RegularCustomerDiscount : IDiscountStrategy
{
    public decimal GetDiscount(decimal amount) => amount * 0.0m;
}

public class SilverCustomerDiscount : IDiscountStrategy
{
    public decimal GetDiscount(decimal amount) => amount * 0.05m;
}

public class GoldCustomerDiscount : IDiscountStrategy
{
    public decimal GetDiscount(decimal amount) => amount * 0.10m;
}

// New: PlatinumCustomerDiscount can be ADDED without touching existing classes.
public class PlatinumCustomerDiscount : IDiscountStrategy
{
    public decimal GetDiscount(decimal amount) => amount * 0.15m;
}

public class DiscountCalculator
{
    public decimal Calculate(IDiscountStrategy strategy, decimal amount)
        => strategy.GetDiscount(amount);
}
```

### 1.3 Liskov Substitution Principle (LSP)

**Definition:** If `S` is a subtype of `T`, objects of type `T` should be replaceable with objects of type `S` without breaking correctness of the program (no strengthened preconditions, no weakened postconditions, no surprising exceptions).

#### ❌ Bad code (violates LSP — classic Rectangle/Square problem)
```csharp
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

// Square "is-a" Rectangle mathematically, but behaves incompatibly here.
public class Square : Rectangle
{
    public override int Width
    {
        get => base.Width;
        set { base.Width = value; base.Height = value; } // side-effect breaks caller expectations
    }
    public override int Height
    {
        get => base.Height;
        set { base.Width = value; base.Height = value; }
    }
}

void Test(Rectangle r)
{
    r.Width = 5;
    r.Height = 10;
    // Caller expects Area == 50, but if r is a Square, Area == 100. LSP violated!
    Console.WriteLine(r.Area);
}
```

#### ✅ Refactored (LSP-compliant)
```csharp
public abstract class Shape
{
    public abstract int Area { get; }
}

public class Rectangle : Shape
{
    public int Width { get; set; }
    public int Height { get; set; }
    public override int Area => Width * Height;
}

public class Square : Shape
{
    public int Side { get; set; }
    public override int Area => Side * Side;
}
// Square no longer pretends to be a Rectangle; both independently satisfy the Shape contract
// without surprising behavior — any Shape can be substituted safely.
```

### 1.4 Interface Segregation Principle (ISP)

**Definition:** No client should be forced to depend on methods it does not use. Prefer many small, cohesive interfaces over one large, "fat" interface.

#### ❌ Bad code (violates ISP)
```csharp
public interface IMachine
{
    void Print(string doc);
    void Scan(string doc);
    void Fax(string doc);
}

// A basic printer is forced to implement Scan/Fax it cannot support.
public class OldPrinter : IMachine
{
    public void Print(string doc) => Console.WriteLine("Printing...");
    public void Scan(string doc) => throw new NotSupportedException();
    public void Fax(string doc) => throw new NotSupportedException();
}
```

#### ✅ Refactored (ISP-compliant)
```csharp
public interface IPrinter { void Print(string doc); }
public interface IScanner { void Scan(string doc); }
public interface IFax     { void Fax(string doc); }

public class OldPrinter : IPrinter
{
    public void Print(string doc) => Console.WriteLine("Printing...");
}

public class AllInOnePrinter : IPrinter, IScanner, IFax
{
    public void Print(string doc) => Console.WriteLine("Printing...");
    public void Scan(string doc) => Console.WriteLine("Scanning...");
    public void Fax(string doc) => Console.WriteLine("Faxing...");
}
```

### 1.5 Dependency Inversion Principle (DIP)

**Definition:** High-level modules should not depend on low-level modules — both should depend on abstractions. Abstractions should not depend on details; details should depend on abstractions. (Commonly implemented via constructor injection against interfaces.)

#### ❌ Bad code (violates DIP)
```csharp
public class SqlLogger
{
    public void Log(string message) => Console.WriteLine($"[SQL LOG] {message}");
}

// High-level OrderService directly depends on a concrete low-level SqlLogger.
public class OrderService
{
    private readonly SqlLogger _logger = new SqlLogger(); // tight coupling

    public void PlaceOrder(string item)
    {
        _logger.Log($"Order placed for {item}");
    }
}
```

#### ✅ Refactored (DIP-compliant)
```csharp
public interface ILogger
{
    void Log(string message);
}

public class SqlLogger : ILogger
{
    public void Log(string message) => Console.WriteLine($"[SQL LOG] {message}");
}

public class FileLogger : ILogger
{
    public void Log(string message) => Console.WriteLine($"[FILE LOG] {message}");
}

public class OrderService
{
    private readonly ILogger _logger;

    // Dependency is injected (constructor injection) — depends on abstraction, not concretion.
    public OrderService(ILogger logger) => _logger = logger;

    public void PlaceOrder(string item) => _logger.Log($"Order placed for {item}");
}

// Usage: var service = new OrderService(new FileLogger());
```

### SOLID — Common Pitfalls
- Confusing SRP with "one method per class" — SRP is about **reasons to change**, not line count.
- Treating OCP as "never touch any file again" — new requirements that aren't extension points legitimately require modification; OCP targets *stable abstractions*.
- LSP violations often hide in **exceptions thrown unexpectedly in overrides** or **stronger preconditions**.
- Over-segregating interfaces (ISP) into too many 1-method interfaces can over-complicate simple designs — balance is key.
- DIP does **not** mean "use an IoC container" — it means depend on abstractions; a container is just a convenient *tool* to wire concrete types to abstractions.

---

## 2. Exception Handling

Exceptions represent runtime errors that disrupt normal program flow. C# uses structured exception handling (`try`/`catch`/`finally`) layered on the CLR's exception model (all exceptions ultimately derive from `System.Exception`).

### 2.1 try/catch/finally

```csharp
public int DivideSafely(int numerator, int denominator)
{
    try
    {
        return numerator / denominator;              // may throw DivideByZeroException
    }
    catch (DivideByZeroException ex)
    {
        Console.WriteLine($"Cannot divide by zero: {ex.Message}");
        return 0;
    }
    catch (Exception ex) when (ex is not OutOfMemoryException) // exception filter, see 2.3
    {
        Console.WriteLine($"Unexpected error: {ex.Message}");
        throw;                                        // re-throw preserving original stack trace
    }
    finally
    {
        Console.WriteLine("Cleanup runs whether or not an exception occurred.");
    }
}
```

**Key rules:**
- `catch` blocks are evaluated **top to bottom**; order from **most derived** to **most general** exception type, or the compiler issues an error for unreachable catch clauses.
- `finally` **always executes** — even if a `return`, `break`, or unhandled exception occurs in `try`/`catch` (except on process crash / `Environment.FailFast`).
- `throw;` (no expression) re-throws the current exception preserving its original stack trace. `throw ex;` resets the stack trace to the current frame — **avoid it**.
- `using` statements/declarations are syntactic sugar over `try/finally` that call `Dispose()`.

```csharp
using (var conn = new SqlConnection(connStr)) // Dispose() guaranteed via implicit finally
{
    conn.Open();
}
```

### 2.2 Custom Exceptions

Create custom exceptions when you need to represent a specific, meaningful error condition that callers can catch distinctly, and optionally attach extra data.

```csharp
[Serializable]
public class InsufficientFundsException : Exception
{
    public decimal ShortfallAmount { get; }

    public InsufficientFundsException() { }

    public InsufficientFundsException(string message) : base(message) { }

    public InsufficientFundsException(string message, Exception inner) : base(message, inner) { }

    public InsufficientFundsException(string message, decimal shortfallAmount) : base(message)
    {
        ShortfallAmount = shortfallAmount;
    }
}

public class BankAccount
{
    public decimal Balance { get; private set; } = 100m;

    public void Withdraw(decimal amount)
    {
        if (amount > Balance)
        {
            throw new InsufficientFundsException(
                $"Cannot withdraw {amount:C}, balance is {Balance:C}",
                amount - Balance);
        }
        Balance -= amount;
    }
}

// Usage
try
{
    new BankAccount().Withdraw(500);
}
catch (InsufficientFundsException ex)
{
    Console.WriteLine($"{ex.Message}. Short by {ex.ShortfallAmount:C}");
}
```
**Best practice:** Always derive from `Exception` (or a more specific existing exception), provide the standard 3-4 constructors, and name the class ending in `Exception`.

### 2.3 Exception Filters (`when`)

An **exception filter** is a boolean expression after `catch (ExceptionType ex) when (condition)` that determines whether that catch block handles the exception — **without unwinding the stack** if the filter is false (unlike re-throwing after inspecting inside the block), which preserves diagnostic information (e.g., in logging scenarios).

```csharp
try
{
    CallExternalApi();
}
catch (HttpRequestException ex) when (ex.StatusCode == System.Net.HttpStatusCode.TooManyRequests)
{
    Console.WriteLine("Rate limited — retry later.");
}
catch (HttpRequestException ex) when (ex.StatusCode == System.Net.HttpStatusCode.Unauthorized)
{
    Console.WriteLine("Auth failed — refresh token.");
}
catch (HttpRequestException ex)
{
    Console.WriteLine($"Other HTTP error: {ex.Message}");
}
```
Filters can also be used for logging-and-continue (filter has a side effect, returns `false`, exception keeps propagating):
```csharp
catch (Exception ex) when (LogAndReturnFalse(ex))
{
    // never reached
}

bool LogAndReturnFalse(Exception ex)
{
    Console.WriteLine($"Logged: {ex}");
    return false; // exception continues to propagate up
}
```

### 2.4 Best Practices

1. **Catch specific exceptions first**, generic `Exception` last.
2. **Never swallow exceptions silently** (empty `catch {}` blocks hide bugs).
3. Use `throw;` not `throw ex;` to preserve the stack trace.
4. **Don't use exceptions for normal control flow** (they are expensive — stack unwinding, stack trace capture).
5. Use `finally` or `using`/`IDisposable` for deterministic cleanup (files, connections, locks).
6. Catch only exceptions you can meaningfully handle; let others propagate to a global handler.
7. Include contextual data in custom exceptions, but never leak sensitive data (passwords, tokens) in `Message`.
8. Validate arguments early and throw targeted exceptions (`ArgumentNullException`, `ArgumentOutOfRangeException`) rather than letting a `NullReferenceException` occur deep in a call stack.
9. In async methods, prefer `async Task` over `async void` so exceptions propagate through the returned `Task` (see section 8).

---

## 3. Generics

**Definition:** Generics let you define type-safe classes, interfaces, methods, and delegates with a placeholder type parameter (e.g., `T`) that is specified by the caller, avoiding boxing/casting and duplicated code for each concrete type.

**Why generics over `object`/non-generic collections:**
- **Type safety** at compile time (no invalid-cast runtime errors).
- **No boxing/unboxing** for value types (performance).
- **Code reuse** — one implementation serves many types.

### 3.1 Generic Classes
```csharp
public class Box<T>
{
    private T _item;
    public void Store(T item) => _item = item;
    public T Retrieve() => _item;
}

var intBox = new Box<int>();
intBox.Store(42);
Console.WriteLine(intBox.Retrieve()); // 42 — no cast needed, no boxing

var stringBox = new Box<string>();
stringBox.Store("Hello");
```

Generic classes may take multiple type parameters:
```csharp
public class Pair<TKey, TValue>
{
    public TKey Key { get; set; }
    public TValue Value { get; set; }
}

var pair = new Pair<string, int> { Key = "Age", Value = 30 };
```

### 3.2 Generic Methods
A method can introduce its own type parameter(s), independent of (or in addition to) its containing class's.
```csharp
public static class Utils
{
    public static void Swap<T>(ref T a, ref T b)
    {
        (a, b) = (b, a);
    }

    public static T Max<T>(T first, T second) where T : IComparable<T>
    {
        return first.CompareTo(second) >= 0 ? first : second;
    }
}

int x = 1, y = 2;
Utils.Swap(ref x, ref y);               // type inferred as int
Console.WriteLine(Utils.Max(3, 7));     // 7
Console.WriteLine(Utils.Max("apple", "banana")); // banana (lexical compare)
```

### 3.3 Constraints
Constraints restrict what types may be substituted for `T`, enabling the compiler to allow operations beyond `object`'s members.

| Constraint | Meaning |
|---|---|
| `where T : struct` | T must be a non-nullable value type |
| `where T : class` | T must be a reference type |
| `where T : new()` | T must have a public parameterless constructor (must be last constraint) |
| `where T : BaseClass` | T must derive from (or be) BaseClass |
| `where T : IInterface` | T must implement IInterface |
| `where T : U` | T must derive from or be the type parameter U (naked type constraint) |
| `where T : notnull` | T must be a non-nullable type (C# 8+) |
| `where T : unmanaged` | T must be an unmanaged type |

```csharp
public class Repository<T> where T : class, IEntity, new()
{
    public T CreateNew()
    {
        var entity = new T();   // allowed because of new() constraint
        return entity;
    }
}

public interface IEntity { int Id { get; set; } }
```
Multiple constraints on multiple parameters are each introduced with their own `where` clause:
```csharp
public class Converter<TInput, TOutput>
    where TInput : class
    where TOutput : struct
{ }
```

### 3.4 Generic Collections
The `System.Collections.Generic` namespace supersedes the legacy non-generic `System.Collections` (e.g., `ArrayList`, `Hashtable`) which store `object` and require boxing/casting.

```csharp
List<int> numbers = new() { 1, 2, 3 };               // vs legacy ArrayList (boxed objects)
Dictionary<string, int> ages = new() { ["Tom"] = 25 }; // vs legacy Hashtable
Queue<string> queue = new();
Stack<string> stack = new();
HashSet<int> uniqueIds = new();
```
(See section 4 for full details on each collection type.)

### 3.5 Variance (Covariance/Contravariance)

Variance applies to **generic interfaces and delegates** (not classes), describing how subtyping of type arguments relates to subtyping of the constructed generic type.

| Term | Keyword | Meaning | Example |
|---|---|---|---|
| **Covariance** | `out` | Allows a more derived type to be used where a less derived type is expected. Enables returning/producing `T`. | `IEnumerable<out T>` → `IEnumerable<string>` assignable to `IEnumerable<object>` |
| **Contravariance** | `in` | Allows a less derived type to be used where a more derived type is expected. Enables consuming/accepting `T`. | `IComparer<in T>` → `IComparer<object>` assignable to `IComparer<string>` |
| **Invariance** | (none) | No conversion allowed — exact type match required. | `List<T>` — `List<string>` is **not** `List<object>` |

```csharp
// Covariance: IEnumerable<out T> — T only appears in "output" positions (return values).
IEnumerable<string> strings = new List<string> { "a", "b" };
IEnumerable<object> objects = strings;           // OK — covariant conversion

// Contravariance: Action<in T> / IComparer<in T> — T only appears in "input" positions.
Action<object> printObject = obj => Console.WriteLine(obj);
Action<string> printString = printObject;        // OK — contravariant conversion
printString("hello");
```
**Why `List<T>` can't be covariant:** `List<T>` has methods that both produce (`T this[int] get`) and consume T (`Add(T item)`), so it must be **invariant** — if `List<string>` were usable as `List<object>`, you could `Add(new object())` into a `List<string>`, breaking type safety.

```csharp
public interface IProducer<out T> { T Produce(); }         // T only in output -> covariant OK
public interface IConsumer<in T>  { void Consume(T item); } // T only in input -> contravariant OK
```

### Generics — Common Pitfalls
- Forgetting constraints means you can only call members available on `object` inside the generic method.
- `default(T)` returns `null` for reference types, `0`/`false`/zeroed struct for value types — always use `default` instead of assuming `null`.
- Variance (`in`/`out`) only applies to **interfaces and delegates**, never classes or structs.
- Overusing generics where a simple `object`-based or non-generic design would be clearer can hurt readability.

---

# Day 2

## 4. Collections

The `System.Collections.Generic` namespace provides strongly-typed, reusable collection classes. Choosing the right one for the job (array lookup, insertion order, uniqueness, FIFO/LIFO) is a frequent exam/interview topic.

### 4.1 List\<T\>
A dynamically resizable, **ordered, index-accessible** array-backed list. Allows duplicates.
```csharp
List<string> names = new() { "Alice", "Bob" };
names.Add("Carol");
names.Insert(1, "Dave");
names.Remove("Bob");
Console.WriteLine(names[0]);     // Alice
Console.WriteLine(names.Count);  // 3
```
- Backed by an array; `Add` is amortized O(1), but `Insert`/`Remove` at arbitrary index is O(n) (shifts elements).
- Indexed access `list[i]` is O(1).

### 4.2 Dictionary\<TKey,TValue\>
A **hash-table-based** collection of unique keys mapped to values. No guaranteed order (though insertion order is often observed in practice, it's **not guaranteed** by the contract).
```csharp
Dictionary<string, int> stock = new()
{
    ["Apples"] = 50,
    ["Bananas"] = 30
};
stock["Cherries"] = 100;          // add or update
if (stock.TryGetValue("Apples", out int qty))
    Console.WriteLine(qty);        // 50

foreach (var kvp in stock)
    Console.WriteLine($"{kvp.Key}: {kvp.Value}");
```
- Lookup, insert, delete by key: average **O(1)**.
- Throws `KeyNotFoundException` on `dict[missingKey]` — prefer `TryGetValue` to avoid exceptions.

### 4.3 Queue\<T\>
**FIFO** (First-In-First-Out) collection.
```csharp
Queue<string> printJobs = new();
printJobs.Enqueue("Doc1");
printJobs.Enqueue("Doc2");
Console.WriteLine(printJobs.Dequeue()); // Doc1 (removed)
Console.WriteLine(printJobs.Peek());    // Doc2 (not removed)
```
Use for task scheduling, breadth-first traversal, message buffering.

### 4.4 Stack\<T\>
**LIFO** (Last-In-First-Out) collection.
```csharp
Stack<int> history = new();
history.Push(1);
history.Push(2);
history.Push(3);
Console.WriteLine(history.Pop());  // 3 (removed)
Console.WriteLine(history.Peek()); // 2 (not removed)
```
Use for undo/redo, expression evaluation, depth-first traversal, call-stack-like logic.

### 4.5 HashSet\<T\>
An **unordered collection of unique elements** backed by a hash table. Optimized for set operations and membership testing.
```csharp
HashSet<int> set1 = new() { 1, 2, 3, 4 };
HashSet<int> set2 = new() { 3, 4, 5, 6 };

bool added = set1.Add(3);           // false — 3 already exists
Console.WriteLine(set1.Contains(2)); // true, O(1) average

set1.UnionWith(set2);                // {1,2,3,4,5,6}
set1.IntersectWith(set2);            // {3,4,5,6} after union, intersect w/ set2 => {3,4,5,6}
set1.ExceptWith(set2);                // remove all elements also in set2
```
Use when uniqueness + fast membership checks matter and order is irrelevant.

### 4.6 IEnumerable / ICollection / IList Hierarchy

```
IEnumerable<T>
      ↑
ICollection<T>
      ↑
  IList<T>      (also IDictionary<TKey,TValue> branches separately from ICollection)
```

- **`IEnumerable<T>`**: the root abstraction — exposes only `GetEnumerator()`, i.e., the ability to **iterate** (`foreach`) forward-only, read-only, no count, no indexing. Supports **deferred execution** for LINQ.
- **`ICollection<T>`**: adds `Count`, `Add`, `Remove`, `Contains`, `Clear`, `CopyTo` — i.e., **modifiable, sized** collections, but **no indexing**.
- **`IList<T>`**: adds indexer `this[int index]`, `Insert(int, T)`, `RemoveAt(int)` — **ordered, index-accessible** collections.
- **`IDictionary<TKey,TValue>`**: a separate branch of `ICollection<KeyValuePair<TKey,TValue>>` adding key-based access.

```csharp
public interface IEnumerable<out T> : IEnumerable
{
    IEnumerator<T> GetEnumerator();
}

public interface ICollection<T> : IEnumerable<T>, IEnumerable
{
    int Count { get; }
    bool IsReadOnly { get; }
    void Add(T item);
    bool Remove(T item);
    void Clear();
    bool Contains(T item);
    void CopyTo(T[] array, int arrayIndex);
}

public interface IList<T> : ICollection<T>, IEnumerable<T>, IEnumerable
{
    T this[int index] { get; set; }
    int IndexOf(T item);
    void Insert(int index, T item);
    void RemoveAt(int index);
}
```

### 4.7 Comparison & When to Use Which

| Interface/Type | Indexed access | Add/Remove | Count known | Order | Duplicates | Typical use |
|---|---|---|---|---|---|---|
| `IEnumerable<T>` | ❌ | ❌ | ❌ (must enumerate) | iteration order only | n/a | Read-only iteration, LINQ pipelines, lazy/deferred queries |
| `ICollection<T>` | ❌ | ✅ | ✅ | depends on impl. | depends on impl. | When you need size/mutation but not index access |
| `IList<T>` | ✅ | ✅ | ✅ | preserved (sequence) | ✅ allowed | When order + positional access + mutation all matter |

| Collection | Access pattern | Order preserved | Duplicates allowed | Lookup speed | Typical use case |
|---|---|---|---|---|---|
| `List<T>` | Index | ✅ | ✅ | O(n) search, O(1) index | General-purpose ordered list |
| `Dictionary<K,V>` | Key | Not guaranteed | Keys unique, values can repeat | O(1) avg | Fast key→value lookup |
| `Queue<T>` | Enqueue/Dequeue only | ✅ FIFO | ✅ | O(1) enqueue/dequeue | Task queues, BFS |
| `Stack<T>` | Push/Pop only | ✅ LIFO | ✅ | O(1) push/pop | Undo history, DFS, parsing |
| `HashSet<T>` | Membership test | ❌ (unordered) | ❌ unique only | O(1) avg | Uniqueness, set math (union/intersect) |

**Rule of thumb:**
- Need fast lookup by a unique key → `Dictionary<K,V>`.
- Need ordered, indexable data with duplicates → `List<T>`.
- Need uniqueness / set algebra → `HashSet<T>`.
- Need strict processing order (first-come-first-served) → `Queue<T>`.
- Need "undo last action" / reverse order → `Stack<T>`.
- Writing a public API parameter that should only *read* data → accept `IEnumerable<T>` (most flexible for callers).
- Writing a method that needs to add/remove but not index → accept `ICollection<T>`.
- Need both indexing and mutation → accept/return `IList<T>` or concrete `List<T>`.

### Collections — Common Pitfalls
- Modifying a collection (`Add`/`Remove`) while iterating with `foreach` throws `InvalidOperationException` ("Collection was modified").
- Assuming `Dictionary<K,V>` preserves insertion order — not contractually guaranteed (though CLR implementation often appears ordered until removals occur).
- Using `ArrayList`/`Hashtable` (non-generic) in new code — causes boxing and loses compile-time type safety.
- Calling `dict[key]` for a possibly-missing key → throws; use `TryGetValue` or `ContainsKey`.
- `List<T>.Contains` / `IndexOf` is O(n) — for frequent membership checks, prefer `HashSet<T>` or `Dictionary<K,V>`.

---

## 5. C# Language Enhancements

### 5.1 var
Implicitly-typed local variable — the compiler infers the type at compile time from the right-hand side. It is **statically typed**, not dynamic.
```csharp
var age = 25;            // inferred as int
var name = "Infosys";    // inferred as string
var list = new List<int>(); // inferred as List<int>
```
Use when the type is obvious from context (e.g., `new List<int>()`) or verbose (e.g., LINQ anonymous types); avoid when it reduces readability.

### 5.2 Nullable Reference Types
Introduced in C# 8 to help catch potential `NullReferenceException`s **at compile time** via static flow analysis. Enabled via `<Nullable>enable</Nullable>` in the `.csproj` or `#nullable enable` pragma.
```csharp
#nullable enable
public class Person
{
    public string Name { get; set; } = string.Empty;   // non-nullable: must be assigned
    public string? MiddleName { get; set; }             // nullable: may be null
}

void Print(Person p)
{
    Console.WriteLine(p.Name.Length);        // OK, Name is non-nullable
    Console.WriteLine(p.MiddleName.Length);  // Warning CS8602: possible null dereference
    Console.WriteLine(p.MiddleName?.Length); // OK, null-conditional guards it
}
```
Important: this is a **compile-time, opt-in warning system** — it does **not** change runtime behavior or add actual null-checks; a `null` can still be forced in with `!` (null-forgiving operator) or via unannotated/older libraries.

### 5.3 Pattern Matching
Lets you test an expression's shape/type/value and extract data concisely.
```csharp
object obj = 42;

// Type pattern
if (obj is int i) Console.WriteLine($"int: {i}");

// Constant pattern
if (obj is 42) Console.WriteLine("It's forty-two");

// Property pattern
if (obj is string { Length: > 3 } s) Console.WriteLine($"Long string: {s}");

// Relational + logical patterns (C# 9+)
int score = 85;
string grade = score switch
{
    >= 90 => "A",
    >= 75 and < 90 => "B",
    >= 50 and < 75 => "C",
    _ => "F"
};

// Positional (deconstruction) pattern with records/tuples
(int X, int Y) point = (0, 0);
if (point is (0, 0)) Console.WriteLine("Origin");
```

### 5.4 Records
Reference types (or `record struct` for value types) designed for **immutable data models**, with compiler-generated value-based equality, `ToString()`, and `with`-expression non-destructive mutation.
```csharp
public record Person(string FirstName, string LastName);

var p1 = new Person("Ada", "Lovelace");
var p2 = new Person("Ada", "Lovelace");

Console.WriteLine(p1 == p2);     // True — value-based equality, NOT reference equality
Console.WriteLine(p1);           // Person { FirstName = Ada, LastName = Lovelace }

var p3 = p1 with { LastName = "King" }; // non-destructive mutation -> new object
Console.WriteLine(p3);           // Person { FirstName = Ada, LastName = King }
```
`record class` vs plain `class`: records get synthesized `Equals`/`GetHashCode`/`ToString`/`Deconstruct`/`with`; regular classes use reference equality by default.

### 5.5 Init-only Setters
`init` accessors allow a property to be set only during object initialization (constructor or object initializer), then become immutable — enabling immutability without requiring a constructor for every property.
```csharp
public class Product
{
    public string Name { get; init; } = string.Empty;
    public decimal Price { get; init; }
}

var product = new Product { Name = "Laptop", Price = 55000m }; // OK — object initializer
// product.Price = 60000m; // Compile error CS8852: Init-only property can only be assigned in an object initializer
```

### 5.6 String Interpolation
`$"..."` embeds expressions directly inside string literals, replacing verbose `string.Format`/concatenation.
```csharp
string name = "Infosys";
int year = 2024;
string message = $"Welcome to {name} training, batch of {year}!";
string formatted = $"Pi is approximately {Math.PI:F2}"; // format specifiers supported
string verbatimInterpolated = $@"Path: {Environment.CurrentDirectory}\logs";
```

### 5.7 Tuples
Lightweight, lightweight way to group multiple values without defining a class, using `System.ValueTuple` with named elements.
```csharp
(string Name, int Age) person = ("Rahul", 30);
Console.WriteLine($"{person.Name} is {person.Age}");

// Method returning multiple values
(int Min, int Max) FindMinMax(int[] nums) => (nums.Min(), nums.Max());

var (min, max) = FindMinMax(new[] { 4, 1, 9, 2 });
Console.WriteLine($"Min={min}, Max={max}");
```

### 5.8 Local Functions
Functions defined **inside** another method/constructor, scoped to that member, useful for helper logic that shouldn't be exposed publicly and that can capture enclosing variables (like a closure, but checked eagerly for definite assignment).
```csharp
public int Factorial(int n)
{
    if (n < 0) throw new ArgumentOutOfRangeException(nameof(n));
    return Calculate(n);

    // local function — only visible within Factorial
    int Calculate(int x) => x <= 1 ? 1 : x * Calculate(x - 1);
}
```
Difference from lambdas assigned to `Func<>`/`Action<>`: local functions can be recursive naturally, support `ref`/`out`/`in` parameters, and (when not capturing variables) avoid heap allocation of a closure delegate.

### 5.9 Expression-bodied Members
Concise `=>` syntax for members whose body is a single expression — applicable to methods, properties, constructors, finalizers, indexers.
```csharp
public class Circle
{
    public double Radius { get; set; }

    // Expression-bodied property (read-only)
    public double Area => Math.PI * Radius * Radius;

    // Expression-bodied method
    public override string ToString() => $"Circle(r={Radius})";

    // Expression-bodied constructor
    public Circle(double radius) => Radius = radius;
}
```

### 5.10 Null-coalescing / Null-conditional Operators
```csharp
string? name = null;
string displayName = name ?? "Guest";              // null-coalescing: use right side if left is null
name ??= "DefaultName";                              // null-coalescing assignment (C# 8)

Person? person = null;
int? length = person?.Name?.Length;                  // null-conditional: short-circuits to null instead of throwing
person?.Greet();                                     // calls Greet() only if person is not null

int[]? arr = null;
var first = arr?[0];                                 // null-conditional indexer
```

### 5.11 Target-typed new
`new(...)` infers the type from the target (variable declaration, field, or parameter type) instead of repeating it.
```csharp
List<string> names = new();                   // equivalent to new List<string>()
Dictionary<int, string> map = new() { [1] = "One" };
Person person = new("Ada", "Lovelace");        // target type is Person
```

### 5.12 Switch Expressions
A concise, **expression-based** alternative to the `switch` *statement*, returning a value directly; uses `=>` and requires exhaustiveness (`_` discard as default).
```csharp
int dayNumber = 3;
string dayName = dayNumber switch
{
    1 => "Monday",
    2 => "Tuesday",
    3 => "Wednesday",
    4 => "Thursday",
    5 => "Friday",
    6 or 7 => "Weekend",
    _ => throw new ArgumentOutOfRangeException(nameof(dayNumber))
};
```

### 5.13 C# 14 Highlights (Current — ships with .NET 10)
> **C# 14 is the latest C# language version** (ships with **.NET 10**, used with **Visual Studio 2026**). It builds on everything above (var, pattern matching, records, etc. are all still valid and current) — these are the newest additions worth knowing for the exam.

**a) The `field` keyword — backing field without declaring one**
Inside a property accessor, `field` refers to a compiler-synthesized backing field, so you no longer need to declare a private field manually just to add validation/logic to one accessor.
```csharp
public class Person
{
    // No manual "_name" field needed — "field" is the compiler-generated backing field
    public string Name
    {
        get;
        set => field = value ?? throw new ArgumentNullException(nameof(value));
    }

    // Handy for lazy initialization too
    public SqlConnection Connection => field ??= new SqlConnection("connection-string");
}
```

**b) Extension members — extension properties & static extension members**
Beyond extension *methods*, C# 14's `extension` block syntax lets you declare extension **properties** and extension members that act as **static** members of the extended type.
```csharp
public static class EnumerableExtensions
{
    extension<TSource>(IEnumerable<TSource> source)
    {
        // Extension property (instance-like)
        public bool IsEmpty => !source.Any();
    }

    extension<TSource>(IEnumerable<TSource>)
    {
        // Static extension member (called as IEnumerable<int>.Identity)
        public static IEnumerable<TSource> Identity => Enumerable.Empty<TSource>();
    }
}

bool empty = someList.IsEmpty;                 // uses extension property
var identity = IEnumerable<int>.Identity;      // uses static extension member
```

**c) Null-conditional assignment — `?.`/`?[]` on the left-hand side**
The null-conditional operators can now appear on the left of an assignment (including compound assignment); the right side is evaluated only if the left side isn't null.
```csharp
// Before C# 14:
if (customer is not null) customer.Order = GetCurrentOrder();

// C# 14:
customer?.Order = GetCurrentOrder();   // GetCurrentOrder() is skipped entirely if customer is null
customer?.Total += 100m;               // works with compound assignment too (+=, -=, etc.)
// Note: ++ and -- are NOT allowed with null-conditional assignment
```

**d) Implicit span conversions**
C# 14 adds first-class, more natural implicit conversions between `T[]`, `Span<T>`, and `ReadOnlySpan<T>`, reducing the need for explicit casts/`.AsSpan()` calls in many cases.
```csharp
void PrintAll(ReadOnlySpan<int> values)
{
    foreach (var v in values) Console.WriteLine(v);
}

int[] numbers = { 1, 2, 3 };
PrintAll(numbers);          // implicit int[] -> ReadOnlySpan<int> conversion, no .AsSpan() needed

Span<int> span = numbers;   // implicit int[] -> Span<int> conversion
```

> Other C# 14 additions (brief, less exam-critical): `nameof` now accepts unbound generic types (e.g., `nameof(List<>)` → `"List"`), lambda parameters can take modifiers like `out`/`ref`/`scoped` without specifying types, and `partial` can now apply to constructors and events.

### C# Enhancements — Comparison Table

| Feature | Old approach | Modern approach | Benefit |
|---|---|---|---|
| Type grouping | Separate `out` params / custom class | Tuples `(T1,T2)` | Less boilerplate |
| Multi-value return | `out` parameters | Tuples, records | Readability |
| Immutable DTOs | Manual readonly props + constructor | `record` + `init` | Less code, built-in equality |
| Null checks | `if (x != null)` nested | `x?.y?.z`, `??`, `??=` | Conciseness, fewer NREs |
| Switch logic | `switch` statement with `break` | `switch` expression | Expression-based, exhaustive |
| String building | `string.Format`/concatenation | `$"{}"` interpolation | Readability |

### C# Enhancements — Common Pitfalls
- Nullable reference types are **compile-time only** — `!` (null-forgiving) can still cause a real `NullReferenceException` at runtime if misused.
- `record` equality is **value-based**; don't assume reference equality semantics carry over from regular classes.
- `init` only blocks assignment **after** construction — it is still mutable *during* object initialization syntax.
- Switch expressions **must be exhaustive** (or include `_`) — missing cases throw `SwitchExpressionException` at runtime if not caught by compiler warnings.

---

# Day 3

## 6. Delegates

**Definition:** A delegate is a type-safe, object-oriented function pointer — it holds a reference to a method (or methods) with a matching signature and can invoke them, enabling callback and event-driven designs.

```csharp
public delegate int MathOperation(int a, int b);
```

### 6.1 Single-cast Delegates
A delegate instance referencing exactly **one** method.
```csharp
public delegate int MathOperation(int a, int b);

public class Calculator
{
    public static int Add(int a, int b) => a + b;
}

MathOperation op = Calculator.Add;
Console.WriteLine(op(3, 4));   // 7
```

### 6.2 Multicast Delegates
Delegates in C# are inherently multicast (via `System.MulticastDelegate`) — combining multiple method references with `+=`/`-=`; invoking calls them **in order**. If the delegate has a return value, invoking it returns **only the result of the last invoked method** (intermediate return values are discarded unless you manually iterate the invocation list).
```csharp
public delegate void Notify(string message);

public class Program
{
    static void Log(string msg) => Console.WriteLine($"LOG: {msg}");
    static void Email(string msg) => Console.WriteLine($"EMAIL: {msg}");

    static void Main()
    {
        Notify notify = Log;
        notify += Email;          // multicast: now invokes Log then Email
        notify("System started"); // prints both lines, in order added

        notify -= Log;            // remove Log
        notify("Second event");   // only Email fires now
    }
}
```
To capture all return values from a multicast delegate, iterate `GetInvocationList()`:
```csharp
Func<int> multi = () => 1;
multi += () => 2;
multi += () => 3;
foreach (Func<int> f in multi.GetInvocationList())
    Console.WriteLine(f());      // prints 1, 2, 3
Console.WriteLine(multi());      // prints 3 only (last one wins for direct invoke)
```

### 6.3 Anonymous Methods
Methods defined inline using the `delegate` keyword without a separate named method — predecessor to lambda expressions (C# 2.0).
```csharp
MathOperation subtract = delegate (int a, int b)
{
    return a - b;
};
Console.WriteLine(subtract(10, 4)); // 6

// Anonymous methods can also omit the parameter list entirely to match any signature:
Action noParamsNeeded = delegate { Console.WriteLine("Fires regardless of delegate's params"); };
```

### 6.4 Delegate Enhancements: Func, Action, Predicate
BCL provides generic built-in delegate types so you rarely need to declare your own `delegate` keyword types.

| Delegate | Signature | Returns | Typical use |
|---|---|---|---|
| `Action` | `Action()` ... `Action<T1,...,T16>` | `void` | Perform an operation, no result |
| `Func<...,TResult>` | `Func<TResult>` ... `Func<T1,...,T16,TResult>` | `TResult` (last type param) | Compute/return a value |
| `Predicate<T>` | `Predicate<T>(T obj)` | `bool` | Test a condition on a single object (used heavily by `List<T>.Find`, etc.) |

```csharp
Action<string> greet = name => Console.WriteLine($"Hello, {name}!");
greet("World");

Func<int, int, int> add = (a, b) => a + b;
Console.WriteLine(add(2, 3));       // 5

Predicate<int> isEven = n => n % 2 == 0;
Console.WriteLine(isEven(4));        // True

List<int> nums = new() { 1, 2, 3, 4, 5, 6 };
List<int> evens = nums.FindAll(isEven); // uses Predicate<int>
```

### Func vs Action vs Predicate — Comparison

| Aspect | `Action<T...>` | `Func<T...,TResult>` | `Predicate<T>` |
|---|---|---|---|
| Return type | `void` | Generic `TResult` | `bool` (fixed) |
| Parameter count | 0–16 | 0–16 (plus return type) | Exactly 1 |
| Common usage | Side-effecting callback (e.g., logging) | Transform/compute value (LINQ `Select`) | Filtering condition (LINQ `Where`, `List.Find`) |
| Equivalent to | `delegate void X(T...)` | `delegate TResult X(T...)` | `delegate bool X(T obj)` |

### 6.5 Lambda Expressions
Concise inline function syntax (`=>` "goes to" operator), can be assigned to any compatible delegate type (`Func`, `Action`, `Predicate`, or custom delegates), or compiled to `Expression<TDelegate>` trees for LINQ providers like EF Core.
```csharp
Func<int, int> square = x => x * x;              // expression lambda
Func<int, int, int> multiply = (x, y) =>          // statement lambda (block body)
{
    int result = x * y;
    return result;
};
Action sayHi = () => Console.WriteLine("Hi!");    // no parameters
```
Lambdas **capture variables from the enclosing scope** (closures):
```csharp
int factor = 10;
Func<int, int> scale = x => x * factor;  // captures 'factor'
Console.WriteLine(scale(5));  // 50
factor = 20;
Console.WriteLine(scale(5));  // 100 — captured by reference, reflects later changes
```

### 6.6 Events Built on Delegates
An **event** is a special, restricted wrapper around a (usually multicast) delegate that enforces the **publish-subscribe** pattern: the declaring class can raise (`Invoke`) it, but subscribers outside the class can only `+=`/`-=`, not invoke it directly or overwrite it with `=`.
```csharp
public class Button
{
    // Standard .NET event pattern: EventHandler / EventHandler<TEventArgs>
    public event EventHandler? Clicked;

    public void SimulateClick()
    {
        // raise the event, checking for null (no subscribers) first
        Clicked?.Invoke(this, EventArgs.Empty);
    }
}

public class Program
{
    static void Main()
    {
        var button = new Button();
        button.Clicked += Button_Clicked;        // subscribe
        button.Clicked += (s, e) => Console.WriteLine("Lambda subscriber fired too!");

        button.SimulateClick();                   // fires both handlers in order

        button.Clicked -= Button_Clicked;          // unsubscribe
    }

    static void Button_Clicked(object? sender, EventArgs e)
        => Console.WriteLine("Button was clicked!");
}
```
**Delegate vs Event:**

| Aspect | Delegate field | `event` keyword |
|---|---|---|
| External assignment | `obj.Del = someMethod;` allowed (overwrites all subscribers!) | Not allowed — compile error outside declaring class |
| External invoke | `obj.Del();` allowed | Not allowed outside declaring class — only `+=`/`-=` |
| Purpose | General callback mechanism | Specifically for publish/subscribe notification |

### Delegates — Common Pitfalls
- Invoking a multicast delegate with a return type only yields the **last** subscriber's return value — others are silently discarded unless you use `GetInvocationList()`.
- Forgetting the **null-conditional** `?.Invoke(...)` when raising an event with no subscribers throws `NullReferenceException`.
- Subscribing a lambda that captures a loop variable incorrectly in older C# (pre-5 `foreach` capture bug) — modern C# fixed per-iteration capture for `foreach`, but still relevant for `for` loops reusing one variable.
- Memory leaks from forgetting to unsubscribe (`-=`) long-lived publisher events referencing short-lived subscriber objects.

---

# Day 4

## 7. LINQ

**Language Integrated Query (LINQ)** provides a consistent, declarative query syntax over in-memory collections (`LINQ to Objects`), XML, databases (`LINQ to Entities`/EF Core), etc., built on `IEnumerable<T>`/`IQueryable<T>` extension methods.

### 7.1 Query Syntax vs Method Syntax

Both produce **identical compiled code** — query syntax is syntactic sugar that the compiler translates into method (fluent/lambda) syntax calls.

```csharp
int[] numbers = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// Query syntax
var queryResult =
    from n in numbers
    where n % 2 == 0
    orderby n descending
    select n;

// Method syntax (equivalent, compiler-generated translation)
var methodResult = numbers
    .Where(n => n % 2 == 0)
    .OrderByDescending(n => n);

// Both produce: 10, 8, 6, 4, 2
```

| Aspect | Query Syntax | Method Syntax |
|---|---|---|
| Style | SQL-like, declarative | Fluent, chained lambda calls |
| Readability | Better for complex joins/grouping | Better for simple filters/short chains |
| Operator coverage | Only a subset (`from`, `where`, `select`, `orderby`, `group`, `join`, `let`, `into`) | **Full** operator set (`Aggregate`, `Any`, `Skip`, `Take`, `FirstOrDefault`, etc. — no query-syntax equivalent) |
| Compilation | Translated by compiler into method calls | Compiled directly |

Some operators (`Count`, `Sum`, `Average`, `First`, `Any`, `Aggregate`, etc.) have **no query-syntax keyword** — you must mix syntaxes or wrap in parentheses:
```csharp
int evenCount = (from n in numbers where n % 2 == 0 select n).Count();
```

### 7.2 Deferred vs Immediate Execution

- **Deferred (lazy) execution:** The query variable stores the *query definition*, not the results. The query **does not execute** until the collection is iterated (`foreach`, `.ToList()`, `.ToArray()`, etc.). Applies to most operators returning `IEnumerable<T>`/`IQueryable<T>` (`Where`, `Select`, `OrderBy`, `GroupBy`, `Join`, `Skip`, `Take`...).
- **Immediate execution:** The query executes **right away** and returns a concrete result. Applies to operators returning a single value or forcing materialization: `ToList()`, `ToArray()`, `ToDictionary()`, `Count()`, `Sum()`, `Average()`, `Max()`, `Min()`, `First()`, `Single()`, `Any()`, `All()`, etc.

```csharp
List<int> numbers = new() { 1, 2, 3 };

// Deferred: nothing executes yet, query is just an expression tree/iterator definition.
IEnumerable<int> query = numbers.Where(n => n > 1);

numbers.Add(10); // mutate the source BEFORE enumerating

foreach (var n in query)
    Console.WriteLine(n);
// Output: 2, 3, 10  <-- the newly added 10 IS included, proving deferred execution
// re-running the query re-evaluates the source each time it is enumerated.

// Immediate: executes NOW, snapshot captured into a List<int>.
List<int> materialized = numbers.Where(n => n > 1).ToList();
numbers.Add(99);
// materialized is NOT affected by the later Add(99) — it's a fixed snapshot.
Console.WriteLine(string.Join(",", materialized)); // 2,3,10
```

**Why it matters (exam-critical):**
- Deferred execution means a query can produce **different results each time it is enumerated** if the underlying source changes — a common source of subtle bugs.
- Multiple enumerations of a deferred query **re-run the whole pipeline each time** — potentially expensive (e.g., re-querying a database). Call `.ToList()`/`.ToArray()` once if you need to reuse results.
- `Where`, `Select`, `OrderBy` etc. use **iterator blocks (`yield return`)** internally, which is why they defer.

### 7.3 Common LINQ Operators

Sample data used throughout:
```csharp
public record Employee(int Id, string Name, string Department, decimal Salary);

List<Employee> employees = new()
{
    new(1, "Alice", "Engineering", 85000),
    new(2, "Bob",   "Engineering", 72000),
    new(3, "Carol", "Sales",       65000),
    new(4, "Dave",  "Sales",       58000),
    new(5, "Eve",   "HR",          60000),
};
```

| Operator | Purpose | Example | Sample output |
|---|---|---|---|
| `Where` | Filters elements by predicate | `employees.Where(e => e.Salary > 60000)` | Alice(85000), Bob(72000), Carol(65000) |
| `Select` | Projects/transforms each element | `employees.Select(e => e.Name)` | Alice, Bob, Carol, Dave, Eve |
| `OrderBy` / `OrderByDescending` | Sorts ascending/descending | `employees.OrderBy(e => e.Salary)` | Dave(58000)...Alice(85000) |
| `GroupBy` | Groups elements by key | `employees.GroupBy(e => e.Department)` | 3 groups: Engineering[Alice,Bob], Sales[Carol,Dave], HR[Eve] |
| `Join` | Inner-joins two sequences on matching keys | see below | matched pairs only |
| `Aggregate` | Applies an accumulator function across a sequence | `employees.Aggregate(0m, (sum, e) => sum + e.Salary)` | 340000 |
| `First` / `FirstOrDefault` | Returns first (matching) element; `First` throws if none, `FirstOrDefault` returns `default` | `employees.First(e => e.Department == "HR")` | Eve(60000) |
| `Single` / `SingleOrDefault` | Returns the ONE matching element; throws if 0 or **more than 1** match | `employees.Single(e => e.Id == 5)` | Eve(60000) |
| `Any` | True if at least one element matches (or sequence is non-empty) | `employees.Any(e => e.Salary > 80000)` | True |
| `All` | True if every element matches | `employees.All(e => e.Salary > 50000)` | True |
| `Count` / `Sum` / `Average` / `Max` / `Min` | Aggregation | `employees.Count(e => e.Department == "Sales")` | 2 |
| `Skip` / `Take` | Pagination — skip N, take N | `employees.OrderBy(e=>e.Salary).Skip(1).Take(2)` | Eve(60000), Carol(65000) |
| `Distinct` | Removes duplicate elements | `employees.Select(e => e.Department).Distinct()` | Engineering, Sales, HR |
| `ToList` / `ToArray` / `ToDictionary` | Immediate materialization | `employees.ToDictionary(e => e.Id)` | Dictionary keyed by Id |

```csharp
// Where + Select chained (method syntax)
var highEarnerNames = employees
    .Where(e => e.Salary > 60000)
    .Select(e => e.Name);
// Output: Alice, Bob, Carol

// GroupBy
var byDept = employees.GroupBy(e => e.Department);
foreach (var group in byDept)
{
    Console.WriteLine($"{group.Key}: {string.Join(", ", group.Select(e => e.Name))}");
}
// Output:
// Engineering: Alice, Bob
// Sales: Carol, Dave
// HR: Eve

// Join — matching Employees to a Department budget list
public record DeptBudget(string Department, decimal Budget);
List<DeptBudget> budgets = new()
{
    new("Engineering", 500000),
    new("Sales", 300000)
};

var joined = employees.Join(
    budgets,
    e => e.Department,     // outer key selector
    b => b.Department,     // inner key selector
    (e, b) => new { e.Name, e.Department, b.Budget }); // result selector

foreach (var item in joined)
    Console.WriteLine($"{item.Name} - {item.Department} - Budget: {item.Budget}");
// Output (HR excluded — no matching budget record, inner join semantics):
// Alice - Engineering - Budget: 500000
// Bob - Engineering - Budget: 500000
// Carol - Sales - Budget: 300000
// Dave - Sales - Budget: 300000

// Aggregate
decimal totalSalary = employees.Aggregate(0m, (acc, e) => acc + e.Salary);
Console.WriteLine(totalSalary); // 340000

// Query syntax equivalent of GroupBy + Join
var query =
    from e in employees
    join b in budgets on e.Department equals b.Department
    group e by e.Department into deptGroup
    select new { Department = deptGroup.Key, Count = deptGroup.Count() };
```

### Query Syntax vs Method Syntax — Side-by-Side
```csharp
// Query syntax
var q1 = from e in employees
         where e.Department == "Engineering"
         orderby e.Salary descending
         select new { e.Name, e.Salary };

// Method syntax
var q2 = employees
         .Where(e => e.Department == "Engineering")
         .OrderByDescending(e => e.Salary)
         .Select(e => new { e.Name, e.Salary });
// q1 and q2 produce identical results: Alice(85000), Bob(72000)
```

### LINQ — Common Pitfalls
- Calling `.First()`/`.Single()` on an empty/no-match sequence throws `InvalidOperationException` — use `FirstOrDefault()`/`SingleOrDefault()` and check for `null`/default when absence is expected.
- `Single()` throws if **more than one** element matches — it asserts exactly one, unlike `First()`.
- Re-enumerating a deferred `IEnumerable<T>` query backed by an expensive source (e.g., DB call) multiple times re-executes it each time — materialize with `.ToList()` if reused.
- **Multiple enumeration bug:** `var q = source.Where(...); if (q.Any()) { foreach (var x in q) ... }` — evaluates the query **twice**.
- `OrderBy` followed by another `OrderBy` **overwrites** the prior sort; use `ThenBy`/`ThenByDescending` to add secondary sort keys.
- `IQueryable<T>` (EF Core) vs `IEnumerable<T>` (LINQ to Objects): calling `.ToList()` too early forces evaluation in memory instead of translating further operators to SQL — can hurt performance ("client evaluation").

---

## 8. Asynchronous Programming

Asynchronous programming lets I/O-bound (and some CPU-bound) operations run **without blocking the calling thread**, improving scalability (especially in UI apps avoiding frozen UIs, and servers avoiding thread-pool starvation).

### 8.1 async/await, Task, Task\<T\>

- `Task` represents an asynchronous operation that does **not** return a value (conceptually like `void` but awaitable).
- `Task<TResult>` represents an asynchronous operation that **returns** a value of type `TResult`.
- `async` marks a method as containing `await` expressions; the compiler transforms it into a state machine.
- `await` suspends execution of the async method until the awaited `Task` completes, **without blocking the calling thread** — control returns to the caller, which can do other work.

```csharp
public async Task<string> DownloadContentAsync(string url)
{
    using var client = new HttpClient();
    string content = await client.GetStringAsync(url);  // yields control until I/O completes
    return content.ToUpper();
}

public async Task RunAsync()
{
    string result = await DownloadContentAsync("https://example.com");
    Console.WriteLine(result);
}
```
Internally, the compiler rewrites an `async` method into a state machine (implementing `IAsyncStateMachine`) that resumes at the point after each `await` once the awaited task completes, typically via the `SynchronizationContext`/`TaskScheduler` captured at the `await` point (unless `ConfigureAwait(false)` is used).

### 8.2 async void vs async Task

| Aspect | `async void` | `async Task` |
|---|---|---|
| Caller can `await` it | ❌ No | ✅ Yes |
| Exceptions | Thrown directly on the `SynchronizationContext` (often **crashes the process** — cannot be caught by caller's try/catch) | Captured in the returned `Task`; observed via `await` (propagates normally through caller's try/catch) |
| Composability | Cannot be awaited, combined with `Task.WhenAll`, etc. | Fully composable |
| Valid/intended use case | **Only** for event handlers (e.g., WinForms/WPF button click handlers) where the signature is fixed by the framework | Virtually everywhere else — library methods, business logic |

```csharp
// BAD: async void — exception cannot be caught by the caller
public async void RiskyOperation()
{
    throw new InvalidOperationException("Boom!");
}

// Caller:
try
{
    RiskyOperation(); // this try/catch CANNOT catch the exception — app may crash
}
catch (Exception ex)
{
    Console.WriteLine("This will NOT run for async void exceptions.");
}

// GOOD: async Task — exception properly observed via await
public async Task SafeOperationAsync()
{
    throw new InvalidOperationException("Boom!");
}

try
{
    await SafeOperationAsync();
}
catch (Exception ex)
{
    Console.WriteLine($"Caught: {ex.Message}"); // this WILL run
}
```

### 8.3 Exception Handling in Async Code
- Exceptions thrown inside an `async Task`/`async Task<T>` method are captured and stored on the returned `Task`; they surface when the task is `await`ed (as the original exception) or via `.Result`/`.Wait()` (wrapped in an `AggregateException`).
- Standard `try/catch` around an `await` works exactly as with synchronous code.
```csharp
public async Task ProcessAsync()
{
    try
    {
        await Task.Run(() => throw new ArgumentException("Invalid input"));
    }
    catch (ArgumentException ex)
    {
        Console.WriteLine($"Handled: {ex.Message}");
    }
}
```
- When using `Task.WhenAll`, if multiple tasks fault, **awaiting the combined task re-throws only the first exception**, but all exceptions are available via `Task.Exception.InnerExceptions` (an `AggregateException`) if you inspect the task directly instead of awaiting.
```csharp
Task t1 = Task.FromException(new InvalidOperationException("Error 1"));
Task t2 = Task.FromException(new ArgumentException("Error 2"));
Task combined = Task.WhenAll(t1, t2);
try
{
    await combined;
}
catch (Exception ex)
{
    Console.WriteLine($"await re-throws first: {ex.Message}"); // "Error 1"
    foreach (var inner in combined.Exception!.InnerExceptions)
        Console.WriteLine($"All errors: {inner.Message}");      // Error 1, Error 2
}
```

### 8.4 Task.WhenAll / Task.WhenAny

- **`Task.WhenAll`**: returns a single `Task` (or `Task<TResult[]>`) that completes when **all** supplied tasks complete — runs them **concurrently**, much faster than awaiting sequentially.
- **`Task.WhenAny`**: returns a `Task<Task>` that completes as soon as **any one** of the supplied tasks completes first (useful for timeouts/races).

```csharp
public async Task<int> GetDataAsync(int id, int delayMs)
{
    await Task.Delay(delayMs);
    return id * 10;
}

// WhenAll — concurrent execution, waits for all
public async Task RunAllAsync()
{
    Task<int> task1 = GetDataAsync(1, 1000);
    Task<int> task2 = GetDataAsync(2, 500);
    Task<int> task3 = GetDataAsync(3, 1500);

    int[] results = await Task.WhenAll(task1, task2, task3);
    // Total wait ≈ 1500ms (the longest), NOT 1000+500+1500=3000ms (sequential)
    Console.WriteLine(string.Join(",", results)); // 10,20,30
}

// WhenAny — race / timeout pattern
public async Task RunWithTimeoutAsync()
{
    Task<int> dataTask = GetDataAsync(1, 3000);
    Task timeoutTask = Task.Delay(1000);

    Task completed = await Task.WhenAny(dataTask, timeoutTask);
    if (completed == timeoutTask)
        Console.WriteLine("Timed out waiting for data!");
    else
        Console.WriteLine($"Data arrived: {await dataTask}");
}
```

### 8.5 Deadlocks and ConfigureAwait

**Classic deadlock scenario:** Blocking on async code (`.Result` or `.Wait()`) from a context that has a **captured `SynchronizationContext`** (e.g., ASP.NET classic / WPF / WinForms UI thread) causes a deadlock:

```csharp
// DEADLOCK-PRONE (e.g., in a WPF button click handler or old ASP.NET MVC action)
public void ButtonClick_Deadlock()
{
    string result = GetDataAsync().Result;  // BLOCKS the UI/request thread
}

public async Task<string> GetDataAsync()
{
    await Task.Delay(1000);   // by default, captures the current SynchronizationContext
    return "done";            // tries to resume on the ORIGINAL (UI) thread...
                               // ...but that thread is blocked waiting on .Result above → DEADLOCK
}
```
**Why it deadlocks:**
1. `ButtonClick_Deadlock` calls `.Result`, which **synchronously blocks** the UI thread.
2. `GetDataAsync`'s `await Task.Delay(1000)` captures the UI `SynchronizationContext` and, upon completion, tries to **resume back on that same UI thread**.
3. The UI thread is blocked (step 1) waiting for the result, so it can never run the continuation — **deadlock**.

**Fix 1 — avoid blocking, use `await` all the way up ("async all the way"):**
```csharp
public async void ButtonClick_Fixed()
{
    string result = await GetDataAsync(); // non-blocking; no deadlock
}
```

**Fix 2 — `ConfigureAwait(false)`:** tells the awaited task **not** to resume on the captured context — it resumes on any available thread-pool thread, avoiding the context dependency (commonly used in library code that doesn't need the original context).
```csharp
public async Task<string> GetDataAsync()
{
    await Task.Delay(1000).ConfigureAwait(false); // doesn't need to resume on UI thread
    return "done";
}
```
`ConfigureAwait(false)` reduces (but does not eliminate — if the blocking `.Result`/`.Wait()` call is the direct problem, `await` is still the real fix) deadlock risk and also slightly improves performance by avoiding unnecessary context-marshaling. Note: ASP.NET Core has **no `SynchronizationContext`** by default, so this specific deadlock is primarily an ASP.NET classic/WPF/WinForms/Console-with-custom-context concern — but `ConfigureAwait(false)` remains good practice in reusable library code.

### Async — Comparison Table

| Aspect | `Task` (non-generic) | `Task<T>` |
|---|---|---|
| Represents | Async operation with no return value | Async operation returning a `T` |
| Await yields | nothing (`void`-like) | the `T` result |
| Example | `async Task SaveAsync()` | `async Task<int> CountAsync()` |

| Aspect | `async void` | `async Task` |
|---|---|---|
| Awaitable | No | Yes |
| Exception propagation | Crashes app / unobservable | Propagates via returned Task |
| Use case | UI event handlers only | Everywhere else |

### Async — Common Pitfalls
- Using `.Result`/`.Wait()` on an async method from a UI/ASP.NET-classic context → deadlock risk.
- `async void` methods — exceptions aren't catchable by the caller; avoid except for event handlers.
- Forgetting `await` (calling an async method without awaiting it — "fire and forget") silently swallows exceptions and doesn't wait for completion.
- Overusing `Task.Run` for I/O-bound work — `Task.Run` is for **CPU-bound** work to offload to a thread-pool thread; I/O-bound work should use the native async API (`HttpClient.GetAsync`, `SqlCommand.ExecuteReaderAsync`, etc.) which doesn't consume a thread while waiting.
- Not using `ConfigureAwait(false)` in library code can unnecessarily couple it to a UI context and increase deadlock risk for consumers.
- `async` lambda assigned to `Action`/`void`-returning delegate silently becomes `async void` with the same pitfalls.

---

## 9. Likely FA/Exam Questions — Model Answers

**Q1. State the five SOLID principles with one-line definitions.**
> SRP — a class should have only one reason to change. OCP — entities should be open for extension, closed for modification. LSP — subtypes must be substitutable for their base types without breaking correctness. ISP — clients should not depend on interfaces/methods they don't use. DIP — high-level modules should depend on abstractions, not concrete low-level modules.

**Q2. Why does the Rectangle/Square example violate LSP?**
> Because `Square` overrides `Width`/`Height` setters to force both dimensions equal, changing behavior callers expect from `Rectangle` (setting Width shouldn't affect Height). Substituting a `Square` where a `Rectangle` is expected produces incorrect `Area` results, violating the "substitutable without altering correctness" contract.

**Q3. What is the difference between `throw;` and `throw ex;`?**
> `throw;` re-throws the current exception while preserving its original stack trace (where it was first thrown). `throw ex;` resets the stack trace to the current catch block's location, losing the original throw-site information — making debugging harder. Always prefer `throw;` when re-throwing.

**Q4. What is an exception filter and why is it useful?**
> A `catch (ExceptionType ex) when (condition)` clause that evaluates a boolean condition to decide whether that catch block handles the exception, without unwinding the stack if false. Useful for branching handling logic by exception properties (e.g., HTTP status code) and for side-effecting logging that doesn't consume the exception.

**Q5. Why use generics instead of `object`-based or non-generic collections (e.g., ArrayList)?**
> Generics give compile-time type safety (catching type errors before runtime), eliminate boxing/unboxing overhead for value types, and avoid repetitive casting, while allowing a single implementation to be reused across many types.

**Q6. Explain covariance and contravariance with examples.**
> Covariance (`out T`) allows a more derived type where a less derived is expected — e.g., `IEnumerable<string>` can be used as `IEnumerable<object>`. Contravariance (`in T`) allows a less derived type where a more derived is expected — e.g., `Action<object>` can be used as `Action<string>`. Both apply only to interfaces/delegates, not classes, because classes like `List<T>` support both producing and consuming `T`, which must remain invariant for type safety.

**Q7. Compare `IEnumerable<T>`, `ICollection<T>`, and `IList<T>`.**
> `IEnumerable<T>` only supports forward iteration (`GetEnumerator`). `ICollection<T>` extends it with `Count`, `Add`, `Remove`, `Clear`, `Contains` (size-aware, mutable, but no indexing). `IList<T>` extends `ICollection<T>` with indexer access, `Insert`, and `RemoveAt` (ordered + indexable + mutable).

**Q8. When would you choose `Dictionary<K,V>` over `List<T>`?**
> When you need fast (average O(1)) lookup, insert, and delete by a unique key, rather than by position; `List<T>` lookup by value is O(n) while `Dictionary` key lookup is O(1) on average via hashing.

**Q9. What problem do nullable reference types solve, and what are their limits?**
> They let the compiler perform static flow analysis to warn about possible `null` dereferences at compile time, reducing `NullReferenceException`s. Limitation: it's purely a compile-time warning system — it doesn't add runtime null checks, and the null-forgiving operator (`!`) or external/unannotated code can still produce real null references at runtime.

**Q10. What is the difference between `record` and `class` equality?**
> Records get compiler-synthesized **value-based** equality (`Equals`/`GetHashCode` compare property values), whereas regular classes use **reference equality** by default (two instances are equal only if they are the same object reference), unless you override `Equals`/`GetHashCode` manually.

**Q11. What's the difference between a single-cast and multicast delegate invocation when the delegate returns a value?**
> Invoking a multicast delegate directly executes all subscribers in order but returns only the **last** subscriber's return value; prior return values are discarded unless you manually call `GetInvocationList()` and invoke each delegate individually to capture every result.

**Q12. Differentiate Func, Action, and Predicate.**
> `Action<T...>` represents a method returning `void`. `Func<T...,TResult>` represents a method returning `TResult` (last generic parameter). `Predicate<T>` represents a method taking exactly one parameter and returning `bool`, typically used for filtering/testing conditions (e.g., `List<T>.Find`).

**Q13. How do events differ from plain delegate fields?**
> A plain public delegate field can be **overwritten** (`obj.Del = x`) or **invoked** directly by any external code. An `event` restricts external code to only `+=`/`-=` subscription, preventing accidental overwrite of other subscribers and enforcing the publish-subscribe pattern; only the declaring class can invoke/raise it.

**Q14. Explain deferred vs immediate execution in LINQ with an example scenario where it matters.**
> Deferred execution means operators like `Where`/`Select`/`OrderBy` build an iterator/query definition that only executes when enumerated (`foreach`, `ToList()`, etc.); it matters because if the source collection changes between query definition and enumeration, the query reflects the **latest** state, and re-enumerating re-runs the whole pipeline (potentially re-querying a database). Immediate execution operators (`ToList`, `Count`, `First`, etc.) run right away and return a snapshot.

**Q15. Differentiate `First()`, `FirstOrDefault()`, and `Single()`.**
> `First()` returns the first matching element or throws `InvalidOperationException` if none match. `FirstOrDefault()` returns the first match or the type's `default` value (e.g., `null`/`0`) if none match. `Single()` returns the one-and-only matching element but throws if zero **or more than one** elements match — it asserts uniqueness, unlike `First()`.

**Q16. Why is `async void` discouraged, and when is it acceptable?**
> Because exceptions thrown inside an `async void` method cannot be caught by the caller's `try/catch` (they propagate directly to the `SynchronizationContext` and typically crash the app), and `async void` methods cannot be awaited or composed with `Task.WhenAll`. It is acceptable only for UI event handlers, whose delegate signature is fixed by the framework (e.g., `button.Click += async (s, e) => ...`).

**Q17. Describe a classic async/await deadlock and how to prevent it.**
> Calling `.Result`/`.Wait()` synchronously on an async method from a thread with a captured `SynchronizationContext` (e.g., UI thread) blocks that thread; when the awaited task's continuation tries to resume on that same (blocked) context, it can never run — deadlock. Prevention: use `await` all the way up the call stack ("async all the way") instead of blocking, and/or use `ConfigureAwait(false)` in library code so continuations don't require the original context.

**Q18. What's the difference between `Task.WhenAll` and `Task.WhenAny`?**
> `Task.WhenAll` returns a task that completes once **every** supplied task completes (running them concurrently), aggregating all results/exceptions. `Task.WhenAny` returns a task that completes as soon as **any one** of the supplied tasks finishes first — commonly used for timeout/race patterns.

**Q19. Give an example distinguishing `Func<T,bool>` used with `Where` versus `Predicate<T>` used with `List<T>.Find`.**
> `employees.Where(e => e.Salary > 60000)` uses `Func<Employee,bool>` (LINQ's `Where` signature). `employees.Find(e => e.Salary > 60000)` (on a concrete `List<T>`) uses `Predicate<Employee>`. Both lambdas look identical in code, but the compiler infers different delegate types based on the target method's parameter type.

**Q20. What exactly does `ConfigureAwait(false)` do, and does it fix every deadlock?**
> It tells the awaiter not to resume execution on the originally captured `SynchronizationContext`/`TaskScheduler`, instead resuming on any available thread-pool thread. It reduces/avoids *that specific* context-based deadlock cause, but it does **not** fix deadlocks caused directly by blocking calls (`.Result`/`.Wait()`) themselves — the real fix for those is to avoid blocking and `await` instead.

---

*End of Module 2 notes — Advanced C# Programming.*
