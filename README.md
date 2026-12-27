![Ransomware Detection & IR Playbook](assets/readme-banner.png)

# Ransomware Detection & Incident Response Playbook

![Splunk](https://img.shields.io/badge/SIEM-Splunk-black) ![MITRE ATT&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red) ![NIST](https://img.shields.io/badge/IR-NIST%20SP%20800--61-blue) ![Windows](https://img.shields.io/badge/Platform-Windows%20Server%202022-0078D6)

A detection-engineering and incident-response project built from my graduate work in **Security Operations & Analytics** (MPS Informatics, Information Security Management, Northeastern University, Toronto).

It combines **Splunk detection rules**, a **hands-on SIEM investigation**, a **MITRE ATT&CK mapping** and a **NIST-aligned ransomware playbook** for a Windows Server 2022 environment.

---

## Why ransomware
Modern ransomware is the *last* stage of an intrusion. Attackers gain access, escalate privileges, move laterally, disable defences and delete backups before encrypting anything. Detecting only encryption is too late, so this project detects the steps **before** it.

## What's inside

| Folder | Contents |
|---|---|
| [`detections/`](detections) | Three production-style Splunk (SPL) detections with MITRE mapping, severity, data sources and tuning notes |
| [`hunting/`](hunting) | The pivot queries I used to trace a real attack chain in a Splunk lab |
| [`playbook/`](playbook) | Full ransomware IR playbook: roles, severity levels, six NIST phases, Canadian reporting obligations |
| [`attack-mapping/`](attack-mapping) | Ten ATT&CK tactics mapped to a retail scenario, linked to the detections |
| [`evidence/`](evidence) | Splunk screenshots from my hands-on investigation |
| [`docs/`](docs) | Case study: ransomware risk analysis for a coffee retail chain |

## Layered detection strategy

| Layer | Detection | MITRE | Severity |
|---|---|---|---|
| Early warning | [Risk-based precursor correlation](detections/risk-based-precursors.spl): scores new accounts, services, scheduled tasks, log clearing and Defender tampering per host; alerts when 3+ behaviours stack up in 24h | T1136, T1053.005, T1543.003, T1070.001, T1562.001 | High |
| Pre-encryption | [Inhibit System Recovery](detections/inhibit-system-recovery.spl): `vssadmin`, `wbadmin`, `bcdedit`, WMI shadow-copy deletion | T1490 | Critical → auto-isolate |
| Impact backstop | [Mass file modification](detections/mass-file-encryption.spl): one process writing 500+ files per minute | T1486 | Critical → auto-isolate |

## Hands-on investigation (Splunk lab)
Working in a Splunk SIEM with Sysmon and Windows event logs, I traced one attack chain end to end:

1. **Command and control (T1071):** a process disguised as `SharePoInt.exe` (capital *I*, masquerading as SharePoint, T1036) ran from `C:\Windows\Temp` and connected out on port 5678.

   ![C2 connection](evidence/01-c2-network-connection.png)

2. **Process and hash:** pivoting to Sysmon Event ID 1 revealed the parent process (`explorer.exe`) and MD5/SHA256 hashes for threat-intel lookups.

   ![Process creation](evidence/02-process-creation-hash.png)

3. **Persistence (T1053.005):** the attacker created a scheduled task named *"Office365 Install"* to relaunch the malware at every logon, retried it under another user, then queried it to confirm.

   ![Scheduled task persistence](evidence/03-scheduled-task-persistence.png)

**Finding:** execution, C2 and persistence happened on one host within five minutes. No single event proved compromise; **correlation** did. That insight drove the risk-based detection above.

## Skills demonstrated
`Splunk SPL` · `Sysmon` · `Windows Event Logs` · `Detection engineering` · `Threat hunting` · `MITRE ATT&CK` · `NIST SP 800-61` · `Incident response` · `Risk assessment` · `PIPEDA breach reporting`

## References
- Nelson, A., Rekhi, S., Scarfone, K., & Souppaya, M. (2025). *Incident response recommendations and considerations for cybersecurity risk management* (NIST SP 800-61r3). https://doi.org/10.6028/NIST.SP.800-61r3
- Cybersecurity and Infrastructure Security Agency. (2023). *#StopRansomware guide*. https://www.cisa.gov/stopransomware/ransomware-guide
- MITRE. (n.d.). *MITRE ATT&CK enterprise matrix*. https://attack.mitre.org/matrices/enterprise/
- Canadian Centre for Cyber Security. (2021). *Ransomware playbook* (ITSM.00.099). https://www.cyber.gc.ca/en/guidance/ransomware-playbook-itsm00099

## Note
Screenshots come from a training lab environment, not a production network. The case-study company is fictional. All analysis, detections and writing are my own.

## Author
**Wisdom Djam** · CompTIA Security+ · Microsoft SC-300
[LinkedIn](https://www.linkedin.com/in/wisdom-djam-680711266) · [GitHub](https://github.com/wisdomdjam-jpg)
