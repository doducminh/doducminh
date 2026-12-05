<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/English-555555?style=for-the-badge&logo=googletranslate&logoColor=white" alt="English"></a>
  &nbsp;
  <a href="README.vi.md"><img src="https://img.shields.io/badge/Ti%E1%BA%BFng%20Vi%E1%BB%87t-1F6FEB?style=for-the-badge" alt="Tiếng Việt"></a>
</p>

<h2 align="center">Xin chào 👋 Minh đâyyyyy (doducminh)</h2>

<p align="center"><b>Konyappi! 👾</b></p>

<p align="center">
🚀 <b>Senior Full-Stack Engineer &amp; Tech Lead</b> — Next.js · .NET · Rust · Định danh &amp; phân quyền.<br/>
Hơn 5 năm làm các nền tảng <b>Chính phủ điện tử</b> và <b>đại học</b> chạy thật khắp Việt Nam (<b>Onegate</b>, <b>SSO Keycloak</b>, tích hợp <b>VNeID</b> / <b>VNPost</b>),<br/>
giờ đang tự xây và vận hành nền tảng <b>định danh, phân quyền &amp; quản lý secret</b> tại <a href="https://theboys.vn">theboys.vn</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%C4%90ang_t%C3%ACm_vi%E1%BB%87c-Senior_Full--Stack_·_Tech_Lead_·_Platform-0A7D33?style=for-the-badge" alt="Đang tìm việc">
</p>

<p align="center"><sub><i>"I'm actually really smart. People just don't expect it."</i></sub></p>

---

### 🛠️ Công nghệ sử dụng

> *"It's not about the powers. It's about the journey."*

**Frontend**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19.2-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5.9-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_v4-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![tRPC](https://img.shields.io/badge/tRPC_11-2596BE?style=flat&logo=trpc&logoColor=white)
![React Query](https://img.shields.io/badge/TanStack_Query_5-FF4154?style=flat&logo=react-query&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest_4-6E9F18?style=flat&logo=vitest&logoColor=white)

- **Next.js 16 (App Router, Server Actions) · React 19.2**, dùng React Compiler
- shadcn/ui + Radix / Base UI + **Tailwind CSS v4**, Motion, AG Grid
- **tRPC 11 / oRPC** + TanStack Query 5 — type-safe đầu-cuối, contract dùng chung với backend
- React Hook Form + **Zod 4**, **next-intl 4**, Zustand 5 + nuqs
- Đăng nhập OIDC + PKCE bằng `openid-client` + `iron-session` (BFF), kiểm tra a11y (WCAG A/AA)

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

- **Rust** — axum 0.8 · tokio · sqlx · utoipa (OpenAPI), lỗi chuẩn RFC 9457, OpenTelemetry, image dựng offline tái lập được
- **.NET 10** — Clean Architecture, CQRS (Mediator source-generated), Minimal API, EF Core 10, SignalR, Hangfire, Polly
- **NestJS 12** + Prisma 7, contract oRPC, test e2e trong Docker
- Hàng đợi & tìm kiếm: **RabbitMQ · Kafka · Debezium CDC**, Elasticsearch · Meilisearch, Valkey

**Định danh & hạ tầng**

![Keycloak](https://img.shields.io/badge/Keycloak-008AAA?style=flat&logo=keycloak&logoColor=white)
![OpenFGA](https://img.shields.io/badge/OpenFGA-3B4CCA?style=flat&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-EF4444?style=flat&logo=turborepo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

- **Keycloak** / FerrisKey (OIDC, PKCE), **OpenFGA** ReBAC + AuthZEN, Psono / OpenBao quản lý secret
- Docker Compose + Nginx/TLS trên Linux, SeaweedFS (S3), CrowdSec, VictoriaMetrics / VictoriaLogs, Gatus
- Monorepo pnpm + Turborepo, GitHub Actions với runner tự host, sao lưu có bản offsite

> *"Why do we say there are plenty of fish in the sea, when their population declines every year?"*

---

### 🔭 Đang xây — [theboys.vn](https://theboys.vn)

- **Viết lại IAM API từ .NET 10 sang Rust** — OpenFGA là nơi ra quyết định phân quyền duy nhất, contract OpenAPI khoá bằng test nên web app không phải đổi
- **rust-kit** — crate Rust dùng chung (HTTP, xác thực JWT/JWKS, OpenFGA, telemetry, lỗi RFC 9457, S3, Centrifugo), v0.1 → v0.10
- **secret-api** — dịch vụ Rust cấp token riêng cho từng app và trả secret từ Psono
- **Monorepo TypeScript** — web IAM Next.js 16 + service NestJS dùng chung contract oRPC, ~1.700 test tự động
- **Hạ tầng tự host** — ~36 container: Keycloak, OpenFGA, RabbitMQ, PostgreSQL, SeaweedFS, Psono, giám sát
- **Làm việc cùng AI** — bộ setup Claude Code tự viết: luật dự án, vault tài liệu, sổ quyền git, điều phối nhiều phiên
- Công khai: [engineering-standards](https://github.com/theboysvn/engineering-standards) — quy chuẩn PR theo fork, issue/PR, log và lỗi

### 🏫 Đã chạy thật (2021 – 2026)

**Onegate** (cổng dịch vụ công một cửa) — `HCMUE` · `HVNH` · `Thăng Long` · `HCMULAW` · `UEL`

**SSO / Định danh** (Keycloak) — `QNU` · `UEL` · `HVNH` · `DLU`

**Tích hợp quốc gia** — đăng nhập định danh **VNeID** (tỉnh Khánh Hòa) · trả kết quả dịch vụ công qua **VNPost**

> *"Yappi!"* 👾

### 💡 Điều tôi coi trọng

Kiến trúc sạch, contract type-safe từ đầu tới cuối, khối dựng tái sử dụng được,
đo trước rồi mới sửa — và phần mềm vẫn chạy ổn sau khi đã giao.

> *"My memoir is going to be called* ***Deeper***.*"*

---

### 📊 Năm 2026 qua con số

> **~12.000 contribution trên GitHub** từ tháng 6 tới tháng 12/2026 · 12+ repository · TypeScript · Rust · C#

<p align="center"><sub><i>"We're all just trying to find something deeper."</i></sub></p>

<p align="center">
  🌐 <a href="https://theboys.vn">theboys.vn</a> &nbsp;·&nbsp; 💼 <a href="https://www.linkedin.com/in/doducminh/">LinkedIn</a> &nbsp;·&nbsp; 📫 <a href="mailto:doducminh1511@gmail.com">doducminh1511@gmail.com</a>
</p>

<p align="center"><b>Otsuyappi! 👾</b></p>
