# SME Network Security Hardening & Vulnerability Assessment Playbooks

A collection of practical, vendor-neutral, and enterprise security hardening checklists, access-control baselines, and network diagnostic workflows designed to help small and medium-sized enterprises (SMEs) prevent common cyberattacks.

> **Field Engineering Context:** Distilled from hands-on enterprise network security deployments, access-governance rollouts, and vulnerability/traffic audits conducted across financial, healthcare, and corporate environments in Nigeria (fully anonymized to protect client confidentiality).

## 🛡️ SME Defense-in-Depth Architecture

```text
  [ External Traffic ] ---> [ Next-Gen Firewall + IPS + DNS Filtering ]
                                            |
                    +-----------------------+-----------------------+

                    |                                               |
            [ Corporate LAN ]                                 [ DMZ Segment ]
       (Staff Devices + Endpoint EDR)                   (Public-Facing Services)

                    |                                               |
                    +-----------------------+-----------------------+
                                            |
                       [ Identity & Access Governance ]
                  (Microsoft Entra ID MFA + Conditional Access)
                                            |
                      [ Privileged Access & Monitoring ]
                   (PAM Vaulting + Nessus + Wireshark/NetFlow)
```

## What's Inside

### 1. Perimeter & Firewall Hardening Baseline
- Default-Deny Inbound Policy: Blocking all unsolicited inbound WAN traffic and restricting administrative management ports (SSH/HTTPS/RDP) strictly to authorized management VLANs or VPN tunnels.
- Network Segmentation: Separating corporate staff devices (`LAN`), public-facing servers (`DMZ`), guest Wi-Fi, and security management interfaces to contain lateral movement.
- IPS & Web/Email Filtering: Enabling Intrusion Prevention System (IPS) signatures, anti-phishing attachment/link scanning, and DNS filtering to block command-and-control callbacks.

### 2. Identity & Endpoint Protection (Microsoft Entra ID & EDR)
- Zero-Trust Identity Controls: Enforcing Multi-Factor Authentication (MFA) across all user and administrator accounts in Microsoft Entra ID, disabling legacy authentication protocols, and applying Conditional Access policies.
- Privileged Access Governance: Eliminating shared local administrator accounts and enforcing just-in-time elevation and session auditing through Privileged Access Management (**PAM**).
- Endpoint Hardening: Automated malware/ransomware containment, USB device control, and patch compliance monitoring via enterprise EDR.

### 3. Network Diagnostics & Vulnerability Triage Workflow
- Vulnerability Scanning (`Nessus`): Scheduled credentialed and uncredentialed scans to identify outdated firmware, weak TLS ciphers, and missing OS patches, prioritized by CVSS severity and exploitability.
- Packet & Traffic Analysis (`Wireshark` & `NetFlow Analyzer`): Inspecting anomalous east-west traffic, DNS tunneling indicators, and bandwidth bottlenecks.
- Wireless & Throughput Auditing (`Acrylic Wi-Fi` & `iPerf`): Detecting rogue access points, verifying WPA2/WPA3 encryption standards, and validating link performance across branch networks.

## Why This Matters
Many growing organizations in developing economies digitize rapidly without dedicated internal SOC teams. These playbooks translate enterprise security engineering into clear, repeatable steps that reduce ransomware and social-engineering exposure without prohibitive overhead.

## Hardening Configuration Previews

### 1. Network Zone & Interface Segmentation (`LAN1` Baseline)
![Firewall LAN Zone Configuration](firewall-lan-zone-config.png)

### 2. Controlled Inbound Traffic & DMZ Isolation (`WAN` to `DMZ-ZONE` NAT Policy)
![Firewall DMZ NAT Isolation](firewall-dmz-nat-isolation.png)


