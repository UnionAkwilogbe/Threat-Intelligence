# Threat Intel Field Brief: Tuesday 22 December 2026

_TLP:CLEAR · generated 12:48 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Hallmark Luxury Care Homes listed by spacebears ransomware (priority 75).
- 35 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Healthcare, Professional Services).
- 3 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Hallmark Luxury Care Homes listed by spacebears ransomware](https://www.ransomware.live/id/SGFsbG1hcmsgTHV4dXJ5IENhcmUgSG9tZXNAc3BhY2ViZWFycw==)
**Priority 75** · ransomware.live · UK relevant · _Ransomware, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 2. [Athena Care Homes (UK) Limited listed by spacebears ransomware](https://www.ransomware.live/id/QXRoZW5hIENhcmUgSG9tZXMgKFVLKSBMaW1pdGVkQHNwYWNlYmVhcnM=)
**Priority 75** · ransomware.live · UK relevant · _Ransomware, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 3. [thebartonpartnership.com listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/dGhlYmFydG9ucGFydG5lcnNoaXAuY29tQDIwMjcgRGF0YWxlYWtz)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 4. [ICO Reprimands HMRC for Six-Year-Old Unpatched Flaw](https://www.infosecurity-magazine.com/news/ico-reprimands-hmrc-sixyearold/)
**Priority 60** · Infosecurity Magazine · UK relevant · _Data breach, Zero-day, Public sector_

**In plain English:** Private data got out. Stolen data is later reused for scams and account takeover.

**Do this:** Check if client staff email domains appear in the leak (Have I Been Pwned domain search). Note the UK GDPR angle: serious breaches must be reported to the ICO within 72 hours.

**Enrich next:** Sector (Public sector) → tag every client in that sector and send them a short heads-up

### 5. [CVE-2025-29927: Vercel Next.js Improper Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-29927)
**Priority 55** · CISA KEV · KEV · EPSS 100% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2025-4123: Grafana Cross-Site Scripting and Open Redirect Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-4123)
**Priority 55** · CISA KEV · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2022-0342: Zyxel Multiple Firewalls Improper Authentication Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2022-0342)
**Priority 55** · CISA KEV · KEV · EPSS 100% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 356: Infostealers and stolen sessions

Infostealers (for example Lumma, RedLine, Vidar) are malware that grab saved passwords, browser cookies and session tokens. Stolen sessions let attackers skip MFA. Logs get sold on criminal markets and often lead to ransomware or data theft weeks later.

> **Think of it like this:** Stealing someone's house key is bad. Stealing the key and the alarm code together is how people get in without a sound.

**UK angle:** Many major breaches start with a stolen login. Checking whether client domains appear in stealer logs is high-value enrichment.

**Enrichment tip:** Watch for client email domains and SaaS login URLs in breach and stealer-log services, and treat a hit as an incident: reset passwords and revoke sessions.

**Try it today:** Find one infostealer family in today's ThreatFox stats and read what it steals.

**Quiz:** Why can a stolen session cookie bypass MFA?  
_Answer:_ It proves a login that already passed MFA, so the attacker does not have to log in again.

**Word of the day: TLP** · Traffic Light Protocol. Labels (CLEAR, GREEN, AMBER, AMBER+STRICT, RED) that set who may see shared info.

### Review (spaced repetition)

- **Where UK victims report things** (1d ago): Where do UK users forward suspicious emails? _Answer: report@phishing.gov.uk._
- **Cyber Essentials** (3d ago): Name the five Cyber Essentials controls. _Answer: Firewalls, secure configuration, user access control, malware protection, security update management._
- **STIX, TAXII and MISP** (7d ago): Which one is the format and which is the transport: STIX or TAXII? _Answer: STIX is the format. TAXII is the transport._

### Enrichment drill: Hallmark Luxury Care Homes listed by spacebears ransomware

1. Search Companies House for 'Hallmark Luxury Care Homes'. Note its SIC code, size and registered region.
2. Look up spacebears on ransomware.live. How many UK victims has it listed this year?
3. Search 'spacebears initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
