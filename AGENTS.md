# AGENTS.md

WordPress site template (Bedrock) orchestrated with Docker Swarm via
[lampy](https://github.com/koromerzhin/lampy) and
[task](https://taskfile.dev/). Root holds orchestration/config; app code
lives in generated `apps/`.

## Prerequisites

- `task` (go-task), Docker, Node 24 (see `.nvmrc`), lampy cloned.
- Clone with submodules (`git clone --recursive`); `taskfiles/` is a
  submodule.

## Setup & launch

```sh
cp .env.example .env
git clone --branch 6.1.1 https://github.com/koromerzhin/lampy.git lampy
cd lampy && task exec && cd ..
task exec
```

`task exec` is the canonical full launch. It runs `create:apps`
(composer `roots/bedrock` into `apps/`).

Bedrock app env: copy `.env.wordpress` to `apps/.env`, fill salt keys.

## Commands

- Lint all: `task lint:all`
- Single linters: `task lint:yml`, `lint:md`, `lint:action`, `lint:docker`
- Shell in www container: `task shell`
- Composer in container: `task composer:exec CMD="…"`
- E2E: `npx cypress run` / `npx cypress open`
- Release: `npm run release` (needs `main`, runs lint first)
- Git hooks: `.githooks/`; enable via `task hooks:install`
- Remove stack: `task remove`

## Architecture

- `apps/` — generated, gitignored Bedrock project.
- `taskfiles/` — git submodule of reusable tasks.
- `conf/` — Apache/PHP config mounted in containers.
- `database_init/` — SQL seed (`01_wordpress.sql`).
- `cypress/` — E2E tests (single spec).
- `webpack.config.js` — Symfony Encore → `apps/public/build/`.

## Gotchas

- `.env` and `apps/` gitignored; never commit.
- lampy must run first (external Docker networks), ref `6.1.1`.
- Node 24 per `.nvmrc`; CI uses it.
- Lint ignores `taskfiles/` and `apps/` for yml/md.
- Release needs branch `main` and passing lint.
