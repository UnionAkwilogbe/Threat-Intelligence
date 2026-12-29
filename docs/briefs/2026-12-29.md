# Threat Intel Field Brief: Tuesday 29 December 2026

_TLP:CLEAR · generated 10:40 UK time · last 130 hours_

## Your morning in 30 seconds

- Read first: Circle Health Group listed by Wasp ransomware (priority 65).
- 7 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Financial Services, Healthcare, Hospitality).
- 2 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Circle Health Group listed by Wasp ransomware](https://www.ransomware.live/id/Q2lyY2xlIEhlYWx0aCBHcm91cEBXYXNw)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Health / NHS, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Bedford Swan Hotel and Thermal Spa listed by rhysida ransomware](https://www.ransomware.live/id/QmVkZm9yZCBTd2FuIEhvdGVsIGFuZCBUaGVybWFsIFNwYUByaHlzaWRh)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Hospitality_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [The Standard Club listed by qilin ransomware](https://www.ransomware.live/id/VGhlIFN0YW5kYXJkIENsdWJAcWlsaW4=)
**Priority 56** · ransomware.live · UK relevant · _Ransomware, Financial Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [CVE-2026-125615: Six Apart Movable Type OS Command Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-125615)
**Priority 51** · CISA KEV · KEV · EPSS 82% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-152654: SonicWall SMA1000 Appliances Authentication Bypass Using an Alternate Path or Channel Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-152654)
**Priority 40** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-31): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-139968: Six Apart Movable Type Code Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-139968)
**Priority 40** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-31): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-155261: Rocket Software Rocket Terminal Emulator Missing Authentication for Critical Function Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-155261)
**Priority 40** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-31): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [Hackers Exploit Two Quantum CatDV Zero-Days to Create Admin Accounts and Write Files](https://thehackernews.com/2026/12/hackers-exploit-two-quantum-catdv-zero.html)
**Priority 39** · The Hacker News · KEV · EPSS 3% · _Zero-day, Exploited vuln_

**In plain English:** A bug attackers found before the vendor could fix it, so there may be no patch yet.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Find out which clients run the product (asset inventory or Shodan/Censys search).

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

### Lesson 363: Critical national infrastructure and NIS

CNI covers services the UK depends on: energy, water, transport, health, telecoms, finance, government and more. The NIS Regulations 2018 set security duties for operators of essential services and some digital providers, and many are assessed against the NCSC Cyber Assessment Framework (CAF). The Cyber Security and Resilience Bill is set to widen these rules, so check its current status.

> **Think of it like this:** The load-bearing walls of the country. Everything else leans on them.

**UK angle:** If a client is a CNI operator or supplies one, nation-state and OT (operational technology) stories get a much higher priority.

**Enrichment tip:** Tag clients with 'CNI' and 'NIS regulated' flags. Boost Nation-state / APT and OT stories for those clients.

**Try it today:** Find the CAF on the NCSC website and read the four objectives (A to D).

**Quiz:** What is the NCSC framework used to assess many NIS-regulated organisations?  
_Answer:_ The Cyber Assessment Framework (CAF).

**Word of the day: ATT&CK** · MITRE's free catalogue of attacker tactics and techniques, each with an ID such as T1566.

### Review (spaced repetition)

- **Building a UK relevance score** (1d ago): Why should a relevance score be explainable? _Answer: So analysts and clients can trust it, challenge it and tune it._
- **Strategic, operational, tactical, technical** (3d ago): Which level of intel is a list of malicious IPs? _Answer: Technical._
- **Infostealers and stolen sessions** (7d ago): Why can a stolen session cookie bypass MFA? _Answer: It proves a login that already passed MFA, so the attacker does not have to log in again._

### Enrichment drill: Circle Health Group listed by Wasp ransomware

1. Search Companies House for 'Circle Health Group'. Note its SIC code, size and registered region.
2. Look up Wasp on ransomware.live. How many UK victims has it listed this year?
3. Search 'Wasp initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
