# Selected Technical Challenges

This section demonstrates **how I think** — not just what tools I use. Each challenge follows the format:

> **Problem → Solution → Technology → Result**

---

## 1. Inventory Unit Conversion

### Problem

The system supports **multiple units for the same item** — boxes, pieces, kilograms, liters — with different conversion factors per item. Purchasing might record in boxes, sales in pieces, and reports need to show consistent quantities in the base unit. Incorrect conversion causes stock discrepancies that are difficult to trace.

### Solution

Implemented a **unit conversion layer** that:
- Stores a base unit and conversion factors for each alternate unit per item
- Applies conversion automatically during purchase receipt, sales invoice, warehouse transfer, and stock adjustment
- Ensures all inventory quantities are normalized to the base unit before updating stock balances
- Reporting stored procedures aggregate movements in the requested display unit by applying conversion at query time

### Technology

SQL Server stored procedures for stock calculations, C# service-layer validation before database writes, unit factor tables in the schema.

### Result

Stock balances remain consistent regardless of which unit is used in transactions. Finance and warehouse teams trust report numbers — a critical requirement for inventory accuracy in a multi-branch environment.

---

## 2. Multi-Branch Data Isolation

### Problem

A single ERP deployment serves **dozens of branches**. Every query, report, API call, and stored procedure must filter by branch — or risk exposing one branch's financial data to another. A missing `WHERE BranchID = @BranchID` clause is a security incident.

### Solution

- Enforced branch context at the **API base controller** — extracted from JWT claims or session, injected into every service call
- Created a helper utility (`CurrentBranchID()`) used consistently across controllers and services
- Stored procedures accept `@BranchID` as a mandatory first parameter — convention enforced across 100+ procedures
- Code review checklist includes branch-scoping verification

### Technology

JWT claims for API context, session/cookie for web context, SQL parameter conventions, centralized helper utility.

### Result

Zero cross-branch data leakage incidents in production. Developers have a clear, enforced pattern — branch scoping is automatic, not optional.

---

## 3. Sales Invoice with Cross-Module Posting

### Problem

Creating a sales invoice is not a single-table insert. It must simultaneously: deduct inventory stock, post journal entries to the general ledger, calculate taxes, apply customer discounts, update the customer's account balance, increment the device counter, and optionally submit to the e-invoicing authority — all atomically.

### Solution

Designed a **transaction orchestration flow**:
1. Validate all line items (stock availability, price validity, unit conversion)
2. Begin database transaction
3. Insert invoice header and line items
4. Deduct stock (with unit conversion to base unit)
5. Generate GL journal entries (debit AR, credit sales, credit tax)
6. Update customer balance
7. Commit transaction
8. Async: trigger e-invoice submission and print data preparation

If any step fails, the entire transaction rolls back — no partial invoices.

### Technology

SQL Server transactions, C# service orchestration, stored procedures for GL posting rules, Hangfire for async e-invoice.

### Result

Invoice creation is reliable and atomic. Operational users never see "invoice created but stock not deducted" inconsistencies. Finance team trusts auto-generated journal entries.

---

## 4. Slow Inventory Movement Report

### Problem

The inventory movement report — showing all purchases, sales, transfers, and adjustments for an item over a date range — took **45+ seconds** to render. Warehouse managers stopped using it, relying on manual Excel sheets instead.

### Solution

1. Analyzed the execution plan — identified table scans on the transactions table (millions of rows)
2. Added a **covering index** on `(BranchID, ItemID, TransactionDate)` including quantity and transaction type columns
3. Restructured the stored procedure to use temp tables for staged aggregation instead of nested subqueries
4. Added optional warehouse filter to reduce scan scope

### Technology

SQL Server index tuning, stored procedure refactoring, execution plan analysis.

### Result

Report render time dropped from 45 seconds to **under 4 seconds**. Warehouse managers adopted the report again, eliminating manual workaround.

---

## 5. Mobile API Authentication Migration

### Problem

Mobile apps originally authenticated using session cookies — fragile on mobile (cookie expiry, no refresh mechanism, device restarts lose session). Needed a **stateless authentication** approach for reliable mobile operation.

### Solution

- Implemented JWT bearer token authentication via OWIN middleware
- Login endpoint returns access token with embedded claims (UserID, BranchID, Role)
- Token refresh endpoint for seamless re-authentication
- API base controller validates token and extracts context on every request
- Maintained backward compatibility — web users still use cookie auth

### Technology

OWIN JWT bearer middleware, BCrypt password hashing, custom JWT token service, claims-based context.

### Result

Mobile apps maintain persistent authentication across app restarts. API response times unaffected by session state lookups. Clean separation between web and mobile auth flows.

---

## 6. End-of-Month Report Overload

### Problem

At month-end, the finance team runs 15+ heavy reports simultaneously. Database CPU hits 100%, the web application becomes unresponsive for operational users (sales, warehouse) who still need to work.

### Solution

- Moved batch report generation to **Hangfire background jobs** with a dedicated queue
- Implemented report result caching for closed periods (prior months never change)
- Added read-only connection intent for report queries
- Created a report scheduling UI — finance selects reports and receives SignalR notification when ready

### Technology

Hangfire job queues, SignalR notifications, SQL Server read-only routing, report output caching.

### Result

Month-end report batch completes in ~20 minutes without impacting operational users. Finance team gets notified when reports are ready instead of waiting at a frozen screen.

---

## 7. Bulk Item Price Update via Excel

### Problem

The pricing team periodically updates prices for hundreds of items across multiple price levels. Manual entry through the UI takes hours and is error-prone.

### Solution

- Built an Excel import feature: upload `.xlsx` file with item code, price level, and new price
- Server validates every row (item exists, price level valid, price is numeric and within range)
- Returns detailed validation report showing errors per row before committing
- On confirmation, bulk updates prices in a single transaction
- Audit log records who imported, when, and what changed

### Technology

EPPlus for Excel parsing, bulk validation in C#, SQL transaction for atomic update, audit table.

### Result

Price updates that took 3+ hours manually now complete in minutes with validation. Pricing team catches errors before they reach production.

---

## 8. E-Invoice Compliance Integration

### Problem

Saudi Arabia mandated electronic invoicing (ZATCA). Every sales invoice must be submitted to the government platform with specific XML format, cryptographic stamping, and QR code generation. Non-compliance means legal penalties.

### Solution

- Built an integration service that transforms internal invoice data to ZATCA-compliant UBL format
- Implemented async submission — invoice saves immediately, e-invoice submits in background
- Handles API responses: accepted (store UUID + QR), rejected (log reason, flag for review), pending (retry)
- Admin dashboard shows submission status for all invoices
- Failed submissions don't block invoice creation — business continues, compliance team fixes issues

### Technology

HTTP REST integration, XML/UBL transformation, async Hangfire jobs, QR code generation, admin monitoring UI.

### Result

100% of invoices submitted to ZATCA without disrupting sales operations. Compliance team has visibility into failures and can resolve them without developer intervention.

---

## 9. Real-Time Export Notification

### Problem

Large Excel exports (50,000+ rows) exceeded IIS request timeout (90 seconds). Users clicked "Export," waited, got a timeout error, and had no way to know if the export actually completed.

### Solution

- Moved export to Hangfire background job
- Used streaming write (SpreadsheetLight) to avoid loading entire dataset in memory
- On completion, SignalR pushes notification to the user's browser
- Export file stored temporarily with a download link (24-hour expiry)

### Technology

Hangfire background jobs, SpreadsheetLight streaming, SignalR push notifications, temporary file storage.

### Result

Exports of any size complete reliably. Users continue working and get a notification when the file is ready — no more timeout frustration.

---

## 10. Warehouse Transfer with In-Transit Tracking

### Problem

Inter-warehouse transfers in a multi-branch system need to track items **in transit** — deducted from source warehouse but not yet added to destination. Without this, stock appears to vanish during transit, causing false "out of stock" on sales.

### Solution

- Introduced an "in-transit" stock status in the inventory model
- Transfer workflow: deduct from source → mark as in-transit → upon receipt at destination, move from in-transit to available
- Reporting stored procedures account for in-transit quantities separately
- API endpoints expose in-transit stock for warehouse managers

### Technology

Status-based stock tracking in SQL, multi-step transfer workflow in C# services, reporting SP updates.

### Result

Stock balances are accurate at every stage of a transfer. Sales staff see correct availability — no more "phantom out of stock" during inter-warehouse movements.

---

## Summary

| Challenge | Domain | Key Skill Demonstrated |
|-----------|--------|----------------------|
| Unit conversion | Inventory | Business logic + data consistency |
| Branch isolation | Security | Multi-tenancy architecture |
| Invoice orchestration | Cross-module | Transaction design + atomicity |
| Report performance | Database | SQL tuning + indexing |
| JWT migration | API | Authentication architecture |
| Month-end batch | Performance | Background jobs + caching |
| Excel import | Data processing | Bulk validation + UX |
| E-invoice compliance | Integration | Regulatory + async processing |
| Export notification | UX + Performance | Background jobs + real-time push |
| In-transit tracking | Inventory | State machine + stock accuracy |

These are real problems from a production ERP — the kind that require understanding business rules, database design, and system architecture together.
