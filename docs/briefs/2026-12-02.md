# Threat Intel Field Brief: Wednesday 02 December 2026

_TLP:CLEAR · generated 11:51 UK time · last 120 hours_

## Your morning in 30 seconds

- Read first: Company #308 listed by N0n ransomware (priority 75).
- 5 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 4 UK organisations named on ransomware leak sites (sectors: Energy & Utilities, Not Found, Other).
- 10 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Company #308 listed by N0n ransomware](https://www.ransomware.live/id/Q29tcGFueSAjMzA4QE4wbg==)
**Priority 75** · ransomware.live · UK relevant · _Ransomware, Retail, Not Found_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Company #295 listed by N0n ransomware](https://www.ransomware.live/id/Q29tcGFueSAjMjk1QE4wbg==)
**Priority 75** · ransomware.live · UK relevant · _Ransomware, Not Found_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [B... P... listed by SilentRansomGroup ransomware](https://www.ransomware.live/id/Qi4uLiBQLi4uQFNpbGVudFJhbnNvbUdyb3Vw)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Energy & Utilities_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [Stagg Group listed by interlock ransomware](https://www.ransomware.live/id/U3RhZ2cgR3JvdXBAaW50ZXJsb2Nr)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Finance, Legal_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 5. [Outsourced IT? Make Cyber Essentials easier](https://www.ncsc.gov.uk/blogs/outsourced-it-make-cyber-essentials-easier)
**Priority 56** · NCSC UK · UK relevant

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 6. [CVE-2026-120705: OSGeo GeoServer XML Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-120705)
**Priority 49** · CISA KEV · KEV · EPSS 71% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [UK Security Agencies Warn of Major Shift in AI’s Offensive Capabilities](https://www.infosecurity-magazine.com/news/uk-security-agencies-warn-shift/)
**Priority 48** · Infosecurity Magazine · UK relevant

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 8. [FCA Chief Warns UK Financial Sector Not Ready for Cyber Crisis](https://www.infosecurity-magazine.com/news/fca-dont-wait-crisis-before/)
**Priority 45** · Infosecurity Magazine · UK relevant · _Finance_

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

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

### Lesson 336: The Admiralty Code: grading sources

The Admiralty (NATO) system grades intel with a letter and a number. Letter = source reliability (A completely reliable to E unreliable, F cannot be judged). Number = information credibility (1 confirmed by other sources to 5 improbable, 6 cannot be judged). B2 means usually reliable source, probably true.

> **Think of it like this:** Like judging a football rumour: is it from the club's official account (A) or a random fan page (E)? And do other outlets confirm it (1) or does it sound made up (5)?

**UK angle:** The system has British Navy roots and UK police and government analysts still use versions of it, so UK public sector clients recognise it straight away.

**Enrichment tip:** Add an Admiralty grade to every item you forward. The dashboard's 'also reported by' list helps you judge the number: more independent sources means closer to 1.

**Try it today:** Grade the top three stories in today's brief, for example B2 or C3, and write one line on why.

**Quiz:** In the grade 'B2', what does the B describe and what does the 2 describe?  
_Answer:_ B is source reliability (usually reliable). 2 is information credibility (probably true).

**Word of the day: Hash** · A fingerprint of a file, such as SHA-256. Change one byte and the hash changes completely.

### Review (spaced repetition)

- **NCSC Early Warning: free enrichment for UK clients** (1d ago): What two kinds of asset does an organisation register with Early Warning? _Answer: IP addresses and domain names._
- **CVSS vs EPSS vs KEV** (3d ago): Which of the three tells you a vulnerability is already being used in real attacks? _Answer: KEV. CVSS is severity and EPSS is predicted likelihood._
- **Building a UK relevance score** (7d ago): Why should a relevance score be explainable? _Answer: So analysts and clients can trust it, challenge it and tune it._

### Enrichment drill: Company #308 listed by N0n ransomware

1. Search Companies House for 'Company #308'. Note its SIC code, size and registered region.
2. Look up N0n on ransomware.live. How many UK victims has it listed this year?
3. Search 'N0n initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
