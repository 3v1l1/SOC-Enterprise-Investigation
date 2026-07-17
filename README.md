# SOC Enterprise Investigation

> A practical Security Operations Center (SOC) home lab built with Security Onion to develop hands-on skills in security monitoring, endpoint detection, threat hunting, and incident response.

---

# Project Overview

This repository documents the design, deployment, and ongoing development of a realistic SOC home lab.

The lab uses **Security Onion** as the central monitoring platform while Windows and Linux endpoints generate security telemetry for investigation. The environment is designed to provide practical experience with endpoint monitoring, network visibility, log analysis, detection engineering, and incident response.

Rather than following a step-by-step walkthrough, this repository documents the actual deployment process, troubleshooting, lessons learned, and investigations performed while building the lab.

---

# Lab Architecture

The SOC lab is distributed across two physical laptops connected through the local network.

## Physical Host 1

### ASUS ROG Strix G531GT

| Component | Value |
|-----------|-------|
| Operating System | openSUSE Tumbleweed |
| Processor | Intel Core i5-9300H |
| Memory | 16 GB DDR4 |
| Hypervisor | Oracle VirtualBox |

### Virtual Machine

**Security Onion 2.4.211**

Services running:

- Elasticsearch
- Kibana
- Fleet Server
- Zeek
- Suricata
- Docker
- Nginx

VM Configuration

| Component | Configuration |
|-----------|---------------|
| CPU | 4 vCPUs |
| Memory | 10.7 GB |
| Storage | 100 GB Dynamic VDI |
| Network | Bridged Adapter |
| Promiscuous Mode | Allow All |

---

## Physical Host 2

### Lenovo ThinkPad

| Component | Value |
|-----------|-------|
| Operating System | Zorin OS |
| Processor | Intel Core i7 (8th Generation) |
| Memory | 16 GB DDR4 |
| Hypervisor | Oracle VirtualBox |

### Virtual Machines

### Windows 10

Purpose

- Elastic Agent
- Sysmon
- Endpoint telemetry
- PowerShell testing

---

### Ubuntu Server

Purpose

- Elastic Agent
- Linux endpoint monitoring
- SSH authentication testing
- System log collection

---

### Kali Linux

Purpose

- Attack simulation
- Network reconnaissance
- Penetration testing
- Offensive security testing
- Attack traffic generation

---

The ThinkPad is also used to access the Security Onion web interface during investigations.

---

# Lab Diagram

```text
                    Internet / Local Network
                             │
                             ▼

+------------------------------------------------------+
| ASUS ROG Strix G531GT                                |
| openSUSE Tumbleweed                                  |
| Oracle VirtualBox                                    |
|                                                      |
| Security Onion 2.4.211                               |
| • Elasticsearch                                      |
| • Kibana                                             |
| • Fleet Server                                       |
| • Zeek                                               |
| • Suricata                                           |
| • Docker                                             |
+--------------------------+---------------------------+
                           │
                    Local Network
                           │
             +-------------+-------------+
             |                           |
      +--------------+            +--------------+
      | Windows 10   |            | Ubuntu Server|
      | ElasticAgent |            | ElasticAgent |
      | Sysmon       |            | SSH Logs     |
      +--------------+            +--------------+
             ▲                           ▲
             |                           |
             +-------------+-------------+
                           |
                    +--------------+
                    | Kali Linux   |
                    | Attacker VM  |
                    +--------------+

             (Hosted on Lenovo ThinkPad)
```

---

# Technologies

## Security Monitoring

- Security Onion
- Elasticsearch
- Kibana
- Fleet
- Elastic Agent

## Network Security

- Zeek
- Suricata

## Endpoint Monitoring

- Sysmon
- Windows Event Logs
- Linux Authentication Logs

## Virtualization

- Oracle VirtualBox

## Operating Systems

- openSUSE Tumbleweed
- Zorin OS
- Windows 10
- Ubuntu Server
- Kali Linux

---

# Current Progress

- ✅ Security Onion successfully deployed
- ✅ Fleet Server configured
- ✅ Windows endpoint enrolled
- ✅ Ubuntu endpoint enrolled
- ✅ Elastic Agents healthy
- ✅ PowerShell telemetry validated
- ✅ Linux SSH telemetry validated
- ✅ Initial Elastic detections verified
- 🚧 Enterprise attack simulation in progress
- 🚧 Incident investigation documentation in progress

The lab is fully operational and is currently being used to generate telemetry, validate detections, and document realistic SOC investigations.

---

# Repository Structure

```text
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
├── Notes/
│   ├── 00-project-overview.md
│   ├── 01-lab-architecture.md
│   ├── 02-security-onion-deployment.md
│   ├── 03-endpoint-deployment.md
│   └── 04-troubleshooting.md
├── PCAP/
├── Screenshots/
└── Timeline/
```

---

# Documentation

Detailed project documentation is available in the **Notes** directory.

- [Project Overview](Notes/00-project-overview.md)
- [Lab Architecture](Notes/01-lab-architecture.md)
- [Security Onion Deployment](Notes/02-security-onion-deployment.md)
- [Endpoint Deployment](Notes/03-endpoint-deployment.md)
- [Troubleshooting & Lessons Learned](Notes/04-troubleshooting.md)

---

# Skills Demonstrated

- Security Operations Center (SOC)
- SIEM Administration
- Security Onion Deployment
- Elastic Stack Administration
- Fleet Management
- Endpoint Monitoring
- Log Analysis
- Detection Engineering
- Threat Hunting
- Incident Response
- Linux Administration
- Windows Security
- Network Security Monitoring
- MITRE ATT&CK Mapping
- IOC Analysis
- Virtual Lab Design

---

# Future Work

- Simulate phishing attacks
- Perform brute-force attack simulations
- Conduct network reconnaissance using Kali Linux
- Develop Sigma detection rules
- Create Splunk detection content
- Write YARA rules
- Build timeline-based investigations
- Produce executive and technical incident reports
- Expand MITRE ATT&CK mapping
- Document additional threat hunting scenarios

---

# License

This repository is provided for educational purposes. The documentation and lab design may be referenced for learning with appropriate attribution.

---

# Disclaimer

All testing documented in this repository was performed inside an isolated virtual laboratory owned and controlled by the author. The project is intended solely for educational, defensive security, and professional development purposes.
