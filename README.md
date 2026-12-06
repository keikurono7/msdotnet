# Infosys DSE Foundation Training — FA1 Study Pack

**Scope:** All modules up to and including *Securing the Backend Layers*, from Basic C# Programming through ASP.NET Core Web API and EF Core hands-on topics.
**Target environment:** .NET 10 (LTS, supported until Nov 2028), C# 14, EF Core 10, ASP.NET Core 10, Visual Studio 2026.
**Goal:** Deep enough coverage of every syllabus topic to score 100/100 on the FA — each module note is self-sufficient; you shouldn't need another source.

---

## 📚 Modules

| # | Module | Notes (single consolidated file) | Flashcards (Anki-ready) |
|---|---|---|---|
| 1 | Basic C# Programming | [Module1-Basic-CSharp-Programming.md](/E:/dotnet_projects/Notes/01-Basic-CSharp-Programming/Module1-Basic-CSharp-Programming.md) | [Module1-Flashcards.txt](/E:/dotnet_projects/Notes/01-Basic-CSharp-Programming/Module1-Flashcards.txt) |
| 2 | Advanced C# Programming | [Module2-Advanced-CSharp-Programming.md](/E:/dotnet_projects/Notes/02-Advanced-CSharp-Programming/Module2-Advanced-CSharp-Programming.md) | [Module2-Flashcards.txt](/E:/dotnet_projects/Notes/02-Advanced-CSharp-Programming/Module2-Flashcards.txt) |
| 3 | Implementing Database using SQL Server | [Module3-SQL-Server-Database.md](/E:/dotnet_projects/Notes/03-SQL-Server-Database/Module3-SQL-Server-Database.md) | [Module3-Flashcards.txt](/E:/dotnet_projects/Notes/03-SQL-Server-Database/Module3-Flashcards.txt) |
| 4 | Developing Data Access Layer using EF Core (hands-on) | [Module4-EFCore-Data-Access-Layer.md](/E:/dotnet_projects/Notes/04-EFCore-Data-Access-Layer/Module4-EFCore-Data-Access-Layer.md) | [Module4-Flashcards.txt](/E:/dotnet_projects/Notes/04-EFCore-Data-Access-Layer/Module4-Flashcards.txt) |
| 5 | Developing Service Layer using ASP.NET Core Web API (hands-on) | [Module5-ASPNET-Core-WebAPI-Service-Layer.md](/E:/dotnet_projects/Notes/05-ASPNET-Core-WebAPI-Service-Layer/Module5-ASPNET-Core-WebAPI-Service-Layer.md) | [Module5-Flashcards.txt](/E:/dotnet_projects/Notes/05-ASPNET-Core-WebAPI-Service-Layer/Module5-Flashcards.txt) |
| 6 | Securing the Backend Layers | [Module6-Securing-Backend-Layers.md](/E:/dotnet_projects/Notes/06-Securing-Backend-Layers/Module6-Securing-Backend-Layers.md) | [Module6-Flashcards.txt](/E:/dotnet_projects/Notes/06-Securing-Backend-Layers/Module6-Flashcards.txt) |

Each `.md` file has its own table of contents at the top and, within it, every official syllabus topic covered with: concept explanation, correct/verified code (C# or T-SQL), comparison tables, common pitfalls, and a "Likely FA/Exam questions" section with model answers.

---

## 🗂️ Importing flashcards into Anki

1. Open Anki → **File → Import...**
2. Select a `Module#-Flashcards.txt` file.
3. In the import dialog:
   - **Type**: Basic
   - **Deck**: create/select e.g. "Infosys DSE - Module 1"
   - **Fields separated by**: Tab
   - Make sure "Allow HTML in fields" is **checked** (cards use `<br>` for line breaks).
4. Repeat for each module, or combine all 6 `.txt` files into one before importing if you want a single deck.

Each module has 60–100+ cards covering definitions, syntax recall, code-output questions, and conceptual comparisons — no filler/trivial cards.

---

## 📅 Suggested study order (matches course sequence)

1. **Module 1 – Basic C#** → foundation for everything else (OOP, value/reference types, encapsulation, static polymorphism, inheritance, abstract classes/interfaces).
2. **Module 2 – Advanced C#** → SOLID, exceptions, generics, collections, delegates, LINQ, async — builds directly on Module 1.
3. **Module 3 – SQL Server** → independent track; needed before Module 4 (EF Core DB-First relies on DB objects/stored procs from here).
4. **Module 4 – EF Core (hands-on)** → needs Module 3 concepts (stored procs, functions) and Module 1/2 C# skills.
5. **Module 5 – ASP.NET Core Web API (hands-on)** → builds the service layer on top of the EF Core DAL from Module 4.
6. **Module 6 – Securing Backend Layers** → capstone; secures the service layer (Module 5) and the database layer (Module 3/4). Do this last, right before the FA.

## ✅ Tips for scoring 100/100

- Read a module's notes once fully, then do its flashcard deck in Anki until all cards are "easy"/"good" — repeat the deck 2-3 times across different days (spaced repetition), not all in one sitting.
- Actually type out and run the code examples for Modules 4 and 5 (hands-on) in Visual Studio against a real `net10.0` project — muscle memory on CLI commands (`dotnet ef migrations add`, `Add-Migration`, etc.) matters for the hands-on FA component.
- Pay close attention to **comparison tables** in each note (e.g., ref vs out vs params, DB-First vs Code-First, Data Annotations vs Fluent API, GRANT vs DENY vs REVOKE) — these distinctions are prime FA question material.
- Each module's "Likely FA/Exam questions" section is a mini self-test — cover the answer and try to answer before checking.
- Since the exam environment is **.NET 10 / C# 14 / EF Core 10 / ASP.NET Core 10**, the notes call out version-specific syntax (target framework `net10.0`, current package versions, C# 14 features like the `field` keyword) — make sure any practice code you write targets `net10.0` too.
