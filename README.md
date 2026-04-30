# S19: The Invisible Scout — OSINT Threat Profile

## Project Overview
Passive reconnaissance operation mapping the digital footprint of a simulated acquisition target (CloudNano) without sending a single packet to their servers.

## Technical Stack
- **OS:** Ubuntu Server 22.04 (VirtualBox VM)
- **Tools:** Sublist3r, BuiltWith, Shodan, HaveIBeenPwned
- **Environment:** CLI + Host Browser

## Project Phases
1. **Shodan Micro-Lab** — Explored Shodan filters for geographic targeting and banner grabbing to identify exposed services
2. **Subdomain Discovery** — Used Sublist3r against a proxy bug-bounty domain to enumerate subdomains
3. **Tech Stack Mapping** — Identified CDN, frameworks, and backend technologies via BuiltWith
4. **Threat Profile Compilation** — Documented subdomains, tech stack, and three major exposure points in a structured markdown artifact

## Portfolio Artifacts
- `ThreatProfile_CloudNano.md` — Completed passive security audit report
