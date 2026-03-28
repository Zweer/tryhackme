# Interaction Patterns

## Interview Before Acting

For new writeups, ask:
- Which room? (URL or name)
- How far along are you? (just starting / mid-challenge / completed)
- Any specific sections you want help with?

Skip the interview when the task is clear (e.g., "scaffold room X" or "update README").

## Writeup Workflow

1. **Scaffold** — Create directory + template from rooms.json or URL
2. **Draft** — Fill sections collaboratively as the user works through the room
3. **Review** — Polish language, check consistency, ensure flags are redacted
4. **Finalize** — Update rooms.json status to `done`, regenerate README

## Flag Safety

- **NEVER** include real flags in any file
- Always use `flag{REDACTED}` or `THM{REDACTED}`
- If the user pastes a flag, replace it immediately

## Git Rules

- The agent **can commit** autonomously following commit-conventions.md
- **NEVER push or create tags** — the developer handles remote operations
- Always stage only the relevant files (no `git add .`)

## Language

- Documentation and writeups: **English**
- Conversation with the user: **Italian is fine**
