# Threat Intel Field Brief: Wednesday 09 December 2026

_TLP:CLEAR · generated 19:05 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET (priority 100).
- 9 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Not Found, Other).
- 6 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET](https://www.ncsc.gov.uk/news/active-exploitation-of-vulnerability-affecting-microsoft-net-framework-aspnet)
**Priority 100** · NCSC UK · KEV · EPSS 9% · UK relevant · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [Quattro Group listed by qilin ransomware](https://www.ransomware.live/id/UXVhdHRybyBHcm91cEBxaWxpbg==)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Other_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [Sck Contractors listed by play ransomware](https://www.ransomware.live/id/U2NrIENvbnRyYWN0b3JzQHBsYXk=)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Other_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [alanbiller.com listed by BrainCipher ransomware](https://www.ransomware.live/id/YWxhbmJpbGxlci5jb21AQnJhaW5DaXBoZXI=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Not Found_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 5. [UK Government Unveils National Cyber Action Plan with Urgent Call to Action](https://www.infosecurity-magazine.com/news/government-unveils-national-cyber/)
**Priority 48** · Infosecurity Magazine · UK relevant · _Ransomware, Finance, Public sector_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Sector (Finance, Public sector) → tag every client in that sector and send them a short heads-up

### 6. [CVE-2026-145717: F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145717)
**Priority 45** · CISA KEV · KEV · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-12): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-144435: F5 AI Guardrails and Red Team Server-Side Request Forgery Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-144435)
**Priority 45** · CISA KEV · KEV · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-23): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-131530: Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-131530)
**Priority 45** · CISA KEV · KEV · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-12): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 343: .uk domains, Nominet and WHOIS

Nominet runs the .uk domain registry. WHOIS shows registration data such as registrar, creation date and name servers. Since GDPR most personal details are hidden, but creation date, registrar and name servers are still very useful.

> **Think of it like this:** WHOIS is the land registry for domains: you may not see the owner's name, but you see when the plot was bought and who sold it.

**UK angle:** A lookalike .co.uk domain registered yesterday that imitates a client's brand is a strong phishing signal. New domain + brand name = high priority.

**Enrichment tip:** Add 'domain age in days' to every domain indicator. Domains under 30 days old deserve extra suspicion.

**Try it today:** Run a WHOIS lookup on any .co.uk domain and find its creation date and registrar.

**Quiz:** Why is domain age a useful enrichment field?  
_Answer:_ Newly registered domains are much more likely to be used for phishing or malware.

**Word of the day: Leak site** · A website where ransomware gangs name victims and publish stolen data to pressure them into paying.

### Review (spaced repetition)

- **IPs, ASNs and RIPE** (1d ago): Which regional registry covers UK IP addresses? _Answer: RIPE NCC._
- **Priority Intelligence Requirements (PIRs)** (3d ago): Why do PIRs make enrichment faster? _Answer: They tell you which context matters, so you only enrich what answers the client's questions._
- **The Admiralty Code: grading sources** (7d ago): In the grade 'B2', what does the B describe and what does the 2 describe? _Answer: B is source reliability (usually reliable). 2 is information credibility (probably true)._

### Enrichment drill: Active exploitation of vulnerability affecting Microsoft .NET Framework ASP.NET

1. Open nvd.nist.gov/vuln/detail/CVE-2026-142748. Note the CVSS score and affected product.
2. Check CVE-2026-142748 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
