# Home SOC Lab: Elastic SIEM, EDR & Mythic C2 Attack Simulation

A personal Security Operations Center (SOC) lab built in VMware, covering the full detection-to-response lifecycle: log collection, detection engineering, adversary simulation, EDR, alert investigation and ticketing.

The lab is adapted from the **MyDFIR 30-Day SOC Analyst Challenge** (YouTube). The original is cloud-based; I rebuilt it in a local VMware environment and completed the full playlist end to end.

> **Note:** All attacks were run only against virtual machines that I own, inside a VMware virtual network. Nothing here targets real systems.

---

## Tools & Technologies

| Area | Tools |
|---|---|
| SIEM | Elasticsearch, Kibana (Elastic Stack) |
| Agent management | Elastic Fleet Server, Elastic Agent |
| Endpoint telemetry | Sysmon (Windows) |
| EDR | Elastic Defend |
| Adversary simulation | Atomic Red Team, Mythic C2 (Apollo agent) |
| Threat intel | AbuseIPDB, GreyNoise |
| Ticketing | osTicket (webhook integration with Elastic) |
| Virtualization | VMware |

## Architecture

<!-- Add your diagram to the architecture/ folder, then remove the comment markers on the next line -->
<!-- ![Lab architecture](architecture/architecture.png) -->

| VM | Role |
|---|---|
| Ubuntu Server | Central SIEM: Elasticsearch, Kibana, Fleet Server |
| Windows endpoint | Victim: Sysmon, Elastic Agent, Elastic Defend |
| Ubuntu/Linux endpoint | Victim: Elastic Agent (SSH brute-force target) |
| Attacker VM | Brute-force tooling and Mythic C2 server |
| osTicket | Case management, receives alerts from Elastic via webhook |

---

## What I Built

### Detection Engineering
- Custom KQL detection rules and threshold alerts for **SSH and RDP brute-force** attempts
- A custom rule detecting the **Mythic Apollo agent** via Sysmon process creation
- Kibana dashboards, geo-maps and visualizations for authentication activity and suspicious process/network events

### Adversary Simulation
- **Atomic Red Team** to simulate techniques mapped to MITRE ATT&CK
- **Mythic C2** (Apollo agent) to run a full attack chain and generate realistic telemetry:

| Phase | Activity | MITRE ATT&CK |
|---|---|---|
| Initial access | RDP brute force (SSH brute force on the Linux endpoint) | T1110 Brute Force |
| Discovery | File and directory discovery | T1083 |
| Defense evasion | Windows Defender real-time protection disabled | T1562.001 |
| Execution | Payload run through the Apollo agent | TA0002 |
| Command & control | Apollo callback to the Mythic server | TA0011 |
| Exfiltration | Sensitive file exfiltrated over the C2 channel | TA0010 |

### Endpoint Detection & Response (EDR)
- Elastic Defend deployed on the Windows endpoint to detect and block malicious payload execution
- Automated response actions (host isolation, process kill/suspend) configured from detection rules

### Incident Investigation
- Alerts investigated end to end by correlating Sysmon and Windows event logs
- Source IPs enriched with threat intel (AbuseIPDB, GreyNoise)
- Attack timelines built from the correlated events

### Case Management
- osTicket integrated with the SIEM via webhook, so qualifying alerts automatically generate tickets (full alert-to-ticket triage workflow)

---

## Evidence (Screenshots)

Screenshots were captured during lab runs between July and August 2026.

### 1. Endpoint telemetry: Sysmon in Elastic
![Sysmon Event ID 1 in Elastic Discover](Sysmon.jpeg)

Sysmon Event ID 1 (Process Create) collected in Elastic from the Windows endpoint. The highlighted `event.provider` confirms the source is Microsoft-Windows-Sysmon, and the sample event is tagged with MITRE technique T1083. This is a benign process, shown to illustrate telemetry coverage.

### 2. Detection: SSH brute force
![Elastic Security alerts overview](SSH%20attack.jpeg)

Elastic Security alert overview: 134 alerts, of which 133 are High severity from the **SSH Brute Force Attempt** rule and 1 is Medium from the **windows RDP bruteforce attack** rule.

### 3. Detection: RDP brute force
![RDP brute-force alerts](Brute%20force%20attack.jpeg)

The RDP brute-force rule firing on 12 Jul 2026: 6 alerts (5 High with risk score 73, 1 Medium with risk score 47).

### 4. Detection: defense evasion
![Windows Defender Event ID 5001](event%20id%205001%20real%20time%20protection%20was%20disabled.jpeg)

Windows Defender Event ID 5001 (real-time protection disabled) ingested into Elastic. This is defense-evasion telemetry (MITRE T1562.001).

### 5. Detection: Mythic Apollo agent
![Custom KQL rule for Apollo](detction%20rule.jpeg)

Custom KQL rule for the Mythic Apollo agent: matches Sysmon process creation (`event.code: 1`) on the agent's file hash or on `OriginalFileName: Apollo.exe`.

### 6. Response: automatic ticket creation
![osTicket ticket created by Elastic](OS%20ticketing%20system.jpeg)

Ticket #760463, "Security Alert: SSH Failed Login Attempts", created automatically through the API by Elastic SIEM on 8 Aug 2026 (status Open, unassigned). This confirms the Elastic to webhook to osTicket integration.

---

## Challenges & Lessons Learned

- **RDP brute-force tooling:** fixed compatibility problems between Crowbar and FreeRDP3.
- **Networking:** aligned the VMware network segments so the attacker, victim and SIEM VMs could reach each other.
- **RDP port mismatch:** debugged a mismatch between port 3389 and 4489.
- **Account issues:** resolved a disabled Administrator account that blocked remote login.

## Limitations & Next Steps

- The Apollo rule matches on file hash and original filename, which are easy for an attacker to change by recompiling or renaming. Behavior-based detection (process relationships, unusual network activity) is the next improvement.
- The SSH rule produced 133 alerts in a single view, which shows the need for alert suppression and grouping to reduce noise.
- Planned: SOAR integration and exporting the detection rules to this repository.
- A separate Wazuh SIEM/XDR lab is documented in its own repository (coming soon).

## Credits

Lab design based on the MyDFIR SOC Analyst Challenge and its Wazuh SOC lab playlist. Built and run by **Asad Ali**.
