## Hi there 👋, I'm Pavel

# About Me

🔭 Fullstack Developer specializing in **.NET 8 (C#)** and **Vue 3 (TypeScript)**.
Focused on building scalable, maintainable applications using modern architecture and clean code principles.

---

## 📦 Featured

### [dotnet-architecture-patterns](https://github.com/SidorPG/dotnet-architecture-patterns)
Ten backend patterns extracted from a production .NET 8 system — used together in a single end-to-end flow:

| # | Pattern | What it solves |
|---|---------|----------------|
| 1 | **Result Pattern** | Business failures as values, not exceptions |
| 2 | **Domain Entity + Factory** | Invariant enforcement, private constructor, domain events |
| 3 | **CQRS + MediatR Pipeline** | Auth → Validation → DomainException behaviors |
| 4 | **DomainException Behavior** | Aggregate guard violations → `Result.Failure` without try/catch in handlers |
| 5 | **Strongly-Typed IDs** | Compile-time type safety; auto EF converters + OpenAPI schema |
| 6 | **Process Manager** | Cross-aggregate orchestration with a state machine |
| 7 | **Transactional Outbox** | Durable domain events — same DB transaction as business data |
| 8 | **EF Core Interceptor Chain** | Soft-delete, audit stamps, outbox write — each a single-responsibility interceptor |
| 9 | **Global Query Filter + TPH guard** | Soft-delete filter across all entities; TPH hierarchy handled correctly |
| 10 | **Zero-Attribute Auth Convention** | `IActionModelConvention` wires `[Authorize]` from the command record — no attributes in controllers |

---

# 🛠 Technologies & Stack

## 🚀 Frontend

* **Language & Frameworks:** TypeScript, Vue 3, Vuetify
* **Architecture:** MVVM (Pinia as ViewModel layer), file-based routing (unplugin-vue-router)
* **State Management:** Pinia
* **API Integration:** Auto-generated OpenAPI clients & types
* **Validation:** vee-validate
* **Build Tools:** Vite, npm
* **UI:** Component-based architecture

---

## ⚙️ Backend

* **Language & Framework:** C#, .NET 8, ASP.NET Core Web API
* **Architecture:**

  * MassTransit (RabbitMQ \ Postgres Outbox)
  * CQRS (MediatR)
  * Vertical Slice Architecture
  * Result pattern (functional error handling)
* **Data Access:**

  * EF Core, Dapper
  * PostgreSQL
  * EFCore.NamingConventions
* **Authentication & Authorization:**

  * JWT Bearer
  * ASP.NET Core Identity
  * Custom permission system (IPermissionService, ICurrentUser)
* **Cross-cutting concerns:**

  * Soft Delete, Auditing, Interceptors
  * StronglyTypedId
* **Real-time:** SignalR
* **Background Jobs:** FluentScheduler
* **Logging & Monitoring:** Serilog, WatchDog.NET
* **Email:** MailKit / SMTP
* **File & Storage:** MinIO (S3-compatible), HiDrive
* **Document Generation:**

  * PDF: PdfSharpCore
  * Excel: ClosedXML, XSLT
* **API Documentation:** Swagger (OpenAPI)
* **Testing:**
  * xUnit, Testcontainers (automated database * infrastructure integration testing)

---

## 🗄 Databases

* PostgreSQL
* MySQL

---

## ⚙️ DevOps & Infrastructure

* Docker, Docker Compose
* Jenkins (CI/CD)
* Nginx (reverse proxy)
* Shell scripting (migrations, automation)
* Environment configuration (appsettings.json, .env)
* GitHub

---

## 🎨 Design

* Figma
* Lunacy

---

## 🧩 Team & Process

* Jira
