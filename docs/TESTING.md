# Testing Strategy

> Owns: Quality gates, change-type proof expectations, validation evidence rules, test layers, and test integrity. Update when: required checks, test layers, or verification standards change.
> Template stub: replace with real project facts and delete this line.

## Quality Gates

Reference command names from [AGENTS.md](../AGENTS.md#commands) and [docs/DEVELOPMENT.md](DEVELOPMENT.md); do not duplicate raw CLI flags here (mark inapplicable stages `N/A — <reason>`).

| Stage | Required Automated Checks | Required Manual / Runtime Checks |
| --- | --- | --- |
| Local / pre-commit | `TODO` | None unless UI/runtime changed |
| Pull request | `TODO` | Review proof against acceptance criteria |
| Merge to `{{DEFAULT_BRANCH}}` | `TODO` | Green CI + required approvals |
| Release / deploy | `TODO` | Post-deploy runtime smoke verification |

## Change-Type Proof Matrix

| Change Type | Minimum Required Proof |
| --- | --- |
| Bug fix | Red/Green reproduction test (fail before fix, pass after) + regression check |
| Feature / behavior | Automated boundary tests + live runtime/journey smoke verification |
| API / contract / event schema | Schema/contract lint + breaking-change diff + error-envelope tests |
| Schema / migration | Migration apply + N-1 app compatibility proof against real persistence + dry-run |
| Auth / security / trust boundary | Negative & unauthorized test cases at the real boundary (no auth mocks) |
| Refactor | Existing behavioral tests pass unchanged |
| Docs-only | Verify links, paths, and consistency with live code |

## Validation Evidence

- Attach claim-matched evidence: exact commands run, exit status, and concise observed output in the PR description or task summary.
- Never report a check as passing without running it after the final edit.
- **No zero-verification loophole:** A `TODO` gate is never permission for zero proof. While automated gates are still `TODO`, attach concrete ad-hoc proof (exact smoke command, repro input/output, or manual steps + observed result) and explicitly state what remains unverified.

## Proof Integrity & Anti-Cheating Rules

- **Never weaken checks to go green:** Do not delete/skip failing assertions, blindly update snapshots, suppress types/lints, or mock away the unit under test; if a spec legitimately changed, cite it explicitly.
- **Prove at the right boundary (avoid false proxies):** Unit tests or HTTP `200` != working user journey; generated freshness != source-to-output parity; green build/upload != healthy live deployment; coverage % != standards/contract compatibility; scanner finding != proven impact (nor green SAST != safe auth); policy self-consistency != runtime/CI enforcement.
- **Promote recurring failures to validators:** If a bug class or agent mistake recurs, encode it as an automated test, type invariant, or lint rule.

## Test Layers, Fixtures & Flaky Tests

- **Layers:** Unit (pure domain/invariants), Contract (API/event schema compatibility), Integration (real DB/boundary wiring), E2E / Smoke (critical user journey).
- **Fixtures & mocking:** Build fixtures via domain contracts/builders (not brittle internal snapshots). Mock external third-party/network systems; avoid mocking internal modules, auth boundaries, or persistence in integration tests.
- **Flaky tests:** Quarantine only with an owner, tracking issue, and expiry; never silently ignore.
