# AGENTS

> First-time setup: if `BOOTSTRAP.md` exists, complete Phase 1 before feature work (finish Phases 2–3 once the stack exists, then delete this line with `BOOTSTRAP.md`).

## Commands

Canonical daily commands (`docs/DEVELOPMENT.md` links here; replace `TODO` once the stack is chosen):

- Install: `TODO`
- Run: `TODO`
- Test: `TODO`
- Lint / Format: `TODO`
- Build / Verify: `TODO`

## Working Rules

- Never invent commands, checks, deployment steps, or ownership; if still `TODO`, state that explicitly (update the owning doc only once facts are verified).
- Run documented safe commands and read-only inspection autonomously (see `docs/DEVELOPMENT.md`); ask before destructive, external-state, or delivery actions (direct pushes to default branch, PR merges, deploys).
- Promote recurring failures to types, lints, tests, or hooks before adding prose rules here; keep `AGENTS.md` <= 100 lines of executable rules only (put directory-scoped rules in nested `<dir>/AGENTS.md` and rationale in code comments or `docs/`).
- Delete stale guidance instead of adding tombstones or layering contradictory notes; if two docs disagree, fix the owning doc and align the other in the same change.
- Never bypass hooks (`--no-verify`), disable lint rules, or weaken/skip failing tests to go green (fix the root cause or stop and ask).
- Keep diffs focused and state assumptions explicitly.
- Size the workflow to the change — skip plans for trivial and small work:
  - **Trivial** (typos, 1-line tweaks): edit directly; run relevant check.
  - **Small** (1–3 files, localized fix, no contract/schema/auth change): reproduce bugs with a failing test first; no plan.
  - **Medium** (ambiguous feature, contract/auth/additive schema change, or real tradeoffs): copy `docs/plans/TEMPLATE.md` to `docs/plans/<YYYY-MM-DD>-<slug>.md` and get Gate 1 approval before coding.
  - **Large** (cross-cutting architecture, breaking/complex migrations, multi-session, or risky rollout): copy `docs/plans/TEMPLATE.md` (as above), get Gate 1 approval, and execute in reviewable slices.

## Read Before Editing

Open only the matching doc(s):

| Before changing... | Read first |
| --- | --- |
| Product scope, user-facing behavior, or requirements | `docs/PRD.md` |
| System boundaries, components, invariants, or codebase map | `docs/ARCHITECTURE.md` |
| Test layers, fixtures, or quality gates | `docs/TESTING.md` |
| Prerequisites, extended commands, command safety, env vars, or gotchas | `docs/DEVELOPMENT.md` |

## Definition of Done

- Validation evidence in the PR or task summary: exact commands run and outcomes (if automated gates are still `TODO`, attach concrete runtime/smoke proof), per `docs/TESTING.md`.
- Owning docs synced in the same change.
- Medium/Large plan closed out via Gate 2 (durable facts compounded into owning docs; `Status: Shipped`).
- Remaining risks or open product questions recorded in `docs/PRD.md` (`## Open Questions`).
