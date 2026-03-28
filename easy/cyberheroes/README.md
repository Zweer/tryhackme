# CyberHeroes

| | |
|---|---|
| **Room** | [CyberHeroes](https://tryhackme.com/room/cyberheroes) |
| **Difficulty** | Easy |
| **Topic** | Client-Side Authentication |
| **Tools** | Browser, DevTools |
| **Tags** | `web` |

## Description

A login page that validates credentials entirely on the client side. The goal is to find a way to log in and retrieve the flag.

## Walkthrough

### 1. Recon

The website has a login form at `login.php`. Attempting a login with random credentials shows an error, but no request is sent to the server — the validation happens entirely in the browser.

### 2. Analysis

Viewing the page source of `login.php` reveals a JavaScript block handling authentication:

```javascript
a = document.getElementById('uname')
b = document.getElementById('pass')

if (a.value == "<REDACTED>" && b.value == reverseString("<REDACTED>"))
```

- The username is compared in plaintext
- The password is compared against a reversed string — a trivial obfuscation

### 3. Exploitation

1. Read the username directly from the source
2. Reverse the password string manually (or in the browser console)
3. Log in with the recovered credentials

### 4. Flag

`THM{REDACTED}`

Displayed on the page after a successful login.

## Takeaways

- Never validate credentials client-side — anyone can read the source
- String reversal is not encryption, it's obfuscation that takes seconds to undo
- If Burp Suite shows no request on form submit, the logic is in the JS
- Always check page source on login forms during CTFs

## What is Client-Side Authentication?

Client-side authentication means the login logic runs in the user's browser rather than on the server. This is fundamentally insecure because anyone can inspect the page source or JavaScript to extract credentials or bypass checks entirely. Authentication should always be validated server-side.
