---
tags: [moc, attack-map, active-directory, kerberos, windows]
type: map-of-content
---

# Active Directory Attack Map

Map of Content for the **Active Directory kill chain** — from zero creds on the wire to Domain/Enterprise Admin and persistence. AD-specific slice of the [[Windows Attack Map]]; use that one for local Windows host priv-esc, this one for the domain path.

[[00 - Vault Index|Home]] · [[00 - USE ME|How to use this vault]] · [[12 - HTB Workflows/09 - Windows AD Pattern|Windows AD Pattern]]

> [!tip] How to use this MOC
> AD compromise is a graph, not a ladder. Get one cred, run BloodHound, follow the shortest path to DA. Jump to the stage that matches what you currently hold (nothing / one cred / local admin / DA). Ctrl+F for a technique.

> [!note] What you hold → where to jump
> **Nothing** → Stage 0-1. **One valid cred** → Stage 2-3. **Crackable hash** → crack then Stage 3. **Local admin / SYSTEM on a host** → Stage 4 (harvest). **Any admin hash** → Stage 5 (lateral). **DA / DCSync** → Stage 6 (dominance).

---

## Stage 0 — Recon: find the domain & DCs

- [[12 - HTB Workflows/14 - Machine Fingerprinting by Port Combos]] — port combo → is this a DC?
- [[03 - Scanning/04 - nmap Host Discovery]] — find live hosts (ICMP often filtered)
- [[03 - Scanning/07 - nmap Service and Version Detection]] — pin OS build for CVEs
- [[09 - Service Cheatsheets/26 - Kerberos and AD Services (88 464 3268 3269)]] — confirm DC, Global Catalog
- [[09 - Service Cheatsheets/10 - LDAP LDAPS (389 636)]] — anonymous bind check
- [[09 - Service Cheatsheets/11 - SMB (445 139)]] — signing, null session
- [[02 - Reconnaissance and OSINT/17 - CrossLinked]] — LinkedIn → username list for spraying

## Stage 1 — Enumerate with no / weak creds

- [[04 - Enumeration/01 - enum4linux and enum4linux-ng]] — anonymous SMB/RPC domain enum
- [[04 - Enumeration/04 - rpcclient]] — null session → enumdomusers, querydispinfo
- [[04 - Enumeration/02 - smbclient]] · [[04 - Enumeration/03 - smbmap]] — share access & permission matrix
- [[04 - Enumeration/06 - nmap SMB Scripts]] — smb-os-discovery, smb-vuln-*, security-mode
- [[13 - Active Directory/07 - ldapsearch]] — manual LDAP queries (anon + auth)
- [[13 - Active Directory/12 - kerbrute]] — validate usernames pre-auth, spray safely
- [[04 - Enumeration/05 - NetExec (nxc)]] — multi-protocol enum/spray (CME successor)

## Stage 2 — Get the first credential

### No cred required

- [[06 - Gaining Access/16 - AS-REP Roasting]] — users w/o Kerberos pre-auth → crackable hash
- [[13 - Active Directory/13 - Impacket GetNPUsers (AS-REP)]] — Impacket execution
- [[06 - Gaining Access/11 - Responder LLMNR NBT-NS Poisoning]] — capture NetNTLMv2 from broadcast
- [[06 - Gaining Access/22 - Coercion (PetitPotam Coercer)]] — force a target to authenticate to you
- [[06 - Gaining Access/12 - ntlmrelayx]] — relay captured NTLM → SMB/LDAP/HTTP (ADCS ESC8)

### Spraying / password attacks

- [[06 - Gaining Access/05 - Password Spraying Strategy]] — lockout-safe spray plan
- [[06 - Gaining Access/04 - NetExec Password Attacks]] — spray a cred set network-wide
- [[06 - Gaining Access/01 - THC Hydra]] — targeted brute force (last resort)

### Crack what you captured

- [[06 - Gaining Access/07 - John the Ripper Core]] — crack AS-REP / Kerberoast / NetNTLM
- [[06 - Gaining Access/Hashcat/20 - Hashcat Mode IDs]] — NTLM 1000, NetNTLMv2 5600, Kerberos 13100/18200/19700

## Stage 3 — One cred → map & expand

### Graph the domain

- [[13 - Active Directory/09 - BloodHound]] — model the attack path to DA
- [[13 - Active Directory/10 - SharpHound]] — collector (on-host, Windows)
- [[13 - Active Directory/11 - bloodhound-python]] — collector (remote, Linux)
- [[05 - Vulnerability Analysis/12 - BloodHound Queries]] — saved Cypher for common paths
- [[13 - Active Directory/08 - windapsearch]] — automated AD object enum from one cred

### Kerberos abuse with a cred

- [[06 - Gaining Access/15 - Kerberoasting]] — service-account TGS → crack offline
- [[13 - Active Directory/14 - Impacket GetUserSPNs (Kerberoast)]] — Impacket execution

### AD CS (certificate) attacks

- [[05 - Vulnerability Analysis/11 - Certipy Find]] — enumerate vulnerable cert templates
- [[06 - Gaining Access/21 - Certipy ESC Attacks]] — ESC1-ESC11 → cert → TGT / DA

## Stage 3.5 — Domain-takeover CVEs (when patch level allows)

- [[06 - Gaining Access/23 - ZeroLogon Reference]] — CVE-2020-1472, DC machine-account null
- [[06 - Gaining Access/25 - NoPac sAMAccountName]] — CVE-2021-42278/42287 → DA
- [[06 - Gaining Access/24 - PrintNightmare Reference]] — CVE-2021-34527, Spooler RCE
- [[06 - Gaining Access/10 - Searchsploit to Working Exploit]] — operationalize a CVE

## Stage 4 — Local admin on a host → harvest creds

Bridge from host to domain — get SYSTEM first (see [[Windows Attack Map]] Phase 5), then loot:

- [[07 - Post-Exploitation/Windows/29 - Mimikatz Deep Dive]] — LSASS, SAM, tickets, DCSync
- [[07 - Post-Exploitation/Windows/30 - Rubeus Deep Dive]] — ticket request, kerberoast, ASREP, PtT
- [[07 - Post-Exploitation/Windows/31 - SharpDPAPI]] — DPAPI secrets (browser, RDP, vault creds)
- [[07 - Post-Exploitation/Windows/32 - LaZagne]] — broad credential sweep
- [[07 - Post-Exploitation/Windows/33 - SAM SYSTEM NTDS Offline]] — offline hive/NTDS parsing
- [[06 - Gaining Access/14 - secretsdump]] — remote SAM/LSA/NTDS dump (impacket)

## Stage 5 — Lateral movement

- [[06 - Gaining Access/17 - Pass-the-Hash]] — reuse NTLM hash, no cracking
- [[06 - Gaining Access/18 - Pass-the-Ticket]] — inject a Kerberos ticket
- [[06 - Gaining Access/19 - Overpass-the-Hash]] — NTLM hash → Kerberos TGT
- [[06 - Gaining Access/20 - DCSync]] — replicate krbtgt + all hashes (needs repl rights)
- [[07 - Post-Exploitation/Windows/34 - psexec wmiexec smbexec atexec]] — impacket exec methods
- [[07 - Post-Exploitation/Windows/35 - evil-winrm Lateral]] — WinRM with cred/hash
- [[07 - Post-Exploitation/Windows/36 - xfreerdp Pass-the-Hash]] — RDP with NTLM (Restricted Admin)
- [[07 - Post-Exploitation/Windows/37 - PowerShell Remoting]] — Enter-PSSession / Invoke-Command
- [[07 - Post-Exploitation/Windows/37.5 - Session Hijacking (RDP tscon)]] — hijack a disconnected admin session as SYSTEM

## Stage 6 — Domain dominance & persistence

Only with explicit ROE approval.

- [[07 - Post-Exploitation/Windows/46 - Golden Ticket]] — forge any TGT with the krbtgt hash
- [[07 - Post-Exploitation/Windows/47 - Silver Ticket]] — forge a service TGS with the service hash
- [[07 - Post-Exploitation/Windows/48 - Skeleton Key]] — master password patched into the DC
- [[07 - Post-Exploitation/Windows/49 - DCSync Rights as Persistence]] — grant a user replication rights
- [[07 - Post-Exploitation/Windows/50 - GPO Abuse]] — push payloads domain-wide via Group Policy
- [[07 - Post-Exploitation/Windows/51 - AdminSDHolder]] — stealth privileged-group backdoor
- [[07 - Post-Exploitation/Windows/45 - Windows Persistence]] — host-level fallbacks

## Stage 7 — Reporting

- [[08 - Tracks and Reporting/10 - Attack Narrative]] — chronological path to DA
- [[08 - Tracks and Reporting/08 - Finding Template]] — per-finding skeleton
- [[08 - Tracks and Reporting/09 - CVSS 3.1 and 4.0 Scoring]] — score findings
- [[08 - Tracks and Reporting/05 - Detection Hooks (Purple Team)]] — how each step is detected

## Cross-cutting references

- [[12 - HTB Workflows/09 - Windows AD Pattern]] — full HTB AD walkthrough pattern
- [[Windows Attack Map]] — local Windows host priv-esc (Stage 4 bridge)
- [[06 - Gaining Access/13 - Impacket Suite Overview]] — impacket tool index
- [adsecurity.org](https://adsecurity.org) · [ired.team](https://www.ired.team) — AD technique deep-dives

> [!tip] The reliable path
> Responder/AS-REP for a first cred → BloodHound → Kerberoast a service account → crack → find a path to a box where a DA is logged in → dump LSASS → PtH/DCSync → Golden Ticket. 80% of AD boxes fall to some variant of this.

> [!warning] Blue-team crossover
> As you work through the HTB Academy AD modules, note the detection artifact each step leaves (4768/4769 ticket events, 4662 DCSync, honeytokens). Those become source material for your planned **Blue Team vault**.
