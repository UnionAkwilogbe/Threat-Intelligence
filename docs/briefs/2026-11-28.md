# Threat Intel Field Brief: Saturday 28 November 2026

_TLP:CLEAR · generated 14:19 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Brit Ltd / Brit Insurance (britinsurance.com) listed by incransom ransomware (priority 70).
- 18 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 1 UK organisations named on ransomware leak sites (sectors: Financial Services).
- 4 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Brit Ltd / Brit Insurance (britinsurance.com) listed by incransom ransomware](https://www.ransomware.live/id/QnJpdCBMdGQgLyBCcml0IEluc3VyYW5jZSAoYnJpdGluc3VyYW5jZS5jb20pQGluY3JhbnNvbQ==)
**Priority 70** · ransomware.live · UK relevant · _Ransomware, Finance, Financial Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 2. [CVE-2026-133469: Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-133469)
**Priority 41** · CISA KEV · KEV · EPSS 32% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-28): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [Young British men lose £11bn in the ‘Moneysphere’](https://www.computerweekly.com/news/366655520/Young-British-men-lose-11bn-in-the-Moneysphere)
**Priority 40** · Computer Weekly Security · UK relevant · _Fraud / Scam_

**In plain English:** Tricks aimed at stealing money, often by pretending to be a trusted brand or person.

**Do this:** Watch for lookalike domains of client brands (typosquats). UK victims report to Action Fraud (England, Wales, NI) or Police Scotland.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 4. [CVE-2026-120705: OSGeo GeoServer XML Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-120705)
**Priority 40** · CISA KEV · KEV · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-136716: Drupal Core Improper Check for Unusual or Exceptional Conditions Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-136716)
**Priority 40** · CISA KEV · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-133968: Project MONAI MONAI Label Path Traversal Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-133968)
**Priority 40** · CISA KEV · KEV · EPSS 27% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-26): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-132165: Drupal Core Remote Code Execution Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-132165)
**Priority 37** · CISA KEV · KEV · EPSS 8% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-27): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2025-41450: Danfoss AK-SM 800A Series Improper Authentication Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2025-41450)
**Priority 36** · CISA KEV · KEV · EPSS 4% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-09): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 332: The Pyramid of Pain

David Bianco's Pyramid of Pain ranks indicators by how much it hurts the attacker when you block them. Bottom to top: hash values (trivial to change), IP addresses (easy), domain names (simple), network and host artefacts (annoying), tools (challenging), TTPs: tactics, techniques and procedures (tough).

> **Think of it like this:** Blocking a hash is like confiscating a burglar's gloves. Blocking a TTP is like making every window in the street burglar-proof.

**UK angle:** Many UK SMEs only receive IP and hash blocklists. Enrichment that climbs the pyramid (which tool, which technique) gives them protection that lasts longer than a day.

**Enrichment tip:** For every hash or IP you share, try to add the tool name and the ATT&CK technique. That moves your intel up the pyramid.

**Try it today:** Take one malware story from the brief and write down: one hash, one domain, one tool name, one technique. Label each with its pyramid level.

**Quiz:** Which is harder for an attacker to change: an IP address or a technique (TTP)?  
_Answer:_ A technique. TTPs sit at the top of the pyramid because changing them means changing how the attacker works.

**Word of the day: EDR** · Endpoint Detection and Response. Security software on laptops and servers that watches for attacker behaviour.

### Review (spaced repetition)

- **What is data enrichment?** (1d ago): In one sentence, what is the goal of enrichment? _Answer: To add enough context to a raw indicator that someone can make a decision with it._
- **Building a UK relevance score** (3d ago): Why should a relevance score be explainable? _Answer: So analysts and clients can trust it, challenge it and tune it._
- **Typosquatting and brand monitoring** (7d ago): Why does an MX record on a lookalike domain matter? _Answer: It means the domain can handle email, so it can be used for phishing or invoice fraud._

### Enrichment drill: Brit Ltd / Brit Insurance (britinsurance.com) listed by incransom ransomware

1. Search Companies House for 'Brit Ltd / Brit Insurance (britinsurance.com)'. Note its SIC code, size and registered region.
2. Look up incransom on ransomware.live. How many UK victims has it listed this year?
3. Search 'incransom initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
