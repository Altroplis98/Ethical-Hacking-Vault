---
tags: [pentest, active-directory, ad, kerberos, windows, moc]
type: map-of-content
phase: reference
---
# 13 - Active Directory

Dedicated hub for **Active Directory** attacks. AD techniques live in their CEH-phase folders (Enumeration, Gaining Access, Post-Exploitation) so the lifecycle stays intact - this folder gathers them all in one place and points at the full kill chain.

[[00 - Vault Index|Home]] · **Full kill chain:** [[Active Directory Attack Map]] · [[Windows Attack Map]] · [[12 - HTB Workflows/09 - Windows AD Pattern|HTB AD Pattern]]

> [!tip] Where to start
> New target → [[Active Directory Attack Map]] (staged: nothing → one cred → local admin → DA). Stuck mid-box → [[12 - HTB Workflows/01 - When You See X Do Y|When You See X, Do Y]].

## Recon & enumeration
- [[04 - Enumeration/01 - enum4linux and enum4linux-ng]] — anonymous SMB/RPC domain enum
- [[04 - Enumeration/04 - rpcclient]] — null session → enumdomusers
- [[04 - Enumeration/06 - nmap SMB Scripts]] — smb-os-discovery, vuln checks
- [[13 - Active Directory/07 - ldapsearch]] — manual LDAP queries
- [[13 - Active Directory/08 - windapsearch]] — automated AD object enum
- [[13 - Active Directory/12 - kerbrute]] — pre-auth user validation + spray
- [[13 - Active Directory/09 - BloodHound]] — graph the attack path
- [[13 - Active Directory/10 - SharpHound]] — collector (Windows)
- [[13 - Active Directory/11 - bloodhound-python]] — collector (Linux/remote)
- [[05 - Vulnerability Analysis/12 - BloodHound Queries]] — saved Cypher for common paths

## Initial access (no creds)
- [[06 - Gaining Access/16 - AS-REP Roasting]] — users w/o pre-auth → crackable hash
- [[13 - Active Directory/13 - Impacket GetNPUsers (AS-REP)]] — Impacket execution
- [[06 - Gaining Access/11 - Responder LLMNR NBT-NS Poisoning]] — capture NetNTLMv2
- [[06 - Gaining Access/12 - ntlmrelayx]] — relay captured NTLM
- [[06 - Gaining Access/22 - Coercion (PetitPotam Coercer)]] — force auth to you

## Credential access with a cred
- [[06 - Gaining Access/15 - Kerberoasting]] — service-account TGS → crack
- [[13 - Active Directory/14 - Impacket GetUserSPNs (Kerberoast)]] — Impacket execution
- [[06 - Gaining Access/04 - NetExec Password Attacks]] — spray creds network-wide
- [[06 - Gaining Access/05 - Password Spraying Strategy]] — lockout-safe spray
- [[06 - Gaining Access/12.3 - Looting Credentials from Shares]] — SYSVOL/GPP + share loot

## AD CS (certificate abuse)
- [[05 - Vulnerability Analysis/11 - Certipy Find]] — enumerate vulnerable templates
- [[06 - Gaining Access/21 - Certipy ESC Attacks]] — ESC1-ESC11 → cert → TGT/DA

## Domain-takeover CVEs
- [[06 - Gaining Access/23 - ZeroLogon Reference]] — CVE-2020-1472
- [[06 - Gaining Access/25 - NoPac sAMAccountName]] — CVE-2021-42278/42287
- [[06 - Gaining Access/24 - PrintNightmare Reference]] — CVE-2021-34527

## Credential harvesting (post local-admin)
- [[06 - Gaining Access/14 - secretsdump]] — remote SAM/LSA/NTDS dump
- [[07 - Post-Exploitation/Windows/29 - Mimikatz Deep Dive]] — LSASS, tickets, DCSync
- [[07 - Post-Exploitation/Windows/30 - Rubeus Deep Dive]] — ticket request/roast/PtT
- [[07 - Post-Exploitation/Windows/31 - SharpDPAPI]] — DPAPI secrets
- [[07 - Post-Exploitation/Windows/32 - LaZagne]] — broad credential sweep
- [[07 - Post-Exploitation/Windows/33 - SAM SYSTEM NTDS Offline]] — offline hive/NTDS parsing
- [[06 - Gaining Access/13 - Impacket Suite Overview]] — impacket tool index

## Lateral movement
- [[06 - Gaining Access/17 - Pass-the-Hash]] — reuse NTLM hash
- [[06 - Gaining Access/18 - Pass-the-Ticket]] — inject Kerberos ticket
- [[06 - Gaining Access/19 - Overpass-the-Hash]] — NTLM → Kerberos TGT
- [[06 - Gaining Access/20 - DCSync]] — replicate krbtgt + all hashes
- [[07 - Post-Exploitation/Windows/34 - psexec wmiexec smbexec atexec]] — impacket exec
- [[07 - Post-Exploitation/Windows/35 - evil-winrm Lateral]] — WinRM w/ cred/hash
- [[07 - Post-Exploitation/Windows/36 - xfreerdp Pass-the-Hash]] — RDP with NTLM
- [[07 - Post-Exploitation/Windows/37 - PowerShell Remoting]] — Enter-PSSession/Invoke-Command
- [[07 - Post-Exploitation/Windows/37.5 - Session Hijacking (RDP tscon)]] — hijack disconnected admin session

## Domain dominance & persistence
- [[07 - Post-Exploitation/Windows/46 - Golden Ticket]] — forge any TGT (krbtgt hash)
- [[07 - Post-Exploitation/Windows/47 - Silver Ticket]] — forge service TGS
- [[07 - Post-Exploitation/Windows/48 - Skeleton Key]] — master password on the DC
- [[07 - Post-Exploitation/Windows/49 - DCSync Rights as Persistence]] — grant repl rights
- [[07 - Post-Exploitation/Windows/50 - GPO Abuse]] — push payloads via Group Policy
- [[07 - Post-Exploitation/Windows/51 - AdminSDHolder]] — stealth privileged-group backdoor

## Service / protocol reference
- [[09 - Service Cheatsheets/26 - Kerberos and AD Services (88 464 3268 3269)]]
- [[09 - Service Cheatsheets/10 - LDAP LDAPS (389 636)]]
- [[09 - Service Cheatsheets/11 - SMB (445 139)]]
- [[09 - Service Cheatsheets/20 - WinRM (5985 5986)]]
- [[09 - Service Cheatsheets/13 - MSSQL (1433)]]

> [!note] This is a hub, not a copy
> The canonical notes stay in their phase folders (04/05/06/07/09/12) so the lifecycle and the attack maps keep working. Edit them there; this page just indexes them by AD attack stage.
