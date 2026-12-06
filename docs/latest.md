# Threat Intel Field Brief: Sunday 06 December 2026

_TLP:CLEAR · generated 14:30 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Duckor Metzger & Wynne listed by qilin ransomware (priority 71).
- 6 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 2 UK organisations named on ransomware leak sites (sectors: Manufacturing, Professional Services).
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Duckor Metzger & Wynne listed by qilin ransomware](https://www.ransomware.live/id/RHVja29yIE1ldHpnZXIgJiBXeW5uZUBxaWxpbg==)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [NCM Engineering listed by qilin ransomware](https://www.ransomware.live/id/TkNNIEVuZ2luZWVyaW5nQHFpbGlu)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Manufacturing_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [CVE-2026-61500: Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-61500)
**Priority 46** · CISA KEV · KEV · EPSS 55% · _Exploited vuln, Finance_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-03): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html)
**Priority 43** · The Hacker News · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-139934: Microsoft Azure API Management Incorrect Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-139934)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-07): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-80326: Ping Identity PingIDM Improper Preservation of Permissions Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-80326)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-07): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-87887: Acronis Acronis Backup Incorrect Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-87887)
**Priority 35** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-17): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-125160: TYPO3 CMS Information Disclosure Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-125160)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-14): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 340: Priority Intelligence Requirements (PIRs)

PIRs are the handful of questions a client most needs answered, written down and agreed. Example: 'Is any ransomware group targeting UK law firms using our VPN vendor?' Every feed and enrichment step should serve at least one PIR.

> **Think of it like this:** A shopping list. Without one you come home with 40 things and forget the milk.

**UK angle:** Tie PIRs to UK specifics: the client's sector, their regulator (FCA, ICO, Ofcom, Ofgem), their key suppliers, and their main technology.

**Enrichment tip:** Store PIRs per client as keywords (sector, vendors, brands). Then auto-tag every incoming story against them. This dashboard's sector tags are a first step.

**Try it today:** Write three PIRs for one real or imagined UK client.

**Quiz:** Why do PIRs make enrichment faster?  
_Answer:_ They tell you which context matters, so you only enrich what answers the client's questions.

**Word of the day: Infostealer** · Malware that steals saved passwords, cookies and session tokens from a computer.

### Review (spaced repetition)

- **The intelligence cycle** (1d ago): Which two stages of the cycle are most often skipped? _Answer: Direction (setting requirements) and Feedback._
- **Traffic Light Protocol (TLP 2.0)** (3d ago): Which TLP label means 'share with anyone, publicly'? _Answer: TLP:CLEAR._
- **CVSS vs EPSS vs KEV** (7d ago): Which of the three tells you a vulnerability is already being used in real attacks? _Answer: KEV. CVSS is severity and EPSS is predicted likelihood._

### Enrichment drill: Duckor Metzger & Wynne listed by qilin ransomware

1. Search Companies House for 'Duckor Metzger & Wynne'. Note its SIC code, size and registered region.
2. Look up qilin on ransomware.live. How many UK victims has it listed this year?
3. Search 'qilin initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
