# OrderFlow

OrderFlow is a backend service for managing the lifecycle of e-commerce orders, from stock reservation to payment confirmation and asynchronous notification.

The project focuses on explicit business invariants, predictable failure handling, transactional consistency, idempotency, and maintainable modular architecture.

> **Project status:** Early development. The repository currently contains the application foundation, development tooling, and automated quality checks. Product capabilities listed below are planned and will be delivered incrementally.

## Problem

Order processing involves more than storing an order record. A reliable system must coordinate inventory, payments, authorization, retries, and external communication without corrupting business state.

OrderFlow is designed to address scenarios such as:

- preventing stock from being oversold under concurrent requests;
- releasing or confirming a reservation exactly once;
- safely retrying commands without duplicating their effects;
- preserving order totals when product data changes;
- restricting access to resources owned by another user;
- recovering from partial failures in external integrations.

## Planned capabilities

OrderFlow will be developed as a modular monolith with the following modules:

- **Identity** — users, sessions, roles, and permissions;
- **Catalog** — products and product information used by orders;
- **Inventory** — stock levels, reservations, and reservation expiration;
- **Orders** — order creation and lifecycle management;
- **Payments** — deterministic payment-provider simulation;
- **Notifications** — asynchronous delivery with retries and deduplication.

The first product milestone will cover a complete inventory reservation flow:

```text
Create product
→ add stock
→ reserve stock
→ confirm or release reservation
```

## Target business guarantees

The implementation will be developed and tested against the following guarantees:

- available stock never becomes negative;
- a reservation is released or confirmed at most once;
- retrying an idempotent command does not repeat its effect;
- users cannot access another user's resources without permission;
- order totals use captured product facts and money-safe representation;
- repeated external delivery does not duplicate business effects.

These are design targets and will only be marked as implemented when supported by executable tests.

## Architecture

OrderFlow starts as a modular monolith. Each business capability owns its state and exposes an explicit boundary to other modules.

Distributed components, CQRS, and message brokers will only be introduced when a documented requirement justifies their operational and architectural cost.

## Technology

### Current foundation

- Node.js 24
- NestJS 11
- TypeScript with strict mode
- Jest and Supertest
- ESLint
- Prettier

### Planned infrastructure

- PostgreSQL for durable application state
- Docker Compose for local infrastructure
- REST and OpenAPI for the public API contract
- Redis and BullMQ for asynchronous processing when required

## Prerequisites

- Node.js `>=24 <25`
- npm 11

The exact Node.js version used by the project is stored in `.nvmrc`.

## Getting started

Install the expected Node.js version:

```bash
nvm use 24.18.0
```

Install dependencies from the lockfile:

```bash
npm ci
```

Start the application in development mode:

```bash
npm run start:dev
```

By default, the HTTP server listens on:

```text
http://localhost:3000
```

The port can be overridden with the `PORT` environment variable.

## Available commands

| Command                | Purpose                                              |
| ---------------------- | ---------------------------------------------------- |
| `npm run start:dev`    | Start the application in watch mode                  |
| `npm run build`        | Compile the application                              |
| `npm run format`       | Format supported project files                       |
| `npm run format:check` | Check formatting without modifying files             |
| `npm run lint`         | Run ESLint with zero warnings allowed                |
| `npm run lint:fix`     | Apply safe automatic ESLint fixes                    |
| `npm run test`         | Run unit tests                                       |
| `npm run test:e2e`     | Run end-to-end tests                                 |
| `npm run test:cov`     | Generate a test coverage report                      |
| `npm run check`        | Run formatting, linting, tests, e2e tests, and build |

## Quality standard

Before a change is considered ready for review, the full local check must pass:

```bash
npm run check
```

Business invariants and failure paths will be verified with automated tests. A green build alone is not treated as proof of correctness.

## Development workflow

The repository follows GitHub Flow:

1. Start work from a written task or GitHub Issue.
2. Create a short-lived branch from an up-to-date `main`.
3. Implement one independently reviewable change.
4. Add or update relevant tests and documentation.
5. Run `npm run check`.
6. Open a pull request describing behavior, risks, and verification.
7. Squash merge only after all required checks pass.

Commit messages follow the Conventional Commits convention, for example:

```text
feat(inventory): add stock reservation endpoint
fix(orders): prevent duplicate order confirmation
test(inventory): cover concurrent reservation attempts
```

## Roadmap

1. Repository foundation and continuous integration
2. Catalog and inventory reservation vertical slice
3. PostgreSQL persistence and transactional guarantees
4. Order lifecycle
5. Authentication, authorization, and ownership
6. Payment-provider simulation and idempotency
7. Asynchronous notifications and reliable delivery
8. Observability, performance testing, and operational runbooks

Roadmap items describe planned work and are not claims of completed functionality.

## License

This project is licensed under the MIT License. See `LICENSE` for details.
