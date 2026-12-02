---
tags: [pentest, recon, osint, checklist, external-pentest, both]
type: checklist
phase: 1
---
# External Recon Checklists

Copy-paste checklists for the recon/OSINT phase of an external pentest. Narrative version: [[37 - External Recon Playbook (How-To)]].

[[00 - README|Folder index]]

## Pre-engagement / authorization
- [ ] Signed ROE / scope document in hand
- [ ] In-scope domains, IPs, and netblocks listed
- [ ] Out-of-scope assets explicitly noted (do NOT touch)
- [ ] Allowed activity confirmed (passive only? active DNS brute? social engineering?)
- [ ] Testing window, rate limits, and source IPs agreed
- [ ] Client emergency contact / comms plan confirmed ([[01 - Pre-Engagement/07 - Communications Plan]])
- [ ] Get-out-of-jail letter available

## Scope & seed
- [ ] WHOIS on seed domains; pivot to related domains ([[01 - WHOIS]])
- [ ] ASN / owned netblocks identified ([[05 - Amass]])
- [ ] Subsidiaries, brands, acquisitions, alt-TLDs enumerated
- [ ] Every discovered asset confirmed in scope before interaction
- [ ] Findings workspace created (central notes/DB)

## Passive recon
- [ ] DNS records mapped: NS, MX, TXT/SPF/DMARC ([[02 - DNS Recon Basics]])
- [ ] Zone transfer attempted (AXFR)
- [ ] Certificate Transparency reviewed ([[03 - Certificate Transparency]])
- [ ] Passive subdomain enum run + deduped (subfinder/amass/assetfinder/findomain/sublist3r)
- [ ] Subdomains resolved to IPs; in-scope only
- [ ] Shodan / Censys reviewed for exposed services + CVEs ([[15 - Shodan]], [[16 - Censys]])

## Active recon (only if scope permits)
- [ ] Active DNS brute-force ([[09 - dnsenum dnsrecon fierce]])
- [ ] Live-host probing (httpx) + tech fingerprint ([[03 - Scanning/18 - httpx]])
- [ ] Web app screenshots captured
- [ ] Subdomain-takeover candidates flagged

## People & email OSINT
- [ ] Emails/names harvested ([[10 - theHarvester]])
- [ ] LinkedIn → usernames ([[17 - CrossLinked]])
- [ ] Email naming convention derived
- [ ] Breach/account exposure checked ([[18 - holehe]], [[19 - h8mail]])
- [ ] Validated user/email list produced

## Secrets & leaks
- [ ] GitHub/VCS secret scan ([[22 - Gitleaks and TruffleHog]])
- [ ] Google dorks for docs/panels/configs ([[14 - Google Dorking]])
- [ ] Wayback / historical URLs + params ([[20 - Wayback Machine]], [[21 - gau and katana]])
- [ ] Public document metadata extracted ([[23 - Metagoofil]], [[24 - ExifTool]])

## Cloud exposure
- [ ] Buckets/blobs enumerated ([[33 - cloud_enum]], [[34 - s3scanner]], [[35 - GCPBucketBrute]], [[36 - MicroBurst Azure]])
- [ ] Exposed storage / SaaS / dev-staging noted

## OPSEC
- [ ] Passive sources exhausted before any active touch
- [ ] Attribution-aware infra in use ([[01 - Pre-Engagement/05 - Attack Infrastructure Setup]])
- [ ] All activity logged with timestamps
- [ ] Nothing out-of-scope contacted

## Exit criteria / deliverables
- [ ] Consolidated attack-surface inventory (domains, IPs, subdomains, services, tech, emails, exposures)
- [ ] Targets ranked by likely exploitability
- [ ] Recon findings documented ([[08 - Tracks and Reporting/08 - Finding Template]])
- [ ] Prioritized target list handed to [[03 - Scanning/00 - README|Scanning]]

> [!tip] Use this live
> Open this note in reading view during the engagement and tick as you go — it doubles as evidence of coverage for the report.
