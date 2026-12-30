---
paths:
  - "src/**"
  - "**/*.cs"
  - "**/*.ts"
  - "**/*.tsx"
  - "**/*.js"
  - "**/*.py"
  - "**/*.go"
---
# Architecture & Coding Invariants

Apply to all production code changes. Enforce clean layer boundaries and defensive concurrency.

## 1. Layer Direction & Boundaries
`Presentation → Application → Domain ← Infrastructure`

- **Presentation (Controllers / Endpoints / UI / CLI):** Thin transport layer only. Calls Application handlers/services exclusively; never accesses persistence/repositories directly or embeds business rules/state machines. Keep transport DTOs separate from domain models.
- **Application (Use Cases / Handlers / Services):** Orchestrates workflows and transactions; defines port interfaces. Never imports infrastructure drivers or transport specifics.
- **Domain (Entities / Value Objects / Events / State Machines):** Pure business rules with zero framework/ORM/I/O dependencies. Enforce invariants via guarded methods—no arbitrary public state setters. Technical connection/device state is NOT domain state.
- **Infrastructure (Persistence / Brokers / External Clients):** Implements Application/Domain ports; handles I/O, retries, timeouts, and serialization. Translates infra exceptions into typed errors; zero business logic in repositories or mappers.

## 2. Persistence, Concurrency & State Discipline
- **Read/Write Segregation:** Keep transactional write state separate from read-heavy telemetry, operational logs, and append-only audit trails.
- **Partitioned Concurrency:** Use keyed/partitioned FIFO queues/channels for sequential per-aggregate processing while parallelizing independent entities.
- **Scoped Locks:** Acquire scoped/RAII locks for critical mutations, re-read state inside the lock, and never hold locks across external network calls.
- **Capacity & Cancellation:** Enforce capacity/buffer/queue guards before accepting work. Cancelled/aborted workflows must reset cleanly with **zero orphan or ghost records**.

## 3. Messaging & Events
- **Persist Before Publish:** Persist critical state before emitting outbound events (use Outbox pattern when delivery guarantees are required).
- **Idempotency:** All event/message consumers must safely handle duplicate delivery. Separate commands (validatable intents) from events (immutable facts).

## 4. Async, DI, Errors & Observability
- **Async End-to-End:** Propagate cancellation/abort signals (`CancellationToken`, `AbortSignal`, `context.Context`) through all I/O. Never block async threads synchronously.
- **Explicit DI & Strict Typing:** Inject dependencies explicitly (no service locators or mutable global/static state). Enable strict nullability/type checking.
- **Typed Errors:** Distinguish Domain, Validation, and Infrastructure errors explicitly. Never swallow exceptions.
- **Safe Structured Logging:** Include correlation/entity IDs; never log credentials, tokens, passwords, or PII.
