# Threat Intel Field Brief: Wednesday 23 December 2026

_TLP:CLEAR · generated 12:27 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: JBAConsulting (JBA Group) listed by Whitearmor ransomware (priority 66).
- 15 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Healthcare, Professional Services).
- 2 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [JBAConsulting (JBA Group) listed by Whitearmor ransomware](https://www.ransomware.live/id/SkJBQ29uc3VsdGluZyAoSkJBIEdyb3VwKUBXaGl0ZWFybW9y)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Finance, Public sector_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Hallmark Luxury Care Homes listed by spacebears ransomware](https://www.ransomware.live/id/SGFsbG1hcmsgTHV4dXJ5IENhcmUgSG9tZXNAc3BhY2ViZWFycw==)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 3. [Athena Care Homes (UK) Limited listed by spacebears ransomware](https://www.ransomware.live/id/QXRoZW5hIENhcmUgSG9tZXMgKFVLKSBMaW1pdGVkQHNwYWNlYmVhcnM=)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 4. [ICO Reprimands HMRC for Six-Year-Old Unpatched Flaw](https://www.infosecurity-magazine.com/news/ico-reprimands-hmrc-sixyearold/)
**Priority 50** · Infosecurity Magazine · UK relevant · _Data breach, Zero-day, Public sector_

**In plain English:** Private data got out. Stolen data is later reused for scams and account takeover.

**Do this:** Check if client staff email domains appear in the leak (Have I Been Pwned domain search). Note the UK GDPR angle: serious breaches must be reported to the ICO within 72 hours.

**Enrich next:** Sector (Public sector) → tag every client in that sector and send them a short heads-up

### 5. [Apple Patches iPhone Zero-Day Vulnerability Suspected of Exploitation in Targeted Attacks](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html)
**Priority 43** · The Hacker News · KEV · EPSS 0% · _Zero-day, Exploited vuln_

**In plain English:** A bug attackers found before the vendor could fix it, so there may be no patch yet.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Find out which clients run the product (asset inventory or Shodan/Censys search).

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-138442: ServiceNow AI Platform Unsafe Reflection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-138442)
**Priority 40** · CISA KEV · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-25): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [Top 10 cyber crime stories of 2026](https://www.computerweekly.com/news/366655726/Top-10-cyber-crime-stories-of-2026)
**Priority 38** · Computer Weekly Security · UK relevant · _Retail, Manufacturing_

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Sector (Retail, Manufacturing) → tag every client in that sector and send them a short heads-up

### 8. [CVE-2026-152079: Acronis Backup OS Command Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-152079)
**Priority 36** · CISA KEV · KEV · EPSS 3% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2027-01-01): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 357: Help desk social engineering

Groups like Scattered Spider phone IT help desks pretending to be staff and ask for password or MFA resets. No malware needed: they talk their way in, then add their own devices and move to ransomware or data theft.

> **Think of it like this:** Ringing the hotel reception, claiming you lost your room key, and being handed a new one.

**UK angle:** Major UK retail attacks in 2025 were linked to this style of social engineering. It is a top concern for UK retail, finance and anyone with an outsourced help desk.

**Enrichment tip:** For identity attack stories, enrich with the targeted help desk provider or outsourcer. Clients sharing that supplier face higher risk.

**Try it today:** Write three questions a help desk should ask before resetting MFA.

**Quiz:** What does the attacker usually ask the help desk for?  
_Answer:_ A password reset or to register a new MFA device.

**Word of the day: TTP** · Tactics, Techniques and Procedures. How an attacker behaves.

### Review (spaced repetition)

- **Infostealers and stolen sessions** (1d ago): Why can a stolen session cookie bypass MFA? _Answer: It proves a login that already passed MFA, so the attacker does not have to log in again._
- **UK GDPR, the ICO and the 72-hour rule** (3d ago): How long does a UK organisation have to report a qualifying personal data breach to the ICO? _Answer: 72 hours from becoming aware of it._
- **Indicators go stale: ageing and decay** (7d ago): Why should IP indicators expire faster than hashes? _Answer: IPs get reassigned to new, often innocent, owners, while a hash always identifies the same file._

### Enrichment drill: JBAConsulting (JBA Group) listed by Whitearmor ransomware

1. Search Companies House for 'JBAConsulting (JBA Group)'. Note its SIC code, size and registered region.
2. Look up Whitearmor on ransomware.live. How many UK victims has it listed this year?
3. Search 'Whitearmor initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
