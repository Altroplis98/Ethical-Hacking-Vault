---
tags: [pentest, scanning, nmap, ports, both, recon]
tool: nmap
phase: 2
---
# Phase 1: Fast full-port discovery
sudo nmap -p- --min-rate 5000 -Pn -oG ports.gnmap 10.129.201.127
sudo nmap -sU --top-ports 20 10.129.201.127
# Extract open ports
PORTS=$(grep -oP '\d+/open' ports.gnmap | cut -d/ -f1 | tr '\n' ',' | sed 's/,$//')

# Phase 2: Deep scan on open ports only
sudo nmap -sC -sV -p$PORTS -Pn -oA full 10.129.201.127
```

This is dramatically faster than running `-sC -sV` against all 65535 ports.

## Common scan recipes

```bash
# Quick scan — top 1000 ports
nmap 10.10.10.10

# All ports
nmap -p- 10.10.10.10

# Specific ports
nmap -p 22,80,443,445,3389 10.10.10.10

# Port range
nmap -p 1-1024 10.10.10.10

# Service version + default scripts
nmap -sC -sV 10.10.10.10

# Aggressive (OS, version, scripts, traceroute)
nmap -A 10.10.10.10

# UDP scan (top 20 UDP ports)
sudo nmap -sU --top-ports 20 10.10.10.10