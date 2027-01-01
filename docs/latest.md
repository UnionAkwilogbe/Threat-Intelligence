# Threat Intel Field Brief: Friday 01 January 2027

_TLP:CLEAR · generated 13:46 UK time · last 36 hours_

## Your morning in 30 seconds

- Read first: CISA Orders Federal Agencies to Patch HaloPSA by January 3 Amid Active Exploitation (priority 53).
- 16 vulnerabilities added to CISA KEV this week. Check clients run none of them.
- 1 stories with strong UK relevance.
- 1 botnet C2 servers tracked on UK networks. Block and hunt for them.

## Top 8 for your UK clients

### 1. [CISA Orders Federal Agencies to Patch HaloPSA by January 3 Amid Active Exploitation](https://thehackernews.com/2027/01/cisa-orders-federal-agencies-to-patch.html)
**Priority 53** · The Hacker News · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 2. [CVE-2020-15175: GLPI Project / Teclib GLPI Teclib GLPI Files or Directories Accessible to External Parties Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2020-15175)
**Priority 49** · CISA KEV · KEV · EPSS 70% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2027-01-01): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 3. [Third VMware vCenter Flaw Flagged as Exploited in Two Months](https://www.securityweek.com/third-vmware-vcenter-flaw-flagged-as-exploited-in-two-months/)
**Priority 43** · SecurityWeek · KEV · EPSS 2% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 4. [CISA Flags 8 Actively Exploited Flaws in Trellix HX, VMware vCenter, and PaperCut](https://thehackernews.com/2026/12/cisa-flags-8-actively-exploited-flaws.html)
**Priority 43** · The Hacker News · KEV · EPSS 1% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV: patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 5. [CVE-2026-139968: Six Apart Movable Type Code Injection Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-139968)
**Priority 37** · CISA KEV · KEV · EPSS 9% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-31): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 6. [CVE-2026-160619: PaperCut MF Deserialization of Untrusted Data Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-160619)
**Priority 36** · CISA KEV · KEV · EPSS 4% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2027-01-02): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 7. [CVE-2026-161211: Validator Nu.Validator Improper Control of Generation of Code Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-161211)
**Priority 36** · CISA KEV · KEV · EPSS 6% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2027-01-01): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

**Enrich next:** CVE → EPSS + KEV + vendor advisory → which client assets run it (Shodan/Censys query filtered to country:GB)

### 8. [CVE-2026-152654: SonicWall SMA1000 Appliances Authentication Bypass Using an Alternate Path or Channel Vulnerability](https://nvd.nist.gov/vuln/detail/CVE-2026-152654)
**Priority 36** · CISA KEV · KEV · EPSS 7% · _Exploited vuln_

**In plain English:** Attackers are already using this weakness in real attacks, not just in theory.

**Do this:** On CISA KEV (US federal patch deadline 2026-12-31): patch or mitigate for UK clients now, do not wait. Treat as patch-now: check the CISA KEV due date and the EPSS score.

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

### Lesson 366: CVSS vs EPSS vs KEV

CVSS (0-10) says how bad a bug could be if exploited. EPSS (0-1, from FIRST.org) estimates the chance it will be exploited in the next 30 days. KEV (CISA's Known Exploited Vulnerabilities list) says it is already being exploited. Severity, likelihood, reality.

> **Think of it like this:** CVSS is how deep the river is. EPSS is the chance it floods this month. KEV is: it is flooding now.

**UK angle:** Cyber Essentials requires critical and high-risk updates to be applied within 14 days. Using KEV and EPSS helps clients decide which of those to do on day one rather than day fourteen.

**Enrichment tip:** Never send a CVE to a client with only a CVSS score. Always add EPSS percentile and KEV status, plus whether they run the product.

**Try it today:** Look at the vulnerability table in today's brief. Find the CVE with the highest EPSS. Is it on KEV? What product is it?

**Quiz:** Which of the three tells you a vulnerability is already being used in real attacks?  
_Answer:_ KEV. CVSS is severity and EPSS is predicted likelihood.

**Word of the day: CAF** · Cyber Assessment Framework. NCSC's framework for assessing organisations running essential services.

### Review (spaced repetition)

- **The Pyramid of Pain** (1d ago): Which is harder for an attacker to change: an IP address or a technique (TTP)? _Answer: A technique. TTPs sit at the top of the pyramid because changing them means changing how the attacker works._
- **Critical national infrastructure and NIS** (3d ago): What is the NCSC framework used to assess many NIS-regulated organisations? _Answer: The Cyber Assessment Framework (CAF)._
- **Writing for clients: BLUF** (7d ago): What does BLUF stand for? _Answer: Bottom Line Up Front._

### Enrichment drill: CISA Orders Federal Agencies to Patch HaloPSA by January 3 Amid Active Exploitation

1. Open nvd.nist.gov/vuln/detail/CVE-2026-160777. Note the CVSS score and affected product.
2. Check CVE-2026-160777 on the CISA KEV list and its EPSS score at first.org/epss. Severity vs likelihood vs reality?
3. Find the vendor's own advisory. Is there a patch or only a workaround?
4. Search Shodan or Censys for the product with country:GB. How exposed is the UK?
5. Write a BLUF: which clients, what action, by when (Cyber Essentials allows 14 days, KEV says sooner).

---
Sources healthy: 14/17 (failed: ICO enforcement (UK regulator), URLhaus, ThreatFox)
