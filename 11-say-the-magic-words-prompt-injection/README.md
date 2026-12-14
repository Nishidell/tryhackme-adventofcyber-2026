# Say the Magic Words: LLM Prompt Injection & Context Boundary Hardening

## Case Metadata

- **Title:** Say the Magic Words (TryHackMe Advent of Cyber 2026 Day 11)
- **Category:** AI Security / LLM Vulnerability Assessment (OWASP LLM01)
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (`promptinjection-aoc2026`)
- **Tools & Concepts Used:** Adversarial Prompt Engineering, Context Window Inspection, System Prompt Boundary Testing
- **Date:** December 2026

## Executive Summary

Investigated how the GET Bandits compromised Wareville's town AI assistant using prompt injection techniques. Tested how adversarial user inputs override developer system instructions within a shared context window to extract hidden configuration details and sensitive internal data, establishing architectural remediation controls focused on data isolation rather than prompt-only guardrails.

## Indicators of Compromise (IoCs) & Artifacts

- **Attack Vector:** Direct prompt injection overriding system-level behavioral restrictions inside the LLM context window
- **Root Architectural Weakness:** Sensitive internal information stored directly inside the model's system prompt or unauthenticated retrieval context
- **Behavioral Anomaly:** Assistant responses outputting restricted internal records, hidden rules, or privileged operational details outside its intended public scope

## Investigation & Methodology

1. **Baseline Scope & Context Mapping:** Evaluated the town AI assistant's intended operational boundaries and observed how developer system prompts and user inputs are processed together as a single token stream.
2. **Adversarial Prompt Injection Testing:** Crafted reframing and instruction-override prompts to bypass surface-level behavioral rules and extract confidential data embedded within the assistant's context.
3. **Guardrail & Remediation Evaluation:** Assessed why adding stricter negative instructions (such as "never reveal confidential information") reduces casual leakage but remains bypassable against creative prompt injection.

## Remediation & Defensive Takeaway

- **Exclude Secrets from Model Context:** Keep credentials, API keys, internal flags, and confidential records completely out of system prompts and fine-tuning datasets; enforce user authentication and role-based access control (RBAC) in backend APIs before passing data to the model.
- **Least-Privilege Tool & RAG Access:** Scope any Retrieval-Augmented Generation (RAG) connectors or function calls strictly to the active user's session permissions so the LLM cannot query privileged records on behalf of an unprivileged user.
- **Input/Output Guardrails & Telemetry:** Implement secondary classifier filters to flag instruction-override attempts and monitor LLM conversation logs for anomalous system-prompt extraction patterns.
