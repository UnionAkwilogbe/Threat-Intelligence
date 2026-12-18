# Threat Intel Field Brief: Friday 18 December 2026

_TLP:CLEAR · generated 11:26 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Cisco inferno: 10.0-rated firewall flaw already under attack (priority 70).
- 27 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Not Found, Professional Services).
- 2 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Cisco inferno: 10.0-rated firewall flaw already under attack](https://www.theregister.com/patches/2026/12/17/cisco-inferno-100-rated-firewall-flaw-already-under-attack/5317544)
**Priority 70** · The Register Security · KEV · EPSS 9% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [SLM Facilities listed by play ransomware](https://www.ransomware.live/id/U0xNIEZhY2lsaXRpZXNAcGxheQ==)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [lonsmith.com listed by lockbit5 ransomware](https://www.ransomware.live/id/bG9uc21pdGguY29tQGxvY2tiaXQ1)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Not Found_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 4. [Microsoft Flags In-the-Wild Exploitation of IIS2Bleed Vulnerability](https://www.securityweek.com/microsoft-flags-in-the-wild-exploitation-of-iis2bleed-vulnerability/)
**Priority 63** · SecurityWeek · KEV · EPSS 75% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [manniksmithgroup.com listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/bWFubmlrc21pdGhncm91cC5jb21AMjAyNyBEYXRhbGVha3M=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Health / NHS, Public sector_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 6. [CVE-2025-29927: Vercel Next.js Improper Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-29927)
**Priority 55** · CISA KEV · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-19): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2025-4123: Grafana Cross-Site Scripting and Open Redirect Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-4123)
**Priority 55** · CISA KEV · KEV · EPSS 99% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2022-0342: Zyxel Multiple Firewalls Improper Authentication Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2022-0342)
**Priority 55** · CISA KEV · KEV · EPSS 100% · _Exploited vuln_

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
- Matching stories today: 1
- New CVEs not yet covered: none
- Indicator feeds unavailable today

## Daily knowledge pack

### Lesson 352: Matching threats to client assets

The most valuable enrichment is 'does this client have the thing?'. That needs an asset inventory: which vendors, products and versions each client runs, and which are internet facing. Vulnerabilities use CPE names (for example cpe:2.3:a:fortinet:fortios) to identify products.

> **Think of it like this:** A recall notice for a car is only useful if you know which car you drive.

**UK angle:** Shodan and Censys searches with country:GB and a client's IP ranges show what they expose. Pair that with KEV each morning for a very high-value brief.

**Enrichment tip:** Keep a simple per-client file: vendor, product, internet facing (yes/no). Match each morning's CVEs against it. That is personalised intel.

**Try it today:** Write down the five most important internet-facing products for one client (VPN, firewall, email, remote access, website CMS).

**Quiz:** What does a CPE name identify?  
_Answer:_ A specific vendor and product (and optionally version) so vulnerabilities can be matched to it.

**Word of the day: SIC code** · Standard Industrial Classification. The UK code describing what business a company does.

### Review (spaced repetition)

- **False positives and allowlists** (1d ago): What is a MISP warninglist for? _Answer: Flagging indicators that are probably false positives, such as well-known legitimate services._
- **STIX, TAXII and MISP** (3d ago): Which one is the format and which is the transport: STIX or TAXII? _Answer: STIX is the format. TAXII is the transport._
- **IOC vs IOA vs TTP** (7d ago): Is 'a new admin account created at 3am followed by backup deletion' an IOC or an IOA? _Answer: An IOA. It is suspicious behaviour, not a static artefact._

### Enrichment drill: Cisco inferno: 10.0-rated firewall flaw already under attack

1. Open nvd.nist.gov/vuln/detail/CVE-2026-131524. Note the CVSS score and affected product.
2. Check CVE-2026-131524 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
