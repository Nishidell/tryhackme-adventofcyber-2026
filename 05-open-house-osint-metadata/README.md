# Open House: Document Metadata & Web OSINT Investigation

## Case Metadata

- **Title:** Open House (TryHackMe Advent of Cyber 2026 Day 05)
- **Category:** Open-Source Intelligence (OSINT) / External Attack Surface
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (TryHackMe AttackBox / VM)
- **Tools & Utilities Used:** Web Browser, `exiftool` (PDF Metadata Extraction), `robots.txt` Inspection
- **Date:** December 2026

## Executive Summary

Performed passive open-source intelligence (OSINT) reconnaissance against The Wareville Gazette to map publicly exposed employee data that threat actors leverage for spear-phishing. Combined public staff directory profiling, PDF author metadata extraction via `exiftool`, and `robots.txt` path discovery (`/archive`) to link an internal author username to detailed employee profile records.

## Indicators of Compromise (IoCs) & Artifacts

- **Public Staff Directory Exposure:** Employee names, organizational roles, and `firstname.lastname@gazette.thm` email conventions published openly on the "Our Team" tab
- **Document Metadata Leak:** Embedded `Author` / creator username extracted from a downloadable PDF hosted on the site
- **Unlisted Web Path Discovery:** `/archive` directory disclosed inside `robots.txt` containing archived employee descriptions and personal background records

## Investigation & Methodology

1. **Public Staff & Email Format Enumeration:** Browsed The Wareville Gazette in the TryHackMe VM and audited the "Our Team" page, identifying exposed employee names, roles, and predictable corporate email patterns (`@gazette.thm`) suitable for targeted phishing.
2. **PDF Metadata Extraction with ExifTool:** Downloaded a publicly hosted PDF file from the website and inspected its embedded document properties using `exiftool`, uncovering the author's internal username.
3. **Web Recon via `robots.txt` & Archive Correlation:** Checked `/robots.txt` for disallowed or unlisted endpoints, discovered the `/archive` directory, and cross-referenced the archived employee descriptions against the extracted PDF username to identify the target individual's personal information.

## Remediation & Defensive Takeaway

- **Strip Document Metadata Before Publishing:** Run `exiftool -all=` or automated document sanitization workflows on all public PDFs, Office files, and images so internal usernames, software versions, and file paths are removed prior to upload.
- **Do Not Rely on `robots.txt` for Access Control:** Remove sensitive directories such as `/archive` from public web roots or protect them with authentication rather than listing them in `robots.txt`, which attackers routinely inspect for hidden paths.
- **Minimize Public Staff Exposure:** Replace individual employee email addresses on public contact pages with role-based aliases (such as `editorial@gazette.thm` or `press@gazette.thm`) to reduce spear-phishing targeting.
