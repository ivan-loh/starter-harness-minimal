# Project Bootstrap

> Temporary setup checklist for a newly generated repository. Complete Phases 1–3, then delete this file (`git rm BOOTSTRAP.md`). Never use `BOOTSTRAP.md` as an ongoing backlog.

## Day-0 Agent Prompt (Copy & Paste)

```text
Inspect this repository first (manifests, git branch, existing code), then read BOOTSTRAP.md and run Phase 1 only.
Ask me all missing Phase 1 inputs in ONE concise batch:
1. Project name and 1-sentence description
2. Primary owner or team name
3. Primary language/stack (or "TBD" if undecided) and default branch
4. License choice to replace the MIT-0 template license (e.g., Proprietary / delete LICENSE, MIT + year/holder, or Apache-2.0)
5. A 1-paragraph Problem statement, MVP In-Scope summary, and 2–4 Non-Goals for docs/PRD.md

After I reply: apply confirmed facts only — delete the README banner, replace tokens across README.md, docs/DEVELOPMENT.md, and docs/TESTING.md, apply my confirmed LICENSE choice and update the License line in README.md, fill Problem/Scope/Non-Goals in docs/PRD.md (replacing any untouched example rows with TBD before deleting its `Template stub:` line), extend `.gitignore` if a stack already exists, and verify zero tokens remain with `git grep --untracked -n -E '[{][{](PROJECT_NAME|PROJECT_DESCRIPTION|OWNER_NAME|PRIMARY_LANGUAGE|DEFAULT_BRANCH)[}][}]' -- ':!BOOTSTRAP.md'` (exit 1 means 0 matches). Never invent commands, tests, or architecture; leave untouched docs with their `Template stub:` line.
```

## Phase 1: Day-0 Setup (< 2 Minutes)

- [ ] Delete the template banner block at the top of `README.md`.
- [ ] Replace the 5 template tokens (`{{PROJECT_NAME}}`, `{{PROJECT_DESCRIPTION}}`, `{{OWNER_NAME}}`, `{{PRIMARY_LANGUAGE}}`, `{{DEFAULT_BRANCH}}`) across `README.md`, `docs/DEVELOPMENT.md`, and `docs/TESTING.md` (use `TBD` if primary language is undecided).
- [ ] **License decision:** `LICENSE` ships as `MIT-0` so you can freely adopt the template. Replace `LICENSE` with your real license (e.g., MIT/Apache-2.0 with your copyright) or `git rm LICENSE` for proprietary code, and update the License line in `README.md`.
- [ ] Review `.gitignore` and append language/framework build ignores once a stack is chosen.
- [ ] Fill in **Problem**, **Scope & Non-Goals** in `docs/PRD.md` and delete its `Template stub:` line once real facts are written.

## Phase 2: First Stack & Core Truth

- [ ] Wire real daily commands (`Install`, `Run`, `Test`, `Lint / Format`, `Build / Verify`) into `AGENTS.md` (`## Commands`).
- [ ] Fill in runtime prerequisites, env vars, extended commands, and gotchas in `docs/DEVELOPMENT.md`, and quality gates in `docs/TESTING.md`.
- [ ] Fill in initial codebase map, dependency rules, invariants, and failure posture in `docs/ARCHITECTURE.md`.
- [ ] Add CI once the real stack is known.

## Phase 3: Delete Bootstrap Artifacts

- [ ] Verify zero unresolved tokens remain (`git grep --untracked -n -E '[{][{](PROJECT_NAME|PROJECT_DESCRIPTION|OWNER_NAME|PRIMARY_LANGUAGE|DEFAULT_BRANCH)[}][}]' -- ':!BOOTSTRAP.md'` — exit `1` means zero matches).
- [ ] Run `git rm BOOTSTRAP.md`.
- [ ] Remove the top setup line from `AGENTS.md` and step 1 (`BOOTSTRAP.md`) from `README.md`.
- [ ] Move any open product questions or follow-ups to `docs/PRD.md` (`## Open Questions`).

---

*Optional — Gemini CLI users:* To load `AGENTS.md` natively (alongside `GEMINI.md`), set `{"context": {"fileName": ["AGENTS.md", "GEMINI.md"]}}` in `~/.gemini/settings.json` or `.gemini/settings.json`.
