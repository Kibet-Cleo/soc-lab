# 00 - VM Onboarding

## Purpose

Every machine in the lab goes through the same steps, so I wrote them down once. I follow this procedure for each new VM, and each stage doc (Wazuh, TheHive, the endpoints and so on) refers back here for the common parts and only adds what is specific to that machine.

I learned most of this the hard way while building the OPNsense VM, so the "check before you start" and "gotchas" parts come from real mistakes.

## VM inventory

I keep this table up to date as I build, and it doubles as my IP register.

| ID | Name | Zone | IP | vCPU | RAM | Disk | OS | Status |
|---|---|---|---|---|---|---|---|---|
| 100 | `opnsense` | WAN / all zones | WAN `192.168.100.51` (planned), `10.10.10.1`, `10.10.20.1`, `10.10.30.1` | 2 | 4 GB | 20 GB | OPNsense 26.7.11 | Built, rules in progress |
| | `wazuh` | MGMT | `10.10.10.10` | 2-4 | 8 GB | 100 GB | Ubuntu Server 24.04 | Planned |
| | `thehive` | MGMT | `10.10.10.11` | 2-4 | 8 GB | 80 GB | Ubuntu Server 24.04 | Planned |
| | `shuffle` | MGMT | `10.10.10.12` | 2 | 4 GB | 40 GB | Ubuntu Server 24.04 | Planned |
| | `DC01` | CORP | `10.10.20.10` | 2 | 4 GB | 60 GB | Windows Server 2025 (eval) | Planned |
| | `WS01` | CORP | `10.10.20.21` | 2 | 4 GB | 60 GB | Windows 10 Enterprise (eval) | Planned |
| | `LNX01` | CORP | `10.10.20.31` | 1 | 2 GB | 30 GB | Ubuntu Server 24.04 | Planned |
| | `MAIL01` | CORP | `10.10.20.40` | 2 | 6 GB | 60 GB | Ubuntu Server 24.04 (check iRedMail support) | Planned |
| | `kali` | ATTACKER | `10.10.30.10` | 2 | 4 GB | 50 GB | Kali Linux | Planned |

## Before I start a VM

- [ ] The zone's **gateway exists**: OPNsense is running and the zone's interface has its `.1` address. A VM on `vmbr1` needs `10.10.10.1` to reach the internet.
- [ ] The **ISO is uploaded**. ISOs go in through the **left-hand tree**: node → `local (pve)` → **ISO Images** → Upload (or Download from URL). The **Datacenter → Storage** screen is only the configuration list and has no ISO tab.
- [ ] I know the VM's **name, ID, zone, IP and size** from the inventory above.
- [ ] A **password manager entry** is ready for the admin password.

## Create the VM

Click **Create VM** (top right of Proxmox) and use these settings:

| Tab | Setting |
|---|---|
| General | Name from the inventory. I keep the suggested VM ID |
| OS | The ISO from `local`. **Type: Linux** for Ubuntu and Kali, **Microsoft Windows** for Windows, **Other** for OPNsense |
| System | Defaults for Linux. For Windows, keep the default firmware and tick **Qemu Agent** only after the drivers are installed |
| Disks | Bus **SCSI**, controller **VirtIO SCSI single**, size from the inventory. Thin-provisioned on `local-lvm` |
| CPU | Cores from the inventory, **type `host`** |
| Memory | From the inventory |
| Network | Bridge for the zone (`vmbr1` MGMT, `vmbr2` CORP, `vmbr3` ATTACKER), model **VirtIO**, **Firewall unticked** |

I don't tick "Start after created" yet.

**Windows extras:** I add the `virtio-win.iso` as a **second CD/DVD drive** (Hardware → Add → CD/DVD Drive), because the Windows installer cannot see a VirtIO disk without its driver.

## Check the config before the first start

In the node shell:
```bash
qm config <VMID>
```
I check each line:

| Look for | Why |
|---|---|
| `net0: virtio=...,bridge=vmbrN` | The right zone, and no `firewall=1` (Proxmox's own firewall would filter before OPNsense) |
| `ide2: local:iso/<name>.iso` | A real `.iso`, not a `.bz2` |
| `scsi0: local-lvm:...,size=...` | The right disk size |
| `cpu: host`, `memory`, `cores` | Matches the inventory |
| `onboot` / `startup` | Set `onboot: 1` for machines that should come back after a host reboot. OPNsense starts first (`order=1`) |

Fix anything off with `qm set <VMID> ...` or in the Hardware and Options tabs.

## Install the operating system

### Ubuntu Server 24.04 (Wazuh, TheHive, Shuffle, LNX01, MAIL01)
- **Install:** Ubuntu Server (not minimized), default language and keyboard.
- **Network:** I set the static address after the install (below). The installer's DHCP won't work until the zone's OPNsense interface has DHCP, which I deliberately don't use.
- **Storage:** the whole virtual disk, default LVM layout.
- **SSH:** tick **Install OpenSSH server**.
- **Snaps:** select none.
- **User:** a lab admin name, with the password stored in my password manager.

### Windows (DC01, WS01)
- At the "Where do you want to install Windows?" step the list is empty. I choose **Load driver**, browse the VirtIO CD to the `vioscsi` (or `viostor`) folder for my Windows version, and load it. The disk then appears.
- After Windows installs, I run the **`virtio-win-guest-tools`** installer from the VirtIO CD. It installs the network driver (NetKVM) and the QEMU guest agent.

### Kali
Standard installer, default tool selection, and a normal user.

## After the OS is installed

1. **Detach the install ISO:** VM → Hardware → CD/DVD Drive → **Do not use any media**. Also check the boot order puts the disk first.
2. **Set the static IP.** The gateway is the **zone's OPNsense address** (`10.10.10.1`, `10.10.20.1` or `10.10.30.1`), never my home router.

   Ubuntu (`/etc/netplan/50-cloud-init.yaml`; the interface name may differ, so I check with `ip link`):
   ```yaml
   network:
     version: 2
     ethernets:
       ens18:
         dhcp4: false
         addresses: [10.10.10.10/24]
         routes:
           - to: default
             via: 10.10.10.1
         nameservers:
           addresses: [10.10.10.1]
   ```
   ```bash
   sudo netplan apply
   ```
   Windows:
   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.10.20.10 -PrefixLength 24 -DefaultGateway 10.10.20.1
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.10.20.10
   ```
   (CORP machines use the domain controller as DNS once it exists. Before that, use `10.10.20.1`.)
3. **Set the hostname** and a time zone that matches every other VM (or UTC).
4. **Update and install the guest agent** (Ubuntu and Kali):
   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install -y qemu-guest-agent
   sudo systemctl enable --now qemu-guest-agent
   ```
5. **Enable the agent in Proxmox:** VM → Options → **QEMU Guest Agent → Enabled**, then a full **Shutdown and Start** (a reboot is not enough). Test with `qm agent <VMID> ping`.

## Test the network

From the new VM, in this order. I stop at the first failure:

| Test | Proves |
|---|---|
| `ping <zone gateway>` | The VM reaches OPNsense on its bridge |
| `ping 1.1.1.1` | Routing and NAT through OPNsense to the internet |
| `ping opnsense.org` | DNS resolution |

If the gateway answers but `1.1.1.1` doesn't, the OPNsense rule for that zone is missing or in the wrong order. If `1.1.1.1` works but names don't, check **Unbound DNS → General → Network Interfaces** on OPNsense, or the VM's nameserver.

## Enrol the monitoring (once Wazuh exists)

1. Use the install command from **Wazuh → Agents → Deploy new agent**, with the manager address `10.10.10.10`.
2. Add the agent to its group (`windows`, `linux` or `domain-controllers`).
3. Confirm it shows **Active**, and that a test event appears (for example, a failed login).

## Finish: snapshot, record, commit

1. **Snapshot** in Proxmox, named by phase: `Phase 2: Wazuh installed`.
2. **Update the inventory table** above: IP, size, OS and status.
3. **Take a screenshot** of the VM's Hardware tab and of the proof that it works.
4. **Document the build** in the stage doc, including any gotcha, then commit and push.

## Gotchas I've already met

| Problem | Fix |
|---|---|
| The VM has no network | Wrong bridge on the NIC, wrong gateway, or no pass rule for that zone in OPNsense yet |
| Can't find the ISO upload button | Use node → `local (pve)` → ISO Images, not Datacenter → Storage |
| `Destination host unreachable` from my own PC | The target isn't at the address I'm pinging. Match its MAC with `arp -a` and compare it with the VM's NIC in Proxmox |
| A DHCP address changes after a reboot | Use static addresses for everything that other machines or routes depend on |
| The web interface stops loading after an OPNsense reboot | The packet filter came back on. Use `pfctl -d` for now, and the permanent WAN rule afterwards |
| The Windows installer sees no disk | Load the VirtIO `vioscsi` or `viostor` driver |
| Boot order sends the VM back to the installer | Detach the ISO and put the disk first in Options → Boot Order |
| The host feels slow | I have one HDD, so I boot VMs one at a time and let each settle |

## Next step

[02 - Network Design](02-network-design.md) for the firewall, or [03 - Wazuh Setup](03-wazuh-setup.md) for the first Ubuntu VM.
