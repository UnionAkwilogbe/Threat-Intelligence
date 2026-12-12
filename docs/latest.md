# Threat Intel Field Brief: Saturday 12 December 2026

_TLP:CLEAR · generated 20:51 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Directions Group listed by interlock ransomware (priority 71).
- 12 vulnerabilities added to CISA KEV this week, 1 linked to ransomware. Check clients run none of them.
- 5 UK organisations named on ransomware leak sites (sectors: Healthcare, Professional Services, Retail & E-Commerce).
- 4 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Directions Group listed by interlock ransomware](https://www.ransomware.live/id/RGlyZWN0aW9ucyBHcm91cEBpbnRlcmxvY2s=)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [redbridgedta.com listed by Scarlettgroup ransomware](https://www.ransomware.live/id/cmVkYnJpZGdlZHRhLmNvbUBTY2FybGV0dGdyb3Vw)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Finance, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 3. [CVE-2026-142748: Microsoft .NET Framework Code Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
**Priority 65** · CISA KEV · KEV · EPSS 100% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-12): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [Trident Wines listed by Dark Project ransomware](https://www.ransomware.live/id/VHJpZGVudCBXaW5lc0BEYXJrIFByb2plY3Q=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Finance, Retail & E-Commerce_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 5. [Attention Plus Care listed by thegentlemen ransomware](https://www.ransomware.live/id/QXR0ZW50aW9uIFBsdXMgQ2FyZUB0aGVnZW50bGVtZW4=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Finance, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 6. [contractlandstaff listed by iah6477 ransomware](https://www.ransomware.live/id/Y29udHJhY3RsYW5kc3RhZmZAaWFoNjQ3Nw==)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 7. [CVE-2026-105519: Microsoft Windows Improper Resolution of Path Equivalence Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)
**Priority 46** · CISA KEV · KEV · EPSS 55% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-13): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [Hackers Exploit Critical Vite Flaw to Deploy Havoc via Shellcode Hidden in Battery Chemistry Data](https://thehackernews.com/2026/12/hackers-exploit-critical-vite-flaw-to.html)
**Priority 44** · The Hacker News · KEV · EPSS 5% · _Exploited vuln, Malware_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 346: MITRE ATT&CK in five minutes

ATT&CK is a free catalogue of attacker behaviour. Tactics are the attacker's goal (why), for example Initial Access. Techniques are how they achieve it, for example T1566 Phishing. Each technique has an ID, examples and detection advice.

> **Think of it like this:** A recipe book for attacks: tactics are chapters (starters, mains), techniques are individual recipes.

**UK angle:** NCSC and Five Eyes joint advisories list ATT&CK IDs. Mapping them to a client's detections shows gaps in language their technical team understands.

**Enrichment tip:** When a story has no ATT&CK IDs, add them yourself: phishing email = T1566, valid stolen accounts = T1078, ransomware encryption = T1486.

**Try it today:** Look up T1486 on attack.mitre.org and read the detection section.

**Quiz:** What is the difference between a tactic and a technique?  
_Answer:_ A tactic is the goal (why). A technique is the method used to reach it (how).

**Word of the day: Passive DNS** · A historical record of which domains pointed to which IP addresses over time.

### Review (spaced repetition)

- **IOC vs IOA vs TTP** (1d ago): Is 'a new admin account created at 3am followed by backup deletion' an IOC or an IOA? _Answer: An IOA. It is suspicious behaviour, not a static artefact._
- **.uk domains, Nominet and WHOIS** (3d ago): Why is domain age a useful enrichment field? _Answer: Newly registered domains are much more likely to be used for phishing or malware._
- **The intelligence cycle** (7d ago): Which two stages of the cycle are most often skipped? _Answer: Direction (setting requirements) and Feedback._

### Enrichment drill: Directions Group listed by interlock ransomware

1. Search Companies House for 'Directions Group'. Note its SIC code, size and registered region.
2. Look up interlock on ransomware.live. How many UK victims has it listed this year?
3. Search 'interlock initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
