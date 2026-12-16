# GharKosh

A finance tracker and budgeting platform for personal, family and business use.

> Status: early development (Phase 0: setup). See [CHANGELOG.md](CHANGELOG.md).

## Stack

- **API:** Python 3.14, FastAPI, PostgreSQL, SQLAlchemy 2.0, Alembic
- **Apps:** React Native + Expo (Android, iOS, web PWA): GharKosh and GharKosh Admin
- **Website:** Next.js + shadcn/ui
- **WhatsApp (planned):** log expenses and get alerts by chatting with a bot, through the official WhatsApp Business Platform
- **Monorepo:** pnpm workspaces + Turborepo (JS/TS), venv + pip-tools (Python), a root `Makefile`

## Getting started

Prerequisites: Python 3.14, Node (version in `.nvmrc`), pnpm, Docker.

```bash
make setup   # create the Python venv, install JS and Python dependencies
make test    # run every test suite
```
