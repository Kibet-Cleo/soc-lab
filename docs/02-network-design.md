# 02 - Network Design

## Purpose

I'm building the lab network so that it behaves like a small company network: separate zones for the SOC tools, the Analema corporate machines and the attacker, with a firewall controlling and logging everything that crosses between them. A segmented network also makes my detections more realistic, because an attack has to cross a boundary that the SOC can watch.

In this stage I build the virtual bridges in Proxmox, install **OPNsense** as the router and firewall, and set up the IP plan, firewall rules, DNS and time that every later stage relies on.

## Design goals

- **Segmentation:** SOC tools, corporate hosts and the attacker sit in separate zones.
- **Realism:** attack traffic crosses a firewall that logs it.
- **Safety:** the attacker can reach the corporate zone but not the SOC tools or my home network.
- **Visibility:** firewall, endpoint and network logs all end up in Wazuh.
- **Simplicity:** it works with a **single physical NIC**, using virtual bridges inside Proxmox.

## Topology

```mermaid
flowchart TB
    INET[Internet] --- HOME[Home router<br/>192.168.100.1]
    HOME --- PVE

    subgraph PVE[Proxmox host - vmbr0 on the home network]
      FW[OPNsense VM 100<br/>WAN: 192.168.100.51]

      subgraph MGMT[vmbr1 - MGMT 10.10.10.0/24]
        W[Wazuh .10]
        T[TheHive + Cortex .11]
        S[Shuffle .12]
        V[Velociraptor .13]
      end

      subgraph CORP[vmbr2 - CORP 10.10.20.0/24]
        DC[DC01 .10]
        WIN[WS01 .21]
        UBU[LNX01 .31]
        MAIL[MAIL01 .40]
      end

      subgraph ATT[vmbr3 - ATTACKER 10.10.30.0/24]
        K[Kali .10]
      end

      FW --- MGMT
      FW --- CORP
      FW --- ATT
    end
```

_I'll replace this with my own diagram or a screenshot in `images/`._

## Zones and IP plan

My home network is `192.168.100.0/24` with the router at `192.168.100.1`. The `10.10.x.x` ranges exist only inside the lab.

| Zone | Bridge | Subnet | Gateway (OPNsense) | Interface name in OPNsense | Purpose |
|---|---|---|---|---|---|
| Home / WAN | `vmbr0` | `192.168.100.0/24` | `192.168.100.1` (home router) | WAN (`vtnet0`) | Proxmox management and the OPNsense WAN |
| **MGMT** (SOC tools) | `vmbr1` | `10.10.10.0/24` | `10.10.10.1` | LAN (`vtnet1`) | Wazuh, TheHive, SOAR and DFIR tools |
| **CORP** (Analema) | `vmbr2` | `10.10.20.0/24` | `10.10.20.1` | OPT1 (`vtnet2`) | Active Directory, Windows, Linux and mail |
| **ATTACKER** | `vmbr3` | `10.10.30.0/24` | `10.10.30.1` | OPT2 (`vtnet3`) | Kali and attack tooling |

MGMT is "management", the zone for the SOC's own tools. CORP is "corporate", the simulated company network.

### Static addresses

| Host | Zone | IP address | Notes |
|---|---|---|---|
| Proxmox (`pve.lab.internal`) | Home | `192.168.100.50` | Web UI on port 8006. _Fill in my real address if it differs._ |
| OPNsense WAN | Home | `192.168.100.51` | Planned static address. It first came up on DHCP (see "Problems I hit") |
| OPNsense | MGMT / CORP / ATTACKER | `.1` in each subnet | Default gateway for each zone |
| Wazuh | MGMT | `10.10.10.10` | |
| TheHive + Cortex | MGMT | `10.10.10.11` | |
| Shuffle | MGMT | `10.10.10.12` | |
| Velociraptor (optional) | MGMT | `10.10.10.13` | Later stage |
| MISP (optional) | MGMT | `10.10.10.14` | Later stage |
| Greenbone (optional) | MGMT | `10.10.10.15` | Later stage |
| `DC01` | CORP | `10.10.20.10` | Domain `analema.internal`, DNS |
| `WS01` | CORP | `10.10.20.21` | Windows 10 |
| `LNX01` | CORP | `10.10.20.31` | Ubuntu Server |
| `MAIL01` | CORP | `10.10.20.40` | iRedMail |
| Kali | ATTACKER | `10.10.30.10` | |

Servers get static addresses so the rules and detections stay predictable. Other hosts can use DHCP in CORP (`10.10.20.100 - 10.10.20.199`).

## Prerequisites

- [x] Proxmox installed and reachable ([01 - Hardware and Proxmox](01-hardware-and-proxmox.md))
- [x] OPNsense ISO (`OPNsense-26.7-dvd-amd64.iso`, extracted from its `.bz2`) uploaded to Proxmox
- [ ] A free address for the OPNsense WAN, kept out of my router's DHCP pool or reserved for the VM's MAC
- [x] My admin PC's address noted: `192.168.100.149`

## Build log

### 1. Create the virtual bridges in Proxmox

The bridges are the virtual switches, and they live in **Proxmox**, not in OPNsense. In **node → System → Network → Create → Linux Bridge** I created three bridges with **no IP address, no gateway and no bridge ports**:

| Bridge | Comment |
|---|---|
| `vmbr1` | MGMT |
| `vmbr2` | CORP |
| `vmbr3` | ATTACKER |

Then I clicked **Apply Configuration**. Because the bridges have no physical port, traffic can only leave through OPNsense, and Proxmox itself has no address in the lab subnets. The result in `/etc/network/interfaces`:

```
auto vmbr1
iface vmbr1 inet manual
    bridge-ports none
    bridge-stp off
    bridge-fd 0
#MGMT
```
(`vmbr2` with `#CORP` and `vmbr3` with `#ATTACKER` are the same.) I check them with `ip -br link`.

### 2. Create the OPNsense VM

I created VM `100`, named `opnsense`, with the settings below. The wizard only creates one network card, so I added the other three under **Hardware → Add → Network Device**, in this order, because the order decides which interface is which:

| Setting | Value |
|---|---|
| ISO | `OPNsense-26.7-dvd-amd64.iso` (about 2 GB, `.iso`, not `.bz2`) |
| CPU | 2 cores. I set the type to `host` |
| Memory | 4096 MB |
| Disk | 20 GB on `local-lvm`, VirtIO SCSI single |
| OS type | Other |
| Start at boot | Yes, with start order 1, because every other VM depends on this gateway |
| QEMU guest agent | Off for now. I enable it after installing the plugin (step 7) |

| NIC | Bridge | Model | Firewall | MAC |
|---|---|---|---|---|
| `net0` | `vmbr0` (home) | VirtIO | off | `BC:24:11:FA:F6:EA` |
| `net1` | `vmbr1` (MGMT) | VirtIO | off | `BC:24:11:F0:77:34` |
| `net2` | `vmbr2` (CORP) | VirtIO | off | `BC:24:11:6C:BC:63` |
| `net3` | `vmbr3` (ATTACKER) | VirtIO | off | `BC:24:11:E2:8E:B7` |

Before the first start I ran `qm config 100` and checked every line: the NIC order, no `firewall=1` on any NIC, the ISO name and the disk. The MAC addresses are worth noting because they let me match a Proxmox NIC to what OPNsense or my router sees.

### 3. Install OPNsense

1. I started the VM and opened its **Console**.
2. At the prompt I logged in as `installer` with password `opnsense`. This is the installer account on the live ISO.
3. I kept the default keymap, chose **Install (UFS)**, selected the 20 GB disk, set a strong root password (kept in my password manager), and chose **Complete install**.
4. I detached the ISO under **Hardware → CD/DVD Drive → Do not use any media**, so the VM boots from the disk, and rebooted.
5. I logged in as `root` with the password I set. The console showed the numbered menu.

### 4. Assign the interfaces and set the addresses

**The default assignment was wrong.** OPNsense assigned `vtnet0` to LAN and `vtnet1` to WAN, which is the opposite of my lab. `vtnet0` sits on my home network, so OPNsense had put its default LAN address, `192.168.1.1`, on that side. I fixed it with **option 1 (Assign interfaces)**:

| Interface | NIC | Bridge |
|---|---|---|
| WAN | `vtnet0` | `vmbr0` |
| LAN (MGMT) | `vtnet1` | `vmbr1` |
| OPT1 (CORP) | `vtnet2` | `vmbr2` |
| OPT2 (ATTACKER) | `vtnet3` | `vmbr3` |

Then **option 2 (Set interface IP address)**, doing the **LAN first** so nothing clashes with my home network:

| Interface | IPv4 | Bits | Gateway | DHCP | IPv6 |
|---|---|---|---|---|---|
| LAN (MGMT) | `10.10.10.1` | 24 | none | no | no |
| OPT1 (CORP) | `10.10.20.1` | 24 | none | no | no |
| OPT2 (ATTACKER) | `10.10.30.1` | 24 | none | no | no |
| WAN | `192.168.100.51` | 24 | `192.168.100.1` (also used as DNS) | no | no |

To check, I used **option 8 (Shell)** and ran `ping -c 3 192.168.100.1` and `ping -c 3 1.1.1.1`. Both replied, which proved the WAN, my router and the internet path work.

The console menu then showed: LAN `10.10.10.1/24`, OPT1 `10.10.20.1/24`, OPT2 `10.10.30.1/24` and WAN on `192.168.100.155/24`. That last address is the next problem.

### 5. Reach the web interface from my PC

The web interface listens on the LAN (MGMT) address, `https://10.10.10.1`, and OPNsense blocks everything arriving from the WAN. To get in the first time:

1. In the console shell I ran `pfctl -d`, which switches the packet filter off temporarily.
2. On my PC (PowerShell as administrator) I added a route to the whole lab through the OPNsense WAN address:
   ```powershell
   route -p add 10.10.0.0 mask 255.255.0.0 <OPNsense WAN address>
   ```
   The `add` keyword is required. Without it, Windows just prints its help text.
3. I browsed to `https://10.10.10.1`, accepted the certificate warning and signed in as `root`.

**The packet filter comes back on after every reboot and every update**, and then the page stops loading. `pfctl -d` is only a temporary fix, so the permanent fix is the WAN rule in step 10.

### 6. Update OPNsense to 26.7.11

1. I took a Proxmox snapshot first: `Phase 1: before OPNsense update`.
2. In the web interface, under **System → Firmware**, I checked for updates and ran the update. The **System** menu was hidden at first because the sidebar had collapsed. The ☰ icon, or the direct address `https://10.10.10.1/ui/core/firmware`, brings it back.
3. The page then sat on "performing reboot" for a long time. The Proxmox console showed the VM had already rebooted and was at the login prompt, so the browser was simply waiting. On an HDD the post-update boot is slow.
4. After the reboot the web interface did not load until I ran `pfctl -d` again.

The version after the update: **26.7.11** (_confirm on the Firmware page_).

### 7. Install the guest agent plugin

Plugins are built for a specific release, so the order is: update first, plugin second.

1. **System → Firmware → Plugins**: install `os-qemu-guest-agent`.
2. In Proxmox: **VM 100 → Options → QEMU Guest Agent → Enabled**, then a full **Shutdown and Start** (a reboot is not enough).
3. Check with `qm agent 100 ping` in the node shell. No error means the agent answers.

### 8. General settings

| Setting | Value | Where |
|---|---|---|
| Hostname | `opnsense` | System → Settings → General |
| Domain | `lab.internal` (the installer left `internal`) | System → Settings → General |
| DNS servers | `192.168.100.1` or `1.1.1.1`. Untick "Allow DNS server list to be overridden by DHCP/PPP on WAN" once the WAN is static | System → Settings → General |
| Time zone | my local zone | System → Settings → General |
| Interface descriptions | WAN, MGMT, CORP, ATTACKER, with OPT1 and OPT2 enabled | Interfaces → [each] |
| Hardware offload | disable checksum, TSO and LRO offload, then reboot | Interfaces → Settings |

### 9. Aliases

**Firewall → Aliases** already contained nine built-in aliases, and I left every one alone:

| Built-in alias | Content |
|---|---|
| `__lan_network` | MGMT net |
| `__opt1_network` | CORP net |
| `__opt2_network` | ATTACKER net |
| `__wan_network` | wan net |
| `bogons`, `bogonsv6`, `sshlockout`, `virusprot`, `__lo0_network` | system aliases used by built-in features |

The automatic ones appear in the rule editor as **LAN net**, **CORP net**, **ATTACKER net** and **WAN net**, so I don't create network aliases for the zones. I added five of my own, plus three port aliases that keep the rules readable (red **+**, **Save**, then **Apply**). In the form, **Authorization** is only for URL-based aliases, so I left it on **None**, left **Categories** empty and **Statistics** unticked, and filled in the **Description**.

| Name | Type | Content |
|---|---|---|
| `ADMIN_PC` | Host(s) | `192.168.100.149` |
| `HOME_NET` | Network(s) | `192.168.100.0/24` |
| `WAZUH_SRV` | Host(s) | `10.10.10.10` |
| `MAIL01` | Host(s) | `10.10.20.40` |
| `LAB_NETS` | Network(s) | `10.10.10.0/24`, `10.10.20.0/24`, `10.10.30.0/24` |
| `WAZUH_PORTS` | Port(s) | `1514`, `1515` |
| `FW_ADMIN_PORTS` | Port(s) | `22`, `80`, `443` |
| `MAIL_OUT_PORTS` | Port(s) | `25`, `465`, `587` |

My PC's address comes from DHCP, so I reserve `192.168.100.149` for its MAC in my router. Otherwise the `ADMIN_PC` alias and the WAN rule could stop matching and lock me out.

### 10. NAT and DNS checks

- **Firewall → NAT → Source NAT** (called Outbound NAT in older versions): the mode stays on **automatic**, so OPNsense generates the NAT for my lab subnets. I don't need Destination NAT, One-to-One or NPTv6.
- **Services → Unbound DNS → General:** **Network Interfaces** includes all lab interfaces (or **All**), so every zone can resolve names.

### 11. Firewall rules

Rules are in **Firewall → Rules**, one tab per interface.

**Direction.** Every rule below uses direction **in**. A rule matches traffic **entering** the firewall through the interface whose tab it sits on, so the source is always the zone that tab belongs to. I use no **out** rules and no floating rules. The firewall is stateful, so replies to allowed traffic come back automatically, and **outbound NAT** (step 10) takes care of translation, so no rule is needed for it.

**Reading rules.** They are read **top to bottom and the first match wins**, so exceptions go above blocks. Nothing takes effect until I click **Apply changes**. Every rule is IPv4. I tick **Log** on every block rule, so the denied traffic shows up in **Firewall → Log Files → Live View** and later in Wazuh.

Before I start, I snapshot the VM (`Phase 1: before firewall rules`) and keep the Proxmox console open, because `pfctl -d` there is the way back in if a rule locks me out. I build and test in this order: WAN, MGMT, then CORP and ATTACKER when machines exist to test them.

**WAN** (this tab protects my own access)

First, **Interfaces → WAN**: untick **Block private networks** and **Block bogon networks**, because my PC is on a private address.

| # | Direction | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|---|
| 1 | in | Pass | any | `ADMIN_PC` | `LAB_NETS` | any | no | Admin PC to the lab |

After applying, I check that `https://10.10.10.1` loads, that `pfctl -s info | head -3` says **Enabled**, and that the page still loads after rebooting OPNsense **without** `pfctl -d`.

**MGMT (the LAN tab)**

| # | Direction | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|---|
| 1 | in | Block | any | LAN net | `HOME_NET` | any | yes | Keep the SOC tools out of my home network |
| 2 | in | Pass | any | LAN net | any | any | no | Updates, VirusTotal, Slack, and reaching CORP |

Only after rule 2 works do I delete OPNsense's default "allow LAN to any" rule. I leave the hidden anti-lockout rule alone, because it keeps the web interface reachable from MGMT.

**CORP (OPT1)**

| # | Direction | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|---|
| 1 | in | Pass | TCP | CORP net | `WAZUH_SRV` | `WAZUH_PORTS` | no | Wazuh agents (events and enrolment) |
| 2 | in | Pass | TCP/UDP | CORP net | CORP address | DNS | no | DNS from the firewall |
| 3 | in | Pass | UDP | CORP net | CORP address | NTP | no | Time from the firewall |
| 4 | in | Pass | ICMP (echo request) | CORP net | CORP address | n/a | no | Lets a CORP machine ping its gateway |
| 5 | in | Block | TCP | CORP net | This Firewall | `FW_ADMIN_PORTS` | yes | Keep CORP away from the firewall's admin interface |
| 6 | in | Block | TCP | `MAIL01` | any | `MAIL_OUT_PORTS` | yes | Lab mail must never leave the lab |
| 7 | in | Pass | TCP | CORP net | ATTACKER net | 8080 | yes | **Temporary**, for the Scenario 4 phishing link. I add it for the exercise and delete it afterwards |
| 8 | in | Block | any | CORP net | `LAB_NETS` | any | yes | Keep users out of MGMT and ATTACKER |
| 9 | in | Block | any | CORP net | `HOME_NET` | any | yes | Protect my home network |
| 10 | in | Pass | any | CORP net | any | any | no | Normal user traffic and the internet |

Rules 1 to 4 are exceptions that must sit above the blocks. Without rule 4, rule 8 would also block a ping to the gateway, because the gateway address is inside `LAB_NETS`. Traffic inside CORP (for example `WS01` to `DC01`) never crosses the firewall, so these rules don't touch it.

**ATTACKER (OPT2)**

| # | Direction | Action | Protocol | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|---|
| 1 | in | Block | any | ATTACKER net | LAN net (MGMT) | any | yes | Protect the SOC tools |
| 2 | in | Block | any | ATTACKER net | `HOME_NET` | any | yes | Never attack my home network |
| 3 | in | Block | TCP | ATTACKER net | This Firewall | `FW_ADMIN_PORTS` | yes | Keep Kali away from the firewall's admin interface |
| 4 | in | Pass | any | ATTACKER net | CORP net | any | no | Simulated attacks against the victims |
| 5 | in | Pass | any | ATTACKER net | any | any | no | Tool downloads |

**Why the "This Firewall" blocks.** The pass-everything rules at the bottom of CORP and ATTACKER would otherwise let those zones open the firewall's login page on their own gateway address (for example `https://10.10.30.1`). Only my PC (through the WAN rule) and the MGMT zone should reach it.

**Testing each zone**

| From | Test | Expected |
|---|---|---|
| My PC | `ping 10.10.10.1`, `https://10.10.10.1` | Works |
| An MGMT VM | `1.1.1.1` and `packages.wazuh.com` | Works |
| An MGMT VM | `192.168.100.1` | **Blocked** |
| A CORP VM | its gateway `10.10.20.1` (ping) | Works |
| A CORP VM | `1.1.1.1` | Works |
| A CORP VM | `10.10.10.10` | **Blocked**, except TCP 1514 and 1515 |
| A CORP VM | `https://10.10.20.1` | **Blocked** |
| Kali | a CORP host | Works |
| Kali | `10.10.10.10`, `192.168.100.1` and `https://10.10.30.1` | **Blocked** |

Each blocked attempt should appear in **Live View**, and those blocked tests make good screenshots.

### 12. Planned: time, logging and Suricata

I do these once Wazuh exists:

- [ ] **NTP:** enable **Services → Network Time → General** on the lab interfaces, and point every VM at its zone gateway for time. Time must match across the lab or the SIEM timeline breaks.
- [ ] **Remote logging to Wazuh:** **System → Settings → Logging / Targets**, a UDP target to `10.10.10.10:514` for the firewall, intrusion detection and system logs (the listener is set up in [03 - Wazuh Setup](03-wazuh-setup.md)).
- [ ] **Suricata:** **Services → Intrusion Detection → Administration**, enabled in **IDS mode** (alerts only, which suits virtual NICs), on the CORP and ATTACKER interfaces, with the Emerging Threats Open rule sets from the **Download** tab and eve syslog output ticked.
- [ ] **Visibility note:** OPNsense only sees traffic that crosses subnets. Attacks between two hosts in the same subnet rely on endpoint logs (Sysmon, auditd).

### 13. Snapshot and back up

- Proxmox snapshots after each stage: `Phase 1: OPNsense base config`, `Phase 1: WAN rules`, `Phase 1: MGMT rules`.
- **System → Configuration → Backups → Download** exports the configuration. I keep that file **out of the repo**, because it can contain secrets.

## Service ports I'll rely on

| Service | Port | Direction |
|---|---|---|
| Wazuh agent events | `1514/tcp` | CORP (and others) to Wazuh |
| Wazuh agent enrolment | `1515/tcp` | Agents to Wazuh |
| Wazuh API | `55000/tcp` | SOAR and admin to Wazuh |
| Wazuh dashboard | `443/tcp` | Admin to Wazuh |
| TheHive | `9000/tcp` (HTTPS `443` through Nginx) | Admin and SOAR to TheHive |
| Cortex | `9001/tcp` | TheHive to Cortex |
| Shuffle | `3001/tcp` | Admin to Shuffle |
| Syslog | `514/udp` | OPNsense to Wazuh |
| SMTP / submission / IMAPS / webmail | `25`, `587`, `993`, `443/tcp` | To `MAIL01` |
| Proxmox UI | `8006/tcp` | Admin to Proxmox |

_I check these against the versions I install._

## Verification

- [x] From the OPNsense shell: `ping 192.168.100.1` and `ping 1.1.1.1` reply.
- [x] From my PC, with the route in place: `ping 10.10.10.1` replies and `https://10.10.10.1` loads.
- [ ] The WAN holds a **static** `192.168.100.51` after a reboot (`ifconfig vtnet0 | grep inet` shows only that address).
- [ ] With the filter **Enabled**, the web interface still loads and survives a reboot without `pfctl -d`.
- [ ] A test VM on MGMT (Wazuh, first) reaches `1.1.1.1` and `packages.wazuh.com`, which proves routing, NAT and DNS.
- [ ] MGMT cannot reach `192.168.100.1`. CORP cannot reach `10.10.10.10` except on ports 1514-1515. Kali cannot reach MGMT or my home network, and can reach CORP. Each blocked attempt appears in **Live View**.

_Add screenshots and command output here._

## Problems I hit

| Problem | Cause | What I did |
|---|---|---|
| The menu showed LAN on `vtnet0` and WAN on `vtnet1` | OPNsense's default assignment is the reverse of my NIC order | Reassigned with option 1 (`vtnet0` WAN, `vtnet1` LAN) and set the LAN to `10.10.10.1/24` first, so the default `192.168.1.1` could never clash with a home-router address |
| `route -p 10.10.0.0 ...` printed Windows help text | The `add` keyword was missing | `route -p add 10.10.0.0 mask 255.255.0.0 <WAN address>` |
| `ping` to the WAN returned `Destination host unreachable` from my own PC | The WAN was not at the address I was pinging. Windows reported its own failed ARP lookup | Matched the MAC in `arp -a` (`bc-24-11-fa-f6-ea`) to VM 100's `net0` and found the real address |
| The WAN was on `192.168.100.155` instead of my static `.51` | The WAN defaults to DHCP, and something (likely the setup wizard) reset it after I set the static address | Pointed the route at the real address to get in, then set the static address in the web interface (**Interfaces → WAN**). I avoid the wizard and option 1 from now on |
| The web interface stopped loading after a reboot or update | The packet filter comes back on and drops traffic from the WAN side | `pfctl -d` for now, and the permanent WAN rule for my PC |
| The update page sat on "performing reboot" | The browser was waiting. The VM had already rebooted | Checked the Proxmox console, which showed the login prompt, then reloaded |
| I could not find the System menu | The sidebar had collapsed | Clicked ☰, or opened `https://10.10.10.1/ui/core/firmware` directly |

## Screenshots

- `images/02-proxmox-bridges.png`
- `images/02-opnsense-console-menu.png`
- `images/02-opnsense-aliases.png`
- `images/02-opnsense-firewall-rules.png`
- `images/02-blocked-traffic-live-view.png`

## Design notes

- **Separate bridges vs VLANs:** one bridge per zone is simple and needs no managed switch. A VLAN-aware bridge becomes worthwhile if I add a second physical host.
- **Why ATTACKER cannot reach MGMT:** so an exercise cannot damage my SIEM or ticketing. I can open it later for a purple-team scenario that targets the tools.
- **Home network safety:** every lab zone is blocked from my real network, and I snapshot before attack simulations.

## Result

_To fill in when I finish: final WAN address, the rules I ended up with, anything that differed from this plan._

## Next step

[00 - VM Onboarding](00-vm-onboarding.md) for how I build every VM, then [03 - Wazuh Setup](03-wazuh-setup.md)