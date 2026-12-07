# SEC-OPS OS v3.0 — Enterprise Tier 1 SOC & Fraud Workstation Simulator

An interactive browser-based Security Operations Center (SOC) and Account Takeover (ATO) triage workstation built by **Nastacia Sims** using HTML, CSS, and vanilla JavaScript. Simulates end-to-end Tier 1 alert investigation, IAM/asset verification, sandbox detonation, active containment, and shift handover reporting.

## Workstation Modules
- **SIEM Alert & SLA Queue (MITRE ATT&CK Mapped):** Triage four scenarios (`T1110` SSH Brute Force, `T1059.001` Encoded PowerShell, `T1078` Corporate VPN Impossible Travel False Positive, and `T1566.002` Credential Phishing & OAuth Token Grant) with live SLA countdown timers and interactive Tier 1 SOP playbook checklists.
- **Asset & IAM Context Directory (CMDB / Okta):** Verify endpoint criticality (`TIER-1 CRITICAL` vs. user workstations), user department/role, and device posture prior to containment.
- **Threat Intel & Sandbox Detonation:** Scan IP addresses, SHA-256 malware file hashes, and suspicious OAuth URLs for behavioral detonation findings.
- **Active Incident Containment:** Execute simulated EDR host isolation and perimeter firewall IP blocks directly inside active incident tickets.
- **Searchable SIEM Log Stream, Phish Header Analyzer & CLI:** Filter authentication/sysmon/proxy/Azure AD logs, inspect `SPF`/`DKIM`/`DMARC` failures, run triage commands (`whois <IP>`, `netstat`, `ps`, `help`, `clear`), and export `soc_shift_report.txt`.
