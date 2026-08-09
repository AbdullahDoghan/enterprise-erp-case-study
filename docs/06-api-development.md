# API Development

## Overview

The ERP exposes a **JSON REST API layer** consumed by mobile applications, POS terminals, warehouse scanning devices, and external systems. APIs live in a dedicated MVC Area alongside the web UI, sharing the same service layer and database.

---

## API Architecture

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Mobile App  │     │  POS Device  │     │  External    │
│              │     │              │     │  System      │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       └────────────────────┼────────────────────┘
                            │  HTTPS + JSON
                            ▼
                 ┌─────────────────────┐
                 │   API Controllers   │
                 │   (ApiBaseController)│
                 └──────────┬──────────┘
                            │
                 ┌──────────▼──────────┐
                 │  ResponseResult<T>  │
                 │  (Standard wrapper) │
                 └──────────┬──────────┘
                            │
              ┌─────────────┼─────────────┐
              ▼             ▼             ▼
         MicroServices    WebDB      Stored Procs
```

---

## API Groups

| Group | Purpose | Example Operations |
|-------|---------|-------------------|
| **Sales** | Mobile sales invoicing | Create invoice, returns, customer lookup |
| **Purchase** | Goods receipt on device | Receive items, supplier invoice |
| **Inventory** | Stock inquiry & movement | Item search, stock balance, transfers |
| **Warehouse** | Warehouse-specific ops | Bin management, stock counts |
| **Items** | Item master data | Item details, barcodes, units, prices |
| **Customers** | Customer management | Search, balance, credit limit |
| **Accounting** | Financial data access | Account balances, transaction history |
| **Reports** | Mobile report data | Parameterized data for on-device rendering |
| **Device** | Device registration | Device code, counter sync, settings |
| **User** | Authentication | Login, token refresh, profile |

---

## Standard Response Envelope

All API endpoints return a consistent wrapper:

```
ResponseResult<T>
├── Success      (bool)
├── Message      (string — error or info)
├── Data         (T — typed payload)
└── StatusCode   (HTTP-equivalent code)
```

This gives mobile clients predictable error handling — they never parse raw exceptions or inconsistent JSON shapes.

---

## Authentication

The system supports **dual authentication**:

| Method | Used By | Mechanism |
|--------|---------|-----------|
| **Forms Authentication** | Web browser users | Cookie-based session |
| **JWT Bearer Token** | Mobile apps, external APIs | OWIN JWT middleware |

### JWT Flow

```
1. Client sends credentials → /api/auth/login
2. Server validates → returns JWT access token
3. Client includes token in Authorization header
4. OWIN middleware validates token on each request
5. BranchID and UserID extracted from claims
```

Token service handles generation, validation, and expiry. BCrypt hashes passwords at rest.

---

## Context Propagation

Every API request carries implicit context that flows through the entire call stack:

| Context | Source | Used For |
|---------|--------|----------|
| **BranchID** | JWT claim or device config | Data isolation |
| **UserID** | JWT claim | Audit trail, permissions |
| **DeviceID** | Request header | Device-specific settings, counter |
| **LangCode** | Request header or default | Localized messages |

API base controller extracts this context before any business logic executes — preventing developers from accidentally querying cross-branch data.

---

## Project Manager API

A separate API surface (`ProjectMangerAPI`) serves an external project management system:

| Endpoint Area | Purpose |
|---------------|---------|
| Material requests | PO generation from project material needs |
| Project data | Site info, progress, budget status |
| Integration sync | Bidirectional data exchange |

This demonstrates experience building **B2B integration APIs** where contract stability and error handling are critical.

---

## API Development Practices

| Practice | Detail |
|----------|--------|
| **Consistent naming** | RESTful routes, verb-noun conventions |
| **Input validation** | Model validation before service calls |
| **Error logging** | All exceptions logged with request context |
| **Branch scoping** | Enforced at base controller level |
| **Versioning awareness** | Breaking changes coordinated with mobile team |
| **Documentation** | Endpoint contracts shared with mobile developers |

---

## Example: Sales Invoice API (Described, Not Code)

**Endpoint purpose:** Allow a mobile sales agent to create a sales invoice from the field.

**Request carries:** Customer ID, line items (item ID, quantity, unit, price), payment method, device counter.

**Server processing:**
1. Validate branch and user permissions
2. Resolve item units and apply conversion factors
3. Check stock availability in assigned warehouse
4. Calculate totals, taxes, discounts
5. Create invoice record and deduct inventory
6. Post accounting entries (GL)
7. Trigger e-invoice generation if applicable
8. Return invoice number and print data

**Response:** Standard `ResponseResult<SalesInvoiceDto>` with invoice details ready for mobile printing.

This single API call touches inventory, accounting, tax compliance, and device counter — typical ERP API complexity.
