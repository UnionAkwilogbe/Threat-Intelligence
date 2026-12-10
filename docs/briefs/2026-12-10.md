# Threat Intel Field Brief: Thursday 10 December 2026

_TLP:CLEAR · generated 20:59 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET (priority 100).
- 14 vulnerabilities added to CISA KEV this week, 1 linked to ransomware. Check clients run none of them.
- 16 UK organisations named on ransomware leak sites (sectors: Agriculture and Food Production, Financial Services, Professional Services, Retail & E-Commerce).
- 5 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET](https://www.ncsc.gov.uk/news/active-exploitation-of-vulnerability-affecting-microsoft-net-framework-aspnet)
**Priority 100** · NCSC UK · KEV · EPSS 99% · UK relevant · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [Global Aviation Training Services (ATS) Limited listed by aurora ransomware](https://www.ransomware.live/id/R2xvYmFsIEF2aWF0aW9uIFRyYWluaW5nIFNlcnZpY2VzIChBVFMpIExpbWl0ZWRAYXVyb3Jh)
**Priority 75** · ransomware.live · UK relevant · _Ransomware, Education, Transport / Logistics_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [NemesIIS Update: What are our honeypots seeing so far (CVE-2026-142748), (Thu, Dec 10th)](https://isc.sans.edu/diary/rss/33600)
**Priority 73** · SANS Internet Storm Center · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [Muras Baker Jones Limited listed by spacebears ransomware](https://www.ransomware.live/id/TXVyYXMgQmFrZXIgSm9uZXMgTGltaXRlZEBzcGFjZWJlYXJz)
**Priority 70** · ransomware.live · UK relevant · _Ransomware, Finance, Retail & E-Commerce_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 5. [Regus listed by takahashi ransomware](https://www.ransomware.live/id/UmVndXNAdGFrYWhhc2hp)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 6. [Wickes listed by N0n ransomware](https://www.ransomware.live/id/V2lja2VzQE4wbg==)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Retail, Retail & E-Commerce_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 7. [Ted Baker listed by N0n ransomware](https://www.ransomware.live/id/VGVkIEJha2VyQE4wbg==)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Retail, Retail & E-Commerce_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 8. [SportsShoes.com Group Limited listed by N0n ransomware](https://www.ransomware.live/id/U3BvcnRzU2hvZXMuY29tIEdyb3VwIExpbWl0ZWRATjBu)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Retail, Retail & E-Commerce_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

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

### Lesson 344: Passive DNS and certificate transparency

Passive DNS is a history of which domains pointed to which IPs over time. Certificate transparency (crt.sh) logs every public TLS certificate issued. Together they let you pivot: from one bad domain to the IP, to other domains on that IP, to certificates with similar names.

> **Think of it like this:** Like checking who else has lived at a suspect's address over the years, and who else ordered the same custom number plate.

**UK angle:** Search crt.sh for your clients' brand names (for example %clientname%) to find lookalike sites issued certificates, often before a phishing campaign starts.

**Enrichment tip:** A pivot is only useful with a limit. Record why each pivot is linked (same IP, same certificate, same registrar) and stop after two or three hops.

**Try it today:** Search crt.sh for a UK brand name and see which subdomains and lookalikes appear.

**Quiz:** What is 'pivoting' in threat intel?  
_Answer:_ Using one known indicator to discover related indicators, for example from a domain to its IP to other domains on that IP.

**Word of the day: MFA** · Multi-Factor Authentication. Proving who you are with more than a password, such as an app prompt.

### Review (spaced repetition)

- **.uk domains, Nominet and WHOIS** (1d ago): Why is domain age a useful enrichment field? _Answer: Newly registered domains are much more likely to be used for phishing or malware._
- **Companies House as an enrichment source** (3d ago): What does a SIC code tell you about a company? _Answer: Its industry or type of business activity._
- **Traffic Light Protocol (TLP 2.0)** (7d ago): Which TLP label means 'share with anyone, publicly'? _Answer: TLP:CLEAR._

### Enrichment drill: Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET

1. Open nvd.nist.gov/vuln/detail/CVE-2026-142748. Note the CVSS score and affected product.
2. Check CVE-2026-142748 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
