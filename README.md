# Copilot Instructions — Zero to Hero (companion repo)

Companion repo for the video **"Copilot Instructions: ZERO to HERO in 4 Levels (GitHub Copilot CLI)."**

A tiny TypeScript monorepo (an `api/` service + a `web/` React arm) used to demo
GitHub Copilot **custom instructions** in the Copilot CLI. Each level stacks on
the previous one.

## Prerequisites
- GitHub Copilot CLI: `npm install -g @github/copilot` (Node 22+) or `brew install --cask copilot-cli`
- Launch it in this folder with `copilot`, and `/login` on first run.

## Follow along — climb the levels
```bash
git checkout level-0-start   # clean app, no instructions (start here)
git checkout level-1         # + .github/copilot-instructions.md      (repo-wide)
git checkout level-2         # + .github/instructions/*.instructions.md (path-specific, applyTo)
git checkout level-3         # + AGENTS.md (root) and web/AGENTS.md   (cross-tool, nearest-wins)
git checkout level-4         # + personal-instructions example & notes
git checkout main            # everything together (this branch)
```

## The 4 levels
| Level | File | What it does |
|------:|------|--------------|
| 1 | `.github/copilot-instructions.md` | Repo-wide foundation, shared with the team |
| 2 | `.github/instructions/typescript.instructions.md` | Path-specific rules via an `applyTo` glob |
| 3 | `AGENTS.md` (+ `web/AGENTS.md`) | Cross-tool standard; nearest file wins in a monorepo |
| 4 | `~/.copilot/copilot-instructions.md` | Personal, machine-wide (see `docs/`) |

## Try it
1. `git checkout level-0-start`
2. Run `copilot`, ask: *"Create a TypeScript function in api/src/geometry.ts that calculates the area of a circle."*  → generic output.
3. `git checkout level-1`, ask the **same** thing → JSDoc, validation, early returns.
4. Keep climbing and watch the rules stack.

> Note: Copilot is non-deterministic — exact output varies. These instructions are
> strong guidance, not a guarantee.
