# Lab Architecture
## Overview

The SOC lab is distributed across two physical laptops connected through the local network.

The ROG laptop hosts the Security Onion Manager, which provides centralized monitoring, log collection, detection, and analysis. The ThinkPad hosts multiple virtual machines that simulate enterprise systems, including Windows and Linux endpoints, as well as a Kali Linux attacker machine used to generate realistic attack traffic.

This distributed architecture provides a realistic environment for practicing detection engineering, threat hunting, and incident response.
---

# Physical Host 1

## ASUS ROG Strix G531GT

| Component | Value |
|-----------|-------|
| Operating System | openSUSE Tumbleweed |
| Processor | Intel Core i5-9300H |
| Memory | 16 GB DDR4 |
| Hypervisor | Oracle VirtualBox |

---

## Virtual Machine

### Security Onion Manager

| Component | Configuration |
|-----------|---------------|
| Version | Security Onion 2.4.211 |
| CPU | 4 vCPUs |
| Memory | 10.7 GB |
| Storage | 100 GB Dynamic VDI |
| Network | Bridged Adapter |
| Promiscuous Mode | Allow All |

---

## Services Hosted

- Elasticsearch
- Kibana
- Fleet Server
- Elastic Agent Management
- Zeek
- Suricata
- Docker

---

# Physical Host 2

## Lenovo ThinkPad

| Component | Value |
|-----------|-------|
| Operating System | Zorin OS |
| Processor | Intel Core i7 (8th Generation) |
| Memory | 16 GB DDR4 |
| Hypervisor | Oracle VirtualBox |

---

## Virtual Machines

### Windows 10

Purpose

- Endpoint telemetry
- Elastic Agent
- PowerShell testing
- Security event generation

---

### Ubuntu Server

Purpose

- Linux endpoint monitoring
- SSH authentication testing
- System log collection
- Elastic Agent


### Kali Linux

**Purpose**

- Attack simulation
- Security testing
- Network reconnaissance
- Penetration testing
- Offensive security tools
- Generating attack traffic for SOC investigations

---

# Web Interface

The Security Onion web interface is accessed from the ThinkPad through a web browser using the Security Onion Manager IP address.

---

# Screenshots

- 02-security-onion-vm-resources.png
- 03-security-onion-vm-cpu-memory-settings.png
- 04-security-onion-vm-network-configuration.png
- 07-windows-endpoint-lab-machine.png

---

## Result

The distributed SOC lab was successfully deployed with:

- Security Onion Manager
- Windows 10 endpoint
- Ubuntu Server endpoint
- Kali Linux attacker machine

This environment supports realistic attack simulations, endpoint monitoring, log analysis, threat hunting, and incident investigations.

**Status:** ✅ Completed
