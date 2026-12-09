# Who's Home?: Windows Authentication & Privilege Audit

## Case Metadata

- **Title:** Who's Home? (TryHackMe Advent Day 01)
- **Category:** Windows Host Forensics / Log Analysis
- **Platform / Context:** TryHackMe Advent Event (100% Completed)
- **Tools & Utilities Used:** Windows Event Viewer, Computer Management (`compmgmt.msc`), Local Users and Groups (`lusrmgr.msc`), User Access Tracking Application
- **Date:** December 2026

## Executive Summary

Performed host-based log analysis and account privilege auditing on a Windows system in Wareville to identify an unauthorized intruder. Analyzed authentication events recorded during an off-hours window (after 6:00 PM on November 30 and before 8:00 AM on December 1) and cross-referenced local user roles to distinguish normal operational activity from malicious access.

## Indicators of Compromise (IoCs) & Artifacts

- **Suspicious Time Window:** November 30, 18:00 to December 1, 08:00 (after-hours activity window)
- **Authentication Events Isolated:** Three distinct login entries recorded during the target timeframe
- **Baseline Benign Activity:** One legitimate coworker login and one scheduled server backup service authentication
- **Malicious Indicator:** Third unaccounted authentication event linked to an unauthorized account

## Investigation & Methodology

1. **Privilege & Role Enumeration:** Audited system accounts and group memberships using Computer Management and Local Users and Groups (`lusrmgr.msc`), alongside the network user-tracking tool, to establish which accounts held administrative versus standard privileges.

2. **Off-Hours Authentication Log Filtering:** Opened Windows Event Viewer to inspect Security authentication logs, narrowing the timeline strictly to events occurring after 6:00 PM on November 30 and before 8:00 AM on December 1.

3. **Baseline Elimination & Attribution:** Identified three authentication records within the suspicious window. Verified and excluded two entries belonging to a known coworker and an automated server backup process, isolating the remaining login as the threat actor behind the breach.

## Remediation & Defensive Takeaway

- **Principle of Least Privilege (PoLP):** Regularly audit Local Users and Groups (`Administrators` and `Remote Desktop Users`) to ensure standard users and service accounts do not hold excessive privileges.
- **Off-Hours Login Alerting:** Configure SIEM correlation rules on Windows Security Event ID `4624` (Successful Logon) to alert SOC analysts when interactive logins occur outside standard business hours, while allowlisting known backup service accounts.
- **Service Account Hardening:** Restrict service and backup accounts to "Log on as a service" or "Log on as a batch job" rights while explicitly denying interactive local or RDP logons.
