# Threat Intel Field Brief: Friday 04 December 2026

_TLP:CLEAR · generated 06:05 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: AstraZeneca PLC listed by Inception ransomware (priority 71).
- 3 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Healthcare, Manufacturing, Technology).
- 11 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [AstraZeneca PLC listed by Inception ransomware](https://www.ransomware.live/id/QXN0cmFaZW5lY2EgUExDQEluY2VwdGlvbg==)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Data breach, Health / NHS, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Tactive Software Systems listed by Vexy Ransomware ransomware](https://www.ransomware.live/id/VGFjdGl2ZSBTb2Z0d2FyZSBTeXN0ZW1zQFZleHkgUmFuc29td2FyZQ==)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Finance, Technology_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [Wilson J A Display listed by qilin ransomware](https://www.ransomware.live/id/V2lsc29uIEogQSBEaXNwbGF5QHFpbGlu)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Manufacturing_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [Hackers Target Acronis Backup Plugin for cPanel and WHM in Active Exploitation Campaign](https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html)
**Priority 53** · The Hacker News · KEV · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-61500: Rejetto HTTP File Server (HFS) Use of Cryptographically Weak Pseudo-Random Number Generator (PRNG) Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-61500)
**Priority 46** · CISA KEV · KEV · EPSS 55% · _Exploited vuln, Finance_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-03): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [UK tells public services to stop paying the ransomware racket](https://www.theregister.com/security/2026/12/03/uk-tells-public-services-to-stop-paying-the-ransomware-racket/5314266)
**Priority 43** · The Register Security · UK relevant · _Ransomware_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 7. [UK public sector ransomware payment ban resurfaces](https://www.computerweekly.com/news/366655715/UK-public-sector-ransomware-payment-ban-resurfaces)
**Priority 43** · Computer Weekly Security · UK relevant · _Ransomware, Finance, Public sector_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Sector (Finance, Public sector) → tag every client in that sector and send them a short heads-up

### 8. [UK Plans Ransomware Payment Ban and Mandatory Reporting For Firms](https://www.infosecurity-magazine.com/news/uk-ransomware-payment-ban-1/)
**Priority 43** · Infosecurity Magazine · UK relevant · _Ransomware, Finance_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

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

### Enrichment drill: AstraZeneca PLC listed by Inception ransomware

1. Search Companies House for 'AstraZeneca PLC'. Note its SIC code, size and registered region.
2. Look up Inception on ransomware.live. How many UK victims has it listed this year?
3. Search 'Inception initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
