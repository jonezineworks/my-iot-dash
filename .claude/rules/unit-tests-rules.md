---
paths:
  - "**/*Test*/**"
  - "**/*Tests/**"
  - "**/*Test*.cs"
  - "**/*.test.*"
  - "**/*.spec.*"
---
# Unit Testing Invariants

Apply when creating, modifying, or reviewing tests.

## 1. Conventions & Structure
- **Pattern:** Strict **Arrange / Act / Assert (AAA)** with clear system-under-test naming (follow repo/language convention, e.g., `_sut` in C#, `sut` or descriptive subject in TS/Python/Go).
- **Naming:** Express `[Action]_[Condition]_[ExpectedResult]` (or idiomatic `describe`/`it` equivalent in JS/TS).
- **Behavior Over Implementation:** Assert observable outcomes, domain state transitions, and port interactions—never test private internals directly.

## 2. Isolation & Doubles
- **Real Domain, Mocked I/O:** Instantiate real domain entities, value objects, events, and concurrency primitives. Mock/stub only external boundaries (repositories, Unit of Work, HTTP/broker clients, loggers).
- **Zero External Dependencies:** Unit tests must never hit real databases (including relational in-memory substitutes), live networks, filesystems, or brokers.

## 3. Determinism & Async
- Always `await` async operations and verify cancellation/abort propagation when exposed.
- Never use arbitrary sleeps (`sleep`/`setTimeout`/`Thread.Sleep`) or wall clocks (`Date.now`/`DateTime.UtcNow`); use deterministic signals/fakes and injectable clocks/timers.
- Tests must be order-independent with zero shared mutable static/global state.

## 4. Required Coverage (Happy & Unhappy Paths)
Every feature or bug fix must test:
- **Happy paths:** Standard workflows, valid state transitions, expected persistence/events.
- **Unhappy & boundary paths:** Capacity/saturation rejections, lock conflicts and idempotent retries, invalid state transitions, downstream faults/timeouts, null/zero/limit edges.
- **Cancellation invariant:** Cancelling before execution resets state cleanly and asserts **zero orphan/ghost records**.
- **Regressions:** Every bug fix includes a dedicated repro test.
