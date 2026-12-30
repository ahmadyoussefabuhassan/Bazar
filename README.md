# BazarMaster API

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?logo=microsoftsqlserver)
![API](https://img.shields.io/badge/Backend-REST%20API-0EA5E9)

BazarMaster is a Customer-to-Customer (C2C) marketplace backend built with ASP.NET Core Web API and .NET 8. It supports product listings, browsing, filtering, image uploads, and an assistant for common marketplace questions.

## Features
- User registration and login using ASP.NET Core Identity and JWT.
- Product CRUD operations and multiple product image uploads.
- Dynamic product categories.
- Search and filtering by product name, category, price range, and location.
- Chat assistant powered by a custom AI service (Gemini / rule-based logic, as described by the project).
- Swagger / OpenAPI documentation.

## Tech Stack
| Area | Technology |
|---|---|
| Framework | ASP.NET Core Web API, .NET 8 |
| Language | C# |
| Database | SQL Server |
| Data access | Entity Framework Core (Code First) |
| Mapping | AutoMapper |
| Authentication | ASP.NET Core Identity, JWT Bearer |
| API documentation | Swagger / OpenAPI |

## Data Model Overview
The documented core entities are:
- **User:** identity and seller profile information.
- **Product:** name, price, description, condition, location, and seller relationship.
- **Category:** groups products for browsing.
- **Image:** stores image metadata and its related product.

## Getting Started
### Prerequisites
- .NET 8 SDK
- SQL Server (LocalDB or SQL Server Express)
- Visual Studio 2022 or VS Code

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/ahmadyoussefabuhassan/Bazar.git
   cd Bazar
   ```
2. Configure the local SQL Server connection string in your local `appsettings.json`. Do not commit database passwords or production credentials.
3. In Visual Studio Package Manager Console, apply migrations:
   ```powershell
   Update-Database
   ```
4. Run the API:
   ```bash
   dotnet run
   ```
5. Open the Swagger URL printed by the application (typically under `/swagger`).

## API Endpoint Snapshot
| Method | Endpoint | Purpose | Authentication |
|---|---|---|---|
| POST | `/api/Auth/register` | Register a user | No |
| POST | `/api/Auth/login` | Log in and receive a JWT | No |
| GET | `/api/Product` | Browse products and filters | No |
| POST | `/api/Product` | Create a product with images | Yes |
| POST | `/api/Chat/send` | Send a message to the assistant | No |
| GET | `/api/User/profile` | Read the current user's profile | Yes |

---
Maintained by Ahmad Youssef Abu Hassan.
