# Security Onion Deployment

## Objective

Deploy Security Onion as the central monitoring platform for the SOC lab.

---

# Installation

The Security Onion ISO was installed inside Oracle VirtualBox on the ROG host system.

After installation, the platform was allowed to initialize all Docker containers and core services before verification.

---

# Verification

The following commands were used to verify the deployment.

```bash
sudo so-status

docker ps

sudo so-elasticsearch-query _cluster/health?pretty
```

Verification confirmed:

- Docker containers running
- Elasticsearch healthy
- Fleet Server operational
- Kibana available
- Zeek operational
- Suricata operational

---

# Fleet Configuration

Fleet Server was configured to manage endpoint agents.

The Fleet interface was used to:

- Create agent policies
- Enroll Windows endpoint
- Enroll Ubuntu endpoint
- Monitor agent health

---

# Security Onion Dashboard

The Security Onion Grid dashboard was used to monitor:

- Container status
- Elasticsearch
- Fleet
- Docker
- Resource utilization

---

# Lessons Learned

- Docker services require additional startup time.
- Health verification is more reliable than installer messages.
- Proper VM resource allocation significantly improves platform stability.

---

# Screenshots

- 01-security-onion-installation-validation.png
- 06-elastic-fleet-agent-status.png
- 14-security-onion-grid-overview.png

---

# Status

✅ Successfully deployed
