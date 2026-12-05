# 02 - Network Design

## Purpose

Design and build the lab network so that it behaves like a small enterprise: separate zones for security tooling, corporate endpoints and the attacker, with a firewall controlling the traffic between them. A segmented network also makes detections more realistic, because attacks must cross a boundary that the SOC can monitor.

This stage builds the virtual bridges in Proxmox, deploys **OPNsense** (with its built-in Suricata IDS) as the router and firewall, and defines the IP plan, firewall rules, DNS and time sync used by every later stage.

## Design goals

- **Segmentation:** SOC tools, corporate hosts and the attacker sit in separate zones.
- **Realism:** attack traffic crosses a firewall that logs it.
- **Safety:** the attacker can reach the corporate zone but not the SOC tooling or the home network.
- **Visibility:** firewall, endpoint and network logs are all sent to Wazuh.
- **Simplicity:** works with a **single physical NIC**, using virtual bridges inside Proxmox.

## Topology

```mermaid
flowchart TB
    INET[Internet] --- HOME[Home router<br/>192.168.1.1]
    HOME --- PVE

    subgraph PVE[Proxmox host - vmbr0 192.168.1.50]
      FW[OPNsense VM<br/>WAN: 192.168.1.51]

      subgraph MGMT[vmbr1 - MGMT 10.10.10.0/24]
        W[Wazuh .10]
        T[TheHive + Cortex .11]
        S[Shuffle .12]
        V[Velociraptor .13]
      end

      subgraph CORP[vmbr2 - CORP 10.10.20.0/24]
        DC[AD Domain Controller .10]
        WIN[Windows 10 .21]
        UBU[Ubuntu server .31]
        MAIL[MAIL01 mail server .40]
      end

      subgraph ATT[vmbr3 - ATTACKER 10.10.30.0/24]
        K[Kali .10]
      end

      FW --- MGMT
      FW --- CORP
      FW --- ATT
    end
```

_Replace this with your own diagram or a screenshot and save it in `images/`._

## Zones and IP plan

Adjust the `192.168.1.x` values to match your home network. The `10.10.x.x` ranges are used only inside the lab.

| Zone | Bridge | Subnet | Gateway (OPNsense) | Purpose |
|---|---|---|---|---|
| Home / WAN | `vmbr0` | `192.168.1.0/24` | `192.168.1.1` (home router) | Proxmox management and OPNsense WAN |
| **MGMT** (SOC tools) | `vmbr1` | `10.10.10.0/24` | `10.10.10.1` | Wazuh, TheHive, SOAR and DFIR tools |
| **CORP** (users and servers) | `vmbr2` | `10.10.20.0/24` | `10.10.20.1` | Active Directory, Windows and Linux victims, mail server |
| **ATTACKER** | `vmbr3` | `10.10.30.0/24` | `10.10.30.1` | Kali and attack tooling |

### Static addresses

| Host | Zone | IP address | Notes |
|---|---|---|---|
| Proxmox | Home | `192.168.1.50` | Management UI on port 8006 |
| OPNsense WAN | Home | `192.168.1.51` | Reserve it on your router |
| OPNsense | MGMT / CORP / ATTACKER | `.1` in each subnet | Default gateway for each zone |
| Wazuh (manager, indexer, dashboard) | MGMT | `10.10.10.10` | |
| TheHive + Cortex | MGMT | `10.10.10.11` | |
| Shuffle (SOAR) | MGMT | `10.10.10.12` | |
| Velociraptor | MGMT | `10.10.10.13` | Later stage |
| MISP (optional) | MGMT | `10.10.10.14` | Later stage |
| Greenbone vulnerability scanner (optional) | MGMT | `10.10.10.15` | Later stage |
| Domain Controller (AD, DNS) | CORP | `10.10.20.10` | Domain: `analema.internal` (company: Analema) |
| Windows 10 | CORP | `10.10.20.21` | |
| Ubuntu server | CORP | `10.10.20.31` | |
| Mail server `MAIL01` (iRedMail) | CORP | `10.10.20.40` | `mail.analema.internal`, mailboxes for the Analema staff |
| Kali | ATTACKER | `10.10.30.10` | |

Use DHCP for extra hosts: CORP `10.10.20.100 - 10.10.20.199`, served by OPNsense or the domain controller. Servers use static addresses so the rules and detections stay predictable.

## Prerequisites

- [ ] Proxmox installed and reachable ([01 - Hardware and Proxmox](01-hardware-and-proxmox.md))
- [ ] OPNsense ISO (amd64, DVD image) downloaded from opnsense.org and uploaded to Proxmox
- [ ] A free address on your home network for the OPNsense WAN, reserved on the router
- [ ] Your admin PC's home-network address noted (it is used in the firewall rule below)

## Steps

### 1. Create the virtual bridges in Proxmox

Go to **node → System → Network → Create → Linux Bridge** and create three bridges with **no bridge ports** and no IP address:

| Bridge | Comment |
|---|---|
| `vmbr1` | MGMT 10.10.10.0/24 |
| `vmbr2` | CORP 10.10.20.0/24 |
| `vmbr3` | ATTACKER 10.10.30.0/24 |

Click **Apply Configuration**. The result in `/etc/network/interfaces` looks like this (the physical interface name can differ, check with `ip link`):

```
auto vmbr0
iface vmbr0 inet static
    address 192.168.1.50/24
    gateway 192.168.1.1
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0

auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
#MGMT

auto vmbr2
iface vmbr2 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
#CORP

auto vmbr3
iface vmbr3 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
#ATTACKER
```

Because these bridges have no physical port, traffic stays inside the host and can only leave through OPNsense.

### 2. Create the OPNsense VM

| Setting | Value |
|---|---|
| OS | OPNsense installer ISO (amd64, DVD image from opnsense.org, extracted from its `.bz2` archive) |
| vCPU / RAM / disk | 2 vCPU, 4 GB, 20 GB (the Suricata rule sets need the memory) |
| CPU type | `host` |
| Network device 1 | `vmbr0` (WAN), VirtIO |
| Network device 2 | `vmbr1` (MGMT), VirtIO |
| Network device 3 | `vmbr2` (CORP), VirtIO |
| Network device 4 | `vmbr3` (ATTACKER), VirtIO |

Install and first configuration:
1. Untick **Firewall** on each NIC in Proxmox, so Proxmox's own firewall does not interfere.
2. Boot the ISO and log in at the console as `installer` (the password shown on the boot screen is `opnsense`), then install to the virtual disk and set a strong `root` password. Store it in your password manager.
3. After the reboot, log in as `root` and use the console menu:
   - **Option 1 (Assign interfaces):** `vtnet0` = WAN, `vtnet1` = LAN (this is the **MGMT** zone), `vtnet2` = OPT1 (**CORP**), `vtnet3` = OPT2 (**ATTACKER**).
   - **Option 2 (Set interface IP address):** set LAN to `10.10.10.1/24` **first**. OPNsense's default LAN address is `192.168.1.1`, which would clash with your home router. Then set OPT1 to `10.10.20.1/24` and OPT2 to `10.10.30.1/24`, and WAN to the reserved static address `192.168.1.51/24` with your router as the gateway.
4. In the web interface, name the interfaces under **Interfaces → Assignments** (WAN, MGMT, CORP, ATTACKER) and enable OPT1 and OPT2.
5. **Interfaces → Settings:** tick the options that **disable hardware checksum offload, TSO and LRO**, then reboot. This avoids slow or broken traffic on virtual NICs.
6. **System → Firmware → Plugins:** install `os-qemu-guest-agent` so Proxmox can see the VM's status.
7. **System → Firmware:** check for updates. OPNsense supports only its latest release, so keep it updated (take a snapshot first).

### 3. Let your admin PC reach the lab

By default, OPNsense blocks inbound traffic from its WAN, and the web interface listens on the LAN (MGMT) side. To manage the lab from your own computer:

1. The first time, from the console choose **option 8 (Shell)** and run `pfctl -d`. This temporarily disables the packet filter so you can reach the web interface from your PC. It is switched back on when you apply firewall rules in the interface.
2. On your PC, add a route to the lab through the OPNsense WAN address (PowerShell as administrator):
   ```powershell
   route -p add 10.10.0.0 mask 255.255.0.0 192.168.1.51
   ```
   Alternatively add the same static route on your home router.
3. Browse to `https://10.10.10.1` and sign in as `root`.
4. **Interfaces → WAN:** untick **Block private networks** and **Block bogon networks** (the home network is a private range).
5. **Firewall → Rules → WAN:** add a **Pass** rule with source = your admin PC's IP (as an alias), destination = the MGMT network, and the ports you need (or "any" while building). Do not allow the whole home network. Apply the changes.
6. Optional but recommended: set up **WireGuard** (included in OPNsense) later, instead of a static route.

### 4. Firewall rules (default deny)

OPNsense blocks traffic on an interface unless a rule allows it. The one exception is the first LAN interface (here MGMT), which gets a default "allow LAN to any" rule at install: **delete or tighten it**. Rules are in **Firewall → Rules**, with one tab per interface. They apply to traffic **entering** that interface, and the first matching rule wins. Build the rules in this order of intent:

| From | To | Action | Why |
|---|---|---|---|
| ATTACKER | CORP | **Allow** | Simulated attacks against victims |
| ATTACKER | MAIL01: `25/tcp` | Allow | Kali plays an external sender delivering phishing email |
| CORP | ATTACKER: `8080/tcp` | **Temporary allow** (logged) | Lets a user click the phishing link in Scenario 4. Remove it afterwards |
| MAIL01 | Internet: SMTP `25`, `587` | **Block** | Lab mail must never leave the lab |
| MAIL01 | Internet: `80/443` and DNS | Allow | Package updates |
| MAIL01 | MGMT: `1514/tcp`, `1515/tcp` | Allow | Wazuh agent |
| Admin PC (WAN) | MAIL01: `443`, `22` | Allow | Webmail, iRedAdmin and SSH administration |
| ATTACKER | MGMT | **Block** | Keep SOC tools out of attack scope |
| ATTACKER | Home network | **Block** | Never attack your real network |
| ATTACKER | Internet | Allow DNS, HTTP/S (optional) | Tool downloads, then restrict again if needed |
| CORP | MGMT: Wazuh `1514/tcp`, `1515/tcp` | **Allow** | Agent events and enrolment |
| CORP | MGMT: DNS/NTP | Allow | Name resolution and time |
| CORP | Internet | Allow | Realistic user traffic |
| CORP | Home network | **Block** | Protect the real network |
| MGMT | CORP | Allow | Investigation, response actions, SOAR and DFIR |
| MGMT | Internet: `80/443` | Allow | Updates, VirusTotal, AbuseIPDB, Slack |
| Admin PC (WAN) | MGMT | Allow | Dashboards and administration |
| Any | Any | **Block and log** | Default deny |

Remember to place **block rules for the home network above the internet allow rules**, because OPNsense reads rules from the top.

Tip: create **aliases** (Firewall → Aliases) such as `HOME_NET`, `SOC_TOOLS` and `ADMIN_PC` so the rules stay readable.

### 5. Service ports used by the lab

| Service | Port | Direction |
|---|---|---|
| Wazuh agent events | `1514/tcp` | CORP, ATTACKER (if enrolled) → Wazuh |
| Wazuh agent enrolment | `1515/tcp` | Agents → Wazuh |
| Wazuh API | `55000/tcp` | SOAR, admin → Wazuh |
| Wazuh dashboard | `443/tcp` | Admin → Wazuh |
| Wazuh indexer | `9200/tcp` | Dashboard, manager only (keep internal) |
| TheHive | `9000/tcp` | Admin, SOAR → TheHive |
| Cortex | `9001/tcp` | TheHive → Cortex |
| Shuffle | `3001/tcp` (UI) | Admin → Shuffle |
| Syslog (OPNsense to Wazuh) | `514/udp` | OPNsense → Wazuh |
| Proxmox UI | `8006/tcp` | Admin → Proxmox |
| SMTP (inbound mail) | `25/tcp` | Any lab host → MAIL01 |
| Mail submission | `587/tcp` | Staff mail clients → MAIL01 |
| IMAPS | `993/tcp` | Staff mail clients → MAIL01 |
| Webmail and iRedAdmin | `443/tcp` | Staff and admin browsers → MAIL01 |

_Check the ports against the versions you install, and adjust._

### 6. DNS and domain

- The **domain controller** (`10.10.20.10`) provides DNS for the CORP zone, with the domain `analema.internal`.
- If OPNsense provides DHCP for CORP (**Services → DHCP**, the exact menu depends on the version), it hands out the DC as the DNS server. Alternatively let the domain controller run DHCP.
- On the DC, set the DNS forwarder to the OPNsense CORP address (`10.10.20.1`) for internet names.
- MGMT hosts use OPNsense (`10.10.10.1`) for DNS.
- Join Windows and Linux endpoints to the domain where appropriate, and create the Analema staff accounts described in [04](04-endpoints-sysmon.md).
- Add DNS records on the domain controller for the mail server (an `A` record for `mail`, an `MX` record for `analema.internal`, and SPF, DKIM and DMARC `TXT` records). The commands are in doc 04.

### 7. Time synchronisation (important for log correlation)

- Enable the OPNsense **NTP server** (**Services → Network Time → General**, listening on the lab interfaces) and have every VM use its zone gateway as the time source.
- Use the same time zone on every machine (or UTC). Mismatched time breaks the SIEM timeline.

### 8. Logging from the network

- **OPNsense → Wazuh (firewall and system logs):** **System → Settings → Logging / Targets**, add a target with transport **UDP**, hostname `10.10.10.10`, port `514`, and select the applications to send (firewall filter log, intrusion detection, system). Wazuh needs a syslog listener with the OPNsense address allowed (covered in [03 - Wazuh Setup](03-wazuh-setup.md)).
- **Suricata (built into OPNsense):** **Services → Intrusion Detection → Administration**. Enable it, run it in **IDS mode** (alerts only, which works reliably with virtual NICs), attach it to the CORP and ATTACKER interfaces, then use the **Download** tab to enable the Emerging Threats Open rule sets and apply. In the advanced settings, tick **Enable eve syslog output** so Suricata alerts are sent as syslog and arrive in Wazuh through the same target. Check the **Alerts** tab for hits.
- **Visibility note:** OPNsense only sees traffic that crosses subnets. Attacks between two hosts in the **same** subnet are not visible to it, so they rely on endpoint logs (Sysmon, auditd). Later, you can add a sensor with Proxmox bridge mirroring for full network capture.

### 9. Snapshot and document

- Take a Proxmox snapshot of the OPNsense VM after the base configuration works.
- Export the OPNsense configuration (**System → Configuration → Backups**), and store a **sanitised** copy in `configs/` (remove passwords, keys and real addresses you want to keep private).

## Verification

- [ ] From a CORP host: `ping 10.10.20.1` (gateway) and an internet name resolve and respond.
- [ ] From a CORP host: `Test-NetConnection 10.10.10.10 -Port 1514` succeeds once Wazuh is installed.
- [ ] From Kali: a ping or port scan to `10.10.20.x` works.
- [ ] From Kali: a scan to `10.10.10.x` and `192.168.1.x` is **blocked** (this proves the segmentation).
  ```bash
  nmap -Pn -p 22,443 10.10.10.10     # should show filtered
  ```
- [ ] From your admin PC: `https://10.10.10.10` (Wazuh) opens through the static route.
- [ ] OPNsense **Firewall logs** show the blocked attempts.
- [ ] All VMs show the same time.

_Add the screenshots and command output here._

## Troubleshooting

| Problem | Fix |
|---|---|
| VMs get no network | Check that the VM NIC is on the right bridge and that OPNsense interfaces are assigned (`vtnet1` to MGMT, and so on) |
| Very slow or broken traffic | In **Interfaces → Settings**, disable hardware checksum, TSO and LRO offload, then reboot OPNsense |
| OPNsense WAN has no internet | Check the WAN address, gateway and DNS, and that "Block private networks" is unticked |
| Admin PC cannot reach `10.10.x.x` | Check the static route, the WAN pass rule (source = admin PC) and the OPNsense gateway address |
| Kali can reach the MGMT zone | Rule order: a broader allow rule is above your block rule |
| CORP hosts cannot resolve names | Check that the DC forwards to OPNsense and that DHCP hands out the DC as DNS |
| Agents will not connect to Wazuh | Check the CORP → MGMT rule for ports `1514` and `1515`, and the Wazuh service |
| Logs missing from OPNsense in Wazuh | Check the remote syslog target, port `514/udp`, and the allowed source in Wazuh |
| Changes in `/etc/network/interfaces` do not apply | Run `ifreload -a` on the Proxmox shell, or reboot |

## Screenshots

- `images/02-proxmox-bridges.png`
- `images/02-opnsense-interfaces.png`
- `images/02-firewall-rules.png`
- `images/02-network-diagram.png`

## Design notes and alternatives

- **Separate bridges vs VLANs:** this lab uses one bridge per zone because it is simple and needs no managed switch. A VLAN-aware bridge with a managed switch is the alternative if you add a second physical host.
- **Why block ATTACKER → MGMT:** so an exercise cannot damage your SIEM or ticketing platform. You can open it later for a purple-team scenario that targets the tools.
- **Home network safety:** always block lab zones from reaching your real network, and take snapshots before attack simulations.

## Result

_Summarise what you built: final topology, firewall rules, issues you hit and how you fixed them._

## Next step

[03 - Wazuh Setup](03-wazuh-setup.md)
