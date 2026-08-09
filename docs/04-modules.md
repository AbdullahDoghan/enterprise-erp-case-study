# Modules I Worked On

The ERP is organized as **ASP.NET MVC Areas** — each area is a self-contained business domain with its own controllers, views, and rules. Below is an overview of the major modules and my involvement.

---

## Inventory & Item Transactions

**Scope:** Item master data, multi-unit definitions, pricing, manufacturing, and all stock movement operations.

| Function | Description |
|----------|-------------|
| Item master | Items, categories, units, barcodes, price levels |
| Sales | Sales invoices, returns, profit-by-price analysis |
| Purchasing | Purchase orders, goods receipt, supplier invoices |
| Warehouse | Inter-warehouse transfers, stock adjustments |
| Manufacturing | Bill of materials, production orders |

**My work:** Transaction workflows, unit conversion logic, inventory reporting stored procedures, sales/purchase API endpoints.

---

## Accounting & Finance

**Scope:** Full general ledger, subsidiary ledgers, vouchers, cheques, budgets, and financial statements.

| Function | Description |
|----------|-------------|
| Chart of accounts | Hierarchical account structure |
| Journal entries | Manual and system-generated postings |
| Vouchers & cheques | Payment/receipt documents, cheque lifecycle |
| Budgets | Budget planning and variance tracking |
| Financial reports | Trial balance, P&L, balance sheet, subsidiary ledger |

**My work:** Report stored procedures, voucher posting logic, integration points where inventory transactions auto-post to GL.

---

## Human Resources

**Scope:** One of the largest modules — payroll, attendance, leave, loans, reviews, and employee self-service.

| Function | Description |
|----------|-------------|
| Payroll | Salary calculation, deductions, overtime |
| Attendance | Time tracking, shift management |
| Leave | Leave requests, balances, approvals |
| Loans & advances | Employee loan lifecycle |
| Performance | Reviews and evaluations |
| Employee portal | Self-service for leave, salary slips, approvals |

**My work:** HR reporting procedures, portal API endpoints, payroll-related data queries.

---

## APIs (Mobile & External)

**Scope:** JSON REST APIs consumed by mobile apps, POS devices, and external systems.

| API Group | Endpoints |
|-----------|-----------|
| Sales & Purchase | Invoice creation, returns, receipt |
| Inventory | Items, stock levels, warehouse operations |
| Customers & Persons | Customer lookup, balance inquiry |
| Accounting | Account balances, transaction history |
| Reports | Parameterized report data for mobile rendering |
| Device management | Device registration, counter sync |

**My work:** API controller development, standardized response wrappers, JWT authentication, branch/device context handling.

---

## Configuration & Security

**Scope:** System-wide settings, branch setup, user permissions, constants.

| Function | Description |
|----------|-------------|
| Branch configuration | Per-branch settings, fiscal year, defaults |
| User & role management | Permissions, access control |
| System constants | Shared lookup values across modules |

---

## Healthcare Operations

**Scope:** Hospital asset management, barcode tracking, pharmacy integration.

| Function | Description |
|----------|-------------|
| Asset tracking | Hospital equipment registration and movement |
| Barcode operations | Scanning workflows for asset identification |
| Pharmacy | Clinic pharmacy inventory and dispensing |

---

## Shipping & Logistics (Torod)

**Scope:** Voyage management, cargo billing, shipping documentation.

| Function | Description |
|----------|-------------|
| Voyages | Ship/voyage scheduling and tracking |
| Cargo billing | Freight charges and invoicing |
| Shipping reports | Voyage summaries, cargo manifests |

---

## Work-in-Progress (Construction)

**Scope:** Construction project management — sites, purchase orders, performance tracking.

| Function | Description |
|----------|-------------|
| Project sites | Site setup and progress |
| Material requests | PO generation from project needs |
| Performance | Contractor/subcontractor performance metrics |

---

## Supporting Modules

| Module | Purpose |
|--------|---------|
| **Archive** | Document management and retrieval |
| **Correspondence** | Internal/external correspondence tracking |
| **Reservation** | Room and resource booking |
| **Recruitment** | Hiring portal and applicant tracking |
| **Permissions** | Fine-grained access control |
| **Reporting** | Cross-module report hosting and parameters |

---

## Cross-Module Complexity

ERP features rarely stay inside one module. Examples:

```
Sales Invoice  →  Inventory (stock deduction)
              →  Accounting (GL posting)
              →  Tax compliance (e-invoice generation)
              →  Reporting (sales analysis)

Purchase Receipt  →  Inventory (stock addition)
                 →  Accounting (AP posting)
                 →  Supplier balance update
```

Working effectively requires understanding **how modules interact**, not just coding within a single area.
