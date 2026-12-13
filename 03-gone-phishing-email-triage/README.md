# Gone Phishing: Email Spoofing & Social Engineering Analysis

## Case Metadata

- **Title:** Gone Phishing (TryHackMe Advent of Cyber 2026 Day 03)
- **Category:** Email Security / Phishing Triage
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (Wareville Mail Simulator)
- **Tools & Concepts Used:** Wareville Mail Triage Simulator, Domain Baseline Verification (`wareville.thm`), Social Engineering Red-Flag Analysis
- **Date:** December 2026

## Executive Summary

Investigated a town-wide credential-harvesting phishing campaign that lured Wareville employees away under the guise of a fake council holiday announcement. Audited incoming inbox messages to separate legitimate internal communications from spoofed emails by verifying sender domains against the official `wareville.thm` domain and flagging psychological manipulation triggers.

## Indicators of Compromise (IoCs) & Artifacts

- **Legitimate Baseline Domain:** `wareville.thm` (authorized domain for authentic TBFC and council communications)
- **Spoofing & Link Vectors:** Lookalike sender addresses and embedded destination URLs failing to terminate in `wareville.thm`
- **Social Engineering Triggers:** Authority impersonation (claiming to originate from the recipient's employer or town council), unexpected financial/time-off rewards (a fully paid December holiday), and artificial urgency forcing immediate clicks

## Investigation & Methodology

1. **Attack Kill-Chain Mapping:** Traced the five-stage phishing campaign lifecycle from mass target selection and fake council bait construction to lookalike domain delivery, link clicks, and subsequent login theft.
2. **Baseline Domain & URL Verification:** Established `wareville.thm` as the strict allowlist baseline for authentic TBFC emails and inspected every message's sender address and hyperlink domain for subtle typosquatting or external redirects.
3. **Inbox Triage & Red-Flag Classification:** Evaluated queued messages in Wareville Mail for combined technical and psychological indicators (authority, tempting offers, and urgency), accurately classifying phishing lures from legitimate correspondence without exhausting triage lives.

## Remediation & Defensive Takeaway

- **Email Authentication Enforcement:** Enforce strict SPF, DKIM, and DMARC policies (`p=reject`) on `wareville.thm` so external servers cannot spoof internal council or executive addresses.
- **External Sender Banners & Link Rewriting:** Configure secure email gateways (SEGs) to tag messages originating outside `wareville.thm` and perform time-of-click URL inspection to block lookalike domains.
- **Security Awareness Training:** Train employees to verify out-of-band before acting on unexpected perks, executive requests, or high-urgency deadlines.
