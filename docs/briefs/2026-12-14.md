# Threat Intel Field Brief: Monday 14 December 2026

_TLP:CLEAR · generated 12:12 UK time · last 72 hours_

## Your morning in 30 seconds

- Read first: Etherscan Says Attackers Exploited ASP.NET and IIS Flaws to Breach Some Servers (priority 73).
- 11 vulnerabilities added to CISA KEV this week, 1 linked to ransomware. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Professional Services, Retail & E-Commerce).
- 5 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Etherscan Says Attackers Exploited ASP.NET and IIS Flaws to Breach Some Servers](https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html)
**Priority 73** · The Hacker News · KEV · EPSS 100% · _Data breach, Exploited vuln_

**In plain English:** Private data got out. Stolen data is later reused for scams and account takeover.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Check if client staff email domains appear in the leak (Have I Been Pwned domain search).

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [Directions Group listed by interlock ransomware](https://www.ransomware.live/id/RGlyZWN0aW9ucyBHcm91cEBpbnRlcmxvY2s=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [Trident Wines listed by Dark Project ransomware](https://www.ransomware.live/id/VHJpZGVudCBXaW5lc0BEYXJrIFByb2plY3Q=)
**Priority 56** · ransomware.live · UK relevant · _Ransomware, Finance, Retail & E-Commerce_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [contractlandstaff listed by iah6477 ransomware](https://www.ransomware.live/id/Y29udHJhY3RsYW5kc3RhZmZAaWFoNjQ3Nw==)
**Priority 56** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 5. [Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html)
**Priority 54** · The Hacker News · KEV · EPSS 4% · _Exploited vuln, Malware_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-105519: Microsoft Windows Improper Resolution of Path Equivalence Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)
**Priority 46** · CISA KEV · KEV · EPSS 55% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-13): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [UK blames Russia’s FSB for cyberattack on energy sector, sanctions spy unit](https://therecord.media/uk-blames-fsb-for-energy-cyberattack)
**Priority 41** · The Record · UK relevant · _Nation-state / APT, Energy / Utilities_

**In plain English:** Government-backed hackers, usually after secrets, access, or disruption rather than quick cash.

**Do this:** Map the reported techniques to MITRE ATT&CK and check client detections cover them. Check if the NCSC has issued a joint advisory with indicators to hunt for.

**Enrich next:** Sector (Energy / Utilities) → tag every client in that sector and send them a short heads-up

### 8. [UK Holds Largest Ever Cyber-Attack Exercise](https://www.infosecurity-magazine.com/news/uk-holds-largest-ever-cyberattack/)
**Priority 38** · Infosecurity Magazine · UK relevant

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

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

### Lesson 348: The Cyber Kill Chain

Lockheed Martin's Kill Chain splits an attack into seven stages: Reconnaissance, Weaponisation, Delivery, Exploitation, Installation, Command and Control, Actions on Objectives. Stopping any stage breaks the chain.

> **Think of it like this:** Planning a burglary: case the house, get tools, approach, break the lock, move in, keep contact with the getaway driver, steal.

**UK angle:** Great for explaining to UK client boards why a phishing email (Delivery) matters even if nobody clicked: it is a stage you already stopped.

**Enrichment tip:** Tag each IOC with its kill chain stage. A C2 IP is stage 6, so a hit on it means the attacker is already inside.

**Try it today:** Place today's top story onto the kill chain. Which stage does it describe?

**Quiz:** Which stage is a C2 (command and control) server?  
_Answer:_ Stage 6, Command and Control.

**Word of the day: PIR** · Priority Intelligence Requirement. One of the key questions a client needs answered.

### Review (spaced repetition)

- **The Diamond Model** (1d ago): Name the four corners of the Diamond Model. _Answer: Adversary, Capability, Infrastructure, Victim._
- **IOC vs IOA vs TTP** (3d ago): Is 'a new admin account created at 3am followed by backup deletion' an IOC or an IOA? _Answer: An IOA. It is suspicious behaviour, not a static artefact._
- **Companies House as an enrichment source** (7d ago): What does a SIC code tell you about a company? _Answer: Its industry or type of business activity._

### Enrichment drill: Etherscan Says Attackers Exploited ASP.NET and IIS Flaws to Breach Some Servers

1. Open nvd.nist.gov/vuln/detail/CVE-2026-142748. Note the CVSS score and affected product.
2. Check CVE-2026-142748 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
