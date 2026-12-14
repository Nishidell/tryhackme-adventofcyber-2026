# Behind Every Door: Directory Brute-Forcing & Exposed Config Analysis

## Case Metadata

- **Title:** Behind Every Door (TryHackMe Advent of Cyber 2026 Day 08)
- **Category:** Web Application Enumeration / Attack Surface Hardening
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (`directorybruteforcing-aoc2026`)
- **Tools & Wordlists Used:** Gobuster (`dir` mode, `-x env`), `common.txt` Wordlist, `curl` / Web Browser
- **Date:** December 2026

## Executive Summary

Conducted an authorized web content discovery assessment against The Wareville Gazette portal to identify unlinked administrative endpoints and misconfigured files before threat actors could exploit them. By chaining standard directory brute-forcing with extension-aware scanning (`-x env`), uncovered a hidden admin directory and a publicly readable `/config.env` file (`HTTP 200 OK`) containing plaintext administrative credentials.

## Indicators of Compromise (IoCs) & Artifacts

- **Exposed Configuration File:** `/config.env` returning `HTTP 200 OK`
- **Hidden Administrative Path:** Unlinked admin panel directory discovered via wordlist enumeration (`HTTP 301` / `200`)
- **Credential Exposure:** Hardcoded plaintext admin credentials stored inside a web-accessible environment file
- **Log Signature:** High-volume sequential `GET` requests from a single client IP generating rapid `404 Not Found` bursts in web server access logs

## Investigation & Methodology

1. **Baseline Directory Enumeration:** Executed `gobuster dir` with the `common.txt` wordlist against the web root to map hidden routes not linked on the public homepage, identifying the restricted admin login directory.
2. **Extension-Aware File Discovery (`-x env`):** Re-ran Gobuster targeting environment file extensions (`-x env`) to detect sensitive configuration artifacts, surfacing `/config.env` with a `200 OK` status code.
3. **Credential Verification & Impact Validation:** Retrieved `/config.env` to confirm plaintext credential leakage, authenticated into the discovered admin panel, and verified unauthorized access to unpublished draft articles.

## Remediation & Defensive Takeaway

- **Relocate Secrets Outside Web Root:** Store `.env` files outside the public document root (e.g., above `/var/www/html`) or inject secrets via environment variables and secrets managers rather than flat files in served directories.
- **Explicit Web Server Deny Rules:** Configure Nginx or Apache rules to explicitly block HTTP access (`403 Forbidden` or `404 Not Found`) to dotfiles (`location ~ /\.`) and sensitive extensions (`.env`, `.bak`, `.git`).
- **SIEM Detection & Rate Limiting:** Alert on sudden spikes in `404 Not Found` HTTP status codes from a single source IP or `Gobuster` User-Agent strings, and enforce WAF/reverse-proxy rate limiting to throttle automated enumeration.
