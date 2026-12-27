# Threat Intel Field Brief: Sunday 27 December 2026

_TLP:CLEAR · generated 11:53 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: The Standard Club listed by qilin ransomware (priority 66).
- 6 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 1 UK organisations named on ransomware leak sites (sectors: Financial Services).
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [The Standard Club listed by qilin ransomware](https://www.ransomware.live/id/VGhlIFN0YW5kYXJkIENsdWJAcWlsaW4=)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Financial Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [CVE-2026-125615: Six Apart Movable Type OS Command Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-125615)
**Priority 51** · CISA KEV · KEV · EPSS 82% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [CVE-2026-138442: ServiceNow AI Platform Unsafe Reflection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-138442)
**Priority 36** · CISA KEV · KEV · EPSS 3% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-25): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [CVE-2026-156442: Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-156442)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-156441: Quantum CatDV Server Missing Authentication for Critical Function Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-156441)
**Priority 35** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-144980: Six Apart Movable Type Observable Discrepancy Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-144980)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-145459: Apple iOS and iPadOS SQL Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145459)
**Priority 35** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-25): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [Coinbase confirms Christmas Day exploit after $80 million in crypto withdrawals](https://www.bleepingcomputer.com/news/security/coinbase-confirms-christmas-day-exploit-after-80-million-in-crypto-withdrawals/)
**Priority 20** · BleepingComputer · _Exploited vuln, Finance_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** Treat as patch-now: check the CISA KEV due date and the EPSS score. Search client external attack surface for the affected product and version.

**Enrich next:** Sector (Finance) → tag every client in that sector and send them a short heads-up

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

### Lesson 361: Evaluating feeds

Not every feed is worth ingesting. Judge feeds on: relevance (does it cover threats to your clients?), timeliness, accuracy (false positive rate), completeness (context included?), and uniqueness (does it overlap with what you already have?).

> **Think of it like this:** Choosing newspapers: some are fast but wrong, some are slow but careful, some just copy each other.

**UK angle:** Check how much of a feed is UK-relevant. A feed with lots of US-only activity may be noise for UK clients.

**Enrichment tip:** Use the Source health table at the bottom of this dashboard and track which feeds produce stories you actually forward to clients.

**Try it today:** Look at today's Source health table. Which feed gave the most UK-relevant items?

**Quiz:** Name three criteria for evaluating a threat feed.  
_Answer:_ Any three of: relevance, timeliness, accuracy, completeness, uniqueness.

**Word of the day: APT** · Advanced Persistent Threat. A skilled, patient, usually government-backed hacking group.

### Review (spaced repetition)

- **Strategic, operational, tactical, technical** (1d ago): Which level of intel is a list of malicious IPs? _Answer: Technical._
- **Typosquatting and brand monitoring** (3d ago): Why does an MX record on a lookalike domain matter? _Answer: It means the domain can handle email, so it can be used for phishing or invoice fraud._
- **UK GDPR, the ICO and the 72-hour rule** (7d ago): How long does a UK organisation have to report a qualifying personal data breach to the ICO? _Answer: 72 hours from becoming aware of it._

### Enrichment drill: The Standard Club listed by qilin ransomware

1. Search Companies House for 'The Standard Club'. Note its SIC code, size and registered region.
2. Look up qilin on ransomware.live. How many UK victims has it listed this year?
3. Search 'qilin initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
