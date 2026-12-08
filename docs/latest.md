# Threat Intel Field Brief: Tuesday 08 December 2026

_TLP:CLEAR · generated 16:52 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: familywall.com listed by Kotik ransomware (priority 71).
- 5 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 3 UK organisations named on ransomware leak sites (sectors: Healthcare, Technology).
- 2 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [familywall.com listed by Kotik ransomware](https://www.ransomware.live/id/ZmFtaWx5d2FsbC5jb21AS290aWs=)
**Priority 71** · ransomware.live · UK relevant · _Ransomware, Technology_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 2. [homeinstead.co.uk listed by lockbit5 ransomware](https://www.ransomware.live/id/aG9tZWluc3RlYWQuY28udWtAbG9ja2JpdDU=)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Domain → WHOIS / Nominet for .uk, passive DNS, certificate transparency (crt.sh)

### 3. [Avery Healthcare listed by 2027 Dataleaks ransomware](https://www.ransomware.live/id/QXZlcnkgSGVhbHRoY2FyZUAyMDI3IERhdGFsZWFrcw==)
**Priority 65** · ransomware.live · UK relevant · _Ransomware, Health / NHS, Healthcare_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 4. [CISA Warns of Critical Microsoft Exchange Flaw Hackers Are Exploiting to Target Email Accounts](https://thehackernews.com/2026/12/cisa-warns-of-critical-microsoft.html)
**Priority 54** · The Hacker News · KEV · EPSS 3% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-80325: Ping Identity PingIDM Incorrect Permission Assignment for Critical Resource Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-80325)
**Priority 41** · CISA KEV · KEV · EPSS 32% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-07): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-139934: Microsoft Azure API Management Incorrect Authorization Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-139934)
**Priority 36** · CISA KEV · KEV · EPSS 4% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-07): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-80326: Ping Identity PingIDM Improper Preservation of Permissions Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-80326)
**Priority 36** · CISA KEV · KEV · EPSS 3% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-07): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [SIM swap fraud: how criminals use phone numbers to access your online accounts](https://www.ncsc.gov.uk/blogs/sim-swap-fraud-how-criminals-use-phone-numbers-to-access-your-online-accounts)
**Priority 35** · NCSC UK · _Fraud / Scam, Identity / MFA_

**In plain English:** Tricks aimed at stealing money, often by pretending to be a trusted brand or person.

**Do this:** Watch for lookalike domains of client brands (typosquats). UK victims report to Action Fraud (England, Wales, NI) or Police Scotland.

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

### Lesson 342: IPs, ASNs and RIPE

Every public IP belongs to a network called an Autonomous System, identified by an ASN (for example AS2856 is BT). RIPE NCC is the registry for Europe, including the UK. RIPEstat (stat.ripe.net) shows who owns an IP, its ASN, country and routing history for free.

> **Think of it like this:** The IP is a house number. The ASN is the estate or landlord who owns the whole street.

**UK angle:** Knowing whether a malicious IP sits in a UK ASN changes the response. UK hosting means UK law enforcement and UK providers can act, and it may mean a compromised UK business rather than attacker-owned infrastructure.

**Enrichment tip:** Always add ASN name and country to an IP. Flag known residential ISPs (BT, Sky, Virgin Media) because these IPs are often compromised home devices or proxies, not attacker servers.

**Try it today:** Look up one C2 IP from today's Feodo list on stat.ripe.net. Who owns it?

**Quiz:** Which regional registry covers UK IP addresses?  
_Answer:_ RIPE NCC.

**Word of the day: Lateral movement** · An attacker moving from the first machine they took over to other machines in the network.

### Review (spaced repetition)

- **Companies House as an enrichment source** (1d ago): What does a SIC code tell you about a company? _Answer: Its industry or type of business activity._
- **The intelligence cycle** (3d ago): Which two stages of the cycle are most often skipped? _Answer: Direction (setting requirements) and Feedback._
- **NCSC Early Warning: free enrichment for UK clients** (7d ago): What two kinds of asset does an organisation register with Early Warning? _Answer: IP addresses and domain names._

### Enrichment drill: familywall.com listed by Kotik ransomware

1. Search Companies House for 'familywall.com'. Note its SIC code, size and registered region.
2. Look up Kotik on ransomware.live. How many UK victims has it listed this year?
3. Search 'Kotik initial access' to find how they usually break in (ATT&CK tactic TA0001).
4. Which of your clients share this sector or region? Write a two-line BLUF heads-up for them.
5. Grade your sources with the Admiralty Code, for example C3 for a leak-site claim.

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
