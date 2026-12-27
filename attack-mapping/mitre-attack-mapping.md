# MITRE ATT&CK Mapping – Ransomware Against a Retail Chain

Scenario: a coffeehouse chain with hundreds of stores across the U.S. and Canada, using store POS systems, a corporate network, web and mobile ordering, customer data stores and cloud-hosted services.

| # | Tactic | Technique | How it appears in this environment | Detection in this repo |
|---|---|---|---|---|
| 1 | Initial Access | T1566 Phishing · T1199 Trusted Relationship | Malicious email to a store manager, or entry through a compromised cloud/SaaS supplier | – (email security, vendor risk) |
| 2 | Execution | T1059.001 PowerShell | Hidden script on a head-office workstation downloads tools | Script block logging (4104) |
| 3 | Persistence | T1053.005 Scheduled Task | Task relaunches the malware at every logon | [Risk-based precursors](../detections/risk-based-precursors.spl), [hunting query 3](../hunting/lab-investigation-queries.spl) |
| 4 | Privilege Escalation | T1078 Valid Accounts | Stolen IT administrator credentials | Logon monitoring (4624/4625) |
| 5 | Credential Access | T1003 OS Credential Dumping | Passwords harvested from domain controllers | EDR / LSASS access alerts |
| 6 | Defense Evasion | T1036 Masquerading · T1562.001 Impair Defenses | Malware named like trusted software; Defender switched off | [Risk-based precursors](../detections/risk-based-precursors.spl) (5001, 1102) |
| 7 | Lateral Movement | T1021.001 Remote Desktop Protocol | Spread from corporate network to store servers | Logon type 10 correlation |
| 8 | Command and Control | T1071 Application Layer Protocol | Beacons to attacker server over common ports | [Hunting query 1](../hunting/lab-investigation-queries.spl) |
| 9 | Exfiltration | T1567.002 Exfiltration to Cloud Storage | Customer and loyalty data uploaded before encryption | Proxy/firewall egress volume |
| 10 | Impact | T1490 Inhibit System Recovery · T1486 Data Encrypted for Impact | Backups deleted, then POS, ordering and payroll encrypted | [Inhibit recovery](../detections/inhibit-system-recovery.spl), [mass encryption](../detections/mass-file-encryption.spl) |

**Key insight:** encryption is the *last* step. Most of the attack happens before any customer notices, which is the window these detections are built to use.
