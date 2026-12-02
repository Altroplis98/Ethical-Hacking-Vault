---
tags: [pentest, enumeration, smtp, email, recon]
tool: smtp-user-enum
phase: 3
---
# smtp-user-enum

Enumerate valid email addresses / usernames on an SMTP server using VRFY, EXPN, or RCPT TO commands.

[[04 - Enumeration/00 - README|Folder index]]

## Install / verify

```bash
which smtp-user-enum || sudo apt install smtp-user-enum -y
```

## Usage

```bash
# VRFY method (most common)
smtp-user-enum -M VRFY -U users.txt -t 10.10.10.10

# RCPT method
smtp-user-enum -M RCPT -U users.txt -t 10.10.10.10

# EXPN method
smtp-user-enum -M EXPN -U users.txt -t 10.10.10.10

# Custom port
smtp-user-enum -M VRFY -U users.txt -t 10.10.10.10 -p 587
```

## Methods explained

| Method | Command | Description |
| --- | --- | --- |
| VRFY | `VRFY user` | Ask server if user exists |
| EXPN | `EXPN user` | Expand mailing list (also reveals users) |
| RCPT | `RCPT TO: user` | Check if server accepts mail for user |

## Field notes — VRFY locked down, RCPT needs a domain (hMailServer)

Easy box, hMailServer on Windows (XAMPP stack). Lessons learned:

- **VRFY was disabled.** `VRFY <anything>` returned `502 VRFY disallowed` for valid
  users *and* obvious garbage. A bigger wordlist can't fix a dead method — if real vs.
  junk return the same code, you have no oracle. Always test by hand first:

  ```
  telnet <ip> 25
  HELO x
  VRFY administrator      # real-ish
  VRFY asdfasdfasdf       # garbage
  ```
  Same response to both = method is useless here, switch verbs.

- **RCPT only worked once a domain was supplied.** hMailServer resolves recipients as
  full mailboxes, so a bare `RCPT TO:<fiona>` doesn't resolve. Add the hosted domain:

  ```bash
  smtp-user-enum -M RCPT -U users.list -D inlanefreight.htb -t <ip>
  ```
  Valid users -> `250`, invalid -> rejected. The `-D` is the whole trick.

- **Why RCPT survives when VRFY is off:** RCPT ties into real mailbox resolution during
  the mail envelope, so admins rarely disable it. VRFY/EXPN are pure info-leak verbs and
  get turned off first.

- **Sourcing the domain (real engagements):** HTB handed us `inlanefreight.htb` via module
  context (the TLS cert CN was just `Test` — no help). In the wild, pull the accepted
  domain from: SMTP banner, cert SAN/CN, reverse DNS (PTR), or the MX record. The server
  only resolves mailboxes for domains it's configured to accept — wrong domain = silent fail.

## See also

- [[23 - swaks]] — Swiss Army Knife for SMTP testing
