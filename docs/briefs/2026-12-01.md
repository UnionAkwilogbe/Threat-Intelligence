# Threat Intel Field Brief: Tuesday 01 December 2026

_TLP:CLEAR · generated 23:58 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: B... P... listed by SilentRansomGroup ransomware (priority 71).
- 15 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Energy & Utilities, Other).
- 7 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [B... P... listed by SilentRansomGroup ransomware](https://www.ransomware.live/id/Qi4uLiBQLi4uQFNpbGVudFJhbnNvbUdyb3Vw)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Energy & Utilities_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Stagg Group listed by interlock ransomware](https://www.ransomware.live/id/U3RhZ2cgR3JvdXBAaW50ZXJsb2Nr)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Finance, Legal_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [CD GROUP LTD listed by qilin ransomware](https://www.ransomware.live/id/Q0QgR1JPVVAgTFREQHFpbGlu)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Other_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html)
**Priority 49** · The Hacker News · KEV · EPSS 6% · _Exploited vuln, Finance_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-120705: OSGeo GeoServer XML Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-120705)
**Priority 49** · CISA KEV · KEV · EPSS 71% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [NCSC statement on recent post-quantum cryptography research](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)
**Priority 46** · NCSC UK · UK relevant · _Finance_

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Sector (Finance) → tag every client in that sector and send them a short heads-up

### 7. [CVE-2026-133469: Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-133469)
**Priority 42** · CISA KEV · KEV · EPSS 33% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-28): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-125160: TYPO3 CMS Information Disclosure Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-125160)
**Priority 40** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-14): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 335: NCSC Early Warning: free enrichment for UK clients

Early Warning is a free NCSC service. An organisation registers its IP addresses and domain names, and the NCSC sends alerts when those assets show up in threat feeds: infections, open vulnerable services, or links to attacker infrastructure.

> **Think of it like this:** It is like a neighbourhood watch that already knows your house number and phones you when someone suspicious is spotted outside.

**UK angle:** For a UK MSSP or consultancy this is a cheap win: help each client register. The alerts become another enrichment source tied to their exact assets.

**Enrichment tip:** Keep a list of each client's public IP ranges and domains. The same list powers Early Warning, Shodan checks, and matching IOCs against clients.

**Try it today:** Draft a one-line email to a client explaining Early Warning and why they should register.

**Quiz:** What two kinds of asset does an organisation register with Early Warning?  
_Answer:_ IP addresses and domain names.

**Word of the day: Exfiltration** · Stealing data by copying it out of a network.

### Review (spaced repetition)

- **The NCSC and what it gives you for free** (1d ago): Which UK intelligence agency is the NCSC part of? _Answer: GCHQ._
- **The Pyramid of Pain** (3d ago): Which is harder for an attacker to change: an IP address or a technique (TTP)? _Answer: A technique. TTPs sit at the top of the pyramid because changing them means changing how the attacker works._
- **Evaluating feeds** (7d ago): Name three criteria for evaluating a threat feed. _Answer: Any three of: relevance, timeliness, accuracy, completeness, uniqueness._

### Enrichment drill: B... P... listed by SilentRansomGroup ransomware

1. Search Companies House for 'B... P...'. Note its SIC code, size and registered region.
2. Look up SilentRansomGroup on ransomware.live. How many UK victims has it listed this year?
3. Search 'SilentRansomGroup initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
