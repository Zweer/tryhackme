---
name: scaffold-room
description: Scaffold a new TryHackMe room. Use when the user wants to add a new room — from a URL, a name, or rooms.json entry.
---

# Scaffold New Room

## Trigger

User says something like:
- "nuova room: pickle rick"
- "aggiungi https://tryhackme.com/room/picklerick"
- "scaffold room X"

## Steps

### 1. Gather room info

If a TryHackMe URL is provided, fetch the page to extract:
- Room title
- Difficulty
- Description / brief summary
- Tags (if visible)

If only a name is given, ask for difficulty and topic.

### 2. Update rooms.json

Add entry with status `in-progress`:

```json
{
  "name": "Pickle Rick",
  "slug": "picklerick",
  "difficulty": "easy",
  "topic": "Linux, Command Injection",
  "tags": ["linux", "web", "ctf"],
  "tools": [],
  "status": "in-progress",
  "url": "https://tryhackme.com/room/picklerick"
}
```

### 3. Create directory and template

Create `<difficulty>/<slug>/README.md` using the writeup template from `writeup-style.md`.

Pre-fill:
- Metadata table with known info
- Empty sections ready to be filled
- "What is [Topic]?" section with placeholder

### 4. Regenerate root README.md

Update the room index table from rooms.json.

### 5. Suggest commit

```
chore(<slug>): :wrench: scaffold room

Added room entry to rooms.json and created writeup template.
```
