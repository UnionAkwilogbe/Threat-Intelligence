# Threat Intel Field Brief: Friday 04 December 2026

_TLP:CLEAR · generated 10:11 UK time · last 48 hours_

## Your morning in 30 seconds

- Read first: cavsolutions.co.uk listed by m3rx ransomware (priority 75).
- 3 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 4 UK organisations named on ransomware leak sites (sectors: Healthcare, Manufacturing, Professional Services, Technology).
- 14 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [cavsolutions.co.uk listed by m3rx ransomware](https://www.ransomware.live/id/Y2F2c29sdXRpb25zLmNvLnVrQG0zcng=)
**Priority 75** · ransomware.live · UK relevant · _Ransomware, Education, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 2. [AstraZeneca PLC listed by Inception ransomware](https://www.ransomware.live/id/QXN0cmFaZW5lY2EgUExDQEluY2VwdGlvbg==)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Data breach, Health / NHS, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [Tactive Software Systems listed by Vexy Ransomware ransomware](https://www.ransomware.live/id/VGFjdGl2ZSBTb2Z0d2FyZSBTeXN0ZW1zQFZleHkgUmFuc29td2FyZQ==)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Finance, Technology_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [Wilson J A Display listed by qilin ransomware](https://www.ransomware.live/id/V2lsc29uIEogQSBEaXNwbGF5QHFpbGlu)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Manufacturing_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 5. [Hackers Target Acronis Backup Plugin for cPanel and WHM in Active Exploitation Campaign](https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html)
**Priority 53** · The Hacker News · KEV · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [Outsourced IT? Make Cyber Essentials easier](https://www.ncsc.gov.uk/blogs/outsourced-it-make-cyber-essentials-easier)
**Priority 46** · NCSC UK · UK relevant

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 7. [CVE-2026-61500: Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-61500)
**Priority 46** · CISA KEV · KEV · EPSS 55% · _Exploited vuln, Finance_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-03): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [UK tells public services to stop paying the ransomware racket](https://www.theregister.com/security/2026/12/03/uk-tells-public-services-to-stop-paying-the-ransomware-racket/5314266)
**Priority 43** · The Register Security · UK relevant · _Ransomware_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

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
- Matching stories today: 1
- New CVEs not yet covered: none
- Indicator feeds unavailable today

## Daily knowledge pack

### Lesson 338: The PHIA probability yardstick

The UK Professional Head of Intelligence Assessment (PHIA) yardstick links words to probability ranges so 'likely' means the same thing to everyone. Roughly: remote chance (under 5%), highly unlikely (10-20%), unlikely (25-35%), realistic possibility (40-50%), likely (55-75%), highly likely (80-90%), almost certain (95% and above).

> **Think of it like this:** Like a weather forecast saying '70% chance of rain' instead of 'it might rain'. Everyone knows how seriously to take it.

**UK angle:** The NCSC and UK government assessments use this language. Using it in client reports makes your intel sound professional and makes it hard to misread.

**Enrichment tip:** After enriching a story, write one assessment sentence with a yardstick term, for example: 'It is likely (55-75%) that UK retailers will be targeted with this technique this quarter.'

**Try it today:** Rewrite one headline from today's brief as a PHIA-style assessment sentence.

**Quiz:** Which yardstick term covers roughly 55-75%?  
_Answer:_ Likely (or probable).

**Word of the day: IOC** · Indicator of Compromise. A clue that something bad happened: a hash, IP, domain or URL.

### Review (spaced repetition)

- **Traffic Light Protocol (TLP 2.0)** (1d ago): Which TLP label means 'share with anyone, publicly'? _Answer: TLP:CLEAR._
- **NCSC Early Warning: free enrichment for UK clients** (3d ago): What two kinds of asset does an organisation register with Early Warning? _Answer: IP addresses and domain names._
- **What is data enrichment?** (7d ago): In one sentence, what is the goal of enrichment? _Answer: To add enough context to a raw indicator that someone can make a decision with it._

### Enrichment drill: cavsolutions.co.uk listed by m3rx ransomware

1. Search Companies House for 'cavsolutions.co.uk'. Note its SIC code, size and registered region.
2. Look up m3rx on ransomware.live. How many UK victims has it listed this year?
3. Search 'm3rx initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
