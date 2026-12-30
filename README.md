# Bazar — Marketplace REST API

Bazar is a C# marketplace backend built with ASP.NET Core Web API on **.NET 8**. The repository is split into API, Application, Domain, and Infrastructure projects. It provides account registration and login, product and category management, seller profiles, and a chat endpoint.

## What this project does
- Registers users and authenticates them with ASP.NET Core Identity and JWT.
- Exposes product browsing, product details, product creation and deletion.
- Supports product search and category and price filters.
- Allows authenticated users to read and update their own profile; seller profiles can be viewed by ID.
- Exposes category listing and creation.
- Exposes a chat endpoint that forwards a message to the configured AI service.

## Architecture
- **Bazar.Api** — HTTP controllers, authentication configuration, Swagger, dependency injection and application startup.
- **Bazar.Application** — DTOs, service interfaces, mapping and application services.
- **Bazar.Domain** — entities, enums, JWT settings and repository contracts.
- **Bazar.Infrastracture** — EF Core DbContext, SQL Server persistence, migrations and repository implementations.

## Technology
- C#, .NET 8, ASP.NET Core Web API
- Entity Framework Core 8, SQL Server
- ASP.NET Core Identity, JWT Bearer
- AutoMapper, Swagger / OpenAPI

## API routes verified in controllers
| Method | Route | Notes |
|---|---|---|
| POST | /api/Auth/register | Register |
| POST | /api/Auth/login | Login |
| GET | /api/Product | Browse; query parameters: search, category, minPrice, maxPrice |
| GET | /api/Product/{id} | Product details |
| POST | /api/Product | Authenticated product creation; multipart form |
| DELETE | /api/Product/{id} | Authenticated product deletion |
| GET | /api/Category | List categories |
| POST | /api/Category | Create category |
| GET | /api/User/profile | Authenticated current-user profile |
| PUT | /api/User/profile | Authenticated profile update; multipart form |
| GET | /api/User/{id} | Seller profile |
| POST | /api/Chat/send | Send JSON with a Message property |

Note: the category controller's source does not currently enforce the Admin authorization attribute despite a comment saying admin-only. Verify and fix authorization in code before treating category creation as admin-restricted.

## Run locally
### Requirements
- .NET 8 SDK
- SQL Server or SQL Server Express / LocalDB
- Visual Studio 2022 or a compatible .NET CLI environment

### Steps
1. Clone and enter the repository:
   ```bash
   git clone https://github.com/ahmadyoussefabuhassan/Bazar.git
   cd Bazar
   ```
2. Configure ConnectionStrings:DefaultConnection, JWT:Key, JWT:Issuer, JWT:Audience and Gemini:ApiKey using .NET user-secrets or environment variables. Do not use a committed key or real credentials in appsettings.json.
3. Restore and build:
   ```bash
   dotnet restore Bazar.sln
   dotnet build Bazar.sln
   ```
4. Apply the database migration:
   ```bash
   dotnet ef database update --project Bazar.Infrastracture --startup-project Bazar.Api
   ```
5. Start the API:
   ```bash
   dotnet run --project Bazar.Api
   ```
6. Open the Swagger UI at the /swagger path on the local URL printed by ASP.NET Core.

## Configuration
The AI service reads Gemini:ApiKey. Database and JWT settings are read from ASP.NET Core configuration. Supply these values privately via user-secrets or environment variables. Never commit production credentials.

## Current limitations to review
- Category creation currently lacks an [Authorize(Roles = "Admin")] attribute in the controller, despite the source comment.
- The API currently disables HTTPS metadata requirement for JWT validation; review this before production.
- Configure and validate all required settings before running.

---

Maintainer: Ahmad Youssef Abu Hassan.
