# Architecture

> Owns: Durable system shape that survives an implementation rewrite (boundaries, invariants, failure posture — keep transient details in source and `docs/plans/`). Update when: components, boundaries, invariants, or failure modes change.
> Template stub: replace with real project facts and delete this line.

## System Context

`TODO:` Describe the system boundary, external actors, and key external services. Start with a C4 System Context and Container view (a short ASCII or Mermaid diagram is enough).

## Codebase Map

Name coarse modules/directories; avoid volatile line numbers or exhaustive file lists.

| Module / Domain | Path(s) | Semantic Owner (What It Owns) | Allowed Dependencies |
| --- | --- | --- | --- |
| Example module | `src/...` | Core domain rules | Shared types only |

## Dependency Rules & Parse-at-Boundary

- **Allowed direction:** e.g., `Entrypoints / Adapters -> Services -> Domain -> Shared Types` (forbid reverse or circular imports). Enforced by: `TODO` (import linter / arch test).
- **Parse, don't validate:** Decode untrusted inputs (HTTP, CLI, env, webhooks, external APIs, LLM output) once at ingress into typed internal models so core code does not carry raw untrusted data.

## Invariants & Enforcement

If a review-only invariant breaks more than once, promote it to a type, lint rule, or automated test.

| Invariant (Positive or Negative) | Scope / Boundary | Enforced By (Type / Lint / Test / Schema / Review) |
| --- | --- | --- |
| Example invariant | Boundary | Automated test |

## Anti-Slop Principles

- **One semantic owner per rule/schema:** Never duplicate business rules, enums, or policy across handlers, fixtures, and tests.
- **Extend before duplicating:** Check the Codebase Map before introducing parallel helpers or dependencies.
- **Keep adapters thin:** Routes, CLI handlers, UI views, and storage adapters translate I/O only — never reimplement domain rules.
- **Make invalid states unrepresentable:** Encode state transitions via types or state machines; fail loud at boundaries instead of adding speculative fallbacks, silent catches, or overlapping defensive checks deep inside core code.
- **Delete dead code:** Remove unused paths instead of leaving commented blocks or speculative shims.

## Failure Posture

- **Failure modes & isolation:** `TODO` — per critical dependency, define timeouts, retries/circuit-breakers, idempotency, and degraded fallback posture.
- **Rollback & recovery:** How to revert a bad deploy or back out a state/schema change safely.
