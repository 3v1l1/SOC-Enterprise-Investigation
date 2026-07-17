# Endpoint Deployment

## Objective

Deploy monitored endpoints and validate telemetry collection through Fleet and Elastic Agent.

---

# Windows Endpoint

Guest Operating System

Windows 10

Purpose

- Endpoint monitoring
- PowerShell testing
- Process monitoring
- Security event generation

---

## Components Installed

- Elastic Agent

---

## Validation

Verified:

- Fleet enrollment
- Healthy agent status
- Process telemetry
- PowerShell events

---

## Ubuntu Server

Guest Operating System

Ubuntu Server

Purpose

- Linux endpoint monitoring
- SSH testing
- Authentication logging
- System event collection

---

## Components Installed

- Elastic Agent

---

## Validation

Verified:

- Fleet enrollment
- SSH process telemetry
- Linux authentication logs
- System events

---

# Data Collected

Windows

- Process Creation
- PowerShell Commands
- Endpoint Events

Linux

- SSH Events
- Authentication Logs
- System Logs

---

# Screenshots

- 07-windows-endpoint-lab-machine.png
- 08-powershell-command-execution.png
- 09-ssh-process-events.png
- 10-ssh-authentication-events.png
- 11-ssh-security-alert.png
- 12-linux-system-auth-logs.png

---

# Result

Both monitored endpoints successfully transmitted security telemetry to Security Onion through Fleet and Elastic Agent.

**Status:** ✅ Completed
