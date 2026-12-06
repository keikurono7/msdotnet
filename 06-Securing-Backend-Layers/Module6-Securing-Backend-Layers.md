# Module 6: Securing the Backend Layers — Complete Study Notes

> Infosys DSE Foundation — Final module before Formative Assessment (FA).
> Covers: Service Layer security (AuthN/AuthZ, CORS, SSL/TLS), Data Access Layer security (connection strings, SQL Injection), and Database security (least privilege, dynamic SQL, certificate-signed procedures, impersonation, cross-database ownership chaining).

---

## Table of Contents

**Day 1 — Securing the Service Layer & Data Access Layer**
1. [Securing the Service Layer – Authentication and Authorization](#1-securing-the-service-layer--authentication-and-authorization)
   - [1.1 Authentication vs Authorization](#11-authentication-vs-authorization)
   - [1.2 ASP.NET Core Identity Basics](#12-aspnet-core-identity-basics)
   - [1.3 JWT Bearer Tokens](#13-jwt-bearer-tokens)
   - [1.4 \[Authorize\] and \[AllowAnonymous\]](#14-authorize-and-allowanonymous)
   - [1.5 Role-based vs Claims-based Authorization](#15-role-based-vs-claims-based-authorization)
2. [Enabling CORS in the Service Layer](#2-enabling-cors-in-the-service-layer)
3. [Working with SSL for Secure Network Communication](#3-working-with-ssl-for-secure-network-communication)
4. [Securing the Data Access Layer – Protecting Connection Strings](#4-securing-the-data-access-layer--protecting-connection-strings)
5. [Understanding and Avoiding SQL Injection in the DAL](#5-understanding-and-avoiding-sql-injection-in-the-dal)

**Day 2 — Securing the Database**
6. [Securing the Database – Introduction](#6-securing-the-database--introduction)
7. [Dynamic SQL Queries](#7-dynamic-sql-queries)
8. [Securing Stored Procedures Using Certificates](#8-securing-stored-procedures-using-certificates)
9. [Impersonation in SQL Server](#9-impersonation-in-sql-server)
10. [Cross Database Ownership Chaining](#10-cross-database-ownership-chaining)

**Exam Prep**
11. [Quick-Reference Comparison Tables](#11-quick-reference-comparison-tables)
12. [Common Pitfalls — Master List](#12-common-pitfalls--master-list)
13. [Likely FA / Exam Questions — Model Answers](#13-likely-fa--exam-questions--model-answers)

---

# DAY 1

## 1. Securing the Service Layer – Authentication and Authorization

### 1.1 Authentication vs Authorization

| Aspect | **Authentication (AuthN)** | **Authorization (AuthZ)** |
|---|---|---|
| Question answered | "Who are you?" | "What are you allowed to do?" |
| Occurs | Always **first** | Always **after** authentication |
| Verifies | Identity (credentials — username/password, token, certificate) | Permissions/rights (roles, claims, policies) |
| ASP.NET Core middleware | `app.UseAuthentication()` | `app.UseAuthorization()` |
| HTTP status on failure | `401 Unauthorized` | `403 Forbidden` |
| Example | Logging in with username/password; validating a JWT signature | Checking if the logged-in user has the "Admin" role to delete a record |
| Attribute | N/A (handled by middleware/handshake) | `[Authorize]`, `[Authorize(Roles="Admin")]`, `[Authorize(Policy="...")]` |

**Key pitfall:** Middleware order matters. `UseAuthentication()` **must** be registered **before** `UseAuthorization()` in the pipeline, and both must come after `UseRouting()` and before `MapControllers()`/endpoint mapping. If reversed, authorization checks run with no authenticated user, causing unexpected 401s.

```csharp
// Program.cs — correct middleware order
app.UseRouting();
app.UseCors("MyPolicy");
app.UseHttpsRedirection();
app.UseAuthentication();   // MUST come before UseAuthorization
app.UseAuthorization();
app.MapControllers();
```

### 1.2 ASP.NET Core Identity Basics

**ASP.NET Core Identity** is a membership system that adds login, user management (users, passwords, roles, claims, tokens, external logins, two-factor auth) to an ASP.NET Core app. It stores users/roles in a database (usually via EF Core) using tables like `AspNetUsers`, `AspNetRoles`, `AspNetUserRoles`, `AspNetUserClaims`, etc.

Core building blocks:
- `IdentityUser` — default user model (can be extended: `public class AppUser : IdentityUser { ... }`)
- `IdentityRole` — default role model
- `UserManager<TUser>` — create/update/delete users, manage passwords, roles, claims
- `SignInManager<TUser>` — handles sign-in/sign-out, password verification, lockout
- `RoleManager<TRole>` — manage roles

```csharp
// Program.cs — registering Identity with EF Core
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

builder.Services.AddIdentity<IdentityUser, IdentityRole>(options =>
{
    options.Password.RequiredLength = 8;
    options.Password.RequireNonAlphanumeric = true;
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.User.RequireUniqueEmail = true;
})
.AddEntityFrameworkStores<AppDbContext>()
.AddDefaultTokenProviders();
```

```csharp
// Creating a user and assigning a role
var user = new IdentityUser { UserName = "jdoe", Email = "jdoe@example.com" };
var result = await _userManager.CreateAsync(user, "P@ssw0rd!23");
if (result.Succeeded)
{
    await _userManager.AddToRoleAsync(user, "Admin");
}
```

> In **Web API** scenarios, ASP.NET Core Identity is typically used **only** for user/role storage and password management; the actual request authentication is performed via **JWT Bearer tokens** (not cookies), because APIs are stateless.

> **📌 .NET 10 update — Passkeys (WebAuthn) as a modern alternative to passwords:** Starting with **.NET 10**, ASP.NET Core Identity ships **built-in support for passkey registration and sign-in** based on the W3C **Web Authentication API (WebAuthn)**/FIDO2 standards (`SignInManager<TUser>.PasskeySignInAsync(...)`, `IPasskeyHandler<TUser>`, `IdentityPasskeyOptions`). Passkeys use public-key cryptography — the private key never leaves the user's device (platform authenticator such as Windows Hello/Touch ID, or a security key), so the server only ever stores a public key, eliminating password-database breach risk and resisting phishing. Supported scenarios include adding a passkey to an existing password-based account, fully passwordless account creation, and passwordless sign-in. As of .NET 10 this is **scoped to Identity authentication scenarios** (not a general-purpose WebAuthn library), has no attestation validation by default, is not a second factor (2FA), and only the **Blazor Web App** project template wires it up out of the box for other project types you configure it manually. **This is an optional, additive capability** — it does **not** replace JWT Bearer auth for Web APIs or cookie-based Identity sign-in covered in this module; passkeys are primarily relevant to browser-based (Razor Pages/MVC/Blazor) sign-in UIs, while stateless Web APIs still rely on JWT Bearer tokens as described in Section 1.3 below.

### 1.3 JWT Bearer Tokens

A **JWT (JSON Web Token)** is a compact, URL-safe, self-contained token consisting of three Base64Url-encoded parts separated by dots:

```
header.payload.signature
```

- **Header** — algorithm (`alg`, e.g. `HS256`) and token type (`typ: JWT`)
- **Payload (claims)** — user data: `sub`, `name`, `role`, `exp` (expiry), custom claims
- **Signature** — `HMACSHA256(base64(header) + "." + base64(payload), secretKey)` — ensures the token hasn't been tampered with.

JWTs are **stateless** — the server does not need to store session data; it just validates the signature and claims on every request. This makes JWT ideal for distributed/microservice APIs.

**Step 1 — Configure JWT Bearer authentication in `Program.cs`:**

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using System.Text;

var builder = WebApplication.CreateBuilder(args);

var jwtSettings = builder.Configuration.GetSection("Jwt");
var secretKey = jwtSettings["Key"]!;

builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.RequireHttpsMetadata = true;   // true in production
    options.SaveToken = true;
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = jwtSettings["Issuer"],
        ValidAudience = jwtSettings["Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secretKey)),
        ClockSkew = TimeSpan.Zero   // no grace period on expiry
    };
});

builder.Services.AddAuthorization();

var app = builder.Build();

app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

`appsettings.json`:
```json
{
  "Jwt": {
    "Issuer": "MyApiApp",
    "Audience": "MyApiAppUsers",
    "Key": "ThisIsASecretKeyForJwtTokenGeneration123!"
  }
}
```

**Step 2 — Generate (issue) a token after successful login:**

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using Microsoft.IdentityModel.Tokens;
using System.Text;

public string GenerateJwtToken(IdentityUser user, IList<string> roles)
{
    var claims = new List<Claim>
    {
        new Claim(JwtRegisteredClaimNames.Sub, user.Id),
        new Claim(JwtRegisteredClaimNames.Email, user.Email ?? string.Empty),
        new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
    };
    claims.AddRange(roles.Select(role => new Claim(ClaimTypes.Role, role)));

    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Key"]!));
    var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

    var token = new JwtSecurityToken(
        issuer: _config["Jwt:Issuer"],
        audience: _config["Jwt:Audience"],
        claims: claims,
        expires: DateTime.UtcNow.AddHours(1),
        signingCredentials: creds);

    return new JwtSecurityTokenHandler().WriteToken(token);
}
```

A client calls this once at login and then sends the token on every subsequent request:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**Common pitfalls:**
- Storing the signing key in `appsettings.json` in source control (should use User Secrets / environment variables / Key Vault — see Section 4).
- Forgetting `ValidateLifetime = true` → expired tokens accepted forever.
- Using a weak/short secret key with `HmacSha256` (minimum ~128-bit/16-byte key; longer is safer).
- Not setting `RequireHttpsMetadata = true` in production (token could be sent over plain HTTP).
- Confusing JWT (stateless, scalable, cannot be revoked easily before expiry) with session cookies (stateful, revocable server-side).

### 1.4 [Authorize] and [AllowAnonymous]

`[Authorize]` restricts access to an action/controller to authenticated (and optionally authorized) users. `[AllowAnonymous]` overrides `[Authorize]` on a specific action, allowing anonymous access even if the controller is decorated with `[Authorize]`.

```csharp
[ApiController]
[Route("api/[controller]")]
[Authorize]                                   // every action requires auth by default
public class ProductsController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]                          // overrides class-level [Authorize]
    public IActionResult GetPublicCatalog() => Ok(_products);

    [HttpPost]
    [Authorize(Roles = "Admin,Manager")]      // role-based
    public IActionResult Create(ProductDto dto) => Ok();

    [HttpDelete("{id}")]
    [Authorize(Policy = "CanDeleteProduct")]  // policy/claims-based
    public IActionResult Delete(int id) => Ok();
}
```

Without any attribute on an action, and no global authorization filter, the action is accessible to anonymous users by default. `[Authorize]` can be applied at: **action level**, **controller level**, or **globally** (via `MapControllers().RequireAuthorization()` or a global filter in `AddControllers(options => options.Filters.Add(new AuthorizeFilter()))`).

### 1.5 Role-based vs Claims-based Authorization

| Aspect | **Role-based Authorization** | **Claims-based Authorization** |
|---|---|---|
| Basis | User's membership in a named **role** (e.g., "Admin") | Arbitrary **claim** (key-value pair) issued to the user, e.g. `Department=HR`, `CanEditInvoice=true` |
| Granularity | Coarse-grained | Fine-grained |
| Attribute syntax | `[Authorize(Roles = "Admin,Manager")]` (comma = OR) | `[Authorize(Policy = "HRDeptOnly")]` with a policy defined against a claim |
| Flexibility | Limited to predefined roles | Highly flexible — any custom claim/condition |
| Setup | Roles stored in `AspNetRoles`/`AspNetUserRoles`; checked via `User.IsInRole("Admin")` | Claims attached to `ClaimsPrincipal`; checked via policies and requirement handlers |
| A role **is** internally | Just a special claim of type `ClaimTypes.Role` | — |

**Role-based example:**
```csharp
[Authorize(Roles = "Admin")]
public IActionResult AdminOnly() => Ok();
```

**Claims-based example (policy configuration + usage):**
```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("HRDeptOnly", policy =>
        policy.RequireClaim("Department", "HR"));

    options.AddPolicy("MinimumAge18", policy =>
        policy.RequireAssertion(context =>
            context.User.HasClaim(c => c.Type == "Age")
            && int.Parse(context.User.FindFirst("Age")!.Value) >= 18));
});
```
```csharp
[Authorize(Policy = "HRDeptOnly")]
public IActionResult HrRecords() => Ok();
```

> Role-based authorization is a **subset** of claims-based authorization — a role is simply a claim with type `ClaimTypes.Role`. Policies offer more power because they can combine multiple claims and arbitrary logic (`RequireAssertion`, custom `IAuthorizationRequirement` + `AuthorizationHandler<T>`).

---

## 2. Enabling CORS in the Service Layer

**Same-Origin Policy (SOP)** is a browser security mechanism that restricts a web page from making requests to a domain **different** from the one that served the page, unless explicitly permitted. Two origins are the "same" only if **scheme + host + port** all match exactly.

**CORS (Cross-Origin Resource Sharing)** is a W3C/HTTP spec that allows servers to *relax* SOP in a controlled way by sending specific response headers (`Access-Control-Allow-Origin`, etc.) telling the browser which cross-origin requests are permitted. CORS is enforced by the **browser**, not the server — the server simply advertises what's allowed.

**Preflight requests:** For "non-simple" requests (methods other than GET/HEAD/POST, custom headers, or `Content-Type` other than `application/x-www-form-urlencoded`/`multipart/form-data`/`text/plain`), the browser automatically sends an `OPTIONS` request first (the **preflight**) with `Access-Control-Request-Method` and `Access-Control-Request-Headers`. The server must respond with matching `Access-Control-Allow-*` headers before the browser sends the actual request.

**Setup in ASP.NET Core (`Program.cs`):**

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowSpecificOrigins", policy =>
    {
        policy.WithOrigins("https://www.myapp.com", "https://admin.myapp.com")
              .WithMethods("GET", "POST", "PUT", "DELETE")
              .WithHeaders("Content-Type", "Authorization")
              .AllowCredentials();      // allow cookies/auth headers cross-origin
    });

    options.AddPolicy("AllowAll", policy =>
    {
        policy.AllowAnyOrigin()
              .AllowAnyMethod()
              .AllowAnyHeader();
        // Note: AllowAnyOrigin() CANNOT be combined with AllowCredentials()
    });
});

var app = builder.Build();

app.UseRouting();
app.UseCors("AllowSpecificOrigins");   // must be called AFTER UseRouting(),
                                        // BEFORE UseAuthorization() and endpoint mapping
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

Applying CORS to a specific controller/action instead of globally:
```csharp
[EnableCors("AllowSpecificOrigins")]
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase { }

[DisableCors]   // opt a single action out of CORS
[HttpGet("internal")]
public IActionResult InternalOnly() => Ok();
```

| `AllowAnyOrigin()` | Specific Origins (`WithOrigins(...)`) |
|---|---|
| Accepts requests from **any** domain | Accepts requests only from the explicitly listed domain(s) |
| Cannot be combined with `AllowCredentials()` (browsers block this combination — wildcard `*` + credentials is a security hole) | Can be safely combined with `AllowCredentials()` |
| Convenient for public, anonymous APIs (e.g., open data APIs) | Required for APIs that use cookies/auth and must restrict trusted front-ends |
| Higher security risk (any malicious site can call your API from a victim's browser) | Safer — reduces CSRF/data-leak attack surface |

**Common pitfalls:**
- Calling `UseCors()` **after** `UseAuthorization()`/`MapControllers()` — CORS headers won't be applied correctly, or preflight requests fail with 401/404 before CORS middleware runs.
- Using `AllowAnyOrigin()` together with `AllowCredentials()` — ASP.NET Core throws an `InvalidOperationException` at runtime.
- Forgetting that CORS does **not** protect your API from server-to-server or non-browser calls (Postman, curl) — it is purely a **browser-enforced** policy.
- Assuming CORS is a replacement for authentication/authorization — it is not; it only controls which origins the browser allows to read the response.

---

## 3. Working with SSL for Secure Network Communication

**TLS (Transport Layer Security)** — the modern cryptographic protocol that encrypts data in transit between client and server (SSL is its deprecated predecessor; the terms are used interchangeably in casual speech, but production systems use TLS 1.2/1.3, not SSL 2.0/3.0, which are insecure/broken). **HTTPS** = HTTP over TLS.

**How it works (simplified TLS handshake):**
1. Client connects; server presents its **digital certificate** (contains server's public key, issued/signed by a trusted **Certificate Authority – CA**).
2. Client validates the certificate (trusted CA, not expired, hostname matches).
3. Client and server negotiate a shared **symmetric session key** (using asymmetric crypto during the handshake).
4. All further communication is encrypted with the fast symmetric key — ensuring **confidentiality**, **integrity**, and **server authenticity**.

**Enforcing HTTPS in ASP.NET Core:**

```csharp
var builder = WebApplication.CreateBuilder(args);

// Optional: customize HSTS settings (only affects non-dev environments by default)
builder.Services.AddHsts(options =>
{
    options.Preload = true;
    options.IncludeSubDomains = true;
    options.MaxAge = TimeSpan.FromDays(60);
});

var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();                      // sends Strict-Transport-Security header
}

app.UseHttpsRedirection();              // 307/308 redirect from http:// to https://
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

**`UseHttpsRedirection()`** — middleware that automatically redirects any plain HTTP request to the HTTPS equivalent (status code 307 Temporary Redirect by default).

**HSTS (HTTP Strict Transport Security)** — `UseHsts()` adds a `Strict-Transport-Security` response header instructing browsers to **only** ever contact the site over HTTPS for a specified duration (`max-age`), even if the user types `http://` or clicks an `http://` link. This protects against SSL-stripping man-in-the-middle attacks. HSTS should **not** be enabled in Development (localhost certs aren't trusted) — Microsoft recommends enabling it only in Staging/Production.

**Configuring Kestrel for HTTPS** (`appsettings.json` or code):

```json
{
  "Kestrel": {
    "Endpoints": {
      "Https": {
        "Url": "https://localhost:5001",
        "Certificate": {
          "Path": "certs/mycert.pfx",
          "Password": "CertPassword123!"
        }
      }
    }
  }
}
```

```csharp
// Or configure Kestrel directly in Program.cs
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.UseHttps("certs/mycert.pfx", "CertPassword123!");
    });
});
```

For local development, ASP.NET Core ships the **dev-cert** tool:
```bash
dotnet dev-certs https --trust
```
This generates and trusts a self-signed localhost certificate so `https://localhost` works without browser warnings during development.

**Common pitfalls:**
- Enabling `UseHsts()` in Development → browsers cache the HSTS policy and can lock you out of plain-HTTP localhost testing for the `max-age` duration.
- Forgetting `app.UseHttpsRedirection()` → app silently continues to serve over HTTP.
- Using a self-signed certificate in production (triggers browser warnings; use a CA-issued cert, e.g., via Let's Encrypt).
- Confusing "SSL/TLS" (transport encryption) with "hashing passwords" (application-level) — they solve different problems.

---

## 4. Securing the Data Access Layer – Protecting Connection Strings

Storing a connection string (with username/password or a cloud access key) in **`appsettings.json`** in plain text is risky because:
- The file is usually **checked into source control** (git) — credentials leak to every contributor and the full git history.
- Anyone with file-system or repo access, or who obtains a build artifact, can read it.
- It becomes very hard to rotate secrets or use different credentials per developer/environment.

### 4.1 User Secrets (Development time)

The **Secret Manager (User Secrets)** tool stores configuration values **outside the project directory** (in `%APPDATA%\Microsoft\UserSecrets\<UserSecretsId>\secrets.json` on Windows), so secrets never get committed to source control. It's intended for **local development only**, never for production.

```bash
# Initialize user secrets for the project (adds a UserSecretsId to the .csproj)
dotnet user-secrets init

# Set a secret
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=.;Database=Sales;User Id=sa;Password=Str0ngP@ss;"

# List all secrets
dotnet user-secrets list

# Remove a secret
dotnet user-secrets remove "ConnectionStrings:DefaultConnection"

# Clear all secrets
dotnet user-secrets clear
```

Generated `.csproj` entry:
```xml
<PropertyGroup>
  <UserSecretsId>aspnet-MyApp-11111111-2222-3333-4444-555555555555</UserSecretsId>
</PropertyGroup>
```

`Program.cs` — User Secrets are automatically added to the configuration pipeline when `builder.Environment.IsDevelopment()` in the WebApplication builder (via `AddUserSecrets<T>()` loaded implicitly for `Development` environment, or explicitly):
```csharp
if (builder.Environment.IsDevelopment())
{
    builder.Configuration.AddUserSecrets<Program>();
}
```
No code change is needed to *read* it — `builder.Configuration.GetConnectionString("DefaultConnection")` transparently picks up the User Secrets value because configuration providers are layered (later providers override earlier ones).

### 4.2 Environment Variables (Deployment time)

For staging/production, store secrets as **environment variables** on the host/container, which the Configuration API reads automatically (`AddEnvironmentVariables()` is included by default in `WebApplication.CreateBuilder`).

```bash
# Windows PowerShell
$env:ConnectionStrings__DefaultConnection = "Server=prodsql;Database=Sales;User Id=svc;Password=***;"

# Linux / CI pipeline
export ConnectionStrings__DefaultConnection="Server=prodsql;Database=Sales;User Id=svc;Password=***;"
```
Note the **double underscore (`__`)** — it is the cross-platform equivalent of the `:` section-nesting separator used in `appsettings.json` because `:` isn't valid in many shells'/OS's env-var names.

### 4.3 Azure Key Vault (Production, enterprise-grade)

**Azure Key Vault** is a cloud service for securely storing and tightly controlling access to secrets, keys, and certificates, with built-in auditing, access policies/RBAC, and automatic secret rotation support. ASP.NET Core integrates it as a configuration provider:

```csharp
builder.Configuration.AddAzureKeyVault(
    new Uri($"https://{keyVaultName}.vault.azure.net/"),
    new DefaultAzureCredential());
```
The app authenticates via **Managed Identity** (no secrets stored in the app itself), and secrets are pulled at startup/runtime and merged into `IConfiguration` like any other provider.

| Approach | Where secrets live | When used | Committed to source control? |
|---|---|---|---|
| `appsettings.json` plain text | Project source file | ❌ Anti-pattern | Yes (risk!) |
| User Secrets | Local user profile, outside project | Local development | No |
| Environment Variables | OS/container/CI environment | Deployment (staging/prod) | No |
| Azure Key Vault | Managed cloud vault | Production / enterprise | No (referenced only) |

**Common pitfalls:**
- Committing a connection string with real credentials to git "temporarily" (it remains in history forever unless history is rewritten).
- Using User Secrets in production (it's unencrypted JSON on disk — fine for dev isolation, not for prod hardening).
- Hardcoding secrets in code (`const string ConnStr = "..."`) — worse than `appsettings.json`.
- Not rotating credentials after a suspected leak.

---

## 5. Understanding and Avoiding SQL Injection in the DAL

**SQL Injection (SQLi)** is an attack where untrusted user input is concatenated directly into a SQL query string, allowing an attacker to alter the query's logic/structure — potentially bypassing authentication, reading/modifying/deleting unauthorized data, or executing admin operations.

### 5.1 Vulnerable Code Example (string concatenation)

```csharp
// VULNERABLE — DO NOT DO THIS
public DataTable GetUserByName(string userName)
{
    string query = "SELECT * FROM Users WHERE UserName = '" + userName + "'";
    using var conn = new SqlConnection(connectionString);
    using var cmd = new SqlCommand(query, conn);
    conn.Open();
    var reader = cmd.ExecuteReader();
    var dt = new DataTable();
    dt.Load(reader);
    return dt;
}
```

If an attacker supplies:
```
userName = "' OR '1'='1"
```
the resulting query becomes:
```sql
SELECT * FROM Users WHERE UserName = '' OR '1'='1'
```
which returns **every row** in the `Users` table (classic authentication bypass). A more destructive payload:
```
userName = "'; DROP TABLE Users; --"
```
produces:
```sql
SELECT * FROM Users WHERE UserName = ''; DROP TABLE Users; --'
```
which deletes the entire `Users` table (the `--` comments out the trailing quote so the statement is syntactically valid).

### 5.2 Safe Code — Parameterized Queries

```csharp
// SAFE — parameterized query
public DataTable GetUserByName(string userName)
{
    string query = "SELECT * FROM Users WHERE UserName = @UserName";
    using var conn = new SqlConnection(connectionString);
    using var cmd = new SqlCommand(query, conn);
    cmd.Parameters.Add("@UserName", SqlDbType.NVarChar, 100).Value = userName;
    conn.Open();
    var reader = cmd.ExecuteReader();
    var dt = new DataTable();
    dt.Load(reader);
    return dt;
}
```

Because the parameter value is sent to SQL Server **separately** from the query text (not textually substituted), the database engine treats `@UserName` strictly as a **data value**, never as executable SQL — the `' OR '1'='1` payload is simply matched literally against the `UserName` column and (almost certainly) returns zero rows.

| Vulnerable (string concatenation) | Safe (parameterized query) |
|---|---|
| `"...WHERE UserName='" + userName + "'"` | `"...WHERE UserName=@UserName"` + `cmd.Parameters.Add(...)` |
| User input becomes part of the **SQL syntax** | User input is always treated as **data**, never syntax |
| Vulnerable to injection | Immune to classic SQL injection |
| Query plan not reused | Query plan can be cached/reused (performance benefit too) |

### 5.3 Stored Procedures (with parameters)

Stored procedures help **when called with parameters** (not when they internally concatenate strings — see Dynamic SQL, Section 7):

```sql
CREATE PROCEDURE dbo.GetUserByName
    @UserName NVARCHAR(100)
AS
BEGIN
    SELECT * FROM Users WHERE UserName = @UserName;
END
```
```csharp
using var cmd = new SqlCommand("dbo.GetUserByName", conn) { CommandType = CommandType.StoredProcedure };
cmd.Parameters.Add("@UserName", SqlDbType.NVarChar, 100).Value = userName;
```
This is safe for the same reason as parameterized ad-hoc queries. **Caution:** a stored procedure that builds dynamic SQL internally via string concatenation (e.g., `EXEC('SELECT * FROM Users WHERE UserName=''' + @UserName + '''')`) is **still vulnerable** — stored procedures are not automatically safe.

### 5.4 ORM Protections (Entity Framework Core / LINQ)

ORMs like EF Core parameterize generated SQL automatically when using LINQ or method syntax:

```csharp
// SAFE — EF Core LINQ auto-parameterizes
var user = await _context.Users
    .FirstOrDefaultAsync(u => u.UserName == userName);
```

```csharp
// SAFE — FromSqlInterpolated auto-parameterizes interpolated values
var users = await _context.Users
    .FromSqlInterpolated($"SELECT * FROM Users WHERE UserName = {userName}")
    .ToListAsync();
```

```csharp
// VULNERABLE even with EF Core — FromSqlRaw with string concatenation
var users = await _context.Users
    .FromSqlRaw("SELECT * FROM Users WHERE UserName = '" + userName + "'")
    .ToListAsync();   // DO NOT DO THIS

// SAFE — FromSqlRaw WITH parameters
var users = await _context.Users
    .FromSqlRaw("SELECT * FROM Users WHERE UserName = {0}", userName)
    .ToListAsync();
```

> **Rule of thumb:** EF Core protects you automatically with LINQ and `FromSqlInterpolated`/parameterized `FromSqlRaw`. It does **not** protect you if you manually concatenate strings into `FromSqlRaw`, `ExecuteSqlRaw`, or raw ADO.NET commands.

### 5.5 Input Validation (defense in depth)

Input validation is a **secondary** layer — never a substitute for parameterization:
- Whitelist allowed characters/format (e.g., regex for alphanumeric usernames).
- Enforce expected data types/length (`[StringLength]`, `[RegularExpression]` data annotations).
- Reject or encode suspicious characters (`'`, `--`, `;`, `/* */`) as an extra layer, especially for dynamic SQL identifiers that can't be parameterized (e.g., table/column names).
- Apply the **principle of least privilege** on the DB login used by the app (see Section 6) so even a successful injection has minimal blast radius.

**Common pitfalls:**
- Believing stored procedures are inherently safe (they are safe only if they use parameters, not internal concatenation).
- Using `FromSqlRaw`/`ExecuteSqlRaw` with interpolated/concatenated strings instead of parameter placeholders.
- Relying on input validation/blacklisting alone instead of parameterized queries.
- Building dynamic `ORDER BY`/table names via parameters — parameters cannot represent identifiers; must use validated whitelists instead (see Section 7).
- Not escaping/parameterizing in LIKE clauses (wildcard injection) — use parameters even for LIKE: `WHERE Name LIKE @Pattern` with `@Pattern = "%" + input + "%"`.

---

# DAY 2

## 6. Securing the Database – Introduction

### Principle of Least Privilege (PoLP)

Every database login/user/application account should be granted **only the minimum permissions** necessary to perform its required function — nothing more. Practical application:
- The application's SQL login should **not** be `sa` or a member of `sysadmin`/`db_owner` in production.
- Grant `SELECT`/`INSERT`/`UPDATE`/`EXECUTE` only on the specific tables/procedures the app needs.
- Use separate logins for read-only reporting vs. read-write application workloads.
- Revisit and remove unused/excess permissions periodically (permission creep).

Benefits: limits the damage from a compromised account or a successful SQL injection; satisfies compliance/audit requirements; makes accidental data corruption less likely.

### Database Roles and Permissions

SQL Server ships **fixed server roles** (e.g., `sysadmin`, `securityadmin`, `public`) and **fixed database roles** (e.g., `db_owner`, `db_datareader`, `db_datawriter`, `db_ddladmin`, `db_denydatawriter`, `db_denydatareader`), plus support for **custom (user-defined) database roles** that group permissions logically.

```sql
-- Create a custom database role
CREATE ROLE AppReadOnlyRole;

-- Grant permissions to the role (not to individual users)
GRANT SELECT ON SCHEMA::dbo TO AppReadOnlyRole;

-- Add a database user to the role
ALTER ROLE AppReadOnlyRole ADD MEMBER AppReadOnlyUser;

-- Use a built-in fixed database role
ALTER ROLE db_datareader ADD MEMBER ReportingUser;
```

### GRANT / DENY / REVOKE

| Statement | Effect | Notes |
|---|---|---|
| `GRANT` | Gives a permission to a user/role | Additive |
| `DENY` | Explicitly **blocks** a permission, even if granted elsewhere | **DENY always wins** over GRANT (highest precedence) |
| `REVOKE` | **Removes** a previously granted or denied permission (returns to "not specified" state) | Not the same as DENY — REVOKE just clears any prior GRANT/DENY; permission could still be inherited from a role |

```sql
-- GRANT: allow SELECT on the Employees table
GRANT SELECT ON dbo.Employees TO AppUser;

-- DENY: explicitly block DELETE, overriding any role membership that grants it
DENY DELETE ON dbo.Employees TO AppUser;

-- REVOKE: remove the previously granted SELECT permission (back to undefined)
REVOKE SELECT ON dbo.Employees FROM AppUser;

-- REVOKE can also remove a DENY
REVOKE DELETE ON dbo.Employees FROM AppUser;
```

**Precedence rule:** If a user is denied a permission directly or through **any** role membership, the DENY takes effect regardless of any GRANT from another role — **DENY is the strongest, cumulative, and cannot be overridden by a GRANT**.

---

## 7. Dynamic SQL Queries

**Dynamic SQL** means the full text of a SQL statement is built/assembled at runtime (as a string) and then executed, rather than using a static, pre-written query. It's sometimes necessary — e.g., when the table name, column name, or sort order must be decided at runtime (something parameters cannot represent, since parameters only substitute **values**, not identifiers).

### Risk: Building dynamic SQL via string concatenation

```sql
-- VULNERABLE — building dynamic SQL via concatenation
DECLARE @UserName NVARCHAR(100) = N''' OR 1=1 --';
DECLARE @SQL NVARCHAR(MAX);

SET @SQL = N'SELECT * FROM Users WHERE UserName = ''' + @UserName + N'''';
EXEC (@SQL);
-- Resulting statement executed: SELECT * FROM Users WHERE UserName = '' OR 1=1 --'
-- Returns ALL rows — classic SQL injection, now baked into T-SQL itself.
```

### Safe approach: `sp_executesql` with parameters

`sp_executesql` executes a dynamic SQL string **but accepts strongly-typed parameters**, just like a parameterized ADO.NET command — values are passed out-of-band from the query text, so they can never alter the query's structure. It also allows SQL Server to **cache/reuse the query execution plan** (a real performance advantage over `EXEC(string)`).

```sql
-- SAFE — sp_executesql with parameters
DECLARE @UserName NVARCHAR(100) = N''' OR 1=1 --';   -- same malicious-looking input
DECLARE @SQL NVARCHAR(MAX) = N'SELECT * FROM Users WHERE UserName = @UserName';

EXEC sp_executesql
    @SQL,
    N'@UserName NVARCHAR(100)',
    @UserName = @UserName;
-- The input is treated purely as data; it matches no real username and returns 0 rows.
```

For dynamic **identifiers** (table/column names) that truly must vary, parameters cannot help — instead, validate against a **whitelist** and use `QUOTENAME()` to safely escape the identifier:

```sql
DECLARE @TableName SYSNAME = N'Employees';   -- validate against an allow-list first!
DECLARE @SQL NVARCHAR(MAX) =
    N'SELECT * FROM ' + QUOTENAME(@TableName) + N' WHERE DepartmentId = @DeptId';

EXEC sp_executesql @SQL, N'@DeptId INT', @DeptId = 10;
```

| `EXEC(string concatenation)` | `sp_executesql` with parameters |
|---|---|
| Values embedded directly into SQL text | Values passed as separate typed parameters |
| Vulnerable to SQL injection | Resistant to SQL injection (for data values) |
| New execution plan compiled every call (no reuse) | Execution plan can be cached and reused → better performance |
| No type safety on inputs | Strong typing enforced on parameters |

**Common pitfalls:**
- Using `EXEC(@sql)` with user input concatenated anywhere in `@sql`.
- Assuming `sp_executesql` is automatically safe even if the *query text itself* (not just the parameter value) is still built by concatenating user input into identifiers/keywords.
- Forgetting that identifiers (table/column names, `ORDER BY` direction `ASC`/`DESC`) **cannot** be parameterized — they require whitelisting/`QUOTENAME`.

---

## 8. Securing Stored Procedures Using Certificates

### Concept: Ownership Chaining recap

Normally, if a stored procedure and the underlying table it accesses have the **same owner**, SQL Server skips permission checks on the underlying table for users who have `EXECUTE` permission on the procedure (this is an "ownership chain"). But sometimes you can't rely on ownership chaining (e.g., cross-database, or dynamic SQL breaks the chain) and you don't want to grant the end user direct table permissions. **Certificate signing** solves this.

### Module Signing with a Certificate

You can **sign** a stored procedure (a "module") with a certificate. SQL Server then creates an internal mapping from that certificate to its own database user/login, and you grant **permissions to that certificate-mapped user** (not to the real end user). When the signed procedure executes, SQL Server temporarily adds the certificate-user's permissions to the caller's context **for the duration of that module's execution only** — without using `EXECUTE AS` and without ever exposing the underlying table permissions directly to the end user. This also preserves a full **audit trail** of the real caller (unlike `EXECUTE AS`, which switches the entire context).

**Full T-SQL walkthrough (verified against Microsoft Learn):**

```sql
-- Step 1: Create a login/user with NO direct rights to base tables
CREATE LOGIN TestCreditRatingUser WITH PASSWORD = 'ASDECd2439587y';
GO
CREATE USER TestCreditRatingUser FOR LOGIN TestCreditRatingUser;
GO

-- Step 2: Create a database certificate
CREATE CERTIFICATE TestCreditRatingCer
    ENCRYPTION BY PASSWORD = 'pGFD4bb925DGvbd2439587y'
    WITH SUBJECT = 'Credit Rating Records Access',
    EXPIRY_DATE = '12/31/2030';
GO

-- Step 3: Create the stored procedure that accesses a restricted table
CREATE PROCEDURE TestCreditRatingSP
AS
BEGIN
    SELECT AccountNumber, Name, CreditRating
    FROM Purchasing.Vendor
    WHERE CreditRating = 1;
END
GO

-- Step 4: Sign the stored procedure with the certificate
ADD SIGNATURE TO TestCreditRatingSP
    BY CERTIFICATE TestCreditRatingCer
    WITH PASSWORD = 'pGFD4bb925DGvbd2439587y';
GO

-- Step 5: Create a database user mapped FROM the certificate
-- (this user has no login and cannot be used to connect directly)
CREATE USER TestCreditRatingCertificateAccount
    FROM CERTIFICATE TestCreditRatingCer;
GO

-- Step 6: Grant the certificate-user rights on the base table AND the procedure
GRANT SELECT ON Purchasing.Vendor TO TestCreditRatingCertificateAccount;
GO
GRANT EXECUTE ON TestCreditRatingSP TO TestCreditRatingCertificateAccount;
GO

-- Step 7: Grant the REAL end user only EXECUTE on the procedure (no table rights!)
GRANT EXECUTE ON TestCreditRatingSP TO TestCreditRatingUser;
GO

-- Step 8: Test as the end user — they can run the SP and get results,
-- even though they have zero direct permission on Purchasing.Vendor
EXECUTE AS LOGIN = 'TestCreditRatingUser';
GO
EXEC TestCreditRatingSP;     -- succeeds, borrowing the certificate-user's SELECT rights
GO
REVERT;
GO
```

**Key points:**
- `ADD SIGNATURE TO <procedure> BY CERTIFICATE <cert> WITH PASSWORD = '...'` is the exact syntax to sign a module.
- The certificate-mapped user (`CREATE USER ... FROM CERTIFICATE ...`) **has no login** and cannot be used to connect to SQL Server directly — it exists purely to hold permissions.
- The end user is granted `EXECUTE` only on the procedure — **never** direct rights on the base table.
- Certificate signing works **across ownership-chain breaks** (e.g., dynamic SQL inside the procedure, or cross-database access) where normal ownership chaining would fail.
- If the procedure is later altered (`ALTER PROCEDURE`), the signature is **automatically dropped** and must be re-applied with `ADD SIGNATURE` again.
- You can verify existing signatures via `sys.crypt_properties`.

**Common pitfalls:**
- Forgetting that `ALTER PROCEDURE` silently removes the certificate signature (re-signing is required after every edit).
- Granting the certificate-user more than it needs (defeats least privilege).
- Confusing certificate signing with `EXECUTE AS` — certificate signing adds elevated rights **only for that module's execution**, preserving the caller's original context for auditing; `EXECUTE AS` fully **switches** the execution context to another principal.

---

## 9. Impersonation in SQL Server

**Impersonation** lets one principal (login/user) temporarily execute statements **as if they were another principal**, using the `EXECUTE AS` statement, without knowing that principal's password.

### Syntax

```sql
-- Impersonate at the LOGIN (server) level
EXECUTE AS LOGIN = 'SomeLogin';

-- Impersonate at the USER (database) level
EXECUTE AS USER = 'SomeDatabaseUser';

-- Check the current execution context
SELECT SUSER_NAME(), USER_NAME();

-- Return to the original (previous) context
REVERT;
```

- `EXECUTE AS LOGIN` switches context at the **server** level — affects server-level permissions and can cross databases (subject to login mapping in each DB).
- `EXECUTE AS USER` switches context at the **database** level only — scope is limited to the current database; cannot be used to cross into another database context via impersonation alone (unless the DB is `TRUSTWORTHY` and the user has `db_owner`/enough rights, interacting with ownership chaining rules).
- `REVERT` pops the impersonation context back to the **previous** caller. Multiple nested `EXECUTE AS` calls create a stack; `REVERT` only undoes the most recent one.
- Requires the `IMPERSONATE` permission on the target login/user (`GRANT IMPERSONATE ON USER::SomeUser TO Caller;`), or the caller must have elevated rights (e.g., `CONTROL SERVER`, `sysadmin`).

### Usage inside a stored procedure (an alternative to certificate signing)

```sql
CREATE PROCEDURE dbo.GetSensitiveData
WITH EXECUTE AS 'ProcOwnerUser'    -- the procedure always runs AS this user
AS
BEGIN
    SELECT * FROM dbo.SensitiveTable;
END
GO
```
`WITH EXECUTE AS OWNER | SELF | CALLER | '<user_name>'` on a procedure declaration changes the context for the **entire procedure body**, so the caller only needs `EXECUTE` permission on the procedure — not permission on `SensitiveTable`.

| Clause | Meaning |
|---|---|
| `EXECUTE AS CALLER` (default) | Runs with the **caller's** own permissions (normal behavior if clause omitted) |
| `EXECUTE AS SELF` | Runs as the user who **created/last altered** the module |
| `EXECUTE AS OWNER` | Runs as the **owner** of the module |
| `EXECUTE AS '<user>'` | Runs as the **explicitly named** database user |

### Risks of impersonation
- Privilege escalation if `IMPERSONATE` is granted too broadly.
- Forgetting `REVERT` leaves the session running with elevated/different rights for subsequent statements in that connection — a serious, easily-overlooked security bug.
- Loses the audit trail of "who actually performed the action" compared to certificate signing (which preserves the real caller's identity while only borrowing permissions for that one module).
- `EXECUTE AS USER` without explicit `REVERT` persists for the **life of the session** (or until an explicit `REVERT`), which can be exploited if connections are pooled/reused without being reset.

**Common pitfalls:**
- Not calling `REVERT` after `EXECUTE AS` (a connection-pooling trap: pooled connections can carry over the impersonated context to the next consumer of that pooled connection if not reverted).
- Confusing `EXECUTE AS LOGIN` (server scope) with `EXECUTE AS USER` (database scope).
- Granting `IMPERSONATE` on highly privileged accounts (e.g., `sa`-equivalent users) carelessly.

---

## 10. Cross Database Ownership Chaining

### Ownership Chaining (recap, single database)

When a chain of objects (e.g., a view or stored procedure referencing a table) is owned by the **same owner**, SQL Server only checks permissions on the **first object** in the chain (the one the user directly accesses). It skips checking permissions on the underlying objects, *provided ownership is unbroken* — this is called an **ownership chain**.

### Cross-Database Ownership Chaining

**Cross-database ownership chaining** extends this concept **across database boundaries** — e.g., a stored procedure in `DatabaseA` referencing a table in `DatabaseB`. If both the procedure's owner (in DB A) and the table's owner (in DB B) resolve to the **same login**, and cross-DB chaining is enabled, SQL Server skips re-checking the user's permission on the `DatabaseB` table when they execute the procedure in `DatabaseA`.

### Why it's risky

If cross-database ownership chaining is enabled **instance-wide**, **any** database on that instance can access objects in **any other** database (owned by the same login) without an explicit permission check — including sensitive or completely unrelated databases hosted on the same server. A malicious or compromised database (even one a low-privileged user has `db_owner` rights on, such as their own sandbox DB) could be used to access/escalate into other databases on the same instance, potentially reaching **sysadmin**-level resources. Microsoft explicitly documents this as a security vulnerability if enabled broadly.

### Checking current status

```sql
SELECT name, is_db_chaining_on
FROM sys.databases;
-- 1 = cross-database ownership chaining enabled for that database
```

### Enabling / Disabling at the SERVER (instance) level

```sql
-- Enable cross-db ownership chaining for ALL databases on the instance (NOT recommended)
EXEC sp_configure 'cross db ownership chaining', 1;
RECONFIGURE;

-- Disable it instance-wide (recommended default/baseline)
EXEC sp_configure 'cross db ownership chaining', 0;
RECONFIGURE;
```

### Enabling / Disabling for an INDIVIDUAL database (recommended approach)

The Microsoft-recommended best practice: keep the instance-level setting **OFF (0)**, then selectively turn it **ON** only for the specific databases that truly require it:

```sql
-- Turn OFF the "cross db ownership chaining" server option (baseline / recommended)
EXEC sp_configure 'cross db ownership chaining', 0;
RECONFIGURE;

-- Then enable it ONLY for specific databases that need it
ALTER DATABASE SalesDB SET DB_CHAINING ON;
ALTER DATABASE ReportingDB SET DB_CHAINING ON;
```
`sp_configure 'cross db ownership chaining'` requires membership in the **sysadmin** fixed server role, and `RECONFIGURE` is required to apply the change at runtime.

### The `TRUSTWORTHY` database property

```sql
-- Mark a database as TRUSTWORTHY (allows its modules to access external resources
-- / other databases using the context of a login that has such access, when combined
-- with ownership chaining or EXECUTE AS)
ALTER DATABASE SalesDB SET TRUSTWORTHY ON;

-- Recommended default
ALTER DATABASE SalesDB SET TRUSTWORTHY OFF;
```
`TRUSTWORTHY` is a separate (but related) setting: it governs whether database modules (procedures using `EXECUTE AS`, CLR assemblies marked `EXTERNAL_ACCESS`/`UNSAFE`, etc.) created inside that database are trusted to access resources outside the database using the impersonated/ownership-chained context. Like cross-DB chaining, `TRUSTWORTHY ON` is a known privilege-escalation vector if the database owner is (or becomes) a member of `sysadmin`, so Microsoft recommends leaving it `OFF` unless specifically required (e.g., for certain CLR or Service Broker scenarios), and auditing any database where it is `ON`.

**Best practices summary:**
1. Keep **instance-level** `cross db ownership chaining` set to `0` (off) — the secure default.
2. If cross-DB access is genuinely required, enable `DB_CHAINING ON` **only** for the specific pair/group of trusted databases involved — not instance-wide.
3. Keep `TRUSTWORTHY` `OFF` unless a specific, well-understood feature requires it; regularly audit `sys.databases` for `is_trustworthy_on = 1`.
4. Avoid having the same login own objects across unrelated databases if cross-DB chaining must be enabled, to minimize blast radius.
5. Test thoroughly, including third-party apps, before disabling cross-DB chaining on an existing production server (documented Microsoft caution).

**Common pitfalls:**
- Enabling `cross db ownership chaining` at the **server/instance** level "just to make something work" instead of scoping it to specific databases with `ALTER DATABASE ... SET DB_CHAINING ON`.
- Confusing `DB_CHAINING` (ownership chaining across DBs) with `TRUSTWORTHY` (trust for external resource access) — they are related but distinct settings, often used together but independently configurable.
- Not realizing `sp_configure` changes need `RECONFIGURE` to take effect.
- Leaving `TRUSTWORTHY ON` on a database whose owner later gets added to `sysadmin` — a classic privilege-escalation chain used in penetration testing.

---

## 11. Quick-Reference Comparison Tables

**Authentication vs Authorization**

| | Authentication | Authorization |
|---|---|---|
| Question | Who are you? | What can you do? |
| Order | First | Second |
| Failure code | 401 | 403 |
| ASP.NET Core | `UseAuthentication()` | `UseAuthorization()` |

**GRANT vs DENY vs REVOKE**

| | GRANT | DENY | REVOKE |
|---|---|---|---|
| Effect | Allows permission | Blocks permission (wins over GRANT) | Removes any prior GRANT or DENY |
| Precedence | Lowest | Highest | N/A (resets to undefined) |

**Role-based vs Claims-based Authorization**

| | Role-based | Claims-based |
|---|---|---|
| Granularity | Coarse | Fine |
| Example | `[Authorize(Roles="Admin")]` | `[Authorize(Policy="HRDeptOnly")]` |

**AllowAnyOrigin vs Specific Origins (CORS)**

| | AllowAnyOrigin | WithOrigins (specific) |
|---|---|---|
| Credentials allowed? | No (cannot combine with `AllowCredentials()`) | Yes |
| Security | Lower | Higher |

**Certificate Signing vs EXECUTE AS (impersonation)**

| | Certificate Signing | EXECUTE AS |
|---|---|---|
| Scope of elevation | Only for that signed module's execution | Entire session/batch until `REVERT` |
| Audit trail of real caller | Preserved | Lost (context switches) |
| Survives `ALTER PROCEDURE`? | No — signature dropped, must re-sign | N/A |
| Requires password each use? | No (signed once) | No (needs `IMPERSONATE` grant) |

**Cross-DB Ownership Chaining vs TRUSTWORTHY**

| | DB_CHAINING | TRUSTWORTHY |
|---|---|---|
| Governs | Skipping permission checks across DB-owned object chains | Trusting a DB's modules to access external/other-DB resources under impersonation |
| Default | OFF | OFF |
| Scope control | Per-database via `ALTER DATABASE ... SET DB_CHAINING ON`, or instance-wide via `sp_configure` | Per-database via `ALTER DATABASE ... SET TRUSTWORTHY ON` |

---

## 12. Common Pitfalls — Master List

1. Registering `UseAuthorization()` before `UseAuthentication()`.
2. Storing JWT signing keys / connection strings in `appsettings.json` committed to source control.
3. Combining `AllowAnyOrigin()` with `AllowCredentials()` in CORS (throws at runtime).
4. Calling `UseCors()` after `MapControllers()`/`UseAuthorization()`.
5. Enabling `UseHsts()` in the Development environment.
6. Believing stored procedures are automatically SQL-injection-proof (only true when parameterized).
7. Using `FromSqlRaw`/`EXEC()`/`ExecuteSqlRaw` with string concatenation instead of parameters.
8. Treating input validation as a substitute for parameterized queries (defense-in-depth only).
9. Granting excess privileges (`sa`, `db_owner`) to application service accounts — violates least privilege.
10. Forgetting `DENY` overrides `GRANT` regardless of role membership.
11. Forgetting that `ALTER PROCEDURE` drops a certificate signature — must re-sign.
12. Forgetting `REVERT` after `EXECUTE AS`, leaving elevated context active (especially dangerous with connection pooling).
13. Enabling `cross db ownership chaining` instance-wide instead of per-database.
14. Leaving `TRUSTWORTHY ON` unnecessarily — classic privilege-escalation path if the DB owner becomes `sysadmin`.
15. Confusing SSL/TLS (transport security) with authentication/authorization (application security) — both are needed, neither replaces the other.

---

## 13. Likely FA / Exam Questions — Model Answers

**Q1. Differentiate between Authentication and Authorization with an example.**
A: Authentication verifies *identity* ("who are you?") — e.g., validating a username/password or a JWT signature. Authorization verifies *permissions* ("what are you allowed to do?") — e.g., checking if the authenticated user holds the "Admin" role before allowing a delete operation. Authentication always happens first; authorization depends on its result. Failure codes differ too: 401 (Unauthorized) for failed/missing authentication, 403 (Forbidden) for failed authorization.

**Q2. What is a JWT and what are its three parts?**
A: A JSON Web Token is a compact, self-contained, stateless token used to securely transmit claims between parties. It has three Base64Url-encoded, dot-separated parts: Header (algorithm & token type), Payload (claims such as user id, roles, expiry), and Signature (cryptographic hash of header+payload using a secret/private key, ensuring integrity and authenticity).

**Q3. Difference between [Authorize] and [AllowAnonymous]?**
A: `[Authorize]` restricts an action/controller to authenticated (and optionally role/policy-authorized) users. `[AllowAnonymous]`, applied at the action level, overrides an `[Authorize]` set at the controller level, permitting anonymous access to that specific action even though the rest of the controller requires authentication.

**Q4. Compare Role-based and Claims-based authorization.**
A: Role-based authorization checks whether a user belongs to a named role (e.g., `[Authorize(Roles="Admin")]`) — coarse-grained. Claims-based authorization checks arbitrary key-value claims via policies (e.g., `RequireClaim("Department","HR")`) — fine-grained and more flexible. A role is actually implemented internally as a claim of type `ClaimTypes.Role`, so claims-based authorization is the more general mechanism.

**Q5. What is the Same-Origin Policy, and how does CORS relax it?**
A: The Same-Origin Policy is a browser security rule preventing a web page from making requests to a different origin (scheme+host+port) than the one that served it. CORS is a server-advertised, browser-enforced mechanism that selectively relaxes SOP by sending `Access-Control-Allow-*` headers, letting the browser know which cross-origin requests from which origins/methods/headers are permitted.

**Q6. What is a CORS preflight request?**
A: For "non-simple" cross-origin requests (e.g., using PUT/DELETE, custom headers, or JSON content types), the browser automatically issues an `OPTIONS` request first, asking the server if the actual request is allowed (via `Access-Control-Request-Method`/`-Headers`). Only if the server responds with matching `Access-Control-Allow-*` headers does the browser send the real request.

**Q7. Why can't you combine `AllowAnyOrigin()` with `AllowCredentials()`?**
A: Allowing credentials (cookies, auth headers) from literally any origin would let any malicious website silently make authenticated requests on behalf of a logged-in user (a CSRF-like risk). Browsers and ASP.NET Core block this combination — ASP.NET Core throws an `InvalidOperationException` if attempted.

**Q8. Explain `UseHttpsRedirection()` vs `UseHsts()`.**
A: `UseHttpsRedirection()` issues a server-side redirect (307/308) from an incoming HTTP request to its HTTPS equivalent — it reacts *after* a plain-HTTP request arrives. `UseHsts()` sends a `Strict-Transport-Security` response header that instructs the *browser* to never attempt plain HTTP for that domain again for the specified duration, proactively preventing the insecure request from ever being sent (defending against SSL-stripping attacks).

**Q9. Why shouldn't connection strings be stored in appsettings.json in production?**
A: `appsettings.json` is typically committed to source control, so credentials would be exposed to every repo contributor and remain in git history indefinitely, and leak if the repo or a deployed artifact is ever exposed. Secrets should instead be kept in User Secrets (dev-only, outside the project folder), environment variables (deployment), or Azure Key Vault (production/enterprise), none of which get committed to source control.

**Q10. What is the difference between User Secrets and environment variables for secret storage?**
A: User Secrets (`dotnet user-secrets`) store configuration in a JSON file **outside** the project directory in the user's profile, intended strictly for **local development**. Environment variables are OS/container/CI-level key-value pairs read automatically by the Configuration API (using `__` instead of `:` for nesting) and are used for **staging/production deployments**. Neither is encrypted at rest; Key Vault adds encryption, access control, and auditing on top.

**Q11. Show a SQL injection example and its fix.**
A: Vulnerable: `"SELECT * FROM Users WHERE UserName = '" + userName + "'"` — input `' OR '1'='1` returns all rows. Fix: parameterized query `"SELECT * FROM Users WHERE UserName = @UserName"` with `cmd.Parameters.Add("@UserName", ...).Value = userName;` — the database treats the parameter strictly as a data value, never as SQL syntax, so the injected logic has no effect.

**Q12. Are stored procedures automatically safe from SQL injection?**
A: Only if they accept and use parameters properly (e.g., `@UserName NVARCHAR(100)` used directly in a `WHERE` clause). A stored procedure that builds and executes dynamic SQL internally via string concatenation (e.g., `EXEC('...' + @UserName + '...')`) is still vulnerable to injection — the "stored procedure" wrapper by itself provides no protection.

**Q13. How does EF Core protect against SQL injection, and when can it still be vulnerable?**
A: LINQ queries and `FromSqlInterpolated` automatically parameterize any embedded values. It becomes vulnerable if a developer uses `FromSqlRaw`/`ExecuteSqlRaw` with values concatenated directly into the SQL string instead of using parameter placeholders (`{0}` / named parameters).

**Q14. State the Principle of Least Privilege as applied to databases.**
A: Every login/user/application account should be granted only the exact minimum set of permissions required to perform its job — e.g., an application account should get `SELECT`/`INSERT`/`UPDATE`/`EXECUTE` on only the specific objects it needs, never `sysadmin`/`db_owner`, to limit the damage from a compromised credential or injection attack.

**Q15. Explain GRANT, DENY, and REVOKE, and their precedence.**
A: `GRANT` allows a permission; `DENY` explicitly blocks it; `REVOKE` removes a previously set GRANT or DENY, returning the permission to an "unspecified" state (which may then be inherited from role membership). Precedence: **DENY always overrides GRANT**, even if the GRANT comes from a different role the user belongs to — DENY is the strongest permission state in SQL Server.

**Q16. What is dynamic SQL and what is its risk?**
A: Dynamic SQL is a SQL statement whose text is assembled as a string at runtime and then executed (via `EXEC()` or `sp_executesql`), often needed when table/column names or sort order must vary at runtime. The risk is SQL injection if any part of the string is built by concatenating unsanitized user input, since the input becomes part of the executable SQL syntax rather than being treated as a value.

**Q17. How does `sp_executesql` mitigate the risk of dynamic SQL?**
A: `sp_executesql` executes a dynamic SQL string but accepts strongly typed, named parameters passed separately from the query text (like ADO.NET parameterized commands), so user-supplied values can never alter the query's structure. It also enables SQL Server to cache and reuse the execution plan, unlike `EXEC(string)`.

**Q18. How do you secure a stored procedure using a certificate? Outline the steps.**
A: (1) Create a certificate with `CREATE CERTIFICATE ... ENCRYPTION BY PASSWORD ...`. (2) Sign the stored procedure with `ADD SIGNATURE TO <proc> BY CERTIFICATE <cert> WITH PASSWORD = '...'`. (3) Create a database user mapped from that certificate: `CREATE USER ... FROM CERTIFICATE <cert>`. (4) Grant the certificate-mapped user the actual rights on the underlying table(s) and `EXECUTE` on the procedure. (5) Grant the real end user only `EXECUTE` permission on the procedure — never direct table rights. The signature lets the procedure "borrow" the certificate-user's permissions only during that module's execution, preserving the real caller's identity for auditing.

**Q19. Why does signing a stored procedure with a certificate get dropped after `ALTER PROCEDURE`?**
A: The signature is a cryptographic hash computed over the module's definition at the time of signing. Altering the procedure changes its definition/metadata, invalidating the signature, so SQL Server automatically removes it — the procedure must be signed again with `ADD SIGNATURE` after every `ALTER PROCEDURE`.

**Q20. What is impersonation in SQL Server and how is it performed?**
A: Impersonation lets a principal temporarily execute statements under another principal's security context without knowing its password, using `EXECUTE AS LOGIN = '...'` (server-level) or `EXECUTE AS USER = '...'` (database-level). The original context is restored using `REVERT`. It requires `IMPERSONATE` permission on the target principal (or sufficient elevated rights).

**Q21. Compare `EXECUTE AS LOGIN` and `EXECUTE AS USER`.**
A: `EXECUTE AS LOGIN` switches context at the server level and can affect permissions across multiple databases the login has access to. `EXECUTE AS USER` switches context only within the current database — its scope does not extend across databases on its own.

**Q22. Why is it important to always call `REVERT` after `EXECUTE AS`?**
A: If `REVERT` is omitted, the session continues running under the impersonated identity's permissions for all subsequent statements — a serious security risk, especially with connection pooling, where a later caller could unknowingly reuse a pooled connection still running under the impersonated context.

**Q23. What is ownership chaining, and how does it extend across databases?**
A: Ownership chaining means SQL Server skips re-checking permissions on underlying objects (e.g., a table referenced by a view/procedure) as long as every object in the access chain shares the same owner. Cross-database ownership chaining extends this across database boundaries: if a procedure in Database A and the table it references in Database B are owned by the same login, and cross-DB chaining is enabled, permission checks on the Database B table are skipped when the user executes the Database A procedure.

**Q24. Why is cross-database ownership chaining considered a security risk, and how do you mitigate it?**
A: If enabled instance-wide, any database on the instance could potentially be used to access objects in any other database owned by the same login — including unrelated or more sensitive databases — creating a path to privilege escalation (potentially up to sysadmin). Mitigation: keep the instance-level `sp_configure 'cross db ownership chaining'` set to `0` (off), and enable it only for specific databases that truly require it via `ALTER DATABASE <db> SET DB_CHAINING ON`.

**Q25. What does the `TRUSTWORTHY` database property control, and what is the recommended default?**
A: `TRUSTWORTHY` determines whether a database's modules (e.g., procedures using `EXECUTE AS`, CLR assemblies) are trusted to access resources outside that database using an impersonated or ownership-chained security context. The recommended default is `OFF`; enabling it is a known privilege-escalation vector if the database owner account is later added to `sysadmin`, so it should only be turned `ON` for specific, well-understood scenarios and audited regularly.

**Q26. How do you check whether cross-database ownership chaining is enabled for a specific database?**
A: `SELECT name, is_db_chaining_on FROM sys.databases;` — a value of `1` means cross-database ownership chaining is enabled for that database.

**Q27. What ASP.NET Core middleware order is required for authentication, authorization, CORS, and HTTPS redirection to work correctly?**
A: `UseRouting()` → `UseCors(policyName)` → `UseHttpsRedirection()` (order with CORS/routing is flexible but must precede endpoint execution) → `UseAuthentication()` → `UseAuthorization()` → `MapControllers()`/endpoint mapping. Authentication must precede Authorization, and CORS must be configured before the authorization/endpoint stage so preflight and cross-origin requests are handled correctly.

---

*End of Module 6 study notes. Review the Quick-Reference tables and Likely FA Questions sections the night before the assessment; ensure you can reproduce every T-SQL/C# snippet from memory.*
