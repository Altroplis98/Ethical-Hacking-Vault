---
tags: [moc, attack-map, web, appsec, owasp]
type: map-of-content
---

# Web Application Attack Map

Map of Content for **web application** targets — anything speaking HTTP(S), from a bare IIS/Apache/Nginx page to a full CMS or custom app. Organized by testing phase and OWASP-style bug class. For host/AD follow-on after you land a shell, hand off to [[Windows Attack Map]] or [[Linux Attack Map]].

[[00 - Vault Index|Home]] · [[00 - USE ME|How to use this vault]] · [[12 - HTB Workflows/10 - Web-Heavy Box Pattern|Web-Heavy Box Pattern]]

> [!tip] How to use this MOC
> Fingerprint first, map the app, then pick bug classes by what the app actually does (forms → injection, uploads → webshell, URL fetchers → SSRF). Don't spray every payload blindly — let the tech stack steer you. Ctrl+F for a specific technique.

---

## Phase 1 — Fingerprint the stack

Know what you're attacking before you attack it.

- [[03 - Scanning/16 - WhatWeb]] — server, framework, CMS, JS libs in one shot
- [[03 - Scanning/19 - Nuclei Tech Detection]] — templated tech/CVE fingerprinting
- [[03 - Scanning/18 - httpx]] — probe live web ports, titles, status, TLS at scale
- [[03 - Scanning/17 - wafw00f]] — is there a WAF? shapes every later payload
- [[09 - Service Cheatsheets/06 - HTTP HTTPS]] — headers, methods, TLS quirks, verb tampering
- [[05 - Vulnerability Analysis/06 - testssl.sh]] / [[05 - Vulnerability Analysis/07 - sslscan]] / [[05 - Vulnerability Analysis/08 - sslyze]] — TLS/cert findings

## Phase 2 — Map & discover content

Find the hidden surface — endpoints, params, virtual hosts, backups.

- [[04 - Enumeration/24 - Gobuster]] — dir/file + vhost + DNS brute force
- [[04 - Enumeration/25 - ffuf]] — fast fuzzing, param + vhost discovery
- [[04 - Enumeration/26 - Feroxbuster]] — recursive content discovery
- [[04 - Enumeration/27 - dirsearch]] — curated web wordlist brute force
- [[02 - Reconnaissance and OSINT/21 - gau and katana]] — pull historical + crawled URLs/params
- [[02 - Reconnaissance and OSINT/20 - Wayback Machine]] — old endpoints, dead params still live
- [[02 - Reconnaissance and OSINT/14 - Google Dorking]] — indexed sensitive paths
- [[02 - Reconnaissance and OSINT/22 - Gitleaks and TruffleHog]] — secrets in exposed repos/JS

## Phase 3 — Automated scan pass

Cheap coverage before manual work — but never a substitute for it.

- [[05 - Vulnerability Analysis/09 - Burp Suite Scanner]] — proxy + active scan (primary web tool)
- [[05 - Vulnerability Analysis/10 - OWASP ZAP]] — free proxy/scanner alternative
- [[05 - Vulnerability Analysis/04 - Nuclei Vuln Scanning]] — known-CVE + misconfig templates
- [[04 - Enumeration/31 - Nikto]] — dated but catches obvious server issues

## Phase 4 — Injection (server-side)

If input reaches a query, shell, or parser, it's injectable.

- [[06 - Gaining Access/29 - SQLMap]] — automated SQL injection + DB takeover
- [[06 - Gaining Access/32 - Manual SQLi Payloads]] — UNION/blind/boolean/time by DB engine
- [[06 - Gaining Access/31 - Commix]] — automated OS command injection
- [[06 - Gaining Access/38 - LFI to RCE Patterns]] — log poisoning, php filters/wrappers, /proc
- [[06 - Gaining Access/35 - XXE Payloads]] — XML entity → file read / SSRF
- [[06 - Gaining Access/36 - Deserialization (ysoserial)]] — Java/.NET gadget chains → RCE

## Phase 5 — Client-side & request forgery

- [[06 - Gaining Access/33 - XSS Payloads]] — reflected/stored/DOM payload bank
- [[06 - Gaining Access/30 - XSStrike]] — automated XSS fuzzing + WAF bypass
- [[06 - Gaining Access/34 - SSRF Cheats]] — internal port scan, cloud metadata (169.254.169.254)

## Phase 6 — File handling → shell

- [[06 - Gaining Access/37 - File Upload Bypass]] — extension/MIME/magic-byte tricks into webroot
- [[11 - Shells Transfer Hashes/11 - Weevely Stealth PHP]] — stealth PHP webshell
- [[11 - Shells Transfer Hashes/09 - JSP Web Shells (Tomcat)]] — JSP payloads
- [[11 - Shells Transfer Hashes/10 - ASPX Web Shells]] — IIS/.NET payloads
- [[11 - Shells Transfer Hashes/12 - Python HTTP Server Transfer]] — stage tools onto target

## Phase 7 — CMS & app-server specific

- [[04 - Enumeration/28 - WPScan]] — WordPress core/plugin/theme + user enum
- [[04 - Enumeration/29 - JoomScan]] — Joomla
- [[04 - Enumeration/30 - Droopescan]] — Drupal / Silverstripe
- [[06 - Gaining Access/39 - Tomcat Manager Exploit Chain]] — manager creds → WAR deploy → RCE

## Phase 8 — Auth, brute force & known exploits

- [[06 - Gaining Access/05 - Password Spraying Strategy]] — login forms, lockout-safe
- [[06 - Gaining Access/01 - THC Hydra]] — HTTP form / basic-auth brute force
- [[06 - Gaining Access/10 - Searchsploit to Working Exploit]] — turn a component CVE into a working exploit
- [[05 - Vulnerability Analysis/01 - searchsploit]] — find the exploit for the fingerprinted version

## Phase 9 — Backend data stores (post-injection / exposed)

- [[09 - Service Cheatsheets/13 - MSSQL (1433)]] · [[09 - Service Cheatsheets/13 - MSSQL (1433)]] — xp_cmdshell to OS
- [[09 - Service Cheatsheets/18 - PostgreSQL (5432)]] · [[09 - Service Cheatsheets/18 - PostgreSQL (5432)]] — COPY TO/FROM PROGRAM
- [[09 - Service Cheatsheets/21 - Redis (6379)]] — unauth → webshell / SSH key write
- [[09 - Service Cheatsheets/23 - MongoDB (27017)]] · [[09 - Service Cheatsheets/23 - MongoDB (27017)]] — unauth NoSQL

## Phase 10 — Shell landed → pivot to host

Once you have code execution, switch context to the OS map:

- [[11 - Shells Transfer Hashes/04 - PTY Upgrade Ritual]] — stabilize the shell first
- [[Linux Attack Map]] — Linux target → priv-esc chain
- [[Windows Attack Map]] — Windows/IIS target → priv-esc chain
- [[12 - HTB Workflows/10 - Web-Heavy Box Pattern]] — full web box walkthrough

## Phase 11 — Reporting

- [[08 - Tracks and Reporting/08 - Finding Template]] — per-finding skeleton
- [[08 - Tracks and Reporting/09 - CVSS 3.1 and 4.0 Scoring]] — score each web finding
- [[08 - Tracks and Reporting/10 - Attack Narrative]] — chain the bugs into a story
- [[08 - Tracks and Reporting/06 - Report Structure]] — assemble the report

## Cross-cutting references

- [[12 - HTB Workflows/01 - When You See X Do Y]] — service/response → next move
- [[12 - HTB Workflows/13 - Rabbit Hole Detector]] — when a web path is a time sink
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) — payload archive per bug class
- [HackTricks — Pentesting Web](https://book.hacktricks.xyz) — technique deep-dives

> [!tip] Bug-class picker
> Forms/params → **SQLi / command injection**. Anything rendering user text → **XSS**. URL/fetch fields, PDF/SSRF-able features → **SSRF**. Upload features → **File Upload → webshell**. `?file=`/`?page=` params → **LFI**. XML/SOAP endpoints → **XXE**. Serialized cookies/`ViewState`/`rO0` blobs → **deserialization**.

> [!warning] Gaps to fill (not yet in vault)
> No dedicated notes yet for: **IDOR / broken access control**, **CSRF**, **JWT/token attacks**, **API & GraphQL testing**, **SSTI (template injection)**, or **Log4Shell**. Worth adding as you hit them.
