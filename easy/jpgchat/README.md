# JPGChat

| | |
|---|---|
| **Room** | [JPGChat](https://tryhackme.com/room/jpgchat) |
| **Difficulty** | Easy |
| **Topic** | Python Command Injection |
| **Tools** | nmap, netcat |
| **Tags** | `linux`, `privesc`, `osint` |

> ⚠️ Requires a reverse shell — needs working netcat listener setup (VPN in WSL or native Linux).

## Description

A custom chat service written in Python with a command injection vulnerability in the report feature. Exploitation requires OSINT to find the source code, then command injection to get a foothold, followed by privilege escalation via Python path hijacking.

## Walkthrough

### 1. Recon

<!-- nmap scan, port 3000 discovery -->

### 2. OSINT

<!-- Finding the source code on GitHub -->

### 3. Analysis

<!-- os.system() command injection in report_form() -->

### 4. Exploitation

<!-- Reverse shell via command injection -->

### 5. Privilege Escalation

<!-- sudo python3 + PYTHONPATH hijacking -->

### 6. Flag

`THM{REDACTED}`

<!-- user.txt and root.txt -->

## Takeaways

- <!-- What you learned -->

## What is Command Injection?

Command injection occurs when user input is passed directly into a system command without sanitization. In Python, functions like `os.system()` execute shell commands — if user input is interpolated into the command string, an attacker can inject additional commands using separators like `;`, `&&`, or `|`.
