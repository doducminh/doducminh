<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/English-1F6FEB?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English"></a>
  &nbsp;
  <a href="README.vi.md"><img src="https://img.shields.io/badge/Ti%E1%BA%BFng%20Vi%E1%BB%87t-555555?style=for-the-badge" alt="Tiếng Việt"></a>
</p>

<h2 align="center">Hi there 👋 I'm Minh (doducminh)</h2>

<p align="center"><b>Konyappi! 👾</b></p>

<p align="center">
🚀 <b>Senior Full-Stack Engineer &amp; Tech Lead</b> — Next.js · .NET · Rust · Identity &amp; Access.<br/>
5+ years shipping <b>e-Government</b> and <b>university platforms</b> across Vietnam (<b>Onegate</b>, <b>Keycloak SSO</b>, <b>VNeID</b> / <b>VNPost</b> integrations),<br/>
now building and running a self-hosted <b>identity, authorization &amp; secrets platform</b> at <a href="https://theboys.vn">theboys.vn</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to_work-Senior_Full--Stack_·_Tech_Lead_·_Platform-0A7D33?style=for-the-badge" alt="Open to work">
</p>

<p align="center"><sub><i>"I'm actually really smart. People just don't expect it."</i></sub></p>

---

### 🛠️ Tech Stack

> *"It's not about the powers. It's about the journey."*

**Frontend**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19.2-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5.9-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC_11-2596BE?style=flat&logo=trpc&logoColor=white)
![React Query](https://img.shields.io/badge/TanStack_Query_5-FF4154?style=flat&logo=react-query&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest_4-6E9F18?style=flat&logo=vitest&logoColor=white)

- **Next.js 16 (App Router, Server Actions) · React 19.2** with the React Compiler
- shadcn/ui + Radix / Base UI + **Tailwind CSS v4**, Motion, AG Grid
- **tRPC 11 / oRPC** + TanStack Query 5 — end-to-end type safety, contracts shared with the backend
- React Hook Form + **Zod 4**, **next-intl 4**, Zustand 5 + nuqs
- OIDC + PKCE login via `openid-client` + `iron-session` (BFF), accessibility checks (WCAG A/AA)

**Backend**

![Rust](https://img.shields.io/badge/Rust_2024-000000?style=flat&logo=rust&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_10-512BD4?style=flat&logo=dotnet&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS_12-E0234E?style=flat&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_7-2D3748?style=flat&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_18-4169E1?style=flat&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat&logo=elasticsearch&logoColor=white)

- **Rust** — axum 0.8 · tokio · sqlx · utoipa (OpenAPI), RFC 9457 errors, OpenTelemetry, offline reproducible images
- **.NET 10** — Clean Architecture, CQRS (source-generated Mediator), Minimal API, EF Core 10, SignalR, Hangfire, Polly
- **NestJS 12** + Prisma 7, oRPC contracts, e2e tests in Docker
- Messaging & search: **RabbitMQ · Kafka · Debezium CDC**, Elasticsearch · Meilisearch, Valkey

**Identity & Platform**

![Keycloak](https://img.shields.io/badge/Keycloak-008AAA?style=flat&logo=keycloak&logoColor=white)
![OpenFGA](https://img.shields.io/badge/OpenFGA-3B4CCA?style=flat&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=flat&logo=turborepo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

- **Keycloak** / FerrisKey (OIDC, PKCE), **OpenFGA** ReBAC + AuthZEN, Psono / OpenBao for secrets
- Docker Compose + Nginx/TLS on Linux, SeaweedFS (S3), CrowdSec, VictoriaMetrics / VictoriaLogs, Gatus
- pnpm + Turborepo monorepos, GitHub Actions with self-hosted runners, backups with offsite copy

> *"Why do we say there are plenty of fish in the sea, when their population declines every year?"*

---

### 🔭 What I'm building now — [theboys.vn](https://theboys.vn)

- **IAM API rewritten from .NET 10 to Rust** — OpenFGA as the single policy decision point, OpenAPI contract locked by tests so the web app did not change
- **rust-kit** — shared Rust crate (HTTP, JWT/JWKS auth, OpenFGA, telemetry, RFC 9457 errors, S3, Centrifugo), v0.1 → v0.10
- **secret-api** — Rust broker that gives each app its own token and serves secrets from Psono
- **TypeScript monorepo** — Next.js 16 IAM web app + NestJS services on shared oRPC contracts, ~1,700 automated tests
- **Self-hosted infrastructure** — ~36 containers: Keycloak, OpenFGA, RabbitMQ, PostgreSQL, SeaweedFS, Psono, observability
- **AI-augmented engineering** — my own Claude Code setup: project rules, docs vault, permission grants, multi-session orchestration
- Public: [engineering-standards](https://github.com/theboysvn/engineering-standards) — fork-based PRs, issue/PR, logging and error conventions

### 🏫 Shipped in production (2021 – 2026)

**Onegate** (single-window public-service portal) — `HCMUE` · `HVNH` · `Thang Long` · `HCMULAW` · `UEL`

**SSO / Identity** (Keycloak) — `QNU` · `UEL` · `HVNH` · `DLU`

**National integrations** — **VNeID** e-identity sign-in (Khanh Hoa province) · **VNPost** delivery of public-service results

> *"Yappi!"* 👾

### 💡 I care about

Clean architecture, type-safe contracts end to end, reusable building blocks,
measuring before fixing — and software that keeps running after it ships.

> *"My memoir is going to be called* ***Deeper***.*"*

---

### 📊 2026 in numbers

> **~12,000 GitHub contributions** from June to December 2026 · 12+ repositories · TypeScript · Rust · C#

<p align="center"><sub><i>"We're all just trying to find something deeper."</i></sub></p>

<p align="center">
  🌐 <a href="https://theboys.vn">theboys.vn</a> &nbsp;·&nbsp; 💼 <a href="https://www.linkedin.com/in/doducminh/">LinkedIn</a> &nbsp;·&nbsp; 📫 <a href="mailto:doducminh1511@gmail.com">doducminh1511@gmail.com</a>
</p>

<p align="center"><b>Otsuyappi! 👾</b></p>
