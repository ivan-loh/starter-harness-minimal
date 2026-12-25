# Development

> Owns: Local environment, prerequisites, extended commands, agent command safety, and repo gotchas. Update when: runtime versions, env vars, commands, or local workflows change.
> Template stub: replace with real project facts and delete this line.

## Stack Summary

- Primary language: `{{PRIMARY_LANGUAGE}}`
- Default branch: `{{DEFAULT_BRANCH}}`
- Runtime / toolchain versions: `TODO`

## Prerequisites

- List required runtimes, package managers, and local services (Docker, DB, queues).

## Commands

Canonical daily commands (`Install`, `Run`, `Test`, `Lint / Format`, `Build / Verify`) live in [AGENTS.md](../AGENTS.md#commands). Record extended verification commands here (mark inapplicable rows `N/A — <reason>`):

| Task | Command | Notes |
| --- | --- | --- |
| Targeted test (single file/case) | `TODO` | Inner-loop target `<60s` |
| Typecheck | `TODO` | Read-only static check |
| Runtime smoke & local log check | `TODO` | Live health/CLI/E2E sanity + local log inspect |
| Full pre-PR verify | `TODO` | Full local gate (superset of `Build / Verify`) |

## Inner-Loop & Tool Legibility

- Iterate on targeted tests + typecheck (`<60s`); run full pre-PR verify before handoff.
- Prefer runner flags that stay quiet on pass and emit concise, actionable failure output.
- **Never mask exit codes:** Do not pipe test or verify commands through `head`/`tail`/`grep` without `set -o pipefail` (SIGPIPE can hide non-zero failures); use native test-runner filter/bail flags instead.

## Agent Command Safety

- **Safe (run autonomously):** Read-only inspection, local/ephemeral test DB migrations, targeted/full tests, typecheck, lint/format check, build, and local verify.
- **Restricted (ask before running):** Adding/upgrading dependencies (verify package legitimacy), shared/staging DB resets or migrations, paid/stateful external API calls, git history rewrites, direct pushes to `{{DEFAULT_BRANCH}}`, PR merges, non-production deploys *(production mutations are human-only)*.
- **Blocking / interactive (never run inline):** Dev servers, watch modes, or interactive prompts — require non-interactive flags or explicit timeouts.

## Environment Rules

- Commit `.env.example` with non-secret defaults; never commit `.env` or live credentials.
- Document whether automated tests run fully offline without external credentials.

## Non-Obvious Landmines / Gotchas

- Record only repo-specific traps that agents or new engineers cannot infer from standard tooling (delete obsolete items as they are fixed).
