# Module 5: Developing Service Layer using ASP.NET Core Web API

> Infosys DSE Foundation — Exam-prep study notes (Day 1 + Day 2 combined)
> Targets .NET 10 / ASP.NET Core 10 / C# 14 — project files use `net10.0`. New Web API projects use the built-in `Microsoft.AspNetCore.OpenApi` package (`AddOpenApi()`/`MapOpenApi()`) by default instead of Swashbuckle, but Swashbuckle (`Swashbuckle.AspNetCore`) and NSwag remain valid choices when a bundled Swagger UI is needed (see §8.5/§13).

---

## Table of Contents

**Day 1**
1. [Introduction to Services](#1-introduction-to-services)
2. [Building Services (Interfaces, Implementation, DI)](#2-building-services-interfaces-implementation-di)
3. [Web API Fundamentals — READ Operations, HTTP Verbs, Postman](#3-web-api-fundamentals--read-operations-http-verbs-postman)
4. [POST Operation (Create)](#4-post-operation-create)

**Day 2**
5. [PUT Operation (Full Update)](#5-put-operation-full-update)
6. [DELETE Operation](#6-delete-operation)
7. [RESTful Services — Principles](#7-restful-services--principles)
8. [Routing in ASP.NET Core Web API, Minimal API, OpenAPI](#8-routing-in-aspnet-core-web-api-minimal-api-openapi)

**Reference & Exam Prep**
9. [HTTP Status Code Reference Table](#9-http-status-code-reference-table)
10. [PATCH vs PUT](#10-patch-vs-put)
11. [Complete Working Example (Controller-based)](#11-complete-working-example-controller-based)
12. [Complete Working Example (Minimal API)](#12-complete-working-example-minimal-api)
13. [Swagger / OpenAPI Setup Reference](#13-swagger--openapi-setup-reference)
14. [Likely FA/Exam Questions + Hands-on Exercise Ideas](#14-likely-faexam-questions--hands-on-exercise-ideas)

---

## 1. Introduction to Services

### 1.1 What is a Service Layer?

The **Service Layer** is an architectural layer that sits between the **Controller** (presentation/API layer) and the **Repository/DAL** (data access layer). It encapsulates **business logic**, **validation rules**, and **orchestration** of one or more repository calls, so that controllers remain "thin" and focused only on HTTP concerns (routing, request/response shaping, status codes).

### 1.2 Why a Service Layer? (Separation of Concerns)

**Separation of Concerns (SoC)** is a design principle stating that a program should be divided into distinct sections, each addressing a separate concern:

| Layer | Concern | Knows about |
|---|---|---|
| **Controller** | HTTP request/response, routing, model binding, status codes | Service layer only |
| **Service** | Business rules, validation, transaction orchestration, mapping | Repository / DAL interfaces only |
| **Repository/DAL** | Data persistence, querying, CRUD against DB/EF Core | Database / ORM only |

Benefits of this separation:
- **Testability** — each layer can be unit tested in isolation using mocks (e.g., mock `IProductRepository` to test `ProductService`, mock `IProductService` to test `ProductsController`).
- **Maintainability** — business logic changes don't touch controllers; DB technology changes don't touch services.
- **Reusability** — the same service can be called from a Web API controller, a background job, a gRPC endpoint, etc.
- **Single Responsibility Principle (SRP)** — each class has exactly one reason to change.

### 1.3 Layered Architecture Diagram

A request flows top-down through the layers, and the response flows back up:

```
┌────────────────────┐      HTTP Request/Response (DTOs)
│   Controller Layer  │  <-- [ApiController] classes, HTTP verbs, routing
└─────────┬────────────┘
          │ calls interface (DI)
┌─────────▼────────────┐
│    Service Layer      │  <-- Business logic, validation, mapping (IProductService)
└─────────┬────────────┘
          │ calls interface (DI)
┌─────────▼────────────┐
│  Repository/DAL Layer │  <-- Data access (EF Core DbContext, SQL, ADO.NET)
└─────────┬────────────┘
          │
┌─────────▼────────────┐
│       Database         │
└────────────────────────┘
```

- **Controller → Service → Repository/DAL** — each layer depends only on the **abstraction (interface)** of the layer below it, never the concrete class. This is the **Dependency Inversion Principle**.
- Data flows down as calls, and results flow back up, typically transformed (Entity → DTO) along the way.

### 1.4 Example Flow

Here's the same `GetById` call implemented at each layer, showing how a single operation passes down from controller to service to repository:

```csharp
// Controller (HTTP concerns only)
[HttpGet("{id}")]
public async Task<ActionResult<ProductDto>> GetById(int id)
{
    var product = await _productService.GetByIdAsync(id);
    if (product is null) return NotFound();
    return Ok(product);
}

// Service (business logic)
public async Task<ProductDto?> GetByIdAsync(int id)
{
    var entity = await _productRepository.GetByIdAsync(id);
    return entity is null ? null : new ProductDto(entity.Id, entity.Name, entity.Price);
}

// Repository (data access)
public async Task<Product?> GetByIdAsync(int id)
    => await _context.Products.FindAsync(id);
```

[⬆ Back to top](#table-of-contents)

---

## 2. Building Services (Interfaces, Implementation, DI)

### 2.1 Interface + Implementation Pattern

Always code the service (and repository) as an **interface** (a contract listing method names/signatures with no code inside them) plus a separate concrete **implementation class** (the class that actually contains the logic and implements that interface). The reason: the Controller is only ever going to call methods through the interface (e.g. `IProductService`), never through the concrete class (`ProductService`) directly — this is what makes **Dependency Injection (DI)** and swapping in a **mock** for unit tests possible later, since anything implementing the interface can be substituted without the Controller knowing the difference.

The block below is several small files you'd create in a real project, shown together because they build on each other — read them top to bottom:

1. **`Product`** — the entity. This is the exact same kind of class you saw in Module 4: it maps directly to a database table via EF Core and has every column as a property.
2. **DTOs (`ProductDto`, `CreateProductDto`, `UpdateProductDto`)** — **D**ata **T**ransfer **O**bjects: plain data-holding shapes used only for what crosses the HTTP boundary (what the client sends/receives as JSON). They are deliberately **not** the same class as `Product` — e.g. `CreateProductDto` has no `Id` field (the client can't choose an ID when creating something; the database assigns it), so using a dedicated DTO per operation stops the client from sending fields it shouldn't control. A `record` is just a concise C# syntax for an immutable data-holder class — `public record ProductDto(int Id, string Name, decimal Price, int Stock);` is equivalent to writing a whole class with a constructor and four read-only properties.
3. **`IProductRepository`** — the interface for the data-access layer from Module 4, now wrapped behind an interface so the Service layer never talks to `AppDbContext` directly.
4. **`ProductRepository`** — the implementation of that interface; this is the class that actually contains `context.Products...` calls.
5. **`IProductService` / `ProductService`** (further below) — the Service layer interface/implementation, which calls into `IProductRepository` and converts between `Product` entities and the DTOs.

```csharp
// Models/Product.cs
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
}

// DTOs/ProductDto.cs
public record ProductDto(int Id, string Name, decimal Price, int Stock);
public record CreateProductDto(string Name, decimal Price, int Stock);
public record UpdateProductDto(string Name, decimal Price, int Stock);

// Repositories/IProductRepository.cs — the contract; ProductRepository below implements it
public interface IProductRepository
{
    Task<IEnumerable<Product>> GetAllAsync();
    Task<Product?> GetByIdAsync(int id);
    Task<Product> AddAsync(Product product);
    Task<bool> UpdateAsync(Product product);
    Task<bool> DeleteAsync(int id);
    Task<bool> ExistsAsync(int id);
}

// Repositories/ProductRepository.cs
public class ProductRepository : IProductRepository
{
    private readonly AppDbContext _context;

    public ProductRepository(AppDbContext context) => _context = context;

    public async Task<IEnumerable<Product>> GetAllAsync()
        => await _context.Products.AsNoTracking().ToListAsync();

    public async Task<Product?> GetByIdAsync(int id)
        => await _context.Products.FindAsync(id);

    public async Task<Product> AddAsync(Product product)
    {
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        return product;
    }

    public async Task<bool> UpdateAsync(Product product)
    {
        _context.Entry(product).State = EntityState.Modified;
        try
        {
            await _context.SaveChangesAsync();
            return true;
        }
        catch (DbUpdateConcurrencyException)
        {
            return false;
        }
    }

    public async Task<bool> DeleteAsync(int id)
    {
        var product = await _context.Products.FindAsync(id);
        if (product is null) return false;
        _context.Products.Remove(product);
        await _context.SaveChangesAsync();
        return true;
    }

    public Task<bool> ExistsAsync(int id)
        => _context.Products.AnyAsync(p => p.Id == id);
}

// Services/IProductService.cs
public interface IProductService
{
    Task<IEnumerable<ProductDto>> GetAllAsync();
    Task<ProductDto?> GetByIdAsync(int id);
    Task<ProductDto> CreateAsync(CreateProductDto dto);
    Task<bool> UpdateAsync(int id, UpdateProductDto dto);
    Task<bool> DeleteAsync(int id);
}

// Services/ProductService.cs
public class ProductService : IProductService
{
    private readonly IProductRepository _repository;
    private readonly ILogger<ProductService> _logger;

    // Constructor Injection: dependencies are supplied via the constructor
    public ProductService(IProductRepository repository, ILogger<ProductService> logger)
    {
        _repository = repository;
        _logger = logger;
    }

    public async Task<IEnumerable<ProductDto>> GetAllAsync()
    {
        var products = await _repository.GetAllAsync();
        return products.Select(p => new ProductDto(p.Id, p.Name, p.Price, p.Stock));
    }

    public async Task<ProductDto?> GetByIdAsync(int id)
    {
        var p = await _repository.GetByIdAsync(id);
        return p is null ? null : new ProductDto(p.Id, p.Name, p.Price, p.Stock);
    }

    public async Task<ProductDto> CreateAsync(CreateProductDto dto)
    {
        if (dto.Price < 0) throw new ArgumentException("Price cannot be negative.");

        var entity = new Product { Name = dto.Name, Price = dto.Price, Stock = dto.Stock };
        var created = await _repository.AddAsync(entity);
        _logger.LogInformation("Product {Id} created", created.Id);
        return new ProductDto(created.Id, created.Name, created.Price, created.Stock);
    }

    public async Task<bool> UpdateAsync(int id, UpdateProductDto dto)
    {
        var existing = await _repository.GetByIdAsync(id);
        if (existing is null) return false;

        existing.Name = dto.Name;
        existing.Price = dto.Price;
        existing.Stock = dto.Stock;
        return await _repository.UpdateAsync(existing);
    }

    public Task<bool> DeleteAsync(int id) => _repository.DeleteAsync(id);
}
```

### 2.2 Dependency Injection (DI) Registration — Program.cs

So far you've defined interfaces (`IProductRepository`, `IProductService`) and classes that implement them. But nothing yet tells the app "when some code asks for an `IProductService`, give it a `ProductService` instance." That wiring happens once, at startup, in `Program.cs` — the file that runs when your Web API app starts and configures everything before it begins handling requests.

ASP.NET Core ships with a **built-in DI container** (also called an **IoC — Inversion of Control — container**): a registry that, instead of each class constructing its own dependencies with `new SomeClass()`, lets you register "interface X maps to implementation Y" once, and the container then constructs and hands out the right objects automatically wherever they're needed (you saw this pattern's consumer side already, back in Module 4 §1.7 Option B, with `AddDbContext`). `builder.Services` is the registry you add these mappings to:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// DI registrations
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();

builder.Services.AddControllers();
builder.Services.AddOpenApi();   // built-in OpenAPI generator (Microsoft.AspNetCore.OpenApi)

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();   // serves the spec at /openapi/v1.json (no bundled UI)
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

> `AddOpenApi()`/`MapOpenApi()` from the built-in `Microsoft.AspNetCore.OpenApi` package only generates the OpenAPI spec document, with no bundled UI. If you need a browsable Swagger UI page, add the `Swashbuckle.AspNetCore` NuGet package instead/in addition and use `AddEndpointsApiExplorer()` + `AddSwaggerGen()` + `UseSwagger()` + `UseSwaggerUI()` (full comparison in §8.5/§13).

### 2.3 Service Lifetimes: Scoped, Transient, Singleton

| Lifetime | Instance created | Typical use | Registration |
|---|---|---|---|
| **Transient** | A **new instance every time** it is requested (every injection point) | Lightweight, stateless services; no shared state at all | `builder.Services.AddTransient<IFoo, Foo>();` |
| **Scoped** | **One instance per client request** (HTTP request scope); same instance reused within that request | Services that use `DbContext`/EF Core, per-request business/repository services (**most common for Service + Repository layers**) | `builder.Services.AddScoped<IFoo, Foo>();` |
| **Singleton** | **One instance for the entire application lifetime**, shared across all requests and all users | Caching services, configuration objects, stateless utility/helper services, logging infrastructure | `builder.Services.AddSingleton<IFoo, Foo>();` |

**Key exam point:** `DbContext` is registered as **Scoped** by `AddDbContext` by default — therefore any service/repository that depends on it (directly or indirectly) **must also be Scoped or Transient**, never Singleton (a Singleton capturing a Scoped service causes a **captive dependency** runtime error: *"Cannot consume scoped service from singleton"*).

```csharp
builder.Services.AddTransient<IEmailValidator, EmailValidator>();   // new instance every injection
builder.Services.AddScoped<IProductService, ProductService>();       // one per HTTP request
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();  // one for app lifetime
```

### 2.4 Constructor Injection

This is the payoff of §2.2's registrations: when ASP.NET Core needs to create a `ProductsController` to handle an incoming request, it looks at the constructor, sees it needs an `IProductService`, checks the registry from §2.2, finds "`IProductService` → `ProductService`", constructs a `ProductService` (which itself needs an `IProductRepository`, which the container resolves the same way, recursively), and passes it in — all automatically, with no `new` anywhere in your controller code:

```csharp
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;

    // ASP.NET Core's built-in container injects IProductService automatically
    public ProductsController(IProductService productService)
    {
        _productService = productService;
    }
}
```

[⬆ Back to top](#table-of-contents)

---

## 3. Web API Fundamentals — READ Operations, HTTP Verbs, Postman

### 3.1 What is Web API?

ASP.NET Core Web API is a framework for building HTTP-based services ("RESTful" services) that can be consumed by browsers, mobile apps, SPAs, or other servers. It returns data (commonly **JSON**) rather than HTML views.

### 3.2 HTTP Verbs and CRUD Mapping

| HTTP Verb | CRUD Operation | Idempotent? | Safe? | Has Request Body? |
|---|---|---|---|---|
| GET | Read | Yes | Yes | No |
| POST | Create | No | No | Yes |
| PUT | Update (full replace) | Yes | No | Yes |
| PATCH | Update (partial) | No* | No | Yes |
| DELETE | Delete | Yes | No | No (typically) |

> *Idempotent* = calling it multiple times has the same effect as calling it once. *Safe* = does not modify server state.

### 3.3 Basic GET Controller (READ Operations)

```csharp
using Microsoft.AspNetCore.Mvc;

namespace ServiceLayerDemo.Controllers;

[ApiController]
[Route("api/[controller]")]   // resolves to api/products
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;

    public ProductsController(IProductService productService)
    {
        _productService = productService;
    }

    // GET: api/products
    [HttpGet]
    public async Task<ActionResult<IEnumerable<ProductDto>>> GetAll()
    {
        var products = await _productService.GetAllAsync();
        return Ok(products);                     // 200 OK
    }

    // GET: api/products/5
    [HttpGet("{id:int}")]
    public async Task<ActionResult<ProductDto>> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        if (product is null)
            return NotFound();                    // 404 Not Found
        return Ok(product);                        // 200 OK
    }
}
```

**Key attributes explained:**
- `[ApiController]` — enables automatic model-state validation (returns 400 automatically on invalid model), binding source inference, and `[Route]` attribute requirement.
- `[Route("api/[controller]")]` — `[controller]` token is replaced by the class name minus the "Controller" suffix (`ProductsController` → `products`).
- `[HttpGet]` / `[HttpGet("{id}")]` — maps GET requests; route parameters can have **route constraints** like `{id:int}`.
- `ControllerBase` — use this (not `Controller`, which adds view-support) for API-only controllers.
- `ActionResult<T>` — allows returning either the typed value (auto-wrapped as 200 OK) or an `IActionResult` like `NotFound()`/`BadRequest()`.

### 3.4 Routing Basics (quick preview — full detail in §8)

- **Convention-based routing** (legacy, mostly MVC views): defined centrally in `Program.cs` using `app.MapControllerRoute(...)`.
- **Attribute routing** (used by Web API): routes defined directly on controllers/actions via `[Route]`, `[HttpGet]`, etc. — **this is the standard for Web API**.

### 3.5 Testing GET with Postman

| Field | Value |
|---|---|
| Method | `GET` |
| URL | `https://localhost:5001/api/products` or `https://localhost:5001/api/products/5` |
| Headers | `Accept: application/json` (optional, default is fine) |
| Body | None |
| Expected Response | `200 OK` with JSON array (collection) or JSON object (single item); `404 Not Found` if id doesn't exist |

**Postman workflow:**
1. Open Postman → New Request.
2. Select method `GET` from the dropdown.
3. Enter the URL (e.g., `https://localhost:5001/api/products`).
4. Click **Send**.
5. Inspect the **Status** (e.g., `200 OK`), **Body** (Pretty/JSON view), and **Headers** (e.g., `Content-Type: application/json; charset=utf-8`).
6. Use **Params** tab for query strings, e.g., `?pageSize=10&pageNumber=1`.

[⬆ Back to top](#table-of-contents)

---

## 4. POST Operation (Create)

### 4.1 Concept

`POST` is used to **create a new resource**. The request body (typically JSON) contains the data for the new resource; the server generates an identifier (e.g., auto-increment `Id`) and returns the created resource, usually with status **`201 Created`** and a `Location` header pointing to the new resource's URI.

### 4.2 `[FromBody]`, Model Binding, and Validation

- **Model binding** automatically maps incoming JSON in the HTTP request body to a C# object/parameter.
- `[FromBody]` tells ASP.NET Core to read the parameter value from the request body (deserializing JSON). **Note:** With `[ApiController]` applied at the controller level, `[FromBody]` is **inferred automatically** for complex reference-type parameters, so it is optional but still good practice to write explicitly for clarity in exams/code reviews.
- **Validation**: Data Annotations (`[Required]`, `[Range]`, `[StringLength]`, `[EmailAddress]`, etc.) on the DTO are automatically validated by the framework when `[ApiController]` is applied — if `ModelState` is invalid, the framework **automatically returns `400 Bad Request`** with a `ValidationProblemDetails` body, **before the action method body even executes**.

```csharp
// DTOs/CreateProductDto.cs
public class CreateProductDto
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(100, MinimumLength = 2)]
    public string Name { get; set; } = string.Empty;

    [Range(0.01, 100000, ErrorMessage = "Price must be greater than 0")]
    public decimal Price { get; set; }

    [Range(0, int.MaxValue)]
    public int Stock { get; set; }
}
```

```csharp
// ProductsController.cs (continued)

// POST: api/products
[HttpPost]
public async Task<ActionResult<ProductDto>> Create([FromBody] CreateProductDto dto)
{
    // With [ApiController], invalid ModelState auto-returns 400 before reaching here.
    // Manual check (defensive / explicit for exam purposes):
    if (!ModelState.IsValid)
        return BadRequest(ModelState);            // 400 Bad Request

    var created = await _productService.CreateAsync(dto);

    // 201 Created + Location header pointing to GetById + the created resource body
    return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
}
```

### 4.3 Postman Usage for POST

| Field | Value |
|---|---|
| Method | `POST` |
| URL | `https://localhost:5001/api/products` |
| Headers | `Content-Type: application/json` |
| Body (raw, JSON) | `{ "name": "Wireless Mouse", "price": 599.00, "stock": 25 }` |
| Expected Response | `201 Created` with the created object in body and `Location` response header, e.g. `https://localhost:5001/api/products/6` |
| Invalid Example | `{ "name": "", "price": -5 }` → `400 Bad Request` with validation errors |

### 4.4 Minimal API Equivalent (POST)

The same create endpoint, written as a Minimal API lambda instead of a controller action:

```csharp
app.MapPost("/api/products", async (CreateProductDto dto, IProductService service) =>
{
    if (string.IsNullOrWhiteSpace(dto.Name) || dto.Price <= 0)
        return Results.ValidationProblem(new Dictionary<string, string[]>
        {
            ["Name/Price"] = new[] { "Name is required and Price must be > 0" }
        });

    var created = await service.CreateAsync(dto);
    return Results.Created($"/api/products/{created.Id}", created);
})
.WithName("CreateProduct")
.Accepts<CreateProductDto>("application/json")
.Produces<ProductDto>(StatusCodes.Status201Created)
.ProducesValidationProblem();
```

> In Minimal APIs, `[FromBody]` is inferred by default for complex types in the request delegate parameters — explicit `[FromBody]` attribute can still be applied to a parameter if needed to force body binding.

[⬆ Back to top](#table-of-contents)

---

## 5. PUT Operation (Full Update)

### 5.1 Concept — Full Update Semantics

`PUT` **replaces the entire resource** with the data supplied in the request body. The client must send **all fields** of the resource (not just the changed ones); any field omitted is typically treated as reset to its default/null (semantically, PUT means "put this representation at this URI"). `PUT` is **idempotent** — sending the same PUT request multiple times produces the same end state.

- Convention: the resource **id is in the URL** (`PUT /api/products/5`), not usually duplicated/required in the body (though some designs include it for validation consistency).
- Typical success response: **`204 No Content`** (no body needed since client already knows the full state it just sent) or `200 OK` with the updated resource.
- If the resource doesn't exist: return **`404 Not Found`** (or, less commonly, some APIs choose to create it — "upsert" — but standard REST semantics for this course = 404 if not found).

### 5.2 Controller-based PUT

The id comes from the route, the full updated representation comes from the body; the action returns `204 No Content` on success or `404` if the resource doesn't exist:

```csharp
// PUT: api/products/5
[HttpPut("{id:int}")]
public async Task<IActionResult> Update(int id, [FromBody] UpdateProductDto dto)
{
    if (!ModelState.IsValid)
        return BadRequest(ModelState);                  // 400 Bad Request

    var updated = await _productService.UpdateAsync(id, dto);
    if (!updated)
        return NotFound();                               // 404 Not Found

    return NoContent();                                   // 204 No Content
}
```

```csharp
public class UpdateProductDto
{
    [Required] public string Name { get; set; } = string.Empty;
    [Range(0.01, 100000)] public decimal Price { get; set; }
    [Range(0, int.MaxValue)] public int Stock { get; set; }
}
```

### 5.3 Postman Usage for PUT

| Field | Value |
|---|---|
| Method | `PUT` |
| URL | `https://localhost:5001/api/products/5` |
| Headers | `Content-Type: application/json` |
| Body (raw, JSON) | `{ "name": "Wireless Mouse Pro", "price": 799.00, "stock": 40 }` (full object) |
| Expected Response | `204 No Content` on success; `404 Not Found` if id=5 doesn't exist; `400 Bad Request` if validation fails |

### 5.4 Minimal API Equivalent (PUT)

Same full-replace semantics, Minimal API style:

```csharp
app.MapPut("/api/products/{id:int}", async (int id, UpdateProductDto dto, IProductService service) =>
{
    var updated = await service.UpdateAsync(id, dto);
    return updated ? Results.NoContent() : Results.NotFound();
})
.WithName("UpdateProduct")
.Produces(StatusCodes.Status204NoContent)
.Produces(StatusCodes.Status404NotFound);
```

[⬆ Back to top](#table-of-contents)

---

## 6. DELETE Operation

### 6.1 Concept

`DELETE` removes the resource identified by the URI. It is **idempotent** (deleting an already-deleted resource still results in "it's gone" — though the HTTP response on the second call is `404 Not Found` rather than `204`, the *end state* of the server is the same). No request body is typically sent.

### 6.2 Controller-based DELETE

Removes the resource and returns `204 No Content` on success, or `404` if it was never there:

```csharp
// DELETE: api/products/5
[HttpDelete("{id:int}")]
public async Task<IActionResult> Delete(int id)
{
    var deleted = await _productService.DeleteAsync(id);
    if (!deleted)
        return NotFound();        // 404 Not Found

    return NoContent();           // 204 No Content
}
```

### 6.3 Postman Usage for DELETE

| Field | Value |
|---|---|
| Method | `DELETE` |
| URL | `https://localhost:5001/api/products/5` |
| Headers | None required (no body) |
| Body | None |
| Expected Response | `204 No Content` on success; `404 Not Found` if id doesn't exist |

### 6.4 Minimal API Equivalent (DELETE)

```csharp
app.MapDelete("/api/products/{id:int}", async (int id, IProductService service) =>
{
    var deleted = await service.DeleteAsync(id);
    return deleted ? Results.NoContent() : Results.NotFound();
})
.WithName("DeleteProduct")
.Produces(StatusCodes.Status204NoContent)
.Produces(StatusCodes.Status404NotFound);
```

[⬆ Back to top](#table-of-contents)

---

## 7. RESTful Services — Principles

### 7.1 What is REST?

**REST** (Representational State Transfer) is an architectural style for designing networked, resource-oriented APIs, originally defined by Roy Fielding. A service that follows REST constraints is called **RESTful**.

### 7.2 Core REST Principles

1. **Statelessness** — Each HTTP request from client to server must contain **all the information needed** to understand and process it. The server stores **no client session state** between requests; any state (like authentication) must be passed with every request (e.g., via a token in the `Authorization` header). This enables scalability (any server instance can handle any request).

2. **Resource-Based URIs** — URIs identify **nouns/resources**, not actions. Use plural nouns and hierarchical paths:
   - ✅ `GET /api/products` , `GET /api/products/5` , `GET /api/customers/3/orders`
   - ❌ `GET /api/getAllProducts` , `GET /api/deleteProduct?id=5`

3. **HTTP Verbs Mapped to CRUD** — the verb (not the URL) conveys the action:

   | Verb | URI example | Action |
   |---|---|---|
   | GET | `/api/products` | Read all |
   | GET | `/api/products/5` | Read one |
   | POST | `/api/products` | Create |
   | PUT | `/api/products/5` | Update (full) |
   | PATCH | `/api/products/5` | Update (partial) |
   | DELETE | `/api/products/5` | Delete |

4. **Uniform Interface / Representation** — Resources are exchanged as representations (commonly JSON), decoupled from the server's internal storage format.

5. **Client-Server Separation** — Client (UI/consumer) and server (data/logic) evolve independently as long as the contract (API) is honored.

6. **Cacheability** — Responses should indicate (via headers like `Cache-Control`, `ETag`) whether they can be cached by the client to improve performance.

7. **Layered System** — Client cannot tell whether it's connected directly to the server or through intermediaries (load balancers, gateways, proxies).

8. **HATEOAS** (Hypermedia As The Engine Of Application State) — The highest/most mature REST maturity level (Richardson Maturity Model Level 3). Responses include **hyperlinks** to related actions/resources, so clients can dynamically discover available operations without hardcoding URIs.

   ```json
   {
     "id": 5,
     "name": "Wireless Mouse",
     "price": 599.00,
     "_links": {
       "self":   { "href": "/api/products/5", "method": "GET" },
       "update": { "href": "/api/products/5", "method": "PUT" },
       "delete": { "href": "/api/products/5", "method": "DELETE" }
     }
   }
   ```
   > Most real-world "RESTful" APIs (including typical ASP.NET Core Web APIs in this course) operate at **Level 2** (resources + HTTP verbs + status codes) and do **not** implement full HATEOAS — it is mentioned for conceptual/exam completeness.

9. **Standard HTTP Status Codes** — communicate outcome precisely (full table in §9): `200`, `201`, `204`, `400`, `404`, `500`, etc.

### 7.3 Richardson Maturity Model (quick reference)

| Level | Description |
|---|---|
| 0 | Single URI, single HTTP method (e.g., POX/SOAP-style RPC over HTTP) |
| 1 | Multiple URIs (resources), still mostly one HTTP method |
| 2 | Multiple URIs + proper HTTP verbs + proper status codes (**most Web APIs are here**) |
| 3 | Level 2 + HATEOAS (hypermedia-driven) |

[⬆ Back to top](#table-of-contents)

---

## 8. Routing in ASP.NET Core Web API, Minimal API, OpenAPI

### 8.1 Attribute Routing (Web API standard)

Routes are declared directly on controllers and actions using attributes. This is the **default and recommended** approach for Web API controllers.

```csharp
[ApiController]
[Route("api/[controller]")]      // token replaced with "products"
public class ProductsController : ControllerBase
{
    [HttpGet]                          // GET api/products
    public IActionResult GetAll() => Ok();

    [HttpGet("{id:int}")]              // GET api/products/5   (route constraint: int)
    public IActionResult GetById(int id) => Ok();

    [HttpGet("search/{name}")]         // GET api/products/search/mouse
    public IActionResult Search(string name) => Ok();

    [HttpPost]                         // POST api/products
    public IActionResult Create(CreateProductDto dto) => Ok();

    [HttpPut("{id:int}")]              // PUT api/products/5
    public IActionResult Update(int id, UpdateProductDto dto) => Ok();

    [HttpDelete("{id:int}")]           // DELETE api/products/5
    public IActionResult Delete(int id) => Ok();

    [HttpGet]
    [Route("~/api/v2/products")]       // ~ overrides the controller-level prefix entirely
    public IActionResult GetAllV2() => Ok();
}
```

**Common route constraints:**

| Constraint | Example | Meaning |
|---|---|---|
| `int` | `{id:int}` | Must be an integer |
| `guid` | `{id:guid}` | Must be a GUID |
| `alpha` | `{name:alpha}` | Letters only |
| `minlength(n)` | `{code:minlength(3)}` | Minimum string length |
| `range(a,b)` | `{id:range(1,100)}` | Numeric range |
| `required` | `{name:required}` | Must not be empty |

### 8.2 Conventional (Convention-based) Routing

Defined centrally in `Program.cs` (mainly used by MVC apps with Razor views, rarely for pure Web APIs, but exam-relevant to distinguish from attribute routing):

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

**Attribute routing vs Conventional routing:**

| Aspect | Attribute Routing | Conventional Routing |
|---|---|---|
| Defined where | On controller/action via attributes | Centrally in `Program.cs` |
| Precision | Fine-grained, per-action control | Pattern-based, broader |
| Used for | Web API (REST endpoints) | MVC apps (view-based navigation) |
| Required by `[ApiController]`? | Yes (mandatory) | N/A |

### 8.3 Minimal API Routing

Introduced in .NET 6+, Minimal APIs let you define HTTP endpoints directly against the `WebApplication` object, without controller classes — ideal for microservices / lightweight APIs.

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddOpenApi();          // built-in OpenAPI document generator

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();                    // serves /openapi/v1.json
}

// Group related endpoints under a common prefix
var products = app.MapGroup("/api/products").WithTags("Products");

products.MapGet("/", async (IProductService svc) => Results.Ok(await svc.GetAllAsync()))
        .WithName("GetAllProducts")
        .Produces<IEnumerable<ProductDto>>(StatusCodes.Status200OK);

products.MapGet("/{id:int}", async (int id, IProductService svc) =>
{
    var product = await svc.GetByIdAsync(id);
    return product is not null ? Results.Ok(product) : Results.NotFound();
})
.WithName("GetProductById")
.Produces<ProductDto>(StatusCodes.Status200OK)
.Produces(StatusCodes.Status404NotFound);

products.MapPost("/", async (CreateProductDto dto, IProductService svc) =>
{
    var created = await svc.CreateAsync(dto);
    return Results.Created($"/api/products/{created.Id}", created);
})
.WithName("CreateProduct");

products.MapPut("/{id:int}", async (int id, UpdateProductDto dto, IProductService svc) =>
    await svc.UpdateAsync(id, dto) ? Results.NoContent() : Results.NotFound())
    .WithName("UpdateProduct");

products.MapDelete("/{id:int}", async (int id, IProductService svc) =>
    await svc.DeleteAsync(id) ? Results.NoContent() : Results.NotFound())
    .WithName("DeleteProduct");

app.Run();
```

**Minimal API routing features:**
- `app.MapGet/MapPost/MapPut/MapDelete/MapPatch(pattern, handler)` — register endpoints directly.
- `app.MapGroup("/prefix")` — groups endpoints under a common route prefix + shared metadata (tags, filters, auth).
- Route parameters bound automatically by matching names: `(int id, ...) => ...` for `{id}`.
- Route constraints work the same as attribute routing: `{id:int}`, `{id:guid}`.
- `[FromBody]`, `[FromRoute]`, `[FromQuery]`, `[FromServices]`, `[FromHeader]` attributes can be applied explicitly to Minimal API handler parameters too (binding is otherwise inferred: route/path params → `FromRoute`, services registered in DI → `FromServices`, complex types → `FromBody`).

### 8.4 Controller-based vs Minimal API — Comparison

| Aspect | Controller-based (MVC) | Minimal API |
|---|---|---|
| Class structure | Requires a `[ApiController]` class per resource | No class needed; lambda/method endpoints |
| Boilerplate | More (attributes, class, DI in constructor) | Less (concise, functional style) |
| Filters | `ActionFilter`, `ExceptionFilter`, etc. | `IEndpointFilter` |
| Model binding/validation | Automatic via `[ApiController]` + Data Annotations | Must opt-in/validate manually, or use libraries (e.g., `MinimalApis.Extensions`, FluentValidation) |
| Best for | Larger, complex APIs; teams used to MVC | Microservices, small APIs, high-performance scenarios |
| Both support | DI, routing constraints, OpenAPI/Swagger, async/await, status codes | — |

### 8.5 OpenAPI / Swagger Setup

**OpenAPI** is the specification (a JSON/YAML document) describing an API's endpoints, parameters, and responses. **Swagger UI** is an interactive web page to browse/test the API built from that document. Two main tooling approaches exist: the framework's own built-in `Microsoft.AspNetCore.OpenApi` package (document generation only), and the third-party Swashbuckle/NSwag packages (which also bundle a Swagger UI page).

#### Option A — Built-in `Microsoft.AspNetCore.OpenApi` (document generation only — no bundled UI)

```bash
dotnet add package Microsoft.AspNetCore.OpenApi
```

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenApi();        // registers the built-in OpenAPI generator

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();                 // serves /openapi/v1.json (spec only, no UI)
    // Optionally add Swagger UI pointed at the generated doc, or Scalar UI (also built from this same doc):
    // app.MapScalarApiReference();   // requires Scalar.AspNetCore package; serves /scalar/v1
}

app.MapControllers();
app.Run();
```

> The built-in generator produces **OpenAPI 3.1** documents by default. It has no bundled UI out of the box — pair it with **Scalar** (`Scalar.AspNetCore`) or with Swagger UI/ReDoc if an interactive browser page is required.

#### Option B — Swashbuckle (`Swashbuckle.AspNetCore`) — classic/still widely used, includes bundled Swagger UI

```bash
dotnet add package Swashbuckle.AspNetCore
```

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "Products API",
        Version = "v1",
        Description = "Service layer demo for Infosys DSE Foundation"
    });
});

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();                 // serves /swagger/v1/swagger.json
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/swagger/v1/swagger.json", "Products API v1");
    });                                 // serves interactive UI at /swagger
}

app.UseHttpsRedirection();
app.MapControllers();
app.Run();
```

> NSwag (`NSwag.AspNetCore`) is a third alternative with similar capabilities to Swashbuckle (OpenAPI generation + bundled Swagger UI + client-code generation) — less commonly used than Swashbuckle.

**Exam distinction:**

| | Microsoft.AspNetCore.OpenApi | Swashbuckle |
|---|---|---|
| Ships with framework | **Yes, built-in** | No (NuGet package) |
| Includes Swagger UI | No (spec only; add Swagger UI/Scalar separately if needed) | Yes (`UseSwaggerUI`) |
| Endpoint | `/openapi/v1.json` | `/swagger`, `/swagger/v1/swagger.json` |
| Setup calls | `AddOpenApi()` + `MapOpenApi()` | `AddSwaggerGen()` + `UseSwagger()` + `UseSwaggerUI()` |

[⬆ Back to top](#table-of-contents)

---

## 9. HTTP Status Code Reference Table

| Code | Name | Meaning | Typical Use in Web API |
|---|---|---|---|
| **200** | OK | Request succeeded | Successful GET, PUT (if returning body), successful general response |
| **201** | Created | New resource successfully created | Successful POST — accompanied by `Location` header pointing to new resource |
| **204** | No Content | Request succeeded, no body to return | Successful PUT, DELETE, or PATCH with nothing to send back |
| **400** | Bad Request | Client sent invalid data | Failed model validation, malformed JSON, bad query params |
| **401** | Unauthorized | Authentication required/failed | Missing/invalid auth token |
| **403** | Forbidden | Authenticated but not permitted | User lacks required role/claim |
| **404** | Not Found | Resource doesn't exist | GET/PUT/DELETE with non-existent id |
| **405** | Method Not Allowed | Verb not supported on this route | e.g., DELETE on a read-only endpoint |
| **409** | Conflict | Request conflicts with current state | Duplicate unique key, concurrency conflict |
| **422** | Unprocessable Entity | Semantically invalid data (less common; some APIs use 400 instead) | Business-rule validation failure |
| **500** | Internal Server Error | Unhandled exception on server | Unexpected server-side failure |
| **503** | Service Unavailable | Server temporarily overloaded/down | Maintenance, downstream dependency outage |

**Exam focus codes (explicitly listed in syllabus): `200`, `201`, `204`, `400`, `404`, `500`.**

[⬆ Back to top](#table-of-contents)

---

## 10. PATCH vs PUT

| Aspect | PUT | PATCH |
|---|---|---|
| Update type | **Full replacement** of the resource | **Partial update** — only specified fields change |
| Request body | Must contain the **complete** resource representation | Contains **only the fields to change** (or a patch document) |
| Idempotent? | Yes | Not guaranteed (though often implemented idempotently) |
| Common body format | Full DTO/JSON object | Full DTO (simple partial semantics) OR **JSON Patch** (`application/json-patch+json`, RFC 6902) with operations like `replace`, `add`, `remove` |
| Missing fields | Treated as reset to default (since you're replacing everything) | Left untouched |

### 10.1 Example — PUT (full object required)

```json
PUT /api/products/5
{ "name": "Wireless Mouse Pro", "price": 799.00, "stock": 40 }
```

### 10.2 Example — PATCH with JSON Patch document

```csharp
// Requires: Microsoft.AspNetCore.Mvc.NewtonsoftJson package for JsonPatchDocument support
[HttpPatch("{id:int}")]
public async Task<IActionResult> Patch(int id, [FromBody] JsonPatchDocument<Product> patchDoc)
{
    var product = await _productRepository.GetByIdAsync(id);
    if (product is null) return NotFound();

    patchDoc.ApplyTo(product, ModelState);
    if (!ModelState.IsValid) return BadRequest(ModelState);

    await _productRepository.UpdateAsync(product);
    return NoContent();
}
```

```json
PATCH /api/products/5
Content-Type: application/json-patch+json
[
  { "op": "replace", "path": "/price", "value": 699.00 }
]
```

### 10.3 Example — Simple PATCH (partial DTO, no JSON Patch library)

```csharp
public class PatchProductDto
{
    public string? Name { get; set; }
    public decimal? Price { get; set; }
    public int? Stock { get; set; }
}

[HttpPatch("{id:int}")]
public async Task<IActionResult> Patch(int id, [FromBody] PatchProductDto dto)
{
    var product = await _productRepository.GetByIdAsync(id);
    if (product is null) return NotFound();

    if (dto.Name is not null) product.Name = dto.Name;
    if (dto.Price.HasValue) product.Price = dto.Price.Value;
    if (dto.Stock.HasValue) product.Stock = dto.Stock.Value;

    await _productRepository.UpdateAsync(product);
    return NoContent();
}
```

**Minimal API PATCH:**
```csharp
app.MapPatch("/api/products/{id:int}", async (int id, PatchProductDto dto, IProductRepository repo) =>
{
    var product = await repo.GetByIdAsync(id);
    if (product is null) return Results.NotFound();

    if (dto.Name is not null) product.Name = dto.Name;
    if (dto.Price.HasValue) product.Price = dto.Price.Value;

    await repo.UpdateAsync(product);
    return Results.NoContent();
});
```

[⬆ Back to top](#table-of-contents)

---

## 11. Complete Working Example (Controller-based)

Full, compile-ready reference project structure.

```xml
<!-- ===== ProductsApi.csproj ===== -->
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="10.0.*" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.*" />
  </ItemGroup>

</Project>
```

```csharp
// ===== Models/Product.cs =====
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
}

// ===== Data/AppDbContext.cs =====
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
    public DbSet<Product> Products => Set<Product>();
}

// ===== Repositories/IProductRepository.cs & ProductRepository.cs ===== (see Section 2.1)
// ===== Services/IProductService.cs & ProductService.cs =====         (see Section 2.1)

// ===== Controllers/ProductsController.cs =====
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;

    public ProductsController(IProductService productService)
        => _productService = productService;

    [HttpGet]
    public async Task<ActionResult<IEnumerable<ProductDto>>> GetAll()
        => Ok(await _productService.GetAllAsync());

    [HttpGet("{id:int}", Name = nameof(GetById))]
    public async Task<ActionResult<ProductDto>> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        return product is null ? NotFound() : Ok(product);
    }

    [HttpPost]
    public async Task<ActionResult<ProductDto>> Create([FromBody] CreateProductDto dto)
    {
        var created = await _productService.CreateAsync(dto);
        return CreatedAtAction(nameof(GetById), new { id = created.Id }, created);
    }

    [HttpPut("{id:int}")]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateProductDto dto)
    {
        var updated = await _productService.UpdateAsync(id, dto);
        return updated ? NoContent() : NotFound();
    }

    [HttpDelete("{id:int}")]
    public async Task<IActionResult> Delete(int id)
    {
        var deleted = await _productService.DeleteAsync(id);
        return deleted ? NoContent() : NotFound();
    }
}

// ===== Program.cs =====
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(opt =>
    opt.UseInMemoryDatabase("ProductsDb"));   // or UseSqlServer(connectionString) for real DB

builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();

builder.Services.AddControllers();
builder.Services.AddOpenApi();   // built-in OpenAPI generator

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();   // serves /openapi/v1.json (add Swashbuckle for a bundled Swagger UI instead, if preferred)
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

[⬆ Back to top](#table-of-contents)

---

## 12. Complete Working Example (Minimal API)

```csharp
// ===== Program.cs (Minimal API, equivalent to Section 11) =====
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<AppDbContext>(opt => opt.UseInMemoryDatabase("ProductsDb"));
builder.Services.AddScoped<IProductRepository, ProductRepository>();
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddOpenApi();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

var products = app.MapGroup("/api/products").WithTags("Products");

products.MapGet("/", async (IProductService svc) =>
    Results.Ok(await svc.GetAllAsync()))
    .WithName("GetAllProducts");

products.MapGet("/{id:int}", async (int id, IProductService svc) =>
{
    var p = await svc.GetByIdAsync(id);
    return p is not null ? Results.Ok(p) : Results.NotFound();
})
.WithName("GetProductById");

products.MapPost("/", async (CreateProductDto dto, IProductService svc) =>
{
    var created = await svc.CreateAsync(dto);
    return Results.Created($"/api/products/{created.Id}", created);
})
.WithName("CreateProduct");

products.MapPut("/{id:int}", async (int id, UpdateProductDto dto, IProductService svc) =>
    await svc.UpdateAsync(id, dto) ? Results.NoContent() : Results.NotFound())
    .WithName("UpdateProduct");

products.MapDelete("/{id:int}", async (int id, IProductService svc) =>
    await svc.DeleteAsync(id) ? Results.NoContent() : Results.NotFound())
    .WithName("DeleteProduct");

app.Run();
```

[⬆ Back to top](#table-of-contents)

---

## 13. Swagger / OpenAPI Setup Reference

Quick copy-paste reference (see §8.5 for full explanation):

```csharp
// --- Built-in Microsoft.AspNetCore.OpenApi (spec document only, no UI) ---
builder.Services.AddOpenApi();
...
app.MapOpenApi();

// --- Swashbuckle (adds a bundled Swagger UI) ---
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
...
app.UseSwagger();
app.UseSwaggerUI();
```

**Testing via Swagger UI / OpenAPI doc:**
1. Run the app (`dotnet run`).
2. Navigate to `https://localhost:<port>/swagger` (Swashbuckle) or view the raw spec at `/openapi/v1.json` (built-in — add `app.MapScalarApiReference()` with the `Scalar.AspNetCore` package for an interactive `/scalar/v1` UI on top of it).
3. Expand an endpoint, click **Try it out**, fill parameters/body, click **Execute** to see the live HTTP response.

[⬆ Back to top](#table-of-contents)

---

## 14. Likely FA/Exam Questions + Hands-on Exercise Ideas

### Q1. What is a service layer and why is it needed between the controller and repository?
**A:** The service layer encapsulates business logic and validation, decoupling HTTP concerns (controller) from data access (repository/DAL). It enables separation of concerns, easier unit testing (mock interfaces), and reusability of business logic across multiple consumers (API, background jobs, etc.).

### Q2. Differentiate Scoped, Transient, and Singleton DI lifetimes with an example of when each is appropriate.
**A:** Transient = new instance per injection (e.g., lightweight validators); Scoped = one instance per HTTP request (e.g., services/repositories using `DbContext`); Singleton = one instance for the app's lifetime (e.g., in-memory cache, configuration holder). Mixing — e.g., injecting a Scoped service into a Singleton — causes a captive dependency error.

### Q3. Why must `[FromBody]` typically be used (or inferred) for POST/PUT request data in Web API?
**A:** It instructs the model binder to deserialize the HTTP request body (JSON) into the C# parameter object, rather than looking in the route or query string. With `[ApiController]`, this is inferred automatically for complex types, but explicit use improves readability.

### Q4. What status code should a successful DELETE and a successful PUT return, and why?
**A:** Both typically return `204 No Content` because the operation succeeded but there is no new data to send back to the client (client already has/sent the relevant data).

### Q5. Explain the difference between PUT and PATCH with an example.
**A:** PUT replaces the **entire** resource — the client must send all fields, and any omitted field is treated as its default value. PATCH updates **only the specified** fields, leaving others untouched; it may use a JSON Patch document (RFC 6902) with operations like `replace`/`add`/`remove`.

### Q6. List and explain 3 core REST principles.
**A:** (1) Statelessness — server keeps no client session state; each request is self-contained. (2) Resource-based URIs — URIs identify nouns (`/api/products/5`), not verbs. (3) HTTP verbs map to CRUD — GET=read, POST=create, PUT=update, DELETE=delete, each returning appropriate status codes.

### Q7. What is HATEOAS, and is it mandatory for a RESTful API?
**A:** Hypermedia As The Engine Of Application State — responses include links guiding clients to related/available actions, enabling dynamic discovery. It represents Level 3 (highest) of the Richardson Maturity Model but is **not mandatory**; most practical APIs operate at Level 2 (verbs + status codes only).

### Q8. Differentiate attribute routing from conventional routing.
**A:** Attribute routing defines routes directly on controller classes/actions via `[Route]`/`[HttpGet]` etc., giving fine-grained per-action control — this is the standard for Web API and **mandatory** with `[ApiController]`. Conventional routing defines route patterns centrally in `Program.cs` via `MapControllerRoute`, primarily used in traditional MVC apps with view-based navigation.

### Q9. How do Minimal APIs differ from controller-based Web APIs?
**A:** Minimal APIs define endpoints directly on the `WebApplication`/route group object using `MapGet/MapPost/MapPut/MapDelete` with lambda or method handlers — no controller class is required, resulting in less boilerplate. Controller-based APIs use `[ApiController]` classes with attribute-routed action methods and benefit from automatic model validation and richer filter pipelines (Action Filters). Both support DI, routing constraints, async/await, and OpenAPI/Swagger.

### Q10. What's the difference between Swashbuckle and the built-in `Microsoft.AspNetCore.OpenApi` package?
**A:** Swashbuckle (`AddSwaggerGen`/`UseSwagger`/`UseSwaggerUI`) is a third-party NuGet package that generates the OpenAPI document **and** ships an interactive Swagger UI. `Microsoft.AspNetCore.OpenApi` (`AddOpenApi`/`MapOpenApi`) is Microsoft's own built-in generator that produces only the OpenAPI JSON document — no bundled UI (you can add Swagger UI or Scalar separately). Swashbuckle (and NSwag) remain valid, supported choices when a bundled UI is wanted.

### Q11. What happens if validation fails on a POST request in a controller decorated with `[ApiController]`?
**A:** The framework automatically short-circuits the action and returns `400 Bad Request` with a `ValidationProblemDetails` JSON body describing the failed fields, **without executing the action method body** — this is automatic model-state validation triggered by `[ApiController]`.

### Q12. Why should `DbContext`-dependent services never be registered as Singleton?
**A:** `AddDbContext` registers `DbContext` as Scoped by default. A Singleton service that captures a Scoped dependency causes a **captive dependency**, leading to a runtime exception ("Cannot consume scoped service from singleton") and risks sharing a single `DbContext` (not thread-safe) across all requests.

---

### Hands-on Exercise Ideas (for practical/lab assessment)

1. **Build a 3-layer "Books" API**: Create `IBookRepository`/`BookRepository`, `IBookService`/`BookService`, and `BooksController` with full CRUD (GET all, GET by id, POST, PUT, DELETE). Register with appropriate DI lifetimes. Test every endpoint in Postman, capturing each status code (`200`, `201`, `204`, `400`, `404`).
2. **Add validation**: Add Data Annotations to a `CreateBookDto` (`[Required]`, `[Range]`) and verify Postman shows `400 Bad Request` with a validation error body when sending invalid data (e.g., empty title or negative price).
3. **Convert to Minimal API**: Re-implement the same Books API using `MapGroup` + `MapGet/MapPost/MapPut/MapDelete`, and compare code verbosity with the controller-based version.
4. **Implement PATCH**: Add a `PATCH /api/books/{id}` endpoint using a nullable-field partial DTO, and test updating only the `Price` field via Postman without touching `Title`.
5. **Enable Swagger/OpenAPI UI**: Either add Swashbuckle and browse `/swagger`, or use the built-in `Microsoft.AspNetCore.OpenApi` with the `Scalar.AspNetCore` package and browse `/scalar/v1`; use **Try it out**/**Test Request** to execute each CRUD operation directly from the browser instead of Postman.
6. **Experiment with DI lifetimes**: Register a `IRequestIdService` as Singleton vs Scoped vs Transient, inject it into two different places in a single request, and log/print its generated GUID to observe whether the same or different instances are used — demonstrating lifetime differences empirically.
7. **Simulate concurrency/idempotency**: Call the same `PUT` request twice in Postman and confirm identical end-state (idempotent); call `DELETE` twice and observe `204` then `404`.

[⬆ Back to top](#table-of-contents)
