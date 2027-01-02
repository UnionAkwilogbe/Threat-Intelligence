# Threat Intel Field Brief: Saturday 02 January 2027

_TLP:CLEAR · generated 12:23 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Chartwell Law listed by Paradox ransomware (priority 66).
- 16 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 1 UK organisations named on ransomware leak sites (sectors: Professional Services).
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Chartwell Law listed by Paradox ransomware](https://www.ransomware.live/id/Q2hhcnR3ZWxsIExhd0BQYXJhZG94)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [CVE-2020-15175: GLPI Project / Teclib GLPI Teclib GLPI Files or Directories Accessible to External Parties Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2020-15175)
**Priority 49** · CISA KEV · KEV · EPSS 70% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2027-01-01): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [CISA Orders Federal Agencies to Patch HaloPSA by January 3 Amid Active Exploitation](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)
**Priority 45** · The Hacker News · KEV · EPSS 9% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [CVE-2026-139968: Six Apart Movable Type Code Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-139968)
**Priority 37** · CISA KEV · KEV · EPSS 11% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-31): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-107105: Trellix HX Console Authentication Bypass Using an Alternate Path or Channel Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-107105)
**Priority 36** · CISA KEV · KEV · EPSS 3% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2027-01-02): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-149566: Broadcom VMware vCenter OS Command Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-149566)
**Priority 36** · CISA KEV · KEV · EPSS 5% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2027-01-02): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-160619: PaperCut MF Deserialization of Untrusted Data Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-160619)
**Priority 36** · CISA KEV · KEV · EPSS 4% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2027-01-02): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-161211: Validator Nu.Validator Improper Control of Generation of Code Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-161211)
**Priority 36** · CISA KEV · KEV · EPSS 6% · _Exploited vuln_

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

### Lesson 367: The NCSC and what it gives you for free

The National Cyber Security Centre (NCSC) is the UK's technical authority for cyber security and part of GCHQ. It publishes advisories, joint alerts with Five Eyes partners, guidance, and runs free services for UK organisations.

> **Think of it like this:** Think of it as the Met Office for cyber: it forecasts, warns, and publishes guidance, but you still have to bring your own umbrella.

**UK angle:** Free NCSC services worth knowing: Early Warning (alerts you about malicious activity linked to your IPs and domains), Active Cyber Defence tools, Exercise in a Box, and the Suspicious Email Reporting Service.

**Enrichment tip:** When a story mentions a threat, check whether the NCSC has a matching advisory. An NCSC citation is a strong credibility boost for UK clients.

**Try it today:** Visit ncsc.gov.uk and find the Early Warning service page. Note which of your clients could sign up.

**Quiz:** Which UK intelligence agency is the NCSC part of?  
_Answer:_ GCHQ.

**Word of the day: CNI** · Critical National Infrastructure. Services the country depends on, like energy, water and health.

### Review (spaced repetition)

- **CVSS vs EPSS vs KEV** (1d ago): Which of the three tells you a vulnerability is already being used in real attacks? _Answer: KEV. CVSS is severity and EPSS is predicted likelihood._
- **What is data enrichment?** (3d ago): In one sentence, what is the goal of enrichment? _Answer: To add enough context to a raw indicator that someone can make a decision with it._
- **Strategic, operational, tactical, technical** (7d ago): Which level of intel is a list of malicious IPs? _Answer: Technical._

### Enrichment drill: Chartwell Law listed by Paradox ransomware

1. Search Companies House for 'Chartwell Law'. Note its SIC code, size and registered region.
2. Look up Paradox on ransomware.live. How many UK victims has it listed this year?
3. Search 'Paradox initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
