# Module 1: Basic C# Programming — Complete Study Notes

> Infosys DSE Foundation — Formative Assessment prep. Covers Day 1–Day 4 syllabus in full depth.
> Read top to bottom once, then use the **Likely FA/Exam questions** blocks at the end of each topic for quick recall.
> **Environment for this course:** .NET 10 (LTS, released Nov 2025, supported until Nov 2028), C# 14, Visual Studio 2026 — the current versions at time of writing. Code examples use the classic explicit `class Program { static void Main() }` style for teaching clarity even though modern project templates default to top-level statements.

---

## Table of Contents

**Day 1**
1. [Why .NET Core?](#why-dotnet-core)
2. [What is .NET Core?](#what-is-dotnet-core)
3. [Development and Deployment](#development-and-deployment)
4. [.NET Framework vs .NET Core](#dotnet-framework-vs-dotnet-core)
5. [Migrations and Security Features](#migrations-and-security-features)
6. [Introduction to Visual Studio, Disabling Nullable Context](#intro-visual-studio-nullable)
7. [Data Types and Variables](#data-types-and-variables)
8. [Basics of Control Structures](#control-structures)
9. [Arrays](#arrays)
10. [OOP Concepts — Class, Object, Constructors](#oop-class-object-constructors)
11. [Value Types — struct, enum; Type Conversion — Boxing & Unboxing](#value-types-struct-enum-boxing-unboxing)
12. [Access Specifiers — public and private](#access-specifiers-public-private)
13. [Introduction to Debugging](#intro-debugging)

**Day 2**
14. [Encapsulation — Properties, Auto-Implemented Properties, Indexers](#encapsulation-properties-indexers)
15. [Static — Variables, Methods, Constructors](#static-members)
16. [Parameter Types — ref, out, params, named, optional](#parameter-types)
17. [Static Polymorphism — Overloading & Constructor Chaining I](#static-polymorphism-overloading-chaining)
18. [Introduction to Unit Testing — MSTest and xUnit](#unit-testing-mstest-xunit)

**Day 3**
19. [Relationships Between Classes — Association, Aggregation, Composition, Inheritance](#class-relationships)
20. [Constructor Chaining II](#constructor-chaining-2)
21. [Protected Access Specifier](#protected-access-specifier)
22. [Introduction to Static Code Analysis — Default Tool and SonarQube](#static-code-analysis)

**Day 4**
23. [Dynamic Polymorphism — Method Overriding](#dynamic-polymorphism-overriding)
24. [Dynamic Method Dispatch and Type Casting of References](#dynamic-dispatch-type-casting)
25. [Abstract Classes and Methods](#abstract-classes-methods)
26. [Interfaces](#interfaces)
27. [SOLID Principles (Brief Introduction)](#solid-principles-intro)

---

# DAY 1

<a id="why-dotnet-core"></a>
## 1. Why .NET Core?

### Definition / Background
Before .NET Core, Microsoft's only general-purpose managed runtime was the **.NET Framework**, which is Windows-only, ships as part of the OS, and is tightly coupled to a single machine-wide installation. As software moved toward **cloud, containers, microservices, and cross-platform deployment (Linux/macOS servers, Docker)**, the .NET Framework's limitations became a real blocker.

### What problem does it solve?
| Problem with .NET Framework | How .NET Core solves it |
|---|---|
| Windows-only | Cross-platform: Windows, Linux, macOS |
| One shared, machine-wide install → version conflicts ("DLL Hell") | App-local, side-by-side deployment; multiple versions run side by side |
| Monolithic, large runtime | Modular — pull in only the NuGet packages/components you need |
| Closed-source (originally) | Fully open-source (GitHub), community-driven |
| Slow release cycle | Rapid release cadence (roughly annual major versions, LTS every other year) |
| Poor fit for microservices/containers | Lightweight, fast startup, small footprint — ideal for Docker/Kubernetes |
| IIS-only hosting on Windows | Self-hosted Kestrel web server, can run behind any reverse proxy on any OS |

### Why it exists — one-line answer
> .NET Core exists to give .NET a **cross-platform, open-source, modular, high-performance, cloud/container-ready** runtime, something the Windows-only .NET Framework could never be.

### Likely FA/Exam questions
- **Q: Name three reasons Microsoft created .NET Core instead of continuing only with .NET Framework.**
  A: (1) Need for cross-platform support (Linux/macOS), (2) need for lightweight/modular deployment suited to microservices and containers, (3) need for an open-source, community-driven, faster-releasing platform.
- **Q: Is .NET Core a replacement for .NET Framework?**
  A: Yes — since .NET 5, Microsoft unified the two lines under the name **.NET** (.NET Core's successor), and .NET Framework is in maintenance mode (only receiving security/bug fixes, no new features).

---

<a id="what-is-dotnet-core"></a>
## 2. What is .NET Core?

### Definition
**.NET Core** (now simply **.NET**, from .NET 5 onward) is a **free, open-source, cross-platform, managed runtime and framework** developed by Microsoft for building many kinds of applications — web (ASP.NET Core), desktop (WPF/WinForms — Windows only), mobile (.NET MAUI), cloud, IoT, games (via Unity/MonoGame), and console applications.

### Key Components
- **CoreCLR** — the cross-platform runtime (equivalent of .NET Framework's CLR) that does JIT compilation, garbage collection, exception handling, type safety.
- **CoreFX / Base Class Library (BCL)** — the standard library of classes (collections, I/O, LINQ, networking, etc.), now largely merged into the `System.*` namespaces shipped with the runtime.
- **SDK + CLI (`dotnet` command)** — `dotnet new`, `dotnet build`, `dotnet run`, `dotnet test`, `dotnet publish` — a complete command-line toolchain, OS-independent.
- **Roslyn** — the open-source C#/VB.NET compiler platform used to compile the code and also power IDE features (IntelliSense, refactoring).

### Version Timeline (high level — good to recognize names)
- .NET Core 1.0 → 2.0 → 2.1 (LTS) → 3.0 → 3.1 (LTS)
- **.NET 5** (2020) — dropped "Core" from the name, unified .NET Core + Mono/Xamarin lineage
- **.NET 6 (LTS)**, **.NET 7**, **.NET 8 (LTS)**, **.NET 9**, **.NET 10 (LTS)** — annual release in November; even-numbered versions are **LTS (3 years support)**, odd-numbered are **STS/Standard-Term Support (24 months**, extended from the earlier 18-month policy).
- **Current version at the time of this course: .NET 10 (LTS)**, released November 2025, supported until **November 2028**; it ships with **C# 14** and is the version targeted by Visual Studio 2026 project templates used in this module.

### Characteristics (exam-friendly list)
1. Cross-platform (Windows, Linux, macOS)
2. Open source (hosted on GitHub, MIT licensed)
3. Modular — via NuGet packages, not one giant framework
4. High performance — optimized JIT (RyuJIT), server GC improvements
5. Side-by-side versioning — multiple major versions can coexist on one machine
6. Supports modern workloads: microservices, containers (Docker/Kubernetes), cloud-native
7. Unified single platform (from .NET 5) for web, desktop, mobile, cloud, IoT

### Likely FA/Exam questions
- **Q: What is the latest/current version of .NET (at the time of this course)?**
  A: **.NET 10**, a Long Term Support (LTS) release, launched November 2025 and supported until November 2028; it pairs with **C# 14** and Visual Studio 2026.
- **Q: What is CoreCLR?**
  A: The cross-platform common language runtime used by .NET Core/.NET; it performs JIT compilation, memory/garbage collection, and enforces type safety, equivalent in role to the .NET Framework's CLR.
- **Q: Why was "Core" dropped from the name starting .NET 5?**
  A: To signal a single, unified platform (merging .NET Core, .NET Framework concepts, and Xamarin/Mono) instead of multiple separate .NET flavors — the next version after 4.x was named 5 (not "4") specifically to avoid confusion with .NET Framework 4.x.

---

<a id="development-and-deployment"></a>
## 3. Development and Deployment

### Development
- Write C# code in any supported editor: **Visual Studio**, **Visual Studio Code**, **JetBrains Rider**.
- Project structure is defined by a lightweight **`.csproj`** (XML) file listing target framework, package references, and build settings.
- Build/run via IDE or via CLI: `dotnet build`, `dotnet run`.
- NuGet is the package manager (`dotnet add package <name>`).

### Deployment Models
.NET Core/.NET supports two main publishing modes:

| Model | Description | Pros | Cons |
|---|---|---|---|
| **Framework-Dependent Deployment (FDD)** | App + dependencies published; relies on the shared **.NET runtime already installed** on target machine | Small output size; shared runtime gets security patches centrally | Target machine must have the matching .NET runtime installed |
| **Self-Contained Deployment (SCD)** | App is published **with its own copy of the .NET runtime** bundled | Runs on a machine with **no .NET installed at all**; version is locked/controlled by you | Much larger output size; you must redistribute runtime patches yourself |

Additional publish options:
- **Single-file publish** — bundles the app + dependencies (optionally + runtime) into one executable (`dotnet publish -p:PublishSingleFile=true`).
- **Trimming** — removes unused IL code to shrink self-contained app size (`-p:PublishTrimmed=true`).
- **ReadyToRun (R2R) / AOT (Ahead-of-Time) compilation** — pre-JITs (or fully natively compiles with Native AOT) IL to speed up startup.
- **Cross-platform publish via Runtime Identifiers (RID)**: e.g. `dotnet publish -r win-x64`, `-r linux-x64`, `-r osx-arm64`.

### Why it matters
This flexible build/deploy pipeline (CLI-first, cross-platform, container-friendly) is precisely what makes .NET Core suitable for **CI/CD pipelines and Docker images** — you can build once on any OS and publish self-contained artifacts for any target OS/architecture.

### Likely FA/Exam questions
- **Q: Differentiate Framework-Dependent and Self-Contained deployment.**
  A: FDD needs the shared .NET runtime pre-installed on the host and produces a small output; SCD bundles the runtime with the app producing a larger but fully portable output that runs even where .NET isn't installed.
- **Q: Which CLI command publishes an app as a single self-contained Windows x64 executable?**
  A: `dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true`

---

<a id="dotnet-framework-vs-dotnet-core"></a>
## 4. .NET Framework vs .NET Core

### Full Comparison Table (high FA-value — memorize this)

| Aspect | .NET Framework | .NET Core / .NET (5+) |
|---|---|---|
| Platform | Windows only | Cross-platform: Windows, Linux, macOS |
| Source | Originally closed-source (opened some libraries later) | Fully open-source on GitHub (MIT license) |
| Installation | Single machine-wide install, shared by all apps | App-local / side-by-side; multiple versions can coexist |
| Release cycle | Slow, tied to Windows/VS releases | Fast, ~yearly major release each November |
| Performance | Good, but heavier runtime | Highly optimized, faster startup, lower memory |
| Modularity | Monolithic (GAC, large BCL) | Modular via NuGet packages |
| Web hosting | IIS only (ASP.NET on System.Web) | Kestrel (self-hosted), reverse-proxied by IIS/Nginx/Apache; ASP.NET Core |
| UI frameworks | WinForms, WPF, ASP.NET Web Forms, WCF (full) | WinForms & WPF (Windows-only, .NET Core 3+), Blazor, MAUI; **no** Web Forms; WCF client only (WCF server needs CoreWCF) |
| Containers/Docker | Possible but heavyweight | First-class, lightweight support |
| Future | Maintenance mode — bug/security fixes only, **no new features**, last version 4.8/4.8.1 | Actively developed — all new Microsoft investment goes here |
| CLI tooling | Limited (MSBuild via VS mainly) | Full `dotnet` CLI (build/run/test/publish) |
| Package manager | NuGet (same) | NuGet (same) |
| Language | C#, VB.NET, F# | C#, VB.NET (limited), F# |
| Side-by-side versions | No — one framework version per machine typically | Yes |

### .NET Standard — the bridge
**.NET Standard** is a *specification* (a set of APIs), not a runtime/product, that both .NET Framework and .NET Core/Xamarin could implement, letting you write one class library targeted at `netstandard2.0` and consume it from either. From .NET 5 onward, Microsoft recommends targeting **.NET (5+)** directly for new code, using .NET Standard only when you must share code with old .NET Framework consumers.

### Likely FA/Exam questions
- **Q: Is .NET Framework dead?**
  A: No, but it is in maintenance mode — Microsoft only ships security/reliability fixes; all new feature investment happens in modern .NET (.NET Core's successor).
- **Q: Can a WPF desktop app run on Linux using .NET Core?**
  A: No — WPF and WinForms remain **Windows-only** even on modern .NET, because they depend on Windows-specific UI APIs.
- **Q: What replaced ASP.NET Web Forms in .NET Core?**
  A: Nothing directly — Web Forms is not available on .NET Core/.NET at all; the recommended replacements are ASP.NET Core MVC, Razor Pages, or Blazor.

---

<a id="migrations-and-security-features"></a>
## 5. Migrations and Security Features

### Migrating from .NET Framework to .NET Core/.NET
Typical steps (conceptual, exam-level understanding, not hands-on):
1. **Assess** dependencies — check NuGet packages & APIs for .NET Core compatibility (tool: **.NET Upgrade Assistant**, **API Portability Analyzer / try-convert**).
2. **Retarget** the project file to an SDK-style `.csproj` (modern, concise XML format).
3. **Replace unsupported APIs** — e.g., `System.Web` (IIS-specific) must be replaced with ASP.NET Core equivalents; WCF server → CoreWCF or gRPC.
4. **Update configuration** — `web.config`/`app.config` → `appsettings.json` + the `IConfiguration` system.
5. **Test thoroughly** — behavior differences in GC, reflection, serialization defaults, culture handling, etc.
6. **Multi-target temporarily** if needed: a project can target both `net48` and `net8.0` during transition using `<TargetFrameworks>`.

### Why migrate?
- Performance gains, cross-platform reach, access to new language/runtime features, long-term support, container/cloud readiness, and because .NET Framework will not get new capabilities.

### Security Features in .NET Core/.NET
| Feature | Purpose |
|---|---|
| **Code Access Security (CAS) removed** | .NET Framework's old CAS sandboxing model is dropped in .NET Core; rely on OS-level sandboxing (containers) instead |
| **Built-in cryptography APIs** (`System.Security.Cryptography`) | Hashing (SHA256), symmetric/asymmetric encryption (AES, RSA), works across all OSes using native OS crypto libraries |
| **Data Protection APIs (ASP.NET Core)** | Automatic key management for protecting cookies, tokens, etc. |
| **HTTPS by default / HSTS middleware** | ASP.NET Core templates enforce TLS out of the box |
| **Secrets Manager (`dotnet user-secrets`)** | Keeps developer secrets out of source control during local dev |
| **Regular security patching via Microsoft Update/NuGet** | Runtime patches shipped frequently, independent of OS patch cycle |
| **Native AOT / trimming** | Reduces attack surface by shipping only used code |
| **Nullable Reference Types** | Not a runtime security feature per se, but reduces a whole class of `NullReferenceException` bugs at compile time (see next topic) |
| **Role-based + policy-based Authorization** (ASP.NET Core Identity) | Modern, extensible authentication/authorization pipeline |

### Likely FA/Exam questions
- **Q: Name one tool Microsoft provides to assist migration from .NET Framework to .NET.**
  A: .NET Upgrade Assistant (a global CLI tool that analyzes and semi-automates project retargeting).
- **Q: What replaced the old Code Access Security (CAS) sandboxing model in .NET Core?**
  A: CAS was removed; isolation/security boundaries are now achieved via OS-level mechanisms such as containers and OS user permissions.

---

<a id="intro-visual-studio-nullable"></a>
## 6. Introduction to Visual Studio; Disabling Nullable Context

### Visual Studio Basics
**Visual Studio (VS)** is Microsoft's full-featured IDE for .NET development providing:
- **Solution Explorer** — view/manage projects & files
- **Editor** with IntelliSense (powered by Roslyn)
- **Debugger** — breakpoints, watch windows, call stack (see Topic 13)
- **NuGet Package Manager** — add/remove/update libraries
- **Project templates** — Console App, Class Library, ASP.NET Core Web App, xUnit/MSTest Test Project, etc.
- **Build/Run** via `F5` (Debug) / `Ctrl+F5` (Run without debugging)

A typical **Solution (`.sln`)** contains one or more **Projects (`.csproj`)**; each project compiles to an assembly (`.dll` or `.exe`).

> **Note (current tooling — VS 2026 / .NET 10 SDK):** New Console App templates now generate a minimal `Program.cs` using **top-level statements** (no explicit `class Program` / `static void Main` wrapper needed for simple programs), and the generated `.csproj` enables `<ImplicitUsings>enable</ImplicitUsings>` (common namespaces like `System` are auto-imported, no `using System;` needed) and `<Nullable>enable</Nullable>` by default. This course still teaches the explicit `class Program { static void Main() { ... } }` form and explicit `using` directives throughout, since seeing the full structure first builds a stronger foundation — but recognize these modern defaults if you see them in a freshly created project or exam sandbox.

### Nullable Reference Types (NRT) & "Disabling Nullable Context"
Since **C# 8.0**, the compiler supports **Nullable Reference Types** — a compile-time (not runtime) feature where reference types (`string`, custom classes, etc.) are treated as **non-nullable by default**; you must opt in to nullability with `?` (e.g., `string? name;`). The compiler then emits **warnings** (not errors) when it detects possible null-dereference issues.

```csharp
#nullable enable
string name = null;      // CS8600 warning: Converting null literal to non-nullable type
string? nickname = null; // OK — explicitly nullable
Console.WriteLine(name.Length);     // CS8602 warning: possible null reference
```

Modern project templates (.NET 6 and later, including current .NET 10 templates) enable this by default via the `.csproj` setting:
```xml
<Nullable>enable</Nullable>
```

**"Disabling nullable context"** (common early-training step, so beginners aren't overwhelmed by nullable warnings) is done either:
- **Project-wide**, in the `.csproj`:
  ```xml
  <Nullable>disable</Nullable>
  ```
- **Per file**, using a compiler directive at the top of the `.cs` file:
  ```csharp
  #nullable disable
  ```
- **Per block**, re-enabling/disabling locally:
  ```csharp
  #nullable disable
  string s = null;   // no warning here
  #nullable restore  // restores project-level setting
  ```

### Nullable context states
| Context | Meaning |
|---|---|
| `enable` | Reference types non-nullable by default; `?` marks nullable; warnings for unsafe null usage |
| `disable` | Classic pre-C#8 behavior — all reference types can be null, no nullable warnings at all |
| `warnings` | Null-related warnings generated, but annotations (`?`) not required/respected |
| `annotations` | `?` annotations respected for API documentation, but no extra warnings generated |

### Why disable it (in a Foundation course)?
Beginners focus on core OOP/control-structure concepts; nullable-warning noise is deferred to a later/advanced module, so trainers instruct disabling it via `<Nullable>disable</Nullable>` or `#nullable disable` at the top of Program.cs.

### Likely FA/Exam questions
- **Q: Is Nullable Reference Types a compile-time or runtime feature?**
  A: Compile-time only — it produces warnings during compilation; it does **not** prevent a `NullReferenceException` at runtime by itself.
- **Q: How do you disable nullable warnings for an entire project?**
  A: Set `<Nullable>disable</Nullable>` inside the `<PropertyGroup>` of the `.csproj` file.
- **Q: What does `#nullable disable` do when placed mid-file?**
  A: Disables nullable annotation/warning context from that line onward in that file (until a `#nullable restore/enable` directive).

---

<a id="data-types-and-variables"></a>
## 7. Data Types and Variables

### Variable Declaration
```csharp
int age = 25;
string name = "Infosys";
var city = "Bengaluru"; // type inferred at compile time (still statically typed!)
```
`var` is **not** dynamic typing — the compiler infers and fixes the type at compile time; it must be initialized on the same line it's declared.

### Built-in (Primitive) Value Types

| Type | .NET Alias | Size | Range (approx.) | Default |
|---|---|---|---|---|
| `byte` | `System.Byte` | 1 byte | 0 to 255 | 0 |
| `sbyte` | `System.SByte` | 1 byte | -128 to 127 | 0 |
| `short` | `System.Int16` | 2 bytes | -32,768 to 32,767 | 0 |
| `ushort` | `System.UInt16` | 2 bytes | 0 to 65,535 | 0 |
| `int` | `System.Int32` | 4 bytes | ≈ -2.1B to 2.1B | 0 |
| `uint` | `System.UInt32` | 4 bytes | 0 to ≈4.2B | 0 |
| `long` | `System.Int64` | 8 bytes | ≈ -9.2×10¹⁸ to 9.2×10¹⁸ | 0L |
| `ulong` | `System.UInt64` | 8 bytes | 0 to ≈1.8×10¹⁹ | 0 |
| `float` | `System.Single` | 4 bytes | ~±1.5×10⁻⁴⁵ to ±3.4×10³⁸ (7 digits precision) | 0.0f |
| `double` | `System.Double` | 8 bytes | ~±5.0×10⁻³²⁴ to ±1.7×10³⁰⁸ (15-16 digits) | 0.0d |
| `decimal` | `System.Decimal` | 16 bytes | ±1.0×10⁻²⁸ to ±7.9×10²⁸ (28-29 digits) | 0.0m |
| `bool` | `System.Boolean` | 1 byte | `true` / `false` | `false` |
| `char` | `System.Char` | 2 bytes | single UTF-16 code unit | `'\0'` |
| `string` | `System.String` | reference type | sequence of chars (immutable) | `null` |

**Important:** `decimal` requires the literal suffix `m`/`M` (e.g., `19.99m`) and is preferred for **money/financial calculations** because it avoids binary floating-point rounding errors that `float`/`double` have.

```csharp
float f = 3.14f;
double d = 3.14;
decimal money = 19.99m;
```

### Value Types vs Reference Types (foundational!)

| | Value Type | Reference Type |
|---|---|---|
| Stores | the actual data | a reference (pointer) to data on the heap |
| Memory | Stack (usually) | Heap (object data); reference itself may live on stack |
| Examples | `int`, `double`, `bool`, `struct`, `enum` | `class`, `string`, `array`, `interface`, `delegate` |
| Assignment behavior | copies the value | copies the reference (both variables point to same object) |
| Default value | zero/false equivalent | `null` |
| Passed to methods (by default) | by value (copy) | reference copy (but see `ref`/`out` topic) |

```csharp
int a = 10;
int b = a;      // b gets a COPY of 10
b = 20;
Console.WriteLine(a); // 10 — unaffected

class Box { public int Value; }
Box box1 = new Box { Value = 10 };
Box box2 = box1;     // box2 references SAME object
box2.Value = 20;
Console.WriteLine(box1.Value); // 20 — both point to same object!
```

### Type Inference with `var`
```csharp
var x = 10;       // inferred as int
var y = "hello";  // inferred as string
// var z;         // ERROR: must be initialized at declaration
```

### Constants and Read-only
```csharp
const double Pi = 3.14159;     // value fixed at COMPILE time
readonly int MaxSize;           // can be assigned only in declaration or constructor, fixed at RUNTIME
```

### Common Gotchas
- Integer division truncates: `int r = 7 / 2;` → `r == 3` (not 3.5). Use `7 / 2.0` for a floating result.
- `float`/`double` comparisons for equality are unreliable due to rounding — avoid `==` on floating point, use a tolerance/epsilon.
- Implicit narrowing conversions are **not allowed** (e.g., `int i = someLong;` fails) — only widening conversions are implicit (`int` → `long` is fine).
- `char` arithmetic yields `int`: `char c = 'a'; int x = c + 1;` is valid, but `char c2 = c + 1;` needs an explicit cast.

### Likely FA/Exam questions
- **Q: What is the output of `Console.WriteLine(7 / 2);` vs `Console.WriteLine(7 / 2.0);`?**
  A: `3` and `3.5` respectively — integer division truncates towards zero.
- **Q: Why should `decimal`, not `double`, be used for currency values?**
  A: `decimal` uses base-10 representation giving exact precision for monetary values, while `double`/`float` use base-2 floating point which introduces rounding errors.
- **Q: What's the difference between assigning two `int` variables and assigning two reference-type (class) variables?**
  A: Assigning value types copies the data (independent copies); assigning reference types copies the reference, so both variables point to the same underlying object.

---

<a id="control-structures"></a>
## 8. Basics of Control Structures

### Conditional Statements
```csharp
// if / else if / else
int score = 85;
if (score >= 90) Console.WriteLine("A");
else if (score >= 75) Console.WriteLine("B");
else Console.WriteLine("C");

// switch statement
switch (score / 10)
{
    case 10:
    case 9:
        Console.WriteLine("A");
        break;
    case 8:
    case 7:
        Console.WriteLine("B");
        break;
    default:
        Console.WriteLine("C");
        break;
}

// switch expression (C# 8+, concise)
string grade = (score / 10) switch
{
    10 or 9 => "A",
    8 or 7  => "B",
    _       => "C"
};
```
**Gotcha:** C# `switch` **does not fall through** implicitly like C/Java — each non-empty `case` must end with `break`, `return`, `goto case`, or `throw`. Multiple case labels can stack with no code between them (as shown above) without a compile error.

### Loops
```csharp
for (int i = 0; i < 5; i++) { Console.Write(i); }     // 01234

int n = 0;
while (n < 3) { Console.Write(n); n++; }               // 012

int m = 0;
do { Console.Write(m); m++; } while (m < 3);           // 012 (executes body at least once)

foreach (int item in new[] { 1, 2, 3 }) { Console.Write(item); }  // 123
```

### Jump statements
- `break` — exits the nearest enclosing loop or switch.
- `continue` — skips to the next iteration.
- `goto` — unconditional jump to a label (rarely used, but valid, including `goto case` inside switch).
- `return` — exits the current method, optionally with a value.

### Likely FA/Exam questions
- **Q: What's the key difference between `while` and `do...while`?**
  A: `while` checks the condition before executing the loop body (may run 0 times); `do...while` checks after, so the body always executes at least once.
- **Q: Does C#'s `switch` statement fall through cases by default?**
  A: No — unlike C/C++/Java, each case must explicitly `break` (or return/throw/goto case); C# does not allow implicit fallthrough into a case with its own statements.
- **Q: What does `for (int i = 0; i < 5; i++)` print?**
  A: `0 1 2 3 4` — loop runs while `i < 5`, incrementing after each iteration.

---

<a id="arrays"></a>
## 9. Array

### Definition
An **array** is a fixed-size, zero-indexed collection of elements of the same type, stored contiguously, and is a **reference type** in C# (even for arrays of value types).

```csharp
int[] numbers = new int[5];               // all elements default to 0
int[] scores = { 90, 85, 77, 60, 45 };     // array initializer
int[] marks = new int[] { 1, 2, 3 };

Console.WriteLine(numbers.Length);  // 5  — Length is a property, not a method
scores[0] = 100;                    // indexing, 0-based

// Multidimensional (rectangular) array
int[,] grid = new int[2, 3];
grid[0, 1] = 5;

// Jagged array (array of arrays — each row can have a different length)
int[][] jagged = new int[2][];
jagged[0] = new int[] { 1, 2 };
jagged[1] = new int[] { 1, 2, 3, 4 };

// Iterating
foreach (int s in scores) Console.WriteLine(s);
for (int i = 0; i < scores.Length; i++) Console.WriteLine(scores[i]);
```

### Key facts
- Array size is **fixed** once created — cannot `Resize` in place (helper `Array.Resize(ref arr, newSize)` actually creates a new array under the hood and copies elements).
- Default element values: `0` for numeric types, `false` for `bool`, `null` for reference types.
- Arrays implement `IEnumerable`, `ICollection`, `IList` (non-generic) — usable in `foreach`, LINQ, etc.
- Out-of-range access throws `IndexOutOfRangeException` at runtime (not compile time).
- `Array.Sort()`, `Array.Reverse()`, `Array.IndexOf()`, `Array.Copy()` are common static helpers.

### Rectangular vs Jagged Arrays
| | Rectangular `int[,]` | Jagged `int[][]` |
|---|---|---|
| Shape | Fixed rows × columns | Each "row" is its own independently-sized array |
| Memory | Single contiguous block | Array of references to separate arrays |
| Syntax | `new int[2,3]` | `new int[2][]` then assign each row |
| Performance | Slightly faster for true grids | More flexible for ragged data |

### Likely FA/Exam questions
- **Q: Is an array a value type or reference type in C#?**
  A: Reference type — array variables hold a reference to heap-allocated memory, even when the element type is a value type like `int`.
- **Q: What exception is thrown when accessing `arr[10]` on a 5-element array?**
  A: `System.IndexOutOfRangeException`.
- **Q: What is the difference between a jagged array and a 2D (rectangular) array?**
  A: A rectangular array (`int[,]`) has a fixed uniform number of columns per row stored in one block; a jagged array (`int[][]`) is an array of arrays where each inner array can have a different length.

---

<a id="oop-class-object-constructors"></a>
## 10. OOP Concepts — Class, Object and Constructors

### The Four Pillars of OOP (context-setter)
1. **Encapsulation** — bundling data + behavior, hiding internal state (Day 2 topic)
2. **Abstraction** — exposing only essential details (abstract classes/interfaces — Day 4)
3. **Inheritance** — reusing/extending behavior from a base class (Day 3)
4. **Polymorphism** — same interface, different implementations (Day 2 & Day 4)

### Class and Object
A **class** is a user-defined **blueprint/template** describing data (fields/properties) and behavior (methods) that instances will have. An **object** is a concrete **instance** of a class, created at runtime and allocated on the heap.

```csharp
class Student                      // class = blueprint
{
    public string Name;             // field
    public int Age;

    public void Display()           // method
    {
        Console.WriteLine($"{Name}, {Age} years old");
    }
}

class Program
{
    static void Main()
    {
        Student s1 = new Student();  // object = instance
        s1.Name = "Asha";
        s1.Age = 21;
        s1.Display();                // Asha, 21 years old

        Student s2 = new Student { Name = "Ravi", Age = 23 }; // object initializer syntax
        s2.Display();
    }
}
```

### Constructors
A **constructor** is a special method, same name as the class, **no return type**, automatically invoked when an object is created with `new`, used to initialize the object's state.

```csharp
class Student
{
    public string Name;
    public int Age;

    public Student()                      // default (parameterless) constructor
    {
        Name = "Unknown";
        Age = 0;
    }

    public Student(string name, int age)  // parameterized constructor
    {
        Name = name;
        Age = age;
    }
}

Student s1 = new Student();              // uses default constructor
Student s2 = new Student("Priya", 22);   // uses parameterized constructor
```

**Key rules:**
- If you **don't** define *any* constructor, C# auto-generates a **public parameterless default constructor**.
- The moment you define **any** constructor (even parameterized only), the **compiler no longer auto-generates** the default one — you must write it explicitly if you still need `new Student()`.
- Constructors can be overloaded (Day 2 topic) and chained using `this(...)` (see Constructor Chaining).
- A class can have a **static constructor** (see Static Members topic) that runs once, before the first use of the type.

### Object lifetime (brief)
Objects live on the **managed heap**; the **Garbage Collector (GC)** automatically reclaims memory for objects no longer reachable — there's no manual `delete`/`free` in C#, unlike C++.

### Likely FA/Exam questions
- **Q: What happens if you define a parameterized constructor but no parameterless one, then call `new MyClass()`?**
  A: Compile-time error — once any constructor is explicitly defined, the compiler-provided default parameterless constructor is no longer generated.
- **Q: Differentiate a class from an object.**
  A: A class is a compile-time blueprint/type definition; an object is a runtime instance of that class allocated in memory, with its own state.
- **Q: Can a constructor have a return type?**
  A: No — constructors never specify a return type, not even `void`; specifying one turns it into a regular (non-constructor) method with the same name as the class.

---

<a id="value-types-struct-enum-boxing-unboxing"></a>
## 11. Value Types — struct, enum; Type Conversions — Boxing and Unboxing

### `struct`
A `struct` is a **value type** used to model small, lightweight data aggregates (e.g., a point, a date range) without the overhead of heap allocation / reference semantics of classes.

```csharp
struct Point
{
    public int X;
    public int Y;

    public Point(int x, int y) { X = x; Y = y; }

    public override string ToString() => $"({X}, {Y})";
}

Point p1 = new Point(1, 2);
Point p2 = p1;     // COPIES the struct (value semantics)
p2.X = 99;
Console.WriteLine(p1);  // (1, 2) — p1 unaffected
Console.WriteLine(p2);  // (99, 2)
```

### struct vs class — comparison table (high FA-value)
| | `struct` | `class` |
|---|---|---|
| Category | Value type | Reference type |
| Memory | Typically stack (or inline in containing object) | Heap |
| Assignment | Copies entire value | Copies reference |
| Default (parameterless) constructor | Implicit, cannot be overridden pre-C#10 (auto zero-inits all fields); C# 10+ allows explicit parameterless ctor | Can define any constructors, default auto-generated only if none defined |
| Inheritance | Cannot inherit from another struct/class (implicitly sealed); can implement interfaces | Supports single inheritance from another class + multiple interfaces |
| Nullability | Not nullable by default (use `Nullable<T>` / `T?`) | Nullable by default |
| `null` assignment | Not allowed directly | Allowed |
| Use case | Small, immutable, short-lived data (Point, Color, DateTime, decimal) | Entities with identity, behavior, larger state, needing inheritance |
| Performance | Fast for small data (no GC pressure), costly if large & copied often | Better for large/complex objects (single allocation, passed by reference) |

### `enum`
An `enum` (enumeration) is a **value type** that defines a named set of integral constants, improving readability over "magic numbers".

```csharp
enum Day { Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday }
// Underlying values default to int, starting at 0: Sunday=0, Monday=1, ... Saturday=6

enum StatusCode : byte     // explicit underlying type
{
    Success = 1,
    NotFound = 404 % 256,  // must fit in byte (0-255)
    Error = 255
}

Day today = Day.Wednesday;
Console.WriteLine(today);         // Wednesday
Console.WriteLine((int)today);    // 3
Console.WriteLine(Day.Monday + 1); // Tuesday (enum arithmetic)

// Parsing from string
Day parsed = (Day)Enum.Parse(typeof(Day), "Friday"); // Friday
bool ok = Enum.TryParse("Sunday", out Day result);
```
Default underlying type of an `enum` is `int`; it can be explicitly changed to `byte`, `short`, `long`, etc. (not `float`/`double`/`decimal`).

### Type Conversions
| Kind | Description | Example |
|---|---|---|
| **Implicit conversion** | Safe, no data loss, compiler does it automatically (widening) | `int i = 5; long l = i;` |
| **Explicit conversion (cast)** | Possible data loss, must be requested with `(type)` | `double d = 9.7; int i = (int)d; // 9 (truncated, not rounded)` |
| **`Convert.ToXxx()`** | Helper class methods, handles `null`→default, rounds instead of truncating for some conversions | `int i = Convert.ToInt32("123");` |
| **`Parse` / `TryParse`** | String → numeric/other type; `TryParse` avoids exceptions | `int.TryParse("42", out int n);` |

### Boxing and Unboxing (frequently tested!)
**Boxing** = converting a **value type to `object`** (or to an interface type it implements), which **allocates on the heap** and copies the value into that heap object.
**Unboxing** = extracting the value type back out of the object — an **explicit cast**, which also checks the runtime type matches.

```csharp
int num = 123;
object boxed = num;          // BOXING — implicit; heap allocation happens here
int unboxed = (int)boxed;    // UNBOXING — explicit cast required

// Unboxing to the WRONG type throws InvalidCastException at runtime:
object o = 123;         // boxed int
// double d = (double)o;  // ❌ throws InvalidCastException — must unbox to the EXACT original type first
double d = (double)(int)o;  // ✅ unbox to int first, THEN convert
```

**Why it matters / performance gotcha:** Boxing/unboxing has a **performance cost** (heap allocation + copy, extra GC pressure) and is a classic exam trap when using non-generic collections (`ArrayList`) which store everything as `object` — every value type added gets boxed. **Generic collections (`List<T>`)** avoid this entirely since they are type-safe and don't need to box value types.

```csharp
ArrayList list = new ArrayList();
list.Add(10);            // boxing: int -> object
int x = (int)list[0];    // unboxing

List<int> typedList = new List<int>();
typedList.Add(10);       // NO boxing — List<int> stores ints directly
```

### Likely FA/Exam questions
- **Q: Define boxing and unboxing with an example.**
  A: Boxing converts a value type to `object` (heap allocation), e.g. `object o = 5;`. Unboxing converts it back via explicit cast, e.g. `int i = (int)o;`. Unboxing to a type other than the original boxed type throws `InvalidCastException`.
- **Q: Why is excessive boxing/unboxing considered a performance problem?**
  A: Each boxing operation allocates new memory on the heap and copies data, increasing GC pressure; this is avoided by using generic collections (`List<T>`) instead of non-generic ones (`ArrayList`).
- **Q: What is the default underlying type of a C# enum, and can you change it?**
  A: `int` by default; you can change it to any integral type (`byte`, `sbyte`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`) using `enum Name : byte { ... }`.
- **Q: Why can't a struct participate in inheritance like a class?**
  A: Structs are implicitly sealed value types designed for lightweight data; allowing inheritance would conflict with value-type copy semantics and layout, so a struct can only implement interfaces, not inherit from a class or another struct.

---

<a id="access-specifiers-public-private"></a>
## 12. Access Specifiers — public and private

### Definition
**Access specifiers (access modifiers)** control the **visibility/accessibility** of a type or its members from other code.

| Modifier | Accessible from |
|---|---|
| `public` | Anywhere — same assembly or any other assembly referencing it |
| `private` | Only within the **same class** (or struct) where it's declared — the default for class members if omitted |
| `protected` | Same class **and derived classes** (see Day 3) |
| `internal` | Anywhere **within the same assembly** only |
| `protected internal` | Same assembly OR derived classes in other assemblies |
| `private protected` | Same assembly AND derived class only (intersection, C# 7.2+) |

```csharp
class BankAccount
{
    private decimal balance;        // hidden — only accessible inside BankAccount

    public string Owner;            // accessible from anywhere

    public void Deposit(decimal amount)
    {
        if (amount > 0) balance += amount;   // internal logic hides/protects 'balance'
    }

    public decimal GetBalance() => balance;
}

BankAccount acc = new BankAccount();
acc.Owner = "Meera";          // OK — public
// acc.balance = 1000;        // ❌ compile error — private, inaccessible outside class
acc.Deposit(500);
Console.WriteLine(acc.GetBalance()); // 500
```

### Default accessibility (gotcha, frequently tested)
- **Class members** (fields, methods, properties) default to `private` if no modifier is specified.
- **Top-level `class`/`struct`/`interface` types** default to `internal` if no modifier is specified.

### Why access specifiers exist
They enforce **encapsulation** — hiding implementation details and exposing only a controlled, intentional public API, preventing external code from putting an object into an invalid state directly.

### Likely FA/Exam questions
- **Q: What is the default access modifier for a class member with no explicit modifier?**
  A: `private`.
- **Q: What is the default access modifier for a top-level class declaration?**
  A: `internal`.
- **Q: Why declare fields `private` and expose them via `public` methods/properties?**
  A: To enforce encapsulation — controlling and validating how external code reads/modifies internal state, rather than allowing direct, unchecked field access.

---

<a id="intro-debugging"></a>
## 13. Introduction to Debugging

### What is debugging?
Debugging is the process of **finding and fixing defects (bugs)** in code by observing program execution step by step, inspecting variable state, and identifying where actual behavior diverges from expected behavior.

### Core Visual Studio Debugging Tools
| Tool/Feature | Purpose |
|---|---|
| **Breakpoint** (`F9` or click left margin) | Pauses execution at a specific line |
| **Conditional breakpoint** | Pauses only when a condition is true (e.g., `i == 5`) |
| **Step Into (`F11`)** | Executes current line; if it's a method call, steps inside that method |
| **Step Over (`F10`)** | Executes current line as one step; does NOT drill into called methods |
| **Step Out (`Shift+F11`)** | Runs until the current method returns to its caller |
| **Watch window** | Lets you type expressions/variables to continuously monitor their values |
| **Locals window** | Automatically shows all variables in current scope |
| **Call Stack window** | Shows the chain of method calls that led to the current point |
| **Immediate window** | Execute/evaluate expressions live during a paused debug session |
| **Exception settings** | Configure debugger to break when exceptions are thrown (even if caught) |

### Typical Debugging Workflow
1. Reproduce the bug reliably.
2. Set a breakpoint near the suspected faulty code.
3. Run in Debug mode (`F5`).
4. Use Step Into/Over to walk through logic; inspect variables in Locals/Watch.
5. Identify the line where actual value diverges from expected.
6. Fix the code, remove/disable breakpoints, re-run to confirm the fix.

### Why it matters
Debugging is faster and more precise than "guess and `Console.WriteLine` everywhere" — it lets you observe real runtime state without modifying code, and is an essential professional skill tested implicitly via code-tracing questions in the FA.

### Likely FA/Exam questions
- **Q: What's the difference between Step Into and Step Over?**
  A: Step Into (F11) enters the body of a called method to debug line-by-line inside it; Step Over (F10) executes the called method in one step without descending into it, then pauses at the next line in the current method.
- **Q: What is a conditional breakpoint used for?**
  A: To pause execution only when a specified boolean condition evaluates to true, useful for bugs that occur only on certain iterations/values (e.g., inside a loop only when `i == 100`).

---

# DAY 2

<a id="encapsulation-properties-indexers"></a>
## 14. Encapsulation — Properties, Auto-Implemented Properties, Indexers

### Encapsulation (recap & formal definition)
**Encapsulation** is the OOP principle of **bundling data (fields) and the methods that operate on it** within a class, while **restricting direct external access** to the internal state — exposing a controlled interface instead.

### Properties
A **property** is a class member that provides a flexible mechanism to **read, write, or compute** the value of a private field, using `get`/`set` accessors, while looking like a public field to the caller.

```csharp
class Employee
{
    private string name;           // backing field

    public string Name             // property
    {
        get { return name; }
        set
        {
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("Name cannot be empty");
            name = value;
        }
    }
}

Employee e = new Employee();
e.Name = "Kiran";          // calls the 'set' accessor (value validated)
Console.WriteLine(e.Name); // calls the 'get' accessor -> "Kiran"
```
The implicit parameter inside `set` is always named **`value`** and has the property's type.

### Auto-Implemented Properties
When no extra logic is needed in `get`/`set`, the compiler can auto-generate a hidden private backing field:

```csharp
class Employee
{
    public string Name { get; set; }             // fully auto-implemented
    public int Id { get; }                       // get-only (read-only after construction)
    public DateTime JoinedOn { get; init; }       // init-only (C# 9+): settable only during object initialization
    public string Department { get; set; } = "General"; // with default value
}

var e1 = new Employee { Name = "Asha", Department = "IT" };
```

> **C# 14 note (optional enhancement):** C# 14 introduces the contextual `field` keyword, which lets you add validation/logic to just one accessor while still letting the compiler synthesize the hidden backing field (no need to declare it yourself):
> ```csharp
> public string Name
> {
>     get;
>     set => field = string.IsNullOrWhiteSpace(value)
>         ? throw new ArgumentException("Name cannot be empty")
>         : value;
> }
> ```
> This gives you the brevity of an auto-implemented property plus custom logic, without hand-declaring a `private string name;` backing field as in the full property example above. For this course, keep using plain auto-implemented properties (`{ get; set; }`) for the core teaching — `field` is good to recognize as a modern C# 14/.NET 10 convenience, not a required pattern here.

### Access modifiers on accessors
```csharp
class Account
{
    public decimal Balance { get; private set; }  // readable publicly, settable only inside the class
    public void Deposit(decimal amount) => Balance += amount;
}
```

### Indexers
An **indexer** lets instances of a class/struct be **indexed like an array**, using `this[...]` syntax — useful for custom collection-like types.

```csharp
class WeekSchedule
{
    private string[] days = new string[7];

    public string this[int index]        // indexer declaration
    {
        get { return days[index]; }
        set { days[index] = value; }
    }

    // Indexers can be overloaded, e.g., string-keyed:
    public string this[string dayName]
    {
        get => days[Array.IndexOf(new[]{"Sun","Mon","Tue","Wed","Thu","Fri","Sat"}, dayName)];
    }
}

var schedule = new WeekSchedule();
schedule[0] = "Meeting";     // uses the int indexer's set
Console.WriteLine(schedule[0]);  // "Meeting"
```

### Properties vs Fields — why properties exist
| | Public Field | Property |
|---|---|---|
| Validation on assignment | Not possible | Possible in `set` |
| Can be read-only/computed | No (field is always directly settable if public) | Yes (`get`-only, computed `get => ...`) |
| Binary compatibility if logic changes later | Breaking change (must recompile consumers) | None — consumers still see `obj.Name`, implementation can change freely |
| Supports interfaces | No | Yes — interfaces can declare properties |
| Used in data-binding (WPF/Blazor) | No | Yes |

### Likely FA/Exam questions
- **Q: What is the implicit name of the parameter inside a property's `set` accessor?**
  A: `value`.
- **Q: What does `public int Id { get; }` (no setter) mean?**
  A: A read-only auto-property — it can only be assigned inside the constructor (or via object initializer if also `init`), not changed afterward from outside.
- **Q: What is an indexer and what keyword enables it?**
  A: A special member using the `this[...]` syntax that lets objects be accessed using array-like bracket notation (e.g., `obj[0]`); declared using `public ReturnType this[ParameterType index] { get; set; }`.
- **Q: Why prefer properties over public fields in a well-designed class?**
  A: Properties allow validation logic, can be made read-only/computed, and preserve binary compatibility if the internal implementation changes later, while still exposing field-like syntax to callers.

---

<a id="static-members"></a>
## 15. Static — Variables, Methods and Constructors

### Definition
The `static` keyword marks a member (or an entire class) as belonging to the **type itself**, not to any individual instance — there is exactly **one copy**, shared across all instances (or usable with no instance at all).

### Static Variables (Fields)
```csharp
class Counter
{
    public static int Count = 0;   // shared across ALL instances

    public Counter() { Count++; }  // increments shared counter each time an object is created
}

new Counter(); new Counter(); new Counter();
Console.WriteLine(Counter.Count); // 3 — accessed via class name, not instance
```

### Static Methods
```csharp
class MathHelper
{
    public static int Square(int x) => x * x;  // no 'this', can't access instance members
}

int result = MathHelper.Square(5); // 25 — called via class name, no object needed
```
**Rule:** A static method **cannot** directly access instance (non-static) fields/methods, because there's no implicit `this` — it can only access other static members directly.

### Static Constructors
```csharp
class Configuration
{
    public static readonly string ConnectionString;

    static Configuration()           // static constructor — no access modifier, no parameters
    {
        ConnectionString = "Server=prod;Database=App";
        Console.WriteLine("Static constructor ran once");
    }
}
```
Key facts about static constructors:
- Runs **automatically, exactly once**, before the **first** access to any static member or the first instance creation of the class — you never call it explicitly.
- Cannot take parameters, cannot have an access modifier (`public`/`private` not allowed), cannot be overloaded.
- Used to initialize static data (e.g., loading config, setting up static lookup tables).

### Static Classes
```csharp
static class StringUtils    // entire class is static
{
    public static string Reverse(string s)
    {
        char[] arr = s.ToCharArray();
        Array.Reverse(arr);
        return new string(arr);
    }
}
// StringUtils cannot be instantiated: new StringUtils() -> compile error
```
A `static class`: cannot be instantiated (no `new`), cannot be inherited from, can only contain static members, and is implicitly `sealed` + `abstract` at the IL level.

### Why static exists
Used for **utility/helper functionality** that doesn't depend on object state (e.g., `Math.Sqrt`, `Console.WriteLine`), for **shared/global state** across all instances (counters, caches, configuration), and for the **entry point** `static void Main()`.

### Likely FA/Exam questions
- **Q: Can a static method access an instance (non-static) field directly?**
  A: No — a static method has no `this` reference and can only access other static members directly; it would need an explicit object reference to access instance members.
- **Q: When does a static constructor execute?**
  A: Automatically and only once, triggered by the CLR right before the first static member access or first instantiation of the type — it is never called explicitly and takes no parameters.
- **Q: Can a static class have instance constructors or be instantiated?**
  A: No — a static class cannot be instantiated with `new` and can only contain static members.

---

<a id="parameter-types"></a>
## 16. Parameter Types — ref, out, params, named and optional

### `ref` — pass by reference (must be initialized before call)
```csharp
void Double(ref int x) { x *= 2; }

int num = 5;
Double(ref num);
Console.WriteLine(num);  // 10 — original variable modified
```
`ref` requires the variable to be **definitely assigned before** being passed, and the method may read and/or modify it.

### `out` — output parameter (need not be initialized before call)
```csharp
bool TryDivide(int a, int b, out int result)
{
    if (b == 0) { result = 0; return false; }
    result = a / b;
    return true;
}

if (TryDivide(10, 2, out int answer))
    Console.WriteLine(answer);  // 5
```
`out` does **not** require the caller to initialize the variable first, but the **called method must assign it** before returning (in every code path).

### `ref` vs `out` comparison
| | `ref` | `out` |
|---|---|---|
| Caller must initialize before call | Yes | No |
| Method must assign before returning | Not required | Required (every path) |
| Typical use | Modify an existing value in place | Return an additional "out" result (e.g., `TryParse`) |

### `params` — variable number of arguments
```csharp
int Sum(params int[] numbers)
{
    int total = 0;
    foreach (int n in numbers) total += n;
    return total;
}

Sum(1, 2, 3);          // 6 — any number of args
Sum();                  // 0 — zero args allowed
Sum(new int[] {1,2,3}); // can also pass an actual array directly
```
Rules: only **one** `params` parameter allowed, and it **must be the last** parameter in the method signature.

### Named Arguments
```csharp
void PrintInfo(string name, int age, string city) { Console.WriteLine($"{name}, {age}, {city}"); }

PrintInfo(age: 25, name: "Dev", city: "Pune");  // order doesn't matter when named
```

### Optional Parameters (with default values)
```csharp
void Greet(string name, string greeting = "Hello")
{
    Console.WriteLine($"{greeting}, {name}!");
}

Greet("Asha");              // "Hello, Asha!" — uses default
Greet("Asha", "Hi");        // "Hi, Asha!"
```
Rule: optional parameters **must come after** all required (non-optional) parameters in the declaration, and default values must be compile-time constants.

### Full comparison table (very likely to be asked directly)
| Parameter type | Keyword | Must init before call? | Purpose |
|---|---|---|---|
| By value (default) | *(none)* | n/a | Passes a copy; changes don't affect caller's variable |
| By reference | `ref` | Yes | Modify caller's existing variable in place |
| Output | `out` | No | Return extra value(s) from a method |
| Variable args | `params` | n/a | Accept any number of arguments of same type as an array |
| Named argument | `name:` | n/a | Pass arguments by parameter name, any order |
| Optional/default | `= value` | n/a | Allow omitting an argument, falling back to default |

### Likely FA/Exam questions
- **Q: Must the caller initialize a variable before passing it as `out`? What about `ref`?**
  A: `ref` requires prior initialization by the caller; `out` does not, but the called method must assign a value to it before returning.
- **Q: How many `params` parameters can a method have, and where must it appear?**
  A: Exactly one, and it must be the last parameter in the parameter list.
- **Q: What is the output?**
  ```csharp
  void Foo(int a, int b = 10, int c = 20) => Console.WriteLine(a + b + c);
  Foo(1, c: 5);
  ```
  A: `16` → a=1, b defaults to 10, c explicitly named as 5 → 1+10+5=16.

---

<a id="static-polymorphism-overloading-chaining"></a>
## 17. Static Polymorphism — Method/Constructor Overloading; Constructor Chaining I

### Polymorphism — two kinds (set the stage)
| Type | Also called | Resolved at | Mechanism |
|---|---|---|---|
| **Static (compile-time) polymorphism** | Early binding | Compile time | Method/Constructor **Overloading**, operator overloading |
| **Dynamic (run-time) polymorphism** | Late binding | Runtime | Method **Overriding** (`virtual`/`override`) — see Day 4 |

### Method Overloading
**Method overloading** = defining **multiple methods with the same name** in the same class, differing in **number, type, or order of parameters** (return type alone is NOT sufficient to distinguish overloads).

```csharp
class Calculator
{
    public int Add(int a, int b) => a + b;                    // 2 int params
    public double Add(double a, double b) => a + b;           // 2 double params — different TYPE
    public int Add(int a, int b, int c) => a + b + c;         // 3 params — different COUNT
    public double Add(double a, int b) => a + b;              // different ORDER of types vs below
    public double Add(int a, double b) => a + b;
}

Calculator calc = new Calculator();
calc.Add(2, 3);        // calls Add(int, int)
calc.Add(2.5, 3.5);    // calls Add(double, double)
calc.Add(1, 2, 3);     // calls Add(int, int, int)
```
**Invalid overload (compile error)** — differs ONLY by return type:
```csharp
public int Add(int a, int b) { return a + b; }
public double Add(int a, int b) { return a + b; }  // ❌ CS0111 — same signature, only return type differs
```

### Constructor Overloading
Same idea applied to constructors — multiple constructors with different parameter lists:
```csharp
class Rectangle
{
    public int Width, Height;
    public Rectangle() { Width = Height = 1; }
    public Rectangle(int side) { Width = Height = side; }          // square
    public Rectangle(int width, int height) { Width = width; Height = height; }
}
```

### Constructor Chaining — Part I (`this(...)`)
**Constructor chaining** lets one constructor **call another constructor of the same class** using `: this(...)`, avoiding duplicated initialization logic.

```csharp
class Rectangle
{
    public int Width, Height;

    public Rectangle() : this(1, 1)              // chains to the 2-param constructor
    {
        Console.WriteLine("Default constructor called");
    }

    public Rectangle(int side) : this(side, side) // chains to the 2-param constructor
    { }

    public Rectangle(int width, int height)        // the "base" constructor doing real work
    {
        Width = width;
        Height = height;
        Console.WriteLine($"Created {Width}x{Height} rectangle");
    }
}

var r = new Rectangle();
// Output:
// Created 1x1 rectangle
// Default constructor called
```
**Execution order gotcha:** The chained-to constructor (`this(...)`) runs **first, completely**, before the body of the calling constructor executes. (Constructor chaining to a **base class** constructor via `base(...)` is covered in Day 3's "Constructor Chaining II".)

### Why these matter
- Overloading improves API usability (`Console.WriteLine` has 19+ overloads for different types) without needing differently-named methods.
- Constructor chaining avoids duplicating initialization code across multiple constructors (DRY principle).

### Likely FA/Exam questions
- **Q: Can two methods be overloaded if they differ only in return type?**
  A: No — overload resolution is based on the method signature (name + parameter list), not return type; differing only in return type is a compile-time error.
- **Q: In `public Rectangle() : this(1,1) { Console.WriteLine("A"); }`, what runs first — the chained constructor's body or this constructor's own body?**
  A: The chained-to constructor (`this(1,1)`'s body) runs to completion first, then this constructor's own body executes.
- **Q: Give three valid ways to overload a method.**
  A: Different number of parameters, different parameter types, or different order of parameter types.

---

<a id="unit-testing-mstest-xunit"></a>
## 18. Introduction to Unit Testing — MSTest and xUnit Framework

### What is Unit Testing?
**Unit testing** means writing small, automated, isolated tests that verify a single "unit" (typically a method) behaves correctly, independent of external systems (DB, network, file system — those are mocked/faked). Benefits: catches regressions early, documents intended behavior, enables safe refactoring, supports CI/CD pipelines (tests run automatically on every build).

### Common Pattern — Arrange / Act / Assert (AAA)
```csharp
// Arrange: set up inputs/objects
// Act: call the method under test
// Assert: verify the outcome
```

### MSTest
Microsoft's original/first-party test framework, ships with Visual Studio templates ("MSTest Test Project").
```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;

[TestClass]
public class CalculatorTests
{
    [TestMethod]
    public void Add_TwoPositiveNumbers_ReturnsSum()
    {
        // Arrange
        var calc = new Calculator();
        // Act
        int result = calc.Add(2, 3);
        // Assert
        Assert.AreEqual(5, result);
    }

    [TestInitialize]   // runs before EACH test method
    public void Setup() { /* ... */ }

    [TestCleanup]      // runs after EACH test method
    public void Teardown() { /* ... */ }

    [DataTestMethod]
    [DataRow(2, 3, 5)]
    [DataRow(-1, 1, 0)]
    public void Add_VariousInputs(int a, int b, int expected)
    {
        Assert.AreEqual(expected, new Calculator().Add(a, b));
    }
}
```

### xUnit
A popular open-source, community-driven test framework, widely used in modern .NET projects (used internally by the .NET team itself).
```csharp
using Xunit;

public class CalculatorTests
{
    [Fact]                                  // a single, non-parameterized test
    public void Add_TwoPositiveNumbers_ReturnsSum()
    {
        var calc = new Calculator();
        int result = calc.Add(2, 3);
        Assert.Equal(5, result);
    }

    [Theory]                                // a parameterized test
    [InlineData(2, 3, 5)]
    [InlineData(-1, 1, 0)]
    public void Add_VariousInputs(int a, int b, int expected)
    {
        Assert.Equal(expected, new Calculator().Add(a, b));
    }
}
// xUnit uses the class CONSTRUCTOR for per-test setup, and IDisposable.Dispose() for teardown
// (no [TestInitialize]/[TestCleanup] attributes needed)
```

### MSTest vs xUnit — comparison table
| Aspect | MSTest | xUnit |
|---|---|---|
| Vendor | Microsoft (first-party) | Open-source (community, .NET Foundation) |
| Test class attribute | `[TestClass]` | *(none needed — any public class)* |
| Test method attribute | `[TestMethod]` | `[Fact]` (no params) / `[Theory]` (parameterized) |
| Parameterized test data | `[DataRow(...)]` + `[DataTestMethod]` | `[InlineData(...)]` with `[Theory]` |
| Per-test setup | `[TestInitialize]` method | Class constructor |
| Per-test teardown | `[TestCleanup]` method | `Dispose()` (class implements `IDisposable`) |
| Per-class setup/teardown | `[ClassInitialize]` / `[ClassCleanup]` (static) | `IClassFixture<T>` |
| Assertion class | `Assert` (`Assert.AreEqual(expected, actual)`) | `Assert` (`Assert.Equal(expected, actual)`) |
| Instance per test method | New instance per test (both frameworks create a new test class instance per test method) | Same — new instance per test |
| Skip a test | `[Ignore("reason")]` | `[Fact(Skip = "reason")]` |

### Running tests
- Visual Studio **Test Explorer**, or CLI: `dotnet test`.
- Both integrate with CI pipelines and VSTest / modern Microsoft.Testing.Platform runners.

### Likely FA/Exam questions
- **Q: What attribute marks a parameterized test method in xUnit, and what attribute supplies its inline data?**
  A: `[Theory]` marks the method; `[InlineData(...)]` supplies each set of parameter values.
- **Q: In MSTest, which attribute runs code before every single test method, and which runs it after?**
  A: `[TestInitialize]` runs before each test; `[TestCleanup]` runs after each test.
- **Q: How does xUnit handle per-test setup/teardown differently from MSTest?**
  A: xUnit uses the test class's constructor for setup (run fresh for every test, since a new instance is created per test) and implements `IDisposable.Dispose()` for teardown, rather than dedicated attributes like MSTest's `[TestInitialize]`/`[TestCleanup]`.
- **Q: What does the AAA pattern stand for in unit testing?**
  A: Arrange (set up test data/objects), Act (invoke the method under test), Assert (verify the expected outcome).

---

# DAY 3

<a id="class-relationships"></a>
## 19. Relationship Between Classes — Association, Aggregation, Composition, Inheritance

### Association
**Association** is the most general relationship — one class **uses or interacts with** another, without ownership; both objects can exist independently, and the relationship can be one-to-one, one-to-many, or many-to-many.

```csharp
class Teacher { public string Name; }
class Student
{
    public string Name;
    public Teacher AssignedTeacher;   // Student is associated with a Teacher
}
// A Teacher exists independently of any particular Student, and vice versa.
```

### Aggregation ("has-a", weak ownership)
**Aggregation** is a specialized association representing a **"whole-part"** relationship where the **part can exist independently** of the whole (weak ownership) — if the "whole" is destroyed, the "part" still exists elsewhere.

```csharp
class Department { public string Name; }

class Professor
{
    public string Name;
    public Department Dept;                 // Professor "has-a" Department
    public Professor(Department dept) { Dept = dept; }
}

// The Department object is created OUTSIDE and passed in — it existed before,
// and will continue to exist even if this Professor object is deleted.
Department cse = new Department { Name = "CSE" };
Professor p = new Professor(cse);
```

### Composition ("has-a", strong ownership)
**Composition** is a stronger form of aggregation: the "part" **cannot exist independently** of the "whole" — the part's lifetime is **bound to** the whole; when the whole is destroyed, so is the part (often, the whole creates the part internally).

```csharp
class Engine { public void Start() => Console.WriteLine("Engine starting..."); }

class Car
{
    private readonly Engine engine = new Engine();   // Car CREATES and OWNS its Engine
    public void Start() => engine.Start();
}
// The Engine object has no meaning/existence outside of this specific Car;
// it is created inside Car and destroyed along with it.
```

### Inheritance ("is-a")
**Inheritance** lets a class (derived/child/subclass) acquire fields/methods/properties from another class (base/parent/superclass), modeling an **"is-a"** relationship, and is the mechanism for code reuse + polymorphism.

```csharp
class Animal
{
    public string Name;
    public void Eat() => Console.WriteLine($"{Name} is eating");
}

class Dog : Animal          // Dog IS-A Animal
{
    public void Bark() => Console.WriteLine($"{Name} says Woof!");
}

Dog d = new Dog { Name = "Rex" };
d.Eat();    // inherited from Animal
d.Bark();   // Dog's own method
```
C# supports **single inheritance only** for classes (one base class), but a class can implement **multiple interfaces**.

### Comparison Table (classic FA question)
| Relationship | Type | Real-world phrase | Lifetime dependency | Example |
|---|---|---|---|---|
| **Association** | "uses-a" | General interaction | Independent objects | Student ↔ Teacher |
| **Aggregation** | "has-a" (weak) | Whole-part, part can live on its own | Part outlives the whole | Department ↔ Professor |
| **Composition** | "has-a" (strong) | Whole-part, part bound to whole | Part dies with the whole | Car ↔ Engine |
| **Inheritance** | "is-a" | Specialization/generalization | N/A (type hierarchy, not object lifetime) | Dog ↔ Animal |

### UML notation (good to recognize)
- Association → plain line
- Aggregation → line with a **hollow/open diamond** at the "whole" end
- Composition → line with a **filled/solid diamond** at the "whole" end
- Inheritance → line with a **hollow triangle arrow** pointing to the base class

### Likely FA/Exam questions
- **Q: Differentiate aggregation from composition with an example each.**
  A: Both are "has-a" relationships, but in aggregation the contained object can exist independently of the container (e.g., a Department exists even if a Professor object is removed), whereas in composition the contained object's lifetime is tied to the container and has no independent existence (e.g., an Engine created and owned entirely inside a Car).
- **Q: What UML diamond distinguishes aggregation from composition?**
  A: Aggregation uses a hollow (open) diamond at the whole's end; composition uses a filled (solid) diamond.
- **Q: How many classes can a C# class directly inherit from?**
  A: Only one (single inheritance for classes), though it may implement any number of interfaces.

---

<a id="constructor-chaining-2"></a>
## 20. Constructor Chaining II (`base(...)`)

### Recap
Day 2 covered chaining **within the same class** using `this(...)`. **Constructor Chaining II** covers chaining to the **base (parent) class's constructor** using `base(...)`.

```csharp
class Animal
{
    public string Name;
    public Animal(string name)
    {
        Name = name;
        Console.WriteLine($"Animal constructor: {Name}");
    }
}

class Dog : Animal
{
    public string Breed;

    public Dog(string name, string breed) : base(name)   // explicitly calls Animal's constructor
    {
        Breed = breed;
        Console.WriteLine($"Dog constructor: {Breed}");
    }
}

Dog d = new Dog("Rex", "Labrador");
// Output:
// Animal constructor: Rex
// Dog constructor: Labrador
```

### Rules & Execution Order
1. **Base class constructor always runs before the derived class's own constructor body.**
2. If a derived constructor does **not** explicitly specify `: base(...)`, the compiler implicitly calls the **base class's parameterless constructor**.
3. If the base class has **no parameterless constructor** (only parameterized ones exist), the derived class **MUST** explicitly chain via `: base(args)` — otherwise, **compile-time error**.

```csharp
class Animal
{
    public Animal(string name) { Console.WriteLine("Animal: " + name); }
    // NOTE: no parameterless constructor exists here
}

class Dog : Animal
{
    // public Dog() { }              // ❌ compile error: no base() match — Animal has no parameterless ctor
    public Dog() : base("Unknown") { }  // ✅ must explicitly chain
}
```

### Combining `this(...)` and `base(...)` chaining
A single constructor can use **either** `: this(...)` **or** `: base(...)` (not both) — but chains can span multiple constructors across the hierarchy:
```csharp
class Shape
{
    public Shape(string name) => Console.WriteLine("Shape: " + name);
}
class Circle : Shape
{
    public Circle() : this(1.0) { }                 // chains within Circle first...
    public Circle(double radius) : base("Circle")    // ...which then chains to base Shape
    {
        Console.WriteLine("Circle radius: " + radius);
    }
}
new Circle();
// Output:
// Shape: Circle
// Circle radius: 1
```

### Why it matters
Ensures the **base part of an object is always fully initialized before the derived part**, maintaining a consistent, valid object state throughout the inheritance chain (critical for correctness in any class hierarchy).

### Likely FA/Exam questions
- **Q: If a derived class constructor has no explicit `: base(...)` clause, which base constructor gets called?**
  A: The base class's parameterless constructor is implicitly called; if the base class has no accessible parameterless constructor, this is a compile-time error.
- **Q: What is the execution order between a base class constructor and a derived class constructor?**
  A: The base class constructor (whether implicit or explicit via `base(...)`) always completes execution first, before the derived class constructor's own body runs.
- **Q: Can a constructor use both `: this(...)` and `: base(...)` simultaneously?**
  A: No — a constructor initializer can specify only one of `this(...)` or `base(...)`, never both.

---

<a id="protected-access-specifier"></a>
## 21. Protected Access Specifier

### Definition
`protected` members are accessible from **within the declaring class** and from **any class derived from it** (anywhere, even in a different assembly) — but **NOT** from outside code that isn't a subclass, and **NOT** from unrelated classes in the same assembly (that's what `internal` is for).

```csharp
class Animal
{
    protected string Name;             // protected field

    protected void Breathe()           // protected method
    {
        Console.WriteLine($"{Name} is breathing");
    }
}

class Dog : Animal
{
    public Dog(string name) { Name = name; }   // ✅ OK — accessible: Dog derives from Animal

    public void Act()
    {
        Breathe();                              // ✅ OK — protected method accessible in derived class
    }
}

class Program
{
    static void Main()
    {
        Dog d = new Dog("Rex");
        // d.Name = "X";        // ❌ compile error — Name is protected, inaccessible from Program
        // d.Breathe();         // ❌ compile error — Breathe() is protected, inaccessible from Program
        d.Act();                // ✅ OK — Act() is public
    }
}
```

### Access Modifier Full Reference (consolidated)
| Modifier | Same class | Derived class (same assembly) | Derived class (other assembly) | Same assembly, unrelated class | Other assembly, unrelated class |
|---|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `internal` | ✅ | ✅ | ❌ | ✅ | ❌ |
| `protected internal` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `private protected` | ✅ | ✅ | ❌ | ❌ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ | ✅ |

### Why it matters
`protected` enables **controlled extensibility** — a base class can expose implementation details intended specifically for subclasses to use/override, without exposing them to the whole world (unlike `public`), supporting good **abstraction + inheritance** design.

### Likely FA/Exam questions
- **Q: Can a protected member be accessed from an unrelated class in the same assembly (not a subclass)?**
  A: No — `protected` access requires an inheritance relationship; being in the same assembly alone is not sufficient (that distinguishes it from `internal`).
- **Q: Can a derived class in a DIFFERENT assembly access a protected member of its base class?**
  A: Yes — `protected` access works across assembly boundaries as long as the accessing class actually derives from the declaring class.
- **Q: What's the difference between `protected` and `protected internal`?**
  A: `protected` allows access only from the declaring class and its derived classes (any assembly); `protected internal` additionally allows access from any code in the same assembly, even if unrelated by inheritance.

---

<a id="static-code-analysis"></a>
## 22. Introduction to Static Code Analysis — Default Tool and SonarQube

### What is Static Code Analysis?
**Static code analysis** examines source code **without executing it** to detect bugs, code smells, security vulnerabilities, style violations, and maintainability issues early — ideally as part of the build or CI/CD pipeline, before the defects reach production.

### Why it matters
- Finds issues earlier/cheaper than runtime testing or production incidents ("shift-left" quality).
- Enforces consistent coding standards across a team.
- Flags security vulnerabilities (e.g., SQL injection patterns, hardcoded secrets) proactively.
- Tracks **technical debt** and code quality trends over time.

### Default/Built-in Tool in Visual Studio / .NET
- **.NET Compiler Platform (Roslyn) Analyzers** — ship with the SDK and run automatically during build, surfacing issues as warnings/errors (e.g., `CAxxxx` code-analysis rules, `IDExxxx` style rules, unused variables, nullable warnings).
- **`dotnet format`** — CLI tool to auto-fix style/formatting issues based on `.editorconfig`.
- Visual Studio's **Code Analysis** (Analyze menu) runs these Roslyn analyzers and presents results in the **Error List** window, with configurable rule severity via **`.editorconfig`** or a **ruleset** file.
- These are the "default"/built-in tools, requiring no external service — feedback appears directly in the IDE as you type or on build.

### SonarQube
**SonarQube** is a popular **third-party, self-hosted (or SonarCloud = hosted) static analysis platform** that scans codebases (C#, Java, JS, Python, and 25+ languages) for:
- **Bugs** — code that is likely incorrect
- **Vulnerabilities** — security-sensitive code patterns
- **Code Smells** — maintainability issues (not bugs per se, but bad practice)
- **Security Hotspots** — code needing manual security review
- **Duplications** — copy-pasted code blocks
- **Coverage** — integrates with test-coverage reports

Key SonarQube concepts:
| Term | Meaning |
|---|---|
| **Quality Gate** | A set of pass/fail conditions (e.g., "0 new bugs", "coverage ≥ 80%") a build must meet to be considered releasable |
| **Quality Profile** | The set of active rules applied per language |
| **Technical Debt** | Estimated time to fix all identified issues, expressed in time units |
| **SonarLint** | IDE plugin (VS/VS Code/Rider) giving real-time SonarQube-style feedback as you type, before even committing |
| **SonarScanner** | The CLI tool/MSBuild integration that runs the actual analysis and uploads results to the SonarQube server |

### Default Tool vs SonarQube — comparison
| | Default (Roslyn Analyzers / VS Code Analysis) | SonarQube |
|---|---|---|
| Built-in or external | Built into .NET SDK/Visual Studio | External platform, separate install/server (or SonarCloud SaaS) |
| Scope | Primarily C#/.NET, IDE/compiler-integrated | Multi-language, enterprise-wide dashboard |
| When feedback appears | Real-time while typing + at build | Typically on CI build / scheduled scans (SonarLint gives real-time, similar to Roslyn) |
| Reporting | Visual Studio Error List | Web dashboard with trends, Quality Gates, historical metrics |
| Team governance | Per-project ruleset/.editorconfig | Centralized Quality Profiles & Quality Gates across many projects/teams |
| Typical integration point | Local build / CI compiler step | CI/CD pipeline step (e.g., Jenkins, Azure DevOps, GitHub Actions) running SonarScanner |

### Likely FA/Exam questions
- **Q: What is static code analysis, and why run it before testing?**
  A: It's the automated examination of source code without executing it, to catch bugs, vulnerabilities, and style/maintainability issues as early as possible ("shift-left"), reducing the cost of fixing defects compared to finding them later in testing or production.
- **Q: Name the built-in/default static analysis mechanism in the .NET SDK/Visual Studio.**
  A: Roslyn-based .NET Compiler Platform analyzers (surfaced via Visual Studio's Code Analysis / Error List, configurable via `.editorconfig` or rulesets).
- **Q: What is a SonarQube "Quality Gate"?**
  A: A defined set of conditions (e.g., no new bugs, minimum code coverage percentage) that a codebase/build must satisfy to be considered acceptable for release.
- **Q: What is SonarLint?**
  A: An IDE plugin that brings SonarQube-style real-time static analysis feedback directly into the editor as code is written, before it's committed or scanned on the server.

---

# DAY 4

<a id="dynamic-polymorphism-overriding"></a>
## 23. Dynamic Polymorphism — Method Overriding

### Definition
**Method overriding** lets a derived class provide its **own specific implementation** of a method already defined in its base class, using the `virtual`/`override` keyword pair — resolved at **runtime** based on the actual object type (hence "dynamic"/"late-bound" polymorphism).

```csharp
class Animal
{
    public virtual void Speak()               // 'virtual' = can be overridden
    {
        Console.WriteLine("Animal makes a sound");
    }
}

class Dog : Animal
{
    public override void Speak()               // 'override' = provides new implementation
    {
        Console.WriteLine("Dog barks");
    }
}

class Cat : Animal
{
    public override void Speak()
    {
        Console.WriteLine("Cat meows");
    }
}
```

### Overloading vs Overriding — comparison table (classic FA question)
| | Method Overloading | Method Overriding |
|---|---|---|
| Polymorphism type | Static / compile-time | Dynamic / runtime |
| Where defined | Same class (or across hierarchy with different signatures) | Base class + derived class, SAME signature |
| Signature | Must DIFFER (params count/type/order) | Must be IDENTICAL (name + parameters + return type) |
| Keywords required | None | `virtual` (base) + `override` (derived); or `abstract` (base) + `override` |
| Resolved by | Compiler, based on argument types at compile time | CLR, based on actual runtime object type |
| Also called | Early binding | Late binding |

### Likely FA/Exam questions
- **Q: What keyword must a base class method have before it can be overridden, and what keyword does the derived class use?**
  A: The base method must be `virtual` (or `abstract`); the derived class uses `override`.
- **Q: Why is overriding called "runtime polymorphism" while overloading is "compile-time polymorphism"?**
  A: Which overload to call is decided by the compiler based on argument types/count at compile time; which overridden method body actually executes is decided at runtime based on the object's actual type, not its declared/static type.
- **Q: Can you override a non-virtual method?**
  A: No — attempting `override` on a method not marked `virtual`/`abstract`/`override` in the base causes a compile-time error.

---

<a id="dynamic-dispatch-type-casting"></a>
## 24. Dynamic Polymorphism — Dynamic Method Dispatch and Type Casting of References

### Dynamic Method Dispatch
**Dynamic method dispatch** is the mechanism by which the **CLR decides at runtime** which overridden method implementation to invoke, based on the object's **actual (runtime) type**, even when accessed through a **base-class reference variable**.

```csharp
Animal a1 = new Dog();   // base-class reference, DERIVED object
Animal a2 = new Cat();
Animal a3 = new Animal();

a1.Speak();   // "Dog barks"   — runtime type Dog decides, NOT the Animal reference type
a2.Speak();   // "Cat meows"
a3.Speak();   // "Animal makes a sound"

Animal[] animals = { new Dog(), new Cat(), new Animal() };
foreach (Animal a in animals) a.Speak();   // prints each one's own overridden behavior — polymorphism!
```
This is exactly why polymorphism is powerful: a single loop/method can operate uniformly on a collection of **different concrete types** via a common base reference, and the correct behavior is automatically dispatched.

### Type Casting of References (Upcasting & Downcasting)
```csharp
Dog dog = new Dog();
Animal a = dog;              // UPCASTING — implicit, always safe (Dog IS-A Animal)

Animal animalRef = new Dog();
Dog d = (Animal)animalRef as Dog is NOT valid syntax — correct forms below:

Dog d1 = (Dog)animalRef;     // DOWNCASTING — explicit cast required; THROWS InvalidCastException
                              // at runtime if animalRef is NOT actually a Dog

Dog d2 = animalRef as Dog;   // 'as' operator — returns null instead of throwing, if cast fails
if (d2 != null) d2.Bark();

if (animalRef is Dog d3)     // pattern-matching 'is' — safe type check + cast in one step (C# 7+)
{
    d3.Bark();
}
```

### Upcasting vs Downcasting
| | Upcasting (derived → base) | Downcasting (base → derived) |
|---|---|---|
| Direction | Derived reference assigned to base type variable | Base reference assigned to derived type variable |
| Cast needed? | Implicit (automatic) | Explicit cast (or `as`/`is`) required |
| Safety | Always safe | Risky — fails if actual object isn't that derived type |
| Failure behavior | N/A (cannot fail) | `(Type)` throws `InvalidCastException`; `as` returns `null`; `is` returns `false` |

### Likely FA/Exam questions
- **Q: Given `Animal a = new Dog(); a.Speak();` where `Speak` is `virtual`/`override`d, which version executes — Animal's or Dog's?**
  A: Dog's overridden version executes — dynamic dispatch uses the object's actual runtime type, not the reference's declared (compile-time) type.
- **Q: What's the difference between using `(Dog)animalRef` and `animalRef as Dog` when `animalRef` doesn't actually reference a Dog?**
  A: The direct cast `(Dog)animalRef` throws an `InvalidCastException` at runtime; the `as` operator instead returns `null` without throwing, allowing a safe null-check afterward.
- **Q: Is downcasting always safe to perform without a check?**
  A: No — downcasting should be guarded with `is`/`as`/try-catch, since it fails at runtime if the object's actual type isn't the target type or a further derived type of it.

---

<a id="abstract-classes-methods"></a>
## 25. Abstract Classes and Methods

### Definition
An **abstract class** is a class that **cannot be instantiated directly** and is meant to be a **base class** for other classes — it can contain both fully-implemented members and **abstract members** (methods/properties with **no body**, which derived classes are **forced** to implement).

```csharp
abstract class Shape                         // cannot do: new Shape()
{
    public string Name = "Shape";

    public abstract double GetArea();         // abstract method — NO body, must be overridden

    public void Describe()                    // regular, concrete method — inherited as-is
    {
        Console.WriteLine($"{Name} has area {GetArea()}");
    }
}

class Circle : Shape
{
    public double Radius;
    public Circle(double radius) { Radius = radius; Name = "Circle"; }

    public override double GetArea() => Math.PI * Radius * Radius;  // MUST implement
}

class Rectangle : Shape
{
    public double Width, Height;
    public override double GetArea() => Width * Height;
}

// Shape s = new Shape();   // ❌ compile error — cannot instantiate an abstract class
Shape c = new Circle(2);
c.Describe();                // "Circle has area 12.566..."
```

### Rules
- An abstract class **can have constructors** (called via `base(...)` from derived classes), fields, concrete methods, and properties — it is NOT purely a contract (unlike an interface).
- A class with **even one** `abstract` method must itself be declared `abstract`.
- A non-abstract (concrete) derived class **must override ALL** inherited abstract members, or it must itself remain `abstract`.
- Abstract methods **cannot** have a body, cannot be `private` (must be accessible to overriders — typically `public`/`protected`), and cannot be `static` or `virtual` simultaneously (abstract already implies overridable).

### Why abstract classes exist
They model an **"is-a" relationship with a shared partial implementation** — enforcing that subclasses implement certain behavior, while still sharing common code/state (fields, concrete helper methods, constructors) — something a plain interface (pre-C#8 default-less) cannot do.

### Likely FA/Exam questions
- **Q: Can you create an object of an abstract class directly, e.g., `new Shape()`?**
  A: No — this is a compile-time error; abstract classes exist only to be inherited from.
- **Q: If a derived class does not implement every abstract method of its abstract base class, what happens?**
  A: Compile-time error, unless the derived class itself is also declared `abstract` (deferring the obligation further down the hierarchy).
- **Q: Can an abstract class have a constructor, given it can never be instantiated directly?**
  A: Yes — its constructor runs when a derived (concrete) class instance is created, via implicit or explicit `base(...)` chaining, to initialize the shared/base part of the object.

---

<a id="interfaces"></a>
## 26. Interface

### Definition
An **interface** defines a **contract** — a set of members (methods, properties, events, indexers) that implementing classes/structs **must** provide, with (traditionally) **no implementation** of its own — representing **pure abstraction** and a **"can-do"** capability rather than an "is-a" relationship.

```csharp
interface IMovable
{
    void Move();                 // no body — implicitly public & abstract
    double Speed { get; set; }   // interface property
}

interface IFlyable
{
    void Fly();
}

class Bird : IMovable, IFlyable        // implementing MULTIPLE interfaces (allowed!)
{
    public double Speed { get; set; }
    public void Move() => Console.WriteLine("Bird is walking");
    public void Fly()  => Console.WriteLine("Bird is flying");
}

IMovable m = new Bird();
m.Move();          // "Bird is walking"
```

### Default Interface Methods (C# 8+, modern addition)
Since C# 8.0, interfaces **can** provide a default implementation for a method, which implementing classes may optionally override:
```csharp
interface ILogger
{
    void Log(string message);
    void LogError(string message) => Log("ERROR: " + message);  // default implementation
}
```
This is still considered an advanced/edge feature — traditionally (and for this foundational course), think of interfaces as having **no implementation**, only signatures.

### Interface vs Abstract Class — comparison table (very high FA-value)
| | Interface | Abstract Class |
|---|---|---|
| Instantiable? | No | No |
| Implementation allowed | Traditionally none (C# 8+ allows default methods) | Yes — mix of abstract + concrete members |
| Fields | Not allowed (only properties, no backing fields) | Allowed |
| Constructors | Not allowed | Allowed |
| Multiple inheritance | A class can implement **multiple** interfaces | A class can inherit from only **ONE** abstract class |
| Access modifiers on members | Implicitly `public` (cannot specify) | Can use any access modifier |
| Represents | "Can-do" / capability contract | "Is-a" relationship with shared base implementation |
| When to use | Unrelated classes need a common capability (e.g., `IComparable`, `IDisposable`) | Related classes share both common state/behavior AND a contract |

### Why interfaces exist
They enable a form of **"multiple inheritance of behavior contracts"** (which C# disallows for classes) and support **loose coupling** — code can depend on an interface type (`IMovable`) rather than a concrete class, enabling easier testing (mocking) and flexible substitution of implementations.

### Likely FA/Exam questions
- **Q: Can a class implement more than one interface? Can it inherit from more than one class?**
  A: Yes to interfaces (unlimited), no to classes (only one base class — single inheritance).
- **Q: Can an interface contain fields or constructors?**
  A: No — interfaces cannot declare instance fields or constructors; they can declare methods, properties, events, and indexers (and, since C#8, default method implementations).
- **Q: What is the default access modifier for interface members, and can you change it?**
  A: Implicitly `public`; you cannot explicitly specify an access modifier on a traditional interface member (it's always public).
- **Q: When would you choose an interface over an abstract class?**
  A: When unrelated classes need to share only a capability/contract with no common implementation or state (e.g., both a `Bird` and an `Airplane` can implement `IFlyable`, despite being otherwise unrelated types).

---

<a id="solid-principles-intro"></a>
## 27. SOLID Principles — Brief Introduction

### What is SOLID?
**SOLID** is an acronym for five foundational **object-oriented design principles**, introduced/popularized by Robert C. Martin ("Uncle Bob"), that guide developers toward writing code that is more **maintainable, extensible, testable, and loosely coupled**. These principles build directly on the OOP fundamentals covered in this module (classes, inheritance, abstraction via interfaces/abstract classes, and polymorphism) and are revisited **in full depth in the later Advanced C#/OOP module** — here, only the names and one-line intuition are introduced.

### The Five Principles
| Letter | Principle | One-line idea |
|---|---|---|
| **S** | **S**ingle Responsibility Principle | A class should have only **one reason to change** — one job/responsibility. |
| **O** | **O**pen/Closed Principle | Classes should be **open for extension, but closed for modification** — add new behavior without editing existing, tested code. |
| **L** | **L**iskov Substitution Principle | Objects of a derived class should be **substitutable** for objects of the base class without breaking correctness. |
| **I** | **I**nterface Segregation Principle | Prefer several small, specific interfaces over one large, "fat" interface that forces classes to implement methods they don't need. |
| **D** | **D**ependency Inversion Principle | Depend on **abstractions** (interfaces), not on concrete implementations — high-level modules shouldn't depend directly on low-level modules. |

### Likely FA/Exam questions
- **Q: Expand the acronym SOLID.**
  A: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion.
- **Q: Which SOLID principle is most directly related to the "Interface" topic covered in this module?**
  A: Interface Segregation Principle — it recommends many small, focused interfaces rather than one large interface, directly building on the interface concept.
- **Q: True/False: SOLID principles are a C# language feature.**
  A: False — SOLID is a set of language-agnostic object-oriented **design principles/guidelines**, not a compiler or runtime feature; they can be applied in C# (or any OOP language) through good use of classes, interfaces, and abstraction.

---

## Final Exam-Day Quick Recap Checklist
- [ ] Can explain why .NET Core was created and list 3+ differences from .NET Framework.
- [ ] Know FDD vs SCD deployment, and what `.NET Standard` is for.
- [ ] Can write `#nullable disable` and explain nullable reference types in one sentence.
- [ ] Know every primitive type's size/range and when to use `decimal`.
- [ ] Can trace `for`/`while`/`do-while`/`switch` code snippets by hand.
- [ ] Know array vs jagged array, and that arrays are reference types.
- [ ] Can write a class with overloaded + chained constructors (`this(...)`) from memory.
- [ ] Can explain struct vs class, and boxing/unboxing with a code trace.
- [ ] Know all 6 access modifiers and their accessibility table cold.
- [ ] Can explain properties, auto-properties, and indexers with syntax.
- [ ] Know static members' rules (static ctor runs once, static method can't touch instance members).
- [ ] Can distinguish `ref`/`out`/`params`/named/optional parameters with examples.
- [ ] Know overloading (compile-time) vs overriding (runtime) cold — this is a guaranteed question.
- [ ] Know MSTest vs xUnit attribute mapping (`[TestClass]`/`[TestMethod]` vs `[Fact]`/`[Theory]`).
- [ ] Can distinguish association/aggregation/composition/inheritance with examples.
- [ ] Know constructor chaining execution order for both `this(...)` and `base(...)`.
- [ ] Know `protected` accessibility table, especially vs `internal`/`protected internal`.
- [ ] Know what SonarQube's Quality Gate is, and what the default Roslyn analyzers do.
- [ ] Can explain dynamic dispatch with an `Animal a = new Dog(); a.Speak();` style example.
- [ ] Know upcasting (implicit/safe) vs downcasting (explicit/risky; `as`/`is`/cast).
- [ ] Know abstract class vs interface table cold — another guaranteed question.
- [ ] Can recite the 5 SOLID principle names in order.
