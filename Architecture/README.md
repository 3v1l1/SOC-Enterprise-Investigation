# Lab Architecture

## Overview

This document describes the architecture of the Security Onion home lab used throughout this project.

The lab is distributed across two physical laptops connected over the local network. One system hosts the Security Onion Manager, while the second system hosts multiple virtual machines that simulate monitored endpoints and an attacker machine. This architecture provides a practical environment for learning endpoint monitoring, network visibility, threat hunting, and incident response.

---

# Physical Infrastructure

## Host 1 — Security Monitoring Platform

| Component | Value |
|-----------|-------|
| Device | ASUS ROG Strix G531GT |
| Operating System | openSUSE Tumbleweed |
| Processor | Intel Core i5-9300H |
| Memory | 16 GB DDR4 |
| Hypervisor | Oracle VirtualBox |

### Virtual Machine

#### Security Onion Manager

| Component | Configuration |
|-----------|---------------|
| Version | Security Onion 2.4.211 |
| CPU | 4 vCPUs |
| Memory | 10.7 GB |
| Storage | 100 GB Dynamic VDI |
| Network | Bridged Adapter |
| Promiscuous Mode | Allow All |

### Services

- Elasticsearch
- Kibana
- Fleet Server
- Zeek
- Suricata
- Docker
- Nginx

---

## Host 2 — Endpoint & Attack Simulation Platform

| Component | Value |
|-----------|-------|
| Device | Lenovo ThinkPad |
| Operating System | Zorin OS |
| Processor | Intel Core i7 (8th Generation) |
| Memory | 16 GB DDR4 |
| Hypervisor | Oracle VirtualBox |

### Windows 10 Virtual Machine

Purpose

- Elastic Agent
- Sysmon
- Endpoint telemetry
- PowerShell testing
- Security event generation

---

### Ubuntu Server Virtual Machine

Purpose

- Elastic Agent
- Linux endpoint monitoring
- SSH authentication testing
- System log collection

---

### Kali Linux Virtual Machine

Purpose

- Attack simulation
- Network reconnaissance
- Vulnerability assessment
- Penetration testing
- Attack traffic generation

---

## Network Design

The Security Onion Manager serves as the central monitoring platform.

Windows 10 and Ubuntu Server are enrolled into Fleet using Elastic Agent, allowing endpoint telemetry to be collected and indexed in Elasticsearch.

Kali Linux is used to generate controlled attack traffic for validating detections and practicing incident response.

The Security Onion web interface is accessed from the ThinkPad using a web browser over the local network.

---

# Lab Workflow

```text
                   Local Network

        +-------------------------------+
        | Security Onion Manager         |
        |-------------------------------|
        | Fleet Server                  |
        | Elasticsearch                 |
        | Kibana                        |
        | Zeek                          |
        | Suricata                      |
        +---------------+---------------+
                        ▲
                        │
        +---------------+---------------+
        |                               |
        │ Elastic Agent                 │ Elastic Agent
        │                               │
+---------------+               +----------------+
| Windows 10    |               | Ubuntu Server |
| Sysmon        |               | SSH Logs      |
+---------------+               +----------------+
        ▲                               ▲
        |                               |
        +---------------+---------------+
                        |
                  Attack Traffic
                        |
                +----------------+
                | Kali Linux     |
                +----------------+
```

---

# Data Flow

1. User activity or simulated attacks generate security events on the monitored endpoints.
2. Elastic Agent forwards endpoint telemetry to Fleet.
3. Elasticsearch stores and indexes the collected data.
4. Kibana provides dashboards, searches, and investigation tools.
5. Zeek and Suricata monitor network activity and generate additional security telemetry.
6. Analysts investigate alerts and events through the Security Onion web interface.

---

# Project Scope

This architecture supports the following activities:

- Security Onion deployment
- Endpoint monitoring
- Windows security event analysis
- Linux authentication monitoring
- Network security monitoring
- Threat hunting
- Detection engineering
- Incident response practice
- Enterprise-style SOC investigations

---

# Future Expansion

Planned improvements include:

- Additional Windows and Linux endpoints
- Packet capture (PCAP) analysis
- Sigma detection rules
- Splunk detection content
- YARA rules
- MITRE ATT&CK mapping
- Timeline reconstruction
- Complete incident reports
