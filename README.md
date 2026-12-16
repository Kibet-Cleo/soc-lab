# SOC Lab: Detection, Automation and Incident Response

A home Security Operations Center built to mirror a real SOC workflow: endpoint telemetry flows into a SIEM, alerts are enriched and automated, and analysts triage and work cases in a ticketing platform.

> **Disclaimer:** This is an isolated lab built for learning. Attack simulations are run only against systems I own.

## About me

I'm **Cleophas Kibet**, a cybersecurity and ICT professional with hands-on **SOC, SIEM and SOAR** experience across security monitoring, alert investigation, incident triage, vulnerability management and endpoint protection. I'm **CEH-certified**, hold a Bachelor's in Business Information Technology, and have a strong enterprise networking foundation.

I built this lab to go deeper: deploying a SIEM, writing detections, automating alert handling and working simulated attacks from first alert to case closure. Next on my path is **penetration testing**, so I can understand attacks from both sides.

[LinkedIn](https://www.linkedin.com/in/kibetcleophas) | [GitHub](https://github.com/Kibet-Cleo)

## Goals

- Build an end-to-end alert-to-ticket pipeline
- Practice triage, investigation and response with real playbooks
- Write and tune detections mapped to MITRE ATT&CK
- Measure SOC performance (MTTD, MTTR, false positive rate)

## The company: Analema

The lab simulates **Analema**, a fictional IT services and IT consulting company with **15 staff** across Executive, Finance, HR, Sales, Consulting and IT Services. Staff have Active Directory accounts (`analema.internal`) and company mailboxes on an internal mail server, so attacks such as phishing, password spraying and Kerberoasting have realistic targets.

## Architecture

```mermaid
flowchart LR
    A[Windows / Linux endpoints<br/>Wazuh agent + Sysmon] --> B[Wazuh<br/>SIEM / XDR]
    M[Mail server<br/>iRedMail] --> B
    N[Suricata] --> B
    B -->|webhook| C[Shuffle<br/>SOAR]
    C -->|enrich| D[VirusTotal / AbuseIPDB / MISP]
    C --> E[TheHive<br/>alerts and cases]
    C --> F[Slack<br/>notifications]
    E --> G[Cortex analyzers]
```

_Replace with your own diagram and add it to `images/`._

## Tech stack

| Layer | Tool |
|---|---|
| Hypervisor | Proxmox VE |
| SIEM / XDR | Wazuh |
| Case management | TheHive |
| Enrichment | Cortex, VirusTotal, AbuseIPDB |
| SOAR | Shuffle |
| ChatOps | Slack |
| Network detection | Suricata |
| DFIR | Velociraptor |
| Attack simulation | Atomic Red Team, GoPhish, Kali Linux |
| Firewall | OPNsense |
| Mail server | iRedMail (Postfix, Dovecot, Roundcube) |

## Hardware

| Component | Spec |
|---|---|
| Server | HPE ProLiant ML10 Gen9 |
| CPU | Intel Xeon E3-1225 v5 (4C/4T) |
| RAM | 64 GB DDR4 ECC UDIMM |
| Storage | 1 TB HDD (a SATA SSD is the better option if you can afford one) |

## Lab network

| Zone | Subnet | Hosts |
|---|---|---|
| Management | 10.10.10.0/24 | Proxmox, Wazuh, TheHive |
| Users / servers | 10.10.20.0/24 | AD, Windows, Ubuntu, mail server |
| Attacker | 10.10.30.0/24 | Kali |

## Build guide

0. [VM onboarding](docs/00-vm-onboarding.md): how I build every VM, plus the VM inventory

1. [Hardware and Proxmox](docs/01-hardware-and-proxmox.md)
2. [Network design](docs/02-network-design.md)
3. [Wazuh setup](docs/03-wazuh-setup.md)
4. [Endpoints and Sysmon](docs/04-endpoints-sysmon.md)
5. [TheHive and Cortex](docs/05-thehive-cortex.md)
6. [SOAR integration](docs/06-soar-integration.md)
7. [Detection engineering](docs/07-detection-engineering.md)
8. [Attack simulations](docs/08-attack-simulations.md)

## SOC workflow

1. Wazuh detects and alerts
2. SOAR enriches, deduplicates and creates a TheHive alert
3. Slack notifies the team
4. Tier 1 triages, then escalates to a case
5. Tier 2 investigates and responds using a playbook
6. Case closed with a report and detection tuning

## Playbooks

- [Phishing](playbooks/phishing.md)
- [Brute force](playbooks/brute-force.md)
- [Malware](playbooks/malware.md)

## Attack scenarios

| Scenario | MITRE techniques | Detection | Result |
|---|---|---|---|
| _e.g. SSH brute force_ | T1110 | Wazuh rule 5763 | Alert, case, IP blocked |

## Metrics

_Add MTTD, MTTR and false positive rate here, with a dashboard screenshot._

## Lessons learned

_What broke, what you fixed, what you would do differently._

## Roadmap

- [ ] Add MISP threat intel
- [ ] Add Velociraptor hunts
- [ ] Purple-team exercises

## License

MIT
