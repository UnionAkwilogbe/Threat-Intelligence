# Threat Intel Field Brief: Saturday 19 December 2026

_TLP:CLEAR · generated 10:51 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: British tax agency was hacked and never told 8.5 million people their data was stolen (priority 93).
- 37 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 1 UK organisations named on ransomware leak sites (sectors: Financial Services).
- 2 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [British tax agency was hacked and never told 8.5 million people their data was stolen](https://therecord.media/british-tax-agency-hacked-and-never-told-victims)
**Priority 93** · The Record · KEV · EPSS 100% · UK relevant · _Exploited vuln, Public sector_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [knightsplc.com listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/a25pZ2h0c3BsYy5jb21AMjAyNyBEYXRhbGVha3M=)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Legal, Financial Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 3. [Cisco inferno: 10.0-rated firewall flaw already under attack](https://www.theregister.com/patches/2026/12/17/cisco-inferno-100-rated-firewall-flaw-already-under-attack/5317544)
**Priority 57** · The Register Security · KEV · EPSS 10% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [CVE-2025-29927: Vercel Next.js Improper Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-29927)
**Priority 55** · CISA KEV · KEV · EPSS 99% · _Exploited vuln_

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
**Priority 51** · CISA KEV · KEV · EPSS 79% · _Exploited vuln_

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

### Lesson 353: Cyber Essentials

Cyber Essentials is the UK government-backed baseline certification. Five controls: firewalls, secure configuration, user access control, malware protection, and security update management. Cyber Essentials Plus adds a hands-on technical audit.

> **Think of it like this:** An MOT for a company's basic cyber hygiene.

**UK angle:** Many UK public sector contracts require it. Framing intel around the five controls ('this CVE falls under security update management, 14-day rule') lands well with UK SMEs.

**Enrichment tip:** Tag each story with the Cyber Essentials control it relates to. Clients immediately see which part of their certification is under pressure.

**Try it today:** Map today's top three stories to one of the five Cyber Essentials controls.

**Quiz:** Name the five Cyber Essentials controls.  
_Answer:_ Firewalls, secure configuration, user access control, malware protection, security update management.

**Word of the day: SIEM** · Security Information and Event Management. A system that collects logs and raises alerts.

### Review (spaced repetition)

- **Matching threats to client assets** (1d ago): What does a CPE name identify? _Answer: A specific vendor and product (and optionally version) so vulnerabilities can be matched to it._
- **Indicators go stale: ageing and decay** (3d ago): Why should IP indicators expire faster than hashes? _Answer: IPs get reassigned to new, often innocent, owners, while a hash always identifies the same file._
- **MITRE ATT&CK in five minutes** (7d ago): What is the difference between a tactic and a technique? _Answer: A tactic is the goal (why). A technique is the method used to reach it (how)._

### Enrichment drill: British tax agency was hacked and never told 8.5 million people their data was stolen

1. Open nvd.nist.gov/vuln/detail/CVE-2017-10271. Note the CVSS score and affected product.
2. Check CVE-2017-10271 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
