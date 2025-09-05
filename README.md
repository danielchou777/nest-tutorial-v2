## NestJS Tutorial & Curriculum

A practical, AWS-friendly path to learn NestJS by building a production-ready REST API. Short modules, minimal dependencies, hands-on from day one.

### Objectives
- Build a real API end-to-end: config, database, auth, validation, testing, docs, and deployment.
- Learn essential OOP fundamentals: classes, interfaces, composition over inheritance, and SOLID basics applied to services and modules.
- Understand dependency injection (DI) in practice: providers, tokens, scopes, optional providers, and module boundaries; how Nest wires dependencies.
- Understand NestJS core concepts: modules, controllers, providers, pipes, guards, interceptors, filters.
- Learn containerization with Docker: multi-stage images, docker-compose for local dev/test, image hardening, and health checks.
- Learn Infrastructure as Code with Terraform: provision AWS resources (ECR/ECS Fargate or Lambda + API Gateway, RDS, VPC, SSM Parameter Store), remote state, and simple CI/CD hooks.
- Learn practical design patterns in NestJS: Repository, Strategy, Factory, Adapter, Decorator, and CQRS-lite—when and how to apply them.
- Learn production practices: environment config, structured logging, observability, error handling, and AWS deployment.

### Prerequisites
- Comfortable with TypeScript basics.
- Node.js 20+ (use `nvm`), Docker Desktop, Terraform CLI, and Postgres (via Docker).
- macOS terminal basics.

### What we’ll build (Project)
- **Task Tracker API** (monorepo-ready structure, but start as a single service)
  - Users (sign up/login), JWT auth, roles.
  - Tasks (CRUD), categories, pagination, filtering.
  - Robust validation and error handling.
  - Postgres + Prisma (default; can swap to TypeORM if preferred).
  - API docs (OpenAPI) and tests (unit + e2e).
  - Optional: Caching, background jobs, and AWS deployment.

---

## Module Overview (10 modules, ~60–90 min each)

### Module 0 — Environment Setup & Docker Basics
- Install Node.js 20+, `@nestjs/cli`, Docker, Terraform CLI, and project scaffolding.
- Create base project, git init, basic scripts, and health endpoint.
- Run local Postgres via Docker (`docker run`) or `docker-compose.yml` (db service).
- Deliverable: App runs at `http://localhost:3000/health`; `docker compose up -d db` works.

### Module 1 — NestJS Fundamentals + OOP/DI
- Modules, controllers, providers, and DI; request lifecycle.
- OOP essentials (classes, interfaces) and SOLID basics in services.
- Patterns primer and mapping to Nest: Repository boundary in services, Strategy for task sorting/filtering, Factory for providers.
- Deliverable: `/tasks` CRUD in-memory; unit tests for `TaskService`.

### Module 2 — Configuration & Validation
- Config module, `.env` management, schema validation with `class-validator` or `zod`.
- Profiles: development vs production.
- Deliverable: Invalid/missing envs fail fast; config injected where needed.

### Module 3 — Database with Prisma + Postgres
- Prisma schema, migrations, seed data; connect to Postgres in Docker.
- Apply Repository boundary via services; favor composition.
- Deliverable: Services use Prisma; DB persistence for tasks and users.

### Module 4 — RESTful APIs (Tasks)
- DTOs, validation pipes, pagination, filtering, and error patterns.
- Apply Strategy pattern for sorting/filtering; clean query utils.
- Deliverable: `/tasks` endpoints with pagination/filtering wired to DB.

### Module 5 — AuthN/AuthZ (JWT, Guards)
- Signup/login, password hashing, JWT strategy, roles guard, and route protection.
- Deliverable: Authenticated routes with role-based access (`admin`, `user`).

### Module 6 — Architecture & Design Patterns in NestJS
- Deep dive: Repository, Strategy, Factory, Adapter, Decorator, CQRS-lite.
- Refactor selected features to use patterns where beneficial.
- Deliverable: Pattern-oriented architecture with clear boundaries and tests.

### Module 7 — Interceptors, Filters, and Pipes
- Global exception filter with consistent error response.
- Logging and timing interceptor (shows Decorator/Interceptor pattern interplay).
- Custom pipes for parsing/validating IDs.
- Deliverable: Clean, predictable API responses and errors.

### Module 8 — Testing (Unit + e2e)
- Jest setup, testable modules, supertest for e2e.
- Use a separate test database or `prisma db push` to a test schema.
- Deliverable: CI-friendly `npm run test` and `npm run test:e2e`.

### Module 9 — API Documentation & Production Practices + Dockerization
- Swagger/OpenAPI, DTO decorators, versioning/grouping.
- Structured logging (pino), request IDs, graceful shutdowns, rate limiting, CORS.
- Containerization: multi-stage Dockerfile, non-root user, healthcheck, minimal images; `docker compose` for dev.
- Deliverable: `/docs` available; production-ready container image.

### Module 10 — AWS Deployment with Terraform
- Terraform basics: providers, state (S3 + DynamoDB lock), workspaces.
- Path A (ECS Fargate): provision ECR, ECS service, ALB/Target Group, RDS Postgres, SSM Param Store, CloudWatch logs, IAM roles.
- Path B (Lambda): Nest adapter for Lambda, API Gateway, SSM, CloudWatch logs, IAM.
- CI/CD hint: push on `main` triggers image build/push and `terraform apply` (manual approval).
- Deliverable: Deployed API with infra managed by Terraform and secrets in SSM.

---

## Milestones & Checkpoints

- **M1**: Base app + health check (Modules 0–1)
- **M2**: Config + DB wired (Modules 2–3)
- **M3**: Task API complete (Module 4)
- **M4**: Auth complete (Module 5)
- **M5**: Architecture with patterns (Module 6)
- **M6**: Ops-quality API + containerization (Modules 7–9)
- **M7**: AWS deployed with Terraform (Module 10)

---

## Commands Cheat Sheet

- **Scaffold**: `nest g module tasks`, `nest g controller tasks`, `nest g service tasks`
- **Run**: `npm run start:dev`
- **Test**: `npm run test`, `npm run test:e2e`
- **Prisma**: `npx prisma migrate dev`, `npx prisma studio`
- **Docker**: `docker build -t task-api .`, `docker compose up -d`, `docker compose logs -f`
- **Terraform**: `terraform init`, `terraform fmt`, `terraform validate`, `terraform plan`, `terraform apply`

---

## Technology Choices

- **Framework**: NestJS (Express adapter)
- **DB**: Postgres (Docker local, AWS RDS prod)
- **ORM**: Prisma (default; can switch to TypeORM if you prefer)
- **Auth**: JWT + roles
- **Validation**: `class-validator` or `zod` (pick one; default to `class-validator` for Swagger compatibility)
- **Logging**: `pino` (JSON logs for CloudWatch)
- **Docs**: Swagger (OpenAPI)
- **IaC**: Terraform (AWS focus)

---

## Next Step

Say “go” to continue with Module 1 after you confirm Module 0 runs:
- Initialize the Nest app in this folder.
- Add health check.
- Set up Dockerized Postgres (and optional compose).
- Commit the baseline.