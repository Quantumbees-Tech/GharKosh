# AGENTS.md

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. Humans should start with [README.md](README.md).

## Project

GharKosh is a finance tracker and budgeting platform for **personal, family and business** use. Everything belongs to a **workspace** (type: personal, family or business). Features are **modules** that are switched on per workspace type.

- v1.0 ships **Personal + Family**. Business comes in 1.x. Don't build business features before 1.0 unless the maintainer asks for them.
- **Clients:** the member app, the admin app and the website. A **WhatsApp channel** is planned for after Phase 11 (AI natural-language entry). Don't start it earlier.

### WhatsApp channel (planned, not started)

WhatsApp is **another client of the same backend, not a replacement for the apps**. Budgets, reports, exports, roles and 2FA still live in the apps.
- Use the official **WhatsApp Business Platform (Cloud API)** only. Never use unofficial libraries that drive a personal number (whatsapp-web.js, Baileys): they break WhatsApp's terms and get numbers banned.
- It's a thin `whatsapp` channel module: a FastAPI webhook that calls other modules' public services, behind a feature flag. It contains no business logic.
- A phone number is linked to a user once, verified by OTP. Every message goes through the same permission checks as the API.
- **Expense logging happens in a 1:1 chat with the bot**, never in a group. The bot parses the message with the `ai` module and the user confirms before anything is saved.
- Alerts (budget 80%/100%, bills, settle-up) go to individuals. Group messages, if any, carry totals only, never one member's details.
- Meta's API, pricing and group support change often. Check the current Cloud API docs before designing or building any of this.
- Current progress is in [CHANGELOG.md](CHANGELOG.md). Read its `[Unreleased]` section and the "Current phase" comment before you start.

## This is a learning project

The maintainer is a TypeScript/React Native developer **learning Python and FastAPI** through this repo. Every task has a collaboration mode, and you must respect it:

| Mode | What you do |
|---|---|
| **build** | Write the code once the plan is agreed. Deliver it in small, reviewable chunks. The maintainer must be able to explain every line, so point out anything non-obvious. |
| **pair** (default for backend Python) | **Don't write the implementation.** Review the maintainer's code like a PR: correctness, security, module boundaries, tests, naming. |
| **solve** (algorithms and tricky logic) | **No code at all.** Give the problem statement, constraints, edge cases and test cases. Give hints in levels, and only when asked. |

If the mode isn't stated, ask. Never paste unrequested code for pair or solve tasks, even if it would be faster.

## Repository layout

Status: **Phase 0, scaffolding in progress.** Most of these folders don't exist yet. Create them only as part of the task you've been given.

```
apps/member/        Expo app "GharKosh" (Android, iOS, web PWA)
apps/admin/         Expo app "GharKosh Admin" (Android, iOS, web PWA)
apps/website/       Next.js + shadcn/ui marketing site and /join/[code] page
services/api/       FastAPI backend (src/gharkosh_api/, migrations/, tests/)
packages/           Shared TS packages: api-client, core, ui, design-tokens,
                    tailwind-config, i18n, feature-*, testing, eslint-config, tsconfig
docs/               architecture/, adr/, api/, design/, testing/, security/, guides/
infra/              docker-compose (postgres, redis, minio) and deploy configs
```

Each backend module (`services/api/src/gharkosh_api/modules/<name>/`) has: `router.py`, `service.py`, `repository.py`, `models.py`, `schemas.py`, `permissions.py` and `errors.py`.

## Tooling

- **Python:** 3.14 (see `.python-version`). We use **classic `venv` + `pip` + `pip-tools`, not uv** (decided 2026-12-12, to be recorded in ADR 0001). Dependencies are declared in `services/api/pyproject.toml` and pinned with `pip-compile` into `requirements*.txt`. Don't add uv, Poetry or Pipenv files.
- **Node:** version in `.nvmrc`, **pnpm** workspaces + Turborepo. Don't use npm or yarn.
- **Root `Makefile`:** the single entry point across languages. Planned targets: `setup`, `dev`, `test`, `test-e2e`, `lint`, `migrate`, `gen-client`, `i18n-check`. Check that a target exists before you tell someone to run it.
- **Expo monorepo setup:** follow the current Expo docs, not memory. These change between SDK versions.

## Non-negotiable rules

1. **Money is never a float.** Store integer paise (`BIGINT`), use `Decimal` at the edges, and format only in the UI.
2. **Module boundaries:** modules call each other only through their public `service` interfaces, never another module's models or repositories. import-linter (Python) and ESLint boundary rules (TS) enforce this.
3. **Every workspace is isolated:** cross-workspace data access must be impossible, and tests must prove it.
4. **The backend enforces all permissions.** The admin/member app split, and any messaging channel such as WhatsApp, is about UX, not security.
5. **The API returns error codes, not English sentences.** Clients translate them.
6. **No hard-coded user-facing strings** in the apps or website. Use `packages/i18n` keys (English is the source language, Hindi the first translation).
7. **API types are generated** from FastAPI's OpenAPI schema into `packages/api-client`, never hand-written. A contract change updates the client in the same PR.
8. **Every DB change is an Alembic migration** that also downgrades.
9. **AI output is schema-validated** and confirmed by the user before it's saved. The LLM never writes SQL.
10. **Secrets** go only in git-ignored `.env` files. Keep `.env.example` up to date.

## Testing

A feature is not done without tests:
- **Backend:** pytest unit tests, integration tests against **real PostgreSQL** (never SQLite), a parametrized permission matrix (endpoint × workspace type × role), Hypothesis for money and settlement math, and factories for test data. Coverage on `modules/` must stay ≥ 85%.
- **Apps:** Jest + React Native Testing Library, MSW handlers from `packages/testing`, Maestro (native E2E), Playwright (web E2E).
- **Bug fixes:** a bug found by hand gets a failing regression test **before** the fix.

## Git workflow

- Use short-lived branches and a PR to `main` (squash-merge). Don't commit directly to `main`.
- Commit messages are [Conventional Commits](https://www.conventionalcommits.org/) with a scope from: `api`, `member`, `admin`, `website`, `ui`, `i18n`, `onboarding`, `ledger`, `budgeting`, `family`, `business`, `reports`, `data-exchange`, `ai`, `infra`, `docs`.
- Every merged change adds a line under `[Unreleased]` in `CHANGELOG.md` (Keep a Changelog format). Each completed phase is cut as a minor release.
- Significant technical decisions get an ADR in `docs/adr/`.
- Don't commit, push or open PRs unless the maintainer asks you to.
