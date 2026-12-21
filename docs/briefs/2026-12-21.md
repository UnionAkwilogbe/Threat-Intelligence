# Threat Intel Field Brief: Monday 21 December 2026

_TLP:CLEAR · generated 13:11 UK time · last 72 hours_

## Your morning in 30 seconds

- Read first: British tax agency was hacked and never told 8.5 million people their data was stolen (priority 83).
- 37 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 2 UK organisations named on ransomware leak sites (sectors: Financial Services, Professional Services).
- 2 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [British tax agency was hacked and never told 8.5 million people their data was stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)
**Priority 83** · The Record · KEV · EPSS 100% · UK relevant · _Exploited vuln, Public sector_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [Savills PLC listed by metaencryptor ransomware](https://www.ransomware.live/id/U2F2aWxscyBQTENAbWV0YWVuY3J5cHRvcg==)
**Priority 56** · ransomware.live · UK relevant · _Ransomware, Finance, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [knightsplc.com listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/a25pZ2h0c3BsYy5jb21AMjAyNyBEYXRhbGVha3M=)
**Priority 56** · ransomware.live · UK relevant · _Ransomware, Legal, Financial Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 4. [CVE-2025-29927: Vercel Next.js Improper Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-29927)
**Priority 55** · CISA KEV · KEV · EPSS 100% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2025-4123: Grafana Cross-Site Scripting and Open Redirect Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-4123)
**Priority 55** · CISA KEV · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2022-0342: Zyxel Multiple Firewalls Improper Authentication Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2022-0342)
**Priority 55** · CISA KEV · KEV · EPSS 100% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-123903: Broadcom VMware vCenter Server Improper Authentication Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-123903)
**Priority 52** · CISA KEV · KEV · EPSS 86% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-18): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-145705: Microsoft Windows Out-of-bounds Read Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145705)
**Priority 51** · CISA KEV · KEV · EPSS 81% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 355: Where UK victims report things

Suspicious emails: forward to report@phishing.gov.uk. Scam texts: forward to 7726. Fraud and cybercrime in England, Wales and Northern Ireland: the national fraud and cyber crime reporting service (Action Fraud, which is being replaced by a new Report Fraud service, so check which is live). Scotland: Police Scotland on 101. Significant incidents: the NCSC incident reporting service.

> **Think of it like this:** Knowing whether to call 999, 111 or your GP.

**UK angle:** Clients value an analyst who tells them exactly where to report. Put the right channel in every relevant brief item.

**Enrichment tip:** Add a 'report to' field to phishing and fraud items with the correct UK channel for the client's nation.

**Try it today:** Save these channels in your notes so you can paste them into client updates.

**Quiz:** Where do UK users forward suspicious emails?  
_Answer:_ report@phishing.gov.uk.

**Word of the day: TAXII** · The protocol used to send and receive STIX data over the internet.

### Review (spaced repetition)

- **UK GDPR, the ICO and the 72-hour rule** (1d ago): How long does a UK organisation have to report a qualifying personal data breach to the ICO? _Answer: 72 hours from becoming aware of it._
- **Matching threats to client assets** (3d ago): What does a CPE name identify? _Answer: A specific vendor and product (and optionally version) so vulnerabilities can be matched to it._
- **The Cyber Kill Chain** (7d ago): Which stage is a C2 (command and control) server? _Answer: Stage 6, Command and Control._

### Enrichment drill: British tax agency was hacked and never told 8.5 million people their data was stolen

1. Open nvd.nist.gov/vuln/detail/CVE-2017-10271. Note the CVSS score and affected product.
2. Check CVE-2017-10271 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
