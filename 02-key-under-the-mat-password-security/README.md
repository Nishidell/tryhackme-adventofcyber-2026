# Key Under the Mat: Credential Auditing & Attack Simulation

## Case Metadata

- **Title:** Key Under the Mat (TryHackMe Advent of Cyber 2026 Day 02)
- **Category:** Identity & Access Management / Credential Defense
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (PassSec Simulator)
- **Tools & Concepts Used:** PassSec Simulator, Attacker Password Checklist, OSINT Profiling, Credential Stuffing Simulation, Password Managers, Multi-Factor Authentication (MFA)
- **Date:** December 2026

## Executive Summary

Investigated unauthorized access across Wareville's SleighTrack system caused by weak, predictable elf account credentials. Evaluated password resilience across three interactive attack simulations covering automated cracking checklists, open-source intelligence (OSINT) guessing, and credential stuffing, then validated defensive mitigations using unique passphrases, encrypted password vaults, and multi-factor authentication.

## Indicators of Compromise (IoCs) & Artifacts

- **Compromised Credential Patterns:** Common dictionary words (`santa`), keyboard walk patterns (`qwerty`), word-plus-year combinations (`snowflake123`, `Sunset2019`), and predictable leetspeak substitutions (`P@ssw0rd!`, `C0co1994`)
- **OSINT Exposure Vectors:** Public social media posts leaking pet names, birth years, anniversaries, and favorite teams used to construct targeted wordlists
- **Credential Reuse Impact:** Simulated third-party breach (`PizzaGo`, 48,213 leaked records) enabling cross-platform account takeover on linked email (`MailBox`) and social (`Snapgram`) services

## Investigation & Methodology

1. **Password Weakness & Attacker Checklist Triage (The Break-In):** Evaluated 20 candidate passwords against the automated attacker cracking order (leaked breach lists, dictionary words, word-plus-year, and character swaps), verifying why length and randomness outperform predictable complexity.
2. **OSINT Credential Profiling (The Stalker's Notebook):** Analyzed public social media profiles to extract personal identifiers (pet names, birth years, and milestone dates) and test targeted password combinations, demonstrating how public posts fuel custom wordlists.
3. **Credential Stuffing & Defensive Validation (The Spare Key):** Replayed breached credentials from an external service leak across multiple platforms to map account takeover risks, then remediated exposure by generating unique random vault passwords and enforcing MFA (`CloudDrive` OTP verification).

## Remediation & Defensive Takeaway

- **Enforce Length Over Complexity:** Prioritize long, random multi-word passphrases (15+ characters) rather than short passwords relying on predictable symbol substitutions (`a` to `@`, `o` to `0`).
- **Eliminate Password Reuse:** Deploy enterprise and personal password managers (such as 1Password or KeePass) so a single third-party data breach cannot cascade into corporate email or cloud account compromise.
- **Mandate Multi-Factor Authentication (MFA):** Enforce phishing-resistant MFA or time-based one-time passwords (TOTP) across all external-facing, email, and identity provider logins to block valid stolen credentials.
