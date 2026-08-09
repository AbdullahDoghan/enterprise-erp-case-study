# My Responsibilities

## Role Context

I contribute to the ongoing development and maintenance of a large enterprise ERP platform. My work spans backend logic, database layer, API surfaces, reporting, and performance — often touching multiple modules in a single feature because ERP workflows cross domain boundaries (e.g. a sales invoice affects inventory, accounting, and tax compliance simultaneously).

---

## Core Responsibilities

### Feature Development
- Implement new business features across inventory, transactions, accounting, and configuration modules
- Extend existing workflows (sales, purchasing, warehouse transfers, manufacturing) while preserving backward compatibility
- Build and refine MVC controllers, service-layer logic, and view models

### Database Layer
- Design, write, and maintain **SQL Server stored procedures** for reporting and complex business operations
- Map stored procedure results to strongly typed C# result classes
- Optimize slow queries identified in production — index recommendations, query rewrites, procedure refactoring
- Participate in schema evolution: new tables, columns, constraints, and migration scripts

### API Development
- Build and maintain **JSON REST APIs** for mobile devices, POS terminals, and external integrations
- Standardize API response envelopes, error handling, and branch/device context propagation
- Implement authentication flows (JWT bearer tokens alongside traditional session auth)

### Reporting
- Create and modify reports across multiple engines (Telerik, FastReport)
- Connect reports to stored procedures and parameterized datasets
- Support export formats required by finance and operations teams

### Integrations
- Implement and maintain connections to external systems (e-government e-invoicing, email delivery, project management APIs)
- Handle API versioning, retry logic, and error logging for outbound HTTP calls

### Performance & Reliability
- Identify and resolve bottlenecks in high-traffic endpoints and heavy reports
- Configure and monitor **background jobs** (scheduled checks, batch processing via Hangfire)
- Use bulk-mapping techniques for large data transformations

### Cross-cutting Concerns
- Branch-scoped data access — ensuring every query respects tenant isolation
- Localization support (Arabic-first UI and reports)
- Error logging and production diagnostics

---

## Typical Week

| Activity | Frequency |
|----------|-----------|
| New feature or enhancement ticket | Daily |
| Stored procedure work (new or fix) | Several times per week |
| API endpoint changes or additions | Weekly |
| Report creation or modification | Weekly |
| Performance investigation | As needed |
| Code review and coordination with team | Ongoing |

---

## What This Demonstrates

| Skill | Evidence in my work |
|-------|---------------------|
| **Full-stack backend** | MVC + services + database in one feature delivery |
| **SQL expertise** | Stored procedures are first-class, not an afterthought |
| **Business logic** | ERP rules (units, costing, GL posting) require domain understanding |
| **API design** | External consumers depend on stable, documented JSON contracts |
| **Production mindset** | Performance, logging, backward compatibility are non-negotiable |

---

## What I Do Not Claim

This showcase describes **my contributions and the system's characteristics** — not sole authorship of the entire platform. ERP systems of this scale are team efforts built over years. My value is in the modules, procedures, APIs, and optimizations I personally deliver and maintain.
