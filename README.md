# PAMS — Procurement & Approval Management System

PAMS is a multi-tenant procurement platform that connects the full purchase lifecycle:

**purchase request → budget reservation → multi-level approval → purchase order → receiving → invoice → payment → audit**.

It ships as a secure Spring Boot API, a React SPA, a Keycloak MUI login theme and a complete local
Docker Compose stack. The same codebase also contains the SaaS Creator plane for tenant onboarding,
subscriptions, branding, billing, demo requests and revenue reporting.

> **Development status:** the core product and SaaS platform are implemented. Production
> infrastructure, legal documents, live payment rails and commercial assets still have launch gaps.
> See [`docs/REMAINING_WORK.md`](docs/REMAINING_WORK.md) before onboarding a paying customer.

---

## Contents

- [What PAMS does](#what-pams-does)
- [Architecture](#architecture)
- [Core workflow](#core-workflow)
- [Data model](#data-model)
- [Security and tenancy](#security-and-tenancy)
- [Technology stack](#technology-stack)
- [Repository layout](#repository-layout)
- [Quick start](#quick-start)
- [Development workflow](#development-workflow)
- [Build and test](#build-and-test)
- [API conventions](#api-conventions)
- [Keycloak and MUI](#keycloak-and-mui)
- [Deployment](#deployment)
- [Operations](#operations)
- [Configuration](#configuration)
- [Documentation map](#documentation-map)
- [Current status and known gaps](#current-status-and-known-gaps)

---

## What PAMS does

### Tenant procurement plane

- **Departments and users** with managers, approval limits and role assignments.
- **Vendors and catalog items** with lifecycle status, soft delete and tenant isolation.
- **Departmental budgets** with concurrency-safe reservation, commitment and actual-spend tracking.
- **Purchase requests** with line items, attachments, server-computed totals and explicit state
  transitions.
- **Configurable approval policies** by amount, department, role or user, including quorum rules,
  delegation, reminders and escalation.
- **Purchase orders** with sequence numbers, issue/cancel actions, PDF generation and receiving.
- **Receiving, vendor invoices and payments**, including three-way matching, aging, allocations and
  approval controls.
- **Reports and audit** with spend/cycle-time/commitment projections, CSV exports and a keyset-paginated
  audit trail.

### SaaS Creator plane

- Tenant provisioning, suspension, activation, invitation and support workflows.
- Subscription plans, features, trials, Stripe-backed checkout, plan changes, cancellation and
  reconciliation.
- Tenant branding, demo requests, platform analytics and revenue reporting.
- Full tenant data export and irreversible tenant offboarding.
- Read-only access for inactive subscriptions, with billing recovery routes still available.

### Engineering capabilities

- Optimistic concurrency (`ETag` / `If-Match`) and idempotent mutations (`Idempotency-Key`).
- Transactional outbox with retries and dead-letter handling.
- In-app notifications and branded SMTP email.
- Signed webhooks with delivery history, retries and secret rotation.
- PostgreSQL Row Level Security plus Hibernate tenant filters.
- Runtime OpenAPI document, generated TypeScript client, MUI theme shared with Keycloak.
- Backup/restore verification, release images, deployment and rollback scripts.

---

## Architecture

### System context

```mermaid
flowchart LR
    user[User browser]

    subgraph edge["Edge / web"]
        web["React SPA<br/>MUI · TanStack Query"]
        nginx["nginx<br/>SPA fallback · runtime config"]
    end

    subgraph identity["Identity"]
        kc["Keycloak 26<br/>OIDC + PKCE"]
        kctheme["PAMS Keycloakify MUI theme"]
        kcdb[(Keycloak PostgreSQL)]
    end

    subgraph app["PAMS API"]
        api["Spring Boot 3.5<br/>Java 21 · virtual threads"]
        outbox["Outbox poller<br/>ShedLock"]
        webhook["Webhook dispatcher"]
    end

    subgraph data["State"]
        pg[(PostgreSQL 16<br/>Flyway + RLS)]
        redis[(Redis 7<br/>cache)]
        minio[(MinIO<br/>attachments)]
    end

    subgraph integrations["Integrations"]
        mail["SMTP / Mailpit"]
        stripe["Stripe<br/>subscriptions"]
        otlp["OTLP collector<br/>optional"]
    end

    user --> nginx
    nginx --> web
    web -->|"REST /api/v1<br/>Bearer JWT"| api
    web -->|"Authorization Code + PKCE"| kc
    kc --- kctheme
    kc --> kcdb

    api --> pg
    api --> redis
    api --> minio
    api --> mail
    api --> stripe
    stripe -->|"webhooks"| api
    api -->|"Admin API"| kc
    api -. traces .-> otlp
    api --> outbox
    outbox --> mail
    outbox --> webhook
    webhook -->|"signed HTTPS"| external["Customer webhook endpoint"]
```

### Backend shape

PAMS is a **modular monolith**, organised package-by-feature. Modules communicate through public
application services or domain events, never through another module's repositories or entities.

```mermaid
flowchart TB
    subgraph modules["Feature modules"]
        request["request"]
        approval["approval"]
        budget["budget"]
        po["purchaseorder"]
        receiving["receiving<br/>invoices + payments"]
        vendor["vendor"]
        catalog["catalog"]
        org["organization"]
        reporting["reporting"]
        audit["audit"]
        notification["notification"]
        webhook["webhook"]
        identity["identity"]
        access["access"]
        system["system"]
        platform["platform"]
        subscription["subscription"]
    end

    subgraph shared["shared"]
        security["tenant · security · errors"]
        persistence["repositories · outbox · idempotency"]
        infrastructure["storage · mail · config"]
    end

    request --> budget
    request --> approval
    approval --> request
    approval --> budget
    po --> request
    po --> budget
    po --> vendor
    receiving --> po
    receiving --> vendor
    request --> catalog
    request --> vendor
    reporting --> persistence
    audit --> persistence
    notification --> persistence
    platform --> org
    platform --> subscription
    subscription --> org
```

Each feature uses the same internal layers:

```text
api/             HTTP controllers, request/response DTOs, mappers
services/        use cases, transactions, commands, jobs
domain/          aggregates, invariants, state machines, domain events
repositories/    repository ports, Spring Data interfaces, adapters
infrastructure/  storage, mail, Keycloak, Stripe and non-repository adapters
```

ArchUnit tests enforce module boundaries and the persistence rules.

### Frontend shape

- Feature-based folders: `features/requests`, `features/approvals`, `features/invoices`, etc.
- Feature-specific types stay under `features/<feature>/types`; generated API types stay in `src/api`.
- All select/combobox fields use the shared `VirtualizedCombobox`.
- MUI theme tokens come from `shared/pamsTheme.ts`, including tenant branding and RTL support.
- TanStack Query owns server state; React Hook Form + Zod own data-entry forms.
- Every screen has loading, empty and error states, with `409/412` reload flows.
- Data-entry and management flows use full pages; modals are reserved for short confirmations.

### Consistency and delivery

- Aggregate invariants live in the domain layer; controllers never expose entities.
- Business writes run in service transactions with optimistic locking.
- Budget reservation uses an atomic conditional update / row lock.
- Audit rows are append-only.
- Email and webhook side effects go through the outbox; handlers are idempotent.
- Outbox polling uses `FOR UPDATE SKIP LOCKED`; scheduled jobs use ShedLock.
- Complex reporting SQL is isolated in repository adapters, not services or controllers.
- `spring.jpa.open-in-view=false`; all associations are lazy.

---

## Core workflow

### Purchase request lifecycle

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> SUBMITTED: submit
    DRAFT --> CANCELLED: cancel
    SUBMITTED --> IN_APPROVAL
    SUBMITTED --> CANCELLED: cancel
    IN_APPROVAL --> APPROVED: final approval
    IN_APPROVAL --> REJECTED: reject
    IN_APPROVAL --> CHANGES_REQUESTED: request changes
    CHANGES_REQUESTED --> SUBMITTED: resubmit
    CHANGES_REQUESTED --> CANCELLED: cancel
    APPROVED --> CONVERTED_TO_PO: convert
    APPROVED --> CANCELLED: cancel
    CONVERTED_TO_PO --> APPROVED: PO cancelled
    REJECTED --> [*]
    CANCELLED --> [*]
```

Cancellation and rejection release the outstanding budget reservation. Approved requests can be
converted to purchase orders; PO issue converts the request reservation into a commitment.

### Submit and approval flow

```mermaid
sequenceDiagram
    actor Requester
    participant API as PAMS API
    participant Budget
    participant Policy as Approval policy
    participant DB as PostgreSQL
    actor Approver

    Requester->>API: POST /purchase-requests/{id}/submit
    API->>DB: Load request, validate owner and state
    API->>Budget: Reserve amount atomically
    API->>Policy: Resolve chain by amount and context
    API->>DB: Create approval instance + steps
    API->>DB: Set IN_APPROVAL, write audit event
    API-->>Requester: Updated request

    Approver->>API: POST /approvals/{step}/approve
    Note over Approver,API: Idempotency-Key + If-Match
    API->>DB: Validate eligibility and version
    API->>DB: Transition step + request status
    API->>DB: Audit event, notification/outbox
    API-->>Approver: Updated approval
```

### Purchase-to-payment

```mermaid
flowchart LR
    req["Approved request"] --> po["Purchase order"]
    po --> issue["Issue"]
    issue --> receive["Goods receipt"]
    receive --> invoice["Vendor invoice"]
    invoice --> match["Three-way match"]
    match --> payment["Payment"]
    payment --> audit["Audit trail"]

    req -. "budget reservation" .-> budget[(Budget)]
    issue -. "commitment" .-> budget
    invoice -. "actual spend" .-> budget
```

---

## Data model

High-level relationships. The schema itself is authoritative in
[`backend/src/main/resources/db/migration`](backend/src/main/resources/db/migration).

```mermaid
erDiagram
    ORGANIZATION ||--o{ DEPARTMENT : contains
    ORGANIZATION ||--o{ USER_PROFILE : has
    ORGANIZATION ||--o{ VENDOR : owns
    ORGANIZATION ||--o{ BUDGET : funds
    ORGANIZATION ||--o{ PURCHASE_REQUEST : owns
    ORGANIZATION ||--o{ PURCHASE_ORDER : owns
    ORGANIZATION ||--o{ AUDIT_EVENT : records
    ORGANIZATION ||--o{ TENANT_SUBSCRIPTION : subscribes
    SUBSCRIPTION_PLAN ||--o{ TENANT_SUBSCRIPTION : selected_by

    DEPARTMENT ||--o{ USER_PROFILE : groups
    DEPARTMENT ||--o{ BUDGET : allocates

    USER_PROFILE ||--o{ PURCHASE_REQUEST : creates
    BUDGET ||--o{ PURCHASE_REQUEST : reserves
    PURCHASE_REQUEST ||--|{ PURCHASE_REQUEST_LINE : contains
    PURCHASE_REQUEST ||--o{ REQUEST_ATTACHMENT : has
    PURCHASE_REQUEST ||--o{ APPROVAL_INSTANCE : starts
    APPROVAL_POLICY ||--o{ APPROVAL_INSTANCE : resolves
    APPROVAL_INSTANCE ||--|{ APPROVAL_STEP : contains

    PURCHASE_REQUEST ||--o{ PURCHASE_ORDER : converts_to
    VENDOR ||--o{ PURCHASE_ORDER : supplies
    PURCHASE_ORDER ||--|{ PURCHASE_ORDER_LINE : contains
    PURCHASE_ORDER ||--o{ GOODS_RECEIPT : receives
    GOODS_RECEIPT ||--|{ GOODS_RECEIPT_LINE : contains

    PURCHASE_ORDER ||--o{ VENDOR_INVOICE : bills
    VENDOR_INVOICE ||--|{ VENDOR_INVOICE_LINE : contains
    VENDOR_INVOICE ||--o{ VENDOR_PAYMENT_ALLOCATION : allocated
    VENDOR_PAYMENT ||--o{ VENDOR_PAYMENT_ALLOCATION : pays
```

Every tenant-owned table carries `organization_id`, audit columns, indexes on foreign keys and
common filters, and a partial unique index where soft deletion applies.

---

## Security and tenancy

### Identity and tenant resolution

```mermaid
sequenceDiagram
    participant Browser
    participant Keycloak
    participant API
    participant DB

    Browser->>Keycloak: Authorization Code + PKCE
    Keycloak-->>Browser: Access token with realm roles + organization_id
    Browser->>API: Authorization: Bearer ...
    API->>API: Map roles to permissions, set TenantContext
    API->>DB: Hibernate tenant filter + PostgreSQL RLS
    DB-->>API: Tenant-scoped rows only
```

Rules enforced by the application:

- Deny-by-default Spring Security chain; endpoint-level permissions and service-level ownership.
- A requester can never approve their own request.
- Cross-tenant access returns `404`, never leaks resource existence.
- Tenant id, status and creator fields are server-controlled; unknown JSON properties are rejected.
- Idempotency keys and `If-Match` protect state-changing operations.
- Write endpoints, CSV exports and audit exports are rate-limited.
- Keycloak brute-force protection locks accounts after repeated failures.
- Platform administration uses separate `platform:*` permissions and a no-tenant identity.
- Tenant data can be exported as a ZIP and deleted only after explicit suspension and slug
  confirmation.

### Roles

| Role | Scope |
|---|---|
| `REQUESTER` | Create and submit requests; view own requests |
| `APPROVER` | Act on assigned approval steps |
| `PROCUREMENT_OFFICER` | Vendors, catalog, purchase orders, receiving |
| `FINANCE` | Budgets, invoices, payments, spend visibility |
| `ADMIN` | Users, departments, policies, branding, configuration |
| `AUDITOR` | Read-only access, including the audit log |
| `PLATFORM_ADMIN` | SaaS Creator plane; never a tenant role |

Permissions are database-backed and managed under **Administration → Roles & permissions**.
Role names in Keycloak are not the authorization boundary; permission codes are.

---

## Technology stack

| Area | Technology |
|---|---|
| API | Java 21, Spring Boot 3.5, Spring MVC, virtual threads |
| Persistence | PostgreSQL 16, Flyway, Spring Data JPA, Hibernate, RLS |
| Cache | Redis 7 |
| Identity | Keycloak 26, OIDC Authorization Code + PKCE |
| Storage | MinIO (S3-compatible) |
| Mail | SMTP; Mailpit for local development |
| Billing | Stripe subscriptions and webhooks, test mode by default |
| Frontend | React 18, TypeScript, Vite, MUI 7, TanStack Query, React Router |
| Forms | React Hook Form + Zod |
| Keycloak UI | Keycloakify v11 + MUI |
| API client | `openapi-fetch`, types generated from runtime `/openapi.json` |
| Observability | Actuator, Micrometer, OTLP tracing hooks, JSON logs |
| Testing | JUnit 5, Testcontainers PostgreSQL, Vitest, Playwright |
| Delivery | Docker Compose, GitHub Actions, GHCR, Trivy |

---

## Repository layout

```text
backend/             Spring Boot modular monolith
  src/main/java/     package-by-feature modules and shared infrastructure
  src/main/resources/db/migration/   Flyway migrations
  src/test/java/     integration, concurrency, security and architecture tests

frontend/            React + TypeScript SPA
  src/api/           generated OpenAPI client and shared API types
  src/features/      feature-based screens and types
  src/components/    shared MUI components, including VirtualizedCombobox
  e2e/               Playwright tests and visual snapshots

keycloak-theme/      Keycloakify v11 MUI login theme and Keycloak image
shared/              Shared PAMS MUI theme options for SPA + Keycloak
ops/
  backup/            Verified PostgreSQL/Keycloak/MinIO backup + restore
  keycloak/          Realm export, account/email themes, admin repair scripts
  k6/                Smoke and peak/headroom load tests
  postgres/          RLS inventory and database init
  production/        Deploy/rollback scripts and nginx example
docs/                Requirements, ADRs, runbooks, production and SaaS plans
```

---

## Quick start

### Prerequisites

- JDK 21+ with `javac`
- Docker Engine + Docker Compose v2
- Node.js 22+ for host-side frontend/theme work
- Maven is **not** required on the host for Compose workflows; the repository includes `mvnw`.
  Host builds of the Keycloak theme can use `make keycloak-theme-jar` with Maven installed.

### Start the stack

```bash
cp .env.example .env
make up
```

The first start builds the PAMS Keycloak theme image and installs frontend dependencies. The API,
web app, PostgreSQL, Keycloak, Redis, MinIO and Mailpit all start through Compose.

```bash
docker compose ps
docker compose logs -f api
docker compose logs -f web
```

### Local endpoints

| Service | URL |
|---|---|
| Web app | <http://localhost:3000> |
| API | <http://localhost:8080> |
| OpenAPI JSON | <http://localhost:8080/openapi.json> |
| Swagger UI | <http://localhost:8080/swagger-ui.html> |
| API management | <http://localhost:9090/actuator> |
| Keycloak | <http://localhost:8081> |
| MinIO console | <http://localhost:9001> |
| Mailpit | <http://localhost:8025> |

### Development accounts

All credentials below are **development-only** and are not suitable for production.

| Context | Username | Password |
|---|---|---|
| CRDB tenant admin | `admin@crdb.com` | `rach,369` |
| ZeusTech tenant admin | `admin@zeustech.com` | `rach,369` |
| SaaS Creator / platform admin | `pams` / `admin@pams.com` | `rach,369` |
| Requester demo | `requester` | `requester` |
| Approver demo | `approver` | `approver` |
| Procurement officer demo | `officer` | `officer` |
| Finance demo | `finance` | `finance` |
| Auditor demo | `auditor` | `auditor` |

The demo tenant JWT carries the organization claim. Platform accounts have no tenant claim and
cannot use tenant profile endpoints.

### Get an API token

```bash
curl -s -X POST http://localhost:8081/realms/pams/protocol/openid-connect/token \
  -d grant_type=password \
  -d client_id=pams-cli \
  -d client_secret=change-me-pams-cli-secret \
  -d username=admin@crdb.com \
  -d password='rach,369'
```

`pams-cli` is for local API tools and tests. The SPA uses the public `pams-frontend` client with
Authorization Code + PKCE.

### Database migrations

Flyway runs automatically when the API starts. To apply migrations without starting the API:

```bash
make migrate
```

---

## Development workflow

| Change | Command |
|---|---|
| Backend Java/Kotlin source | `make backend-compile` (DevTools restarts the API container) |
| Frontend source | Vite HMR; no rebuild normally |
| Frontend dependencies | recreate the `web` container or run `npm ci` in `frontend/` |
| Keycloak login theme | `make keycloak-theme && docker compose up -d keycloak` |
| API schema/types | `make api-types` (reads the running `/openapi.json`) |
| Compose state | `make down` / `make up` |

The frontend and backend source trees are bind-mounted into Compose. The web container works from
the repository root so the shared MUI theme is available; its dependencies live in a named volume.

### Keycloak theme

The login theme is a real MUI application built with Keycloakify and packaged into the PAMS Keycloak
image. It uses the shared PAMS theme, supports RTL, and renders no logo on the sign-in card.

```bash
make keycloak-theme
docker compose up -d keycloak
```

The account-security page in the SPA handles password changes and TOTP setup through Keycloak
application-initiated actions. Sessions and connected applications remain available in the Keycloak
account console, styled with the PAMS account theme.

---

## Build and test

```bash
make test           # backend unit + Testcontainers integration tests
make build          # backend verify: format, compile, tests, coverage
make lint           # backend Spotless check
make format         # apply Java formatting

make web-test       # frontend Vitest suite
make web-lint       # frontend ESLint + Prettier check
make web-e2e        # Playwright tests and visual snapshots

make keycloak-theme # build the Keycloak MUI image
make load-test      # k6 peak + headroom profile
make backup-verify BACKUP_DIR=/path/to/backup
```

Backend integration tests use **real PostgreSQL through Testcontainers**, never H2. Docker must be
running.

Keycloak theme checks:

```bash
cd keycloak-theme
npm ci
npm run lint
npm run format:check
npm audit --omit=dev
npm run build-keycloak-theme
```

Visual tests run against the local stack:

```bash
TENANT_ADMIN_USERNAME=admin@crdb.com TENANT_ADMIN_PASSWORD='rach,369' \
  E2E_BROWSER_CHANNEL=chrome make web-e2e
```

The login snapshot always runs; the password-update snapshot is skipped when tenant credentials are
not supplied.

### Test strategy

- Service/domain unit tests for rules and state transitions.
- Testcontainers integration tests for repositories, endpoints, RLS and tenant isolation.
- Concurrency coverage for budget reservation and approvals.
- ArchUnit rules for module boundaries and persistence boundaries.
- Vitest for frontend utilities/components.
- Playwright for login/account-security visual and flow checks.
- k6 smoke and peak/headroom load profiles.

---

## API conventions

| Concern | Convention |
|---|---|
| Base path | `/api/v1` |
| Resource naming | plural nouns; state changes are action endpoints |
| Create | `201 Created` + `Location` |
| No content | `204 No Content` |
| Validation | `400` malformed; `422` business-rule violation |
| Auth | `401` unauthenticated; `403` forbidden |
| Missing/hidden | `404`, including cross-tenant resources |
| State/version conflict | `409` / `412` |
| Errors | RFC 7807 `application/problem+json` with stable `code` and `traceId` |
| Pagination | `page`, `size` (max 100), whitelisted `sort` |
| Audit log | keyset/cursor pagination |
| Concurrency | `ETag` on GET, `If-Match` on mutations |
| Replay safety | `Idempotency-Key` on create/submit/approve/PO actions |
| Schema | runtime `/v3/api-docs` and `/openapi.json`; no committed OpenAPI file |

The TypeScript client is generated from the running API:

```bash
make api-types
```

This prevents checked-in schema drift and keeps `frontend/src/api/schema.d.ts` aligned with the
backend.

---

## Keycloak and MUI

The login and account-security surfaces are part of the product UI, not a separate visual system.

- `keycloak-theme/` contains the Keycloakify login theme.
- `shared/pamsTheme.ts` contains palette, typography, shape and MUI component overrides used by both
  the SPA and Keycloak.
- The login card has no logo, uses the PAMS card/input/button tokens and supports RTL.
- Password and TOTP actions are launched from the SPA and rendered by the Keycloak MUI pages.
- The Keycloak account theme CSS aligns the remaining account-console pages with PAMS.
- Visual snapshots cover the login page and password-update page.

The Keycloak image is built from the repository root so it can include `shared/` and
`keycloak-theme/` in the same build context:

```bash
make keycloak-theme
docker compose up -d keycloak
```

---

## Deployment

### Release and promotion

```mermaid
flowchart LR
    push["Push / PR"] --> ci["CI<br/>backend · frontend · Keycloak theme"]
    ci --> scans["Trivy dependency + image scans"]
    scans --> tag["Release tag v*"]
    tag --> release["Release workflow"]
    release --> ghcr["GHCR immutable images<br/>API · web · Keycloak"]
    ghcr --> staging["Staging deploy<br/>GitHub Environment"]
    staging --> approval{"Production approval"}
    approval --> prod["Production deploy<br/>SSH + Compose"]
    prod --> health["Readiness checks"]
    health -->|pass| done["Release healthy"]
    health -->|fail| rollback["Rollback previous image tag"]
```

The deployment host pulls immutable API, web and Keycloak images and runs the host scripts:

```bash
PAMS_BACKEND_IMAGE=ghcr.io/org/pams-backend \
PAMS_WEB_IMAGE=ghcr.io/org/pams-web \
PAMS_KEYCLOAK_IMAGE=ghcr.io/org/pams-keycloak \
PAMS_IMAGE_TAG=<git-sha> \
  ./ops/production/deploy.sh --env-file .env.production --environment production --tag <git-sha>

./ops/production/rollback.sh --env-file .env.production --environment production
```

Production configuration, required GitHub Environment secrets, TLS/WAF, managed PostgreSQL, backup
encryption and monitoring are documented in
[`docs/PRODUCTION_READINESS.md`](docs/PRODUCTION_READINESS.md) and
[`docs/RUNBOOK.md`](docs/RUNBOOK.md).

### Docker Compose

```bash
# Local development
make up

# Production build/start
make prod-build
make prod-up
```

Production Compose uses health-gated startup, resource limits, non-root API/web containers and
readiness checks. It still requires an external TLS terminator and secret manager for a real
deployment.

---

## Operations

| Task | Command / document |
|---|---|
| Health/readiness | `GET :9090/actuator/health/liveness` and `/readiness` |
| Metrics | `:9090/actuator/metrics` (never expose publicly) |
| Admin system health | `/admin/system` in the SPA |
| Backup | `BACKUP_ROOT=/var/backups/pams ops/backup/backup.sh` |
| Verify backup | `BACKUP_DIR=... ops/backup/verify.sh` |
| Restore drill | `BACKUP_DIR=... ops/backup/restore.sh --confirm` |
| RLS inventory | `make rls-inventory` |
| Load test | `PEAK_VUS=50 make load-test` |
| Incident response | [`docs/INCIDENT_RESPONSE.md`](docs/INCIDENT_RESPONSE.md) |

Backups capture PostgreSQL, Keycloak and MinIO together with checksums and a manifest. Restores are
destructive and require explicit confirmation. See
[`docs/RUNBOOK.md`](docs/RUNBOOK.md) for the full procedure.

---

## Configuration

Profiles: `dev` (default) and `prod`. Local defaults live in `.env.example`; production values come
from a secret-managed `.env.production` or secret store.

| Group | Key variables |
|---|---|
| Database | `POSTGRES_*`, `PAMS_DB_URL`, `PAMS_DB_USERNAME`, `PAMS_DB_PASSWORD` |
| Keycloak | `KEYCLOAK_ISSUER_URI`, `KEYCLOAK_ADMIN_*`, `PAMS_PUBLIC_OIDC_AUTHORITY`, `PAMS_OIDC_CLIENT_ID` |
| Redis | `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD` |
| Storage | `MINIO_*` |
| Mail | `MAIL_HOST`, `MAIL_PORT`, `MAIL_FROM` |
| Stripe | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, return/checkout URLs |
| Public URLs | `PAMS_PUBLIC_API_URL`, `PAMS_APP_URL` |
| Images | `PAMS_BACKEND_IMAGE`, `PAMS_WEB_IMAGE`, `PAMS_KEYCLOAK_IMAGE`, `PAMS_IMAGE_TAG` |
| Tracing | `OTLP_TRACING_ENDPOINT`, `TRACING_SAMPLING_PROBABILITY` |
| Backups | `BACKUP_ROOT`, `BACKUP_RETENTION_DAYS`, `MINIO_DATA_PATH` |

Never commit `.env`, `.env.production`, credentials or tokens. The production template is
[`.env.production.example`](.env.production.example).

---

## Documentation map

| Document | Purpose |
|---|---|
| [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) | Product requirements and engineering standards |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Module and consistency design |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Architecture decision records |
| [`docs/SECURITY.md`](docs/SECURITY.md) | Security model and operational rules |
| [`docs/RUNBOOK.md`](docs/RUNBOOK.md) | Day-2 operations, releases, backups and performance |
| [`docs/PRODUCTION_READINESS.md`](docs/PRODUCTION_READINESS.md) | RPO/RTO, deployment, monitoring and launch baseline |
| [`docs/INCIDENT_RESPONSE.md`](docs/INCIDENT_RESPONSE.md) | Severities, alerts, breach response and postmortems |
| [`docs/SUBSCRIPTION_BILLING.md`](docs/SUBSCRIPTION_BILLING.md) | Plans, Stripe, entitlements and revenue operations |
| [`docs/SAAS_ROADMAP.md`](docs/SAAS_ROADMAP.md) | Product, GTM and monetization strategy |
| [`docs/REMAINING_WORK.md`](docs/REMAINING_WORK.md) | Concrete launch gaps and owner categories |

---

## Current status and known gaps

### Implemented

- Core procurement lifecycle from request through payment.
- Multi-tenant security with Hibernate filter + PostgreSQL RLS.
- SaaS Creator tenant lifecycle, subscriptions, branding, demo requests and revenue analytics.
- Tenant data export and deletion.
- Transactional outbox, notifications, email, signed webhooks and audit.
- Keycloak MUI login and app-based account-security flows.
- Backup/verification tooling, deploy/rollback scripts, CI scans and load/visual tests.

### Not launch-ready yet

- Production/staging accounts, managed PostgreSQL PITR, secret manager and edge WAF.
- External uptime/error monitoring, status page and on-call routing.
- Independent penetration test, DPA/privacy/terms and audit-retention policy.
- Live Stripe onboarding, tax/VAT, refunds and revenue recognition.
- Production-like load-test evidence and staged restore/deploy drills.
- Some commercial, support and SaaS-metrics instrumentation.

The authoritative checklist is [`docs/REMAINING_WORK.md`](docs/REMAINING_WORK.md).

---

## Troubleshooting

### The Keycloak theme did not change

```bash
make keycloak-theme
docker compose up -d keycloak
```

Theme changes are compiled into the Keycloak image, unlike frontend Vite HMR.

### The frontend cannot resolve the shared theme

The web container must run from the repository root with `working_dir: /app/frontend`; do not mount
only `frontend/` over `/app`. Recreate the container if the Compose shape changed:

```bash
docker compose up -d --force-recreate web
```

### OpenAPI types are stale

The schema is not committed. With the API running:

```bash
make api-types
```

### VS Code rewrites Maven classes

Disable the Java extension's autobuild for this workspace
(`"java.autobuild.enabled": false` in `.vscode/settings.json`). The Eclipse language server can
overwrite `target/classes` with partial output while Maven is running.

### Ports already in use

Stop the conflicting local process or override the Compose ports in `.env`. The defaults are
PostgreSQL `5432`, API `8080`, Keycloak `8081`, web `3000`, management `9090`, MinIO `9000/9001`
and Mailpit `1025/8025`.
