# LAB-001 — Investigation report

## Executive summary
On 12 December 2026, Wazuh detected authorized TCP SYN reconnaissance from Kali (10.10.10.20) against Ubuntu (10.10.10.10). The observed pattern was a vertical port scan. The detection was a true positive for authorized testing; no evidence of compromise was identified in the reviewed alerts.

## Initial alert
| Field | Value |
|---|---|
| Rule | 100101 |
| Level | 8 |
| Description | Lab: Possible TCP port scan detected |
| MITRE ATT&CK | T1046 — Network Service Discovery |
| Agent | 000 — Ubuntu |
| Source / destination | 10.10.10.20 / 10.10.10.10 |
| Example destination port | 83 |
| Log source | journald / kernel |
| Dashboard timestamp | 12:28:30.302 |

## Investigation procedure
### 1. Scope the source
In Discover, search over the selected one-hour window:
```text
data.srcip: "10.10.10.20"
```
26 alerts were returned. Two activity clusters appeared around 12:02 and 12:28. The displayed destination was Ubuntu. Multiple destination ports, including 21, 22, 23, 25 and 80, supported the vertical scan interpretation. Port numbers alone do not establish which services are running.

### 2. Identify correlated detections
```text
rule.id: "100101"
```
Four correlated alerts were observed in the selected scan window; 17 base-rule alerts were observed in that window. The expanded correlation alert contained `previous_output`, linking preceding events to the detection.

### 3. Search for additional source activity
```text
data.srcip: "10.10.10.20" AND NOT rule.id: "100100" AND NOT rule.id: "100101"
```
No matching alerts were returned in the selected one-hour window.

### 4. Review target activity
For 12:25–12:35 dashboard time:
```text
agent.id: "000" AND NOT rule.id: "100100" AND NOT rule.id: "100101"
```
Five alerts were returned: Wazuh startup, PAM session events and successful sudo execution. The sudo event was expanded: user `vboxuser`, target user `root`, command `/usr/bin/systemctl is-active wazuh-manager`, terminal `pts/0`. This is consistent with the known administrative health check, not an observed exploitation action.

## Disposition
- Classification: True positive — authorized security testing.
- Observed impact: reconnaissance only in reviewed telemetry.
- Containment: not required for this authorized exercise.
- Status: closed for this exercise.

## Limitations
The firewall log rule is rate-limited and covers INPUT traffic, not all Docker-forwarded traffic. Alert counts are not packet counts. Searches covered indexed alerts and selected time windows, not all raw logs or endpoint activity. No claim of complete absence of compromise is made. Authorization is known from the controlled exercise, not inferred from the source IP.

## Evidence
See [evidence index](evidence/README.md) and [timeline](timeline.md).
