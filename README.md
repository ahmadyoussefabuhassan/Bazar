# Bazar — Marketplace REST API

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?style=for-the-badge&logo=dotnet)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver)
![Project](https://img.shields.io/badge/Type-Portfolio-0284C7?style=for-the-badge)

A **Customer-to-Customer marketplace backend** built with C# and ASP.NET Core Web API on .NET 8. The application supports account registration and login, product browsing and management, categories, seller profiles, product image uploads, and a rule-based marketplace chat assistant.

## 📌 Table of Contents
- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Technology Stack](#-technology-stack)
- [API Reference](#-api-reference)
- [Database Model](#-database-model)
- [Getting Started](#-getting-started)
- [Configuration and Security](#-configuration-and-security)
- [Known Limitations](#-known-limitations)

## 🎯 Overview

Bazar is structured as a layered backend solution. HTTP requests enter through the API project, application services handle use cases, domain entities represent marketplace concepts, and Infrastructure implements SQL Server persistence and repositories.

## ✨ Features

| Feature | Description |
|---|---|
| Authentication | Registration and login using ASP.NET Core Identity and JWT. |
| Product Catalog | Browse products and retrieve individual product details. |
| Product Management | Authenticated product creation, image upload and deletion. |
| Search & Filters | Search by text and filter by category and price range. |
| Categories | List categories and create new categories. |
| Seller Profiles | View seller profiles and manage the current user's profile. |
| Chat Endpoint | Receives a message and returns a rule-based assistant response. |

## 🏛️ Architecture

| Project | Responsibility |
|---|---|
| **Bazar.Api** | Controllers, authentication configuration, Swagger, dependency injection and startup. |
| **Bazar.Application** | DTOs, service interfaces, AutoMapper profile and application services. |
| **Bazar.Domain** | Entities, enums, JWT settings and repository contracts. |
| **Bazar.Infrastracture** | EF Core DbContext, SQL Server migrations and repository implementations. |

**Request flow:** Client → API Controller → Application Service → Repository → SQL Server

## 🧰 Technology Stack

| Category | Technology |
|---|---|
| Language / Runtime | C#, .NET 8 |
| Web Framework | ASP.NET Core Web API |
| Database | Microsoft SQL Server |
| ORM | Entity Framework Core |
| Authentication | ASP.NET Core Identity, JWT Bearer |
| Mapping | AutoMapper |
| API Documentation | Swagger / OpenAPI |

## 🔌 API Reference

Routes below are taken from the current controller definitions.

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | /api/Auth/register | Register a user | Public |
| POST | /api/Auth/login | Authenticate and receive a token | Public |
| GET | /api/Product | Browse; accepts search, category, minPrice, maxPrice | Public |
| GET | /api/Product/{id} | Retrieve product details | Public |
| POST | /api/Product | Create product using multipart form data | Authenticated |
| DELETE | /api/Product/{id} | Delete a product; ownership checked in service | Authenticated |
| GET | /api/Category | List categories | Public |
| POST | /api/Category | Create category | No role policy currently applied in controller |
| GET | /api/User/profile | Get current user's profile | Authenticated |
| PUT | /api/User/profile | Update profile using multipart form data | Authenticated |
| GET | /api/User/{id} | View seller profile | Public |
| POST | /api/Chat/send | Send JSON body with a Message property | Public |

### Chat Request Example

~~~json
{
  "message": "How can I buy a product?"
}
~~~

## 🗃️ Database Model

| Entity | Purpose |
|---|---|
| User | Account and seller information. |
| Product | Listing, price, condition, description and location. |
| Category | Product classification. |
| Images | Product image metadata and main-image flag. |

## 🚀 Getting Started

### Prerequisites
- .NET 8 SDK
- SQL Server, SQL Server Express or LocalDB
- Visual Studio 2022 or compatible .NET CLI
- EF Core CLI tools for migrations

### 1. Clone

~~~bash
git clone https://github.com/ahmadyoussefabuhassan/Bazar.git
cd Bazar
~~~

### 2. Configure Local Settings

Set these values using .NET user-secrets or environment variables:

| Key | Purpose |
|---|---|
| ConnectionStrings:DefaultConnection | SQL Server connection |
| JWT:Key | Strong random JWT signing key |
| JWT:Issuer | Token issuer |
| JWT:Audience | Token audience |
| Gemini:ApiKey | Passed to AI service constructor; current AI service does not call Gemini |

### 3. Restore and Build

~~~bash
dotnet restore Bazar.sln
dotnet build Bazar.sln
~~~

### 4. Apply Migrations

~~~bash
dotnet ef database update --project Bazar.Infrastracture/Bazar.Infrastracture.csproj --startup-project Bazar.Api/Bazar.Api.csproj
~~~

### 5. Run the API

~~~bash
dotnet run --project Bazar.Api/Bazar.Api.csproj
~~~

Open Swagger at /swagger on the local URL printed by ASP.NET Core.

## 🔐 Configuration and Security

- Rotate the JWT signing key previously committed to this repository.
- Store database credentials and signing keys in user-secrets or environment variables.
- Restrict category creation with an administrator authorization policy before production use.
- Review RequireHttpsMetadata = false in JWT configuration before production deployment.
- Validate uploaded file size, content type and extension before storing images.

## ⚠️ Known Limitations

- The chat service currently returns predefined rule-based responses. The constructor receives a Gemini API key, but the current implementation does not call the Gemini API.
- The category controller contains a comment saying creation is admin-only, but the action does not currently apply an authorization attribute.
- Product image cleanup on product deletion is not implemented in the reviewed service.

---

**Maintainer:** Ahmad Youssef Abu Hassan
