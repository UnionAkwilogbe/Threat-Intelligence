# Threat Intel Field Brief: Wednesday 16 December 2026

_TLP:CLEAR · generated 16:05 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Critical VMware vCenter auth-bypass bug exploited to hijack SSO directory and steal secrets (priority 80).
- 7 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 2 UK organisations named on ransomware leak sites (sectors: Energy & Utilities, Technology).
- 10 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Critical VMware vCenter auth-bypass bug exploited to hijack SSO directory and steal secrets](https://www.theregister.com/security/2026/12/15/critical-vmware-vcenter-auth-bypass-bug-exploited-to-hijack-sso-directory-and-steal-secrets/5316858)
**Priority 80** · The Register Security · KEV · EPSS 85% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [Western Water listed by play ransomware](https://www.ransomware.live/id/V2VzdGVybiBXYXRlckBwbGF5)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Energy & Utilities_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [pelotongroup.com listed by BrainCipher ransomware](https://www.ransomware.live/id/cGVsb3Rvbmdyb3VwLmNvbUBCcmFpbkNpcGhlcg==)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Technology_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 4. [Hackers automate NemesIIS exploitation with self-spreading malware](https://www.bleepingcomputer.com/news/security/hackers-automate-nemesiis-exploitation-with-self-spreading-malware/)
**Priority 63** · BleepingComputer · KEV · EPSS 100% · _Exploited vuln, Malware_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [Supporting the UK through the migration to post-quantum cryptography](https://www.ncsc.gov.uk/blogs/supporting-the-uk-through-the-migration-to-post-quantum-cryptography)
**Priority 56** · NCSC UK · UK relevant · _Finance_

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Sector (Finance) → tag every client in that sector and send them a short heads-up

### 6. [CVE-2026-105519: Microsoft Windows Improper Resolution of Path Equivalence Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)
**Priority 54** · CISA KEV · KEV · EPSS 96% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-13): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-136858: JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-136858)
**Priority 49** · CISA KEV · KEV · EPSS 68% · _Exploited vuln, Fraud / Scam_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-13): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [Downing Street's 'first' Russian cyberattack claim needs some explaining](https://www.theregister.com/security/2026/12/16/downing-streets-first-russian-cyberattack-claim-needs-some-explaining/5316656)
**Priority 48** · The Register Security · UK relevant · _Nation-state / APT, Energy / Utilities_

**In plain English:** Government-backed hackers, usually after secrets, access, or disruption rather than quick cash.

**Do this:** Map the reported techniques to MITRE ATT&CK and check client detections cover them. Check if the NCSC has issued a joint advisory with indicators to hunt for.

**Enrich next:** Sector (Energy / Utilities) → tag every client in that sector and send them a short heads-up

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

### Lesson 350: Indicators go stale: ageing and decay

IOCs lose value over time. An IP used for C2 today may be a clean cloud server next month. Hashes stay accurate forever but the attacker stops using them. Good intel records first-seen and last-seen dates and expires old indicators.

> **Think of it like this:** Like milk: great today, questionable next week, harmful next month if you keep blocking with it.

**UK angle:** Blocking a stale IP that now belongs to a UK cloud or CDN provider can break a client's business apps and destroy trust in your feed.

**Enrichment tip:** Add first_seen, last_seen and an expiry date to every IOC. A sensible default: IPs 30 days, domains 90 days, hashes much longer.

**Try it today:** Check the last_online date on one Feodo C2 entry in today's brief. Would you still block it?

**Quiz:** Why should IP indicators expire faster than hashes?  
_Answer:_ IPs get reassigned to new, often innocent, owners, while a hash always identifies the same file.

**Word of the day: Ransomware** · Malware that encrypts or steals data and demands payment.

### Review (spaced repetition)

- **STIX, TAXII and MISP** (1d ago): Which one is the format and which is the transport: STIX or TAXII? _Answer: STIX is the format. TAXII is the transport._
- **The Diamond Model** (3d ago): Name the four corners of the Diamond Model. _Answer: Adversary, Capability, Infrastructure, Victim._
- **.uk domains, Nominet and WHOIS** (7d ago): Why is domain age a useful enrichment field? _Answer: Newly registered domains are much more likely to be used for phishing or malware._

### Enrichment drill: Critical VMware vCenter auth-bypass bug exploited to hijack SSO directory and steal secrets

1. Open nvd.nist.gov/vuln/detail/CVE-2026-123903. Note the CVSS score and affected product.
2. Check CVE-2026-123903 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
