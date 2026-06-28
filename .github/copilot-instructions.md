# Project Overview
This is a small TypeScript + Node.js service that exposes geometry and
math utilities through a REST API. The front-end lives in /web (React).

## Folder Structure
- `api/` — Node.js + TypeScript backend service
- `web/` — React front-end
- `scripts/` — one-off maintenance and seed scripts

## Tech Stack
- TypeScript 5.x (strict mode)
- Node.js 20
- Express for the API
- Vitest for testing

## Coding Standards
- Use single quotes for strings.
- Always end statements with semicolons.
- Use early returns for error and edge conditions.
- Prefer `const` over `let`; never use `var`.
- When writing functions, always add a JSDoc comment with @param,
  @returns, and at least one @example.
- Validate all function inputs and return null on invalid input.
- Use descriptive, meaningful variable names.
