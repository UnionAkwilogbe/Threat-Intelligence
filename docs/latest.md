# Threat Intel Field Brief: Friday 11 December 2026

_TLP:CLEAR · generated 10:34 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Fnatic listed by TheCabal ransomware (priority 71).
- 11 vulnerabilities added to CISA KEV this week, 1 linked to ransomware. Check clients run none of them.
- 4 UK organisations named on ransomware leak sites (sectors: Professional Services, Retail & E-Commerce, Technology, Transportation).
- 1 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Fnatic listed by TheCabal ransomware](https://www.ransomware.live/id/Rm5hdGljQFRoZUNhYmFs)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Technology_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Critical ASP.NET NemesIIS Flaw Under Mass Exploitation, Impacting Over 2,200 Hosts](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html)
**Priority 71** · The Hacker News · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [Global Aviation Training Services (ATS) Limited listed by aurora ransomware](https://www.ransomware.live/id/R2xvYmFsIEF2aWF0aW9uIFRyYWluaW5nIFNlcnZpY2VzIChBVFMpIExpbWl0ZWRAYXVyb3Jh)
**Priority 70** · ransomware.live · UK relevant · _Ransomware, Education, Transport / Logistics_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [NemesIIS Update: What are our honeypots seeing so far (CVE-2026-142748), (Thu, Dec 10th)](https://isc.sans.edu/diary/rss/33600)
**Priority 65** · SANS Internet Storm Center · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [Muras Baker Jones Limited listed by spacebears ransomware](https://www.ransomware.live/id/TXVyYXMgQmFrZXIgSm9uZXMgTGltaXRlZEBzcGFjZWJlYXJz)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Finance, Retail & E-Commerce_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 6. [Regus listed by takahashi ransomware](https://www.ransomware.live/id/UmVndXNAdGFrYWhhc2hp)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 7. [Fortinet warns of critical FortiManager flaw exploited in attacks](https://www.bleepingcomputer.com/news/security/fortinet-warns-of-critical-fortimanager-flaw-exploited-in-attacks/)
**Priority 54** · BleepingComputer · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [Palo Alto Networks Warns of Exploited PAN-OS SAML Flaw That Can Disrupt Firewalls](https://thehackernews.com/2026/12/palo-alto-networks-warns-of-exploited.html)
**Priority 48** · The Hacker News · KEV · EPSS 0% · _Exploited vuln_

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

### Lesson 345: IOC vs IOA vs TTP

An IOC (indicator of compromise) is evidence something bad happened: a hash, IP or domain. An IOA (indicator of attack) is behaviour showing an attack in progress, like PowerShell downloading a file and disabling antivirus. TTPs are the attacker's habits described in general terms.

> **Think of it like this:** IOC = fingerprints left at the scene. IOA = someone seen trying door handles right now. TTP = 'this gang always comes in through the back garden'.

**UK angle:** Most free feeds give IOCs. Clients with a SIEM or EDR get more value if you translate IOCs into IOAs and detection ideas.

**Enrichment tip:** For every IOC batch, add one line: 'what behaviour would we see if this hit us?' That turns IOCs into IOAs.

**Try it today:** Take one malware family from today's ThreatFox list and search for its common behaviour.

**Quiz:** Is 'a new admin account created at 3am followed by backup deletion' an IOC or an IOA?  
_Answer:_ An IOA. It is suspicious behaviour, not a static artefact.

**Word of the day: MISP** · Free, open source platform for storing, enriching and sharing threat intel.

### Review (spaced repetition)

- **Passive DNS and certificate transparency** (1d ago): What is 'pivoting' in threat intel? _Answer: Using one known indicator to discover related indicators, for example from a domain to its IP to other domains on that IP._
- **IPs, ASNs and RIPE** (3d ago): Which regional registry covers UK IP addresses? _Answer: RIPE NCC._
- **The PHIA probability yardstick** (7d ago): Which yardstick term covers roughly 55-75%? _Answer: Likely (or probable)._

### Enrichment drill: Fnatic listed by TheCabal ransomware

1. Search Companies House for 'Fnatic'. Note its SIC code, size and registered region.
2. Look up TheCabal on ransomware.live. How many UK victims has it listed this year?
3. Search 'TheCabal initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
