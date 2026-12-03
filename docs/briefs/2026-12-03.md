# Threat Intel Field Brief: Thursday 03 December 2026

_TLP:CLEAR · generated 05:13 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: Company #308 listed by N0n ransomware (priority 65).
- 5 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Energy & Utilities, Not Found).
- 9 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [Company #308 listed by N0n ransomware](https://www.ransomware.live/id/Q29tcGFueSAjMzA4QE4wbg==)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Retail, Not Found_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 2. [Company #295 listed by N0n ransomware](https://www.ransomware.live/id/Q29tcGFueSAjMjk1QE4wbg==)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Not Found_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [B... P... listed by SilentRansomGroup ransomware](https://www.ransomware.live/id/Qi4uLiBQLi4uQFNpbGVudFJhbnNvbUdyb3Vw)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Energy & Utilities_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [Outsourced IT? Make Cyber Essentials easier](https://www.ncsc.gov.uk/blogs/outsourced-it-make-cyber-essentials-easier)
**Priority 51** · NCSC UK · UK relevant

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 5. [CVE-2026-120705: OSGeo GeoServer XML Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-120705)
**Priority 49** · CISA KEV · KEV · EPSS 71% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-11-30): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [UK Security Agencies Warn of Major Shift in AI’s Offensive Capabilities](https://www.infosecurity-magazine.com/news/uk-security-agencies-warn-shift/)
**Priority 43** · Infosecurity Magazine · UK relevant

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Add a TLP label and an Admiralty rating (source reliability + credibility) before sharing

### 7. [NCSC advises urgent action on migration to post-quantum cryptography](https://www.ncsc.gov.uk/news/ncsc-advises-urgent-action-on-migration-to-post-quantum-cryptography)
**Priority 41** · NCSC UK · UK relevant · _Finance_

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Sector (Finance) → tag every client in that sector and send them a short heads-up

### 8. [FCA Chief Warns UK Financial Sector Not Ready for Cyber Crisis](https://www.infosecurity-magazine.com/news/fca-dont-wait-crisis-before/)
**Priority 40** · Infosecurity Magazine · UK relevant · _Finance_

**In plain English:** General security news worth knowing.

**Do this:** Skim it and note whether any client uses the vendor or product mentioned.

**Enrich next:** Sector (Finance) → tag every client in that sector and send them a short heads-up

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

### Lesson 337: Traffic Light Protocol (TLP 2.0)

TLP labels tell the reader who they may share information with. TLP:CLEAR = anyone. TLP:GREEN = your community, not public. TLP:AMBER = your organisation and its clients who need to know. TLP:AMBER+STRICT = your organisation only. TLP:RED = named recipients only, no further sharing.

> **Think of it like this:** Like party invitations: CLEAR is a public poster, GREEN is the group chat, AMBER is your family, RED is a whisper to one person.

**UK angle:** UK information sharing groups and NCSC partners use TLP. Labelling your client briefs correctly shows maturity and keeps you trusted.

**Enrichment tip:** Enrichment can change the TLP. Mixing a public IOC with a client's internal log data makes the result sensitive, so label it AMBER or stricter.

**Try it today:** Decide a TLP label for today's brief if you forwarded it to a client. What would change if you added their log data?

**Quiz:** Which TLP label means 'share with anyone, publicly'?  
_Answer:_ TLP:CLEAR.

**Word of the day: IOA** · Indicator of Attack. Behaviour showing an attack in progress.

### Review (spaced repetition)

- **The Admiralty Code: grading sources** (1d ago): In the grade 'B2', what does the B describe and what does the 2 describe? _Answer: B is source reliability (usually reliable). 2 is information credibility (probably true)._
- **The NCSC and what it gives you for free** (3d ago): Which UK intelligence agency is the NCSC part of? _Answer: GCHQ._
- **Critical national infrastructure and NIS** (7d ago): What is the NCSC framework used to assess many NIS-regulated organisations? _Answer: The Cyber Assessment Framework (CAF)._

### Enrichment drill: Company #308 listed by N0n ransomware

1. Search Companies House for 'Company #308'. Note its SIC code, size and registered region.
2. Look up N0n on ransomware.live. How many UK victims has it listed this year?
3. Search 'N0n initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
