# Threat Intel Field Brief: Sunday 13 December 2026

_TLP:CLEAR · generated 20:01 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: CVE-2026-142748: Microsoft .NET Framework Code Injection Vulnerability (priority 65).
- 12 vulnerabilities added to CISA KEV this week, 1 linked to ransomware. Check clients run none of them.
- 1 UK organisations named on ransomware leak sites (sectors: Professional Services).
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [CVE-2026-142748: Microsoft .NET Framework Code Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-142748)
**Priority 65** · CISA KEV · KEV · EPSS 100% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-12): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [Directions Group listed by interlock ransomware](https://www.ransomware.live/id/RGlyZWN0aW9ucyBHcm91cEBpbnRlcmxvY2s=)
**Priority 61** · ransomware.live · UK relevant · _Ransomware, Professional Services_

**In plain English:** Criminals lock (encrypt) or steal a company's files, then demand money.

**Do this:** Check whether any client shares the victim's sector, suppliers or software. Confirm clients have offline or immutable backups and have tested a restore.

**Enrich next:** Victim → Companies House (sector SIC code, size, directors) → which clients share suppliers or sector

### 3. [CVE-2026-105519: Microsoft Windows Improper Resolution of Path Equivalence Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-105519)
**Priority 46** · CISA KEV · KEV · EPSS 55% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-13): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [CVE-2026-145693: Microsoft Exchange Server Improper Neutralization of Input During Web Page Generation (Cross-site Scripting) Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145693)
**Priority 40** · CISA KEV · KEV · EPSS 24% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-10): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-136858: JetBrains TeamCity Authorization Bypass Through User-Controlled Key Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-136858)
**Priority 37** · CISA KEV · KEV · EPSS 11% · _Exploited vuln, Fraud / Scam_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-13): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-145717: F5 BIG-IP APM Improper Neutralization of Directives in Dynamically Evaluated Code ('Eval Injection') Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-145717)
**Priority 37** · CISA KEV · KEV · EPSS 12% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-12): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-131530: Cisco Secure Email Gateway Improper Neutralization of Directives in Dynamically Evaluated Code Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-131530)
**Priority 37** · CISA KEV · KEV · EPSS 10% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-12): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-140097: Vite Improper Encoding or Escaping of Output Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)
**Priority 36** · CISA KEV · KEV · EPSS 4% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-14): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 347: The Diamond Model

The Diamond Model describes every intrusion with four corners: Adversary (who), Capability (their tools), Infrastructure (servers, domains) and Victim (who was hit). If you know one corner, you can pivot to the others.

> **Think of it like this:** A crime scene board: suspect, weapon, getaway car, victim, with string between them.

**UK angle:** For a UK ransomware victim: Victim from the leak site, Adversary = the gang, Capability = their ransomware, Infrastructure = their C2 and leak site. Each corner is an enrichment job.

**Enrichment tip:** Organise enrichment notes under the four corners. It shows at a glance which corner you know least about.

**Try it today:** Fill in a diamond for one ransomware entry in today's brief. Which corners are empty?

**Quiz:** Name the four corners of the Diamond Model.  
_Answer:_ Adversary, Capability, Infrastructure, Victim.

**Word of the day: Phishing** · Tricking people with fake messages into giving up passwords, money or access.

### Review (spaced repetition)

- **MITRE ATT&CK in five minutes** (1d ago): What is the difference between a tactic and a technique? _Answer: A tactic is the goal (why). A technique is the method used to reach it (how)._
- **Passive DNS and certificate transparency** (3d ago): What is 'pivoting' in threat intel? _Answer: Using one known indicator to discover related indicators, for example from a domain to its IP to other domains on that IP._
- **Priority Intelligence Requirements (PIRs)** (7d ago): Why do PIRs make enrichment faster? _Answer: They tell you which context matters, so you only enrich what answers the client's questions._

### Enrichment drill: CVE-2026-142748: Microsoft .NET Framework Code Injection Vulnerability

1. Open nvd.nist.gov/vuln/detail/CVE-2026-142748. Note the CVSS score and affected product.
2. Check CVE-2026-142748 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
