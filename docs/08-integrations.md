# Integrations

## Overview

The ERP does not operate in isolation. It connects to government systems, email services, mobile devices, external project management tools, and real-time notification channels. Each integration has distinct reliability, authentication, and error-handling requirements.

---

## Integration Map

```
┌─────────────────────────────────────────────────────────┐
│                    Enterprise ERP                        │
├──────────┬──────────┬──────────┬──────────┬──────────────┤
│  ZATCA   │ SendGrid │ SignalR  │ Project  │  Mobile/POS  │
│ E-Invoice│  Email   │ Real-time│ Manager  │  Devices     │
│  (HTTP)  │  (HTTP)  │ (WS)     │  API     │  (REST)      │
└──────────┴──────────┴──────────┴──────────┴──────────────┘
```

---

## ZATCA E-Invoicing (Saudi Arabia)

**Regulatory requirement:** Saudi businesses must submit electronic invoices to the ZATCA (Zakat, Tax and Customs Authority) platform.

| Aspect | Detail |
|--------|--------|
| **Direction** | Outbound — ERP sends invoice data to ZATCA API |
| **Trigger** | Automatic on sales invoice creation/posting |
| **Protocol** | HTTPS REST API with specific XML/JSON payload format |
| **Authentication** | Certificate-based or token-based (per ZATCA phase) |
| **Error handling** | Failed submissions logged, retried, and flagged for manual review |

**My involvement:** Integration service that transforms internal invoice data to ZATCA-compliant format, handles API response parsing, and updates invoice status (accepted, rejected, pending).

---

## Email Delivery (SendGrid)

| Aspect | Detail |
|--------|--------|
| **Direction** | Outbound |
| **Use cases** | Password reset, report delivery, notification alerts, recruitment emails |
| **Protocol** | SendGrid REST API |
| **Implementation** | Centralized email helper service used across all modules |

---

## Real-Time Notifications (SignalR)

| Aspect | Detail |
|--------|--------|
| **Direction** | Server → Client push |
| **Use cases** | Export ready, approval requests, system alerts, chat-style notifications |
| **Implementation** | SignalR hub with notification service |
| **Client support** | Web browsers connected to the ERP |

**Flow:**
```
Business event occurs (e.g. report export completes)
        │
        ▼
NotificationService creates notification record
        │
        ▼
SignalR hub pushes to connected user's browser
        │
        ▼
UI displays toast/banner notification
```

---

## Project Manager API

| Aspect | Detail |
|--------|--------|
| **Direction** | Bidirectional |
| **Purpose** | External construction project management system syncs material requests, project status, and budget data |
| **Protocol** | JSON REST API (dedicated MVC Area) |
| **Key operations** | Material request submission, PO generation, project progress updates |

**My involvement:** API endpoint design, material request service logic, data mapping between ERP items/projects and external system identifiers.

---

## Mobile & POS Device Integration

| Aspect | Detail |
|--------|--------|
| **Direction** | Client → Server |
| **Devices** | Android tablets/phones, dedicated POS terminals, warehouse scanners |
| **Protocol** | JSON REST over HTTPS |
| **Authentication** | JWT tokens with device registration |
| **Key features** | Offline-tolerant design (device counter), branch-scoped data, print data formatting |

Not a third-party integration per se, but architecturally significant — 20+ API controllers serving diverse device types with different screen sizes and capabilities.

---

## Excel Import/Export

| Aspect | Detail |
|--------|--------|
| **Libraries** | EPPlus, SpreadsheetLight, OpenXML SDK |
| **Import use cases** | Bulk item creation, price updates, employee data import |
| **Export use cases** | Report downloads, data extracts for external analysis |
| **Validation** | Server-side validation of imported rows with detailed error reporting per row |

---

## Application Insights (Telemetry)

| Aspect | Detail |
|--------|--------|
| **Direction** | Outbound — app sends telemetry to Azure |
| **Data captured** | Request duration, exceptions, dependency calls, custom events |
| **Value** | Production performance monitoring and error alerting |

---

## Integration Design Principles

| Principle | Application |
|-----------|-------------|
| **Fail gracefully** | Integration failure never blocks core business operation (e.g. invoice saves even if e-invoice submission fails) |
| **Retry with backoff** | Transient HTTP failures retried automatically |
| **Audit trail** | Every outbound integration call logged with request/response |
| **Idempotency awareness** | Duplicate submissions detected and handled |
| **Configuration-driven** | Integration endpoints and credentials in config, not hardcoded |
| **Async where possible** | Long-running integrations offloaded to background jobs |

---

## Integration Complexity Example

**Sales invoice → ZATCA submission (described):**

```
1. User creates and posts sales invoice in ERP
2. Invoice saved to database (inventory deducted, GL posted)
3. ZATCA service triggered asynchronously
4. Invoice data transformed to UBL/XML format
5. Cryptographic stamp applied (compliance requirement)
6. HTTP POST to ZATCA clearance/reporting API
7. Response parsed — UUID, QR code data, clearance status
8. Invoice record updated with ZATCA reference
9. QR code available for printing on invoice
10. If failed → queued for retry, flagged in admin dashboard
```

This single workflow touches business logic, cryptography, HTTP integration, async processing, and UI — a microcosm of ERP integration complexity.
