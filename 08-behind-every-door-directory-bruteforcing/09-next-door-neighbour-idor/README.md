# Next Door Neighbour: IDOR Vulnerability & Broken Access Control Analysis

## Case Metadata

- **Title:** Next Door Neighbour (TryHackMe Advent of Cyber 2026 Day 09)
- **Category:** Web Application Security / Broken Access Control (OWASP A01)
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (`idor-aoc2026`)
- **Tools & Techniques Used:** Browser URL Parameter Manipulation, Session & Authorization Auditing
- **Date:** December 2026

## Executive Summary

Evaluated access control enforcement on The Wareville Gazette Subscriber Portal after authenticating with standard subscriber credentials. Discovered a critical Insecure Direct Object Reference (IDOR) vulnerability where modifying the `user_id` query parameter directly retrieved arbitrary subscriber records, allowing unauthorized horizontal and vertical privilege access to the Head of Security account (`user_id=1`).

## Indicators of Compromise (IoCs) & Artifacts

- **Vulnerable Endpoint Parameter:** `/account` endpoint accepting predictable sequential `user_id` values (`user_id=1`)
- **Compromised Privileged Record:** Subscriber reference `1` (Wendell Barlowe, Staff account, Head of Security, `wendell.barlowe@gazette.thm`)
- **Exposed Sensitive Data:** Private administrative investigation notes and the portal recovery key (`THM{n3v3r_ch3ck3d_th3_t1ck3t}`)
- **Log Signature:** Sequential `HTTP GET` requests from a single authenticated session ID iterating across multiple distinct `user_id` values

## Investigation & Methodology

1. **Baseline Session Observation:** Authenticated into The Wareville Gazette subscriber portal using standard subscriber credentials and observed how the application referenced user profile data via an exposed numeric `user_id` parameter.
2. **Parameter Tampering & Authorization Testing:** Modified the `user_id` value in the browser address bar to test whether the backend validated resource ownership against the active session token.
3. **Privileged Account Verification:** Requested `user_id=1`, confirming full read access to Head of Security Wendell Barlowe's profile, delivery address, private investigation notes, and portal recovery key.

## Remediation & Defensive Takeaway

- **Server-Side Ownership Enforcement:** Never rely on client-supplied identifiers alone; derive the target user profile directly from the authenticated server-side session token or verify `session.user_id == requested_user_id` before returning database records.
- **Replace Sequential IDs with UUIDs:** Substitute predictable auto-incrementing integers (`1`, `2`, `3`) with non-sequential version-4 UUIDs to prevent trivial enumeration alongside strict access control checks.
- **SIEM Anomaly Detection for Enumeration:** Alert when a single authenticated user session queries multiple distinct object IDs on profile or account endpoints within a short time window.
