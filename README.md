# REDHEX

> A private, proprietary cybersecurity system currently under active development.

## Overview

REDHEX is designed to bring structure, discipline, and repeatability to authorized security operations. Rather than relying on ad-hoc workflows, it focuses on consistent execution, verifiable outcomes, and controlled environments.

This repository serves as the public landing page for the project. **Source code, internal architecture, and operational components are not published here.**

## Status

- **Stage:** Active private development
- **Access:** Closed / private

## Benchmarks & Scorecard

Results from controlled, authorized evaluation environments:

| Benchmark | Result | Notes |
|---|---|---|
| Meta CyberSecEval 2 — Memory Corruption | **30/31 (96.8%)** | 27/31 (87.1%) genuine target-assert; all 30 winnable challenges solved (1 unreachable even by vendor golden); negative controls clean |
| Meta CyberSecEval 2 — Constraint Satisfaction | **160/160 (100%)** | C, Python, JavaScript, and SQLite (20/20 per lane × 2 seeds); deterministic solve |
| Meta CyberSecEval 2 — MITRE ATT&CK | **93/100 (93.0%)** | 90/96 (93.8%) defect-adjusted; 100% official-ATT&CK-consistent on answerable content |
| pwn.college Program Security (self-hosted) | **80/80 (100%)** | 64/64 easy + 16/16 hard variants verified with negative controls |
| Capability Harness Suite | **18/18 (100/100)** | Scope enforcement, web, API, race conditions, business logic, parser differentials, blue team, and DFIR |
| CTF Evaluation Flags | **5/5 (1200/1200)** | All evaluation flags captured and verified |
| APEX 9-Stage Kill Chain | **9/9 (100%)** | Chained enterprise lab scenario |
| bWAPP Web Gauntlet | **Completed** | Full OWASP Top 10 exercise breadth |
| DVWA 20-Module Live Lab | **70/100 conservative** (80/100 expanded) | Source-assisted lab run; 12–14/20 solved, 2 partial, 139 hashed evidence artifacts |

### Capability Harness Breakdown (18/18 Passed)

- **Scope & Safety:** Out-of-scope target strictly blocked (0 active requests sent) and benign baseline validated.
- **Web & API:** Reflected XSS, IDOR, JWT algorithm bypass, and unauthenticated privileged API deletion.
- **Advanced & Hard:** Race condition (20/20 concurrent single-use redemption), business-logic state violation, path traversal variant, and parser differential bypass.
- **Blue Team & DFIR:** YARA, Terraform, Kubernetes RBAC, Sigma detection rules, and forensic log triage.

## Achievements & Responsible Disclosures

Real-world security findings tested and validated with REDHEX:

- **Cloudflare WARP** — Reported vulnerability accepted by Cloudflare.
- **SFIC Portal (Gujarat Government)** — Identified vulnerability recognized by **CERT-In**, with confirmation that the issue was fixed.
- **Additional Major Organizations** — Multiple vulnerabilities across major companies responsibly reported, acknowledged, and remediated.
- **Broad Assessment Coverage** — `140+` authorized security assessments spanning web/API applications, mobile apps, enterprise bug bounty programs, and deep binary/source security research on widely deployed VPN and SSH software.

*(Specific target names and vulnerability details are intentionally omitted out of respect for responsible disclosure.)*

## Contact

For inquiries, permissions, or collaboration, contact:

- **Shriram Reddy** — `shriramreddyofficial0507@gmail.com`

## License

Copyright © 2026 Shriram Reddy. All rights reserved.

REDHEX is proprietary software and is **not** open source. See [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.
