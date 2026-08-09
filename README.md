# Enterprise ERP — Professional Case Study

> A public showcase of my experience building and maintaining a large-scale, multi-branch ERP system.  
> **No proprietary code is included.** This repository documents architecture, responsibilities, and selected technical challenges in a recruiter-friendly format.

---

## About This Showcase

I work on a production **enterprise resource planning (ERP)** platform used across multiple business branches. The system spans inventory, accounting, human resources, healthcare operations, shipping, and more — all within a single modular web application backed by SQL Server.

This repository exists to demonstrate **how I think as a software engineer**: business logic, database design, API development, performance trade-offs, and real-world integration problems — not just language syntax.

---

## Table of Contents

| Section | Description |
|---------|-------------|
| [System Overview](./docs/01-system-overview.md) | Architecture, scale, and design philosophy |
| [My Responsibilities](./docs/02-my-responsibilities.md) | What I own and contribute to day-to-day |
| [Technical Stack](./docs/03-technical-stack.md) | Languages, frameworks, and tools |
| [Modules I Worked On](./docs/04-modules.md) | Business domains and functional areas |
| [Database & Reporting](./docs/05-database-reporting.md) | SQL Server, stored procedures, multi-engine reporting |
| [API Development](./docs/06-api-development.md) | Mobile, external, and internal JSON APIs |
| [Performance & Optimization](./docs/07-performance-optimization.md) | Query tuning, bulk operations, background jobs |
| [Integrations](./docs/08-integrations.md) | E-invoicing, email, real-time, third-party systems |
| [Selected Technical Challenges](./docs/09-technical-challenges.md) | Problem → Solution → Technology → Result |

---

## At a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                    Enterprise ERP Platform                   │
├──────────────┬──────────────┬──────────────┬────────────────┤
│  Inventory   │  Accounting  │      HR      │   Healthcare   │
│  & Sales     │  & Finance   │  & Payroll   │   Operations   │
├──────────────┴──────────────┴──────────────┴────────────────┤
│              ASP.NET MVC  ·  EF6  ·  SQL Server              │
├──────────────────────────────────────────────────────────────┤
│     REST/JSON APIs  ·  SignalR  ·  Hangfire  ·  Reporting   │
└──────────────────────────────────────────────────────────────┘
```

| Metric | Scale |
|--------|-------|
| Business modules | 20+ domain areas |
| Data model | 400+ entity types |
| Stored procedures | 100+ for reporting & complex operations |
| Report engines | Telerik, FastReport, Crystal Reports |
| Localization | Arabic (primary), Turkish, English |
| Deployment model | Multi-branch, branch-scoped data isolation |

---

## Why Problem → Solution → Result?

Recruiters and hiring managers rarely need to see internal class names. They need to understand:

- **What problem** existed in the business
- **How you reasoned** about the solution
- **Which technologies** you applied and why
- **What improved** as a result

The [Technical Challenges](./docs/09-technical-challenges.md) section follows this format throughout.

---

## Contact

This is a **public professional showcase**. For collaboration or opportunities, reach out via my GitHub profile.

---

*This repository contains documentation only. No client data, credentials, or proprietary source code.*
