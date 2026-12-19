# GRIT Corporate Web

**A bilingual corporate website and content management system for [GRIT Geographic Risk and Information Technologies](https://www.grit.com.tr/).**

[![Live website](https://img.shields.io/badge/Live%20website-grit.com.tr-137C80)](https://www.grit.com.tr/)
[![Build](https://github.com/alikorogluts/grit-corporate-web/actions/workflows/build.yml/badge.svg)](https://github.com/alikorogluts/grit-corporate-web/actions/workflows/build.yml)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-9.0-512BD4?logo=dotnet&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-EF%20Core-4479A1?logo=mysql&logoColor=white)

## Project overview

GRIT's public website presents the company's services, products and news in Turkish and English. Its protected administration area supports management of website content. The site was developed as a real client project and is available at **[grit.com.tr](https://www.grit.com.tr/)**.

## Interface screenshots

Real captures from the live corporate website, taken on 19 December 2026.

| Homepage | Product catalog |
| --- | --- |
| [![GRIT public homepage](docs/screenshots/home.jpg)](docs/screenshots/home.jpg) | [![GRIT product catalog](docs/screenshots/products.jpg)](docs/screenshots/products.jpg) |

[Visit the live site](https://www.grit.com.tr/).

## Key capabilities

| Area | Implementation |
| --- | --- |
| Corporate website | Responsive Razor views for company information, products, services and news |
| Internationalization | Turkish and English content, route-based localization and resource files |
| Content administration | Admin area for managing published news and site content |
| Data access | Entity Framework Core with MySQL and Pomelo |
| Authentication | Cookie authentication, session handling and BCrypt password hashing |
| Discoverability | Language-specific pages, metadata and SEO-oriented routing |

## Architecture

```mermaid
flowchart LR
    A["Public website / Admin UI"] --> B["ASP.NET Core MVC"]
    B --> C["Services"]
    C --> D["Repositories"]
    D --> E["EF Core / MySQL"]
    B --> F["Localization resources"]
```

| Directory | Purpose |
| --- | --- |
| [Controllers](Controllers/) | Public request handling and page routing |
| [Views](Views/) | Razor views, layouts and page components |
| [Areas/Admin](Areas/Admin/) | Administration controllers and views |
| [Services](Services/) and [Repositories](Repositories/) | Application operations and data access |
| [Data](Data/) and [Migrations](Migrations/) | EF Core model, schema history and seed configuration |
| [Resources](Resources/) | Turkish and English localization |
| [wwwroot](wwwroot/) | Styles, scripts, images and other static assets |

## Development setup

Use the .NET 9 SDK, EF Core 9 CLI and a **separate local MySQL database**. The database provider detects the server version, so MySQL must be reachable during configuration.

```bash
dotnet restore GRIT.Web.csproj
dotnet build GRIT.Web.csproj --no-restore
```

Supply the following settings through your local environment or a development secret store:

| Configuration key | Purpose |
| --- | --- |
| `ConnectionStrings__DefaultConnection` | Development MySQL connection string |
| `SeedData__AdminUser__FullName` | Development administrator's display name |
| `SeedData__AdminUser__Email` | Development administrator's email |
| `SeedData__AdminUser__PasswordHash` | BCrypt hash for a development administrator |

Review the existing migration and seed data before applying them; local settings do not rewrite migration history. Never use the live client's database or credentials for local tests.

```bash
dotnet ef database update --project GRIT.Web.csproj
dotnet run --project GRIT.Web.csproj
```

Open the URL printed by ASP.NET Core. Check the two language routes and news detail pages against the development database.

## Project status

- **Live client website:** [grit.com.tr](https://www.grit.com.tr/)
- **Build verification:** GitHub Actions compiles the web project. This is not a full production integration test.
- This repository documents the application; it does not provide deployment credentials or customer data.

---

Developed by **Ali Köroğlu**.
