---
type: index
title: Verification Status
description: "Per-SOP verification record for the Intel Codex vault: source-check counts, oldest check, and review age for all 42 procedures."
generated: 2026-12-01
generator: tools/build-vault-state.sh
tags:
  - index
  - verification
---

# Verification Status

> **Generated file. Do not edit directly.** Re-run `./tools/build-vault-state.sh`.

Every SOP in this vault carries inline `[verify YYYY-MM-DD]` markers. One marker
is one claim — a command flag, a statute reference, a vendor behaviour, a tool
default — checked against its primary source on that date.

This page publishes that record so the age of a procedure is visible without
having to take the page's word for it. Read it for what it is: **it reports when
claims were last checked against sources, not that a procedure was executed end
to end in a lab.** No SOP here is labelled field-tested, because none of them has
the evidence that label would require.

Claims are re-checked on a **yearly cadence**. A SOP reads `current` until
335 days, `due soon` in the month before the cadence expires, and
`overdue` past 365. Age is measured from the **oldest** marker in the
file, so a SOP is only as fresh as its stalest claim.

## Summary

| State | SOPs |
|-------|------|
| current (≤ 335 days) | 42 |
| due soon (336–365 days) | 0 |
| overdue (> 365 days) | 0 |
| no source checks recorded | 0 |
| **Total** | **42** |

## Investigations / Platforms

| SOP | File | Updated | Checks | Oldest check | Age (days) | State |
|-----|------|---------|-------:|--------------|-----------:|-------|
| Bluesky SOP | [[sop-platform-bluesky]] | 2026-10-18 | 56 | 2026-10-18 | 44 | current |
| Discord SOP | [[sop-platform-discord]] | 2026-10-29 | 103 | 2026-10-18 | 44 | current |
| Instagram SOP | [[sop-platform-instagram]] | 2026-10-18 | 38 | 2026-10-18 | 44 | current |
| LinkedIn SOP | [[sop-platform-linkedin]] | 2026-10-18 | 61 | 2026-10-18 | 44 | current |
| Reddit SOP | [[sop-platform-reddit]] | 2026-10-29 | 46 | 2026-10-18 | 44 | current |
| Telegram SOP | [[sop-platform-telegram]] | 2026-10-18 | 33 | 2026-10-18 | 44 | current |
| TikTok SOP | [[sop-platform-tiktok]] | 2026-10-18 | 39 | 2026-10-18 | 44 | current |
| Twitter/X SOP | [[sop-platform-twitter-x]] | 2026-10-29 | 56 | 2026-10-18 | 44 | current |

## Investigations / Techniques

| SOP | File | Updated | Checks | Oldest check | Age (days) | State |
|-----|------|---------|-------:|--------------|-----------:|-------|
| Blockchain Investigation | [[sop-blockchain-investigation]] | 2026-10-29 | 160 | 2026-10-29 | 33 | current |
| OSINT Collection Log & Chain of Custody | [[sop-collection-log]] | 2026-10-29 | 86 | 2026-10-29 | 33 | current |
| Darkweb Investigation | [[sop-darkweb-investigation]] | 2026-10-29 | 132 | 2026-10-29 | 33 | current |
| Entity Dossier Guide | [[sop-entity-dossier]] | 2026-11-09 | 59 | 2026-10-18 | 44 | current |
| Financial Crime & AML OSINT | [[sop-financial-aml-osint]] | 2026-11-09 | 52 | 2026-10-29 | 33 | current |
| Image & Video OSINT | [[sop-image-video-osint]] | 2026-10-29 | 145 | 2026-10-29 | 33 | current |
| Legal, Ethics & Data Governance for OSINT | [[sop-legal-ethics]] | 2026-11-08 | 154 | 2026-10-25 | 37 | current |
| Mixer & Privacy-Pool Tracing | [[sop-mixer-tracing]] | 2026-10-29 | 139 | 2026-10-29 | 33 | current |
| OPSEC Planning for OSINT Investigations | [[sop-opsec-plan]] | 2026-10-29 | 187 | 2026-10-25 | 37 | current |
| Reporting, Packaging & Disclosure | [[sop-reporting-packaging-disclosure]] | 2026-10-29 | 47 | 2026-10-18 | 44 | current |
| Sensitive Crime Intake & Escalation | [[sop-sensitive-crime-intake-escalation]] | 2026-10-29 | 128 | 2026-10-29 | 33 | current |
| Web, DNS & WHOIS OSINT | [[sop-web-dns-whois-osint]] | 2026-10-29 | 97 | 2026-10-29 | 33 | current |

## Security / Analysis

| SOP | File | Updated | Checks | Oldest check | Age (days) | State |
|-----|------|---------|-------:|--------------|-----------:|-------|
| AI Vulnerability & Evasion Testing — Field Guide | [[sop-ai-vulnerability-evasion-guide]] | 2026-11-06 | 1 | 2026-11-06 | 25 | current |
| AI/ML Vulnerability & Evasion Testing SOP | [[sop-ai-vulnerability-evasion]] | 2026-11-06 | 87 | 2026-11-04 | 27 | current |
| Cloud Forensics SOP | [[sop-cloud-forensics]] | 2026-10-30 | 261 | 2026-10-30 | 32 | current |
| Cryptography Analysis SOP | [[sop-cryptography-analysis]] | 2026-12-01 | 21 | 2026-11-02 | 29 | current |
| Email & BEC Forensics SOP | [[sop-email-bec-forensics]] | 2026-10-30 | 136 | 2026-10-29 | 33 | current |
| Digital Forensics Investigation SOP | [[sop-forensics-investigation]] | 2026-12-01 | 212 | 2026-10-29 | 33 | current |
| Hash Generation Methods for Evidence Integrity | [[sop-hash-generation-methods]] | 2026-10-30 | 58 | 2026-10-30 | 32 | current |
| Malware Analysis SOP | [[sop-malware-analysis]] | 2026-10-18 | 200 | 2026-10-18 | 44 | current |
| Reverse Engineering | [[sop-reverse-engineering]] | 2026-12-01 | 48 | 2026-10-30 | 32 | current |
| SaaS Log Forensics SOP | [[sop-saas-log-forensics]] | 2026-10-30 | 338 | 2026-10-30 | 32 | current |
| Smart Contract Audit SOP | [[sop-smart-contract-audit]] | 2026-11-04 | 30 | 2026-11-04 | 27 | current |

## Security / Pentesting

| SOP | File | Updated | Checks | Oldest check | Age (days) | State |
|-----|------|---------|-------:|--------------|-----------:|-------|
| Active Directory Pentesting SOP (Authorized) | [[sop-ad-pentest]] | 2026-11-05 | 38 | 2026-11-05 | 26 | current |
| Bug Bounty Methodology SOP | [[sop-bug-bounty]] | 2026-11-08 | 139 | 2026-11-08 | 23 | current |
| Cloud Pentesting SOP (Authorized) | [[sop-cloud-pentest]] | 2026-11-07 | 195 | 2026-11-07 | 24 | current |
| Container & Kubernetes Pentesting SOP (Authorized) | [[sop-container-k8s-pentest]] | 2026-11-07 | 132 | 2026-11-07 | 24 | current |
| Detection & Evasion Testing SOP (Purple Team) | [[sop-detection-evasion-testing]] | 2026-10-18 | 67 | 2026-10-18 | 44 | current |
| Firmware Reverse Engineering | [[sop-firmware-reverse-engineering]] | 2026-04-26 | 39 | 2026-04-26 | 219 | current |
| Linux Pentesting SOP (Authorized) | [[sop-linux-pentest]] | 2026-11-05 | 69 | 2026-11-05 | 26 | current |
| Mobile Security (iOS & Android) | [[sop-mobile-security]] | 2026-11-08 | 134 | 2026-11-08 | 23 | current |
| Vulnerability Research SOP | [[sop-vulnerability-research]] | 2026-10-31 | 85 | 2026-10-31 | 31 | current |
| Web Application Security Testing SOP | [[sop-web-application-security]] | 2026-12-01 | 11 | 2026-04-25 | 220 | current |
| Wireless & RF Pentesting (Authorized) | [[sop-wireless-rf-pentest]] | 2026-11-07 | 140 | 2026-11-07 | 24 | current |

---

**Generated:** 2026-12-01
