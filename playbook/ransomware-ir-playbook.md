# Ransomware Incident Response Playbook

**Environment:** Windows Server 2022 core production systems (Active Directory, file servers, SQL Server, application servers), Splunk SIEM, EDR on all servers, offline/immutable backup tier.
**Framework:** NIST SP 800-61 incident response life cycle, aligned with the CSF 2.0 functions in SP 800-61r3.

---

## 1. Roles and Responsibilities

| Role | Responsibilities |
|---|---|
| IR Lead (Incident Commander) | Owns the incident, declares severity, coordinates teams, briefs executives |
| SOC Level 1 Analyst | Triages SIEM alerts, runs the initial checklist, opens the case, escalates |
| SOC Level 2 / Forensics | Scopes the intrusion, preserves evidence, builds the timeline and IOCs |
| Windows / AD Administrators | Isolates servers, disables accounts, resets credentials, rebuilds hosts |
| Backup Administrator | Protects, validates and restores backups; confirms restore points are clean |
| Legal and Privacy | Breach-reporting obligations, law enforcement, cyber insurance |
| Communications | Internal, customer and media messages through approved channels |
| Executive Sponsor | Business decisions, including downtime tolerance and any ransom question |

## 2. Severity Classification

| Severity | Trigger | Response time |
|---|---|---|
| **1 – Critical** | Encryption in progress, ransom note, or any [Inhibit System Recovery](../detections/inhibit-system-recovery.spl) hit | Automated isolation; IR Lead paged within 15 minutes |
| **2 – High** | [Risk-based precursor](../detections/risk-based-precursors.spl) alert or privileged account compromise | L2 investigation within 1 hour |
| **3 – Medium** | Single suspicious indicator, no corroboration | Investigated within the shift |

## 3. Response Phases

### Phase 1 – Preparation
- 3-2-1 backups with at least one **offline or immutable** copy that domain credentials cannot delete; quarterly restore tests for domain controllers and SQL Server.
- Separate privileged accounts, Windows LAPS, MFA for remote access, restricted RDP/SMB between servers.
- Audit policies enabled before an incident: command-line process auditing (4688) and PowerShell script block logging (4104).
- Known-good server build image, out-of-band contact list, tabletop exercise twice a year.

### Phase 2 – Detection and Analysis
1. Confirm the alert: review the process tree, parent process and command line (Sysmon 1 / 4688).
2. Scope: search for the same hash, file name, account and source IP across all hosts.
3. Identify the variant from the ransom note and extension; check threat intelligence for decryptors.
4. Check for exfiltration in firewall and proxy logs in the days before encryption.
5. Preserve evidence: capture memory and key logs before rebuilding; record every action.

### Phase 3 – Containment
- **Isolate through the EDR rather than powering off**, preserving memory evidence.
- Disable compromised accounts; if domain admin is suspected, reset privileged passwords and reset `krbtgt` **twice**.
- Block IOCs at EDR, firewall and DNS; restrict east-west SMB and RDP; disconnect backup systems.

### Phase 4 – Eradication
- **Rebuild** compromised servers from the known-good image rather than cleaning them.
- Remove every persistence mechanism found (scheduled tasks, services, rogue accounts, malicious GPOs).
- Close the initial access vector (patch the exploited appliance, disable exposed RDP).

### Phase 5 – Recovery
- Restore in dependency order: domain controllers and DNS → core infrastructure → SQL Server → application servers → file servers.
- Scan each restore point for the incident's IOCs before use.
- Heightened SIEM monitoring for 30 days, with this incident's IOCs added as detections.

### Phase 6 – Post-Incident Activity
- Lessons-learned review within two weeks: root cause, detection and response times, what failed.
- Feed findings into detections, hardening and this playbook; track MTTD and MTTC.

## 4. Key Decisions and Obligations (Canada)
- **Ransom payment:** an executive and legal decision, not the SOC's. Strongly discouraged; payment does not guarantee decryption or deletion of stolen data.
- **Law enforcement:** report to local police, the Canadian Anti-Fraud Centre and the Canadian Centre for Cyber Security.
- **Privacy:** where a breach creates a real risk of significant harm, PIPEDA requires reporting to the Office of the Privacy Commissioner and notifying affected individuals.
- **Cyber insurance:** notify early; many policies require approved IR providers.
