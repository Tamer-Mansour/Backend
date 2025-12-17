# Back-End Development Workshop
## ASP.NET Core Web API - Production Level

---

## Table of Contents
1. [Clean Architecture in .NET](#clean-architecture)
2. [Authentication & Authorization](#authentication-authorization)
3. [Input Validation & Error Handling](#validation-error-handling)
4. [API Documentation](#api-documentation)
5. [Mini Project: Task Management API](#mini-project)

---

## 1. Clean Architecture in .NET {#clean-architecture}

### What is Clean Architecture?

Clean Architecture is a software design philosophy that separates concerns into distinct layers, making your application:
- **Independent of frameworks**
- **Testable**
- **Independent of UI**
- **Independent of Database**
- **Independent of external agencies**

### The Layers

```
┌─────────────────────────────────────┐
│         Presentation Layer          │
│      (API Controllers, DTOs)        │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│        Application Layer            │
│   (Business Logic, Services,        │
│    Interfaces, Use Cases)           │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│          Domain Layer               │
│   (Entities, Value Objects,         │
│    Domain Events, Enums)            │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│      Infrastructure Layer           │
│  (Data Access, External Services,   │
│   Email, File System, DB Context)   │
└─────────────────────────────────────┘
```

### Project Structure

```
TaskManagement.Solution/
│
├── src/
│   ├── TaskManagement.Domain/
│   │   ├── Entities/
│   │   │   ├── User.cs
│   │   │   ├── Role.cs
│   │   │   ├── Permission.cs
│   │   │   ├── Task.cs
│   │   │   └── UserRole.cs
│   │   ├── Enums/
│   │   │   └── TaskStatus.cs
│   │   └── Common/
│   │       └── BaseEntity.cs
│   │
│   ├── TaskManagement.Application/
│   │   ├── Interfaces/
│   │   │   ├── IAuthService.cs
│   │   │   ├── ITaskService.cs
│   │   │   └── IUserRepository.cs
│   │   ├── DTOs/
│   │   │   ├── LoginDto.cs
│   │   │   ├── RegisterDto.cs
│   │   │   └── TaskDto.cs
│   │   ├── Services/
│   │   │   ├── AuthService.cs
│   │   │   └── TaskService.cs
│   │   └── Validators/
│   │       └── CreateTaskValidator.cs
│   │
│   ├── TaskManagement.Infrastructure/
│   │   ├── Data/
│   │   │   ├── ApplicationDbContext.cs
│   │   │   └── Configurations/
│   │   ├── Repositories/
│   │   │   ├── UserRepository.cs
│   │   │   └── TaskRepository.cs
│   │   └── Services/
│   │       └── TokenService.cs
│   │
│   └── TaskManagement.API/
│       ├── Controllers/
│       │   ├── AuthController.cs
│       │   └── TasksController.cs
│       ├── Middleware/
│       │   └── ExceptionMiddleware.cs
│       ├── Extensions/
│       │   └── ServiceExtensions.cs
│       └── Program.cs
│
└── tests/
    ├── TaskManagement.UnitTests/
    └── TaskManagement.IntegrationTests/
```

### Benefits of Clean Architecture

1. **Separation of Concerns**: Each layer has a specific responsibility
2. **Testability**: Easy to write unit and integration tests
3. **Maintainability**: Changes in one layer don't affect others
4. **Scalability**: Easy to add new features
5. **Technology Independence**: Can swap databases or frameworks easily

### Dependency Rule

**Dependencies only point inward**
- Domain → Nothing (independent)
- Application → Domain
- Infrastructure → Application + Domain
- Presentation → Application + Domain

---

## 2. Authentication & Authorization {#authentication-authorization}

### Database Design

#### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : has
    ROLE ||--o{ ROLE_PERMISSION : has
    PERMISSION ||--o{ ROLE_PERMISSION : has
    USER ||--o{ TASK : creates

    USER {
        int Id PK
        string Email UK
        string PasswordHash
        string FullName
        datetime CreatedAt
        bool IsActive
    }

    ROLE {
        int Id PK
        string Name UK
        string Description
        datetime CreatedAt
    }

    PERMISSION {
        int Id PK
        string Name UK
        string Description
        string Category
    }

    USER_ROLE {
        int UserId FK
        int RoleId FK
        datetime AssignedAt
    }

    ROLE_PERMISSION {
        int RoleId FK
        int PermissionId FK
        datetime GrantedAt
    }

    TASK {
        int Id PK
        string Title
        string Description
        int Status
        int CreatedById FK
        datetime CreatedAt
        datetime DueDate
    }
```

### Domain Entities

#### User.cs
```csharp
public class User : BaseEntity
{
    public string Email { get; set; }
    public string PasswordHash { get; set; }
    public string FullName { get; set; }
    public bool IsActive { get; set; }
    
    // Navigation Properties
    public ICollection<UserRole> UserRoles { get; set; }
    public ICollection<Task> Tasks { get; set; }
}
```

#### Role.cs
```csharp
public class Role : BaseEntity
{
    public string Name { get; set; }
    public string Description { get; set; }
    
    // Navigation Properties
    public ICollection<UserRole> UserRoles { get; set; }
    public ICollection<RolePermission> RolePermissions { get; set; }
}
```

#### Permission.cs
```csharp
public class Permission : BaseEntity
{
    public string Name { get; set; }
    public string Description { get; set; }
    public string Category { get; set; } // e.g., "Tasks", "Users", "Reports"
    
    // Navigation Properties
    public ICollection<RolePermission> RolePermissions { get; set; }
}
```

#### UserRole.cs (Many-to-Many)
```csharp
public class UserRole
{
    public int UserId { get; set; }
    public User User { get; set; }
    
    public int RoleId { get; set; }
    public Role Role { get; set; }
    
    public DateTime AssignedAt { get; set; }
}
```

#### RolePermission.cs (Many-to-Many)
```csharp
public class RolePermission
{
    public int RoleId { get; set; }
    public Role Role { get; set; }
    
    public int PermissionId { get; set; }
    public Permission Permission { get; set; }
    
    public DateTime GrantedAt { get; set; }
}
```

### EF Core Configuration

```csharp
public class ApplicationDbContext : DbContext
{
    public DbSet<User> Users { get; set; }
    public DbSet<Role> Roles { get; set; }
    public DbSet<Permission> Permissions { get; set; }
    public DbSet<Task> Tasks { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // User-Role Many-to-Many
        modelBuilder.Entity<UserRole>()
            .HasKey(ur => new { ur.UserId, ur.RoleId });

        modelBuilder.Entity<UserRole>()
            .HasOne(ur => ur.User)
            .WithMany(u => u.UserRoles)
            .HasForeignKey(ur => ur.UserId);

        modelBuilder.Entity<UserRole>()
            .HasOne(ur => ur.Role)
            .WithMany(r => r.UserRoles)
            .HasForeignKey(ur => ur.RoleId);

        // Role-Permission Many-to-Many
        modelBuilder.Entity<RolePermission>()
            .HasKey(rp => new { rp.RoleId, rp.PermissionId });

        modelBuilder.Entity<RolePermission>()
            .HasOne(rp => rp.Role)
            .WithMany(r => r.RolePermissions)
            .HasForeignKey(rp => rp.RoleId);

        modelBuilder.Entity<RolePermission>()
            .HasOne(rp => rp.Permission)
            .WithMany(p => p.RolePermissions)
            .HasForeignKey(rp => rp.PermissionId);

        // Seed Data
        SeedData(modelBuilder);
    }

    private void SeedData(ModelBuilder modelBuilder)
    {
        // Seed Permissions
        modelBuilder.Entity<Permission>().HasData(
            new Permission { Id = 1, Name = "tasks.create", Description = "Create tasks", Category = "Tasks" },
            new Permission { Id = 2, Name = "tasks.read", Description = "Read tasks", Category = "Tasks" },
            new Permission { Id = 3, Name = "tasks.update", Description = "Update tasks", Category = "Tasks" },
            new Permission { Id = 4, Name = "tasks.delete", Description = "Delete tasks", Category = "Tasks" },
            new Permission { Id = 5, Name = "users.manage", Description = "Manage users", Category = "Users" }
        );

        // Seed Roles
        modelBuilder.Entity<Role>().HasData(
            new Role { Id = 1, Name = "Admin", Description = "Full system access" },
            new Role { Id = 2, Name = "Manager", Description = "Can manage tasks" },
            new Role { Id = 3, Name = "User", Description = "Basic user access" }
        );

        // Seed Role-Permissions
        modelBuilder.Entity<RolePermission>().HasData(
            // Admin - All permissions
            new RolePermission { RoleId = 1, PermissionId = 1, GrantedAt = DateTime.UtcNow },
            new RolePermission { RoleId = 1, PermissionId = 2, GrantedAt = DateTime.UtcNow },
            new RolePermission { RoleId = 1, PermissionId = 3, GrantedAt = DateTime.UtcNow },
            new RolePermission { RoleId = 1, PermissionId = 4, GrantedAt = DateTime.UtcNow },
            new RolePermission { RoleId = 1, PermissionId = 5, GrantedAt = DateTime.UtcNow },
            
            // Manager - Task permissions only
            new RolePermission { RoleId = 2, PermissionId = 1, GrantedAt = DateTime.UtcNow },
            new RolePermission { RoleId = 2, PermissionId = 2, GrantedAt = DateTime.UtcNow },
            new RolePermission { RoleId = 2, PermissionId = 3, GrantedAt = DateTime.UtcNow },
            
            // User - Read and create only
            new RolePermission { RoleId = 3, PermissionId = 1, GrantedAt = DateTime.UtcNow },
            new RolePermission { RoleId = 3, PermissionId = 2, GrantedAt = DateTime.UtcNow }
        );
    }
}
```

### JWT Authentication Implementation

#### 1. Token Service

```csharp
public interface ITokenService
{
    string GenerateAccessToken(User user, List<string> roles, List<string> permissions);
    string GenerateRefreshToken();
    ClaimsPrincipal ValidateToken(string token);
}

public class TokenService : ITokenService
{
    private readonly IConfiguration _configuration;

    public TokenService(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    public string GenerateAccessToken(User user, List<string> roles, List<string> permissions)
    {
        var securityKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(_configuration["Jwt:Key"]));
        var credentials = new SigningCredentials(securityKey, SecurityAlgorithms.HmacSha256);

        var claims = new List<Claim>
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Email, user.Email),
            new Claim(ClaimTypes.Name, user.FullName),
            new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
        };

        // Add roles as claims
        claims.AddRange(roles.Select(role => new Claim(ClaimTypes.Role, role)));

        // Add permissions as custom claims
        claims.AddRange(permissions.Select(perm => new Claim("permission", perm)));

        var token = new JwtSecurityToken(
            issuer: _configuration["Jwt:Issuer"],
            audience: _configuration["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddHours(2),
            signingCredentials: credentials
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }

    public string GenerateRefreshToken()
    {
        var randomNumber = new byte[32];
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(randomNumber);
        return Convert.ToBase64String(randomNumber);
    }

    public ClaimsPrincipal ValidateToken(string token)
    {
        var tokenHandler = new JwtSecurityTokenHandler();
        var key = Encoding.UTF8.GetBytes(_configuration["Jwt:Key"]);

        var validationParameters = new TokenValidationParameters
        {
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(key),
            ValidateIssuer = true,
            ValidIssuer = _configuration["Jwt:Issuer"],
            ValidateAudience = true,
            ValidAudience = _configuration["Jwt:Audience"],
            ValidateLifetime = true,
            ClockSkew = TimeSpan.Zero
        };

        return tokenHandler.ValidateToken(token, validationParameters, out _);
    }
}
```

#### 2. Auth Service

```csharp
public interface IAuthService
{
    Task<AuthResponseDto> LoginAsync(LoginDto loginDto);
    Task<AuthResponseDto> RegisterAsync(RegisterDto registerDto);
    Task<AuthResponseDto> RefreshTokenAsync(string refreshToken);
}

public class AuthService : IAuthService
{
    private readonly ApplicationDbContext _context;
    private readonly ITokenService _tokenService;
    private readonly IPasswordHasher<User> _passwordHasher;

    public AuthService(
        ApplicationDbContext context,
        ITokenService tokenService,
        IPasswordHasher<User> passwordHasher)
    {
        _context = context;
        _tokenService = tokenService;
        _passwordHasher = passwordHasher;
    }

    public async Task<AuthResponseDto> LoginAsync(LoginDto loginDto)
    {
        // Find user with roles and permissions
        var user = await _context.Users
            .Include(u => u.UserRoles)
                .ThenInclude(ur => ur.Role)
                    .ThenInclude(r => r.RolePermissions)
                        .ThenInclude(rp => rp.Permission)
            .FirstOrDefaultAsync(u => u.Email == loginDto.Email);

        if (user == null || !user.IsActive)
            throw new UnauthorizedAccessException("Invalid credentials");

        // Verify password
        var verificationResult = _passwordHasher.VerifyHashedPassword(
            user, user.PasswordHash, loginDto.Password);

        if (verificationResult == PasswordVerificationResult.Failed)
            throw new UnauthorizedAccessException("Invalid credentials");

        // Get roles and permissions
        var roles = user.UserRoles.Select(ur => ur.Role.Name).ToList();
        var permissions = user.UserRoles
            .SelectMany(ur => ur.Role.RolePermissions)
            .Select(rp => rp.Permission.Name)
            .Distinct()
            .ToList();

        // Generate tokens
        var accessToken = _tokenService.GenerateAccessToken(user, roles, permissions);
        var refreshToken = _tokenService.GenerateRefreshToken();

        return new AuthResponseDto
        {
            AccessToken = accessToken,
            RefreshToken = refreshToken,
            Email = user.Email,
            FullName = user.FullName,
            Roles = roles,
            Permissions = permissions
        };
    }

    public async Task<AuthResponseDto> RegisterAsync(RegisterDto registerDto)
    {
        // Check if user exists
        if (await _context.Users.AnyAsync(u => u.Email == registerDto.Email))
            throw new InvalidOperationException("User already exists");

        // Create user
        var user = new User
        {
            Email = registerDto.Email,
            FullName = registerDto.FullName,
            IsActive = true,
            CreatedAt = DateTime.UtcNow
        };

        user.PasswordHash = _passwordHasher.HashPassword(user, registerDto.Password);

        _context.Users.Add(user);
        await _context.SaveChangesAsync();

        // Assign default "User" role
        var defaultRole = await _context.Roles.FirstOrDefaultAsync(r => r.Name == "User");
        if (defaultRole != null)
        {
            _context.UserRoles.Add(new UserRole
            {
                UserId = user.Id,
                RoleId = defaultRole.Id,
                AssignedAt = DateTime.UtcNow
            });
            await _context.SaveChangesAsync();
        }

        // Return tokens (re-use login logic)
        return await LoginAsync(new LoginDto
        {
            Email = registerDto.Email,
            Password = registerDto.Password
        });
    }
}
```

#### 3. Auth Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly IAuthService _authService;

    public AuthController(IAuthService authService)
    {
        _authService = authService;
    }

    [HttpPost("login")]
    [ProducesResponseType(typeof(AuthResponseDto), 200)]
    [ProducesResponseType(401)]
    public async Task<IActionResult> Login([FromBody] LoginDto loginDto)
    {
        var response = await _authService.LoginAsync(loginDto);
        return Ok(response);
    }

    [HttpPost("register")]
    [ProducesResponseType(typeof(AuthResponseDto), 201)]
    [ProducesResponseType(400)]
    public async Task<IActionResult> Register([FromBody] RegisterDto registerDto)
    {
        var response = await _authService.RegisterAsync(registerDto);
        return CreatedAtAction(nameof(Register), response);
    }

    [HttpPost("refresh")]
    [ProducesResponseType(typeof(AuthResponseDto), 200)]
    [ProducesResponseType(401)]
    public async Task<IActionResult> RefreshToken([FromBody] RefreshTokenDto dto)
    {
        var response = await _authService.RefreshTokenAsync(dto.RefreshToken);
        return Ok(response);
    }
}
```

### Custom Authorization

#### Permission-Based Authorization

```csharp
// Custom Attribute
public class RequirePermissionAttribute : AuthorizeAttribute, IAuthorizationFilter
{
    private readonly string _permission;

    public RequirePermissionAttribute(string permission)
    {
        _permission = permission;
    }

    public void OnAuthorization(AuthorizationFilterContext context)
    {
        var user = context.HttpContext.User;

        if (!user.Identity.IsAuthenticated)
        {
            context.Result = new UnauthorizedResult();
            return;
        }

        var hasPermission = user.Claims
            .Any(c => c.Type == "permission" && c.Value == _permission);

        if (!hasPermission)
        {
            context.Result = new ForbidResult();
        }
    }
}

// Usage in Controller
[ApiController]
[Route("api/[controller]")]
[Authorize] // Must be authenticated
public class TasksController : ControllerBase
{
    [HttpPost]
    [RequirePermission("tasks.create")]
    public async Task<IActionResult> CreateTask([FromBody] CreateTaskDto dto)
    {
        // Only users with "tasks.create" permission can access
        return Ok();
    }

    [HttpGet]
    [RequirePermission("tasks.read")]
    public async Task<IActionResult> GetTasks()
    {
        return Ok();
    }

    [HttpDelete("{id}")]
    [RequirePermission("tasks.delete")]
    public async Task<IActionResult> DeleteTask(int id)
    {
        return Ok();
    }
}
```

### Program.cs Configuration

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add JWT Authentication
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = builder.Configuration["Jwt:Issuer"],
        ValidAudience = builder.Configuration["Jwt:Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]))
    };
});

builder.Services.AddAuthorization();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.Run();
```

### appsettings.json

```json
{
  "Jwt": {
    "Key": "YourSuperSecretKeyThatIsAtLeast32CharactersLong!",
    "Issuer": "TaskManagementAPI",
    "Audience": "TaskManagementClient"
  }
}
```

---

## 3. Input Validation & Error Handling {#validation-error-handling}

### FluentValidation

#### 1. Install Package
```bash
dotnet add package FluentValidation.AspNetCore
```

#### 2. Create Validators

```csharp
public class CreateTaskDtoValidator : AbstractValidator<CreateTaskDto>
{
    public CreateTaskDtoValidator()
    {
        RuleFor(x => x.Title)
            .NotEmpty().WithMessage("Title is required")
            .MaximumLength(100).WithMessage("Title must not exceed 100 characters");

        RuleFor(x => x.Description)
            .NotEmpty().WithMessage("Description is required")
            .MaximumLength(500).WithMessage("Description must not exceed 500 characters");

        RuleFor(x => x.DueDate)
            .GreaterThan(DateTime.UtcNow).WithMessage("Due date must be in the future");
    }
}

public class RegisterDtoValidator : AbstractValidator<RegisterDto>
{
    public RegisterDtoValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required")
            .EmailAddress().WithMessage("Invalid email format");

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("Password is required")
            .MinimumLength(8).WithMessage("Password must be at least 8 characters")
            .Matches(@"[A-Z]").WithMessage("Password must contain uppercase letter")
            .Matches(@"[a-z]").WithMessage("Password must contain lowercase letter")
            .Matches(@"[0-9]").WithMessage("Password must contain number")
            .Matches(@"[\W]").WithMessage("Password must contain special character");

        RuleFor(x => x.FullName)
            .NotEmpty().WithMessage("Full name is required")
            .MaximumLength(100).WithMessage("Name must not exceed 100 characters");
    }
}
```

#### 3. Register Validators

```csharp
builder.Services.AddFluentValidationAutoValidation();
builder.Services.AddValidatorsFromAssemblyContaining<CreateTaskDtoValidator>();
```

### Global Exception Handling

#### 1. Custom Exceptions

```csharp
public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message) { }
}

public class BadRequestException : Exception
{
    public BadRequestException(string message) : base(message) { }
}

public class UnauthorizedException : Exception
{
    public UnauthorizedException(string message) : base(message) { }
}
```

#### 2. Error Response Model

```csharp
public class ErrorResponse
{
    public int StatusCode { get; set; }
    public string Message { get; set; }
    public List<string> Errors { get; set; } = new();
    public string TraceId { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
}
```

#### 3. Exception Middleware

```csharp
public class ExceptionMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionMiddleware> _logger;

    public ExceptionMiddleware(RequestDelegate next, ILogger<ExceptionMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "An error occurred: {Message}", ex.Message);
            await HandleExceptionAsync(context, ex);
        }
    }

    private static Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        var response = new ErrorResponse
        {
            TraceId = context.TraceIdentifier
        };

        switch (exception)
        {
            case NotFoundException notFound:
                response.StatusCode = StatusCodes.Status404NotFound;
                response.Message = notFound.Message;
                break;

            case BadRequestException badRequest:
                response.StatusCode = StatusCodes.Status400BadRequest;
                response.Message = badRequest.Message;
                break;

            case UnauthorizedException unauthorized:
                response.StatusCode = StatusCodes.Status401Unauthorized;
                response.Message = unauthorized.Message;
                break;

            case ValidationException validation:
                response.StatusCode = StatusCodes.Status400BadRequest;
                response.Message = "Validation failed";
                response.Errors = validation.Errors
                    .Select(e => e.ErrorMessage)
                    .ToList();
                break;

            default:
                response.StatusCode = StatusCodes.Status500InternalServerError;
                response.Message = "An internal server error occurred";
                break;
        }

        context.Response.ContentType = "application/json";
        context.Response.StatusCode = response.StatusCode;

        return context.Response.WriteAsJsonAsync(response);
    }
}

// Register in Program.cs
app.UseMiddleware<ExceptionMiddleware>();
```

### Model State Validation

```csharp
// Automatic validation with [ApiController]
[ApiController]
[Route("api/[controller]")]
public class TasksController : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> CreateTask([FromBody] CreateTaskDto dto)
    {
        // If model is invalid, ASP.NET Core automatically returns 400
        // with validation errors
        
        // Your logic here
        return Ok();
    }
}
```

---

## 4. API Documentation {#api-documentation}

### Swagger/OpenAPI Setup

#### 1. Install Packages

```bash
dotnet add package Swashbuckle.AspNetCore
```

#### 2. Configure Swagger

```csharp
// Program.cs
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "Task Management API",
        Version = "v1",
        Description = "A production-level Task Management API built with ASP.NET Core",
        Contact = new OpenApiContact
        {
            Name = "Your Name",
            Email = "your.email@example.com"
        }
    });

    // JWT Authentication
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Description = "JWT Authorization header using the Bearer scheme. Enter 'Bearer' [space] and then your token",
        Name = "Authorization",
        In = ParameterLocation.Header,
        Type = SecuritySchemeType.ApiKey,
        Scheme = "Bearer"
    });

    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });

    // XML Comments
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath);
});

var app = builder.App();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/swagger/v1/swagger.json", "Task Management API v1");
        options.RoutePrefix = string.Empty; // Swagger at root
    });
}
```

#### 3. XML Documentation

```csharp
/// <summary>
/// Creates a new task
/// </summary>
/// <param name="dto">Task creation data</param>
/// <returns>The created task</returns>
/// <response code="201">Task created successfully</response>
/// <response code="400">Invalid input data</response>
/// <response code="401">Unauthorized</response>
[HttpPost]
[ProducesResponseType(typeof(TaskDto), StatusCodes.Status201Created)]
[ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
public async Task<IActionResult> CreateTask([FromBody] CreateTaskDto dto)
{
    var task = await _taskService.CreateAsync(dto);
    return CreatedAtAction(nameof(GetTask), new { id = task.Id }, task);
}
```

### API Versioning

```bash
dotnet add package Asp.Versioning.Mvc
```

```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new Api<function_calls>
<invoke name="artifacts">
<parameter name="command">update</parameter>
<parameter name="id">backend_workshop_guide</parameter>
<parameter name="old_str">builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new Api</parameter>
<parameter name="new_str">builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
});
```

---

## 5. Mini Project: Task Management API {#mini-project}

### Project Overview

A simple Task Management API where users can:
- Register and login
- Create, read, update, delete their tasks
- Admins can manage all tasks
- Managers can view and update tasks

### Features

1. **User Management**
   - User registration with email verification
   - Login with JWT tokens
   - Role assignment (Admin, Manager, User)

2. **Task Management**
   - Create tasks with title, description, due date
   - View own tasks or all tasks (based on role)
   - Update task status (Pending, InProgress, Completed)
   - Delete tasks (only own or if Admin)

3. **Authorization**
   - Users can only manage their own tasks
   - Managers can view all tasks
   - Admins have full access

### API Endpoints

#### Authentication
```
POST   /api/auth/register     - Register new user
POST   /api/auth/login        - Login and get JWT token
POST   /api/auth/refresh      - Refresh access token
```

#### Tasks
```
GET    /api/tasks             - Get all tasks (with filtering)
GET    /api/tasks/{id}        - Get task by ID
POST   /api/tasks             - Create new task
PUT    /api/tasks/{id}        - Update task
DELETE /api/tasks/{id}        - Delete task
PATCH  /api/tasks/{id}/status - Update task status
```

### DTOs

```csharp
public class RegisterDto
{
    public string Email { get; set; }
    public string Password { get; set; }
    public string FullName { get; set; }
}

public class LoginDto
{
    public string Email { get; set; }
    public string Password { get; set; }
}

public class CreateTaskDto
{
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime DueDate { get; set; }
}

public class UpdateTaskDto
{
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime DueDate { get; set; }
    public TaskStatus Status { get; set; }
}

public class TaskDto
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public TaskStatus Status { get; set; }
    public DateTime DueDate { get; set; }
    public DateTime CreatedAt { get; set; }
    public string CreatedBy { get; set; }
}

public enum TaskStatus
{
    Pending = 0,
    InProgress = 1,
    Completed = 2
}
```

### Implementation Steps

#### Step 1: Setup Project
```bash
dotnet new webapi -n TaskManagement.API
cd TaskManagement.API
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package FluentValidation.AspNetCore
dotnet add package Swashbuckle.AspNetCore
```

#### Step 2: Create Domain Entities
- Create `User`, `Role`, `Permission`, `Task` entities
- Setup many-to-many relationships

#### Step 3: Configure DbContext
- Setup EF Core configurations
- Add seed data for roles and permissions

#### Step 4: Implement Authentication
- Create `IAuthService` and `AuthService`
- Implement JWT token generation
- Setup password hashing

#### Step 5: Implement Task Service
- Create `ITaskService` and `TaskService`
- Implement CRUD operations
- Add authorization checks

#### Step 6: Create Controllers
- `AuthController` for authentication
- `TasksController` for task management

#### Step 7: Add Validation
- Create FluentValidation validators
- Configure automatic validation

#### Step 8: Global Error Handling
- Create exception middleware
- Setup custom exceptions

#### Step 9: Documentation
- Configure Swagger
- Add XML comments

#### Step 10: Testing
- Test all endpoints with Postman
- Verify authentication and authorization

### Sample Task Service

```csharp
public class TaskService : ITaskService
{
    private readonly ApplicationDbContext _context;
    private readonly IHttpContextAccessor _httpContextAccessor;

    public TaskService(
        ApplicationDbContext context,
        IHttpContextAccessor httpContextAccessor)
    {
        _context = context;
        _httpContextAccessor = httpContextAccessor;
    }

    public async Task<TaskDto> CreateAsync(CreateTaskDto dto)
    {
        var userId = GetCurrentUserId();

        var task = new Task
        {
            Title = dto.Title,
            Description = dto.Description,
            DueDate = dto.DueDate,
            Status = TaskStatus.Pending,
            CreatedById = userId,
            CreatedAt = DateTime.UtcNow
        };

        _context.Tasks.Add(task);
        await _context.SaveChangesAsync();

        return MapToDto(task);
    }

    public async Task<List<TaskDto>> GetAllAsync()
    {
        var userId = GetCurrentUserId();
        var isAdmin = IsAdmin();

        var query = _context.Tasks.Include(t => t.CreatedBy).AsQueryable();

        // Users can only see their own tasks
        if (!isAdmin)
        {
            query = query.Where(t => t.CreatedById == userId);
        }

        var tasks = await query.ToListAsync();
        return tasks.Select(MapToDto).ToList();
    }

    public async Task<TaskDto> GetByIdAsync(int id)
    {
        var task = await _context.Tasks
            .Include(t => t.CreatedBy)
            .FirstOrDefaultAsync(t => t.Id == id);

        if (task == null)
            throw new NotFoundException("Task not found");

        var userId = GetCurrentUserId();
        if (task.CreatedById != userId && !IsAdmin())
            throw new UnauthorizedException("You don't have access to this task");

        return MapToDto(task);
    }

    public async Task<TaskDto> UpdateAsync(int id, UpdateTaskDto dto)
    {
        var task = await _context.Tasks.FindAsync(id);

        if (task == null)
            throw new NotFoundException("Task not found");

        var userId = GetCurrentUserId();
        if (task.CreatedById != userId && !IsAdmin())
            throw new UnauthorizedException("You can't update this task");

        task.Title = dto.Title;
        task.Description = dto.Description;
        task.DueDate = dto.DueDate;
        task.Status = dto.Status;

        await _context.SaveChangesAsync();

        return MapToDto(task);
    }

    public async Task DeleteAsync(int id)
    {
        var task = await _context.Tasks.FindAsync(id);

        if (task == null)
            throw new NotFoundException("Task not found");

        var userId = GetCurrentUserId();
        if (task.CreatedById != userId && !IsAdmin())
            throw new UnauthorizedException("You can't delete this task");

        _context.Tasks.Remove(task);
        await _context.SaveChangesAsync();
    }

    private int GetCurrentUserId()
    {
        var userIdClaim = _httpContextAccessor.HttpContext?.User
            .FindFirst(ClaimTypes.NameIdentifier)?.Value;

        return int.Parse(userIdClaim ?? "0");
    }

    private bool IsAdmin()
    {
        return _httpContextAccessor.HttpContext?.User
            .IsInRole("Admin") ?? false;
    }

    private TaskDto MapToDto(Task task)
    {
        return new TaskDto
        {
            Id = task.Id,
            Title = task.Title,
            Description = task.Description,
            Status = task.Status,
            DueDate = task.DueDate,
            CreatedAt = task.CreatedAt,
            CreatedBy = task.CreatedBy?.FullName ?? "Unknown"
        };
    }
}
```

### Testing the API

#### 1. Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "Test@1234",
  "fullName": "John Doe"
}
```

#### 2. Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "Test@1234"
}
```

Response:
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "abc123...",
  "email": "john@example.com",
  "fullName": "John Doe",
  "roles": ["User"],
  "permissions": ["tasks.create", "tasks.read"]
}
```

#### 3. Create Task
```http
POST /api/tasks
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "title": "Complete project documentation",
  "description": "Write comprehensive documentation for the API",
  "dueDate": "2024-12-31T23:59:59Z"
}
```

#### 4. Get All Tasks
```http
GET /api/tasks
Authorization: Bearer {accessToken}
```

---

## Summary

### What We Learned

1. **Clean Architecture**
   - Separation of concerns
   - Layer independence
   - Testability and maintainability

2. **Authentication & Authorization**
   - JWT token generation and validation
   - Role-based access control
   - Permission-based authorization
   - Secure password hashing

3. **Database Design**
   - Many-to-many relationships
   - Entity configurations
   - Data seeding

4. **Validation & Error Handling**
   - FluentValidation
   - Global exception handling
   - Custom error responses

5. **API Documentation**
   - Swagger/OpenAPI
   - XML comments
   - Interactive testing

### Best Practices Applied

✅ Clean Architecture principles
✅ SOLID principles
✅ Repository pattern
✅ Dependency injection
✅ DTOs for data transfer
✅ Async/await for async operations
✅ Proper HTTP status codes
✅ Comprehensive error handling
✅ Security best practices
✅ API documentation

---

## Resources

- [ASP.NET Core Documentation](https://docs.microsoft.com/aspnet/core)
- [Clean Architecture by Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [JWT.io](https://jwt.io)
- [FluentValidation](https://fluentvalidation.net)
- [Swagger](https://swagger.io)
