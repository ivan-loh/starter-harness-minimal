# Documentation Index

> Purpose: Map the docs, explain what each document is for, and show where the main answers live.
> When to update: When files are added, removed, renamed, or reassigned.
> Owner: {{OWNER_NAME}}.

## Main Rules

- `docs/INDEX.md` is the file map for the docs.
- `README.md` is the main file for humans.
- `AGENTS.md` is the model-neutral entry point for coding agents.
- `CLAUDE.md` is the Claude Code-specific instruction file.
- `TODO.md` tracks setup items that cannot be known before the template is copied.
- `docs/PRD.md` owns product scope and requirements.
- `docs/ARCHITECTURE.md` owns system structure.
- `docs/TESTING.md` owns testing rules.

## Reading Order

- Humans: `README.md` -> `docs/INDEX.md` -> `docs/DEVELOPMENT.md` -> `docs/PRD.md` -> task-specific docs
- LLMs: `AGENTS.md` -> `README.md` -> `docs/INDEX.md` -> `TODO.md` -> task-specific docs
- Claude Code: `AGENTS.md` -> `README.md` -> `docs/INDEX.md` -> `TODO.md` -> `CLAUDE.md` -> task-specific docs

## Root Files

- `README.md`: start here if you are a person
- `AGENTS.md`: start here if you are a coding agent
- `CLAUDE.md`: Claude Code-specific guidance
- `TODO.md`: setup work for the copied project

## Core Docs

- `docs/DEVELOPMENT.md`: local setup, commands, and working rules
- `docs/PRD.md`: goals, scope, and requirements
- `docs/ARCHITECTURE.md`: system shape and key boundaries
- `docs/TESTING.md`: testing layers and required checks

## Where To Look

- What is this project and why does it exist? `README.md`, `docs/PRD.md`
- How do I run it locally? `docs/DEVELOPMENT.md`
- How is it structured? `docs/ARCHITECTURE.md`
- How do we test it? `docs/TESTING.md`
- What setup work remains? `TODO.md`
- What should I read next? `docs/INDEX.md`, `AGENTS.md`, `CLAUDE.md`

## Feature Workflow

- `docs/specs/FEATURE_SPEC_TEMPLATE.md`: feature problem and outcome
- `docs/specs/IMPLEMENTATION_PLAN_TEMPLATE.md`: technical plan for an approved spec
- `docs/specs/TASK_BREAKDOWN_TEMPLATE.md`: small reviewable tasks
