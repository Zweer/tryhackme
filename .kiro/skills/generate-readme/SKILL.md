---
name: generate-readme
description: Regenerate the root README.md from rooms.json. Use after adding, removing, or updating room entries.
---

# Generate README

## Trigger

- After any change to rooms.json
- User asks to update the README
- After scaffold-room skill runs

## Steps

### 1. Read rooms.json

Parse all room entries.

### 2. Generate README.md

Use this structure:

```markdown
# TryHackMe Writeups

Personal writeups for [TryHackMe](https://tryhackme.com/) rooms — documenting the process, not the answers.

> Flags are redacted. The goal is to explain the *how* and *why*, not to give away solutions.

## Rooms

### Easy

| Status | Room | Topic | Link |
|--------|------|-------|------|
| ✅ | [Name](easy/slug/) | Topic | [tryhackme.com/room/slug](url) |

### Medium
...

### Hard
...

### Insane
...

## Structure

Each writeup follows the same template:

1. **Recon** — what's running, what's exposed
2. **Analysis** — source code review, traffic inspection
3. **Exploitation** — the actual attack path
4. **Flag** — redacted, with explanation of where/how
5. **Takeaways** — what I learned

## License

MIT
```

### 3. Status emoji mapping

- `done` → ✅
- `in-progress` → 🔄
- `todo` → ⬜

### 4. Filtering

Rooms with `"writeup": false` are excluded from the README.
They exist in rooms.json only for progress tracking.

### 4. Sorting

Within each difficulty section, sort by status (done first, then in-progress, then todo), then alphabetically.

### 5. Skip empty sections

Don't render a difficulty heading if there are no rooms for it.
