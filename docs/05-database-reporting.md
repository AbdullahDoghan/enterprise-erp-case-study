# Database & Reporting

## Database Architecture

The ERP runs on **Microsoft SQL Server** with a database-first approach. Entity Framework 6 maps ~400 entity types from the live schema, while **100+ stored procedures** handle reporting, complex calculations, and bulk data operations that would be impractical in LINQ.

```
┌─────────────────────────────────────────────────┐
│                  Application Layer               │
├────────────────────┬────────────────────────────┤
│   EF6 DbContext    │   Raw ADO.NET (WebDB)      │
│   (CRUD, joins)    │   (Complex queries, bulk)  │
├────────────────────┴────────────────────────────┤
│              SQL Server Database                 │
│  ┌──────────┐  ┌──────────────┐  ┌───────────┐  │
│  │  Tables  │  │ Stored Procs │  │  Views    │  │
│  │  400+    │  │    100+      │  │  (reports)│  │
│  └──────────┘  └──────────────┘  └───────────┘  │
└─────────────────────────────────────────────────┘
```

---

## Stored Procedure Domains

Stored procedures are organized by business domain. Each returns a strongly typed result mapped to a C# `*_Result` class.

| Domain | Example procedure purposes |
|--------|---------------------------|
| **Accounting** | Trial balance, profit & loss, balance sheet, subsidiary ledger, account statement |
| **Inventory** | Stock movement, balance by warehouse, item card, profit analysis |
| **HR** | Payroll summaries, attendance reports, leave balances, salary slips |
| **Sales & Purchase** | Invoice registers, supplier/customer statements |
| **Archive** | Document search and retrieval reports |
| **Shipping** | Voyage summaries, cargo billing reports |
| **Healthcare** | Asset barcode reports, hospital inventory |

---

## Typical Stored Procedure Work

Instead of publishing actual code, here is how I describe the work:

### Inventory Movement Reporting

Designed and maintained SQL Server stored procedures for inventory movement reporting, including unit conversions, purchases, sales, transfers, and stock balance calculations. Procedures accept branch, date range, and warehouse parameters and return consolidated movement data for report binding.

### Financial Statement Generation

Built stored procedures that aggregate journal entries across the chart of accounts hierarchy to produce trial balance, income statement, and balance sheet reports — with support for comparative periods and branch filtering.

### Subsidiary Ledger

Implemented procedures that drill down from account level to individual transaction details, supporting pagination and multi-currency display for finance team review.

---

## Entity Framework Usage

| Use Case | Approach |
|----------|----------|
| CRUD operations | EF6 `DbSet<T>` with LINQ |
| Simple lookups | EF6 with `.Include()` for navigation properties |
| Complex reports | Stored procedures via `context.Database.SqlQuery<T>()` |
| Bulk inserts/updates | Raw ADO.NET or specialized mapping libraries |
| Schema changes | Update EDMX from database, regenerate entities |

The `OnModelCreating` method intentionally throws `UnintentionalCodeFirstException` — confirming database-first discipline where the SQL schema is the source of truth.

---

## Reporting Engines

The system uses three report engines, reflecting years of evolution:

| Engine | Format | Primary Use |
|--------|--------|-------------|
| **Telerik Reporting** | `.cs` report definitions | New reports, interactive web viewer |
| **FastReport** | `.frx` XML definitions | Lightweight reports, PDF export |
| **Crystal Reports** | `.rpt` binary | Legacy reports maintained for continuity |

### Report Data Flow

```
User selects parameters (date, branch, account, item...)
        │
        ▼
Controller passes parameters to Stored Procedure
        │
        ▼
SQL Server returns result set
        │
        ▼
Result mapped to typed C# objects
        │
        ▼
Report engine binds data → renders PDF / HTML / Excel
```

---

## Multi-Branch Data Isolation

Every stored procedure and query includes **BranchID** as a parameter or filter. This is non-negotiable:

- Prevents cross-branch data leakage in reports
- Allows consolidated reporting when explicitly requested (multi-branch parameter)
- Propagated from authentication → service layer → SQL parameter

---

## Schema Management

Database changes follow a controlled process:

1. **Design** — new tables/columns/procedures planned with domain owner
2. **Script** — SQL scripts written and reviewed
3. **Apply** — executed on development/staging databases
4. **Update EDMX** — Entity Framework model refreshed from schema
5. **Map results** — new SP result types generated and wired in services
6. **Test** — reports and features validated against new schema

Pending changes are tracked in a dedicated migration folder for batch deployment.

---

## Why Stored Procedures Over LINQ?

| Reason | Explanation |
|--------|-------------|
| **Performance** | Complex joins across 10+ tables with aggregations run faster in SQL |
| **Stability** | Financial report logic doesn't change when C# code refactors |
| **DBA review** | Finance-critical queries can be reviewed and tuned independently |
| **Reusability** | Same procedure serves web reports, API endpoints, and Excel exports |
| **Legacy** | Years of business rules already encoded in SQL |

This is a deliberate architectural choice, not a workaround for weak ORM skills.
