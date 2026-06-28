# Personal / Local CLI Instructions (Level 4)

These do NOT live in the repo — they live on your machine and apply across the
repos you work in. Create the file at:

    ~/.copilot/copilot-instructions.md

Example contents:

```markdown
# Personal Preferences (Mickey)
- When you explain a change, give me a one-line summary first, then details.
- Prefer clear, readable code over clever one-liners.
- When you run shell commands, show me the command before running it.
- Default to small, focused commits.
```

## Pulling in instructions from outside the repo
Point the Copilot CLI at extra directories with a comma-separated list:

```bash
export COPILOT_CUSTOM_INSTRUCTIONS_DIRS=/path/to/team-standards,/path/to/shared-agents
```

Per the official docs, the CLI then looks for an `AGENTS.md` file and any
`.github/instructions/**/*.instructions.md` files in each of those directories.

## Precedence (highest → lowest)
Personal  >  Repository  >  Organization

All applicable instructions are SENT to the model — precedence only breaks ties
when rules directly conflict. So: don't write conflicting rules.
