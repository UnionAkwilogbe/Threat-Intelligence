# Threat Intel Field Brief: Monday 07 December 2026

_TLP:CLEAR · generated 17:12 UK time · last 72 hours_

## Your morning in 30 seconds

- Read first: homeinstead.co.uk listed by lockbit5 ransomware (priority 75).
- 4 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 46 UK organisations named on ransomware leak sites (sectors: Healthcare, Manufacturing, Not Found, Professional Services).
- 2 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [homeinstead.co.uk listed by lockbit5 ransomware](https://www.ransomware.live/id/aG9tZWluc3RlYWQuY28udWtAbG9ja2JpdDU=)
**Priority 75** · ransomware.live · UK relevant · _Ransomware, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 2. [Avery Healthcare listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/QXZlcnkgSGVhbHRoY2FyZUAyMDI3IERhdGFsZWFrcw==)
**Priority 75** · ransomware.live · UK relevant · _Ransomware, Health / NHS, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [Ackroyd Legal LLP listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/QWNrcm95ZCBMZWdhbCBMTFBAMjAyNyBEYXRhbGVha3M=)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Finance, Legal_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [Ashtons Legal listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/QXNodG9ucyBMZWdhbEAyMDI3IERhdGFsZWFrcw==)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Legal, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 5. [Berry Smith listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/QmVycnkgU21pdGhAMjAyNyBEYXRhbGVha3M=)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Finance, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 6. [42br.com listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/NDJici5jb21AMjAyNyBEYXRhbGVha3M=)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Finance, Legal_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 7. [Duckor Metzger & Wynne listed by qilin ransomware](https://www.ransomware.live/id/RHVja29yIE1ldHpnZXIgJiBXeW5uZUBxaWxpbg==)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 8. [Company #355 listed by N0n ransomware](https://www.ransomware.live/id/Q29tcGFueSAjMzU1QE4wbg==)
**Priority 60** · ransomware.live · UK relevant · _Ransomware, Not Found_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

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

### Lesson 341: Companies House as an enrichment source

Companies House is the UK register of companies. Its free API returns a company's registered address, status, SIC codes (what industry it is in), officers (directors), filing history and parent companies.

> **Think of it like this:** A UK company's birth certificate, CV and family tree in one place.

**UK angle:** When a UK victim appears on a ransomware leak site, Companies House tells you its sector, size and group structure. That lets you warn clients in the same sector or supply chain.

**Enrichment tip:** Map SIC codes to your sectors. For example 86xxx = human health, 64xxx = financial services, 69xxx = legal and accounting. Tag victims and clients the same way so matches are automatic.

**Try it today:** Search a UK company from today's ransomware list at find-and-update.company-information.service.gov.uk and note its SIC code.

**Quiz:** What does a SIC code tell you about a company?  
_Answer:_ Its industry or type of business activity.

**Word of the day: KEV** · CISA's Known Exploited Vulnerabilities catalogue: bugs confirmed to be used in real attacks.

### Review (spaced repetition)

- **Priority Intelligence Requirements (PIRs)** (1d ago): Why do PIRs make enrichment faster? _Answer: They tell you which context matters, so you only enrich what answers the client's questions._
- **The PHIA probability yardstick** (3d ago): Which yardstick term covers roughly 55-75%? _Answer: Likely (or probable)._
- **The NCSC and what it gives you for free** (7d ago): Which UK intelligence agency is the NCSC part of? _Answer: GCHQ._

### Enrichment drill: homeinstead.co.uk listed by lockbit5 ransomware

1. Search Companies House for 'homeinstead.co.uk'. Note its SIC code, size and registered region.
2. Look up lockbit5 on ransomware.live. How many UK victims has it listed this year?
3. Search 'lockbit5 initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
