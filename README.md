# SOC Enterprise Investigation

> **A realistic end-to-end Security Operations Center (SOC) investigation simulating an enterprise cyberattack from initial compromise through detection, analysis, containment, and lessons learned.**

---

## Project Overview

This project demonstrates how a SOC analyst investigates a real-world cyberattack using enterprise security tools and industry-standard methodologies.

The investigation follows the complete attack lifecycle, from the initial phishing email to incident response and recovery.

---

## Objectives

- Simulate an enterprise cyberattack
- Investigate security events using SIEM
- Perform log analysis and threat hunting
- Detect malicious activity
- Extract Indicators of Compromise (IOCs)
- Map attacker techniques to MITRE ATT&CK
- Produce a professional incident report

---

## Lab Environment

| Component | Purpose |
|-----------|---------|
| Windows 11 | Victim workstation |
| Kali Linux | Attacker machine |
| Ubuntu Server | Supporting Linux host |
| Security Onion | Network monitoring and detection |
| Splunk | SIEM and log analysis |
| Sysmon | Windows endpoint logging |
| Zeek | Network visibility |
| Suricata | Intrusion Detection System |
| Wireshark | Packet analysis |

---

## Investigation Workflow

```
Phishing Email
      │
      ▼
Initial Access
      │
      ▼
PowerShell Execution
      │
      ▼
Persistence
      │
      ▼
Network Communication
      │
      ▼
SOC Detection
      │
      ▼
Threat Hunting
      │
      ▼
IOC Extraction
      │
      ▼
MITRE ATT&CK Mapping
      │
      ▼
Incident Response
      │
      ▼
Lessons Learned
```

---

## Repository Structure

```
SOC-Enterprise-Investigation/

├── Architecture/
├── Detection-Rules/
│   ├── Sigma/
│   ├── Splunk/
│   └── YARA/
├── Incident-Report/
├── IOC/
├── Lessons-Learned/
├── Logs/
│   ├── Linux/
│   ├── Suricata/
│   ├── Sysmon/
│   ├── Windows/
│   └── Zeek/
├── MITRE/
├── PCAP/
├── Screenshots/
└── Timeline/
```

---

## Skills Demonstrated

- Security Operations Center (SOC)
- Incident Response
- Threat Hunting
- SIEM Analysis
- Log Analysis
- Network Security Monitoring
- Detection Engineering
- Linux Administration
- Windows Security
- Python Automation
- MITRE ATT&CK
- IOC Analysis

---

## Current Status

**Phase 1 — Project Planning** 🚧

The investigation environment is currently being prepared.

Upcoming phases include:

- Lab Architecture
- Attack Simulation
- Detection Engineering
- Threat Hunting
- Incident Investigation
- Executive Report

---

## Author

**Sanchit**

GitHub: https://github.com/3v1l1
