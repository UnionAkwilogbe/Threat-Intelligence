# Threat Intel Field Brief: Monday 14 December 2026

_TLP:CLEAR · generated 22:54 UK time · last 72 hours_

## Your morning in 30 seconds

- Read first: IPLOCA listed by akira ransomware (priority 71).
- 11 vulnerabilities added to CISA KEV this week, 1 linked to ransomware. Check clients run none of them.
- 2 UK organisations named on ransomware leak sites (sectors: Professional Services, Technology).
- 6 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [IPLOCA listed by akira ransomware](https://www.ransomware.live/id/SVBMT0NBQGFraXJh)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Finance, Technology_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Etherscan Says Attackers Exploited ASP.NET and IIS Flaws to Breach Some Servers](https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html)
**Priority 68** · The Hacker News · KEV · EPSS 100% · _Data breach, Exploited vuln_

**In plain English:** Private data got out. Stolen data is later reused for scams and account takeover.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Check if client staff email domains appear in the leak (Have I Been Pwned domain search).

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [UK Blames Russia's FSB For June Cyber-Attack on Energy Sector](https://www.infosecurity-magazine.com/news/uk-fsb-centre-16-energy-cyber/)
**Priority 58** · Infosecurity Magazine · UK relevant · _Nation-state / APT, Energy / Utilities_

**In plain English:** Government-backed hackers, usually after secrets, access, or disruption rather than quick cash.

**Do this:** Map the reported techniques to MITRE ATT&CK and check client detections cover them. Check if the NCSC has issued a joint advisory with indicators to hunt for.

**Enrich next:** Sector (Energy / Utilities) → tag every client in that sector and send them a short heads-up

### 4. [Directions Group listed by interlock ransomware](https://www.ransomware.live/id/RGlyZWN0aW9ucyBHcm91cEBpbnRlcmxvY2s=)
**Priority 56** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 5. [Attackers Exploit Critical Vite Bug to Plant Backdoor Targeting Claude Code and Codex](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html)
**Priority 52** · The Hacker News · KEV · EPSS 4% · _Exploited vuln, Malware_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [Russia accused of cyber attack on UK energy sector](https://www.computerweekly.com/news/366655771/Russia-accused-of-cyber-attack-on-UK-energy-sector)
**Priority 48** · Computer Weekly Security · UK relevant · _Nation-state / APT, Energy / Utilities_

**In plain English:** Government-backed hackers, usually after secrets, access, or disruption rather than quick cash.

**Do this:** Map the reported techniques to MITRE ATT&CK and check client detections cover them. Check if the NCSC has issued a joint advisory with indicators to hunt for.

**Enrich next:** Sector (Energy / Utilities) → tag every client in that sector and send them a short heads-up

### 7. [UK police support Akira ransomware takedown](https://www.computerweekly.com/news/366655935/UK-police-support-Akira-ransomware-takedown)
**Priority 48** · Computer Weekly Security · UK relevant · _Ransomware, Public sector, Legal_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Sector (Public sector, Legal) → tag every client in that sector and send them a short heads-up

### 8. [UK nuclear fusion agency pulls plug on Microsoft services after cyberattack](https://www.theregister.com/cyber-crime/2026/12/14/uk-nuclear-fusion-agency-pulls-plug-on-microsoft-services-after-cyberattack/5316366)
**Priority 48** · The Register Security · UK relevant · _Data breach, Energy / Utilities_

**In plain English:** Private data got out. Stolen data is later reused for scams and account takeover.

**Do this:** Check if client staff email domains appear in the leak (Have I Been Pwned domain search). Note the UK GDPR angle: serious breaches must be reported to the ICO within 72 hours.

**Enrich next:** Sector (Energy / Utilities) → tag every client in that sector and send them a short heads-up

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

### Enrichment drill: IPLOCA listed by akira ransomware

1. Search Companies House for 'IPLOCA'. Note its SIC code, size and registered region.
2. Look up akira on ransomware.live. How many UK victims has it listed this year?
3. Search 'akira initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
