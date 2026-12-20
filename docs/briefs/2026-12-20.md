# Threat Intel Field Brief: Sunday 20 December 2026

_TLP:CLEAR · generated 10:55 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Savills PLC listed by metaencryptor ransomware (priority 66).
- 37 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 1 UK organisations named on ransomware leak sites (sectors: Professional Services).
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Savills PLC listed by metaencryptor ransomware](https://www.ransomware.live/id/U2F2aWxscyBQTENAbWV0YWVuY3J5cHRvcg==)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Finance, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [CVE-2025-29927: Vercel Next.js Improper Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-29927)
**Priority 55** · CISA KEV · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [CVE-2025-4123: Grafana Cross-Site Scripting and Open Redirect Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-4123)
**Priority 55** · CISA KEV · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [CVE-2022-0342: Zyxel Multiple Firewalls Improper Authentication Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2022-0342)
**Priority 55** · CISA KEV · KEV · EPSS 100% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-123903: Broadcom VMware vCenter Server Improper Authentication Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-123903)
**Priority 52** · CISA KEV · KEV · EPSS 86% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-18): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-145705: Microsoft Windows Out-of-bounds Read Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145705)
**Priority 51** · CISA KEV · KEV · EPSS 81% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-142383: Fortinet FortiWeb Path Traversal Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-142383)
**Priority 50** · CISA KEV · KEV · EPSS 76% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2023-45648: Apache Tomcat Improper Input Validation Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2023-45648)
**Priority 41** · CISA KEV · KEV · EPSS 28% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

## Client request RFI-002: PHP2Shell: critical PHP flaws (CVE-2026-109618, CVE-2026-109619) (Client B)

**Status:** In progress, re-checked today.

**Bottom line:** Two critical PHP bugs let an unauthenticated attacker run code on a web server. They are now confirmed exploited and on CISA's Known Exploited Vulnerabilities list (added 26 October). Patch every internet-facing PHP system now, then check it was not compromised from 17 October onwards.

- On CISA KEV today: CVE-2026-109618, CVE-2026-109619, CVE-2026-123039, CVE-2026-46300
- Matching stories today: 0
- New CVEs not yet covered: none
- Indicator feeds unavailable today

## Client request RFI-001: Okta vulnerabilities (Client A)

**Status:** In progress, re-checked today.

**Bottom line:** No Okta or Auth0 vulnerability is known to be exploited. The real risk to Okta customers is social engineering: phone-call phishing (vishing) that tricks staff or the help desk into handing over sign-ins and MFA.

- On CISA KEV today: none
- Matching stories today: 0
- New CVEs not yet covered: none
- Indicator feeds unavailable today

## Daily knowledge pack

### Lesson 354: UK GDPR, the ICO and the 72-hour rule

UK GDPR and the Data Protection Act 2018 govern personal data in the UK. The Information Commissioner's Office (ICO) is the regulator. A personal data breach that poses a risk to people must be reported to the ICO within 72 hours of becoming aware of it.

> **Think of it like this:** Like reporting a car accident to your insurer: there is a deadline, and missing it makes things worse.

**UK angle:** When a UK breach hits the news, the regulatory angle (ICO report, possible fine) is often what gets a client's leadership to pay attention.

**Enrichment tip:** For breach stories, add a 'regulatory' field: ICO, FCA (finance), Ofcom (telecoms), NIS regulator (critical services). That shows clients who they might answer to.

**Try it today:** Look at the ICO news feed in today's brief. Is there an enforcement action? What went wrong?

**Quiz:** How long does a UK organisation have to report a qualifying personal data breach to the ICO?  
_Answer:_ 72 hours from becoming aware of it.

**Word of the day: STIX** · Structured Threat Information eXpression. A standard JSON format for sharing threat intel.

### Review (spaced repetition)

- **Cyber Essentials** (1d ago): Name the five Cyber Essentials controls. _Answer: Firewalls, secure configuration, user access control, malware protection, security update management._
- **False positives and allowlists** (3d ago): What is a MISP warninglist for? _Answer: Flagging indicators that are probably false positives, such as well-known legitimate services._
- **The Diamond Model** (7d ago): Name the four corners of the Diamond Model. _Answer: Adversary, Capability, Infrastructure, Victim._

### Enrichment drill: Savills PLC listed by metaencryptor ransomware

1. Search Companies House for 'Savills PLC'. Note its SIC code, size and registered region.
2. Look up metaencryptor on ransomware.live. How many UK victims has it listed this year?
3. Search 'metaencryptor initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 13/17 (failed: ICO enforcement (UK regulator), The Register Security, URLhaus, ThreatFox)
