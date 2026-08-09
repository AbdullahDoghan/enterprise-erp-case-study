# System Overview

## What It Is

A **multi-branch enterprise ERP** deployed as a single web application serving finance, operations, and HR teams across geographically distributed branches. Users interact through a browser-based interface; mobile devices and external systems connect through dedicated JSON APIs.

The platform is not a collection of microservices — it is a **modular monolith** where domain boundaries are expressed as isolated MVC areas, each owning its controllers, views, and business rules, while sharing a common database and authentication layer.

---

## Architecture

```
                    ┌─────────────────────┐
                    │   Browser Clients   │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │   ASP.NET MVC 5     │
                    │   (Modular Areas)   │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
     ┌────────▼────────┐ ┌─────▼─────┐ ┌───────▼───────┐
     │  MicroServices  │ │  WebDB    │ │  Report       │
     │  (In-process)   │ │  (Raw SQL)│ │  Engines      │
     └────────┬────────┘ └─────┬─────┘ └───────┬───────┘
              │                │                │
              └────────────────┼────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │   SQL Server        │
                    │   (Stored Procs +   │
                    │    EF6 Entities)    │
                    └─────────────────────┘

     Mobile / External ──► JSON APIs ──► Same service layer
     Background Jobs   ──► Hangfire  ──► SQL Server storage
     Real-time         ──► SignalR   ──► Notification hub
```

---

## Design Philosophy

### Branch-scoped multi-tenancy

Every transaction, report, and API call is scoped to a **branch context**. Branch ID flows from authentication through services to stored procedure parameters. This allows one deployment to serve dozens of branches without data leakage.

### Database-first with pragmatic escape hatches

The ORM (Entity Framework 6, database-first) handles CRUD and entity navigation. Complex reporting, bulk operations, and legacy business rules live in **SQL Server stored procedures** invoked alongside or instead of LINQ — a deliberate trade-off for performance and maintainability of financial logic.

### Layered but pragmatic

```
Controller  →  Service / MicroService  →  EF6 or Raw SQL / Stored Procedure
```

There is no strict repository pattern everywhere. The codebase favors **shipping working software** over architectural purity — but domain areas remain clearly separated.

### Multi-engine reporting

Reports accumulated over years of development. The system supports **Telerik Reporting** (primary), **FastReport**, and **Crystal Reports** side by side. New reports use the modern engine; legacy reports remain functional.

---

## Scale Indicators

| Dimension | Approximate scale |
|-----------|-------------------|
| MVC Areas (business modules) | 20+ |
| Entity model files | 400+ |
| Stored procedure mappings | 100+ |
| HR controllers alone | 40+ |
| Accounting controllers | 40+ |
| API controllers | 20+ |
| Supported languages | Arabic, Turkish, English |

---

## Target Users

- **Finance teams** — general ledger, journals, cheques, budgets, financial statements
- **Warehouse & sales staff** — inventory, purchasing, sales invoices, transfers
- **HR departments** — payroll, attendance, leave, loans, performance reviews
- **Healthcare operations** — hospital asset tracking, barcodes, pharmacy
- **Management** — cross-module dashboards and consolidated reports
- **Mobile/POS devices** — field sales, warehouse scanning via JSON APIs

---

## Key Takeaway

This is a **real production system** — not a tutorial project. It handles concurrent users, financial accuracy requirements, regulatory compliance (e.g. e-invoicing), and years of evolving business rules. Working on it means balancing new features, performance, and backward compatibility daily.
