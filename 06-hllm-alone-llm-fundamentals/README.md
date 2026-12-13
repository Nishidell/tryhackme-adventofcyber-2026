# hLLM Alone: LLM Token Mechanics & Dual-Use SOC Analysis

## Case Metadata

- **Title:** hLLM Alone (TryHackMe Advent of Cyber 2026 Day 06)
- **Category:** AI Security / SOC Triage Assistance
- **Platform / Context:** TryHackMe Advent of Cyber 2026 (`llmfundamentals-aoc2026`)
- **Tools & Models Used:** ELF (General-Purpose LLM), AIDE (Security-Specialized Agent Model)
- **Date:** December 2026

## Executive Summary

Examined the core mechanics of Large Language Models (LLMs), focusing on sequential next-token probability prediction and how datasets shape model outputs. Evaluated both offensive and defensive security implications in Wareville by comparing a generalized conversational model (ELF) against a security-tuned assistant (AIDE) designed to flag suspicious phishing communications.

## Indicators of Compromise (IoCs) & Artifacts

- **Offensive AI Risk Vector:** Automated generation of tailored spear-phishing lures synthesized from exposed employee datasets
- **Defensive AI Capability:** Automated triage and anomaly highlighting of incoming emails using specialized security model instructions
- **Model Behavioral Baseline:** Differences in context adherence, domain precision, and hallucination resistance between general-purpose (`ELF`) and security-scoped (`AIDE`) models

## Investigation & Methodology

1. **Token Prediction & Model Mechanics:** Analyzed how LLMs process input context and generate responses sequentially one token at a time using statistical probability distributions, similar to advanced predictive text.
2. **Dual-Use Threat Modeling:** Mapped how adversaries feed OSINT and leaked profile datasets into LLMs to scale convincing spear-phishing campaigns, while Blue Teams leverage the same summarization and pattern-matching capabilities to triage inbound mail queues.
3. **Comparative Model Testing (ELF vs. AIDE):** Interacted with two distinct lab models to evaluate security task performance, contrasting ELF's broad, generalized responses against AIDE's specialized security-analyst framing for identifying phishing indicators.

## Remediation & Defensive Takeaway

- **Human-in-the-Loop Verification:** Treat security-focused LLM agents like AIDE as tier-1 triage accelerators rather than autonomous decision-makers, requiring analyst verification before blocking business traffic or triggering containment.
- **Data Loss Prevention (DLP) on AI Prompts:** Prevent employees and analysts from pasting sensitive internal logs, credentials, or PII into external, unapproved general-purpose LLMs where prompts may be logged or used for training.
- **System Prompt & Guardrail Hardening:** Isolate untrusted external content (such as raw email bodies) from system instructions when deploying AI triage tools to mitigate indirect prompt injection attacks.
