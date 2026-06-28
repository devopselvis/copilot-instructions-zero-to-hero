---
applyTo: "**/*.ts,**/*.tsx"
---

# TypeScript-Specific Instructions
- Prefer `interface` over `type` for object shapes.
- Never use the `any` type; use `unknown` and narrow it.
- All exported functions must have an explicit return type.
- Use `async/await` instead of raw Promise chains.
- Export an `interface` for any object shape a function returns.
