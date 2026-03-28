# VulnNet: Node

| | |
|---|---|
| **Room** | [VulnNet: Node](https://tryhackme.com/room/vulnnetnode) |
| **Difficulty** | Easy |
| **Topic** | Node.js Deserialization |
| **Tools** | nmap, Burp Suite, node-serialize |
| **Tags** | `web`, `linux`, `privesc` |

> ⚠️ Requires a reverse shell — needs working netcat listener setup (VPN in WSL or native Linux).

## Description

VulnNet Entertainment has moved its infrastructure and is confident no breach will happen again. The goal is to prove otherwise by exploiting a Node.js application and escalating privileges.

## Walkthrough

### 1. Recon

<!-- nmap scan, services, web enumeration -->

### 2. Analysis

<!-- Cookie inspection, deserialization vector -->

### 3. Exploitation

<!-- RCE via deserialized cookie, reverse shell -->

### 4. Privilege Escalation

<!-- Privesc path -->

### 5. Flag

`THM{REDACTED}`

<!-- How and where the flag was found -->

## Takeaways

- <!-- What you learned -->

## What is Insecure Deserialization?

Deserialization is the process of converting serialized data back into objects. When an application deserializes untrusted input without validation, an attacker can craft malicious serialized objects that execute arbitrary code upon deserialization. In Node.js, the `node-serialize` library is a known offender — it supports serializing functions, which can be exploited for RCE.
