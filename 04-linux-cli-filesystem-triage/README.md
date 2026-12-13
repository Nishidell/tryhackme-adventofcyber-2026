# /home Alone: Linux Filesystem Navigation & Artifact Inspection

## Case Metadata

- **Title:** /home Alone (TryHackMe Advent of Cyber 2026 Day 04)
- **Category:** Linux Host Forensics / CLI Operations
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (100% Completed)
- **Tools & Commands Used:** Linux Bash Shell (`cd`, `cat`, `less`, `ls`, `pwd`)
- **Date:** December 2026

## Executive Summary

Conducted command-line filesystem navigation and file content inspection on a Linux host in Wareville to locate and recover incident artifacts. Used core Bash utilities (`cd`, `cat`, and `less`) to traverse nested directories, read standard and multi-page text files safely, and extract the target flag without a graphical interface.

## Indicators of Compromise (IoCs) & Artifacts

- **Target Environment:** Headless Linux terminal session requiring manual directory traversal
- **Evidence Format:** Plaintext configuration and log artifacts located across nested filesystem paths
- **Artifact Recovered:** Challenge verification flag extracted from target file contents

## Investigation & Methodology

1. **Directory Traversal & Orientation:** Used `cd` alongside directory listing commands (`ls` and `pwd`) to move across user and system directories while maintaining path awareness.
2. **Direct File Inspection:** Executed `cat` to quickly output the contents of short plaintext files directly to standard output during artifact discovery.
3. **Paginated File Review:** Used `less` to inspect longer files and multi-line outputs page by page without flooding the terminal buffer, isolating the final flag cleanly.

## Remediation & Defensive Takeaway

- **Restrict Sensitive File Permissions:** Apply strict `chmod` and `chown` permissions (such as `600` or `640`) on sensitive configuration files, credentials, and logs so unauthorized local accounts cannot read them via `cat` or `less`.
- **Audit Shell History & Access Logs:** Monitor `.bash_history` and `/var/log/auth.log` on Linux servers to detect unauthorized directory enumeration and file reads by compromised user accounts.
- **Safe Triage Habits:** Prefer `less` over `cat` when inspecting unknown or large files on live systems to avoid terminal corruption from binary data or excessive stdout flooding.
