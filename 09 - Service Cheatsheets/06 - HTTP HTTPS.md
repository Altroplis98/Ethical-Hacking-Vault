---
tags: [pentest, cheatsheet, http, https, web, service, both]
port: [80, 443, 8080, 8443]
phase: reference
---
# HTTP / HTTPS (80 / 443 / 8080 / 8443)

[[09 - Service Cheatsheets/00 - README|Folder index]]

## Attacker Mindset

Web app surface — the largest and most variable attack surface on any modern target. Start with directory brute force and tech fingerprinting; look for version disclosure in headers and admin panels. HTTP = cleartext (sniff anything you can). HTTPS = same attack surface inside the tunnel plus weak TLS / cert info to enumerate. **Alt ports (8080/8443)** are dev servers, admin panels, Tomcat, Jenkins, Jupyter — often less hardened than 80/443 with default creds extremely common. **Common attack vectors:** directory/file brute force, SQLi, XSS, LFI/RFI, default creds, exposed admin panels, weak TLS, CVE exploits on identified frameworks, Tomcat WAR upload, Jenkins Groovy console, Jupyter unauthenticated notebook execution.

## Enumerate

```bash
nmap -sV -sC -p 80,443,8080,8443 $IP
whatweb http://$IP
curl -I http://$IP   # headers
```

## Directory brute-force

```bash
gobuster dir -u http://10.129.3.94 -w /usr/share/seclists/Discovery/Web-Content/common.txt -x php,html,txt
ffuf -u http://$IP/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
feroxbuster -u http://$IP
```

## Vhost discovery

```bash
ffuf -u http://$IP -H "Host: FUZZ.domain.com" -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs <default_size>
gobuster vhost -u http://$IP --domain domain.com -w subdomains.txt --append-domain   # needs the base domain, see [[04 - Enumeration/24 - Gobuster]]
```

## Technology fingerprinting

```bash
whatweb http://$IP
nikto -h http://$IP
wafw00f http://$IP
```

## Check for common files

```bash
curl http://$IP/robots.txt
curl http://$IP/sitemap.xml
curl http://$IP/.htaccess
curl http://$IP/crossdomain.xml
curl http://$IP/wp-config.php.bak
curl http://$IP/.git/HEAD
curl http://$IP/.env
```

## Source code review

Don't read raw HTML line by line. Grep for what usually matters: comments, linked JS files, hidden form fields, and version or generator strings.

```bash
curl -s http://$IP | grep -n '<!--'    # HTML comments with line numbers (-s hides the progress bar)
```

> [!tip]
> If the site uses a vhost, curl the hostname (e.g. `http://target.htb`), not the IP, or you may get the default site's source instead.

## CMS-specific

```bash
wpscan --url http://$IP -e u,vp   # WordPress
joomscan -u http://$IP             # Joomla
droopescan scan drupal -u http://$IP  # Drupal
```

## Vulnerability scanning

```bash
nikto -h http://$IP
nuclei -u http://$IP -s critical,high
```

## Tools

- [[04 - Enumeration/24 - Gobuster|Gobuster]] — dir / dns / vhost brute
- [[04 - Enumeration/25 - ffuf|ffuf]] — fast fuzzing (params, vhosts, dirs)
- [[04 - Enumeration/26 - Feroxbuster|Feroxbuster]] — recursive content discovery
- [[04 - Enumeration/27 - dirsearch|dirsearch]] — directory brute
- [[04 - Enumeration/28 - WPScan|WPScan]] — WordPress
- [[04 - Enumeration/29 - JoomScan|JoomScan]] — Joomla
- [[04 - Enumeration/30 - Droopescan|Droopescan]] — Drupal
- [[04 - Enumeration/31 - Nikto|Nikto]] — misconfig / known-vuln scan
