# Dig Dug

| | |
|---|---|
| **Room** | [Dig Dug](https://tryhackme.com/room/digdug) |
| **Difficulty** | Easy |
| **Topic** | DNS |
| **Tools** | dig |
| **Tags** | `networking`, `dns` |

## Description

The target machine is a DNS server that responds to queries for a specific domain. The goal is to retrieve the flag by querying it with `dig`.

## Walkthrough

### 1. Recon

The room tells us the target machine is a DNS server and hints at querying `givemetheflag.com`.

### 2. Analysis

A basic `dig` query against the server reveals that it returns a `TXT` record even when asking for an `A` record — the flag is served directly in the answer section:

```bash
dig @10.112.144.225 givemetheflag.com
```

```
;; QUESTION SECTION:
;givemetheflag.com.		IN	A

;; ANSWER SECTION:
givemetheflag.com.	0	IN	TXT	"flag{...}"
```

Notable details:
- The server responds with `flags: qr aa` — it's authoritative for this domain
- TTL is `0`, meaning the record is not meant to be cached
- The response type (`TXT`) doesn't match the query type (`A`), which is unusual behavior

### 3. Flag

`THM{REDACTED}`

Found as a `TXT` record in the DNS answer section for `givemetheflag.com`.

## Takeaways

- `dig @server domain` is the basic syntax to query a specific DNS server
- DNS servers can return record types different from what was requested
- `TXT` records are commonly used in CTFs to hide flags, but in the real world they serve purposes like SPF, DKIM, and domain verification
- The `aa` (Authoritative Answer) flag means the server considers itself the authority for that domain

## What is DNS?

DNS (Domain Name System) translates human-readable domain names into IP addresses. Tools like `dig` allow querying DNS servers directly to inspect records (A, AAAA, TXT, MX, etc.) and troubleshoot resolution issues. It's one of the fundamental protocols of the internet — almost every connection starts with a DNS lookup.
