# LAB-001 — TCP Port Scan Detection and Investigation

## Overview

**Date:** 12 December 2026  
**Scenario:** Authorized TCP SYN scanning in an isolated SOC home lab  
**MITRE ATT&CK:** T1046 — Network Service Discovery

This investigation demonstrates the detection, triage and analysis of network reconnaissance using Wazuh SIEM and Linux firewall telemetry.

## Lab environment

| Component | Role |
|---|---|
| Kali Linux (10.10.10.20) | Authorized scan source |
| Ubuntu (10.10.10.10) | Target server and Wazuh manager |
| Nmap | TCP SYN scanning |
| iptables and journald | Network event logging |
| Wazuh | Event decoding, correlation and alert investigation |

## Investigation objectives

- Validate detection of incoming TCP SYN packets and possible port scanning.
- Identify the source, destination, targeted ports and activity timeline.
- Investigate related alerts and administrative activity on the target.
- Classify the alert and assess observed impact.

## Results

| Finding | Result |
|---|---|
| Scan pattern | Vertical TCP port scan |
| Base detection rule | 100100 — Level 3 |
| Correlation rule | 100101 — Level 8 |
| Source-related alerts | 26 in the selected one-hour window |
| Correlated alerts | 4 in the investigated scan window |
| Classification | True positive — authorized security testing |
| Observed compromise | No evidence in the reviewed alerts |
| Containment | Not required for the authorized lab activity |
| Case status | Closed for this exercise |

## Investigation workflow

1. Generate controlled TCP SYN traffic from Kali Linux.
2. Validate firewall logging and Wazuh event decoding.
3. Test custom detection and correlation rules.
4. Confirm live alerts in Wazuh Discover.
5. Analyze the source, destination, ports and timeline.
6. Review additional host alerts and validate administrative activity.
7. Classify the alert and document the findings.

## Documentation

- [Detailed investigation](investigation.md)
- [Event timeline](timeline.md)
- [Supporting evidence](evidence/)

## Limitations

Firewall logging is rate-limited, and the INPUT chain does not provide complete visibility into forwarded Docker traffic. Alert counts therefore do not represent the total number of packets or scanned ports. The absence of additional alerts does not establish the absence of compromise outside the available telemetry. Detection of a SYN packet alone does not establish malicious intent.
