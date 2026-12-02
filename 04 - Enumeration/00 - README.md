---
tags: [pentest, enumeration, moc, recon]
phase: 3
---
# 04 - Enumeration

Active interrogation of identified services - users, shares, banners, versions. **Tool references** live here; **service playbooks** (port-by-port) live in [[09 - Service Cheatsheets/00 - README|09 - Service Cheatsheets]]; **AD tooling** moved to [[13 - Active Directory/00 - README|13 - Active Directory]].

[[00 - Vault Index|Home]] · Prev: [[03 - Scanning/00 - README|Scanning]] · Next: [[05 - Vulnerability Analysis/00 - README|Vuln Analysis]]

## Files in this folder

### SMB / NetBIOS
- [[01 - enum4linux and enum4linux-ng]]
- [[02 - smbclient]]
- [[03 - smbmap]]
- [[04 - rpcclient]]
- [[05 - NetExec (nxc)]]
- [[06 - nmap SMB Scripts]]

### SNMP
- [[15 - onesixtyone]]
- [[16 - snmpwalk]]
- [[17 - snmp-check]]

### DNS
- [[18 - dnsenum]]
- [[19 - dnsrecon]]
- [[20 - fierce]]
- [[21 - dnsmap]]

### Mail
- [[22 - smtp-user-enum]]
- [[23 - swaks]]

### Web (directory + content discovery)
- [[24 - Gobuster]]
- [[25 - ffuf]]
- [[26 - Feroxbuster]]
- [[27 - dirsearch]]
- [[28 - WPScan]]
- [[29 - JoomScan]]
- [[30 - Droopescan]]
- [[31 - Nikto]]

### Moved / consolidated
- **LDAP, Kerberos & AD tools** → [[13 - Active Directory/00 - README|13 - Active Directory]] (ldapsearch, windapsearch, BloodHound, SharpHound, bloodhound-python, kerbrute, GetNPUsers, GetUserSPNs)
- **Database & file-service enumeration** → folded into the service hubs in [[09 - Service Cheatsheets/00 - README|09 - Service Cheatsheets]] (MSSQL, PostgreSQL, MongoDB, NFS)

## Triage checklist - what to enumerate based on what's open

| Port | Open → look at |
| --- | --- |
| 21 | [[09 - Service Cheatsheets/01 - FTP (21)\|FTP]] - anon login, vsftpd backdoor |
| 22 | [[09 - Service Cheatsheets/02 - SSH (22)\|SSH]] - banner, user enum (legacy), keys |
| 25 | [[22 - smtp-user-enum]], VRFY/EXPN |
| 53 | [[18 - dnsenum]], zone transfer |
| 80/443 | dir brute, vhosts, [[31 - Nikto]], [[28 - WPScan]] |
| 110/143 | [[09 - Service Cheatsheets/07 - POP3 (110)\|POP3]] / [[09 - Service Cheatsheets/08 - IMAP (143 993)\|IMAP]] |
| 139/445 | [[01 - enum4linux and enum4linux-ng]], [[05 - NetExec (nxc)]] |
| 161 | [[16 - snmpwalk]] |
| 389/636 | [[13 - Active Directory/07 - ldapsearch\|ldapsearch]], [[13 - Active Directory/09 - BloodHound\|BloodHound]] |
| 1433 | [[09 - Service Cheatsheets/13 - MSSQL (1433)\|MSSQL]] |
| 1521 | [[09 - Service Cheatsheets/14 - Oracle TNS (1521)\|Oracle TNS]], `odat` |
| 2049 | [[09 - Service Cheatsheets/15 - NFS (2049)\|NFS]] |
| 3306 | [[09 - Service Cheatsheets/16 - MySQL MariaDB (3306)\|MySQL]] |
| 3389 | [[09 - Service Cheatsheets/17 - RDP (3389)\|RDP]] - NLA check |
| 5985 | [[09 - Service Cheatsheets/20 - WinRM (5985 5986)\|WinRM]] - test creds with [[05 - NetExec (nxc)]] |
| 6379 | [[09 - Service Cheatsheets/21 - Redis (6379)\|Redis]] - often unauth |

> [!tip] Don't skip "boring" ports
> 161 (SNMP) and 2049 (NFS) regularly hand you usernames or files for free. Enumerate them every time.
