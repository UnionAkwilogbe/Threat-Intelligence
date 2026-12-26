# Threat Intel Field Brief: Saturday 26 December 2026

_TLP:CLEAR · generated 11:46 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: CVE-2026-125615: Six Apart Movable Type OS Command Injection Vulnerability (priority 51).
- 6 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [CVE-2026-125615: Six Apart Movable Type OS Command Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-125615)
**Priority 51** · CISA KEV · KEV · EPSS 82% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [CVE-2026-138442: ServiceNow AI Platform Unsafe Reflection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-138442)
**Priority 36** · CISA KEV · KEV · EPSS 3% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-25): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [CVE-2026-156442: Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-156442)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [CVE-2026-156441: Quantum CatDV Server Missing Authentication for Critical Function Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-156441)
**Priority 35** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-144980: Six Apart Movable Type Observable Discrepancy Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-144980)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-145459: Apple iOS and iPadOS SQL Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145459)
**Priority 35** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-25): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-160131: @smenikdov/libreoffice-convert before 1.0.6 contains an OS command injection vulnerability in convertWordFiles() that allows attackers to…](https://nvd.nist.gov/vuln/detail/CVE-2026-160131)
**Priority 23** · NVD

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-160093: OpenSign before 3.3.1 contains a missing authorization vulnerability in the Parse class defaultdata_Otp that allows unauthenticated…](https://nvd.nist.gov/vuln/detail/CVE-2026-160093)
**Priority 21** · NVD · _Identity / MFA_

**In plain English:** Attacks on logins: fooling the help desk, stealing session cookies, or MFA fatigue.

**Do this:** Check clients' help desk identity checks for password and MFA resets. Look for sign-ins from new devices or countries in identity logs.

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

### Lesson 360: Strategic, operational, tactical, technical

Strategic intel is for leaders: trends and risk ('ransomware against UK retail is rising'). Operational is about specific campaigns and actors. Tactical covers TTPs for defenders. Technical is the raw IOCs for tools.

> **Think of it like this:** Planning a trip: the country's safety (strategic), a planned strike on travel day (operational), which neighbourhoods to avoid (tactical), the exact address of a pickpocket gang (technical).

**UK angle:** A UK SME board needs strategic plus one action. Their MSP needs tactical and technical. Same enrichment, different packaging.

**Enrichment tip:** Tag each output with its level and audience so the right people get the right version.

**Try it today:** Rewrite one story from today's brief at the strategic level for a board.

**Quiz:** Which level of intel is a list of malicious IPs?  
_Answer:_ Technical.

**Word of the day: Admiralty Code** · A grading system for intel: source reliability (A-F) plus information credibility (1-6).

### Review (spaced repetition)

- **Writing for clients: BLUF** (1d ago): What does BLUF stand for? _Answer: Bottom Line Up Front._
- **Help desk social engineering** (3d ago): What does the attacker usually ask the help desk for? _Answer: A password reset or to register a new MFA device._
- **Cyber Essentials** (7d ago): Name the five Cyber Essentials controls. _Answer: Firewalls, secure configuration, user access control, malware protection, security update management._

### Enrichment drill: CVE-2026-125615: Six Apart Movable Type OS Command Injection Vulnerability

1. Open nvd.nist.gov/vuln/detail/CVE-2026-125615. Note the CVSS score and affected product.
2. Check CVE-2026-125615 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
