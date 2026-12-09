# Threat Intel Field Brief: Wednesday 09 December 2026

_TLP:CLEAR · generated 09:25 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Sck Contractors listed by play ransomware (priority 71).
- 5 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Not Found, Other, Technology).
- 1 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Sck Contractors listed by play ransomware](https://www.ransomware.live/id/U2NrIENvbnRyYWN0b3JzQHBsYXk=)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Other_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [alanbiller.com listed by BrainCipher ransomware](https://www.ransomware.live/id/YWxhbmJpbGxlci5jb21AQnJhaW5DaXBoZXI=)
**Priority 66** · ransomware.live · UK relevant · _Ransomware, Not Found_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 3. [familywall.com listed by Kotik ransomware](https://www.ransomware.live/id/ZmFtaWx5d2FsbC5jb21AS290aWs=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Technology_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 4. [UK launches long-delayed National Cyber Action Plan](https://therecord.media/uk-national-cyber-action-plan)
**Priority 44** · The Record · UK relevant · _Nation-state / APT, Public sector_

**In plain English:** Government-backed hackers, usually after secrets, access, or disruption rather than quick cash.

**Do this:** Map the reported techniques to MITRE ATT&CK and check client detections cover them. Check if the NCSC has issued a joint advisory with indicators to hunt for.

**Enrich next:** Sector (Public sector) → tag every client in that sector and send them a short heads-up

### 5. [CISA Warns of Critical Microsoft Exchange Flaw Hackers Are Exploiting to Target Email Accounts](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html)
**Priority 44** · The Hacker News · KEV · EPSS 3% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-80325: Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-80325)
**Priority 41** · CISA KEV · KEV · EPSS 32% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-07): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [Microsoft Ends Year with Patches for 1541 CVEs Including Four Zero Days](https://www.infosecurity-magazine.com/news/microsoft-ends-year-patches-1541/)
**Priority 37** · Infosecurity Magazine · _Zero-day_

**In plain English:** A bug attackers found before the vendor could fix it, so there may be no patch yet.

**Do this:** Find out which clients run the product (asset inventory or Shodan/Censys search). Apply the vendor's workaround or mitigation until a patch ships.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 8. [Final Patch Tuesday of 2026 puts Microsoft on the naughty list with 1,329 CVEs, 2 zero-days](https://www.theregister.com/patches/2026/12/08/final-patch-tuesday-of-2026-puts-microsoft-on-the-naughty-list-with-1329-cves-2-zero-days/5315419)
**Priority 37** · The Register Security · _Zero-day_

**In plain English:** A bug attackers found before the vendor could fix it, so there may be no patch yet.

**Do this:** Find out which clients run the product (asset inventory or Shodan/Censys search). Apply the vendor's workaround or mitigation until a patch ships.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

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

### Enrichment drill: Sck Contractors listed by play ransomware

1. Search Companies House for 'Sck Contractors'. Note its SIC code, size and registered region.
2. Look up play on ransomware.live. How many UK victims has it listed this year?
3. Search 'play initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
