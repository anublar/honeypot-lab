# Honeypot Lab — Architecture

## 1. Overview

This document describes the architecture of the Honeypot Lab, including its virtual machines, network configuration, communication flows and security boundaries.

The initial deployment will operate within an isolated virtual network.

## 2. Infrastructure

| Component | Operating System / Software | Role |
|---|---|---|
| Host | Ubuntu Linux | Virtualization host |
| Honeypot VM | Ubuntu Server 24.04 / Cowrie | SSH/Telnet honeypot |
| SIEM VM | Ubuntu Server 24.04 / Splunk | Log collection and analysis |
| Attacker VM | Kali Linux | Controlled attack simulations |

**Virtualization platform:** KVM/QEMU with virt-manager.

## 3. Network Architecture

### Initial Lab Design

```text
             Isolated Virtual Network
                    soc-lab-net

[ Kali Linux VM ]
        |
        | SSH / Telnet
        v
[ Cowrie Honeypot VM ]
        |
        | JSON Logs
        v
[ Splunk SIEM VM ]
```

The network configuration and IP addressing will be documented after the virtual machines are configured.

## 4. Communication Flow

1. Kali Linux generates controlled SSH/Telnet connection attempts.
2. Cowrie captures authentication attempts and interactive sessions.
3. Cowrie generates structured JSON event logs.
4. Logs are forwarded to Splunk.
5. Splunk processes events and supports security investigations.

## 5. Security Boundaries

- The initial environment uses an isolated virtual network.
- Cowrie runs under an unprivileged user.
- No personal credentials or sensitive information are used.
- Network access is restricted according to the lab requirements.
- No direct exposure from the home network is permitted.
- Public deployment, if implemented, will use separate cloud infrastructure.

## 6. Network Configuration

*To be completed during deployment.*

| Component | IP Address | Interface |
|---|---|---|
| Kali VM | TBD | TBD |
| Cowrie VM | TBD | TBD |
| Splunk VM | TBD | TBD |

## 7. Future Improvements

- Finalize network topology.
- Document IP addressing and network interfaces.
- Document firewall rules.
- Add a finalized architecture diagram.
- Document the log forwarding mechanism.

---

**Status:** Initial design — In Progress.
