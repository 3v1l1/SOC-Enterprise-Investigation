# SOC Lab Deployment: Troubleshooting & Lessons Learned

**Project:** Security Onion SOC Lab (Manager + Windows 10 & Ubuntu Elastic Agent endpoints)
**Environment:** Security Onion 2.4 (Elastic Stack 9.0.8), single-network lab (<lab-subnet>/24)

## Overview

Standing up a multi-host Security Onion lab surfaced a series of real-world networking, systems, and application-layer issues between agent enrollment and full "healthy" status in Fleet. This log documents the four most significant problems encountered, how each was diagnosed, and how it was resolved. The process reflects a standard SOC/sysadmin troubleshooting approach: isolate the layer (network → firewall → resource → application → certificate), gather evidence before acting, and change one variable at a time.

---

## Issue 1: Elastic Agents Timing Out During Fleet Enrollment

**Symptom**
New agents on client machines could not enroll with Fleet Server on port 8220. Connection attempts hung indefinitely with no error.

**Diagnosis**
- `tcpdump -ni any host <client-ip> and port 8220` on the manager showed repeated SYN packets arriving from the client with **no SYN-ACK response** — a clear sign of a silent drop, not a misconfigured client.
- `ss -tlnp | grep 8220` and `so-status` confirmed Fleet Server itself was running and listening correctly, ruling out a service outage.
- This pointed to the host-based firewall (`nftables`/`iptables`, managed by Security Onion's `so-firewall` tool) silently dropping traffic from IPs that hadn't been explicitly allow-listed.

**Root Cause**
Security Onion locks down all management ports by default. New client IPs must be explicitly added to the correct firewall **hostgroup** tied to each port/service. A hostgroup literally named `fleet` existed but was not actually wired to port 8220 in the underlying firewall role definitions — the correct hostgroup was `elastic_agent_endpoint`.

**Fix**
```bash
sudo so-firewall includehost elastic_agent_endpoint <lab-subnet>/24
sudo so-firewall includehost elasticsearch_rest <lab-subnet>/24
sudo salt-call saltutil.refresh_pillar
sudo so-firewall apply
```
Verified with `iptables -L DOCKER-USER -n -v --line-numbers | grep 8220` showing a new `ACCEPT` rule for the subnet.

**Key lesson:** hostgroup *names* in Security Onion's firewall config don't necessarily match the *service* they sound like they control — always trace the actual role → hostgroup → portgroup mapping in `firewall/defaults.yaml` rather than assuming.

---

## Issue 2: Agents Intermittently Flapping Between Healthy and Unhealthy

**Symptom**
Agents would go healthy, then randomly flip to "Unhealthy" in the Fleet dashboard with no configuration changes, across multiple client machines in sequence.

**Diagnosis**
- `free -h` on the manager showed available RAM as low as **237 MB free** with heavy swap usage (up to 4+ GB) on a 12 GB system.
- `docker stats --no-stream` broke down memory usage per container, confirming Elasticsearch (~4 GB), Suricata (~1.3 GB), Zeek, and Kibana were consuming nearly all available memory even before client agents connected.
- No OOM-kills were found in `dmesg`/`journalctl`, meaning the system wasn't crashing — it was **thrashing** (constantly swapping), which is slower and harder to detect than an outright kill, but equally disruptive to timely agent check-ins.

**Root Cause**
A full Security Onion stack (Elasticsearch + Suricata + Zeek + Kibana + Fleet + Strelka) is memory-intensive. 12 GB was below the comfortable threshold for the full stack plus multiple connected agents, causing the manager to become too slow to respond to check-ins in time — which Fleet interprets as an unhealthy agent even though nothing is misconfigured.

**Fix**
- Stopped non-essential services during testing (`sudo so-strelka-stop`) to free memory.
- Reduced the number of simultaneously connected client VMs during heavy testing.
- Confirmed manager RAM allocation and treated memory headroom as an active constraint going forward, rather than a one-time setup concern.

**Key lesson:** not every "Unhealthy" status is a configuration bug — resource exhaustion on the manager can produce identical symptoms to a real connectivity failure, and should be ruled out early with `free -h` and `docker stats`.

---

## Issue 3: Elastic Defend Stuck "Degraded" on Windows — Windows Defender Conflict

**Symptom**
On the Windows 10 client, `elastic-agent status` consistently reported `endpoint-default: DEGRADED — Applied policy 'elastic-defend-endpoints'`, even though Fleet itself showed "Healthy: Connected."

**Diagnosis**
- Checked Windows Defender status directly:
  ```powershell
  Get-MpComputerStatus | Select-Object RealTimeProtectionEnabled, IsTamperProtected
  ```
  Found `RealTimeProtectionEnabled: True` and `IsTamperProtected: True`.
- `Set-MpPreference -DisableRealtimeMonitoring $true` silently failed to persist — **Tamper Protection blocks PowerShell from disabling Defender**, by design, to prevent malware from doing the same thing.

**Root Cause**
Windows Defender and Elastic Defend were both attempting to hold the real-time protection driver simultaneously. Only one AV/EDR engine can hold that role at a time, and Tamper Protection was silently reverting any attempt to disable Defender via script.

**Fix**
Disabled both Tamper Protection and Real-Time Protection through the **Windows Security GUI** (not scriptable by design), then restarted the Elastic Agent service to force a clean re-application of the policy:
```powershell
Restart-Service -Name "Elastic Agent"
```

**Key lesson:** some Windows security settings are intentionally unmodifiable via remote/scripted access. When a PowerShell command "succeeds" with no error but the setting doesn't actually change, check for Tamper Protection before assuming the command failed silently for another reason.

---

## Issue 4: Elastic Defend Still Degraded After All Networking Fixes — DNS & Certificate Fingerprint

**Symptom**
After fixing firewall rules, memory, and the Defender conflict, Elastic Defend on **both** Windows and Ubuntu clients remained stuck in `DEGRADED` state indefinitely, even across multiple clean uninstall/reinstall cycles. Basic connectivity tests (`Test-NetConnection`, `curl -k`) to the manager all succeeded.

**Diagnosis (multi-stage)**
1. Pulled Elastic Endpoint's own internal log (separate from the main `elastic-agent` log) on Windows:
   ```powershell
   Get-Content "C:\Program Files\Elastic\Endpoint\state\log\endpoint-000000.log" -Tail 150
   ```
   Found the real error, buried under generic "Elasticsearch connection is down" noise:
   ```
   CURL error: Could not resolve hostname [Could not resolve host: soc-lab]
   ```
   Elastic Defend's own connection logic (separate from Windows' `curl`/schannel stack) was resolving the manager by **hostname** (`soc-lab`), not IP — and neither client machine had any way to resolve that hostname, since there was no DNS server on the network advertising it.

2. Fixed DNS by adding a hosts file entry on each client:
   ```powershell
   Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Value "<manager-ip>`tsoc-lab"
   ```
   ```bash
   echo "<manager-ip>   soc-lab" | sudo tee -a /etc/hosts
   ```

3. Even after DNS resolved correctly (confirmed via `Resolve-DnsName` / `getent hosts`), Defend was **still** degraded, now reporting a generic "Elasticsearch connection failure" in the Fleet UI's agent detail page.

4. Suspected a certificate trust issue, since Elastic Defend performs strict TLS fingerprint pinning. Compared the fingerprint stored in Fleet's output configuration against the certificate Elasticsearch was **actually serving on the wire**:
   ```bash
   echo | openssl s_client -connect localhost:9200 -servername soc-lab 2>/dev/null \
     | openssl x509 -noout -fingerprint -sha256
   ```
   This did **not** match the fingerprint stored in Fleet's `so-manager_elasticsearch` output configuration — the stored value was for the CA certificate, not the actual node/leaf certificate Elasticsearch presents during the TLS handshake.

**Root Cause**
Two compounding issues:
- No DNS resolution for the manager's hostname on client machines.
- Fleet's Elasticsearch output was configured with an incorrect TLS certificate fingerprint, causing Elastic Defend to silently reject the connection during the TLS trust check — before the connection ever reached Elasticsearch (confirmed by an empty result when grepping Elasticsearch's own logs for the client's IP).

**Fix**
1. Added hosts file entries on all client machines (above).
2. Updated the correct fingerprint in **Fleet → Settings → Outputs → so-manager_elasticsearch → Elasticsearch CA trusted fingerprint**.
3. Restarted the Elastic Agent service on each client to force the Endpoint sub-process to reload the corrected configuration:
   ```powershell
   Restart-Service -Name "Elastic Agent"
   ```
   ```bash
   sudo systemctl restart elastic-agent
   ```

**Key lesson:** a successful `curl -k` or `Test-NetConnection` only proves TCP/TLS handshake success when certificate verification is explicitly skipped. Application components with strict certificate pinning (like Elastic Defend) can fail silently even when every other connectivity test passes — the only way to catch this is comparing the actual served certificate fingerprint against what the application has configured, using `openssl s_client`.

---

## Summary Table

| Layer | Symptom | Tooling Used | Root Cause | Fix |
|---|---|---|---|---|
| Network / Firewall | Agents timeout on enrollment | `tcpdump`, `ss`, `so-firewall` | Wrong firewall hostgroup mapped to port 8220 | Added client IPs to `elastic_agent_endpoint` hostgroup |
| System Resources | Agents randomly flap Healthy/Unhealthy | `free -h`, `docker stats` | Manager RAM exhaustion causing check-in delays | Stopped non-essential services, monitored memory headroom |
| OS Security | Windows Defend policy stuck degraded | `Get-MpComputerStatus`, endpoint logs | Windows Defender + Tamper Protection conflicting with Elastic Defend | Disabled Defender/Tamper Protection via GUI, restarted agent |
| DNS / TLS | Defend degraded despite working network | Endpoint logs, `openssl s_client` | Missing DNS entry + wrong TLS cert fingerprint in Fleet output | Added hosts entries, corrected fingerprint, restarted agent |

---

*This log reflects the actual debugging process for this lab, including dead ends that were ruled out along the way (duplicate policy integrations, stale local Windows state, Docker-internal IP misconfiguration) — each was checked and eliminated with evidence before moving to the next hypothesis, rather than guessed at randomly.*
