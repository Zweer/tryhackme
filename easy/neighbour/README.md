# Neighbour

| | |
|---|---|
| **Room** | [Neighbour](https://tryhackme.com/room/neighbour) |
| **Difficulty** | Easy |
| **Topic** | IDOR (Insecure Direct Object Reference) |
| **Tools** | Browser, DevTools (View Source) |
| **Tags** | `web` |

## Description

A new cloud service lets users log in from anywhere. Your task: access your neighbour's page.

## Walkthrough

### 1. Recon

The target machine exposes two services:

```
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1
80/tcp open  http    Apache httpd 2.4.53
```

The web app on port 80 shows a simple login form.

### 2. Source Code Analysis

Below the login form there's a hint: *"use the guest account! (CTRL+U)"*.

Viewing the page source (`Ctrl+U`) reveals an HTML comment left by the developers:

```html
<!-- use guest:guest credentials until registration is fixed. "admin" user account is off limits!!!!! -->
```

Credentials leaked in comments — classic mistake.

### 3. Authentication

Log in with the guest credentials found in the source code. After login, the app redirects to:

```
/profile.php?user=guest
```

The page says something along the lines of "don't go peeking at your neighbour's profile".

### 4. IDOR Exploitation

The `user` parameter in the URL directly controls which profile is loaded — no server-side authorization check.

Change the URL parameter:

```
/profile.php?user=admin
```

The app loads the admin profile without any access control validation, revealing the flag.

### 5. Flag

```
flag{REDACTED}
```

## Takeaways

- **Never leave credentials in HTML comments** — view-source is the first thing anyone checks
- **IDOR** happens when the server trusts user-supplied input (like a query parameter) to determine access, without verifying authorization
- **Authentication ≠ Authorization** — being logged in (authenticated) doesn't mean you should access everything (authorized). The server must check *who* is requesting *what*

## What is IDOR?

Insecure Direct Object Reference is a broken access control vulnerability where the application uses user-supplied input (URL parameters, form fields, API request bodies) to directly reference internal objects (database records, files, user profiles) without verifying that the requesting user is authorized to access them.

In this case: `?user=guest` → `?user=admin` was enough to bypass all access controls.
