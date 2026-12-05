# honeypot-lab
SSH/Telnet honeypot deployment with Cowrie, Splunk SIEM integration, attacker activity monitoring and threat analysis. Part of my SOC Home Lab.

# Honeypot Lab — Deploy, Monitor & Analyze

A hands-on cybersecurity project focused on deploying an SSH/Telnet honeypot using **Cowrie**, forwarding collected telemetry into **Splunk**, and investigating attacker behavior from a Blue Team / SOC perspective.

This project is part of my personal [SOC Home Lab](https://github.com/anublar/soc-home-lab) and aims to simulate a realistic threat-monitoring and analysis workflow.

> **Status:** 🟡 In Progress  
> **Last update:** 2026-12-05  
> **Progress log:** see [`docs/lab-notes.md`](docs/lab-notes.md)

## Objectives

- Understand how honeypots work, their purpose, and their limitations.
- Deploy and configure an SSH/Telnet honeypot using Cowrie.
- Collect, forward, and analyze security events using Splunk.
- Investigate authentication attempts, attacker sessions, commands, and behavioral patterns.
- Develop detection searches and dashboards using SPL.
- Map observed activities to MITRE ATT&CK.
- Document findings and build a reproducible security lab.

## Architecture

### Phase 1 — Internal Lab

```text
[ Kali Linux VM ]
        |
        | SSH / Telnet
        v
[ Cowrie Honeypot VM ]
        |
        | JSON Event Logs (Splunk Universal Forwarder)
        v
[ Splunk SIEM VM ]

     Isolated Virtual Network
          soc-lab-net
```

### Infrastructure

| Component | Configuration |
|---|---|
| Host | Acer Nitro 5 — Ubuntu |
| Virtualization | KVM/QEMU + virt-manager |
| Honeypot | Ubuntu Server 24.04 + Cowrie |
| SIEM | Ubuntu Server 24.04 + Splunk |
| Attacker | Kali Linux |
| Network | `soc-lab-net` — isolated virtual network |

*Infrastructure details will be updated as the lab evolves.*

## Project Roadmap

### Phase 1 — Honeypot Deployment

- [ ] Create and configure the honeypot VM.
- [ ] Take a clean VM snapshot.
- [ ] Install Cowrie under an unprivileged user.
- [ ] Review and document Cowrie configuration.
- [ ] Configure SSH/Telnet listeners.
- [ ] Test authentication attempts from Kali Linux.
- [ ] Simulate attacker sessions and commands.
- [ ] Analyze generated JSON logs.

### Phase 2 — SIEM Integration

- [ ] Install and configure the Splunk Universal Forwarder on the honeypot VM.
- [ ] Configure Splunk to receive the forwarded Cowrie logs.
- [ ] Ingest JSON events into Splunk.
- [ ] Validate field extraction and event parsing.
- [ ] Develop SPL searches.
- [ ] Create a monitoring dashboard.
- [ ] Identify suspicious authentication patterns.
- [ ] Develop at least one detection rule.

### Phase 3 — Controlled Internet Exposure (Optional)

- [ ] Evaluate cloud/VPS deployment options.
- [ ] Deploy on an isolated, disposable cloud instance.
- [ ] Move the real administrative SSH to a non-standard port, with key-only authentication.
- [ ] Redirect port 22 to Cowrie (default listener: 2222) without running Cowrie as root.
- [ ] Complete network isolation and hardening.
- [ ] Restrict outbound connectivity.
- [ ] Verify logging and monitoring.
- [ ] Collect telemetry for 1–2 weeks.
- [ ] Document operational and security observations.

**Security requirement:** The honeypot will never be exposed directly from my home network.

### Phase 4 — Threat Analysis & Reporting

- [ ] Analyze collected authentication attempts.
- [ ] Identify recurring source IPs and behavioral patterns.
- [ ] Investigate attacker command sequences.
- [ ] Identify relevant indicators of compromise (IoCs).
- [ ] Map observed behavior to MITRE ATT&CK.
- [ ] Develop an incident analysis report.
- [ ] Document findings, limitations, and lessons learned.

## Monitoring & Analysis

The investigation will focus on the following telemetry:

| Category | Data to investigate |
|---|---|
| Authentication | Login attempts, usernames and passwords |
| Network | Source IPs and connection patterns |
| Sessions | Successful honeypot logins and session duration |
| Commands | Commands entered during captured sessions |
| Behavior | Repeated attempts and suspicious activity |
| Threat Intelligence | Relevant IP reputation and ATT&CK mapping |

## Lab Documentation

Each working session is documented in [`docs/lab-notes.md`](docs/lab-notes.md), in reverse chronological order, using the following template.

### Session Template

**Date:** YYYY-MM-DD  
**Session:** Title

- **Objective:** What I intended to accomplish.
- **Actions:** Commands, configuration and procedures.
- **Observations:** Events and behavior identified.
- **Troubleshooting:** Problems and solutions.
- **Analysis:** Security relevance and conclusions.
- **Next steps:** Planned activities.

## Findings & Statistics

To be completed after collecting sufficient telemetry.

| Metric | Result |
|---|---|
| Total connection attempts | TBD |
| Unique source IPs | TBD |
| Top attempted usernames | TBD |
| Top attempted passwords | TBD |
| Most common commands | TBD |
| Identified behavioral patterns | TBD |
| Relevant MITRE ATT&CK techniques | TBD |

## Security & Safety

- The initial environment uses an isolated virtual network.
- Cowrie runs under an unprivileged system account.
- No personal information or real credentials are used.
- The honeypot will not have unrestricted access to external networks.
- Internet-facing deployment will use a separate cloud environment.
- Splunk management interfaces will not be exposed publicly.
- Snapshots and configuration backups will be maintained.

## Repository Structure

Files are added as each part of the project is completed. Items marked *(planned)* do not exist yet.

```text
.
├── README.md
├── docs/
│   ├── lab-notes.md          # session log
│   ├── architecture.md       (planned)
│   └── deployment.md         (planned)
├── configs/
│   ├── cowrie/               (planned)
│   └── splunk/               (planned)
├── dashboards/
│   └── spl-searches.md       (planned)
├── detections/
│   └── detection-rules.md    (planned)
├── reports/
│   └── final-analysis.md     (planned)
└── screenshots/              (planned)
```

## References

- [Cowrie Documentation](https://docs.cowrie.org/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [Splunk Documentation](https://docs.splunk.com/)

## Disclaimer

This project is intended for educational and defensive cybersecurity research purposes.

All controlled attack simulations will be performed against systems under my ownership or authorization. Any internet-facing deployment will be isolated and configured with appropriate security controls.
