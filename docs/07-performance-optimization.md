# Performance & Optimization

## Context

An ERP system with 400+ entities, 100+ stored procedures, and dozens of concurrent users across multiple branches faces performance pressure daily. Reports that scan millions of transaction rows, APIs called from mobile devices on slow networks, and end-of-month batch processing all demand deliberate optimization.

---

## Optimization Strategies

### 1. Stored Procedure Tuning

The primary performance lever for reporting and complex reads.

| Technique | When Applied |
|-----------|-------------|
| Index analysis | Slow report identified in production |
| Query plan review | Execution plan shows table scans |
| Procedure refactoring | Breaking monolithic SPs into staged temp tables |
| Parameter sniffing fixes | Inconsistent performance with different inputs |
| Covering indexes | Frequently queried columns in report SPs |

**Example outcome:** An inventory movement report that took 45 seconds was reduced to under 4 seconds by adding a covering index on `(BranchID, TransactionDate, ItemID)` and restructuring the join order.

---

### 2. Bulk Data Mapping

For operations that transform large datasets (imports, exports, batch updates), standard EF `.AddRange()` is too slow.

| Approach | Tool | Use Case |
|----------|------|----------|
| FastMember | Object-to-DataReader mapping | Bulk insert via SqlBulkCopy |
| Raw ADO.NET | Direct SqlCommand | Batch updates without EF overhead |
| Table-valued parameters | SQL Server TVPs | Passing collections to stored procedures |

---

### 3. Background Job Offloading

Not everything needs to happen synchronously in the HTTP request.

| Job | Schedule | Purpose |
|-----|----------|---------|
| Daily item check | Daily at midnight | Validate item data consistency |
| Document expiry check | Daily | Alert on expiring documents/licenses |
| Batch report generation | On-demand via Hangfire | Large reports without blocking UI |

**Hangfire** stores job state in SQL Server — no separate infrastructure needed. Failed jobs are retried automatically with configurable policies.

---

### 4. API Response Optimization

Mobile clients on cellular networks need lean responses.

| Technique | Detail |
|-----------|--------|
| Pagination | Large lists returned in pages, not full datasets |
| Selective fields | DTOs expose only fields the mobile UI needs |
| Compression | HTTPS-level compression for JSON payloads |
| Caching | Static lookup data (units, categories) cached client-side |

---

### 5. Report Performance

Reports are the most common performance complaint in ERP systems.

```
Optimization hierarchy:
1. Can a stored procedure do the aggregation? → Move logic to SQL
2. Can we add/restructure indexes? → DBA collaboration
3. Can we pre-aggregate? → Summary tables updated by nightly jobs
4. Can we paginate the report? → Show first page fast, load rest async
5. Can we export instead of render? → Excel export for large datasets
```

---

### 6. Connection Management

| Pattern | Detail |
|---------|--------|
| Connection pooling | Default ADO.NET pooling, tuned max pool size |
| Short-lived connections | Open late, close early in WebDB utility |
| Avoid N+1 queries | `.Include()` in EF or JOIN in SPs |
| Read-only routing | Heavy reports use read-intent connections where available |

---

## Real-World Performance Scenarios

### End-of-Month Financial Close

**Problem:** Finance team runs 15+ reports simultaneously at month-end. Database CPU spikes to 100%, web app becomes unresponsive.

**Approach:**
- Staggered report execution via Hangfire queue
- Read-only connection routing for report queries
- Identified 3 report SPs with missing indexes — added covering indexes
- Implemented report result caching for static-period reports (prior months)

**Result:** Month-end report batch completes in 20 minutes instead of 2+ hours; web app remains responsive for operational users.

---

### Mobile API Under Load

**Problem:** Sales team (30+ devices) creates invoices simultaneously during peak hours. API response times degrade from 200ms to 8+ seconds.

**Approach:**
- Profiled the invoice creation path — bottleneck was sequential stock checks per line item
- Refactored to batch stock validation in a single SP call
- Added database index on stock table for `(BranchID, WarehouseID, ItemID)`
- Moved e-invoice generation to async Hangfire job (non-blocking)

**Result:** Invoice creation API stabilized at 300–500ms under peak load.

---

### Large Excel Export

**Problem:** Exporting 50,000+ row inventory report to Excel timed out the HTTP request (IIS 90-second limit).

**Approach:**
- Moved export to Hangfire background job
- Used SpreadsheetLight for streaming write (no full dataset in memory)
- User receives SignalR notification when export is ready
- Download link expires after 24 hours

**Result:** Exports of any size complete reliably; user gets notified instead of staring at a spinner.

---

## Monitoring

| Tool | What It Catches |
|------|----------------|
| **Application Insights** | Slow requests, exceptions, dependency timing |
| **SQL Server DMVs** | Query stats, missing index suggestions |
| **Hangfire Dashboard** | Failed/retried jobs, queue depth |
| **Custom ErrorLogger** | Application-level errors with stack traces and context |

---

## Performance Mindset

Performance in ERP is not about micro-benchmarks — it is about:

1. **Identifying the actual bottleneck** (usually SQL, not C#)
2. **Fixing the highest-impact query first**
3. **Measuring before and after** with real production parameters
4. **Not over-optimizing** code paths that run once a day
5. **Communicating trade-offs** to stakeholders (e.g. "real-time vs. nightly batch")
