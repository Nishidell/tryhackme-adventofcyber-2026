# Let Myself In: SQL Injection Login Bypass & Parameterized Query Defense

## Case Metadata

- **Title:** Let Myself In (TryHackMe Advent of Cyber 2026 Day 10)
- **Category:** Web Application Security / Injection Flaws (OWASP A03)
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (`sqli-aoc2026`)
- **Tools & Concepts Used:** Live SQL Query Inspection, Tautology & Comment Payload (`' OR 1=1 --`), Parameterized Queries / Prepared Statements
- **Date:** December 2026

## Executive Summary

Analyzed the Bank of Wareville Admin Portal login workflow to assess how unsanitized string concatenation exposes database queries to manipulation. Exploited the vulnerable authentication query using a classic SQL injection tautology and comment payload to bypass password verification, recover the dashboard flag, and inspect the GET Bandits' operation logs, then documented secure coding remediation using parameterized queries.

## Indicators of Compromise (IoCs) & Artifacts

- **Vulnerable Query Pattern:** Direct string concatenation (`SELECT * FROM users WHERE username = '$input' AND password = '$input';`)
- **Exploitation Payload:** `' OR 1=1 --` injected into the username field to force a true condition and comment out password validation
- **Recovered Dashboard Flag:** `THM{SN34K3D_P45T_TH3_FR0NT_D00R}`
- **Prior Attacker Activity Uncovered:** GET Bandits operation logs showing SQL injection activity against Town Hall Records (`2026-12-03`), TBFC HR Portal (`2026-12-05`), and Bank of Wareville (`2026-12-08`)

## Investigation & Methodology

1. **Live Query Structure Observation:** Inspected the Bank of Wareville Admin Portal's live query preview to verify how raw form inputs were interpolated directly between single quotes inside the `WHERE` clause.
2. **Authentication Bypass Execution:** Submitted `' OR 1=1 --` in the username field to close the string literal early, evaluate the `WHERE` clause as unconditionally true via a tautology, and neutralize the trailing `AND password = ...` check with a SQL comment (`--`).
3. **Post-Authentication Log Triage:** Reviewed the exposed admin dashboard and GET Bandits operation table to map earlier SQL injection incidents across Wareville endpoints.

## Remediation & Defensive Takeaway

- **Enforce Parameterized Queries (Prepared Statements):** Bind all user-supplied form inputs as separate parameters (e.g., `WHERE username = ? AND password = ?`) so the database engine treats input strictly as literal data rather than executable SQL commands.
- **Apply Least-Privilege Database Accounts:** Restrict web application database users to only the minimum required `SELECT`, `INSERT`, and `UPDATE` permissions on specific tables rather than administrative privileges.
- **SIEM & WAF Authentication Anomaly Alerting:** Monitor web application logs, WAF events, and database error logs for SQL syntax errors, tautology patterns (`OR 1=1`), and comment sequences (`--`) targeting login endpoints.
