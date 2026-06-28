# AGENTS.md — Project Guide for AI Agents

## What this project is
A TypeScript monorepo: a Node/Express API in `api/` and a React
front-end in `web/`. Shared scripts live in `scripts/`.

## Setup & Build Commands
- Always run `npm install` before building.
- Build the API: `npm run build --workspace api`
- Run tests: `npm test` (uses Vitest)
- Lint before committing: `npm run lint`

## Conventions
- Conventional Commits for all commit messages (feat:, fix:, chore:).
- Never commit secrets or `.env` files.
- Add or update a test for every behavior change.
