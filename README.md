# Splunk Mini-SOC — Built on My Own PC

I built a small SOC on my own Windows PC with Splunk, and I tested whether the alerts actually fire. They do.

## What I used

- **Splunk Enterprise 10.6.2.5** — Splunk Web at `http://localhost:8000`. 60-day trial, then Splunk Free (500 MB/day, no alerting).
- **Sysmon v15.22** with the SwiftOnSecurity config. I added `chrome.exe` and `msedge.exe` to the NetworkConnect list so browser traffic is logged.
- **Splunk Add-on for Microsoft Windows v12.0.0**
- Windows auditing on: process creation, command-line logging (EventCode 4688), PowerShell ScriptBlock logging (EventCode 4104).

## Logs collected

Five Windows logs flow into Splunk (`index=main`):

- Security
- Sysmon
- System
- Application
- PowerShell

## Dashboards

Two dashboards, 10 panels each:

- **Sysmon Overview** — top programs started, events over time, network destinations, DNS names, events by type, total events, destination ports, programs by user, programs from Temp/AppData.
- **Security Overview** — successful/failed logons over time, top logon users, logon types, total logons, failed/successful logons with source IP, encoded PowerShell commands, PowerShell ScriptBlock text.

## Alerts

Three alerts, checked every 5 minutes, action: Add to Triggered Alerts.

| Alert | Search | Trigger |
|---|---|---|
| Program Started from Temp or AppData | `index=main EventCode=1 (Image="*\Temp\*" OR Image="*\AppData\*")` | results > 0 |
| Failed Logon Spike | `index=main EventCode=4625` | results > 5 |
| Encoded PowerShell Command | `index=main EventCode=4688 CommandLine="*-enc*"` | results > 0 |

## The test

On 7 December 2026 I typed 6 wrong passwords in a row on my own PC. The **Failed Logon Spike** alert fired three times — 6:00, 6:05 and 6:10.

I checked it in **Trigger History** on the alert page. The bell shows nothing for triggered alerts.

## Screenshots

- `screenshots/security-overview.png` — Security Overview dashboard
- `screenshots/failed-logon-search.png` — the EventCode 4625 failed logon event
- `screenshots/sysmon-overview.png` — Sysmon Overview dashboard

## What I learned

- A dashboard is nice. An alert that actually fires is the point.
- A real company does the same thing, just bigger — one Splunk server, logs from every PC. Mine is one PC. Same pattern.

## LinkedIn post

https://www.linkedin.com/feed/update/urn:li:ugcPost:7536503781405057025/
