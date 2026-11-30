# Threat Intel Field Brief: Monday 30 November 2026

_TLP:CLEAR · generated 17:05 UK time · last 72 hours_

## Your morning in 30 seconds

- Read first: GMG Group listed by rhysida ransomware (priority 61).
- 16 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 1 UK organisations named on ransomware leak sites (sectors: Other).
- 2 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [GMG Group listed by rhysida ransomware](https://www.ransomware.live/id/R01HIEdyb3VwQHJoeXNpZGE=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Health / NHS, Energy / Utilities_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [CVE-2026-133469: Vates Xen Orchestra Improper Validation of Specified Type of Input Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-133469)
**Priority 42** · CISA KEV · KEV · EPSS 33% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-28): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [Ofcom slaps porn providers with £875K in fines for skipping age checks](https://www.theregister.com/security/2026/11/30/ofcom-slaps-porn-providers-with-875k-in-fines-for-skipping-age-checks/5313325)
**Priority 39** · The Register Security · UK relevant

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 4. [CVE-2026-132165: Drupal Core Remote Code Execution Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-132165)
**Priority 38** · CISA KEV · KEV · EPSS 14% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-27): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [Ordinary Telegram Job Ads Tied to Iran-Branded Recruitment Network](https://www.infosecurity-magazine.com/news/telegram-job-ads-iran-recruitment/)
**Priority 37** · Infosecurity Magazine · _Nation-state / APT_

**In plain English:** Government-backed hackers, usually after secrets, access, or disruption rather than quick cash.

**Do this:** Map the reported techniques to MITRE ATT&CK and check client detections cover them. Check if the NCSC has issued a joint advisory with indicators to hunt for.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 6. [Russian Post hacking defendant ordered to undergo psychiatric treatment](https://www.theregister.com/security/2026/11/30/russian-post-hacking-defendant-ordered-to-undergo-psychiatric-treatment/5313391)
**Priority 37** · The Register Security · _Nation-state / APT_

**In plain English:** Government-backed hackers, usually after secrets, access, or disruption rather than quick cash.

**Do this:** Map the reported techniques to MITRE ATT&CK and check client detections cover them. Check if the NCSC has issued a joint advisory with indicators to hunt for.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 7. [New Balance Japan Discloses Cyber Incident Affecting Online Store Customers](https://www.infosecurity-magazine.com/news/new-balance-japan-breach/)
**Priority 37** · Infosecurity Magazine · _Data breach, Supply chain_

**In plain English:** Private data got out. Stolen data is later reused for scams and account takeover.

**Do this:** Check if client staff email domains appear in the leak (Have I Been Pwned domain search). Note the UK GDPR angle: serious breaches must be reported to the ICO within 72 hours.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 8. [CVE-2026-133323: Mitel MiCollab OS Command Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-133323)
**Priority 37** · CISA KEV · KEV · EPSS 12% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-28): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 334: The NCSC and what it gives you for free

The National Cyber Security Centre (NCSC) is the UK's technical authority for cyber security and part of GCHQ. It publishes advisories, joint alerts with Five Eyes partners, guidance, and runs free services for UK organisations.

> **Think of it like this:** Think of it as the Met Office for cyber: it forecasts, warns, and publishes guidance, but you still have to bring your own umbrella.

**UK angle:** Free NCSC services worth knowing: Early Warning (alerts you about malicious activity linked to your IPs and domains), Active Cyber Defence tools, Exercise in a Box, and the Suspicious Email Reporting Service.

**Enrichment tip:** When a story mentions a threat, check whether the NCSC has a matching advisory. An NCSC citation is a strong credibility boost for UK clients.

**Try it today:** Visit ncsc.gov.uk and find the Early Warning service page. Note which of your clients could sign up.

**Quiz:** Which UK intelligence agency is the NCSC part of?  
_Answer:_ GCHQ.

**Word of the day: EPSS** · Exploit Prediction Scoring System. The estimated chance (0-1) a CVE is exploited in the next 30 days.

### Review (spaced repetition)

- **CVSS vs EPSS vs KEV** (1d ago): Which of the three tells you a vulnerability is already being used in real attacks? _Answer: KEV. CVSS is severity and EPSS is predicted likelihood._
- **What is data enrichment?** (3d ago): In one sentence, what is the goal of enrichment? _Answer: To add enough context to a raw indicator that someone can make a decision with it._
- **Strategic, operational, tactical, technical** (7d ago): Which level of intel is a list of malicious IPs? _Answer: Technical._

### Enrichment drill: GMG Group listed by rhysida ransomware

1. Search Companies House for 'GMG Group'. Note its SIC code, size and registered region.
2. Look up rhysida on ransomware.live. How many UK victims has it listed this year?
3. Search 'rhysida initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
