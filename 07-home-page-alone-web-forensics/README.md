# Home (Page) Alone: Phishing Page Source & HTTP Traffic Analysis

## Case Metadata

- **Title:** Home (Page) Alone (TryHackMe Advent of Cyber 2026 Day 07)
- **Category:** Web Application Forensics / Network Traffic Triage
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (Static Site Inspector)
- **Tools & Concepts Used:** HTML/CSS Source Inspection, DNS Resolution Tracing, HTTP Request/Response Analysis (`GET` vs. `POST`), HTTP Headers & Status Codes
- **Date:** December 2026

## Executive Summary

Analyzed a preserved copy of the malicious TBFC Holiday Gift Portal (`https://tbfc-holiday-2026.thm/confirm`) used in the Wareville phishing campaign. Audited the frontend HTML and CSS source code to uncover an unauthorized system password input field and traced the underlying DNS resolution and HTTP `GET`/`POST` request chain used to exfiltrate victim credentials.

## Indicators of Compromise (IoCs) & Artifacts

- **Malicious Phishing URL:** `https://tbfc-holiday-2026.thm/confirm`
- **Resolved Server IP:** `10.10.87.42`
- **Exfiltration Endpoint & Method:** HTTP `POST` submission capturing user names, internal tool stacks, and system passwords
- **Observed HTTP Metadata:** `User-Agent: Mozilla/5.0` and server response status `200 OK`

## Investigation & Methodology

1. **Frontend Source Code Audit (HTML & CSS):** Inspected the site's underlying markup and styling (`body { background: #fdf6e3; font-family: Arial; }`), identifying how legitimate-looking visual branding masked a credential-harvesting form requesting current system passwords.
2. **URL Decomposition & DNS Resolution:** Broke down the target URL into scheme (`https`), hostname (`tbfc-holiday-2026.thm`), and path (`/confirm`), tracing how DNS resolves the lookalike domain to the attacker-controlled IP address `10.10.87.42`.
3. **HTTP Request/Response & Exfiltration Tracing:** Examined the browser-to-server HTTP exchange, distinguishing the initial `GET /confirm` page-load request (`200 OK`) from the subsequent `POST` submission used to transmit harvested form fields back to the threat actor.

## Remediation & Defensive Takeaway

- **DNS & Web Proxy Sinkholing:** Block newly registered or lookalike domains (`tbfc-holiday-2026.thm`) at the DNS resolver and secure web gateway (SWG) layers, and alert on outbound HTTP `POST` requests to uncategorized external IPs.
- **Source-Level Phishing Triage:** Train Tier-1 SOC analysts to inspect raw HTML source code (`view-source` or `curl`) in isolated sandboxes to identify credential-harvesting `<form method="POST">` targets without rendering active scripts.
- **TLS Context Awareness:** Remind users and analysts that HTTPS encryption (`https://`) only secures data in transit and does not verify that the destination server is trustworthy.
