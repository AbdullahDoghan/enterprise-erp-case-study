# Technical Stack

## Backend

| Technology | Role |
|------------|------|
| **C# / .NET Framework 4.6.1** | Primary language and runtime |
| **ASP.NET MVC 5** | Web framework, modular Areas architecture |
| **Entity Framework 6** | Database-first ORM for CRUD and entity navigation |
| **OWIN** | Middleware pipeline, JWT bearer authentication |
| **Hangfire** | Background job scheduling with SQL Server storage |
| **SignalR 2.x** | Real-time notifications to connected clients |

## Database

| Technology | Role |
|------------|------|
| **Microsoft SQL Server** | Primary data store |
| **Stored Procedures** | Reporting, complex business logic, bulk reads |
| **Raw ADO.NET** | Performance-critical paths alongside EF6 |
| **Database-first EDMX** | Entity model generated from live schema |

## Frontend

| Technology | Role |
|------------|------|
| **Razor Views** | Server-rendered UI |
| **Bootstrap 3** | Layout and responsive components |
| **jQuery** | DOM manipulation, AJAX calls |
| **Syncfusion EJ2** | Advanced grids, charts, and data controls |
| **TypeScript** | Typed client-side modules |

## Reporting

| Engine | Usage |
|--------|-------|
| **Telerik Reporting** | Primary report engine for new development |
| **FastReport Open Source** | Secondary engine, `.frx` report definitions |
| **Crystal Reports 13** | Legacy reports maintained for continuity |

## APIs & Integration

| Technology | Role |
|------------|------|
| **ASP.NET Web API / MVC JSON** | REST endpoints for mobile and external systems |
| **JWT (Bearer tokens)** | Stateless API authentication |
| **Newtonsoft.Json** | JSON serialization |
| **HttpClient** | Outbound calls to third-party APIs |
| **SendGrid** | Transactional email delivery |

## Data Processing

| Library | Role |
|---------|------|
| **EPPlus / SpreadsheetLight** | Excel import and export |
| **OpenXML SDK** | Document generation |
| **FastMember** | High-performance object-to-datareader mapping for bulk operations |

## DevOps & Monitoring

| Tool | Role |
|------|------|
| **Application Insights** | Telemetry and error tracking |
| **IIS** | Production hosting |
| **Visual Studio** | Primary IDE |
| **NuGet** | Package management |

## Localization

| Aspect | Detail |
|--------|--------|
| Primary language | Arabic (`ar`) |
| Additional languages | Turkish, English |
| Mechanism | `.resx` resource files, culture-aware formatting |

---

## Architecture Patterns in Practice

```
┌──────────────────────────────────────────────────┐
│  Pattern              │  Where Used               │
├───────────────────────┼───────────────────────────┤
│  Modular Monolith     │  MVC Areas per domain     │
│  Service Layer        │  In-process MicroServices │
│  Database-First       │  EF6 EDMX + SP mappings   │
│  Multi-tenancy        │  BranchID scoping         │
│  Background Jobs      │  Hangfire on SQL Server   │
│  Real-time Push       │  SignalR hubs             │
│  Dual Auth            │  Forms cookie + JWT       │
└──────────────────────────────────────────────────┘
```

---

## Why This Stack Matters

- **.NET Framework + MVC 5** — mature, stable, widely deployed in enterprise environments; demonstrates ability to work in large legacy codebases, not just greenfield .NET Core
- **Stored procedures** — shows comfort with SQL as a first-class development language, not just ORM-generated queries
- **Multiple report engines** — reflects real-world maintenance burden and pragmatic coexistence of old and new
- **Hangfire + SignalR** — async processing and real-time UX without over-engineering separate infrastructure
