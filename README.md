# SOC Incident Investigations

A portfolio of hands-on security investigations conducted in an isolated SOC home lab using Wazuh SIEM.

## Objectives

- Perform security alert triage and event correlation.
- Investigate suspicious network and endpoint activity.
- Build event timelines and assess potential impact.
- Document evidence, findings, and investigation limitations.
- Map observed activity to MITRE ATT&CK techniques.

## Investigation Index

| ID | Investigation | MITRE ATT&CK | Status |
| --- | --- | --- | --- |
| LAB-001 | [TCP Port Scan Detection and Investigation](LAB-001-TCP-Port-Scan/README.md) | T1046 — Network Service Discovery | Completed |

## Lab Environment

- Wazuh SIEM
- Ubuntu Server
- Kali Linux
- VirtualBox
- Linux iptables and journald

## Scope

All security testing is authorized and conducted within a controlled lab environment. Findings are based on available telemetry and do not imply complete visibility into all system or network activity.

