# Commit Conventions

**IMPORTANT**: The agent NEVER commits, pushes, or creates tags. The developer handles all git operations manually.

## Format

```
type(scope): :emoji_code: short description

Detailed explanation of what changed and why.
```

## Types & When to Use

| Type | Emoji | When |
|------|-------|------|
| `feat` | `:sparkles:` | New writeup completed |
| `docs` | `:memo:` | Update existing writeup, README changes |
| `chore` | `:wrench:` | Scaffolding, rooms.json updates, config |
| `fix` | `:bug:` | Corrections to writeups |
| `refactor` | `:recycle:` | Restructuring without new content |

## Scope

Use the room slug as scope for room-specific changes:
- `feat(neighbour): :sparkles: add writeup`
- `docs(neighbour): :memo: fix typo in exploitation section`

Use `readme` or omit scope for cross-cutting changes:
- `docs(readme): :memo: update room index`
- `chore: :wrench: add pickle-rick scaffolding`

## Gitmoji

**Always use text codes** (`:sparkles:`), **never actual emoji** (✨).

## Body

Always include a body explaining what changed and why.
