# Crack the Hash

| | |
|---|---|
| **Room** | [Crack the Hash](https://tryhackme.com/room/crackthehash) |
| **Difficulty** | Easy |
| **Topic** | Hash Cracking |
| **Tools** | hashcat, john, hash-identifier |
| **Tags** | `cryptography` |

## Description

A series of hashes to identify and crack. Level 1 uses common unsalted hashes, Level 2 introduces salted hashes that require local tools like hashcat.

## Walkthrough

### 1. Level 1 — Unsalted Hashes

Simple hashes (MD4, MD5, SHA-1, SHA-256, bcrypt) that can be cracked using online tools like [crackstation.net](https://crackstation.net) or [hashes.com](https://hashes.com/en/decrypt/hash). The hash length and format help identify the type:

- 32 hex chars → MD5 or MD4
- 40 hex chars → SHA-1
- 64 hex chars → SHA-256
- `$2y$` prefix → bcrypt

### 2. Level 2 — Salted Hashes

The final hash includes a salt (`tryhackme`), which online tools can't handle. Hashcat is needed:

```bash
echo "<hash>:<salt>" > hash.txt
hashcat -m 160 hash.txt /usr/share/wordlists/rockyou.txt
```

The key challenge is finding the right hashcat mode. For SHA-1 + salt there are multiple options:
- `-m 110` → `sha1($pass.$salt)`
- `-m 120` → `sha1($salt.$pass)`
- `-m 150` → HMAC-SHA1 (key = $pass)
- `-m 160` → HMAC-SHA1 (key = $salt) ← the correct one

When one mode gives `Exhausted`, try the next until `Cracked`.

### 3. Flags

All answers redacted. Found using rockyou wordlist.

## Takeaways

- Online tools handle most unsalted hashes instantly
- Salted hashes require local tools — the salt changes the output even for the same password
- Hash length is the quickest way to identify the algorithm
- When cracking salted hashes, the hash scheme matters — try different modes until one works
- bcrypt is intentionally slow, making it much harder to brute-force than MD5/SHA

## What is Hash Cracking?

Hashing is a one-way function that converts data into a fixed-length string. Unlike encryption, it cannot be reversed — but weak or common passwords can be cracked by hashing every word in a wordlist and comparing the results. Tools like hashcat (GPU-accelerated) and john the ripper automate this process across many hash algorithms. Salting adds random data to the input before hashing, preventing precomputed attacks (rainbow tables).
