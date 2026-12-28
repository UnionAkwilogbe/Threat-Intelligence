# Threat Intel Field Brief: Monday 28 December 2026

_TLP:CLEAR · generated 14:31 UK time · last 72 hours_

## Your morning in 30 seconds

- Read first: Circle Health Group listed by Wasp ransomware (priority 70).
- 6 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Financial Services, Healthcare, Hospitality).
- 1 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Circle Health Group listed by Wasp ransomware](https://www.ransomware.live/id/Q2lyY2xlIEhlYWx0aCBHcm91cEBXYXNw)
**Priority 70** · ransomware.live · UK relevant · _Ransomware, Health / NHS, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Bedford Swan Hotel and Thermal Spa listed by rhysida ransomware](https://www.ransomware.live/id/QmVkZm9yZCBTd2FuIEhvdGVsIGFuZCBUaGVybWFsIFNwYUByaHlzaWRh)
**Priority 70** · ransomware.live · UK relevant · _Ransomware, Hospitality_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [The Standard Club listed by qilin ransomware](https://www.ransomware.live/id/VGhlIFN0YW5kYXJkIENsdWJAcWlsaW4=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Financial Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [CVE-2026-125615: Six Apart Movable Type OS Command Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-125615)
**Priority 51** · CISA KEV · KEV · EPSS 82% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-138442: ServiceNow AI Platform Unsafe Reflection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-138442)
**Priority 36** · CISA KEV · KEV · EPSS 3% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-25): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-156442: Quantum CatDV Server Improper Neutralization of Special Elements used in an SQL Command Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-156442)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-156441: Quantum CatDV Server Missing Authentication for Critical Function Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-156441)
**Priority 35** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-144980: Six Apart Movable Type Observable Discrepancy Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-144980)
**Priority 35** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 362: Building a UK relevance score

A relevance score combines simple signals into one number so you know what to read first. This dashboard adds points for UK keywords, UK sources, KEV status, EPSS, severity, threat type, freshness and corroboration. Every point is explained in the 'why' line.

> **Think of it like this:** A credit score for news stories: many small signals turned into one number you can sort by.

**UK angle:** Tune the weights to your clients: a legal-sector client should boost 'law firm' and 'solicitor'; a council client should boost 'council' and 'public sector'.

**Enrichment tip:** Keep scoring explainable. If a client asks 'why is this top?', you should be able to point to each factor.

**Try it today:** Open ti/enrich.py and find UK_TERMS. Add one keyword that matters to your clients.

**Quiz:** Why should a relevance score be explainable?  
_Answer:_ So analysts and clients can trust it, challenge it and tune it.

**Word of the day: ASN** · Autonomous System Number. The ID of a network that owns a block of IP addresses, for example AS2856 (BT).

### Review (spaced repetition)

- **Evaluating feeds** (1d ago): Name three criteria for evaluating a threat feed. _Answer: Any three of: relevance, timeliness, accuracy, completeness, uniqueness._
- **Writing for clients: BLUF** (3d ago): What does BLUF stand for? _Answer: Bottom Line Up Front._
- **Where UK victims report things** (7d ago): Where do UK users forward suspicious emails? _Answer: report@phishing.gov.uk._

### Enrichment drill: Circle Health Group listed by Wasp ransomware

1. Search Companies House for 'Circle Health Group'. Note its SIC code, size and registered region.
2. Look up Wasp on ransomware.live. How many UK victims has it listed this year?
3. Search 'Wasp initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
