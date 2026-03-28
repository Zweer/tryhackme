# Writeup Style Guide

## Structure

Every writeup README.md follows this exact structure:

### 1. Title
Room name as H1.

### 2. Metadata Table

```markdown
| | |
|---|---|
| **Room** | [Name](https://tryhackme.com/room/slug) |
| **Difficulty** | Easy / Medium / Hard / Insane |
| **Topic** | Main vulnerability or concept |
| **Tools** | Tool1, Tool2, Tool3 |
| **Tags** | `web`, `linux`, `privesc` |
```

### 3. Description
1-2 sentences describing the room's scenario.

### 4. Walkthrough
Numbered sections. Typical flow:

1. **Recon** — nmap, gobuster, enumeration results
2. **Analysis** — Source code review, traffic inspection, config analysis
3. **Exploitation** — The actual attack path, step by step
4. **Flag** — `flag{REDACTED}` with explanation of where/how it was found

Adapt section names to the room. Not every room needs all sections.

### 5. Takeaways
Bullet points of lessons learned. Focus on:
- What went wrong in the target (the vulnerability)
- How to defend against it
- What you learned personally

### 6. What is [Topic]?
Brief explanation of the core concept. 3-5 sentences max.
Written for "future you" who might not remember the details.

## Formatting Rules

- Use fenced code blocks with language hints for commands and output
- Use `inline code` for file paths, URLs, parameters, commands
- Keep paragraphs short — this is a reference, not a novel
- Use blockquotes for important warnings or notes
- Redact ALL flags, passwords, and sensitive data from real challenges
