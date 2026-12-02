---
tags: [pentest, recon, osint, workflow, methodology, how-to, external-pentest, both]
type: workflow
phase: 1
---
# External Recon Playbook (How-To)

Step-by-step process for the **reconnaissance & OSINT phase of an external pentest**: map the target's internet-facing attack surface and gather OSINT while staying passive as long as possible. Tick-box version: [[38 - External Recon Checklists]].

[[00 - README|Folder index]] · Next phase: [[03 - Scanning/00 - README|Scanning]]

> [!warning] Authorization first
> Do nothing until scope and rules of engagement are signed. Confirm in-scope domains/IPs, what's allowed (passive only? active DNS brute? social engineering? which source IPs?), and out-of-scope assets you must NOT touch. See [[01 - Pre-Engagement/03 - Scope Definition|Scope Definition]], [[01 - Pre-Engagement/07 - Communications Plan|Comms Plan]], and the get-out-of-jail letter.

## Phase 0 — Pre-flight
- Re-read the ROE/scope; note testing windows, rate limits, and exclusions.
- Stand up attribution-aware infra (VPS, proxies) so passive != attributable to you. See [[01 - Pre-Engagement/05 - Attack Infrastructure Setup|Attack Infra Setup]].
- Create a findings workspace (one place for domains, IPs, emails, tech, exposures).

## Phase 1 — Seed & scope expansion (who is the org?)
Goal: turn the client name + seed domains into the full owned footprint.
- **WHOIS** registrant/org → pivot to other domains ([[01 - WHOIS]]).
- **ASN / netblocks** the org owns → candidate IP ranges (`amass intel -org`, bgp.he.net). ([[05 - Amass]])
- Brands, subsidiaries, acquisitions, alternate TLDs.
- **Certificate Transparency** for domains/subdomains already in CT ([[03 - Certificate Transparency]]).
- Confirm every discovered asset is **in scope** before touching it.

## Phase 2 — Passive subdomain & DNS enumeration
Goal: enumerate subdomains without sending brute-force traffic to the target.
- **DNS basics** — NS, MX, SPF/DMARC, zone transfer test ([[02 - DNS Recon Basics]]).
- Passive sources (run several, dedupe): [[04 - Subfinder]], [[05 - Amass]] (passive), [[06 - Assetfinder]], [[07 - Findomain]], [[08 - Sublist3r]], CT logs.
- **Active DNS brute only if scope allows** → [[09 - dnsenum dnsrecon fierce]].
- Resolve all names → IPs; keep only in-scope results.

## Phase 3 — Attack-surface mapping
Goal: which assets are live, and what are they?
- Probe live hosts and grab titles/tech **passively/lightly** (handoff point to [[03 - Scanning/00 - README|Scanning]]): `httpx` ([[03 - Scanning/18 - httpx]]), WhatWeb ([[03 - Scanning/16 - WhatWeb]]), Nuclei tech detection ([[03 - Scanning/19 - Nuclei Tech Detection]]).
- **Shodan / Censys** for exposed services, open ports, banners, CVEs — without scanning the target yourself ([[15 - Shodan]], [[16 - Censys]]).
- Screenshot web apps; note logins, admin panels, VPN/webmail, dev/staging hosts.
- Flag **subdomain-takeover** candidates (dangling CNAMEs to unclaimed services).

## Phase 4 — People & email OSINT
Goal: build the human attack surface (feeds phishing & password spraying).
- Harvest emails/names: [[10 - theHarvester]], [[12 - Spiderfoot]], [[13 - Maltego]].
- LinkedIn → usernames: [[17 - CrossLinked]]; derive the **email naming convention**.
- Account/breach exposure: [[18 - holehe]], [[19 - h8mail]].
- Output: a validated user/email list → later [[06 - Gaining Access/05 - Password Spraying Strategy|Password Spraying]].

## Phase 5 — Leaked secrets & historical content
- **GitHub/VCS leaks** — keys, creds, internal hostnames ([[22 - Gitleaks and TruffleHog]]).
- **Google dorks** for exposed docs/panels/configs ([[14 - Google Dorking]]).
- **Wayback / historical URLs & params** ([[20 - Wayback Machine]], [[21 - gau and katana]]) → old endpoints often still live.

## Phase 6 — Cloud & third-party exposure
- Buckets/blobs: [[33 - cloud_enum]], [[34 - s3scanner]], [[35 - GCPBucketBrute]], [[36 - MicroBurst Azure]].
- SaaS tenants, exposed storage, forgotten dev/staging in cloud.

## Phase 7 — Document & image metadata
- Pull public docs → extract usernames, software versions, internal paths: [[23 - Metagoofil]], [[24 - ExifTool]].

## Phase 8 — Consolidate, triage & hand off
- Normalize everything into one **attack-surface inventory**: domains, subdomains, IPs/netblocks, live services + tech/versions, emails/users, leaked secrets, cloud exposures.
- Rank by likely exploitability (logins, outdated tech, exposed admin/VPN, leaked creds).
- Produce a recon summary for the report ([[08 - Tracks and Reporting/08 - Finding Template|Finding Template]]) and feed the prioritized targets into [[03 - Scanning/00 - README|Scanning]] → [[06 - Gaining Access/00 - README|Gaining Access]].

## When you see X, do Y

| You find | Do |
| --- | --- |
| Dangling CNAME to unclaimed SaaS | Flag subdomain takeover; verify in scope before claiming |
| Email naming convention + user list | Build spray list → [[06 - Gaining Access/05 - Password Spraying Strategy]] |
| Exposed VPN/webmail/admin portal | Note as high-value; check for default/known creds later |
| Leaked key in GitHub | Validate scope, test minimally, report immediately (may be critical) |
| Dev/staging host | Often weaker — prioritize in scanning |
| Nothing from passive subdomain enum | Scope may be tight; try CT + permutations; active brute only if allowed |

> [!tip] Passive first, active later
> Every step above is ordered to stay invisible as long as possible. Exhaust passive sources (OSINT, CT, Shodan) before sending a single packet to the target — then move deliberately into [[03 - Scanning/00 - README|Scanning]]. The longer you stay off their radar, the more realistic the test.
