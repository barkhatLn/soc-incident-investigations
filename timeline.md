# LAB-001 — Timeline

Date: 12 December 2026. Dashboard timestamps are local display time (UTC+01:00); kernel timestamps shown in the evidence are one hour earlier. Times below are dashboard time unless marked otherwise.

| Time | Event | Evidence |
|---|---|---|
| 11:39 | Initial Nmap run aborted with DNS resolver assertion | Terminal observation |
| 11:40 | Full TCP SYN scan completed with DNS resolution disabled; 8081 and 8443 open | Nmap output |
| 11:48 | Firewall SYN logging verified in kernel journal | Terminal observation |
| 12:02 | First cluster of indexed base-rule alerts | Discover |
| 12:25:09 | PAM session closed | Rule 5502 |
| 12:25:13 | Wazuh server started | Rule 502 |
| 12:27:05 | PAM session opened/closed and sudo health check | Rules 5501, 5502, 5402 |
| 12:28:29–30 | Scan activity recorded (kernel time 11:28:29 UTC); correlated alerts indexed | Rules 100100, 100101 |
| 12:28:32 | Additional SYN alert | Discover |
| 12:38–40 | Source and destination scope reviewed | Discover |
| After scope review | Additional source and host alerts reviewed; case classified | Investigation report |

The initial scan preceded the logging changes and is not assumed to be represented in the later alert counts. Exact investigation completion time was not recorded.
